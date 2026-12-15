# Terraform — Complete Beginner-to-DevOps Guide

Terraform is an **Infrastructure as Code (IaC)** tool that allows us to create, configure, modify and manage infrastructure using configuration files instead of manually creating resources through a cloud console.

We will understand Terraform from the fundamentals, including its internal architecture, how it communicates with AWS, how authentication works, how it manages infrastructure, and how it is used in real-world DevOps and SRE environments.

For practical examples, we will use AWS, Ubuntu 24.04, the `us-east-1` region and EC2 instances, consistent with your training environment.

---

# 1. Why Do We Need Terraform?

Suppose a banking organization wants to deploy an application on AWS.

The infrastructure requirements are:

- 1 VPC
- 4 subnets
- 2 application servers
- 2 database servers
- 1 load balancer
- Security groups
- IAM roles
- Monitoring infrastructure

Without Terraform, an engineer would log in to the AWS Management Console and manually create these resources.

Now suppose the organization requires the same infrastructure for development, testing, staging and production.

The engineer would have to repeat the entire process four times.

This introduces several problems.

| Problem | Explanation |
|---|---|
| Human error | An engineer may select an incorrect configuration |
| Inconsistency | Development and production may have different configurations |
| Time consumption | Infrastructure creation becomes repetitive |
| Documentation | It becomes difficult to track every manual change |
| Disaster recovery | Recreating infrastructure takes time |
| Collaboration | Multiple engineers may make conflicting changes |
| Auditing | Difficult to identify who changed what |

Terraform solves these problems by allowing infrastructure to be defined in configuration files.

---

# 2. What Is Infrastructure as Code?

Infrastructure as Code means managing infrastructure using machine-readable configuration files.

Instead of manually creating an EC2 instance, we write:

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "WebServer"
  }
}
```

Terraform reads this configuration and communicates with AWS to create the instance.

The configuration can be stored in Git, reviewed, version-controlled and reused.

## Traditional infrastructure vs Infrastructure as Code

| Traditional infrastructure | Infrastructure as Code |
|---|---|
| Manual console operations | Configuration files |
| Difficult to reproduce | Repeatable |
| Manual documentation | Configuration acts as documentation |
| Limited version tracking | Git version control |
| Slow deployments | Automated deployments |
| Higher configuration inconsistency | More consistent environments |

---

# 3. What Exactly Is Terraform?

Terraform is an infrastructure provisioning and management tool originally developed by HashiCorp.

It supports multiple platforms.

| Platform | Resources Terraform can manage |
|---|---|
| AWS | EC2, VPC, S3, RDS, EKS |
| Microsoft Azure | Virtual machines, VNets, AKS |
| Google Cloud | Compute Engine, GKE, Cloud Storage |
| Kubernetes | Deployments, services, namespaces |
| GitHub | Repositories, teams, permissions |
| Cloudflare | DNS, networking, security |
| Datadog | Monitoring dashboards and alerts |
| Grafana | Dashboards and data sources |
| VMware | Virtual machines and networking |

Terraform is not limited to cloud infrastructure. It can manage many systems that expose supported APIs.

---

# 4. Is Terraform a Server?

No. Terraform is primarily a command-line application.

It can run on your laptop, an EC2 instance, a CI/CD runner or a centralized automation platform.

```text
Engineer / CI-CD Pipeline
           |
           v
     Terraform CLI
           |
           v
    Terraform Provider
           |
           v
       Cloud API
           |
           v
    Cloud Infrastructure
```

Terraform does not need to remain running after infrastructure creation.

For example, if Terraform creates an EC2 instance and you shut down the laptop from which Terraform was executed, the EC2 instance continues running.

Terraform is not continuously monitoring the infrastructure by default.

Centralized platforms such as HCP Terraform provide remote execution, collaboration, policy enforcement and other management capabilities.

---

# 5. Terraform Architecture

Terraform has several important components.

```text
              Configuration Files
                   (*.tf)
                     |
                     v
              Terraform Core
              /            \
             /              \
      State Backend       Providers
             |                |
             v                v
       Terraform State     Cloud APIs
                              |
                              v
                       Actual Resources
```

| Component | Responsibility |
|---|---|
| Terraform CLI | Accepts commands from the engineer |
| Terraform Core | Processes configuration and builds execution plans |
| Providers | Communicate with external platforms |
| Resources | Represent infrastructure objects |
| State | Maps configuration to managed infrastructure |
| Backend | Determines where state is stored |
| Modules | Organize reusable infrastructure |
| Registry | Distributes providers and modules |

---

# 6. How Does Terraform Communicate With AWS?

Terraform does not normally SSH into AWS servers to create infrastructure.

It communicates with AWS APIs over HTTPS.

For example, when creating an EC2 instance:

```text
Terraform Configuration
          |
          v
Terraform Core
          |
          v
AWS Provider
          |
          v
AWS API Request (RunInstances)
          |
          v
AWS IAM Authentication and Authorization
          |
          v
EC2 Service
          |
          v
Virtual Machine Created
```

The AWS provider uses AWS credentials to authenticate and signs API requests using AWS Signature Version 4.

Some examples of AWS API operations are:

| Terraform operation | Example AWS API |
|---|---|
| Create EC2 instance | RunInstances |
| Read EC2 information | DescribeInstances |
| Stop EC2 instance | StopInstances |
| Delete EC2 instance | TerminateInstances |
| Create VPC | CreateVpc |
| Create subnet | CreateSubnet |
| Create S3 bucket | CreateBucket |
| Create IAM user | CreateUser |

The actual API operations depend on the resource, provider version and requested changes.

Terraform is effectively automating many of the same underlying API operations that the AWS console performs.

---

# 7. Terraform Providers

A provider is a plugin that enables Terraform to communicate with an external platform.

```text
                 Terraform Core
                       |
       ---------------------------------
       |               |               |
  AWS Provider    Azure Provider    GCP Provider
       |               |               |
    AWS APIs       Azure APIs       GCP APIs
```

Example:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Azure example:

```hcl
provider "azurerm" {
  features {}
}
```

Kubernetes example:

```hcl
provider "kubernetes" {
  config_path = "~/.kube/config"
}
```

Terraform Core does not independently know how to create an EC2 instance, an Azure virtual machine or a Kubernetes deployment.

The provider implements the platform-specific functionality.

Providers are available through the [Terraform Registry](https://registry.terraform.io/?utm_source=chatgpt.com).

---

# 8. Declarative vs Imperative Infrastructure

Terraform uses a primarily declarative approach.

## Imperative approach

You specify the operations that should be performed.

```bash
aws ec2 run-instances \
  --image-id ami-xxxxxxxxxxxxxxxxx \
  --instance-type t3.micro \
  --count 1
```

You are telling AWS to execute a particular operation.

Running this command repeatedly can create additional instances.

## Declarative approach

You describe the desired infrastructure.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"
}
```

Terraform determines the operations required to reach that desired state.

If the instance already exists and matches the configuration, Terraform normally does not create another one.

| Imperative | Declarative |
|---|---|
| How to perform an operation | What the final result should be |
| Commands and sequences | Desired configuration |
| AWS CLI and shell scripts | Terraform and Kubernetes manifests |
| Engineer manages execution logic | Tool determines required changes |

This is one of the similarities between Terraform and Kubernetes.

---

# 9. Installing Terraform on Ubuntu 24.04

We will use the HashiCorp APT repository instead of downloading an arbitrary older Terraform binary.

```bash
sudo apt update

sudo apt install -y \
  wget \
  gpg \
  ca-certificates \
  lsb-release
```

Download the repository signing key:

```bash
wget -O- https://apt.releases.hashicorp.com/gpg \
  | sudo gpg --dearmor \
  -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

Configure the repository:

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

Install Terraform:

```bash
sudo apt update
sudo apt install -y terraform
```

Verify:

```bash
terraform version
```

### Command explanation

| Command or flag | Purpose |
|---|---|
| `apt update` | Refreshes package information |
| `apt install` | Installs packages |
| `-y` | Automatically confirms installation |
| `wget -O-` | Downloads content to standard output |
| `gpg --dearmor` | Converts the signing key to binary keyring format |
| `lsb_release -cs` | Displays the Linux distribution codename |
| `tee` | Writes output to a file |
| `terraform version` | Displays the installed Terraform version |

Official installation reference: [Install Terraform](https://developer.hashicorp.com/terraform/install?utm_source=chatgpt.com).

---

# 10. AWS Authentication in Terraform

Before Terraform can create AWS resources, it needs valid AWS credentials.

There are several ways to provide credentials.

| Method | Suitable scenario |
|---|---|
| AWS CLI named profile | Local development and training |
| Environment variables | Temporary automation |
| EC2 IAM role | Terraform running on EC2 |
| AWS IAM Identity Center | Enterprise engineer access |
| OIDC federation | GitHub Actions and CI/CD |
| AssumeRole | Cross-account infrastructure management |
| Hardcoded credentials | Avoid |

## Method 1: AWS CLI profile

Configure a profile:

```bash
aws configure --profile terraform-lab
```

Enter:

```text
AWS Access Key ID: <your-access-key>
AWS Secret Access Key: <your-secret-key>
Default region name: us-east-1
Default output format: json
```

Verify the identity:

```bash
aws sts get-caller-identity --profile terraform-lab
```

Example output:

```json
{
  "UserId": "AIDAEXAMPLE",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/syne-user-1"
}
```

Terraform provider configuration:

```hcl
provider "aws" {
  region  = "us-east-1"
  profile = "terraform-lab"
}
```

AWS CLI typically stores these settings in:

```text
~/.aws/
├── config
└── credentials
```

The AWS provider can use these files.

## Method 2: Environment variables

```bash
export AWS_PROFILE="terraform-lab"
export AWS_DEFAULT_REGION="us-east-1"
```

The provider can then be simplified:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

## Method 3: EC2 IAM role

```text
EC2 Instance
     |
     v
Attached IAM Role
     |
     v
Temporary AWS Credentials
     |
     v
Terraform AWS Provider
     |
     v
AWS APIs
```

The provider obtains temporary credentials through the EC2 instance metadata service.

There is no need to manually store long-lived access keys on the server.

## Method 4: GitHub Actions OIDC

```text
GitHub Actions
      |
      v
OIDC Identity Token
      |
      v
AWS STS
      |
      v
Temporary IAM Role Credentials
      |
      v
Terraform
      |
      v
AWS Infrastructure
```

This is generally preferable to storing permanent AWS access keys as GitHub secrets.

**Authentication identifies Terraform's AWS identity. Authorization determines which resources that identity can manage.**

Terraform cannot bypass IAM permissions.

---

# 11. Terraform Configuration Language — HCL

Terraform uses HashiCorp Configuration Language, commonly called HCL.

Example:

```hcl
resource "aws_instance" "web" {
  instance_type = "t3.micro"

  tags = {
    Name        = "WebServer"
    Environment = "Development"
  }
}
```

## Understanding the syntax

```hcl
resource "aws_instance" "web" {
```

| Part | Meaning |
|---|---|
| `resource` | Type of configuration block |
| `aws_instance` | Resource type provided by AWS provider |
| `web` | Local Terraform resource name |
| `{ }` | Contains configuration arguments |
| `instance_type` | Resource argument |
| `"t3.micro"` | Argument value |

The Terraform resource address is:

```text
aws_instance.web
```

This is different from the AWS instance name and AWS instance ID.

---

# 12. Terraform File Structure

A typical Terraform project looks like this:

```text
terraform-project/
├── main.tf
├── providers.tf
├── versions.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── backend.tf
├── .gitignore
└── modules/
```

| File | Purpose |
|---|---|
| `main.tf` | Main infrastructure resources |
| `providers.tf` | Provider configuration |
| `versions.tf` | Terraform and provider version requirements |
| `variables.tf` | Input variable definitions |
| `outputs.tf` | Output definitions |
| `terraform.tfvars` | Input variable values |
| `backend.tf` | State storage configuration |
| `.gitignore` | Files excluded from Git |
| `modules/` | Reusable infrastructure components |

These filenames are organizational conventions.

Terraform loads the `.tf` files in the current module together.

It does not execute `main.tf` first and `variables.tf` second like a shell script.

---

# 13. Practical Lab 1 — Create Your First EC2 Instance

## Step 1: Create the project directory

```bash
mkdir -p ~/terraform-labs/lab1
cd ~/terraform-labs/lab1
```

## Step 2: Create versions.tf

```hcl
terraform {
  required_version = ">= 1.10, < 2.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

### Understanding version constraints

| Constraint | Meaning |
|---|---|
| `= 6.0.0` | Exactly version 6.0.0 |
| `>= 6.0` | Version 6.0 or newer |
| `~> 6.0` | Compatible 6.x releases |
| `~> 6.0.0` | Compatible 6.0.x releases |
| `< 7.0` | Versions below 7.0 |

Version constraints help prevent unexpected breaking changes.

## Step 3: Create providers.tf

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Select your configured profile:

```bash
export AWS_PROFILE="terraform-lab"
```

## Step 4: Create main.tf

Instead of hardcoding an AMI ID, we can dynamically discover an Ubuntu 24.04 AMI.

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  root_block_device {
    volume_size = 10
    volume_type = "gp3"
    encrypted   = true
  }

  metadata_options {
    http_tokens = "required"
  }

  tags = {
    Name        = "Terraform-WebServer"
    Environment = "Training"
    ManagedBy   = "Terraform"
  }
}
```

This example assumes a usable default VPC and subnet exist in the AWS region. It does not configure SSH access.

## Step 5: Create outputs.tf

```hcl
output "instance_id" {
  value = aws_instance.web.id
}

output "private_ip" {
  value = aws_instance.web.private_ip
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

---

# 14. Terraform Workflow

The standard Terraform workflow is:

```text
Write Configuration
         |
         v
 terraform init
         |
         v
 terraform fmt
         |
         v
terraform validate
         |
         v
 terraform plan
         |
         v
 Review Changes
         |
         v
 terraform apply
         |
         v
 Infrastructure Created
         |
         v
 terraform destroy
   (when required)
```

## terraform init

```bash
terraform init
```

Initializes the working directory, installs required providers, initializes the backend and downloads referenced modules.

It creates files such as:

```text
.terraform/
.terraform.lock.hcl
```

It does not create the EC2 instance.

## terraform fmt

```bash
terraform fmt
```

Automatically formats Terraform configuration files.

```bash
terraform fmt -recursive
```

The `-recursive` flag also formats configuration files in subdirectories.

## terraform validate

```bash
terraform validate
```

Checks configuration syntax and internal consistency.

It does not guarantee that AWS permissions, quotas or resource availability will allow deployment.

## terraform plan

```bash
terraform plan
```

Determines what changes are required.

Example:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

Terraform can perform read-only API operations during planning.

Save a plan:

```bash
terraform plan -out=tfplan
```

Inspect it:

```bash
terraform show tfplan
```

## terraform apply

```bash
terraform apply tfplan
```

Executes the saved plan.

Alternatively:

```bash
terraform apply
```

Terraform generates a plan and asks for confirmation.

```bash
terraform apply -auto-approve
```

The `-auto-approve` flag skips interactive confirmation. Avoid using it casually against production environments.

## terraform destroy

```bash
terraform destroy
```

Creates and applies a plan to delete managed infrastructure.

Use it only after verifying the resources that will be removed.

---

# 15. What Happens Internally During terraform apply?

Suppose you execute:

```bash
terraform apply
```

Terraform performs operations conceptually similar to these:

```text
1. Load configuration files
           |
2. Load providers and backend
           |
3. Read existing Terraform state
           |
4. Read actual infrastructure through APIs
           |
5. Compare desired and observed infrastructure
           |
6. Build dependency graph and execution plan
           |
7. Obtain approval
           |
8. Execute required provider operations
           |
9. Record resulting infrastructure in state
           |
10. Display results and outputs
```

Terraform can execute independent resource operations in parallel.

If one resource depends on another, Terraform respects the dependency graph.

Terraform apply is not an all-or-nothing database transaction. If some operations succeed and others fail, the successful changes may remain.

---

# 16. Terraform State — The Most Important Concept

Terraform state records information about the infrastructure managed by Terraform.

By default, local state is stored in:

```text
terraform.tfstate
```

Suppose our configuration contains:

```hcl
resource "aws_instance" "web" {
  instance_type = "t3.micro"
  ami           = data.aws_ami.ubuntu.id
}
```

AWS creates an instance with ID:

```text
i-0123456789abcdef0
```

Terraform state records the relationship:

```text
Terraform Resource Address        AWS Resource ID

aws_instance.web          --->    i-0123456789abcdef0
```

State also contains resource attributes and metadata.

## Why is state required?

Suppose there are 100 EC2 instances in your AWS account.

When Terraform sees:

```hcl
resource "aws_instance" "web" {
```

How does it know which of those 100 instances it manages?

Terraform uses state to associate the configuration address with the actual infrastructure object.

```text
Configuration          State                 AWS

aws_instance.web  -->  i-0123456789abcdef0 --> EC2 Instance
```

Terraform uses three sources of information:

| Source | Meaning |
|---|---|
| Configuration | Desired infrastructure |
| State | Recorded mapping and infrastructure attributes |
| Provider API | Observed infrastructure |

State is not simply a backup of configuration files.

---

# 17. What Happens If Terraform State Is Deleted?

Suppose Terraform creates an EC2 instance.

You then delete:

```text
terraform.tfstate
```

The EC2 instance continues running.

However, Terraform may no longer know that it manages that instance.

If you run:

```bash
terraform plan
```

Terraform may propose creating a new EC2 instance.

This can cause duplicate infrastructure and unnecessary cloud charges.

Recovery options include restoring a state backup, restoring a previous remote state version or importing the existing resources.

**Never delete a Terraform state file simply to resolve a Terraform error.**

---

# 18. Terraform State Commands

List managed resources:

```bash
terraform state list
```

Example:

```text
data.aws_ami.ubuntu
aws_instance.web
```

Inspect a resource:

```bash
terraform state show aws_instance.web
```

Display the current state:

```bash
terraform show
```

Retrieve state as JSON:

```bash
terraform show -json
```

Remove a resource from Terraform management:

```bash
terraform state rm aws_instance.web
```

This removes the association from state. It does not terminate the EC2 instance.

Rename a resource address in state:

```bash
terraform state mv \
  aws_instance.web \
  aws_instance.application
```

For configuration refactoring, a declarative `moved` block is often preferable:

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.application
}
```

The resource declaration must also be renamed accordingly.

State commands should be used carefully because they modify Terraform's understanding of infrastructure.

---

# 19. Terraform Resources vs Data Sources

These are two different concepts.

## Resource

Used to manage an infrastructure object.

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

## Data source

Used to retrieve information.

```hcl
data "aws_vpc" "default" {
  default = true
}
```

Use the retrieved information:

```hcl
output "vpc_id" {
  value = data.aws_vpc.default.id
}
```

| Resource | Data source |
|---|---|
| Manages infrastructure | Reads information |
| Can create, update and delete | Does not manage the object's lifecycle |
| `resource` block | `data` block |
| Example: Create EC2 | Example: Find an AMI |
| Example: Create VPC | Example: Read an existing VPC |

### Real-world example

The networking team manages the production VPC.

The application team needs to create EC2 instances inside that VPC.

Instead of creating another VPC, the application team's Terraform configuration uses a data source to retrieve the existing VPC and subnet information.

---

# 20. Terraform Variables

Variables make configurations reusable.

Create `variables.tf`:

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
}
```

Use the variables:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  tags = {
    Name        = "ApplicationServer"
    Environment = var.environment
  }
}
```

Create `terraform.tfvars`:

```hcl
instance_type = "t3.medium"
environment   = "training"
```

Terraform uses the supplied values.

This allows the same configuration to create infrastructure for multiple environments.

---

# 21. Terraform Variable Data Types

| Type | Example |
|---|---|
| `string` | `"t3.micro"` |
| `number` | `10` |
| `bool` | `true` |
| `list(string)` | `["dev", "test"]` |
| `set(string)` | Unique string values |
| `map(string)` | `{ Name = "web" }` |
| `object` | Structured configuration |
| `tuple` | Fixed sequence of typed values |

Example:

```hcl
variable "instance_config" {
  type = object({
    instance_type = string
    volume_size   = number
    encrypted     = bool
  })

  default = {
    instance_type = "t3.micro"
    volume_size   = 10
    encrypted     = true
  }
}
```

Access individual values:

```hcl
var.instance_config.instance_type
var.instance_config.volume_size
var.instance_config.encrypted
```

---

# 22. Variable Validation

For your restricted AWS training environment, we can prevent participants from selecting unsupported instance types.

```hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"

  validation {
    condition = contains(
      ["t3.micro", "t3.medium"],
      var.instance_type
    )

    error_message = "Only t3.micro and t3.medium are allowed."
  }
}
```

If someone enters:

```hcl
instance_type = "m5.large"
```

Terraform rejects the invalid input.

However, this is configuration-level validation.

AWS IAM policies must still enforce the actual instance type and region restrictions because users could modify the Terraform configuration.

---

# 23. Different Ways to Provide Variables

Terraform supports multiple input methods.

| Method | Example |
|---|---|
| Default value | `default = "t3.micro"` |
| Command-line argument | `-var="instance_type=t3.medium"` |
| Variable file | `terraform.tfvars` |
| Custom variable file | `production.tfvars` |
| Environment variable | `TF_VAR_instance_type` |
| Interactive input | Terraform prompts for a value |

Example:

```bash
terraform plan \
  -var="instance_type=t3.medium"
```

Using a custom variable file:

```bash
terraform plan -var-file="production.tfvars"
```

Using an environment variable:

```bash
export TF_VAR_instance_type="t3.medium"
```

Environment-specific files might look like:

```text
environments/
├── development.tfvars
├── testing.tfvars
└── production.tfvars
```

Remember that different variable files alone do not create separate Terraform states.

---

# 24. Local Values

Local values are reusable expressions within a Terraform module.

```hcl
locals {
  project_name = "banking-app"

  common_tags = {
    Project     = local.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

Use them:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  tags = merge(
    local.common_tags,
    {
      Name = "WebServer"
    }
  )
}
```

| Variables | Locals |
|---|---|
| Input supplied to a module | Value calculated inside a module |
| Can be supplied by users | Not directly overridden by users |
| Accessed using `var` | Accessed using `local` |

---

# 25. Terraform Outputs

Outputs expose useful information after deployment.

```hcl
output "instance_id" {
  description = "Created EC2 instance ID"
  value       = aws_instance.web.id
}

output "private_ip" {
  value = aws_instance.web.private_ip
}
```

Retrieve all outputs:

```bash
terraform output
```

Retrieve one output:

```bash
terraform output private_ip
```

Retrieve the raw value:

```bash
terraform output -raw private_ip
```

Retrieve JSON:

```bash
terraform output -json
```

Outputs are useful when integrating Terraform with Ansible, shell scripts and CI/CD pipelines.

For example:

```bash
SERVER_IP=$(terraform output -raw private_ip)

echo "$SERVER_IP"
```

A configuration management tool can then use that IP address to configure the server.

---

# 26. Resource Dependencies

Suppose we create a VPC, a subnet and an EC2 instance.

```text
VPC
 |
 v
Subnet
 |
 v
EC2 Instance
```

The subnet cannot be created before the VPC.

The EC2 instance cannot use the subnet before it exists.

## Implicit dependencies

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

Terraform detects that the subnet references the VPC.

It automatically creates the VPC first.

## Explicit dependencies

```hcl
depends_on = [
  aws_vpc.main
]
```

Use `depends_on` when a dependency exists but cannot be inferred from resource references.

Avoid unnecessary explicit dependencies because they can reduce parallelism and make planning more conservative.

## Dependency graph

```bash
terraform graph
```

To visualize it using Graphviz:

```bash
sudo apt install -y graphviz

terraform graph | dot -Tsvg > graph.svg
```

Terraform internally uses a dependency graph to determine execution order.

---

# 27. Creating Multiple Resources Using count

Suppose we need three EC2 instances.

```hcl
resource "aws_instance" "web" {
  count = 3

  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name = "WebServer-${count.index + 1}"
  }
}
```

Terraform creates:

```text
aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
```

AWS names:

```text
WebServer-1
WebServer-2
WebServer-3
```

The `count.index` starts at zero.

This is similar to using a loop in shell scripting.

A limitation is that index-based resource identities can become problematic when managing changing lists of distinct resources.

---

# 28. Creating Multiple Resources Using for_each

`for_each` is useful when resources have distinct identities.

```hcl
variable "servers" {
  type = map(string)

  default = {
    frontend = "t3.micro"
    backend  = "t3.medium"
    worker   = "t3.micro"
  }
}
```

Create instances:

```hcl
resource "aws_instance" "server" {
  for_each = var.servers

  ami           = data.aws_ami.ubuntu.id
  instance_type = each.value

  tags = {
    Name = each.key
  }
}
```

Terraform resource addresses:

```text
aws_instance.server["frontend"]
aws_instance.server["backend"]
aws_instance.server["worker"]
```

| count | for_each |
|---|---|
| Index-based identity | Key-based identity |
| Suitable for identical resources | Suitable for individually named resources |
| `count.index` | `each.key` and `each.value` |
| List changes can shift indexes | Stable keys preserve identity |

For named application servers, `for_each` is generally a better choice.

---

# 29. Conditional Expressions

Terraform supports conditional expressions.

```hcl
instance_type = var.environment == "production" ? "t3.medium" : "t3.micro"
```

This means:

```text
If environment is production:
    Use t3.medium
Otherwise:
    Use t3.micro
```

Conditionally create a resource:

```hcl
variable "create_server" {
  type    = bool
  default = true
}

resource "aws_instance" "optional" {
  count = var.create_server ? 1 : 0

  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

When the variable is false, the desired number of instances is zero.

Changing it from true to false can therefore destroy the managed instance.

---

# 30. Terraform Functions

Terraform provides built-in functions for manipulating values.

| Function | Purpose |
|---|---|
| `length()` | Count elements or characters |
| `contains()` | Check collection membership |
| `upper()` | Convert text to uppercase |
| `lower()` | Convert text to lowercase |
| `merge()` | Combine maps |
| `lookup()` | Retrieve a map value |
| `split()` | Split a string |
| `join()` | Join strings |
| `file()` | Read a file |
| `templatefile()` | Render a template |
| `jsonencode()` | Convert a value to JSON |
| `yamlencode()` | Convert a value to YAML |
| `cidrsubnet()` | Calculate a subnet CIDR |
| `toset()` | Convert a collection into a set |

Example:

```hcl
locals {
  subnet_cidr = cidrsubnet("10.0.0.0/16", 8, 1)
}
```

Result:

```text
10.0.1.0/24
```

You can experiment with functions using:

```bash
terraform console
```

Then enter:

```hcl
upper("terraform")
```

Result:

```text
"TERRAFORM"
```

Exit using:

```text
exit
```

---

# 31. Terraform Modules

Modules are reusable collections of Terraform configuration.

Consider an organization with 20 application teams.

Every team requires an EC2 instance with encryption, standard tags, security settings and approved instance types.

Instead of writing the same configuration 20 times, we create a reusable module.

```text
terraform-project/
├── main.tf
├── providers.tf
├── versions.tf
└── modules/
    └── ec2/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## Child module: modules/ec2/variables.tf

```hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type = string
}

variable "server_name" {
  type = string
}
```

## Child module: modules/ec2/main.tf

```hcl
resource "aws_instance" "server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  root_block_device {
    encrypted   = true
    volume_type = "gp3"
  }

  metadata_options {
    http_tokens = "required"
  }

  tags = {
    Name      = var.server_name
    ManagedBy = "Terraform"
  }
}
```

## Child module: modules/ec2/outputs.tf

```hcl
output "instance_id" {
  value = aws_instance.server.id
}
```

## Root module: main.tf

```hcl
module "frontend" {
  source = "./modules/ec2"

  ami_id        = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  server_name   = "Frontend"
}

module "backend" {
  source = "./modules/ec2"

  ami_id        = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"
  server_name   = "Backend"
}
```

Retrieve module output:

```hcl
output "frontend_id" {
  value = module.frontend.instance_id
}
```

After adding modules:

```bash
terraform init
terraform plan
terraform apply
```

The directory from which Terraform is executed is the root module. Modules called by it are child modules.

Modules can be distributed through Git repositories, private registries and the public Terraform Registry.

---

# 32. Terraform Lifecycle Management

Terraform provides lifecycle rules that influence resource management.

## prevent_destroy

```hcl
lifecycle {
  prevent_destroy = true
}
```

Useful for critical databases and other infrastructure where accidental deletion would be damaging.

It is not a complete deletion protection mechanism. Removing the resource configuration also removes this lifecycle rule.

## create_before_destroy

```hcl
lifecycle {
  create_before_destroy = true
}
```

When replacement is necessary, Terraform attempts to create the new resource before deleting the old resource.

Useful for reducing downtime where resource naming, quotas and architecture allow it.

## ignore_changes

```hcl
lifecycle {
  ignore_changes = [
    tags["LastUpdated"]
  ]
}
```

Useful when a particular attribute is intentionally managed by another system.

It should not be used indiscriminately because it can hide unwanted configuration drift.

---

# 33. Understanding Terraform Plan Symbols

| Symbol | Meaning |
|---|---|
| `+` | Create |
| `-` | Destroy |
| `~` | Update in place |
| `-/+` | Destroy and then create replacement |
| `+/-` | Create replacement and then destroy |
| `<=` | Read data source during apply |

Example:

```text
~ resource "aws_instance" "web" {
    ~ instance_type = "t3.micro" -> "t3.medium"
  }
```

An update in place does not necessarily mean zero downtime.

For example, changing an EC2 instance type may require stopping and restarting the instance.

Changing the AMI will generally require replacing the instance.

Always review the plan before applying infrastructure changes.

---

# 34. Infrastructure Drift

Infrastructure drift occurs when actual infrastructure changes outside Terraform.

Suppose Terraform defines:

```hcl
instance_type = "t3.micro"
```

An administrator manually changes the EC2 instance to `t3.medium` through the AWS console.

```text
Terraform Configuration : t3.micro
Actual AWS Infrastructure: t3.medium
```

When you execute:

```bash
terraform plan
```

Terraform may detect the difference and propose changing the instance back to `t3.micro`.

If the manual change was intentional, update the Terraform configuration accordingly.

## Refresh-only mode

```bash
terraform plan -refresh-only
```

Shows changes required to synchronize recorded state with observed infrastructure without proposing normal configuration changes.

```bash
terraform apply -refresh-only
```

Updates state after approval.

This does not automatically rewrite your `.tf` configuration.

### SRE use case

A scheduled CI/CD job can run Terraform plans to identify unexpected infrastructure changes and alert the infrastructure team.

---

# 35. Importing Existing Infrastructure

Suppose an EC2 instance was created manually.

You now want Terraform to manage it.

```text
Existing EC2 Instance
         |
         v
Terraform Import
         |
         v
Terraform State
         |
         v
Managed Infrastructure
```

Define a corresponding resource:

```hcl
resource "aws_instance" "existing" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"
}
```

## Traditional import command

```bash
terraform import \
  aws_instance.existing \
  i-0123456789abcdef0
```

## Declarative import block

```hcl
import {
  to = aws_instance.existing
  id = "i-0123456789abcdef0"
}
```

Then:

```bash
terraform plan
terraform apply
```

Terraform also supports generating configuration for supported import workflows:

```bash
terraform plan -generate-config-out=generated.tf
```

Generated configuration should be reviewed and refined.

Import does not automatically guarantee that the configuration matches the existing resource.

Always run a plan afterward to identify unwanted changes.

---

# 36. Local State vs Remote State

By default, Terraform stores state locally.

```text
Engineer Laptop
      |
      v
terraform.tfstate
```

This creates collaboration problems.

Suppose two engineers independently manage the same infrastructure using separate state files.

They may create duplicate resources or make conflicting changes.

## Remote state architecture

```text
Engineer A ----\
                \
Engineer B ------> Shared Remote State
                /        |
CI/CD Runner --/         |
                         v
                   AWS Infrastructure
```

Remote state allows authorized Terraform executions to use a shared state location.

| Local state | Remote state |
|---|---|
| Stored on local filesystem | Stored in a remote backend |
| Suitable for individual labs | Suitable for teams |
| Vulnerable to local file loss | Can support versioning and recovery |
| Local locking | Backend-dependent distributed locking |
| Difficult to share securely | Centralized access management |

---

# 37. Terraform Backend Using AWS S3

For an AWS environment, S3 is a common Terraform state backend.

```text
Terraform
    |
    |--- AWS Provider ---> EC2 / VPC / RDS
    |
    |--- S3 Backend -----> Terraform State
```

The backend and provider are separate components.

The provider manages infrastructure.

The backend stores Terraform state.

## Prerequisites

An authorized administrator should create an S3 bucket with versioning, encryption, blocked public access and restricted IAM permissions.

The bucket must exist before initializing the backend.

Create `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket       = "your-company-terraform-state"
    key          = "training/lab1/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Initialize or migrate local state:

```bash
terraform init -migrate-state
```

### Backend arguments

| Argument | Purpose |
|---|---|
| `bucket` | S3 bucket name |
| `key` | State object path |
| `region` | AWS region |
| `encrypt` | Enables server-side encryption for state |
| `use_lockfile` | Enables S3-based state locking |

Modern Terraform versions support native S3 state locking. DynamoDB-based locking is deprecated in the S3 backend.

For your training environment, this exercise should be performed after the EC2 exercises using an appropriately authorized trainer identity, because participants have restricted AWS permissions.

Official reference: [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com).

---

# 38. Terraform State Locking

Suppose two engineers run `terraform apply` at the same time.

Without proper coordination, both could attempt to modify the same infrastructure and state.

State locking helps prevent concurrent state-writing operations.

```text
Engineer A
    |
    v
Acquire State Lock
    |
    v
Modify Infrastructure
    |
    v
Update State
    |
    v
Release Lock

Engineer B waits or receives a lock error.
```

Specify a lock waiting duration:

```bash
terraform apply -lock-timeout=5m
```

Force-unlock an abandoned lock:

```bash
terraform force-unlock LOCK_ID
```

Only force-unlock after verifying that no active Terraform operation owns the lock.

Do not routinely disable locking with `-lock=false`.

State locking does not prevent someone from modifying infrastructure manually through the AWS console.

---

# 39. Terraform Workspaces

Terraform CLI workspaces allow separate state instances for the same configuration and backend.

List workspaces:

```bash
terraform workspace list
```

Create a workspace:

```bash
terraform workspace new development
```

Create another:

```bash
terraform workspace new testing
```

Switch:

```bash
terraform workspace select development
```

Display the current workspace:

```bash
terraform workspace show
```

Reference it in configuration:

```hcl
tags = {
  Environment = terraform.workspace
}
```

```text
Same Terraform Configuration
            |
      -----------------
      |       |       |
     Dev     Test    Prod
      |       |       |
   State A State B State C
```

CLI workspaces are useful for simple environments and temporary deployments.

For enterprise production environments, separate root configurations, backend locations, IAM roles and AWS accounts often provide stronger isolation.

HCP Terraform workspaces are a broader concept than Terraform CLI workspaces.

---

# 40. Terraform and Shell Scripting

Terraform provisions infrastructure. Shell scripting can configure the operating system or applications.

We can combine both using EC2 user data.

Create `install-nginx.sh`:

```bash
#!/bin/bash

set -euo pipefail

apt-get update
apt-get install -y nginx

systemctl enable --now nginx

echo "Server provisioned using Terraform" \
  > /var/www/html/index.html
```

Terraform configuration:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  user_data = file("${path.module}/install-nginx.sh")

  tags = {
    Name = "NginxServer"
  }
}
```

Architecture:

```text
Terraform
    |
    v
AWS API
    |
    v
EC2 Instance Created
    |
    v
cloud-init Processes User Data
    |
    v
Shell Script Executes
    |
    v
Nginx Installed
```

Terraform does not execute this script directly on the EC2 instance. The instance's cloud-init service processes it during initialization.

Check execution on the instance:

```bash
sudo cloud-init status --long
```

```bash
sudo tail -n 100 /var/log/cloud-init-output.log
```

Terraform apply can complete before cloud-init finishes.

To access Nginx remotely, you also need appropriate networking and security group rules.

---

# 41. Terraform Provisioners

Terraform supports provisioners such as `local-exec` and `remote-exec`.

## local-exec

Executes a command on the machine running Terraform.

```hcl
provisioner "local-exec" {
  command = "echo Instance created: ${self.id}"
}
```

## remote-exec

Executes commands on a remote resource using a configured connection, such as SSH.

```hcl
provisioner "remote-exec" {
  inline = [
    "sudo apt-get update",
    "sudo apt-get install -y nginx"
  ]
}
```

A remote-exec provisioner also requires a suitable connection configuration and network access.

Provisioners are generally considered a last resort.

Better alternatives include:

| Requirement | Preferred tool |
|---|---|
| Initial EC2 configuration | cloud-init / user data |
| Operating system configuration | Ansible |
| Preconfigured machine images | Packer |
| Containerized applications | Docker |
| Container orchestration | Kubernetes |
| AWS remote management | Systems Manager |

Terraform should primarily manage infrastructure lifecycle rather than become a general-purpose configuration management system.

---

# 42. Terraform vs Ansible

This is one of the most important distinctions in DevOps.

Suppose you need five application servers running Nginx.

Terraform creates the servers.

Ansible configures the servers.

```text
Terraform
    |
    v
Create EC2 Instances
    |
    v
Retrieve IP Addresses
    |
    v
Ansible
    |
    v
Connect Through SSH
    |
    v
Install Nginx
    |
    v
Deploy Application
```

| Feature | Terraform | Ansible |
|---|---|---|
| Primary purpose | Infrastructure lifecycle | Configuration management |
| Language | HCL | YAML |
| Communication | Provider APIs | SSH, WinRM and APIs |
| Persistent infrastructure state | Yes | Generally no equivalent state file |
| Create EC2 instances | Yes | Yes |
| Install packages | Possible, not primary purpose | Yes |
| Configure Linux users | Not primary purpose | Yes |
| Manage cloud networking | Excellent | Possible |
| Manage application configuration | Limited | Excellent |
| Delete managed infrastructure | Native lifecycle | Requires appropriate tasks |

They overlap in some capabilities, but they are commonly used together.

---

# 43. Terraform and Kubernetes

Terraform can create the infrastructure required to run Kubernetes.

For a self-managed kubeadm cluster:

```text
Terraform
    |
    v
Create EC2 Instances
    |
    v
Ansible / Shell Scripts
    |
    v
Install containerd
Install kubeadm
Install kubelet
Install kubectl
    |
    v
Initialize Control Plane
    |
    v
Join Worker Nodes
    |
    v
Kubernetes Cluster
```

For managed Kubernetes:

```text
Terraform
    |
    v
Create VPC and Subnets
    |
    v
Create IAM Roles
    |
    v
Create EKS Cluster
    |
    v
Create Node Groups
    |
    v
Deploy Applications
```

Terraform can also manage Kubernetes resources using the Kubernetes and Helm providers.

However, for continuous application delivery, GitOps tools such as Argo CD and Flux are often better suited.

| Tool | Responsibility |
|---|---|
| Terraform | Provision Kubernetes infrastructure |
| Ansible | Configure self-managed Kubernetes nodes |
| kubeadm | Bootstrap Kubernetes |
| containerd | Run containers |
| Kubernetes | Orchestrate containers |
| Helm | Package Kubernetes applications |
| Argo CD | Continuous GitOps application delivery |

---

# 44. Terraform in CI/CD Pipelines

In a production organization, engineers should not routinely apply production Terraform changes from their laptops.

A controlled CI/CD workflow is preferable.

```text
Developer Changes Terraform Files
              |
              v
          Git Commit
              |
              v
          Pull Request
              |
              v
       Formatting Checks
              |
              v
     Configuration Validation
              |
              v
        Security Scanning
              |
              v
        Terraform Plan
              |
              v
        Peer Review
              |
              v
       Production Approval
              |
              v
        Terraform Apply
              |
              v
      Infrastructure Updated
```

Common tools:

| Tool | Purpose |
|---|---|
| GitHub | Version control |
| GitHub Actions | CI/CD automation |
| TFLint | Terraform linting |
| Checkov | IaC security scanning |
| Trivy | IaC misconfiguration scanning |
| OPA / Conftest | Policy enforcement |
| Sentinel | Policy as Code in supported HashiCorp workflows |
| HCP Terraform | Centralized Terraform workflows |
| Atlantis | Pull-request-driven Terraform automation |

A production pipeline should use protected environments, temporary credentials, reviewed plans and appropriate state locking.

---

# 45. Terraform Security Best Practices

Terraform configuration and state may contain sensitive infrastructure information.

Consider:

```hcl
variable "database_password" {
  type      = string
  sensitive = true
}
```

The `sensitive` argument hides the value from many normal CLI displays.

It does not automatically encrypt the value or prevent it from being stored in state.

For supported resources and workflows, newer Terraform features such as ephemeral values and write-only arguments can help avoid persisting certain secrets.

## Recommended practices

| Area | Recommendation |
|---|---|
| AWS credentials | Use IAM roles and temporary credentials |
| State | Use encrypted remote state |
| State access | Apply least-privilege IAM permissions |
| Secrets | Use Secrets Manager or Vault |
| Git | Never commit credentials or state |
| Providers | Use reviewed providers and version constraints |
| CI/CD | Require approval for production changes |
| Networking | Avoid unnecessary public exposure |
| Auditing | Use CloudTrail and pipeline logs |
| Recovery | Enable state versioning and backups |
| Security scanning | Scan Terraform before deployment |

For a banking application, state access should be tightly controlled because state may expose private network architecture, database configuration, infrastructure identifiers and sensitive resource attributes.

---

# 46. Terraform .gitignore

Create a `.gitignore` file:

```gitignore
# Terraform working directory
**/.terraform/*

# State files
*.tfstate
*.tfstate.*

# Crash logs
crash.log
crash.*.log

# Variable files that may contain secrets
*.tfvars
*.tfvars.json

# Saved plans
tfplan
*.tfplan

# Local overrides
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# CLI configuration
.terraformrc
terraform.rc
```

Generally, commit:

```text
main.tf
variables.tf
outputs.tf
providers.tf
versions.tf
backend.tf
.terraform.lock.hcl
```

Do not commit sensitive state files or saved plan files.

Non-sensitive environment variable files can be version-controlled intentionally if organizational policy permits.

The `.terraform.lock.hcl` file should generally be committed for root configurations to maintain consistent provider selections.

---

# 47. Terraform Troubleshooting

Troubleshooting Terraform requires understanding which layer has failed.

```text
Terraform Configuration
          |
Terraform Core
          |
Provider
          |
Authentication
          |
Authorization
          |
Network
          |
Cloud API
          |
Actual Resource
```

## Common errors

| Error | Possible cause |
|---|---|
| `No valid credential sources found` | Missing AWS credentials |
| `InvalidClientTokenId` | Invalid or expired credentials |
| `UnauthorizedOperation` | Missing IAM permissions |
| `AccessDenied` | IAM or resource policy restriction |
| `InvalidAMIID.NotFound` | Incorrect AMI or region |
| `InvalidParameterValue` | Unsupported resource configuration |
| `InsufficientInstanceCapacity` | AWS capacity limitation |
| `VcpuLimitExceeded` | EC2 quota exceeded |
| `Unsupported argument` | Invalid argument or provider version mismatch |
| `Reference to undeclared resource` | Incorrect Terraform resource reference |
| `Error acquiring the state lock` | Concurrent operation or abandoned lock |
| `Backend initialization required` | Backend changed or not initialized |
| `Cycle` | Circular resource dependencies |

## Troubleshooting commands

Verify AWS identity:

```bash
aws sts get-caller-identity
```

Verify the selected profile:

```bash
aws configure list
```

Check Terraform version:

```bash
terraform version
```

Check provider requirements:

```bash
terraform providers
```

Validate configuration:

```bash
terraform validate
```

Inspect state:

```bash
terraform state list
```

Enable Terraform debug logging:

```bash
export TF_LOG=DEBUG

terraform plan
```

Disable debug logging:

```bash
unset TF_LOG
```

Write debug logs to a file:

```bash
export TF_LOG=DEBUG
export TF_LOG_PATH="./terraform-debug.log"

terraform plan
```

Terraform debug logs may contain sensitive information. Protect and sanitize them before sharing.

---

# 48. What Happens If Terraform Apply Fails Halfway?

Suppose Terraform needs to create five resources.

```text
VPC             SUCCESS
Subnet          SUCCESS
Security Group  SUCCESS
EC2 Instance    FAILED
Load Balancer   NOT CREATED
```

Terraform does not automatically roll back every successful resource.

Successfully created resources may remain in AWS and be recorded in state.

The correct approach is to inspect the error, inspect the current state, resolve the problem and generate another plan.

```bash
terraform state list
```

```bash
terraform plan
```

```bash
terraform apply
```

Terraform normally attempts to reconcile the remaining differences.

This is different from a database transaction that can be rolled back atomically.

---

# 49. Terraform Replacement and Recovery

Suppose an EC2 instance is unhealthy and you want Terraform to replace it.

```bash
terraform plan -replace="aws_instance.web"
```

After reviewing:

```bash
terraform apply -replace="aws_instance.web"
```

Terraform proposes replacing the resource even if its configuration has not changed.

This is preferable to the older deprecated `terraform taint` workflow.

Be careful when replacing stateful resources.

Replacing an EC2 instance can remove its root volume and locally stored data depending on its configuration.

Replacing a database can be significantly more destructive.

Terraform infrastructure recovery is not a substitute for application and database backups.

---

# 50. Terraform in a Real-World Banking Application

Consider a banking organization deploying a digital payment application.

```text
                        Customers
                            |
                         HTTPS
                            |
                     Load Balancer
                            |
                   Kubernetes Cluster
                   /        |        \
             Payment     Account    Auth
             Service     Service   Service
                   \        |        /
                            |
                     Oracle Database
                            |
                       Data Storage
```

Terraform can provision the underlying infrastructure.

| Infrastructure | Terraform responsibility |
|---|---|
| VPC | Network isolation |
| Public subnets | Load balancer placement |
| Private subnets | Application placement |
| Database subnets | Database isolation |
| Security groups | Network access control |
| IAM roles | Service permissions |
| EKS | Kubernetes infrastructure |
| RDS or EC2 | Database infrastructure |
| S3 | Storage and backups |
| KMS | Encryption key management |
| CloudWatch | Monitoring infrastructure |
| Load balancers | Traffic distribution |
| Route 53 | DNS management |

Other DevOps tools then manage different layers.

```text
Terraform      → Infrastructure provisioning
Packer         → Machine images
Ansible        → Operating system configuration
Shell Scripts  → Task automation
Docker         → Application packaging
Kubernetes     → Container orchestration
Helm           → Application packaging for Kubernetes
Argo CD        → GitOps application delivery
Prometheus     → Metrics collection
Grafana        → Visualization
Loki           → Log aggregation
Vault          → Secrets management
GitHub Actions → CI/CD automation
```

This is how Terraform fits into the larger DevOps and SRE ecosystem.

---

# 51. Terraform vs Other Infrastructure as Code Tools

| Feature | Terraform | OpenTofu | CloudFormation | Pulumi | Bicep |
|---|---|---|---|---|---|
| Platform | Multi-platform | Multi-platform | AWS | Multi-platform | Azure |
| Language | HCL | HCL | YAML/JSON | Python, TypeScript, Go and others | Bicep |
| State management | Terraform backend | OpenTofu backend | AWS managed | Pulumi backend | Azure managed deployment |
| Cloud portability | High | High | AWS-focused | High | Azure-focused |
| Licensing | BSL for modern Terraform | MPL 2.0 | AWS service | Open-source SDK and commercial services | MIT |

### When to use which?

**Terraform:** Organizations managing multiple clouds and external infrastructure platforms.

**OpenTofu:** Organizations requiring an open-source Terraform-style ecosystem. Compatibility should be evaluated for the specific versions and features being used.

**AWS CloudFormation:** AWS-only environments that prefer native AWS infrastructure management.

**Pulumi:** Development teams that prefer general-purpose programming languages for infrastructure.

**Bicep:** Azure-focused infrastructure deployments.

Terraform and OpenTofu are closely related, but their feature sets are evolving independently.

---

# 52. Terraform Command Cheat Sheet

| Command | Purpose |
|---|---|
| `terraform version` | Display Terraform version |
| `terraform init` | Initialize project |
| `terraform init -upgrade` | Upgrade eligible provider and module selections |
| `terraform init -migrate-state` | Migrate state to a changed backend |
| `terraform fmt` | Format configuration |
| `terraform fmt -recursive` | Format nested configurations |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview changes |
| `terraform plan -out=tfplan` | Save execution plan |
| `terraform apply` | Apply infrastructure changes |
| `terraform apply tfplan` | Apply saved plan |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform output` | Display outputs |
| `terraform show` | Inspect state or saved plan |
| `terraform state list` | List managed resources |
| `terraform state show` | Inspect a state resource |
| `terraform state mv` | Change resource address in state |
| `terraform state rm` | Remove resource from management |
| `terraform import` | Import existing infrastructure |
| `terraform console` | Evaluate Terraform expressions |
| `terraform graph` | Display dependency graph |
| `terraform providers` | Display provider requirements |
| `terraform workspace list` | List CLI workspaces |
| `terraform workspace new` | Create CLI workspace |
| `terraform workspace select` | Select CLI workspace |
| `terraform plan -refresh-only` | Preview state synchronization |
| `terraform force-unlock` | Remove an abandoned state lock |
| `terraform test` | Execute Terraform configuration tests |

---

# 53. Recommended Hands-on Learning Sequence

For someone learning Terraform for DevOps and SRE, I recommend the following progression.

| Level | Topics | Practical exercise |
|---|---|---|
| 1 | IaC fundamentals | Compare AWS CLI and Terraform |
| 2 | Installation and authentication | Configure AWS profile |
| 3 | Providers and resources | Create one EC2 instance |
| 4 | Terraform workflow | Init, plan, apply and destroy |
| 5 | State | Inspect resource mappings |
| 6 | Data sources | Dynamically discover Ubuntu AMI |
| 7 | Variables and outputs | Parameterize EC2 configuration |
| 8 | Count and for_each | Create multiple EC2 instances |
| 9 | Dependencies | Create VPC, subnet and EC2 |
| 10 | Shell integration | Install Nginx using user data |
| 11 | Modules | Build a reusable EC2 module |
| 12 | Lifecycle | Update and replace resources |
| 13 | Drift | Detect manual AWS changes |
| 14 | Import | Manage an existing EC2 instance |
| 15 | Remote backend | Configure S3 state and locking |
| 16 | Ansible integration | Provision and configure servers |
| 17 | Kubernetes integration | Provision kubeadm infrastructure |
| 18 | CI/CD | Automate Terraform plan and apply |
| 19 | Security | IAM, scanning and state protection |
| 20 | Production architecture | Multi-environment infrastructure |

For participants with restricted AWS permissions, VPC creation, S3 backend configuration, IAM and managed Kubernetes exercises should be trainer demonstrations unless the required permissions have been explicitly provided.

---

# 54. Official Learning Resources

| Resource | Link |
|---|---|
| Terraform documentation | [Terraform Documentation](https://developer.hashicorp.com/terraform/docs?utm_source=chatgpt.com) |
| Terraform tutorials | [Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials?utm_source=chatgpt.com) |
| Terraform Registry | [Terraform Registry](https://registry.terraform.io/?utm_source=chatgpt.com) |
| AWS provider documentation | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs?utm_source=chatgpt.com) |
| HCL language reference | [Terraform Language](https://developer.hashicorp.com/terraform/language?utm_source=chatgpt.com) |
| Terraform CLI reference | [Terraform CLI](https://developer.hashicorp.com/terraform/cli?utm_source=chatgpt.com) |
| OpenTofu | [OpenTofu Documentation](https://opentofu.org/docs/?utm_source=chatgpt.com) |
| Terraform security scanning | [Checkov](https://www.checkov.io/?utm_source=chatgpt.com) |

---

# 55. Final Understanding

The easiest way to remember Terraform is to understand the responsibility of each layer.

| Component | Responsibility |
|---|---|
| HCL | Describes what infrastructure is required |
| Terraform Core | Determines what operations are necessary |
| Provider | Knows how to communicate with the platform |
| IAM | Determines whether operations are authorized |
| Cloud API | Executes infrastructure operations |
| State | Records which infrastructure Terraform manages |
| Backend | Determines where state is stored |
| Module | Provides reusable infrastructure configuration |
| Plan | Previews infrastructure changes |
| Apply | Executes infrastructure changes |

The fundamental difference between the tools you are learning is:

```text
Shell Scripting → Automate commands and operating system tasks

Oracle SQL      → Store, retrieve and manage application data

Docker          → Package and run applications in containers

Kubernetes      → Orchestrate and manage containers

Terraform       → Provision and manage infrastructure

Ansible         → Configure infrastructure and applications

Prometheus      → Collect and query metrics

Grafana         → Visualize operational information
```

**Terraform manages the infrastructure on which your applications run. It does not need to remain running for those applications or infrastructure resources to continue operating.**

**Lab assumptions:** I have used Ubuntu 24.04, AWS `us-east-1`, `t3.micro` and `t3.medium`, AWS provider 6.x syntax and Terraform's native S3 locking approach. The examples have not been executed against your AWS account, and exact latest release numbers have not been independently verified. Resource creation remains subject to your IAM restrictions, available subnets, AWS quotas and applicable cloud charges.
