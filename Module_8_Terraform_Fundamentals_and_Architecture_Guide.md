# Module 8 — Terraform Fundamentals and Architecture

Create one Ubuntu EC2 instance from declarative configuration, prove that a second plan is clean, and use a plan to predict and correct a bad setting. Use a fresh working directory for this exercise.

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

## 1. Infrastructure as Code and Terraform architecture

IaC keeps an infrastructure specification in a versioned source file. The Terraform CLI reads HCL, calls a provider plugin that translates desired changes to API calls and records tracked objects in state. In production, this makes an EC2 change reviewable through a pull request. Compare your version output with the package installation above. `terraform version` reports the CLI version before initialization and also reports installed providers when run in an initialized project.

~~~bash
mkdir -p "$HOME/sre-labs/terraform/module8"
cd "$HOME/sre-labs/terraform/module8"
pwd
umask 077
~~~

`mkdir -p` creates missing parent directories. `cd` changes the shell's current directory. `pwd` prints it. Keep this directory open for the rest of the EC2 exercise. [Terraform introduction](https://developer.hashicorp.com/terraform/intro)

## 2. Providers, resources, data sources and HCL

An HCL block declares a kind and labels, with arguments inside braces. A `provider` configures API access, a `resource` manages a remote object, and a `data` source reads one. A team can discover approved Ubuntu images without creating copies. Paste each complete block, including its final `EOF`, into the Bash terminal.

~~~bash
cat > versions.tf <<'EOF'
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
EOF

cat > main.tf <<'EOF'
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
  filter {
    name   = "state"
    values = ["available"]
  }
}

locals {
  common_tags = {
    Name    = "sre-m8-${var.owner}"
    Purpose = "terraform-fundamentals"
  }
}

resource "aws_instance" "lab" {
  ami                         = data.aws_ami.ubuntu.id
  instance_type               = var.instance_type
  subnet_id                   = var.subnet_id
  vpc_security_group_ids      = [var.security_group_id]
  associate_public_ip_address = false

  metadata_options {
    http_tokens = "required"
  }

  root_block_device {
    volume_type           = "gp3"
    volume_size           = 8
    delete_on_termination = true
  }

  tags = local.common_tags
}
EOF
~~~

`cat > file <<'EOF'` writes exactly the lines up to the final `EOF`. The quotes prevent Bash from expanding Terraform expressions. The AMI lookup filters Canonical's Ubuntu Noble x86-64 images. `http_tokens = "required"` requires IMDSv2. The 8 GiB root volume belongs to the EC2 instance. In production, pin an approved AMI ID before planning a long-lived system since `most_recent` can change. [Providers](https://developer.hashicorp.com/terraform/language/providers) · [Data sources](https://developer.hashicorp.com/terraform/language/data-sources) · [Ubuntu on AWS](https://ubuntu.com/aws/docs/aws-how-to/instances/find-ubuntu-images/)

## 3. Variables, outputs, locals, expressions and references

Variables are inputs, locals compute reusable values, and outputs report results. A reference such as `data.aws_ami.ubuntu.id` also tells Terraform that it must resolve the AMI before planning the EC2 instance. The interpolation in the Name tag combines the lab prefix and owner. For a production incident, output an ID that operations can use to find the exact instance.

~~~bash
cat > variables.tf <<'EOF'
variable "owner" {
  type        = string
  description = "Unique training handle used in the EC2 Name tag"
}

variable "subnet_id" {
  type        = string
  description = "Existing subnet in us-east-1"
}

variable "security_group_id" {
  type        = string
  description = "Existing security group in the subnet's VPC"
}

variable "instance_type" {
  type        = string
  description = "Approved EC2 instance size"
  default     = "t3.micro"

  validation {
    condition     = contains(["t3.micro", "t3.medium"], var.instance_type)
    error_message = "Use t3.micro or t3.medium."
  }
}
EOF

cat > outputs.tf <<'EOF'
output "instance_id" {
  description = "Identifier of the EC2 instance managed by this lab"
  value       = aws_instance.lab.id
}

output "private_ip" {
  description = "Private address in the selected subnet"
  value       = aws_instance.lab.private_ip
}
EOF

cat > terraform.tfvars <<'EOF'
owner             = "CHANGE_ME"
subnet_id         = "subnet-REPLACE_ME"
security_group_id = "sg-REPLACE_ME"
EOF

nano terraform.tfvars
~~~

Replace all three placeholders. Press **Ctrl+O**, **Enter**, **Ctrl+X**. `terraform.tfvars` is loaded automatically. `contains` checks membership in a list. Use implicit dependencies through references first. `depends_on` is for relationships Terraform cannot see through an actual value reference. [Variables and outputs](https://developer.hashicorp.com/terraform/language/values) · [References](https://developer.hashicorp.com/terraform/language/expressions/references)

## 4. Format, initialize, validate and review

Formatting and validation make pull-request review easier. `init` downloads plugins and initializes the backend. `validate` checks syntax and schema, while `plan` also consults the selected account. Use a saved plan so the apply uses the exact changes reviewed.

~~~bash
cat > .gitignore <<'EOF'
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars
crash.log
EOF

terraform fmt
terraform init
terraform validate
terraform providers
terraform plan -out=baseline.tfplan
terraform show -no-color baseline.tfplan
~~~

`fmt` rewrites style only. `providers` lists requirements. `-out` saves an executable plan file. `show -no-color` displays it without terminal color codes. Check region, instance type, network settings and the summary **1 to add, 0 to change, 0 to destroy** before proceeding. Never commit state or binary plans. Commit the provider lock file alongside HCL. Document the tag, network inputs, owner and plan result before requesting an approval. [Terraform CLI commands](https://developer.hashicorp.com/terraform/cli/commands)

## 5. Apply, inspect state and capture evidence

~~~bash
terraform apply baseline.tfplan
terraform state list
terraform state show aws_instance.lab
terraform output
LAB_ID=$(terraform output -raw instance_id)
aws ec2 wait instance-status-ok --instance-ids "$LAB_ID" --profile sre-lab --region us-east-1
aws ec2 describe-instances --instance-ids "$LAB_ID" --profile sre-lab --region us-east-1 \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,InstanceType,PrivateIpAddress]' \
  --output table
terraform plan
~~~

`state list` reports addresses and `state show` prints the tracked attributes for one address. `output -raw` returns a scalar without quotes for shell use. `$(...)` captures command output. The EC2 waiter polls status checks before verification. The final plan should have no changes if the AMI and configuration stayed the same. State maps Terraform addresses to remote IDs and may contain sensitive values. Local state belongs to one lab directory. An S3 backend instead stores a team’s state remotely and can lock writes. Module 9 covers the separate S3 exercise at the end. [State](https://developer.hashicorp.com/terraform/language/state) · [Backends](https://developer.hashicorp.com/terraform/language/backend)

## 6. Try a reusable local module and review workspace separation

Use a sibling directory for this local exercise. A root module is the directory where Terraform runs. A child module packages resources behind inputs and outputs. Here the built-in provider creates state only, which keeps the exercise independent of EC2. In production, use separate root configurations and credentials where environments need different access boundaries. CLI workspaces only select distinct state for the same configuration.

~~~bash
mkdir -p "$HOME/sre-labs/terraform/module8-workspaces/modules/metadata"
cd "$HOME/sre-labs/terraform/module8-workspaces"

cat > modules/metadata/main.tf <<'EOF'
variable "label" {
  type = string
}

resource "terraform_data" "lab" {
  input = var.label
}

output "label" {
  value = terraform_data.lab.output
}
EOF

cat > main.tf <<'EOF'
module "metadata" {
  source = "./modules/metadata"
  label  = "inventory-${terraform.workspace}"
}

output "label" {
  value = module.metadata.label
}
EOF

terraform fmt -recursive
terraform init
terraform workspace list
terraform workspace new staging
terraform apply
terraform output -raw label
terraform workspace select default
terraform plan
terraform workspace select staging
terraform destroy
terraform workspace select default
terraform workspace delete staging
~~~

`fmt -recursive` also formats child directories. `workspace new` creates and selects a state workspace. Approve the local create and destroy prompts with `yes`. The staging output is `inventory-staging` and the default workspace plans one create because it has its own empty state. Leave that plan unapplied. Select the intended workspace before operating, and read its name when reviewing a change. [Modules](https://developer.hashicorp.com/terraform/language/modules) · [CLI workspaces](https://developer.hashicorp.com/terraform/cli/workspaces)

## 7. End-to-end demo — reject an unsupported EC2 change

A proposed change specifies `t2.medium` even though this training account accepts only T3 sizes. Prove the problem locally and restore a clean plan. The EC2 instance from Section 5 is the baseline.

~~~bash
cd "$HOME/sre-labs/terraform/module8"
terraform plan -var='instance_type=t2.medium'
terraform plan -var='instance_type=t3.micro'
~~~

`-var` overrides an input for one command. The first command exits with an input validation error before EC2 is changed. The second command should show no changes against the original micro instance. If the latest AMI changed, plan with the original AMI by pinning it in HCL before continuing or leave the proposed replacement unapplied. Capture the validation error and the review result.

## Cleanup

Run this **from Module 8 only**. Keep the control host and existing network resources.

~~~bash
cd "$HOME/sre-labs/terraform/module8"
LAB_ID=$(terraform output -raw instance_id)
terraform plan -destroy -out=cleanup.tfplan
terraform show -no-color cleanup.tfplan
terraform apply cleanup.tfplan
aws ec2 wait instance-terminated --instance-ids "$LAB_ID" --profile sre-lab --region us-east-1
terraform state list
rm -f -- baseline.tfplan cleanup.tfplan
~~~

`-destroy` plans removal of everything in this root state. Check it targets only `aws_instance.lab`. The waiter confirms termination, and the applied state should be empty. `rm -f --` removes the two named binary plans and uses `--` to stop flag parsing. The local module exercise is already cleaned up. Never run cleanup against another course module's workspace.

## Verification

All HCL examples were parsed and formatted with Terraform 1.17.2. The built-in module's staging apply, output, state isolation and cleanup ran in a local environment. EC2 provisioning requires the training AWS account. The official references were opened on 18 December 2026.
