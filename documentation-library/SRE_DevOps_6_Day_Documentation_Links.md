# SRE and DevOps Documentation Links

Documentation for the six-day **Production / Platform Support – SRE / DevOps** TOC. Each topic has its own row.

Ubuntu command references use the Ubuntu 24.04 manual where useful. The Oracle links use Oracle Database 19c documentation. Kubernetes, Terraform, Ansible and monitoring links point to their public documentation.
All external links were checked for public access on 14 December 2026. 
## Day index

- [Day 1](#day-1) — Linux, Shell Scripting and Oracle/SQL Troubleshooting (Modules 1–3)
- [Day 2](#day-2) — CI/CD and Docker (Modules 4–6)
- [Day 3](#day-3) — Kubernetes Operations and Troubleshooting (Module 7)
- [Day 4](#day-4) — Terraform and Ansible Fundamentals (Modules 8–10)
- [Day 5](#day-5) — Ansible Operations, Observability and SRE Fundamentals (Modules 11–13)
- [Day 6](#day-6) — Incident Management, Reliability Automation and Capstone (Modules 14–16)

## Day 1

**Linux, Shell Scripting and Oracle/SQL Troubleshooting**

### Module 1: Linux Fundamentals for Production Support

| TOC topic | Documentation |
| --- | --- |
| Linux architecture and common enterprise distributions. | [Ubuntu Server administration guide](https://documentation.ubuntu.com/server/)<br>[Linux distributions and package management](https://training.linuxfoundation.org/training/introduction-to-linux/) |
| Linux file system hierarchy and essential directories. | [Linux filesystem hierarchy](https://www.freedesktop.org/software/systemd/man/latest/file-hierarchy.html) |
| User, group and permission management. | [Ubuntu user management](https://documentation.ubuntu.com/server/how-to/security/user-management/)<br>[GNU file permissions and modes](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html) |
| File and directory operations, ownership and permissions. | [GNU Coreutils manual (files, permissions, disk, and time)](https://www.gnu.org/software/coreutils/manual/html_node/index.html)<br>[GNU file permissions and modes](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html) |
| Process management: ps, top, htop, kill and process inspection. | [Linux ps process reference](https://man7.org/linux/man-pages/man1/ps.1.html)<br>[Linux top process reference](https://man7.org/linux/man-pages/man1/top.1.html)<br>[Ubuntu 24.04 htop reference](https://manpages.ubuntu.com/manpages/noble/en/man1/htop.1.html)<br>[Linux kill command reference](https://man7.org/linux/man-pages/man1/kill.1.html) |
| CPU, memory, disk and filesystem utilisation checks. | [Linux top process reference](https://man7.org/linux/man-pages/man1/top.1.html)<br>[Linux free memory reference](https://man7.org/linux/man-pages/man1/free.1.html)<br>[GNU df filesystem usage](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html)<br>[GNU du file and directory space usage](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html) |
| Service management using systemd and systemctl. | [systemctl service management](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) |
| Log locations and log inspection using journalctl, tail, grep, awk and sed. | [journalctl journal queries](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)<br>[GNU tail invocation](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html)<br>[GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)<br>[GNU awk manual](https://www.gnu.org/software/gawk/manual/gawk.html)<br>[GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html) |
| Network troubleshooting: ip, ss, ping, traceroute, nslookup/dig and curl. | [Linux ip address and route reference](https://man7.org/linux/man-pages/man8/ip.8.html)<br>[Linux ss socket reference](https://man7.org/linux/man-pages/man8/ss.8.html)<br>[Linux ping reference](https://man7.org/linux/man-pages/man8/ping.8.html)<br>[Linux traceroute command reference](https://manpages.debian.org/bookworm/traceroute/traceroute.db.1.en.html)<br>[BIND tools reference (dig and nslookup)](https://bind9.readthedocs.io/en/latest/manpages.html)<br>[curl command-line reference](https://curl.se/docs/manpage.html) |
| SSH connectivity and secure remote administration. | [Ubuntu OpenSSH server setup and authentication](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) |
| Common production issues: disk full, high CPU, memory pressure, process failure and connectivity problems. | [Brendan Gregg's Linux performance analysis checklist](https://www.brendangregg.com/USEmethod/use-linux.html)<br>[systemctl service management](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)<br>[GNU df filesystem usage](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html) |

### Module 2: Shell Scripting and Operational Automation

| TOC topic | Documentation |
| --- | --- |
| Bash scripting fundamentals and script execution. | [Bash shell scripts](https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html)<br>[GNU Bash reference manual](https://www.gnu.org/software/bash/manual/html_node/index.html) |
| Variables, command-line arguments and environment variables. | [Bash positional parameters](https://www.gnu.org/software/bash/manual/html_node/Positional-Parameters.html)<br>[Bash execution environment](https://www.gnu.org/software/bash/manual/html_node/Command-Execution-Environment.html) |
| Conditional statements, loops and functions. | [Bash conditional constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html)<br>[Bash looping constructs](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html)<br>[Bash shell functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html) |
| Exit codes, return values and command chaining. | [Bash exit status](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html)<br>[Bash command lists and AND/OR operators](https://www.gnu.org/software/bash/manual/html_node/Lists.html) |
| Input validation and error handling. | [Bash builtins including getopts, read, and trap](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html)<br>[Bash set options including errexit and pipefail](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) |
| Working with files, directories and text output. | [GNU Coreutils manual (files, permissions, disk, and time)](https://www.gnu.org/software/coreutils/manual/html_node/index.html)<br>[GNU find command reference](https://man7.org/linux/man-pages/man1/find.1.html)<br>[Bash redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) |
| Scheduling scripts using cron. | [Ubuntu 24.04 crontab format and scheduling](https://manpages.ubuntu.com/manpages/noble/en/man5/crontab.5.html) |
| Logging, timestamps and execution history. | [Linux logger command](https://man7.org/linux/man-pages/man1/logger.1.html)<br>[GNU date timestamps and formatting](https://www.gnu.org/software/coreutils/manual/html_node/date-invocation.html)<br>[Bash redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) |
| Scripts for health checks, log cleanup, service validation and backup checks. | [curl command-line reference](https://curl.se/docs/manpage.html)<br>[GNU find command reference](https://man7.org/linux/man-pages/man1/find.1.html)<br>[GNU tar backup and archive manual](https://www.gnu.org/software/tar/manual/html_node/index.html)<br>[systemctl service management](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) |
| Safe scripting practices and secure handling of credentials. | [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)<br>[Bash quoting rules](https://www.gnu.org/software/bash/manual/html_node/Quoting.html)<br>[OWASP secrets management guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) |
| Building reusable operational scripts. | [Bash shell functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)<br>[Bash builtins including getopts, read, and trap](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html)<br>[ShellCheck rules and examples](https://www.shellcheck.net/wiki/) |

### Module 3: Oracle/SQL and Application Connectivity Troubleshooting

| TOC topic | Documentation |
| --- | --- |
| Database connectivity architecture and application-to-database communication. | [Oracle Database architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/introduction-to-oracle-database.html)<br>[Oracle Net Services Admin Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/) |
| Oracle database concepts relevant to production support. | [Oracle Database architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/introduction-to-oracle-database.html) |
| Connection strings, listener, service names, ports and authentication. | [Oracle connection identifiers and naming methods](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-naming-methods.html)<br>[Oracle Net Services Admin Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/) |
| Basic SQL queries for validating application data and database availability. | [Oracle SELECT SQL reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)<br>[Oracle SQL*Plus User Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/) |
| Understanding sessions, locks and blocking at a support level. | [Oracle concurrency, locks, and consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)<br>[Oracle V$SESSION reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html) |
| Common database errors and connection failure symptoms. | [Oracle Net troubleshooting, traces, and error messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/troubleshooting-oracle-net-services.html)<br>[Oracle ORA-12514 cause and action](https://docs.oracle.com/error-help/db/ora-12514/) |
| Connection pool exhaustion and timeout troubleshooting concepts. | [Oracle Universal Connection Pool guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjucp/)<br>[Oracle Net troubleshooting, traces, and error messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/troubleshooting-oracle-net-services.html) |
| Slow query symptoms and basic execution plan awareness. | [Oracle execution-plan generation and display](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html) |
| Transactions, commit and rollback concepts. | [Oracle transactions, COMMIT, and ROLLBACK](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html) |
| Using application logs and database evidence during triage. | [Oracle diagnostic data and ADR](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)<br>[Oracle Net troubleshooting, traces, and error messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/troubleshooting-oracle-net-services.html) |
| Evidence collection and escalation to DBA teams. | [Oracle diagnostic data and ADR](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)<br>[Google SRE Workbook incident response](https://sre.google/workbook/incident-response/) |

## Day 2

**CI/CD and Docker**

### Module 4: Git and Version Control for Operations

| TOC topic | Documentation |
| --- | --- |
| Introduction to Git and distributed version control. | [Pro Git introduction to version control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) |
| Repositories, working tree, staging area and commits. | [Pro Git recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) |
| Branching strategies and feature branches. | [Pro Git basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)<br>[Pro Git branching workflows](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows) |
| Merge, rebase and conflict resolution concepts. | [Pro Git basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)<br>[Pro Git rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) |
| Pull requests and code review workflow. | [GitHub pull requests and code review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) |
| Tags, releases and versioning. | [Pro Git tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging)<br>[GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)<br>[Semantic Versioning specification](https://semver.org/) |
| Managing configuration and deployment files in Git. | [Git ignore patterns](https://git-scm.com/docs/gitignore)<br>[Git attributes reference](https://git-scm.com/docs/gitattributes)<br>[Pro Git branching workflows](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows) |
| Common Git issues and recovery commands. | [Pro Git undoing changes](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things)<br>[Git reflog recovery reference](https://git-scm.com/docs/git-reflog) |
| Secure repository access and credential handling. | [Git credential storage](https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage) |

### Module 5: CI/CD Pipelines and Deployment Support

| TOC topic | Documentation |
| --- | --- |
| CI/CD concepts and benefits for reliable software delivery. | [Red Hat CI/CD overview](https://www.redhat.com/en/topics/devops/what-is-ci-cd)<br>[GitHub Actions concepts](https://docs.github.com/en/actions/concepts) |
| Continuous Integration and Continuous Delivery/Deployment. | [Red Hat CI/CD overview](https://www.redhat.com/en/topics/devops/what-is-ci-cd) |
| Pipeline stages: source, build, test, package, deploy and verify. | [GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)<br>[AWS Builders' Library safe deployment validation](https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments/) |
| Pipeline as code and configuration fundamentals. | [GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) |
| Build artefacts and version management. | [GitHub Actions workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)<br>[GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)<br>[Semantic Versioning specification](https://semver.org/) |
| Environment variables, secrets and deployment configuration. | [GitHub Actions variables](https://docs.github.com/en/actions/concepts/workflows-and-actions/variables)<br>[GitHub Actions secrets](https://docs.github.com/en/actions/concepts/security/secrets)<br>[GitHub deployment environments and protection](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) |
| Deployment strategies: rolling, blue-green and canary overview. | [AWS deployment strategies](https://docs.aws.amazon.com/whitepapers/latest/overview-deployment-options/deployment-strategies.html)<br>[Google SRE canarying releases](https://sre.google/workbook/canarying-releases/) |
| Approvals, gates and rollback planning. | [GitHub deployment environments and protection](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments)<br>[Google SRE canarying releases](https://sre.google/workbook/canarying-releases/) |
| Pipeline logs, failed stages and common troubleshooting patterns. | [GitHub Actions workflow run logs](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/monitoring-workflows/using-workflow-run-logs) |
| Post-deployment validation and smoke testing. | [AWS Builders' Library safe deployment validation](https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments/)<br>[GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) |

### Module 6: Docker and Container Operations

| TOC topic | Documentation |
| --- | --- |
| Containerisation concepts and architecture. | [Docker Engine architecture](https://docs.docker.com/engine/)<br>[Docker introduction to containers](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) |
| Containers versus virtual machines. | [Docker introduction to containers](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) |
| Docker Engine, images, containers and registries. | [Docker Engine architecture](https://docs.docker.com/engine/)<br>[Docker images and storage layers](https://docs.docker.com/engine/storage/drivers/)<br>[Docker Hub registry and repositories](https://docs.docker.com/docker-hub/) |
| Dockerfile instructions and image build process. | [Dockerfile instructions](https://docs.docker.com/reference/dockerfile/)<br>[Docker image-building best practices](https://docs.docker.com/build/building/best-practices/) |
| Running, inspecting and managing containers. | [Docker run reference (environment, ports and lifecycle)](https://docs.docker.com/reference/cli/docker/container/run/)<br>[Docker container inspect](https://docs.docker.com/reference/cli/docker/container/inspect/) |
| Container networking and port mapping. | [Docker container networking](https://docs.docker.com/engine/network/)<br>[Docker run reference (environment, ports and lifecycle)](https://docs.docker.com/reference/cli/docker/container/run/) |
| Volumes and persistent data. | [Docker volumes and persistence](https://docs.docker.com/engine/storage/volumes/) |
| Environment variables and container configuration. | [Docker run reference (environment, ports and lifecycle)](https://docs.docker.com/reference/cli/docker/container/run/)<br>[Environment variables in Docker Compose](https://docs.docker.com/compose/how-tos/environment-variables/) |
| Docker Compose fundamentals. | [Docker Compose quickstart](https://docs.docker.com/compose/gettingstarted/) |
| Container logs, resource usage and troubleshooting. | [Docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/)<br>[Docker container stats](https://docs.docker.com/reference/cli/docker/container/stats/)<br>[Docker container inspect](https://docs.docker.com/reference/cli/docker/container/inspect/) |
| Image tagging, versioning and security basics. | [Docker image tag reference](https://docs.docker.com/reference/cli/docker/image/tag/)<br>[Semantic Versioning specification](https://semver.org/)<br>[Docker Engine security](https://docs.docker.com/engine/security/) |

## Day 3

**Kubernetes Operations and Troubleshooting**

### Module 7: Kubernetes Operations and Troubleshooting

| TOC topic | Documentation |
| --- | --- |
| Kubernetes architecture: control plane and worker nodes. | [Kubernetes cluster architecture](https://kubernetes.io/docs/concepts/architecture/) |
| Pods, Deployments, ReplicaSets and Namespaces. | [Kubernetes Pods](https://kubernetes.io/docs/concepts/workloads/pods/)<br>[Kubernetes Deployments, rollout and scaling](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)<br>[Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)<br>[Kubernetes namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) |
| Services, labels, selectors and service discovery. | [Kubernetes Services and selectors](https://kubernetes.io/docs/concepts/services-networking/service/)<br>[Kubernetes labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)<br>[Kubernetes service and pod DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) |
| ConfigMaps and Secrets. | [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)<br>[Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) |
| Ingress and external access concepts. | [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) |
| Requests, limits and resource scheduling. | [Kubernetes resource requests, limits, and scheduling](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| Rolling updates, rollbacks and scaling. | [Kubernetes Deployments, rollout and scaling](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) |
| Persistent Volumes and Persistent Volume Claims overview. | [Kubernetes persistent volumes and claims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) |
| Operational commands: get, describe, logs, exec and events. | [kubectl command reference](https://kubernetes.io/docs/reference/kubectl/) |
| Common issues: CrashLoopBackOff, ImagePullBackOff, Pending pods and failed probes. | [Kubernetes Pod troubleshooting](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)<br>[Kubernetes liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) |
| Application, service and cluster-level troubleshooting workflow. | [Kubernetes Pod troubleshooting](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)<br>[Kubernetes Service troubleshooting](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)<br>[Kubernetes cluster troubleshooting](https://kubernetes.io/docs/tasks/debug/debug-cluster/) |

## Day 4

**Terraform and Ansible Fundamentals**

### Module 8: Terraform Fundamentals and Architecture

| TOC topic | Documentation |
| --- | --- |
| Introduction to Infrastructure as Code (IaC). | [HashiCorp introduction to Terraform and IaC](https://developer.hashicorp.com/terraform/intro) |
| Terraform architecture and declarative configuration model. | [HashiCorp introduction to Terraform and IaC](https://developer.hashicorp.com/terraform/intro)<br>[Terraform write, plan and apply workflow](https://developer.hashicorp.com/terraform/intro/core-workflow)<br>[Terraform configuration syntax](https://developer.hashicorp.com/terraform/language/syntax/configuration) |
| Terraform workflow: init, validate, plan, apply and destroy. | [Terraform init reference](https://developer.hashicorp.com/terraform/cli/commands/init)<br>[Terraform validate reference](https://developer.hashicorp.com/terraform/cli/commands/validate)<br>[Terraform plan, refresh-only and destroy planning](https://developer.hashicorp.com/terraform/cli/commands/plan)<br>[Terraform apply and saved plans](https://developer.hashicorp.com/terraform/cli/commands/apply)<br>[Terraform destroy reference](https://developer.hashicorp.com/terraform/cli/commands/destroy) |
| Providers, resources and data sources. | [Terraform provider configuration](https://developer.hashicorp.com/terraform/language/providers/configuration)<br>[Terraform resource configuration](https://developer.hashicorp.com/terraform/language/resources/syntax)<br>[Terraform data source configuration](https://developer.hashicorp.com/terraform/language/data-sources) |
| Terraform configuration language (HCL) fundamentals. | [Terraform configuration syntax](https://developer.hashicorp.com/terraform/language/syntax/configuration) |
| Variables, outputs, locals and expressions. | [Terraform variables, outputs, and local values](https://developer.hashicorp.com/terraform/language/values)<br>[Terraform expressions](https://developer.hashicorp.com/terraform/language/expressions) |
| Resource dependencies and references. | [Terraform explicit and implicit dependencies](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)<br>[Terraform expressions](https://developer.hashicorp.com/terraform/language/expressions) |
| Terraform state: purpose, lifecycle and handling. | [Purpose of Terraform state](https://developer.hashicorp.com/terraform/language/state/purpose)<br>[Terraform plan, refresh-only and destroy planning](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| State storage concepts and remote backend overview. | [Terraform backend configuration](https://developer.hashicorp.com/terraform/language/settings/backends/configuration)<br>[Terraform remote state sharing](https://developer.hashicorp.com/terraform/language/state/remote) |
| Modules and reusable infrastructure definitions. | [Terraform child module syntax](https://developer.hashicorp.com/terraform/language/modules/syntax)<br>[Standard Terraform module structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure) |
| Environment separation and workspace concepts. | [Terraform CLI workspaces and isolation guidance](https://developer.hashicorp.com/terraform/cli/workspaces) |
| Terraform formatting, validation and documentation practices. | [Terraform fmt reference](https://developer.hashicorp.com/terraform/cli/commands/fmt)<br>[Terraform validate reference](https://developer.hashicorp.com/terraform/cli/commands/validate)<br>[Terraform style and documentation guide](https://developer.hashicorp.com/terraform/language/style) |

### Module 9: Terraform for Production Infrastructure Automation

| TOC topic | Documentation |
| --- | --- |
| Provisioning compute, network and storage resources using Terraform concepts. | [Terraform EC2 instance, networking references and EBS block devices](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)<br>[Terraform AWS VPC resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc) |
| Using variables and outputs to create reusable configurations. | [Terraform variables, outputs, and local values](https://developer.hashicorp.com/terraform/language/values)<br>[Terraform output reference](https://developer.hashicorp.com/terraform/cli/commands/output) |
| Module structure and module reuse. | [Standard Terraform module structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)<br>[Terraform child module syntax](https://developer.hashicorp.com/terraform/language/modules/syntax) |
| Managing resource dependencies and lifecycle settings. | [Terraform explicit and implicit dependencies](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)<br>[Terraform lifecycle behavior and replacement rules](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) |
| State management, locking and drift detection concepts. | [Purpose of Terraform state](https://developer.hashicorp.com/terraform/language/state/purpose)<br>[Terraform state locking](https://developer.hashicorp.com/terraform/language/state/locking)<br>[HashiCorp tutorial on detecting and managing drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift) |
| Importing existing resources and managing configuration drift. | [Terraform resource import](https://developer.hashicorp.com/terraform/language/import)<br>[HashiCorp tutorial on detecting and managing drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift) |
| Terraform in CI/CD pipelines. | [HashiCorp Terraform automation workflow](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform)<br>[GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) |
| Plan review, approval and controlled apply workflows. | [Terraform plan, refresh-only and destroy planning](https://developer.hashicorp.com/terraform/cli/commands/plan)<br>[Terraform apply and saved plans](https://developer.hashicorp.com/terraform/cli/commands/apply)<br>[GitHub deployment environments and protection](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) |
| Secrets and sensitive variable handling. | [Terraform sensitive state and plan data](https://developer.hashicorp.com/terraform/language/state/sensitive-data)<br>[OWASP secrets management guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) |
| Remote state, collaboration and team workflows. | [Terraform remote state sharing](https://developer.hashicorp.com/terraform/language/state/remote)<br>[Terraform S3 backend and state locking](https://developer.hashicorp.com/terraform/language/backend/s3)<br>[HashiCorp Terraform automation workflow](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform) |
| Terraform troubleshooting and common errors. | [Terraform troubleshooting logs](https://developer.hashicorp.com/terraform/internals/debugging)<br>[Terraform validate reference](https://developer.hashicorp.com/terraform/cli/commands/validate) |
| Infrastructure change management, rollback limitations and safe operations. | [Terraform plan, refresh-only and destroy planning](https://developer.hashicorp.com/terraform/cli/commands/plan)<br>[Terraform lifecycle behavior and replacement rules](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)<br>[AWS Builders' Library safe deployment validation](https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments/) |

### Module 10: Ansible Fundamentals and Architecture

| TOC topic | Documentation |
| --- | --- |
| Introduction to configuration management and Ansible. | [Getting started with Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html)<br>[Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html) |
| Ansible architecture: control node and managed nodes. | [Ansible installation and node requirements](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)<br>[Getting started with Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html) |
| Agentless execution and SSH connectivity. | [Ansible SSH, keys, and connection details](https://docs.ansible.com/projects/ansible/latest/inventory_guide/connection_details.html)<br>[Ansible installation and node requirements](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html) |
| Inventory files: static and dynamic inventory concepts. | [Ansible static inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)<br>[Ansible dynamic inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_dynamic_inventory.html) |
| Ad-hoc commands and modules. | [Ansible ad hoc commands and module examples](https://docs.ansible.com/projects/ansible/latest/command_guide/intro_adhoc.html) |
| Playbooks and YAML fundamentals. | [Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)<br>[Ansible YAML syntax](https://docs.ansible.com/projects/ansible/latest/reference_appendices/YAMLSyntax.html) |
| Tasks, handlers, facts and variables. | [Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)<br>[Ansible handlers and notifications](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html)<br>[Ansible facts and magic variables](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html)<br>[Ansible variable usage and precedence](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html) |
| Privilege escalation and become. | [Ansible privilege escalation and become](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_privilege_escalation.html) |
| Idempotency and repeatable configuration. | [Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)<br>[Ansible package module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/package_module.html) |
| Ansible roles and reusable project structure. | [Ansible reusable roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html) |
| Ansible configuration and execution options. | [Ansible configuration settings](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html)<br>[ansible-playbook command options](https://docs.ansible.com/projects/ansible/latest/cli/ansible-playbook.html) |

## Day 5

**Ansible Operations, Observability and SRE Fundamentals**

### Module 11: Ansible for Production Support and Operational Automation

| TOC topic | Documentation |
| --- | --- |
| Automating Linux user, package, file and service management. | [Ansible user module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/user_module.html)<br>[Ansible package module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/package_module.html)<br>[Ansible file module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html)<br>[Ansible service module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/service_module.html) |
| Templates and Jinja2 basics. | [Ansible template module and validation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html)<br>[Jinja template syntax](https://jinja.palletsprojects.com/en/stable/templates/) |
| Variables, facts and conditional task execution. | [Ansible variable usage and precedence](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html)<br>[Ansible facts and magic variables](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html)<br>[Ansible conditionals](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_conditionals.html) |
| Loops, tags and task organisation. | [Ansible loops and retries](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_loops.html)<br>[Ansible task tags](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_tags.html)<br>[Ansible task blocks and rescue sections](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_blocks.html) |
| Roles and reusable automation components. | [Ansible reusable roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html) |
| Managing configuration files across multiple hosts. | [Ansible template module and validation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html)<br>[Ansible file module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html)<br>[Ansible static inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html) |
| Application deployment and service configuration patterns. | [Ansible reusable roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html)<br>[Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)<br>[Ansible service module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/service_module.html)<br>[Ansible URI module for service checks](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/uri_module.html) |
| Secrets management using Ansible Vault concepts. | [Ansible Vault guide](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html) |
| Error handling, retries, checks and safe execution. | [Ansible failed conditions and error handling](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_error_handling.html)<br>[Ansible loops and retries](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_loops.html)<br>[Ansible URI module for service checks](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/uri_module.html) |
| Check mode, diff mode and validation before changes. | [Ansible check mode and diff mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html)<br>[ansible-playbook command options](https://docs.ansible.com/projects/ansible/latest/cli/ansible-playbook.html)<br>[Ansible template module and validation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html) |
| Integrating Ansible with Git and CI/CD pipelines. | [Pro Git branching workflows](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows)<br>[GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)<br>[Ansible Lint CI integration](https://ansible.readthedocs.io/projects/lint/installing/) |
| Terraform versus Ansible: provisioning and configuration management responsibilities. | [HashiCorp introduction to Terraform and IaC](https://developer.hashicorp.com/terraform/intro)<br>[Getting started with Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html) |
| Combining Terraform and Ansible in an infrastructure delivery workflow. | [Terraform output reference](https://developer.hashicorp.com/terraform/cli/commands/output)<br>[Ansible static inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)<br>[Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html) |

### Module 12: Monitoring, Logging and Observability

| TOC topic | Documentation |
| --- | --- |
| Monitoring versus observability and operational use cases. | [OpenTelemetry observability primer](https://opentelemetry.io/docs/concepts/observability-primer/)<br>[Google SRE monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/) |
| The three pillars: metrics, logs and traces. | [OpenTelemetry metrics, logs, and traces](https://opentelemetry.io/docs/concepts/signals/) |
| Infrastructure, application and service monitoring. | [Google SRE monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)<br>[Google SRE Workbook on monitoring](https://sre.google/workbook/monitoring/)<br>[Prometheus Node Exporter for host resource metrics](https://prometheus.io/docs/guides/node-exporter/) |
| Log levels, structured logging and correlation identifiers. | [OpenTelemetry log data model and severity](https://opentelemetry.io/docs/specs/otel/logs/data-model/)<br>[OpenTelemetry logs and correlation](https://opentelemetry.io/docs/concepts/signals/logs/) |
| Centralised logging concepts and log search patterns. | [Grafana Loki log aggregation](https://grafana.com/docs/loki/latest/)<br>[Grafana Loki LogQL search and parsing](https://grafana.com/docs/loki/latest/query/) |
| Metrics, labels, exporters and time-series data. | [Prometheus data model and labels](https://prometheus.io/docs/concepts/data_model/)<br>[Prometheus metric types](https://prometheus.io/docs/concepts/metric_types/)<br>[Prometheus exporters and integrations](https://prometheus.io/docs/instrumenting/exporters/) |
| Prometheus architecture and data collection model. | [Prometheus architecture and pull model](https://prometheus.io/docs/introduction/overview/)<br>[Prometheus getting started and scraping](https://prometheus.io/docs/prometheus/latest/getting_started/) |
| PromQL fundamentals and metric query concepts. | [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)<br>[PromQL functions including rate and histogram_quantile](https://prometheus.io/docs/prometheus/latest/querying/functions/) |
| Grafana dashboards, panels, variables and alerting concepts. | [Grafana dashboards and panels](https://grafana.com/docs/grafana/latest/dashboards/)<br>[Grafana dashboard variables](https://grafana.com/docs/grafana/latest/dashboards/variables/)<br>[Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/) |
| Alert design, thresholds, noise reduction and escalation. | [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)<br>[Alertmanager routing, grouping, and inhibition](https://prometheus.io/docs/alerting/latest/alertmanager/)<br>[Google SRE Workbook on SLO alerting and burn rate](https://sre.google/workbook/alerting-on-slos/) |
| Monitoring CPU, memory, disk, network, application and service health. | [Prometheus Node Exporter for host resource metrics](https://prometheus.io/docs/guides/node-exporter/)<br>[Google SRE monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)<br>[Google SRE Workbook on monitoring](https://sre.google/workbook/monitoring/) |
| Using telemetry to troubleshoot performance and availability issues. | [Google SRE effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)<br>[Google SRE Workbook on monitoring](https://sre.google/workbook/monitoring/)<br>[Grafana Loki LogQL search and parsing](https://grafana.com/docs/loki/latest/query/) |

### Module 13: SRE Fundamentals, SLIs, SLOs, SLAs and Error Budgets

| TOC topic | Documentation |
| --- | --- |
| Introduction to Site Reliability Engineering and its principles. | [Google SRE introduction and principles](https://sre.google/sre-book/introduction/) |
| SRE versus traditional IT operations and DevOps. | [Google SRE and DevOps relationship](https://sre.google/workbook/how-sre-relates/)<br>[Google SRE introduction and principles](https://sre.google/sre-book/introduction/) |
| Service reliability, availability, latency, throughput and correctness. | [Google SRE service-level objectives including SLI and SLA](https://sre.google/sre-book/service-level-objectives/)<br>[Google SRE monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/) |
| Service Level Indicators (SLIs) and selecting meaningful measurements. | [Google SRE Workbook implementation and SLI specifications](https://sre.google/workbook/implementing-slos/)<br>[Google SRE service-level objectives including SLI and SLA](https://sre.google/sre-book/service-level-objectives/) |
| Service Level Objectives (SLOs) and target definition. | [Google SRE service-level objectives including SLI and SLA](https://sre.google/sre-book/service-level-objectives/)<br>[Google SRE Workbook implementation and SLI specifications](https://sre.google/workbook/implementing-slos/) |
| Service Level Agreements (SLAs) and business commitments. | [Google SRE service-level objectives including SLI and SLA](https://sre.google/sre-book/service-level-objectives/) |
| Relationship between SLI, SLO and SLA. | [Google SRE service-level objectives including SLI and SLA](https://sre.google/sre-book/service-level-objectives/)<br>[Google SRE Workbook implementation and SLI specifications](https://sre.google/workbook/implementing-slos/) |
| Error budgets and balancing reliability with delivery speed. | [Google SRE example error budget policy](https://sre.google/workbook/error-budget-policy/)<br>[Google SRE Workbook on SLO alerting and burn rate](https://sre.google/workbook/alerting-on-slos/) |
| Toil identification and operational automation. | [Google SRE eliminating toil](https://sre.google/sre-book/eliminating-toil/)<br>[Google SRE Workbook on eliminating toil](https://sre.google/workbook/eliminating-toil/) |
| Reliability patterns: redundancy, graceful degradation and fault tolerance. | [Google SRE handling overload](https://sre.google/sre-book/handling-overload/)<br>[Google SRE preventing cascading failures](https://sre.google/sre-book/addressing-cascading-failures/) |
| Capacity planning, performance and resilience fundamentals. | [Google SRE capacity planning](https://sre.google/sre-book/software-engineering-in-sre/)<br>[Google SRE handling overload](https://sre.google/sre-book/handling-overload/)<br>[Google SRE preventing cascading failures](https://sre.google/sre-book/addressing-cascading-failures/) |
| Operational readiness and service ownership. | [Google SRE production readiness and engagement](https://sre.google/sre-book/evolving-sre-engagement-model/) |

## Day 6

**Incident Management, Reliability Automation and Capstone**

### Module 14: Incident Management, RCA and Production Reliability

| TOC topic | Documentation |
| --- | --- |
| Incident management lifecycle: detection, triage, response, recovery and closure. | [Google SRE Workbook incident response](https://sre.google/workbook/incident-response/)<br>[Google SRE managing incidents](https://sre.google/sre-book/managing-incidents/) |
| Incident severity, priority, impact and escalation. | [Atlassian incident severity levels and priority](https://www.atlassian.com/incident-management/kpis/severity-levels)<br>[Google SRE Workbook incident response](https://sre.google/workbook/incident-response/) |
| Roles and responsibilities during incident response. | [Google SRE managing incidents](https://sre.google/sre-book/managing-incidents/)<br>[Google SRE Workbook incident response](https://sre.google/workbook/incident-response/) |
| Communication, status updates and stakeholder coordination. | [Atlassian incident communication guidance](https://www.atlassian.com/incident-management/incident-communication)<br>[Google SRE Workbook incident response](https://sre.google/workbook/incident-response/) |
| Runbooks, playbooks and standard operating procedures. | [AWS Well-Architected runbooks for operational procedures](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_ready_to_support_use_runbooks.html)<br>[AWS Well-Architected playbooks for issue investigation](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_ready_to_support_use_playbooks.html) |
| Troubleshooting methodology and evidence collection. | [Google SRE effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)<br>[Google SRE Workbook incident response](https://sre.google/workbook/incident-response/) |
| Root Cause Analysis (RCA) and blameless postmortems. | [Google SRE blameless postmortem culture](https://sre.google/sre-book/postmortem-culture/)<br>[Google SRE Workbook on postmortems and actionable follow-ups](https://sre.google/workbook/postmortem-culture/) |
| Five Whys, fishbone analysis and timeline reconstruction. | [IHI Five Whys root cause technique](https://www.ihi.org/library/tools/5-whys-finding-root-cause)<br>[IHI fishbone cause-and-effect diagram](https://www.ihi.org/library/tools/cause-and-effect-diagram)<br>[Google SRE Workbook on postmortems and actionable follow-ups](https://sre.google/workbook/postmortem-culture/) |
| Corrective and preventive actions. | [Google SRE Workbook on postmortems and actionable follow-ups](https://sre.google/workbook/postmortem-culture/) |
| Problem management and recurring incident reduction. | [Atlassian ITSM problem management](https://www.atlassian.com/itsm/problem-management)<br>[Google SRE Workbook on postmortems and actionable follow-ups](https://sre.google/workbook/postmortem-culture/) |
| Change management and release-related incident prevention. | [Google SRE release engineering](https://sre.google/sre-book/release-engineering/)<br>[Google SRE canarying releases](https://sre.google/workbook/canarying-releases/)<br>[AWS Builders' Library safe deployment validation](https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments/) |
| Disaster recovery, backup and service continuity concepts. | [AWS Well-Architected disaster recovery planning](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html) |

### Module 15: Production Automation and Reliability Engineering Practices

| TOC topic | Documentation |
| --- | --- |
| Identifying manual operational tasks suitable for automation. | [Google SRE Workbook on eliminating toil](https://sre.google/workbook/eliminating-toil/)<br>[Google SRE evolution of automation](https://sre.google/sre-book/automation-at-google/) |
| Automated health checks and service recovery patterns. | [Google SRE monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)<br>[Ansible URI module for service checks](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/uri_module.html)<br>[AWS Systems Manager Automation concepts and runbooks](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html) |
| Scheduled operational jobs and event-driven automation. | [Ubuntu 24.04 crontab format and scheduling](https://manpages.ubuntu.com/manpages/noble/en/man5/crontab.5.html)<br>[AWS EventBridge Scheduler concepts](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| Safe remediation and approval-based automation. | [AWS Automation approval step](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-action-approve.html)<br>[Ansible check mode and diff mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html) |
| Automating log analysis, disk checks and service validation. | [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)<br>[GNU df filesystem usage](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html)<br>[curl command-line reference](https://curl.se/docs/manpage.html) |
| Integrating scripts with monitoring and alerting workflows. | [Alertmanager receivers and webhook configuration](https://prometheus.io/docs/alerting/latest/configuration/)<br>[curl command-line reference](https://curl.se/docs/manpage.html) |
| Deployment verification and automated rollback concepts. | [AWS Builders' Library safe deployment validation](https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments/)<br>[Google SRE canarying releases](https://sre.google/workbook/canarying-releases/) |
| Runbook automation and self-service operations. | [AWS Systems Manager Automation concepts and runbooks](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html)<br>[AWS Well-Architected runbooks for operational procedures](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_ready_to_support_use_runbooks.html) |
| Testing, auditability and change traceability for automation. | [Google SRE testing for reliability](https://sre.google/sre-book/testing-reliability/)<br>[AWS CloudTrail audit events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[Pro Git recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) |
| Continuous improvement and operational metrics. | [DORA delivery performance metrics](https://dora.dev/guides/dora-metrics-four-keys/)<br>[Google SRE Workbook on eliminating toil](https://sre.google/workbook/eliminating-toil/) |

### Module 16: End-to-End Capstone Exercise

| TOC topic | Documentation |
| --- | --- |
| Review the application and infrastructure requirements. | [AWS Linux EC2 first-instance walkthrough](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)<br>[Google SRE production readiness and engagement](https://sre.google/sre-book/evolving-sre-engagement-model/) |
| Use Terraform to provision approved lab resources and review the execution plan. | [Terraform EC2 instance, networking references and EBS block devices](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)<br>[Terraform plan, refresh-only and destroy planning](https://developer.hashicorp.com/terraform/cli/commands/plan)<br>[Terraform apply and saved plans](https://developer.hashicorp.com/terraform/cli/commands/apply)<br>[AWS CLI named profiles and credentials files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) |
| Use Ansible to configure the managed host, install dependencies and manage services. | [Ansible static inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)<br>[Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)<br>[Ansible package module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/package_module.html)<br>[Ansible service module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/service_module.html) |
| Build or deploy a sample Docker application and inspect its runtime behaviour. | [Dockerfile instructions](https://docs.docker.com/reference/dockerfile/)<br>[Docker Compose quickstart](https://docs.docker.com/compose/gettingstarted/)<br>[Docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/) |
| Where a Kubernetes lab is available, deploy or inspect the application workload. | [Kubernetes Deployments, rollout and scaling](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)<br>[kubectl command reference](https://kubernetes.io/docs/reference/kubectl/)<br>[Kubernetes Pod troubleshooting](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/) |
| Use Prometheus/Grafana or prepared telemetry to detect a simulated issue. | [Prometheus getting started and scraping](https://prometheus.io/docs/prometheus/latest/getting_started/)<br>[Grafana Prometheus data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/)<br>[Grafana dashboards and panels](https://grafana.com/docs/grafana/latest/dashboards/)<br>[PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) |
| Troubleshoot the issue using Linux commands, application logs and service metrics. | [Google SRE effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)<br>[journalctl journal queries](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)<br>[Docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/)<br>[PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) |
| Apply a safe recovery action using an approved runbook or Ansible playbook. | [AWS Well-Architected runbooks for operational procedures](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_ready_to_support_use_runbooks.html)<br>[Ansible playbooks, tasks, and idempotency](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)<br>[Ansible check mode and diff mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html) |
| Validate service recovery, document the incident timeline and complete an RCA. | [Google SRE Workbook incident response](https://sre.google/workbook/incident-response/)<br>[Google SRE Workbook on postmortems and actionable follow-ups](https://sre.google/workbook/postmortem-culture/) |
| Clean up lab infrastructure using the approved Terraform workflow. | [Terraform plan, refresh-only and destroy planning](https://developer.hashicorp.com/terraform/cli/commands/plan)<br>[Terraform destroy reference](https://developer.hashicorp.com/terraform/cli/commands/destroy) |
