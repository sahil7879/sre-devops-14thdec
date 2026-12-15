# GitHub Actions — Complete Guide from Fundamentals to CI/CD for DevOps and SRE

GitHub Actions is an automation and CI/CD platform integrated into GitHub. It allows you to automatically execute tasks whenever something happens in a GitHub repository or when a workflow is manually triggered.

To understand GitHub Actions properly, we need to understand more than just writing YAML files. We need to understand:

- How GitHub Actions works internally.
- Where workflows are stored and executed.
- What servers, runners, jobs, steps and actions are.
- How GitHub communicates with runners.
- How runners communicate with AWS, EC2, Docker and Kubernetes.
- How authentication, permissions, variables and secrets work.
- How to create complete CI/CD pipelines.
- How to troubleshoot failed workflows.
- How GitHub Actions is used in production environments.

Throughout this guide, we will use a banking application as our example, with Python, Oracle Database, Docker, AWS EC2, Terraform, Ansible and Kubernetes as supporting technologies.

---

# Part 1 — Understanding CI/CD

## 1. Traditional application deployment

Imagine that five developers are working on a banking application.

Whenever a developer makes a change, the following process takes place manually:

```text
Developer writes code
        │
        ▼
Pushes code to GitHub
        │
        ▼
DevOps engineer downloads code
        │
        ▼
Installs dependencies
        │
        ▼
Runs tests
        │
        ▼
Builds application
        │
        ▼
Creates Docker image
        │
        ▼
Connects to production server
        │
        ▼
Deploys application
        │
        ▼
Verifies application
```

Suppose developers make 20 changes every day.

The DevOps engineer may need to repeat these tasks multiple times.

### Problems with manual deployment

| Problem | Impact |
|---|---|
| Manual execution | Consumes engineering time |
| Human errors | Commands may be executed incorrectly |
| Inconsistent deployments | Different engineers may follow different steps |
| Missing tests | Defective code may reach production |
| Security risks | Credentials may be shared between engineers |
| Slow releases | Developers wait for deployment |
| Poor traceability | Difficult to identify who deployed what |
| Difficult rollback | Previous working version may be unavailable |

CI/CD automates and standardizes this process.

---

## 2. What is Continuous Integration (CI)?

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically validating those changes.

```text
Developer A ──┐
              │
Developer B ──┼──► GitHub Repository
              │          │
Developer C ──┘          ▼
                    CI Pipeline
                         │
                  ┌──────┴──────┐
                  │             │
                Tests       Code Quality
                  │             │
                  └──────┬──────┘
                         ▼
                    Pass / Fail
```

A CI pipeline commonly performs:

| Task | Example |
|---|---|
| Checkout | Download application code |
| Dependency installation | `pip install` |
| Syntax validation | Python compilation |
| Unit testing | Pytest |
| Code quality | Ruff, SonarQube |
| Security scanning | Trivy, CodeQL |
| Application build | Maven, npm, Docker |
| Artifact generation | JAR, ZIP, Docker image |

### Real-world example

A developer modifies the transaction-processing functionality.

The CI pipeline automatically checks whether:

- Existing transactions still work.
- New transaction functionality works.
- Authentication remains functional.
- The code contains syntax errors.
- Dependencies contain known vulnerabilities.
- The application can be built successfully.

If validation fails, repository protection rules can prevent the code from being merged.

---

## 3. What is Continuous Delivery?

Continuous Delivery ensures that validated application changes are prepared for deployment.

```text
Code Change
     │
     ▼
Build
     │
     ▼
Test
     │
     ▼
Security Scan
     │
     ▼
Publish Artifact
     │
     ▼
Ready for Production
     │
     ▼
Manual Approval
     │
     ▼
Production Deployment
```

The application is ready to be deployed, but production deployment may require approval.

### Banking example

A new payment feature passes every automated test.

However, because it is a financial application, production deployment requires approval from an authorized release manager.

This is Continuous Delivery.

---

## 4. What is Continuous Deployment?

Continuous Deployment automatically deploys changes that pass the required validations.

```text
Code Change
     │
     ▼
Build
     │
     ▼
Test
     │
     ▼
Security Scan
     │
     ▼
Automatic Deployment
     │
     ▼
Production
```

There is no mandatory manual approval between successful validation and production deployment.

### CI vs Continuous Delivery vs Continuous Deployment

| Feature | CI | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Automated testing | Yes | Yes | Yes |
| Automated build | Yes | Yes | Yes |
| Release preparation | Optional | Yes | Yes |
| Production deployment | Not required | Available on demand | Automatic |
| Manual production approval | Not applicable | Often required | Not required |
| Typical use | All development teams | Regulated environments | Mature automated environments |

For banking and other regulated applications, Continuous Delivery with controlled production approvals is often appropriate.

---

# Part 2 — Understanding GitHub Actions

## 5. What is GitHub Actions?

GitHub Actions is an event-driven automation platform.

It can execute commands and programs based on events occurring in GitHub.

For example:

```text
Event: Developer pushes code

Action:
    Run tests
    Build Docker image
    Scan image
    Publish image
    Deploy application
```

GitHub Actions is not limited to CI/CD.

It can also automate infrastructure provisioning, scheduled maintenance, issue management, security scans, documentation generation and release creation.

### Git vs GitHub vs GitHub Actions

| Technology | Responsibility |
|---|---|
| Git | Tracks source code changes |
| GitHub | Hosts Git repositories |
| GitHub Actions | Executes automation workflows |
| Docker | Packages applications |
| Terraform | Provisions infrastructure |
| Ansible | Configures servers |
| Kubernetes | Runs and orchestrates containers |
| Argo CD | Reconciles Kubernetes desired state |
| Prometheus | Collects metrics |
| Grafana | Visualizes metrics and other data |

GitHub Actions can coordinate these technologies, but it does not replace them.

---

## 6. Where are GitHub Actions workflows stored?

Workflows are stored inside the Git repository.

The required directory is:

```text
.github/workflows/
```

Example repository:

```text
banking-app/
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
│
├── tests/
│   └── test_app.py
│
├── terraform/
│   └── main.tf
│
├── ansible/
│   └── playbook.yaml
│
├── kubernetes/
│   └── deployment.yaml
│
└── .github/
    └── workflows/
        ├── ci.yaml
        ├── cd.yaml
        ├── terraform.yaml
        └── security-scan.yaml
```

GitHub automatically recognizes valid workflow files in this directory.

Both `.yaml` and `.yml` extensions are supported.

Because workflows are stored in Git, the automation itself is version-controlled.

This is commonly referred to as **Pipeline as Code**.

---

# Part 3 — GitHub Actions Architecture

## 7. How GitHub Actions works internally

```text
┌───────────────────────────────────┐
│         Developer Laptop          │
│                                   │
│            git push               │
└─────────────────┬─────────────────┘
                  │ HTTPS / SSH
                  ▼
┌───────────────────────────────────┐
│              GitHub               │
│                                   │
│ Repository                        │
│ Workflow YAML                     │
│ Events                            │
│ Workflow orchestration            │
│ Secrets and permissions           │
└─────────────────┬─────────────────┘
                  │
             Job scheduled
                  │
                  ▼
┌───────────────────────────────────┐
│          GitHub Runner            │
│                                   │
│ Operating System                  │
│ Runner Application                │
│ Bash / PowerShell                 │
│ Git                               │
│ Python                            │
│ Docker                            │
│ Other tools                       │
│                                   │
│ Executes workflow commands        │
└─────────────────┬─────────────────┘
                  │
                  ▼
┌───────────────────────────────────┐
│        External Systems           │
│                                   │
│ AWS                               │
│ EC2                               │
│ Container Registry                │
│ Kubernetes                        │
│ Database                          │
│ Monitoring Systems                │
└───────────────────────────────────┘
```

There are two major architectural responsibilities.

| Component | Responsibility |
|---|---|
| GitHub Actions orchestration service | Processes events, evaluates workflows and schedules jobs |
| Runner | Executes the actual commands and actions |

You can loosely compare this with Kubernetes:

| Kubernetes | GitHub Actions |
|---|---|
| Control plane | GitHub Actions orchestration service |
| Scheduler | GitHub Actions job scheduling |
| Worker node | Runner |
| Pod workload | Workflow job |
| Container commands | Workflow steps |

This is a conceptual comparison. GitHub Actions does not necessarily use Kubernetes internally in the same way as your own cluster.

---

## 8. What happens when you execute git push?

Suppose you execute:

```bash
git add .
git commit -m "Update payment functionality"
git push origin main
```

The following process takes place:

```text
1. Git sends repository objects to GitHub.
2. GitHub authenticates and authorizes the push.
3. GitHub updates the branch reference.
4. A push event is generated.
5. GitHub identifies matching workflows.
6. Workflow conditions are evaluated.
7. Eligible jobs are placed in a queue.
8. A suitable runner is assigned.
9. The runner executes workflow steps.
10. Logs and results are reported to GitHub.
11. Dependent jobs are scheduled.
12. The final workflow status is recorded.
```

The Git push itself does not execute your application tests.

It generates an event that GitHub Actions can respond to.

---

## 9. How GitHub communicates with a runner

The runner contains an application responsible for communicating with the GitHub Actions service.

```text
GitHub Actions Service
          ▲
          │
          │ Outbound HTTPS :443
          │
          ▼
Runner Application
          │
          ▼
Operating System
          │
          ▼
Workflow Commands
```

A self-hosted runner generally initiates outbound HTTPS connections to GitHub.

It receives assigned jobs and reports execution status, logs and other information.

For normal runner communication, you do not need to expose an inbound port on your EC2 instance to GitHub.

### Common network requirements

| Communication | Port | Purpose |
|---|---:|---|
| Runner → GitHub | 443 | Workflow communication |
| Runner → Git repository | 443 or 22 | Checkout and Git operations |
| Runner → AWS APIs | 443 | AWS CLI and Terraform |
| Runner → EC2 | 22 | SSH deployment |
| Runner → Kubernetes API | Usually 443 or 6443 | Kubernetes operations |
| Runner → Oracle Database | Usually 1521 | Database connections |
| Runner → Container Registry | Usually 443 | Image push and pull |

The required ports depend on what your workflow does.

---

# Part 4 — Core Components of GitHub Actions

## 10. Workflow, event, job, step, action and runner

These are the most important concepts.

```text
GitHub Actions
│
└── Workflow
    │
    ├── Event / Trigger
    │
    ├── Job 1
    │   ├── Runner
    │   ├── Step 1
    │   ├── Step 2
    │   └── Step 3
    │
    └── Job 2
        ├── Runner
        ├── Step 1
        └── Step 2
```

| Component | Meaning | Example |
|---|---|---|
| Workflow | Complete automation definition | Banking application CI/CD |
| Event | Activity that triggers a workflow | Git push |
| Job | Group of related execution steps | Test application |
| Step | Individual operation inside a job | Install Python |
| Action | Reusable automation component | Checkout repository |
| Runner | Machine executing a job | Ubuntu virtual machine |
| Artifact | File generated by workflow execution | Test report |
| Context | Workflow-related information | Current branch |
| Secret | Protected sensitive value | Registry credential |

### Real-world analogy

Consider a restaurant.

| Restaurant | GitHub Actions |
|---|---|
| Complete food order | Workflow |
| Customer places order | Event |
| Preparing food | Job |
| Cutting vegetables | Step |
| Standard cooking procedure | Action |
| Kitchen and chef | Runner |
| Prepared food | Artifact |

---

# Part 5 — Your First GitHub Actions Workflow

## 11. Practical Lab — Hello World workflow

### Step 1: Create a GitHub repository

Create a repository named:

```text
github-actions-training
```

Clone it:

```bash
git clone REPOSITORY_URL
cd github-actions-training
```

Replace `REPOSITORY_URL` with the URL of your repository.

### Step 2: Create the workflow directory

```bash
mkdir -p .github/workflows
```

### Step 3: Create the workflow

```bash
nano .github/workflows/hello.yaml
```

Add:

```yaml
name: My First Workflow

on:
  push:
    branches:
      - main

jobs:
  hello:
    runs-on: ubuntu-24.04

    steps:
      - name: Display message
        run: echo "Hello from GitHub Actions"

      - name: Display date
        run: date

      - name: Display hostname
        run: hostname
```

### Step 4: Commit and push

```bash
git add .github/workflows/hello.yaml
git commit -m "Add first GitHub Actions workflow"
git push origin main
```

Open your GitHub repository and select the **Actions** tab.

You should see the workflow execution.

---

## 12. Understanding every line of the workflow

```yaml
name: My First Workflow
```

Defines the display name of the workflow.

```yaml
on:
  push:
    branches:
      - main
```

Defines when the workflow should execute.

In this case, it executes when code is pushed to `main`.

```yaml
jobs:
```

Defines the collection of jobs.

```yaml
hello:
```

This is the job identifier.

```yaml
runs-on: ubuntu-24.04
```

Requests a GitHub-hosted Ubuntu 24.04 runner.

```yaml
steps:
```

Defines the operations that the runner must execute.

```yaml
- name: Display message
```

Defines a human-readable step name.

```yaml
run: echo "Hello from GitHub Actions"
```

Executes the command in the runner's shell.

### Complete interpretation

| YAML keyword | Purpose |
|---|---|
| `name` | Workflow, job or step display name |
| `on` | Workflow trigger |
| `jobs` | Collection of jobs |
| `hello` | Job identifier |
| `runs-on` | Runner selection |
| `steps` | Operations inside a job |
| `run` | Execute shell commands |
| `uses` | Execute a reusable action or workflow, depending on placement |
| `with` | Provide inputs |
| `env` | Define environment variables |

---

# Part 6 — Understanding Runners in Detail

## 13. What is a runner?

A runner is a machine with the GitHub Actions runner application installed.

It executes the workflow jobs.

```text
Runner
├── CPU
├── RAM
├── Storage
├── Network
├── Operating System
├── Runner Application
└── Installed Tools
    ├── Git
    ├── Bash
    ├── Python
    ├── Docker
    └── Other utilities
```

When you write:

```yaml
run: df -h
```

The command executes on the runner.

It does not execute on:

- Your laptop.
- Your EC2 application server.
- Your Kubernetes worker node.
- Your database server.

Unless one of those machines is the selected runner or the workflow explicitly connects to it.

This distinction is extremely important.

---

## 14. GitHub-hosted runners

GitHub provides managed runners.

```yaml
runs-on: ubuntu-24.04
```

Other commonly available runner labels include:

```yaml
runs-on: ubuntu-latest
```

```yaml
runs-on: windows-latest
```

```yaml
runs-on: macos-latest
```

GitHub manages the operating system, runner software and standard tool installation.

Standard GitHub-hosted jobs generally receive a fresh execution environment.

### Advantages and limitations

| Advantages | Limitations |
|---|---|
| No server management | Execution usage limits and costs |
| Fast setup | Limited hardware customization |
| Fresh execution environments | Private network connectivity may require additional configuration |
| Preinstalled tools | Installed versions can change |
| Easy scaling | Limited control over machine lifecycle |

Using an explicit OS label such as `ubuntu-24.04` avoids unexpected operating system migrations associated with `ubuntu-latest`.

It does not freeze every installed package version.

---

## 15. Practical Lab — Inspect the runner

Create:

```text
.github/workflows/runner-inspection.yaml
```

```yaml
name: Inspect Runner

on:
  workflow_dispatch:

jobs:
  inspect:
    runs-on: ubuntu-24.04

    steps:
      - name: Inspect operating system
        run: |
          cat /etc/os-release
          uname -a

      - name: Inspect CPU and memory
        run: |
          lscpu
          free -h

      - name: Inspect storage
        run: |
          df -h
          lsblk

      - name: Inspect networking
        run: |
          ip address
          ip route

      - name: Inspect user and directories
        run: |
          whoami
          pwd
          echo "$HOME"
          echo "$GITHUB_WORKSPACE"

      - name: Inspect installed tools
        run: |
          git --version
          python3 --version
          docker --version
```

### Understanding the commands

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Displays Linux distribution information |
| `uname -a` | Displays kernel and system information |
| `lscpu` | Displays CPU architecture and processor information |
| `free -h` | Displays memory usage in human-readable units |
| `df -h` | Displays filesystem capacity and utilization |
| `lsblk` | Displays block storage devices |
| `ip address` | Displays network interfaces and IP addresses |
| `ip route` | Displays routing information |
| `whoami` | Displays current execution user |
| `pwd` | Displays current working directory |
| `$GITHUB_WORKSPACE` | Directory used for workflow workspace and checkout |

This lab connects GitHub Actions with the Linux fundamentals you have already been covering in your DevOps training.

---

## 16. Self-hosted runners

A self-hosted runner is a machine that you manage.

For example:

```text
AWS EC2
Azure Virtual Machine
Google Compute Engine
Physical Server
On-premises Linux Server
Kubernetes-based Runner
```

Architecture:

```text
GitHub
   │
   │ HTTPS
   ▼
Your AWS EC2 Instance
├── Ubuntu 24.04
├── GitHub Actions Runner
├── Docker
├── Terraform
├── Ansible
├── AWS CLI
└── kubectl
```

GitHub schedules the job, but your EC2 instance executes it.

### GitHub-hosted vs self-hosted runners

| Feature | GitHub-hosted | Self-hosted |
|---|---|---|
| Server ownership | GitHub | Your organization |
| OS maintenance | GitHub | Your responsibility |
| Tool installation | Many tools preinstalled | Your responsibility |
| Hardware customization | Limited to available offerings | High |
| Private VPC access | Requires appropriate networking | Can be deployed directly inside VPC |
| Persistent storage | Normally temporary per job | Depends on your design |
| Scaling | Managed options available | Must be configured |
| Security isolation | Managed execution environment | Your responsibility |
| Cost | GitHub execution usage | Infrastructure and operational costs, plus applicable platform charges |

---

## 17. Practical Lab — Configure an EC2 self-hosted runner

For your training environment, you can use:

| Configuration | Value |
|---|---|
| Cloud | AWS |
| Region | `us-east-1` |
| Operating system | Ubuntu 24.04 |
| Instance | `t3.medium` |
| CPU | 2 vCPU |
| RAM | 4 GiB |
| Storage | 20–30 GiB for a basic lab |
| Network | Outbound HTTPS access |

A `t3.micro` may work for lightweight shell workflows, but Docker builds and multiple development tools can require more memory.

### Step 1: Prepare EC2

```bash
sudo apt update

sudo apt install -y \
  git \
  curl \
  tar \
  ca-certificates
```

### Step 2: Create a dedicated runner user

```bash
sudo adduser --disabled-password --gecos "" github-runner
```

| Flag | Purpose |
|---|---|
| `--disabled-password` | Disables password-based authentication for the new account |
| `--gecos ""` | Supplies empty optional account information |

Switch to the user:

```bash
sudo -iu github-runner
```

### Step 3: Open GitHub runner settings

Navigate to:

```text
Repository
    → Settings
    → Actions
    → Runners
    → New self-hosted runner
```

Select Linux and the correct CPU architecture.

GitHub provides commands for downloading and configuring the current runner package.

Use the commands displayed by GitHub rather than hardcoding an outdated runner version.

The general process is:

```bash
mkdir actions-runner
cd actions-runner
```

Download and extract the runner package using the provided commands.

Register it:

```bash
./config.sh \
  --url REPOSITORY_URL \
  --token REGISTRATION_TOKEN
```

| Option | Purpose |
|---|---|
| `--url` | Repository or organization registration target |
| `--token` | Temporary runner registration token |

The registration token is not the same as a GitHub personal access token.

### Step 4: Start the runner

```bash
./run.sh
```

The runner connects to GitHub and waits for jobs.

### Step 5: Install it as a system service

Stop the interactive runner with `Ctrl+C`.

Exit back to your administrative Linux user:

```bash
exit
```

Navigate to the runner installation directory:

```bash
cd /home/github-runner/actions-runner
```

Install and start the service:

```bash
sudo ./svc.sh install github-runner
sudo ./svc.sh start
sudo ./svc.sh status
```

The runner can now continue running without an active SSH session.

### Step 6: Create a workflow using the runner

```yaml
name: Self Hosted Runner Demo

on:
  workflow_dispatch:

jobs:
  inspect:
    runs-on: [self-hosted, linux, x64]

    steps:
      - name: Identify runner
        run: |
          hostname
          whoami
          free -h
          df -h
```

The commands now execute on your EC2 instance.

---

## 18. Runner labels

Labels allow GitHub to select a suitable runner.

```yaml
runs-on: [self-hosted, linux, x64]
```

You can configure custom labels such as:

```text
docker
terraform
production
development
gpu
private-vpc
```

Example:

```yaml
runs-on: [self-hosted, linux, terraform]
```

GitHub looks for an eligible runner matching all the specified labels.

### Real-world architecture

```text
GitHub Actions
      │
      ├── Build Job
      │      └── Docker Runner
      │
      ├── Infrastructure Job
      │      └── Terraform Runner
      │
      └── Deployment Job
             └── Private VPC Runner
```

This allows different jobs to execute on machines with different capabilities.

Labels are scheduling selectors, not security boundaries. Use runner groups, repository restrictions and separate infrastructure to enforce isolation.

---

## 19. Runner security

A self-hosted runner executes code from workflows.

For example, a workflow could contain:

```yaml
run: cat /etc/passwd
```

Or attempt to access other files available to its Linux user.

Therefore, self-hosted runners must be treated as code-execution environments.

### Recommended production controls

| Control | Purpose |
|---|---|
| Dedicated runner user | Avoid running workflows as root |
| Dedicated runner machine | Separate automation from application workloads |
| Runner groups | Restrict which repositories can use runners |
| Ephemeral runners | Reduce persistent compromise and cross-job contamination |
| Network restrictions | Limit access to sensitive infrastructure |
| Least-privilege IAM roles | Limit cloud operations |
| Protected workflow files | Prevent unauthorized pipeline modifications |
| Separate production runners | Isolate sensitive deployment environments |
| Monitoring | Detect suspicious execution |

Avoid allowing untrusted pull requests to execute on privileged persistent self-hosted runners.

Also remember that membership in the Linux `docker` group effectively grants root-equivalent control over the Docker host in common configurations.

---

# Part 7 — Events and Workflow Triggers

## 20. Understanding events

An event determines when a workflow executes.

| Event | Purpose |
|---|---|
| `push` | Code or references pushed |
| `pull_request` | Pull request activity |
| `workflow_dispatch` | Manual execution |
| `schedule` | Scheduled execution |
| `release` | Release activity |
| `issues` | Issue activity |
| `workflow_run` | Activity involving another workflow |
| `repository_dispatch` | External event sent through GitHub API |
| `workflow_call` | Workflow called by another workflow |

---

## 21. Push trigger

```yaml
on:
  push:
    branches:
      - main
      - develop
```

The workflow runs when matching branches receive push events.

### Branch patterns

```yaml
on:
  push:
    branches:
      - main
      - "feature/**"
      - "hotfix/**"
```

This includes branches such as:

```text
feature/payment
feature/login
hotfix/database-timeout
```

---

## 22. Pull request trigger

```yaml
on:
  pull_request:
    branches:
      - main
```

This triggers the workflow for relevant pull request events targeting `main`.

```text
feature/payment
       │
       │ Pull Request
       ▼
      main
       │
       ▼
CI Validation
```

A pull request workflow is commonly used for testing and validation before merging.

### Push vs pull request

| Feature | Push | Pull request |
|---|---|---|
| Trigger | Repository push | Pull request activity |
| Common use | Build and deployment | Pre-merge validation |
| Target branch filtering | Pushed branch | Pull request base branch |
| Production deployment | Possible | Generally avoided for untrusted changes |

---

## 23. Manual trigger

```yaml
on:
  workflow_dispatch:
```

This enables manual execution from the Actions interface when the workflow is available on the default branch.

### Manual trigger with inputs

```yaml
name: Manual Deployment

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Select deployment environment
        required: true
        type: choice
        options:
          - development
          - staging
          - production

      version:
        description: Application version
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-24.04

    env:
      TARGET_ENV: ${{ inputs.environment }}
      APP_VERSION: ${{ inputs.version }}

    steps:
      - name: Display deployment information
        run: |
          echo "Environment: $TARGET_ENV"
          echo "Version: $APP_VERSION"
```

This example displays the selected values. It does not actually deploy an application.

### Input types

| Type | Purpose |
|---|---|
| `string` | Text |
| `boolean` | True or false |
| `choice` | Select from predefined options |
| `number` | Numeric value |
| `environment` | Select a GitHub environment |

---

## 24. Scheduled workflows

GitHub Actions supports cron-based scheduling.

```yaml
on:
  schedule:
    - cron: "0 2 * * *"
```

This schedules the workflow daily at 02:00 UTC.

```text
┌───────────── Minute
│ ┌─────────── Hour
│ │ ┌───────── Day of month
│ │ │ ┌─────── Month
│ │ │ │ ┌───── Day of week
│ │ │ │ │
0 2 * * *
```

| Expression | Schedule |
|---|---|
| `0 2 * * *` | Every day at 02:00 UTC |
| `0 0 * * 1` | Every Monday at midnight UTC |
| `*/15 * * * *` | Every 15 minutes |
| `0 */6 * * *` | Every six hours |
| `0 3 1 * *` | First day of every month at 03:00 UTC |
| `30 12 * * 1-5` | Weekdays at 18:00 IST |

Scheduled workflows can be delayed and are not guaranteed to execute at an exact second.

For critical AWS resource shutdown automation, EventBridge Scheduler and Lambda are often better suited than a GitHub-hosted scheduled workflow.

---

## 25. Path-based triggers

Suppose your repository contains application code and Terraform code.

```text
banking-platform/
├── application/
├── terraform/
├── ansible/
└── kubernetes/
```

You do not necessarily want Terraform workflows to execute when application code changes.

```yaml
on:
  push:
    branches:
      - main

    paths:
      - "terraform/**"
      - ".github/workflows/terraform.yaml"
```

The workflow triggers for matching changes.

Ignore documentation-only changes:

```yaml
on:
  push:
    paths-ignore:
      - "**/*.md"
      - "docs/**"
```

### Benefits

| Benefit | Explanation |
|---|---|
| Reduced cost | Avoid unnecessary runner usage |
| Faster feedback | Execute relevant pipelines |
| Better organization | Separate infrastructure and application workflows |
| Reduced deployment risk | Unrelated changes do not trigger deployment |

Be careful when using path filters with required status checks because skipped workflows may affect pull request merge requirements.

---

# Part 8 — Understanding Jobs and Steps

## 26. Multiple steps in a job

```yaml
jobs:
  build:
    runs-on: ubuntu-24.04

    steps:
      - name: Step One
        run: echo "Installing dependencies"

      - name: Step Two
        run: echo "Building application"

      - name: Step Three
        run: echo "Running tests"
```

Steps normally execute sequentially inside the same job.

```text
Step 1 → Step 2 → Step 3
```

If a step fails, subsequent ordinary steps are generally skipped unless conditions or error-handling settings allow them to execute.

Steps in the same job share the runner filesystem, but each `run` step normally starts a separate shell process.

---

## 27. Multiple jobs in a workflow

```yaml
name: Multiple Jobs

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-24.04

    steps:
      - run: echo "Building application"

  test:
    runs-on: ubuntu-24.04

    steps:
      - run: echo "Testing application"

  security:
    runs-on: ubuntu-24.04

    steps:
      - run: echo "Scanning application"
```

Jobs without dependencies are eligible to execute independently and in parallel.

```text
               Workflow
                   │
         ┌─────────┼─────────┐
         ▼         ▼         ▼
       Build      Test    Security
```

Actual concurrency depends on runner availability and platform limits.

---

## 28. Job dependencies using `needs`

```yaml
name: Sequential Pipeline

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-24.04

    steps:
      - run: echo "Building application"

  test:
    needs: build
    runs-on: ubuntu-24.04

    steps:
      - run: echo "Testing application"

  deploy:
    needs: test
    runs-on: ubuntu-24.04

    steps:
      - run: echo "Deploying application"
```

Architecture:

```text
Build
  │
  ▼
Test
  │
  ▼
Deploy
```

`needs` defines job dependencies.

### Multiple dependencies

```yaml
deploy:
  needs:
    - test
    - security
```

Architecture:

```text
           Build
             │
       ┌─────┴─────┐
       ▼           ▼
      Test       Security
       │           │
       └─────┬─────┘
             ▼
           Deploy
```

The deployment job normally waits for both required jobs to complete successfully.

---

## 29. Do jobs share the same runner?

Not necessarily.

For standard GitHub-hosted runners:

```text
Job 1
└── Runner VM A

Job 2
└── Runner VM B

Job 3
└── Runner VM C
```

Suppose Job 1 creates:

```text
application.zip
```

Job 2 cannot assume that the file exists on its runner.

You must transfer the file using an appropriate mechanism such as:

| Mechanism | Use case |
|---|---|
| Artifacts | Transfer generated files between jobs |
| Job outputs | Transfer small values |
| Container registry | Transfer Docker images |
| S3 or object storage | Store external artifacts |
| Package registry | Store application packages |

Self-hosted jobs may reuse a machine, but workflows should not depend on undocumented persistent filesystem state between jobs.

---

# Part 9 — Understanding Actions

## 30. What is an action?

An action is a reusable automation component.

Instead of writing every command manually, you can use an existing action.

For example:

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

This uses a reusable action that retrieves repository contents.

### Understanding the syntax

```text
actions/checkout@v4
   │       │      │
   │       │      └── Version reference
   │       └───────── Action repository
   └───────────────── Owner
```

The action reference may identify a tag, branch or commit SHA.

For production security, pinning third-party actions to reviewed full commit SHAs is preferable to relying exclusively on mutable tags.

The major versions used throughout this guide are established example versions, not claims about the latest available releases.

---

## 31. `run` vs `uses`

### Using `run`

```yaml
- name: Install dependencies
  run: pip install -r requirements.txt
```

Executes shell commands.

### Using `uses`

```yaml
- name: Setup Python
  uses: actions/setup-python@v5

  with:
    python-version: "3.12"
```

Executes a reusable action.

| Feature | `run` | `uses` |
|---|---|---|
| Shell commands | Yes | Through action implementation |
| Custom scripts | Yes | Can be packaged as actions |
| Reusable automation | Manual or scripted | Native |
| Inputs | Environment or command arguments | `with` |
| Examples | Bash, Python, AWS CLI | Checkout, setup Python, upload artifact |

---

## 32. What does the checkout action do?

When a GitHub-hosted runner starts, your application files are not automatically checked out merely because the workflow belongs to that repository.

```yaml
- uses: actions/checkout@v4
```

The checkout action retrieves the relevant repository contents into the workspace.

```text
GitHub Repository
       │
       │ Checkout Action
       ▼
Runner Workspace
├── app.py
├── requirements.txt
├── Dockerfile
└── tests/
```

Example:

```yaml
- name: Checkout repository
  uses: actions/checkout@v4

  with:
    fetch-depth: 0
    persist-credentials: false
```

| Input | Purpose |
|---|---|
| `fetch-depth: 0` | Fetches full history rather than a shallow checkout |
| `persist-credentials: false` | Prevents retaining checkout credentials for later Git operations |
| `ref` | Selects a particular branch, tag or commit |
| `repository` | Selects a repository |
| `submodules` | Controls submodule checkout |

Full history is useful for release automation, Git history analysis and some code-quality tools.

---

## 33. Types of GitHub Actions

| Action type | Implementation | Use case |
|---|---|---|
| JavaScript action | JavaScript running on runner | Cross-platform automation |
| Docker container action | Container image | Packaged Linux execution environment |
| Composite action | Multiple reusable steps | Reuse shell commands and actions |

A reusable workflow is related but different: it can contain entire jobs rather than just a reusable set of steps.

---

# Part 10 — Variables, Contexts and Expressions

## 34. Environment variables

```yaml
name: Variables Demo

on:
  workflow_dispatch:

env:
  APP_NAME: banking-app

jobs:
  build:
    runs-on: ubuntu-24.04

    env:
      APP_ENV: development

    steps:
      - name: Display variables

        env:
          APP_VERSION: "1.0.0"

        run: |
          echo "$APP_NAME"
          echo "$APP_ENV"
          echo "$APP_VERSION"
```

### Variable scope

```text
Workflow environment variables
         │
         ▼
Job environment variables
         │
         ▼
Step environment variables
```

| Scope | Availability |
|---|---|
| Workflow | Jobs and steps within workflow |
| Job | Steps within that job |
| Step | Specific step |

More specific environment definitions override broader definitions with the same name.

---

## 35. Default environment variables

GitHub provides several predefined variables.

| Variable | Purpose |
|---|---|
| `GITHUB_REPOSITORY` | Repository owner and name |
| `GITHUB_SHA` | Commit SHA associated with the workflow event |
| `GITHUB_REF` | Git reference |
| `GITHUB_REF_NAME` | Short reference name |
| `GITHUB_ACTOR` | User associated with the triggering event |
| `GITHUB_WORKFLOW` | Workflow name |
| `GITHUB_RUN_ID` | Workflow run identifier |
| `GITHUB_RUN_NUMBER` | Workflow run number |
| `GITHUB_RUN_ATTEMPT` | Execution attempt number |
| `GITHUB_WORKSPACE` | Workspace directory |
| `GITHUB_EVENT_NAME` | Triggering event |
| `RUNNER_OS` | Runner operating system |
| `RUNNER_ARCH` | Runner CPU architecture |
| `RUNNER_TEMP` | Temporary directory |

### Practical Lab

```yaml
name: Default Variables

on:
  workflow_dispatch:

jobs:
  inspect:
    runs-on: ubuntu-24.04

    steps:
      - name: Display execution information
        run: |
          echo "Repository: $GITHUB_REPOSITORY"
          echo "Commit: $GITHUB_SHA"
          echo "Branch: $GITHUB_REF_NAME"
          echo "Event: $GITHUB_EVENT_NAME"
          echo "Run ID: $GITHUB_RUN_ID"
          echo "Runner OS: $RUNNER_OS"
          echo "Workspace: $GITHUB_WORKSPACE"
```

These variables are particularly useful for logging and identifying deployed application versions.

---

## 36. GitHub Actions contexts

Contexts provide structured information about the workflow execution.

```yaml
${{ github.repository }}
```

This is a GitHub Actions expression.

### Common contexts

| Context | Contains |
|---|---|
| `github` | Repository, event and workflow information |
| `env` | Defined environment variables |
| `vars` | Configuration variables |
| `secrets` | Available secrets |
| `runner` | Runner information |
| `job` | Current job information |
| `steps` | Step results and outputs |
| `needs` | Dependency job results and outputs |
| `inputs` | Workflow inputs |
| `matrix` | Matrix execution values |
| `strategy` | Execution strategy information |

### Shell variables vs GitHub expressions

```yaml
run: echo "$GITHUB_REPOSITORY"
```

The shell expands the environment variable on the runner.

```yaml
env:
  REPO_NAME: ${{ github.repository }}
```

GitHub Actions evaluates the expression and makes the result available as an environment variable.

For potentially untrusted values, such as pull request titles, pass them through environment variables rather than directly inserting expressions into shell scripts.

---

## 37. Sharing variables between steps

This does not work as many beginners expect:

```yaml
steps:
  - run: APP_VERSION=1.0.0

  - run: echo "$APP_VERSION"
```

Each `run` step normally starts a separate shell.

Use the environment file:

```yaml
steps:
  - name: Set application version
    run: |
      echo "APP_VERSION=1.0.0" >> "$GITHUB_ENV"

  - name: Display application version
    run: |
      echo "$APP_VERSION"
```

`$GITHUB_ENV` points to a special file used by the runner.

Variables written to it become available to subsequent steps in the same job.

---

## 38. Step outputs

```yaml
jobs:
  build:
    runs-on: ubuntu-24.04

    steps:
      - name: Generate version
        id: version

        run: |
          echo "app_version=1.0.0" >> "$GITHUB_OUTPUT"

      - name: Display version

        env:
          APP_VERSION: ${{ steps.version.outputs.app_version }}

        run: echo "$APP_VERSION"
```

| Component | Purpose |
|---|---|
| `id: version` | Identifies the step |
| `$GITHUB_OUTPUT` | Special file for defining step outputs |
| `steps.version.outputs.app_version` | Retrieves the named output |

Use outputs for small values such as version numbers, image tags and resource identifiers.

---

## 39. Sharing outputs between jobs

```yaml
name: Job Outputs Demo

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-24.04

    outputs:
      version: ${{ steps.generate.outputs.version }}

    steps:
      - name: Generate version
        id: generate

        run: |
          echo "version=1.0.0" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-24.04

    env:
      APP_VERSION: ${{ needs.build.outputs.version }}

    steps:
      - run: echo "Deploying version $APP_VERSION"
```

Architecture:

```text
Build Job
    │
    ├── Step Output
    │
    └── Job Output
             │
             ▼
         Deploy Job
```

Do not use outputs to transfer passwords or other sensitive credentials between jobs.

---

# Part 11 — Conditions and Error Handling

## 40. Conditional execution using `if`

```yaml
- name: Deploy application
  if: github.ref == 'refs/heads/main'
  run: echo "Deploying production application"
```

This step executes only when the condition is true.

### Common conditions

| Expression | Purpose |
|---|---|
| `success()` | Previous execution succeeded |
| `failure()` | Relevant execution failed |
| `always()` | Evaluate regardless of normal success status |
| `cancelled()` | Workflow was cancelled |
| `!cancelled()` | Workflow was not cancelled |
| `github.event_name == 'push'` | Event is a push |
| `github.ref_name == 'main'` | Reference name is main |

### Real-world example

```yaml
steps:
  - name: Run tests
    run: python3 -m pytest

  - name: Display success
    if: success()
    run: echo "All tests passed"

  - name: Display failure
    if: failure()
    run: echo "Tests failed"
```

---

## 41. How GitHub Actions determines success or failure

GitHub Actions uses the exit status returned by commands and actions.

This is the same Linux exit-code concept used in shell scripting.

```bash
exit 0
```

Success.

```bash
exit 1
```

Failure.

Example:

```yaml
steps:
  - name: Simulate failure
    run: |
      echo "Application validation failed"
      exit 1

  - name: Deploy
    run: echo "Deploying application"
```

The deployment step is normally skipped.

When explicitly selecting Bash, GitHub Actions applies fail-fast shell behavior, including pipeline failure handling.

```yaml
defaults:
  run:
    shell: bash
```

For scripts executed independently, appropriate error handling should still be included.

```bash
#!/usr/bin/env bash

set -euo pipefail
```

---

## 42. `continue-on-error`

```yaml
- name: Experimental validation
  continue-on-error: true
  run: exit 1
```

This allows the workflow to continue despite the step failure.

### Appropriate use cases

| Appropriate | Inappropriate |
|---|---|
| Experimental checks | Mandatory security scans |
| Optional compatibility testing | Production deployment validation |
| Noncritical reports | Authentication failures |
| Advisory quality checks | Database migration failures |

Do not use `continue-on-error` simply to make a failing production pipeline appear successful.

---

## 43. Workflow timeouts

```yaml
jobs:
  build:
    runs-on: ubuntu-24.04
    timeout-minutes: 15

    steps:
      - name: Build application
        timeout-minutes: 5
        run: ./build.sh
```

| Configuration | Purpose |
|---|---|
| Job timeout | Limits total job execution time |
| Step timeout | Limits individual step execution time |

This helps prevent hanging builds and unnecessary infrastructure usage.

---

# Part 12 — Matrix Strategy and Parallel Execution

## 44. What is a matrix strategy?

Suppose your Python application must support Python 3.11, 3.12 and 3.13.

Instead of creating three nearly identical jobs, use a matrix.

```yaml
name: Python Compatibility

on:
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-24.04

    strategy:
      fail-fast: false

      matrix:
        python-version:
          - "3.11"
          - "3.12"
          - "3.13"

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5

        with:
          python-version: ${{ matrix.python-version }}

      - name: Display Python version
        run: python --version
```

Architecture:

```text
                Matrix
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
   Python 3.11 Python 3.12 Python 3.13
```

---

## 45. Multi-dimensional matrix

```yaml
strategy:
  matrix:
    os:
      - ubuntu-24.04
      - windows-latest

    python-version:
      - "3.12"
      - "3.13"

runs-on: ${{ matrix.os }}
```

This generates four job combinations.

| Job | OS | Python |
|---|---|---|
| 1 | Ubuntu | 3.12 |
| 2 | Ubuntu | 3.13 |
| 3 | Windows | 3.12 |
| 4 | Windows | 3.13 |

### Matrix options

| Option | Purpose |
|---|---|
| `include` | Adds or modifies combinations |
| `exclude` | Removes combinations |
| `fail-fast` | Controls cancellation of other matrix jobs after failure |
| `max-parallel` | Limits concurrent matrix jobs |

Example:

```yaml
strategy:
  fail-fast: false
  max-parallel: 2

  matrix:
    python-version: ["3.11", "3.12", "3.13"]
```

Matrix strategies are useful for testing different operating systems, programming language versions, dependency versions and application configurations.

---

# Part 13 — Artifacts and Caching

## 46. What is an artifact?

An artifact is a file or collection of files produced during workflow execution and retained outside the runner's temporary filesystem.

Examples include:

```text
application.jar
application.zip
test-report.xml
coverage-report.html
security-report.json
```

Architecture:

```text
Build Runner
     │
     │ Upload Artifact
     ▼
GitHub Artifact Storage
     │
     │ Download Artifact
     ▼
Deployment Runner
```

---

## 47. Practical Lab — Transfer files between jobs

```yaml
name: Artifact Demo

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-24.04

    steps:
      - name: Create build artifact
        run: |
          mkdir -p build
          echo "Banking Application v1.0.0" > build/app.txt

      - name: Upload artifact
        uses: actions/upload-artifact@v4

        with:
          name: banking-application
          path: build/
          retention-days: 7

  deploy:
    needs: build
    runs-on: ubuntu-24.04

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4

        with:
          name: banking-application
          path: deployment/

      - name: Inspect artifact
        run: |
          ls -la deployment/
          cat deployment/app.txt
```

| Input | Purpose |
|---|---|
| `name` | Artifact identifier |
| `path` | Upload source or download destination |
| `retention-days` | Requested artifact retention period, subject to policy |

Do not upload private keys, production database dumps or sensitive banking logs as ordinary workflow artifacts.

---

## 48. What is caching?

Caching stores reusable data to accelerate future workflow executions.

For example:

```text
Workflow Run 1
    │
    ├── Download Python dependencies
    └── Save dependency cache

Workflow Run 2
    │
    ├── Restore dependency cache
    └── Install required dependencies
```

Common cached data includes dependency downloads, build tool caches and compiler caches.

### Python caching example

```yaml
- uses: actions/setup-python@v5

  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: requirements.txt

- run: pip install -r requirements.txt
```

The dependency cache helps reduce repeated downloads.

You still run dependency installation.

### Generic caching example

```yaml
- uses: actions/cache@v4

  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}

    restore-keys: |
      ${{ runner.os }}-pip-
```

| Input | Purpose |
|---|---|
| `path` | Directory to cache |
| `key` | Cache identifier |
| `hashFiles()` | Generates a hash from matching file contents |
| `restore-keys` | Alternative cache lookup prefixes |

### Artifact vs cache

| Feature | Artifact | Cache |
|---|---|---|
| Primary purpose | Preserve workflow output | Improve execution performance |
| Example | Application package | Downloaded dependencies |
| Transfer between jobs | Yes | Possible but not its primary purpose |
| Intended as release artifact | Yes | No |
| Suitable for secrets | No | No |
| Long-term storage | Limited by retention policy | Not guaranteed |

---

# Part 14 — Authentication, Secrets and Permissions

## 49. Why does GitHub Actions need credentials?

Suppose your workflow needs to deploy a Docker image to AWS.

```text
GitHub Actions Runner
          │
          │ AWS Authentication
          ▼
AWS API
          │
          ▼
Amazon ECR
```

The runner needs authorization to perform the required AWS operations.

Different external systems use different authentication mechanisms.

| System | Authentication options |
|---|---|
| GitHub | `GITHUB_TOKEN`, GitHub App, PAT |
| AWS | OIDC, IAM role, access keys |
| EC2 | SSH key, Systems Manager |
| Docker Hub | Access token |
| Kubernetes | Kubeconfig, cloud identity |
| Oracle Database | Database user credentials, wallet or supported identity integration |
| Azure | Workload identity federation |
| Google Cloud | Workload Identity Federation |

---

## 50. GitHub Actions secrets

Secrets store sensitive values for workflow use.

Navigate to:

```text
Repository
  → Settings
  → Secrets and variables
  → Actions
  → New repository secret
```

Example secrets:

```text
DOCKERHUB_TOKEN
EC2_SSH_KEY
DATABASE_PASSWORD
API_TOKEN
```

Use a secret:

```yaml
steps:
  - name: Authenticate application

    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}

    run: |
      if [[ -z "$API_TOKEN" ]]; then
        echo "Required credential is missing"
        exit 1
      fi

      echo "Credential is available"
```

GitHub attempts to mask recognized secret values in logs.

However, masking is not a substitute for preventing secrets from being printed.

Avoid:

```bash
echo "$API_TOKEN"
```

Also avoid enabling verbose shell tracing around sensitive operations.

---

## 51. Secrets vs variables

| Feature | Secrets | Variables |
|---|---|---|
| Purpose | Sensitive configuration | Ordinary configuration |
| Example | Password | AWS region |
| Workflow access | `secrets.NAME` | `vars.NAME` |
| Masking | Supported for recognized secret values | Not treated as secret |
| Suitable for credentials | Yes | No |

Example:

```yaml
env:
  AWS_REGION: ${{ vars.AWS_REGION }}
  API_TOKEN: ${{ secrets.API_TOKEN }}
```

Non-sensitive values such as application names, AWS regions and repository names should normally be configuration variables rather than secrets.

---

## 52. Secret and variable scopes

```text
Organization
     │
     └── Repository
             │
             └── Environment
```

| Scope | Use case |
|---|---|
| Organization | Shared configuration across selected repositories |
| Repository | Application-specific configuration |
| Environment | Development, staging or production configuration |

### Banking application example

| Environment | Database | Deployment target |
|---|---|---|
| Development | Development Oracle instance | Development EC2 |
| Staging | Staging Oracle instance | Staging Kubernetes |
| Production | Production Oracle instance | Production Kubernetes |

You can use the same secret name in different environments while assigning different values.

```text
Development:
    DATABASE_PASSWORD

Production:
    DATABASE_PASSWORD
```

The workflow accesses the value appropriate to the selected environment.

---

## 53. GitHub environments and deployment approvals

Create environments such as:

```text
development
staging
production
```

Navigate to:

```text
Repository
    → Settings
    → Environments
```

A deployment job can reference an environment:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-24.04

    environment:
      name: production

    steps:
      - run: echo "Deploying to production"
```

Depending on repository visibility, plan and configured rules, environments can support controls such as required reviewers, deployment branch restrictions and environment-specific secrets.

### Production deployment architecture

```text
Developer Push
      │
      ▼
CI Pipeline
      │
      ▼
Build and Test
      │
      ▼
Staging Deployment
      │
      ▼
Production Approval
      │
      ▼
Production Deployment
```

This is particularly useful for implementing Continuous Delivery.

---

## 54. Understanding `GITHUB_TOKEN`

GitHub automatically provides a workflow authentication token for repository operations.

```yaml
${{ secrets.GITHUB_TOKEN }}
```

It is generally scoped to the repository and job execution.

It can be used for operations such as reading repository contents, publishing packages, creating releases and interacting with issues, depending on permissions.

### Configure permissions

```yaml
permissions:
  contents: read
```

This requests read access to repository contents.

For package publishing:

```yaml
permissions:
  contents: read
  packages: write
```

### Common permission scopes

| Permission | Purpose |
|---|---|
| `contents` | Repository content operations |
| `packages` | Package registry operations |
| `issues` | Issue operations |
| `pull-requests` | Pull request operations |
| `checks` | Check operations |
| `deployments` | Deployment operations |
| `actions` | Workflow-related operations |
| `security-events` | Supported security reporting operations |
| `id-token` | Request OIDC identity tokens |
| `attestations` | Artifact attestation operations |

When explicit permissions are configured, unspecified permissions are generally set to none, subject to GitHub's permission model.

Follow least privilege rather than granting write access to everything.

---

# Part 15 — GitHub Actions with AWS

## 55. How GitHub Actions communicates with AWS

GitHub Actions does not need to run inside AWS to manage AWS resources.

```text
GitHub-hosted Runner
          │
          │ HTTPS :443
          ▼
AWS Public API Endpoints
          │
          ├── EC2
          ├── S3
          ├── ECR
          ├── IAM
          └── Other AWS Services
```

The runner can use:

```bash
aws ec2 describe-instances
```

Or:

```bash
terraform apply
```

These tools communicate with AWS APIs.

The runner must have valid AWS credentials and sufficient IAM permissions.

---

## 56. AWS access keys vs IAM roles vs OIDC

| Feature | Access keys | EC2 IAM role | GitHub OIDC |
|---|---|---|---|
| Credential lifetime | Long-lived until changed or revoked | Temporary | Temporary |
| Stored GitHub secret required | Usually | No | No permanent AWS key |
| Best suited for | Legacy integrations | AWS-hosted runners | Federated GitHub workflows |
| Credential rotation | Manual or automated rotation | Managed | Temporary session |
| Recommended for new GitHub-hosted AWS pipelines | Generally avoid | Not directly attached to hosted runner | Yes |

For new AWS integrations, GitHub OIDC is generally preferable to storing permanent AWS access keys.

---

## 57. Understanding OIDC

OIDC stands for OpenID Connect.

It allows GitHub Actions to prove its workflow identity to AWS and obtain temporary AWS credentials.

```text
GitHub Actions Runner
          │
          │ Request identity token
          ▼
GitHub OIDC Provider
          │
          │ Signed OIDC token
          ▼
GitHub Actions Runner
          │
          │ AssumeRoleWithWebIdentity
          ▼
AWS STS
          │
          │ Validate token and IAM trust policy
          ▼
Temporary AWS Credentials
          │
          ▼
AWS API Operations
```

No permanent AWS access key needs to be stored in GitHub.

### AWS configuration requirements

You need an IAM OIDC identity provider for GitHub Actions, an IAM role with a suitable trust policy and an IAM permissions policy.

The trust policy determines **who can assume the role**.

The permissions policy determines **what the role can do**.

These are different responsibilities.

---

## 58. Example AWS IAM trust policy

The following trust policy allows a specific GitHub repository's `main` branch to assume an IAM role.

Replace the account ID, organization and repository name with your actual values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:ORGANIZATION/REPOSITORY:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

| Component | Purpose |
|---|---|
| `Principal` | Trusted OIDC provider |
| `sts:AssumeRoleWithWebIdentity` | Allows federated role assumption |
| `aud` | Expected token audience |
| `sub` | Restricts the trusted GitHub identity |

When a job references a GitHub environment, the default OIDC subject format changes. For example:

```text
repo:ORGANIZATION/REPOSITORY:environment:production
```

The AWS trust policy must match the actual subject format, and deployment restrictions should be enforced on the GitHub environment.

---

## 59. Practical Lab — Authenticate GitHub Actions with AWS

Create a repository configuration variable:

```text
AWS_ROLE_ARN
```

Set it to your IAM role ARN.

Create:

```yaml
name: AWS Authentication

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  aws:
    runs-on: ubuntu-24.04

    steps:
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4

        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1

      - name: Verify AWS identity
        run: aws sts get-caller-identity

      - name: List EC2 instances
        run: |
          aws ec2 describe-instances \
            --region us-east-1 \
            --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name}' \
            --output table
```

### Understanding the commands

| Command or flag | Purpose |
|---|---|
| `aws sts get-caller-identity` | Displays the current AWS identity |
| `aws ec2 describe-instances` | Retrieves EC2 instance information |
| `--region` | Selects AWS region |
| `--query` | Filters the AWS response using JMESPath |
| `--output table` | Formats the result as a table |
| `id-token: write` | Allows the job to request an OIDC token |

The IAM role needs permission to describe EC2 instances for the final step.

The workflow does not create or modify EC2 resources.

---

# Part 16 — GitHub Actions with Docker

## 60. How Docker integrates with GitHub Actions

```text
Developer
    │
    ▼
GitHub Repository
├── Application
└── Dockerfile
    │
    ▼
GitHub Actions Runner
    │
    ├── docker build
    ├── docker test
    ├── docker login
    └── docker push
             │
             ▼
      Container Registry
             │
             ▼
       Deployment Target
```

Docker images can be published to Docker Hub, GitHub Container Registry, Amazon ECR and other OCI-compatible registries.

---

## 61. Practical Lab — Create a Python banking application

Repository structure:

```text
banking-app/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── tests/
│   └── test_app.py
└── .github/
    └── workflows/
        └── ci.yaml
```

### `app.py`

```python
from flask import Flask, jsonify

app = Flask(__name__)


@app.get("/")
def home():
    return jsonify(
        application="Banking Application",
        status="running",
    )


@app.get("/health")
def health():
    return jsonify(status="healthy")
```

### `requirements.txt`

```text
Flask>=3.1,<4
gunicorn>=23,<24
pytest>=8,<10
```

These are illustrative dependency constraints. For reproducible production builds, generate and review a fully pinned dependency lock file.

### `tests/test_app.py`

```python
from app import app


def test_home():
    with app.test_client() as client:
        response = client.get("/")

        assert response.status_code == 200
        assert response.json["status"] == "running"


def test_health():
    with app.test_client() as client:
        response = client.get("/health")

        assert response.status_code == 200
        assert response.json["status"] == "healthy"
```

### `.dockerignore`

```dockerignore
.git
.github
.venv
__pycache__
.pytest_cache
*.pyc
.env
.env.*
*.pem
*.key
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN useradd --create-home appuser

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

### Dockerfile explanation

| Instruction | Purpose |
|---|---|
| `FROM` | Selects base container image |
| `ENV` | Defines container environment variables |
| `WORKDIR` | Sets working directory |
| `RUN` | Executes commands during image build |
| `COPY` | Copies files into image |
| `USER` | Selects non-root runtime user |
| `EXPOSE` | Documents application port |
| `CMD` | Defines default container startup command |

Gunicorn is used instead of Flask's development server.

For a production image, separate test dependencies from runtime dependencies and consider pinning the base image by digest.

---

## 62. Practical Lab — Build and test using GitHub Actions

Create `.github/workflows/ci.yaml`:

```yaml
name: Banking Application CI

on:
  push:
    branches:
      - main
      - "feature/**"

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-24.04

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

        with:
          persist-credentials: false

      - name: Setup Python
        uses: actions/setup-python@v5

        with:
          python-version: "3.12"
          cache: pip

      - name: Install dependencies
        run: python -m pip install -r requirements.txt

      - name: Run unit tests
        run: python -m pytest -v

  docker-build:
    needs: test
    runs-on: ubuntu-24.04

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

        with:
          persist-credentials: false

      - name: Build Docker image
        run: |
          docker build \
            -t banking-app:"$GITHUB_SHA" .

      - name: Start application container
        run: |
          docker run -d \
            --name banking-app \
            -p 127.0.0.1:5000:5000 \
            banking-app:"$GITHUB_SHA"

      - name: Verify application health
        run: |
          curl --fail \
            --retry 10 \
            --retry-delay 2 \
            --retry-connrefused \
            http://127.0.0.1:5000/health

      - name: Display application logs
        if: failure()
        run: docker logs banking-app || true

      - name: Cleanup container
        if: always()
        run: docker rm -f banking-app || true
```

### Pipeline architecture

```text
Git Push / Pull Request
          │
          ▼
       Test Job
          │
          ├── Checkout
          ├── Setup Python
          ├── Install Dependencies
          └── Unit Tests
                  │
                  ▼
            Docker Build Job
                  │
                  ├── Build Image
                  ├── Start Container
                  ├── Health Check
                  └── Cleanup
```

### Understanding the Docker and curl flags

| Flag | Purpose |
|---|---|
| `docker build -t` | Assigns an image name and tag |
| `docker run -d` | Starts container in detached mode |
| `--name` | Assigns container name |
| `-p` | Maps host port to container port |
| `curl --fail` | Returns failure for HTTP error responses |
| `--retry 10` | Retries eligible transient failures |
| `--retry-delay 2` | Waits two seconds between retries |
| `--retry-connrefused` | Retries connection-refused errors |
| `docker rm -f` | Force-removes the named container |

This is a complete basic CI pipeline that validates application code and verifies that the built container responds successfully.

---

## 63. Publish Docker images to GitHub Container Registry

GitHub Container Registry, or GHCR, can store container images.

The image naming format is:

```text
ghcr.io/OWNER/IMAGE:TAG
```

Example:

```text
ghcr.io/organization/banking-app:COMMIT_SHA
```

Workflow:

```yaml
name: Publish Container Image

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-24.04

    steps:
      - uses: actions/checkout@v4

      - name: Login to GHCR

        env:
          GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}

        run: |
          printf '%s' "$GHCR_TOKEN" |
            docker login ghcr.io \
              --username "$GITHUB_ACTOR" \
              --password-stdin

      - name: Build and publish image
        run: |
          IMAGE="ghcr.io/${GITHUB_REPOSITORY,,}"

          docker build \
            -t "$IMAGE:$GITHUB_SHA" .

          docker push "$IMAGE:$GITHUB_SHA"
```

### Important commands

| Command | Purpose |
|---|---|
| `docker login` | Authenticates with registry |
| `--password-stdin` | Reads credential from standard input |
| `${GITHUB_REPOSITORY,,}` | Bash lowercase conversion |
| `docker push` | Uploads image layers and manifest |
| `$GITHUB_SHA` | Provides source commit identifier |

The repository or package must permit the workflow to publish the image.

For production, publishing should depend on successful tests and security checks. The example above isolates the registry publishing operation for learning purposes.

---

# Part 17 — GitHub Actions with EC2 Deployment

## 64. How does a runner deploy an application to EC2?

There are several approaches.

| Method | How it works |
|---|---|
| SSH | Runner connects to EC2 and executes commands |
| AWS Systems Manager | Runner calls AWS API to execute authorized commands |
| AWS CodeDeploy | Deployment service manages application rollout |
| Self-hosted runner | Workflow executes on a selected machine |
| Ansible | Runner connects to managed hosts |
| Kubernetes deployment | Runner communicates with Kubernetes API |

### SSH-based architecture

```text
GitHub Actions Runner
         │
         │ SSH :22
         ▼
EC2 Application Server
         │
         ├── docker pull
         ├── docker run
         └── Application Health Check
```

### Systems Manager architecture

```text
GitHub Actions Runner
         │
         │ HTTPS :443
         ▼
AWS Systems Manager API
         │
         ▼
SSM Agent on EC2
         │
         ▼
Deployment Commands
```

Systems Manager is often preferable for AWS production environments because it can avoid exposing inbound SSH access and distributing SSH private keys.

---

## 65. Practical Lab — SSH deployment to EC2

### Prerequisites

The EC2 instance must have Docker installed, a deployment user with the necessary permissions, network connectivity from the runner and a verified SSH host key.

For this lab, assume the image is already published to a registry accessible by EC2.

Create GitHub secrets:

```text
EC2_SSH_KEY
EC2_KNOWN_HOSTS
```

Create repository variables:

```text
EC2_HOST
EC2_USER
```

The known-hosts value should be obtained and verified through a trusted channel.

Workflow:

```yaml
name: EC2 Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-24.04

    environment: staging

    env:
      EC2_HOST: ${{ vars.EC2_HOST }}
      EC2_USER: ${{ vars.EC2_USER }}

    steps:
      - name: Configure SSH

        env:
          SSH_PRIVATE_KEY: ${{ secrets.EC2_SSH_KEY }}
          SSH_KNOWN_HOSTS: ${{ secrets.EC2_KNOWN_HOSTS }}

        run: |
          install -d -m 700 "$HOME/.ssh"

          printf '%s\n' "$SSH_PRIVATE_KEY" \
            > "$HOME/.ssh/deployment_key"

          chmod 600 "$HOME/.ssh/deployment_key"

          printf '%s\n' "$SSH_KNOWN_HOSTS" \
            > "$HOME/.ssh/known_hosts"

          chmod 600 "$HOME/.ssh/known_hosts"

      - name: Verify remote server
        run: |
          ssh \
            -i "$HOME/.ssh/deployment_key" \
            -o BatchMode=yes \
            -o StrictHostKeyChecking=yes \
            -o ConnectTimeout=10 \
            "$EC2_USER@$EC2_HOST" \
            'hostname && docker --version'

      - name: Cleanup SSH key
        if: always()
        run: |
          rm -f "$HOME/.ssh/deployment_key"
```

This workflow establishes and verifies secure SSH connectivity.

After that, you can execute an approved deployment script already present on the EC2 server.

### SSH flags

| Flag | Purpose |
|---|---|
| `-i` | Specifies private key |
| `BatchMode=yes` | Disables interactive authentication prompts |
| `StrictHostKeyChecking=yes` | Requires verified host-key information |
| `ConnectTimeout=10` | Limits connection establishment time |

Avoid using `StrictHostKeyChecking=no` as a routine solution.

For a private EC2 instance, use an appropriately connected self-hosted runner, private networking or Systems Manager.

Do not open SSH access to the entire internet just to make the pipeline work.

---

# Part 18 — GitHub Actions with Terraform

## 66. How Terraform works inside GitHub Actions

```text
Terraform Code
      │
      ▼
GitHub Repository
      │
      ▼
GitHub Actions Runner
      │
      ├── terraform fmt
      ├── terraform init
      ├── terraform validate
      ├── terraform plan
      └── terraform apply
               │
               ▼
             AWS
```

Terraform runs on the runner, not inside the EC2 instance that Terraform creates.

Terraform communicates with AWS APIs using AWS credentials.

---

## 67. Terraform CI workflow

```yaml
name: Terraform Validation

on:
  pull_request:
    branches:
      - main

    paths:
      - "terraform/**"

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-24.04

    defaults:
      run:
        working-directory: terraform

    steps:
      - uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Check formatting
        run: terraform fmt -check -recursive

      - name: Initialize without backend
        run: terraform init -backend=false

      - name: Validate configuration
        run: terraform validate
```

### Understanding Terraform commands

| Command | Purpose |
|---|---|
| `terraform fmt -check` | Checks formatting without modifying files |
| `-recursive` | Checks nested directories |
| `terraform init` | Initializes Terraform working directory |
| `-backend=false` | Skips backend initialization |
| `terraform validate` | Validates configuration structure |

This validation workflow does not create AWS resources.

It is suitable for pull request checks that should not receive production cloud credentials.

---

## 68. Terraform deployment workflow

```yaml
name: Terraform Deployment

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

concurrency:
  group: terraform-production
  cancel-in-progress: false

jobs:
  apply:
    runs-on: ubuntu-24.04

    environment: production

    defaults:
      run:
        working-directory: terraform

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3

      - uses: aws-actions/configure-aws-credentials@v4

        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1

      - name: Initialize Terraform
        run: terraform init -input=false

      - name: Validate Terraform
        run: terraform validate

      - name: Generate execution plan
        run: terraform plan -input=false -out=tfplan

      - name: Apply execution plan
        run: terraform apply -input=false tfplan
```

### Important production considerations

This workflow assumes:

- A configured remote Terraform backend.
- An IAM role with appropriate infrastructure permissions.
- A configured GitHub production environment.
- An OIDC trust policy matching the environment identity.
- A reviewed Terraform configuration.
- Appropriate backend state locking.

The environment approval happens before the job executes. It does not independently approve the generated plan.

For stronger production change control, separate planning and application into appropriately secured jobs or use a Terraform automation platform that supports reviewed plan approvals.

### Terraform state in GitHub Actions

```text
Runner VM A
    │
    └── Terraform Apply
             │
             ▼
      Remote State Backend
             ▲
             │
Runner VM B ─┘
```

Because GitHub-hosted runners are temporary, keeping Terraform state only on the runner's filesystem is unsuitable for persistent infrastructure management.

For AWS, an S3 backend with appropriate encryption, access control, versioning and supported state locking is a common choice.

---

# Part 19 — GitHub Actions with Ansible

## 69. How Ansible works inside GitHub Actions

```text
GitHub Actions Runner
         │
         │ Ansible installed
         │
         ▼
Ansible Control Node
         │
         │ SSH
         ▼
Managed Servers
├── EC2 Server 1
├── EC2 Server 2
└── EC2 Server 3
```

In this scenario, the runner acts as the Ansible control node.

Ansible does not need to be installed on every managed Linux server for its usual agentless operation, although managed nodes must meet the relevant module and connection requirements.

### Example workflow

```yaml
name: Ansible Validation

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-24.04

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5

        with:
          python-version: "3.12"

      - name: Install Ansible
        run: |
          python -m pip install ansible-core

      - name: Validate playbook
        run: |
          ansible-playbook \
            -i ansible/inventory.ini \
            ansible/playbook.yaml \
            --syntax-check
```

| Command or flag | Purpose |
|---|---|
| `ansible-playbook` | Executes or validates a playbook |
| `-i` | Specifies inventory |
| `--syntax-check` | Checks playbook syntax without executing normal tasks |

For reproducible environments, install a reviewed, pinned Ansible version and required collections.

An actual deployment additionally requires SSH authentication, verified host keys, inventory connectivity and appropriate privilege escalation.

---

# Part 20 — GitHub Actions with Kubernetes

## 70. How GitHub Actions deploys to Kubernetes

```text
GitHub Actions Runner
          │
          │ kubectl
          │ HTTPS
          ▼
Kubernetes API Server
          │
          ▼
Kubernetes Controllers
          │
          ▼
Worker Nodes
          │
          ▼
Application Pods
```

The runner does not directly create containers on worker nodes.

It sends requests to the Kubernetes API server.

Kubernetes controllers and the scheduler manage the resulting workload.

### Common authentication methods

| Method | Use case |
|---|---|
| Kubeconfig | Self-managed cluster |
| AWS IAM and EKS access configuration | Amazon EKS |
| Azure workload identity | Azure Kubernetes Service |
| Google Cloud identity | Google Kubernetes Engine |
| Restricted service account credentials | Controlled automation |

Avoid giving every deployment workflow cluster-admin privileges.

---

## 71. Example Kubernetes deployment commands

Assuming the runner has authenticated to the cluster and has the required namespace-level permissions:

```bash
kubectl apply -f kubernetes/
```

Update a deployment image:

```bash
kubectl set image \
  deployment/banking-app \
  banking-app=ghcr.io/organization/banking-app:VERSION \
  -n banking
```

Wait for rollout:

```bash
kubectl rollout status \
  deployment/banking-app \
  -n banking \
  --timeout=180s
```

Inspect pods:

```bash
kubectl get pods -n banking -o wide
```

| Command or flag | Purpose |
|---|---|
| `kubectl apply` | Applies declarative configuration |
| `kubectl set image` | Updates container image in a workload |
| `deployment/banking-app` | Selects deployment resource |
| `-n banking` | Selects namespace |
| `rollout status` | Waits for deployment rollout |
| `--timeout=180s` | Limits rollout wait time |
| `-o wide` | Displays additional resource information |

---

## 72. GitHub Actions vs Argo CD

Traditional CI/CD:

```text
GitHub Actions
      │
      ├── Build Docker Image
      ├── Push Image
      └── kubectl apply
               │
               ▼
          Kubernetes
```

GitOps:

```text
GitHub Actions
      │
      ├── Build Docker Image
      ├── Push Image
      └── Update Deployment Repository
                     │
                     ▼
                  Argo CD
                     │
                     ▼
                 Kubernetes
```

| Feature | GitHub Actions deployment | Argo CD |
|---|---|---|
| Primary responsibility | General automation and CI/CD | Kubernetes GitOps |
| Deployment initiation | Workflow execution | Desired-state reconciliation |
| Continuous drift detection | Requires additional implementation | Built-in capability |
| Cluster credentials | Pipeline may require access | Controller manages cluster access |
| Application build | Supported | Not primary responsibility |
| Kubernetes deployment | Supported | Core responsibility |

For cloud-native production environments, GitHub Actions for CI and Argo CD for Kubernetes CD is often a strong combination.

---

# Part 21 — Job Containers and Service Containers

## 73. Running a job inside a container

Normally, commands execute directly in the runner environment.

You can also define a job container.

```yaml
jobs:
  test:
    runs-on: ubuntu-24.04

    container:
      image: python:3.12-slim

    steps:
      - run: python --version
```

Architecture:

```text
Runner VM
    │
    └── Job Container
         ├── Python
         ├── Application
         └── Workflow Commands
```

This helps provide a more controlled execution environment.

Container jobs and service containers require a suitable Linux runner with Docker support.

---

## 74. What are service containers?

Service containers provide supporting services during workflow execution.

For example, your banking application requires a database.

```text
Runner
├── Application Test Process
│
└── Database Service Container
```

You can start a temporary database for integration testing without using the production database.

### Example using PostgreSQL

```yaml
name: Database Integration Demo

on:
  workflow_dispatch:

jobs:
  integration:
    runs-on: ubuntu-24.04

    services:
      postgres:
        image: postgres:17

        env:
          POSTGRES_USER: labuser
          POSTGRES_PASSWORD: labpassword
          POSTGRES_DB: labdb

        ports:
          - 5432/tcp

        options: >-
          --health-cmd "pg_isready -U labuser -d labdb"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/setup-python@v5

        with:
          python-version: "3.12"

      - name: Install database driver
        run: python -m pip install "psycopg[binary]"

      - name: Test database connectivity

        env:
          DB_PORT: ${{ job.services.postgres.ports[5432] }}

        run: |
          python - <<'PY'
          import os
          import psycopg

          with psycopg.connect(
              host="127.0.0.1",
              port=int(os.environ["DB_PORT"]),
              dbname="labdb",
              user="labuser",
              password="labpassword",
          ) as connection:
              with connection.cursor() as cursor:
                  cursor.execute("SELECT 1")
                  print(cursor.fetchone())
          PY
```

The database credentials are disposable lab values for a temporary test database.

Never use actual production database credentials in this type of public workflow example.

---

## 75. GitHub Actions with Oracle Database

The same service-container concept can be used with a suitable Oracle Database container image.

```text
GitHub Actions Runner
        │
        ├── Python Application
        ├── python-oracledb Driver
        │
        └── Oracle Database Container
                 │
                 ├── Listener :1521
                 ├── Database Service
                 ├── Test User
                 └── Test Schema
```

The general workflow is:

```text
Start Oracle container
        │
        ▼
Wait for database readiness
        │
        ▼
Create test schema and users
        │
        ▼
Run SQL migration scripts
        │
        ▼
Execute integration tests
        │
        ▼
Remove temporary database
```

Example Python connectivity code:

```python
import os
import oracledb

with oracledb.connect(
    user=os.environ["DB_USER"],
    password=os.environ["DB_PASSWORD"],
    dsn=os.environ["DB_DSN"],
) as connection:

    with connection.cursor() as cursor:
        cursor.execute("SELECT 1 FROM dual")
        print(cursor.fetchone())
```

Example DSN for an Oracle Free container using its common default pluggable database service:

```text
127.0.0.1:1521/FREEPDB1
```

The actual service name, startup variables, health checks and initialization procedure depend on the selected Oracle container image.

### Why use a temporary database?

| Benefit | Explanation |
|---|---|
| Data isolation | No production customer records |
| Repeatability | Fresh schema for testing |
| Safety | Tests cannot accidentally modify production tables |
| Automation | Database is created and removed with the job |
| Integration validation | Tests application-to-database communication |

Oracle containers can require more memory and startup time than lightweight database services. A larger runner may be appropriate for integration tests.

---

# Part 22 — Reusable Workflows and Composite Actions

## 76. Why reusable workflows are needed

Suppose an organization has 50 application repositories.

Each repository needs the same operations:

```text
Checkout
Setup Python
Install Dependencies
Run Tests
Security Scan
```

Copying the same workflow into every repository creates duplication and maintenance problems.

Reusable workflows allow centralized automation.

---

## 77. Creating a reusable workflow

Create:

```text
.github/workflows/reusable-test.yaml
```

```yaml
name: Reusable Python Tests

on:
  workflow_call:

    inputs:
      python-version:
        required: true
        type: string

jobs:
  test:
    runs-on: ubuntu-24.04

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5

        with:
          python-version: ${{ inputs.python-version }}

      - run: python -m pip install -r requirements.txt

      - run: python -m pytest
```

Call it from another workflow:

```yaml
name: Banking Application Tests

on:
  push:

jobs:
  test:
    uses: ./.github/workflows/reusable-test.yaml

    with:
      python-version: "3.12"
```

You can also reference a reusable workflow in another repository using the supported repository and version-reference syntax.

---

## 78. Composite actions

A composite action groups reusable steps.

Example structure:

```text
.github/
└── actions/
    └── server-health/
        └── action.yaml
```

Contents:

```yaml
name: Server Health Check

description: Displays runner system information

runs:
  using: composite

  steps:
    - name: Check memory
      shell: bash
      run: free -h

    - name: Check storage
      shell: bash
      run: df -h

    - name: Check uptime
      shell: bash
      run: uptime
```

Use it:

```yaml
steps:
  - uses: actions/checkout@v4

  - uses: ./.github/actions/server-health
```

### Composite action vs reusable workflow

| Feature | Composite action | Reusable workflow |
|---|---|---|
| Reuses steps | Yes | Yes |
| Defines multiple jobs | No | Yes |
| Selects separate runners | No | Yes |
| Called from | Step | Job |
| Common use | Shared utility operations | Standard CI/CD pipelines |

---

# Part 23 — Concurrency and Deployment Control

## 79. Understanding concurrency

Suppose three developers push code within a few seconds.

```text
Push 1 → Deployment 1
Push 2 → Deployment 2
Push 3 → Deployment 3
```

If all deployments execute simultaneously against the same environment, they may interfere with each other.

Use concurrency groups.

```yaml
concurrency:
  group: production-deployment
  cancel-in-progress: false
```

This limits concurrent execution within the group.

For CI workflows:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Older running CI executions can be cancelled when newer changes arrive.

### Recommended behavior

| Workflow | Cancel previous running execution? |
|---|---|
| Pull request tests | Often yes |
| Documentation builds | Often yes |
| Development validation | Often yes |
| Production deployment | Usually no |
| Database migration | Usually no |
| Terraform apply | Usually no |

Concurrency groups are not a guaranteed FIFO deployment queue. Pending executions can be replaced, and ordering is not guaranteed.

For complex production release sequencing, use a dedicated deployment coordination mechanism.

---

# Part 24 — Security Best Practices

## 80. GitHub Actions security architecture

```text
Developer
    │
    ▼
Protected Git Repository
    │
    ├── Required Reviews
    ├── Workflow Ownership
    └── Branch Rules
             │
             ▼
       Restricted Workflow
             │
             ├── Least Privilege Token
             ├── Trusted Actions
             ├── OIDC Authentication
             └── Isolated Runner
                      │
                      ▼
             Controlled Deployment
```

### Important security practices

| Practice | Reason |
|---|---|
| Protect `.github/workflows/` | Workflow modifications can change execution behavior |
| Use least-privilege permissions | Limits unauthorized repository operations |
| Use OIDC | Avoids permanent cloud credentials |
| Pin actions to reviewed SHAs | Reduces dependency supply-chain risks |
| Restrict self-hosted runners | Prevents untrusted code execution |
| Use environment approvals | Controls production deployments |
| Avoid printing secrets | Protects credentials |
| Scan application dependencies | Detects known vulnerabilities |
| Scan container images | Detects image vulnerabilities |
| Use immutable artifact identifiers | Improves deployment integrity |
| Review third-party actions | Reduces malicious automation risk |
| Separate CI and production privileges | Limits impact of compromised test workflows |

---

## 81. Understanding `pull_request_target`

GitHub supports:

```yaml
on:
  pull_request:
```

And:

```yaml
on:
  pull_request_target:
```

They have different security characteristics.

| Feature | `pull_request` | `pull_request_target` |
|---|---|---|
| Execution context | Pull request-related context | Base repository context |
| Fork PR secret access | Normally restricted | Can have elevated access depending on configuration |
| Common use | Testing proposed changes | Trusted PR metadata automation |
| Risk when executing untrusted code | Must still be controlled | Particularly high |

Avoid using `pull_request_target` to check out and execute untrusted pull request code with privileged credentials.

For ordinary application testing, use `pull_request` with appropriately restricted permissions.

---

## 82. Supply-chain security tools

| Tool | Purpose |
|---|---|
| Dependabot | Dependency update automation |
| CodeQL | Source-code security analysis |
| Trivy | Container and filesystem vulnerability scanning |
| Gitleaks | Secret scanning |
| SonarQube | Code quality and security analysis |
| Checkov | Infrastructure as Code scanning |
| Syft | Software bill of materials generation |
| Cosign | Artifact signing and verification |
| GitHub artifact attestations | Artifact provenance and integrity information |

A production banking pipeline should not rely only on unit tests.

It should also validate application security, dependency security, infrastructure security and deployment authorization.

---

# Part 25 — Monitoring and Troubleshooting GitHub Actions

## 83. Workflow execution statuses

| Status | Meaning |
|---|---|
| Queued | Waiting for execution |
| In progress | Currently executing |
| Success | Completed successfully |
| Failure | Execution failed |
| Cancelled | Execution was cancelled |
| Skipped | Conditions or dependencies prevented execution |
| Waiting | Waiting for approval or another requirement |
| Timed out | Exceeded permitted execution time |

The Actions tab provides workflow runs, job information, individual step logs and available artifacts.

---

## 84. Scenario 1 — Workflow is not triggering

Check the following:

| Possible cause | Investigation |
|---|---|
| Incorrect directory | Verify `.github/workflows/` |
| Invalid YAML | Validate workflow syntax |
| Incorrect branch filter | Check `on.push.branches` |
| Path filter mismatch | Check changed files |
| Actions disabled | Check repository settings |
| Workflow not on default branch | Check manual or scheduled trigger requirements |
| Organization restrictions | Check organization Actions policies |

Useful local commands:

```bash
git status
git branch --show-current
git log -1 --oneline
git ls-files .github/workflows/
```

---

## 85. Scenario 2 — Workflow is stuck in queued state

Example:

```text
Waiting for a runner to pick up this job
```

Possible causes:

| Cause | Explanation |
|---|---|
| Runner offline | Runner service is not running |
| Incorrect labels | No eligible runner matches |
| Runner busy | Another job is executing |
| Runner group restrictions | Repository cannot use the runner |
| Network issue | Runner cannot communicate with GitHub |
| Concurrency restriction | Another execution holds the group |
| Usage limits | Hosted runner availability or usage restrictions |

For an EC2 self-hosted runner:

```bash
cd /home/github-runner/actions-runner

sudo ./svc.sh status
```

Find runner systemd services:

```bash
systemctl list-units --type=service |
  grep actions.runner
```

Inspect service logs:

```bash
sudo journalctl \
  -u RUNNER_SERVICE_NAME \
  -n 100 \
  --no-pager
```

Replace `RUNNER_SERVICE_NAME` with the actual service name.

The runner installation directory also commonly contains diagnostic logs under `_diag/`.

---

## 86. Scenario 3 — Permission denied

Possible layers:

```text
GitHub Repository Permission
           │
GitHub Workflow Token Permission
           │
Linux File Permission
           │
AWS IAM Permission
           │
Kubernetes RBAC Permission
           │
Database Permission
```

The error may originate from any of these layers.

### Linux investigation

```bash
whoami
id
ls -la
```

### AWS investigation

```bash
aws sts get-caller-identity
```

### Kubernetes investigation

```bash
kubectl auth can-i create deployments -n banking
```

### Git investigation

```bash
git remote -v
git status
```

Always identify which authorization layer rejected the operation before changing permissions.

---

## 87. Scenario 4 — Command not found

Error:

```text
terraform: command not found
```

Possible reasons:

- Terraform is not installed.
- Terraform is not available in `PATH`.
- The wrong runner was selected.
- A setup step failed.
- The command is executing inside a container without Terraform.

Troubleshoot:

```bash
echo "$PATH"

command -v terraform

terraform version
```

Use an appropriate setup action or install the tool on the self-hosted runner.

---

## 88. Scenario 5 — EC2 connection timeout

Error:

```text
ssh: connect to host SERVER_IP port 22: Connection timed out
```

Architecture:

```text
Runner
   │
   ├── DNS Resolution
   ├── Network Route
   ├── Firewall
   ├── Security Group
   ├── Network ACL
   └── EC2 SSH Service
```

Check connectivity:

```bash
getent hosts "$EC2_HOST"
```

```bash
nc -vz -w 5 "$EC2_HOST" 22
```

On EC2:

```bash
sudo systemctl status ssh
```

```bash
sudo ss -lntp
```

| Command | Purpose |
|---|---|
| `getent hosts` | Resolves hostname |
| `nc -vz` | Tests TCP connectivity without sending application data |
| `-w 5` | Sets timeout |
| `ss -lntp` | Displays listening TCP sockets and associated processes |

A successful TCP connection does not prove that SSH authentication will succeed.

---

## 89. Scenario 6 — AWS AccessDenied

Error:

```text
An error occurred (AccessDenied)
```

Check:

```bash
aws sts get-caller-identity
```

Determine whether the runner assumed the expected role.

Investigate the relevant IAM permissions policy, role trust policy, permissions boundary, organization SCP, resource policy and region restrictions.

For your restricted training IAM setup, Terraform may authenticate successfully but still fail when attempting to create resources outside `us-east-1` or outside the permitted EC2 instance types.

Authentication success does not imply authorization success.

---

## 90. Scenario 7 — Runner storage is full

Error:

```text
No space left on device
```

Investigate:

```bash
df -h
df -i
lsblk
```

Check Docker storage:

```bash
docker system df
```

Check runner directory:

```bash
du -sh /home/github-runner/actions-runner
```

Find large directories:

```bash
du -h --max-depth=1 /home/github-runner |
  sort -hr
```

On a persistent self-hosted runner, repeated builds may accumulate Docker images, build caches, dependency files and diagnostic logs.

Review what can be safely removed before running cleanup commands.

Avoid indiscriminate Docker pruning on a machine hosting unrelated workloads.

---

## 91. Enable workflow debugging

GitHub Actions supports additional diagnostic logging through configuration values such as:

```text
ACTIONS_STEP_DEBUG=true
ACTIONS_RUNNER_DEBUG=true
```

These can be configured using the supported repository secrets or variables mechanisms.

You can also use workflow annotations.

```bash
echo "::notice::Application build started"
echo "::warning::Disk usage is high"
echo "::error::Application health check failed"
```

An error annotation does not automatically fail a shell step.

To explicitly fail it:

```bash
echo "::error::Application health check failed"
exit 1
```

Avoid dumping all workflow contexts or environment variables into logs because they may contain sensitive information.

---

# Part 26 — GitHub Actions CLI

## 92. Managing workflows using GitHub CLI

GitHub CLI provides terminal-based GitHub management.

Authenticate:

```bash
gh auth login
```

List workflows:

```bash
gh workflow list
```

List workflow runs:

```bash
gh run list
```

View a workflow run:

```bash
gh run view RUN_ID
```

View logs:

```bash
gh run view RUN_ID --log
```

View failed logs:

```bash
gh run view RUN_ID --log-failed
```

Trigger a manual workflow:

```bash
gh workflow run hello.yaml
```

Trigger with input:

```bash
gh workflow run deploy.yaml \
  -f environment=staging \
  -f version=1.0.0
```

Watch execution:

```bash
gh run watch RUN_ID
```

Download artifacts:

```bash
gh run download RUN_ID
```

Re-run failed jobs:

```bash
gh run rerun RUN_ID --failed
```

Cancel a workflow:

```bash
gh run cancel RUN_ID
```

This is particularly useful for DevOps engineers working primarily through Linux terminals.

---

# Part 27 — GitHub Actions with SRE and Monitoring

## 93. How CI/CD supports SRE

GitHub Actions is not a replacement for Prometheus, Grafana or Loki.

Instead, it provides information about application changes and deployment execution.

```text
GitHub Actions
      │
      ├── Application Version
      ├── Commit SHA
      ├── Deployment Time
      ├── Test Results
      └── Deployment Status
               │
               ▼
        Production Application
               │
       ┌───────┼────────┐
       ▼       ▼        ▼
   Metrics    Logs    Traces
       │       │        │
       └───────┼────────┘
               ▼
             SRE
```

### Real-world incident

Suppose your banking application starts experiencing high P99 latency.

```text
10:00 — Application deployment completed
10:05 — P99 latency increased
10:07 — Database timeout errors increased
10:10 — Alert generated
```

The SRE team can correlate:

| Information | Source |
|---|---|
| Deployment timestamp | GitHub Actions |
| Source version | Git commit |
| Image version | Container registry |
| Application latency | Prometheus |
| Dashboard | Grafana |
| Error messages | Loki |
| Database behavior | Oracle monitoring |
| Kubernetes rollout | Kubernetes API |

This helps determine whether the incident is associated with a recent deployment.

---

## 94. DORA metrics

CI/CD systems can contribute data for measuring software delivery performance.

| Metric | Meaning |
|---|---|
| Deployment frequency | How frequently changes reach production |
| Change lead time | Time taken for a change to reach production |
| Change fail rate | Proportion of deployments requiring intervention |
| Failed deployment recovery time | Time required to recover from failed deployments |
| Deployment rework rate | Proportion of deployments involving unplanned corrective work |

GitHub Actions can provide deployment timestamps and workflow results, but accurate DORA measurements generally require correlation with deployment records and incident-management data.

A successful workflow does not necessarily mean a successful production outcome.

---

## 95. Deployment verification and rollback

A deployment pipeline should not stop after starting the application.

```text
Deploy Application
        │
        ▼
Check Container Status
        │
        ▼
Check Readiness
        │
        ▼
Execute Smoke Tests
        │
        ▼
Check Error Rate and Latency
        │
        ├── Healthy → Complete Deployment
        │
        └── Unhealthy → Stop Rollout / Recovery
```

Possible verification commands:

```bash
curl --fail http://APPLICATION/health
```

```bash
kubectl rollout status deployment/banking-app
```

```bash
kubectl get pods
```

For a Kubernetes deployment, an approved rollback might use:

```bash
kubectl rollout undo deployment/banking-app -n banking
```

For GitOps-managed workloads, reverting the desired-state change is generally more consistent with the reconciliation model.

Database migrations require separate rollback and compatibility planning. Rolling back the application image does not automatically roll back database schema changes.

---

# Part 28 — GitHub Actions vs Alternative CI/CD Tools

## 96. GitHub Actions vs Jenkins vs GitLab CI/CD

| Feature | GitHub Actions | Jenkins | GitLab CI/CD |
|---|---|---|---|
| Pipeline definition | YAML | Jenkinsfile/Groovy | YAML |
| Managed orchestration | Yes | Usually self-managed | Managed and self-managed options |
| Self-hosted execution | Yes | Yes | Yes |
| Repository integration | Native GitHub | Multiple providers | Native GitLab |
| Maintenance | Lower with hosted service | Higher for self-managed controller | Depends on deployment |
| Extension ecosystem | Actions | Plugins | Components and integrations |
| Cloud integration | Strong | Strong | Strong |
| Customization | High | Very high | High |
| Beginner accessibility | Relatively easy | More setup required | Relatively easy |

---

## 97. Other CI/CD and automation alternatives

| Technology | Best suited for |
|---|---|
| GitHub Actions | GitHub-based repositories and automation |
| Jenkins | Highly customized or legacy enterprise CI/CD |
| GitLab CI/CD | Integrated DevSecOps platform |
| Azure Pipelines | Microsoft enterprise environments |
| AWS CodePipeline | AWS-native delivery orchestration |
| AWS CodeBuild | Managed AWS build execution |
| Google Cloud Build | Google Cloud-native builds |
| CircleCI | Managed CI/CD |
| Tekton | Kubernetes-native pipelines |
| Argo Workflows | Kubernetes-native workflow orchestration |
| Argo CD | Kubernetes GitOps |
| Flux | Kubernetes GitOps |
| Spinnaker | Advanced multi-environment delivery |

### Which combination should you use?

| Scenario | Suitable combination |
|---|---|
| Small GitHub application | GitHub Actions |
| AWS EC2 application | GitHub Actions + OIDC + Systems Manager |
| Infrastructure automation | GitHub Actions + Terraform |
| Server configuration | GitHub Actions + Ansible |
| Kubernetes application | GitHub Actions + Argo CD |
| Large customized legacy enterprise | Jenkins or another centrally managed platform |
| Kubernetes-native build infrastructure | Tekton or containerized runner architecture |
| AI/ML application | GitHub Actions + model registry + cloud compute |

There is no universal CI/CD tool that is best for every environment.

---

# Part 29 — Complete Banking Application CI/CD Architecture

## 98. Enterprise-level architecture

```text
                        DEVELOPERS
                             │
                             ▼
                      Git Feature Branch
                             │
                             ▼
                        Pull Request
                             │
                             ▼
                    GITHUB ACTIONS CI
                 ┌───────────────────────┐
                 │ Syntax Validation     │
                 │ Unit Tests            │
                 │ Code Quality          │
                 │ Secret Scanning       │
                 │ Dependency Scanning   │
                 │ Database Integration  │
                 └───────────┬───────────┘
                             │
                       Required Review
                             │
                             ▼
                       Protected Main
                             │
                             ▼
                      BUILD PIPELINE
                 ┌───────────────────────┐
                 │ Docker Build          │
                 │ Container Scan        │
                 │ Artifact Signing      │
                 │ Publish Image         │
                 └───────────┬───────────┘
                             │
                             ▼
                      AMAZON ECR / GHCR
                             │
                             ▼
                      STAGING DEPLOYMENT
                             │
                     Integration Testing
                             │
                             ▼
                      Production Approval
                             │
                             ▼
                    ARGO CD / DEPLOYMENT
                             │
                             ▼
                     KUBERNETES CLUSTER
                             │
                             ▼
                     BANKING APPLICATION
                             │
                             ▼
                       ORACLE DATABASE


               ┌────────────────────────────┐
               │ Prometheus                 │
               │ Grafana                    │
               │ Loki                       │
               │ Tempo                      │
               └─────────────┬──────────────┘
                             │
                             ▼
                          SRE TEAM
```

### Responsibilities of each technology

| Technology | Responsibility |
|---|---|
| Git | Version control |
| GitHub | Repository hosting and collaboration |
| GitHub Actions | CI and automation |
| Pytest | Application testing |
| Trivy | Vulnerability scanning |
| Docker | Application packaging |
| ECR/GHCR | Container image storage |
| Terraform | Infrastructure provisioning |
| Ansible | Server configuration |
| Kubernetes | Container orchestration |
| Argo CD | Desired-state deployment |
| Oracle Database | Application data storage |
| Prometheus | Metrics collection |
| Grafana | Visualization |
| Loki | Log aggregation |
| Tempo | Distributed tracing |

---

# Part 30 — Recommended Practical Learning Sequence

For your SRE and DevOps training, I would teach GitHub Actions in the following progressive order.

| Lab | Topic | Practical outcome |
|---:|---|---|
| 1 | First workflow | Execute a shell command |
| 2 | Runner inspection | Understand the execution machine |
| 3 | Workflow events | Configure push and manual triggers |
| 4 | Jobs and steps | Understand execution structure |
| 5 | Job dependencies | Build sequential pipelines |
| 6 | Parallel jobs | Execute independent validations |
| 7 | Checkout action | Retrieve repository contents |
| 8 | Variables and contexts | Access workflow information |
| 9 | Step and job outputs | Transfer execution metadata |
| 10 | Conditions and exit codes | Handle failures |
| 11 | Matrix strategy | Test multiple versions |
| 12 | Artifacts | Transfer files between jobs |
| 13 | Caching | Accelerate dependency installation |
| 14 | Secrets and variables | Configure credentials safely |
| 15 | GitHub environments | Implement deployment controls |
| 16 | Python CI pipeline | Test an actual application |
| 17 | Docker CI pipeline | Build and test a container |
| 18 | Container registry | Publish versioned images |
| 19 | Self-hosted EC2 runner | Execute workflows on AWS |
| 20 | AWS OIDC | Authenticate without permanent AWS keys |
| 21 | EC2 deployment | Connect to deployment infrastructure |
| 22 | Terraform pipeline | Validate and provision infrastructure |
| 23 | Ansible pipeline | Automate server configuration |
| 24 | Database service containers | Run integration tests |
| 25 | Kubernetes deployment | Automate application rollout |
| 26 | Reusable workflows | Standardize pipelines |
| 27 | Security scanning | Implement DevSecOps checks |
| 28 | GitOps | Separate CI from continuous reconciliation |
| 29 | Monitoring and rollback | Connect CI/CD with SRE |
| 30 | Troubleshooting | Diagnose failed production workflows |

---

# Part 31 — GitHub Actions Cheat Sheet

## 99. Workflow YAML keywords

| Keyword | Purpose |
|---|---|
| `name` | Workflow, job or step name |
| `on` | Trigger |
| `jobs` | Job definitions |
| `runs-on` | Runner selection |
| `steps` | Job operations |
| `run` | Shell command |
| `uses` | Reusable action or workflow |
| `with` | Inputs |
| `env` | Environment variables |
| `needs` | Job dependencies |
| `if` | Conditional execution |
| `id` | Step identifier |
| `outputs` | Exposed job outputs |
| `permissions` | Workflow token permissions |
| `environment` | Deployment environment |
| `strategy` | Job execution strategy |
| `matrix` | Job combinations |
| `concurrency` | Concurrent execution control |
| `container` | Job container |
| `services` | Supporting containers |
| `defaults` | Default execution settings |
| `timeout-minutes` | Execution timeout |
| `continue-on-error` | Allows specified failures |

## 100. Special runner files

| File variable | Purpose |
|---|---|
| `$GITHUB_ENV` | Define variables for subsequent steps |
| `$GITHUB_OUTPUT` | Define step outputs |
| `$GITHUB_PATH` | Add directories to subsequent steps' PATH |
| `$GITHUB_STEP_SUMMARY` | Generate Markdown workflow summaries |

Example:

```yaml
- name: Generate workflow summary
  run: |
    echo "## Deployment Summary" >> "$GITHUB_STEP_SUMMARY"
    echo "- Application: Banking App" >> "$GITHUB_STEP_SUMMARY"
    echo "- Commit: $GITHUB_SHA" >> "$GITHUB_STEP_SUMMARY"
    echo "- Status: Successful" >> "$GITHUB_STEP_SUMMARY"
```

This creates a formatted summary in the workflow run interface.

---

# Official Learning Resources

| Resource | Purpose |
|---|---|
| [GitHub Actions Documentation](https://docs.github.com/en/actions?utm_source=chatgpt.com) | Complete official documentation |
| [Workflow Syntax Reference](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions?utm_source=chatgpt.com) | YAML keywords and syntax |
| [GitHub Actions Marketplace](https://github.com/marketplace?type=actions&utm_source=chatgpt.com) | Reusable actions |
| [GitHub Skills](https://skills.github.com/?utm_source=chatgpt.com) | Interactive practical exercises |
| [GitHub Actions Runner](https://github.com/actions/runner?utm_source=chatgpt.com) | Runner implementation and releases |
| [Checkout Action](https://github.com/actions/checkout?utm_source=chatgpt.com) | Checkout inputs and supported versions |
| [Setup Python Action](https://github.com/actions/setup-python?utm_source=chatgpt.com) | Python configuration |
| [AWS Credentials Action](https://github.com/aws-actions/configure-aws-credentials?utm_source=chatgpt.com) | AWS authentication and OIDC |
| [Terraform Setup Action](https://github.com/hashicorp/setup-terraform?utm_source=chatgpt.com) | Terraform runner configuration |
| [GitHub CLI Manual](https://cli.github.com/manual/?utm_source=chatgpt.com) | Terminal-based workflow management |
| [Actionlint](https://github.com/rhysd/actionlint?utm_source=chatgpt.com) | GitHub Actions workflow validation |
| [Act](https://github.com/nektos/act?utm_source=chatgpt.com) | Local execution of supported GitHub Actions workflows |
| [Argo CD Documentation](https://argo-cd.readthedocs.io/?utm_source=chatgpt.com) | Kubernetes GitOps deployment |

`actionlint` is particularly useful for checking workflow syntax before committing it. `act` can help with local workflow testing, although it does not perfectly reproduce every GitHub-hosted feature.

---

# The Most Important Concepts to Remember

```text
GitHub          → Stores source code and workflows

Event           → Determines when automation starts

Workflow        → Complete automation definition

Job             → Group of execution steps

Runner          → Machine that executes the job

Step            → Individual execution operation

Action          → Reusable automation component

run             → Executes shell commands

uses            → Executes reusable automation

needs           → Defines job dependencies

Matrix          → Generates multiple job combinations

Artifact        → Preserves generated files

Cache           → Accelerates future executions

Secret          → Stores sensitive configuration

Variable        → Stores ordinary configuration

Environment     → Controls deployment configuration

GITHUB_TOKEN    → Repository-scoped workflow authentication

OIDC            → Federated temporary cloud authentication

Concurrency     → Controls overlapping executions

CI              → Validates application changes

CD              → Prepares or deploys validated changes

GitOps          → Reconciles version-controlled desired state
```

**The fundamental skill of a GitHub Actions engineer is understanding where a command executes, under which identity it executes, what permissions it possesses, which systems it communicates with and what happens if it fails.**

---

**Lab assumptions and limitations:** I have structured this guide around your Ubuntu 24.04, AWS `us-east-1`, EC2, Oracle, Docker, Terraform, Ansible and Kubernetes training environment. I have selected Python and Flask for the demonstration application. The workflows have not been executed against your actual repositories or AWS account. Action major versions and dependency constraints are illustrative and have not been live-verified against the latest releases. Before production use, verify supported versions, pin dependencies and actions, configure the required IAM and repository permissions, and validate workflows in a disposable training environment.
