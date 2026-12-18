# Module 9 — Terraform for Production Infrastructure Automation

Build a reusable EC2 module, review a change, detect and repair real drift, and hand the server to Ansible. The last exercise introduces S3 state and uses a separate AWS identity. Start with a fresh directory. Module 8 resources are optional and should be cleaned up independently.

## Prepare the existing EC2 control host

Run Bash blocks as your normal user on the **existing Ubuntu Server 24.04 LTS x86-64 EC2 lab VM**, in `us-east-1`. The new EC2 instance created in the labs is separate and uses `t3.micro` or `t3.medium`. The control host needs outbound HTTPS. Your restricted IAM user needs permission to describe AMIs, subnets and security groups and to launch, tag, inspect and terminate the lab EC2 instance.

### Install AWS CLI v2 first

Run the following only if `aws --version` does not already report AWS CLI v2.

~~~bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl unzip gnupg
mkdir -p "$HOME/sre-labs/tool-downloads"
cd "$HOME/sre-labs/tool-downloads"
curl -fsSL https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip
unzip -qo awscliv2.zip
sudo ./aws/install
aws --version
~~~

`curl -fsSL` fails on HTTP errors, hides progress, shows errors and follows redirects. `-o` saves the archive. `unzip -qo` extracts quietly and overwrites an earlier installer in the download directory. Use `sudo ./aws/install --update` to update a standard existing AWS CLI v2 installation. Record the version. [AWS CLI install and signature verification](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

### Set up and verify your AWS credentials

Use the key ID and secret issued for your training IAM user. If IAM self-service is enabled, use **AWS console → user menu → Security credentials → Access keys → Create access key → Command Line Interface**. Enter credentials at the prompts. If `sre-lab` already exists, skip `aws configure` and verify it.

~~~bash
umask 077
aws configure --profile sre-lab
aws configure list --profile sre-lab
aws sts get-caller-identity --profile sre-lab --region us-east-1 --output json
~~~

Enter `us-east-1` for the default region and `json` for the default output. `umask 077` restricts new files in this shell. `--profile` picks a named profile, `--region` selects the AWS endpoint and `--output json` controls CLI display. Check that `Arn` and `Account` match the training identity. If they do not, check the credential source in `aws configure list` and use a fresh terminal without stale AWS credential environment variables. Terraform uses the same shared profile. Keep credentials out of Terraform files, command arguments and Git. [Named profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) · [STS identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)

### Install Terraform

Run once on the control host. Install the stable official package. The labs use Terraform 1.10 or later and AWS provider 6.x. Record the installed versions and keep `.terraform.lock.hcl` with the configuration.

~~~bash
sudo apt-get install -y ca-certificates curl gnupg
curl -fsSL https://apt.releases.hashicorp.com/gpg |
  sudo gpg --dearmor --yes -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com noble main" |
  sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update
sudo apt-get install -y terraform
terraform version
~~~

`gpg --dearmor` creates the binary repository keyring. `signed-by` scopes the key to this repository. `dpkg --print-architecture` supplies the package architecture. `noble` is Ubuntu 24.04. `tee` writes the apt repository file using `sudo`. [HashiCorp installation](https://developer.hashicorp.com/terraform/install)

### Identify the network settings

In the EC2 console for **N. Virginia**, open the control host's **Details** and **Security** tabs. Choose an existing lab subnet in that VPC and a security group in the same VPC. Module 8 needs no SSH access to its new instance. For Module 9 SSH from the control host, use a group with inbound **TCP 22 from the security group attached to the control host**. If allowed to create a group, choose **EC2 → Security Groups → Create security group**, select the same VPC, add the SSH rule, and keep approved outbound rules. Module 9's Ansible handoff also needs outbound Ubuntu package access. A private subnet with NAT or an approved public-IP configuration is sufficient. Connect over the target's private IP either way.

~~~bash
aws ec2 describe-subnets --profile sre-lab --region us-east-1 \
  --query 'Subnets[].[SubnetId,VpcId,AvailabilityZone,MapPublicIpOnLaunch]' --output table
aws ec2 describe-security-groups --profile sre-lab --region us-east-1 \
  --query 'SecurityGroups[].[GroupId,VpcId,GroupName]' --output table
~~~

`--query` uses JMESPath to select the columns. `--output table` displays them as a table. Match the VPC IDs before using the values together. [Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) · [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)

## 1. Build a reusable EC2 component

In production, a module standardizes the launch settings across projects. This module configures compute, attaches the instance to an existing subnet and group, and sizes its root EBS volume. No VPC, IAM role, standalone EBS volume or non-EC2 service is provisioned in this apply. Each environment can supply its own input values. Use the dedicated SSH public key below to enable the Module 10 handoff. The private key stays on the controller.

~~~bash
mkdir -p "$HOME/sre-labs/terraform/module9/modules/ec2"
cd "$HOME/sre-labs/terraform/module9"
umask 077
sudo apt-get install -y openssh-client
install -d -m 0700 "$HOME/.ssh"
ssh-keygen -t ed25519 -f "$HOME/.ssh/sre-m9-ed25519" -C "sre-module9"
~~~

`install -d -m 0700` creates the SSH directory with user-only permissions. At the passphrase prompt choose a passphrase and use `ssh-agent` later as shown in Module 10. If the named key already exists, reuse it rather than overwriting it. `-t` selects Ed25519, `-f` selects the key path and `-C` adds a comment. A public key file ends in `.pub`.

~~~bash
cat > modules/ec2/main.tf <<'EOF'
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}

variable "settings" {
  type = object({
    ami             = string
    instance_type   = string
    subnet_id       = string
    security_group  = string
    name            = string
    allow_public_ip = bool
    public_key      = string
  })

  validation {
    condition     = contains(["t3.micro", "t3.medium"], var.settings.instance_type)
    error_message = "Use t3.micro or t3.medium."
  }
}

resource "aws_instance" "node" {
  ami                         = var.settings.ami
  instance_type               = var.settings.instance_type
  subnet_id                   = var.settings.subnet_id
  vpc_security_group_ids      = [var.settings.security_group]
  associate_public_ip_address = var.settings.allow_public_ip

  user_data = "#cloud-config\n${yamlencode({
    ssh_authorized_keys = [var.settings.public_key]
  })}"

  user_data_replace_on_change = true

  metadata_options {
    http_tokens = "required"
  }

  root_block_device {
    volume_type           = "gp3"
    volume_size           = 8
    delete_on_termination = true
  }

  tags = {
    Name    = var.settings.name
    Purpose = "terraform-ansible-handoff"
  }
}

output "instance_id" {
  value = aws_instance.node.id
}

output "private_ip" {
  value = aws_instance.node.private_ip
}
EOF

cat > main.tf <<'EOF'
terraform {
  required_version = ">= 1.10, < 2.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region  = "us-east-1"
  profile = "sre-lab"
}

variable "lab" {
  type = object({
    ami             = string
    instance_type   = string
    subnet_id       = string
    security_group  = string
    name            = string
    allow_public_ip = bool
  })
}

module "web" {
  source = "./modules/ec2"
  settings = merge(var.lab, {
    public_key = trimspace(file(pathexpand("~/.ssh/sre-m9-ed25519.pub")))
  })
}

output "instance_id" {
  value = module.web.instance_id
}

output "private_ip" {
  value = module.web.private_ip
}
EOF
~~~

`merge` adds the public key to the settings object. `pathexpand` expands `~`, `file` reads it and `trimspace` removes the final newline. `yamlencode` generates cloud-init YAML. The module gets a dependency through its inputs and the root outputs depend on its results. Ubuntu cloud-init installs the public key for the image’s default user, `ubuntu`. `user_data_replace_on_change` marks a change to the boot configuration as requiring replacement so the new cloud-init configuration runs on a fresh host. Review any replacement before applying. Lifecycle guards such as `prevent_destroy` can block planned deletion of important resources, and `create_before_destroy` can reduce downtime when capacity and dependencies allow it. [Module composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition) · [Resource lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) · [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

## 2. Select an approved AMI and review the plan

Pin the resolved AMI in the root inputs so a new image release does not silently change this plan.

~~~bash
aws ec2 describe-images --profile sre-lab --region us-east-1 \
  --owners 099720109477 \
  --filters 'Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*' 'Name=state,Values=available' \
  --query 'sort_by(Images,&CreationDate)[-1].ImageId' --output text

cat > terraform.tfvars <<'EOF'
lab = {
  ami             = "ami-REPLACE_ME"
  instance_type   = "t3.micro"
  subnet_id       = "subnet-REPLACE_ME"
  security_group  = "sg-REPLACE_ME"
  name            = "sre-m9-CHANGE_ME"
  allow_public_ip = false
}
EOF

nano terraform.tfvars

cat > .gitignore <<'EOF'
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars
EOF

terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=launch.tfplan
terraform show -no-color launch.tfplan
~~~

Use the AMI ID printed by `--query` and the subnet and security group from setup. `--owners` limits the result to Canonical; `sort_by` orders candidates by creation date and `[-1]` selects the newest. Save and exit Nano with **Ctrl+O**, **Enter**, **Ctrl+X**. Set `allow_public_ip = true` only for a lab-approved public subnet when required for outbound package access. Review **1 to add, 0 to change, 0 to destroy** and confirm the Name, selected subnet, size and intended SSH rule. [Plan and saved plans](https://developer.hashicorp.com/terraform/cli/commands/plan)

## 3. Apply, verify and hand off to Ansible

~~~bash
terraform apply launch.tfplan
M9_ID=$(terraform output -raw instance_id)
M9_IP=$(terraform output -raw private_ip)
aws ec2 wait instance-status-ok --instance-ids "$M9_ID" --profile sre-lab --region us-east-1
printf 'Instance %s, private IP %s\n' "$M9_ID" "$M9_IP"
terraform plan
~~~

`printf` formats the values. Keep the private IP and target instance ID for Module 10. If you continue to Ansible, leave this instance running until Module 11 is complete. `terraform output -raw private_ip` can retrieve the IP later from this directory. The SSH key for this host is private key `~/.ssh/sre-m9-ed25519`.

## 4. End-to-end demo — identify and repair tag drift

Someone changed a Name tag directly in AWS. Run these commands only against the instance you just created. A refresh-only plan shows the mismatch without updating AWS. The following normal plan should propose restoring the intended tag.

~~~bash
M9_ID=$(terraform output -raw instance_id)
aws ec2 create-tags --resources "$M9_ID" --tags Key=Name,Value=sre-m9-drift \
  --profile sre-lab --region us-east-1
terraform plan -refresh-only
terraform plan -out=repair.tfplan
terraform show -no-color repair.tfplan
terraform apply repair.tfplan
aws ec2 describe-tags --filters "Name=resource-id,Values=$M9_ID" "Name=key,Values=Name" \
  --profile sre-lab --region us-east-1 --query 'Tags[0].Value' --output text
terraform plan
~~~

`create-tags --resources` targets the specified instance ID. `-refresh-only` shows differences between AWS and recorded state. A normal plan compares current infrastructure with the configuration. Approve only **0 to add, 1 to change, 0 to destroy**. Confirm the intended `sre-m9-…` name returns, then capture the no-change plan. Reverting a Git change can produce another plan, including replacements. Terraform has no general infrastructure undo. Use backups, a reviewed recovery plan and a maintenance window for destructive changes. [Drift options](https://developer.hashicorp.com/terraform/cli/commands/plan)

## 5. Practice importing an existing resource

Use the instance already created here. Practice removing only its state binding and then restoring that binding immediately. Run in one terminal with no other writers. Do not apply between these commands. Skip the optional exercise if you cannot ensure exclusive access.

~~~bash
M9_ID=$(terraform output -raw instance_id)
umask 077
terraform state pull > before-import.tfstate
terraform state rm 'module.web.aws_instance.node'
terraform import 'module.web.aws_instance.node' "$M9_ID"
terraform state list
terraform plan
~~~

`state pull` writes the state to standard output. This local copy is sensitive. `state rm` forgets the binding while leaving EC2 running. `import` attaches an existing ID to a configuration address. The expected address is `module.web.aws_instance.node`. Review the plan because imported instances may show differences between AWS attributes, non-API launch settings and HCL. Do not apply a replacement to resolve an import discrepancy. If import fails, verify the account and ID from the earlier output, then retry import before any Terraform apply or cleanup. [Terraform import](https://developer.hashicorp.com/terraform/cli/commands/import)

## 6. Rehearse a CI plan and approval

CI can run style and validation on proposed changes. An authenticated production plan belongs in a protected context using a short-lived OIDC role. Approval should be bound to the reviewed plan and commit. In this exercise create a local, credential-free pipeline rehearsal. It displays proposed actions and leaves apply under manual control.

~~~bash
mkdir -p "$HOME/sre-labs/terraform/module9-ci"
cd "$HOME/sre-labs/terraform/module9-ci"
cat > main.tf <<'EOF'
terraform {
  required_version = ">= 1.10, < 2.0"
}

resource "terraform_data" "release" {
  input = "inventory-approved"
}
EOF

terraform fmt
terraform fmt -check -recursive
terraform init -input=false
terraform validate -no-color
terraform plan -input=false -out=review.tfplan
terraform show -no-color review.tfplan
~~~

`-check` exits unsuccessfully for formatting changes. `-input=false` disables interactive prompts for CI. `-recursive` includes module folders. Expect one local action. Have a reviewer identify the address, scope and expected impact before taking a decision. To reproduce this in GitHub Actions, use a hosted runner on pull requests for format and validation with `permissions: contents: read`. For an AWS delivery pipeline, produce the protected plan from a trusted revision, require approval on the deployment environment, then apply only the reviewed plan using a constrained deploy role. Keep plan files and state in access-controlled storage with short retention. `sensitive = true` hides Terraform CLI display for a sensitive variable or output, while the value can still be stored in state and plans. [Terraform automation](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform) · [GitHub OIDC with AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

To run the same review on GitHub, create a dedicated repository for this local fixture. Commit its `main.tf` and create the workflow directory with `mkdir -p .github/workflows`. Save the following file as `.github/workflows/terraform-review.yml`. The working directory is the repo root. Keep the AWS lab state and inputs out of this repository.

~~~yaml
name: Terraform review
on:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  plan:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2
          terraform_wrapper: false
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false
      - run: terraform validate -no-color
      - run: terraform plan -input=false -no-color
~~~

Open **Actions → Terraform review → Run workflow**, expand the plan step, and identify the proposed create before approving a real infrastructure change. The fixture uses Terraform's built-in provider and requires no AWS secrets. [Setup Terraform action](https://github.com/hashicorp/setup-terraform)

## 7. Troubleshoot and decide on EC2 cleanup

| Symptom | Inspect | Corrective action |
| --- | --- | --- |
| Credentials missing or wrong account | `aws configure list --profile sre-lab` and `aws sts get-caller-identity --profile sre-lab` | Check profile and credential source from a fresh shell. |
| Unauthorized EC2 request | Failed API operation in the error, region, type, AMI, volume and tagging constraints | Use approved inputs and the exact training policy. |
| Subnet/group mismatch or capacity issue | Subnet and group VPC IDs, and instance availability in the selected zone | Choose an approved subnet and group in the same VPC, and review a new plan. |
| Unexpected replacement | `terraform show -no-color FILE.tfplan` | Look for `-/+` and the changed attribute. Stop and review user data, AMI, subnet and lifecycle decisions. |
| Locked state | Terraform lock ID, owner, and current pipeline/operator | Wait for the current writer. Unlock only after confirming it is stale and following team procedure. |
| SSH or packages time out | Controller-to-target SG path, private IP, cloud-init and outbound network | Verify the rule, routes and package egress. |

If you are **skipping Ansible handoff**, clean up now. Otherwise run this same block after Module 11.

~~~bash
cd "$HOME/sre-labs/terraform/module9"
M9_ID=$(terraform output -raw instance_id)
terraform plan -destroy -out=cleanup.tfplan
terraform show -no-color cleanup.tfplan
terraform apply cleanup.tfplan
aws ec2 wait instance-terminated --instance-ids "$M9_ID" --profile sre-lab --region us-east-1
terraform state list
rm -f -- launch.tfplan repair.tfplan cleanup.tfplan before-import.tfstate
~~~

Review **one destroy** for the intended recorded EC2 before applying. Keep the control VM and shared network. The local CI exercise has no resource to destroy since it only ran plan.

## 8. Final optional exercise — remote state and native S3 locking

Use an **existing** private, versioned S3 bucket in `us-east-1` with default encryption and Block Public Access enabled. An authorized administrator can create it in **S3 → Create bucket → General purpose**, leaving public access blocked and enabling Bucket Versioning. Complete this exercise in an authorized terminal with a separate `sre-state-demo` profile. Do not distribute the trainer’s AWS keys to participant machines. Scope access to the state object's key and its `.tflock` sibling. The S3 backend needs bucket listing for the prefix, read/write on the state object, and read/write/delete on its lock. Use a distinct key per exercise. No EC2 resource is used in this optional demo.

~~~bash
aws configure --profile sre-state-demo
aws sts get-caller-identity --profile sre-state-demo --region us-east-1 --output json
mkdir -p "$HOME/sre-labs/terraform/module9-s3"
cd "$HOME/sre-labs/terraform/module9-s3"
umask 077

cat > main.tf <<'EOF'
terraform {
  required_version = ">= 1.10, < 2.0"
}

resource "terraform_data" "marker" {
  input = "sre-state-demo"
}
EOF

terraform init
terraform apply

cat > backend.tf <<'EOF'
terraform {
  backend "s3" {
    bucket       = "REPLACE_WITH_EXISTING_BUCKET"
    key          = "training/REPLACE_WITH_UNIQUE_RUN_ID/terraform.tfstate"
    region       = "us-east-1"
    profile      = "sre-state-demo"
    encrypt      = true
    use_lockfile = true
  }
}
EOF

nano backend.tf
terraform init -migrate-state
terraform state list
terraform plan -lock-timeout=30s
~~~

Replace both placeholders and verify you own the specific prefix. Approve the local apply and then the prompted state migration with `yes`. `-migrate-state` copies existing state to the configured backend. `use_lockfile` enables native S3 locking. `-lock-timeout=30s` waits up to 30 seconds for a lock. A successful migration lists `terraform_data.marker` and a clean plan. Verify the state object via the S3 console without opening its contents. A later writer using the same backend and key will coordinate through the same lock. Keep bucket versioning so authorized administrators can recover prior state if required. Clean up with `terraform destroy` in this directory, confirm `terraform state list` is empty, and have the bucket owner expire or delete versions of this **specific demo prefix** when appropriate. Keep the shared bucket. [S3 backend and required permissions](https://developer.hashicorp.com/terraform/language/backend/s3) · [Terraform init and migration](https://developer.hashicorp.com/terraform/cli/commands/init)

## Verification

HCL and GitHub Actions YAML were parsed. The credential-free Terraform CI plan produced one planned create locally. The AWS launch, drift, import and S3 migration require the authorized AWS environment. The official references were opened on 18 December 2026.
