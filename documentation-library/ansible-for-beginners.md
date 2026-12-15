# Ansible — Complete Beginner-to-DevOps and SRE Guide

Ansible is an **IT automation and configuration management tool** that allows us to configure servers, install software, manage users, deploy applications, apply security configurations and perform operational tasks across multiple machines.

While Terraform primarily creates and manages infrastructure, Ansible primarily configures and manages what happens inside that infrastructure.

We will understand Ansible from the fundamentals, including its architecture, how it communicates with remote servers, authentication, SSH, inventory, modules, playbooks, roles, variables, permissions, security, troubleshooting and real-world production use cases.

For practical exercises, we will use Ubuntu 24.04 EC2 instances in the `us-east-1` region.

---

# Part 1 — Ansible Fundamentals and Architecture

## 1. Why Do We Need Ansible?

Suppose a banking organization has 100 Linux servers.

The organization requires the following configuration on every application server:

- Install Nginx.
- Install Python.
- Create an application user.
- Configure file and directory permissions.
- Deploy the application.
- Configure firewall rules.
- Install monitoring agents.
- Configure application logging.
- Apply security updates.
- Ensure required services are running.

Without Ansible, an engineer would need to SSH into each server and execute commands manually.

```bash
ssh ubuntu@172.31.10.11

sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

The engineer would then repeat the same process on the remaining 99 servers.

This introduces several problems.

| Problem | Explanation |
|---|---|
| Time consumption | Repeating commands across multiple servers |
| Human error | Missing a command or entering an incorrect configuration |
| Configuration drift | Servers gradually develop different configurations |
| Security inconsistency | Some servers may not receive security updates |
| Documentation | Difficult to record every manual operation |
| Scalability | Managing thousands of servers becomes difficult |
| Disaster recovery | Reconfiguring replacement servers takes time |
| Auditing | Difficult to identify configuration changes |

Ansible allows us to define the required configuration once and apply it across multiple servers.

```text
                    Ansible
                       |
       ---------------------------------
       |               |               |
    Server 1        Server 2        Server 3
       |               |               |
  Install Nginx   Install Nginx   Install Nginx
  Create User     Create User     Create User
  Deploy App      Deploy App      Deploy App
```

---

## 2. What Exactly Is Ansible?

Ansible is an automation tool originally developed by Michael DeHaan and now maintained within the Red Hat ecosystem.

Ansible can be used for several purposes.

| Purpose | Real-world example |
|---|---|
| Configuration management | Configure 100 Linux servers identically |
| Application deployment | Deploy a Python banking application |
| Infrastructure provisioning | Create EC2 instances using AWS APIs |
| Security automation | Disable insecure SSH configurations |
| Patch management | Install approved operating system updates |
| User management | Create and remove Linux users |
| Network automation | Configure routers and switches |
| Orchestration | Coordinate application and database deployments |
| Disaster recovery | Reconfigure newly provisioned servers |
| SRE automation | Collect diagnostics or remediate known incidents |

Ansible supports Linux, Windows, cloud platforms, containers, Kubernetes and network devices.

---

## 3. Is Ansible a Server?

Ansible itself is primarily a command-line automation application.

It does not require a dedicated server application running continuously.

It can run from:

- A Linux laptop.
- Windows Subsystem for Linux.
- An EC2 instance.
- A GitHub Actions runner.
- A Docker container configured as an execution environment.
- AWX.
- Red Hat Ansible Automation Platform.

```text
Engineer
    |
    v
Ansible CLI
    |
    v
Remote Servers
```

Suppose Ansible installs Nginx on 10 servers.

After the installation completes, you can shut down the machine from which Ansible was executed.

Nginx continues running on the remote servers.

Ansible does not need to remain active.

However, if someone manually removes Nginx afterward, Ansible will not automatically reinstall it unless the automation is executed again through a manual run, schedule or event-driven workflow.

---

## 4. Ansible Architecture

Ansible has several important components.

```text
                     Engineer
                         |
                         v
                  Ansible CLI
                         |
          --------------------------------
          |              |               |
       Inventory      Playbooks       Configuration
          |              |               |
          --------------------------------
                         |
                  Ansible Core
                         |
             Connection Plugins
                         |
               SSH / WinRM / APIs
                         |
       --------------------------------------
       |                 |                  |
 Managed Node 1    Managed Node 2     Managed Node 3
```

| Component | Responsibility |
|---|---|
| Control node | Machine from which Ansible is executed |
| Managed node | Machine or system being configured |
| Inventory | Defines the systems Ansible manages |
| Module | Performs a particular operation |
| Task | Executes a module or action |
| Play | Maps tasks to a group of hosts |
| Playbook | Contains one or more plays |
| Role | Organizes reusable automation |
| Collection | Distributes modules, roles and plugins |
| Plugin | Extends Ansible functionality |
| Facts | Information collected about managed systems |
| Handler | Executes an action when notified by a changed task |
| Variables | Make automation configurable and reusable |

---

## 5. Control Node vs Managed Node

### Control node

The control node is the machine where Ansible is installed and executed.

For example:

```text
Ansible Control Node
IP: 172.31.10.10
OS: Ubuntu 24.04
```

It contains:

```text
Ansible
Python
Inventory
Playbooks
SSH credentials
Roles
Collections
```

### Managed nodes

Managed nodes are the machines Ansible configures.

```text
Managed Node 1
IP: 172.31.10.11

Managed Node 2
IP: 172.31.10.12
```

For typical Linux automation, managed nodes require:

- A running SSH server.
- Network connectivity from the control node.
- A valid remote user.
- Appropriate permissions.
- Python for most Ansible modules.

Ansible itself does not normally need to be installed on managed nodes.

| Component | Control node | Managed node |
|---|---|---|
| Ansible installed | Yes | No |
| Python | Yes | Usually |
| SSH client | Yes | Not required for normal incoming connections |
| SSH server | Optional | Yes, for SSH-based management |
| Inventory | Yes | No |
| Playbooks | Yes | No |
| SSH private key | Yes, if key authentication is used | No |
| Authorized public key | Not necessarily | Yes, for key authentication |

A managed node can also act as a control node if Ansible is installed on it.

---

## 6. What Does Agentless Mean?

Ansible is commonly described as an **agentless automation tool**.

This means that for normal Linux SSH-based management, it does not require a dedicated Ansible agent continuously running on every managed server.

Compare this with a traditional agent-based architecture.

### Agent-based architecture

```text
Configuration Management Server
               |
       -----------------
       |               |
     Agent           Agent
    Server 1        Server 2
```

Agents are installed on managed systems and may periodically communicate with a central server.

### Ansible architecture

```text
        Ansible Control Node
                 |
                SSH
                 |
       ---------------------
       |                   |
    Server 1            Server 2
```

Ansible uses existing communication mechanisms such as SSH.

| Feature | Agentless | Agent-based |
|---|---|---|
| Dedicated agent installation | Usually not required | Required |
| Initial setup | Generally simpler | Agent configuration required |
| Continuous enforcement | Requires repeated or triggered execution | Often built in |
| Communication | SSH, WinRM, APIs | Agent-specific protocol |
| Example | Ansible | Puppet agent, Chef Infra Client |

Agentless does not mean that the managed node requires no software. SSH and Python are still commonly required.

---

## 7. Push vs Pull Architecture

Ansible normally uses a push-based approach.

```text
Control Node
     |
     | Push configuration
     v
Managed Nodes
```

The control node initiates the connection and executes automation.

In a pull-based architecture:

```text
Configuration Server
         ^
         |
         | Pull configuration
         |
    Managed Node
```

Managed nodes periodically retrieve configuration.

| Push model | Pull model |
|---|---|
| Central system initiates execution | Managed node initiates execution |
| Immediate execution when requested | Often periodic execution |
| Requires control-to-node connectivity | Can work with outbound connectivity |
| Ansible default approach | Common in Puppet and Chef deployments |

Ansible also provides `ansible-pull`, which can retrieve playbooks from a Git repository and execute them locally.

---

# Part 2 — How Ansible Communicates With Servers

## 8. How Does Ansible Communicate With Linux?

Ansible normally communicates with Linux servers using SSH over TCP port 22.

```text
Ansible Control Node
172.31.10.10
        |
        | TCP Port 22
        |
        v
SSH Server
172.31.10.11
        |
        v
Linux User: ubuntu
        |
        v
Python / Shell / System Utilities
        |
        v
Operating System Configuration
```

Suppose Ansible executes the following task:

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
```

Conceptually, Ansible performs these operations:

1. Reads the inventory.
2. Identifies the target server.
3. Establishes an SSH connection.
4. Authenticates using the configured credentials.
5. Prepares the module and its arguments.
6. Executes the module on the managed node.
7. Uses privilege escalation if required.
8. Receives structured execution results.
9. Displays whether the task succeeded, failed or changed the server.
10. Cleans up temporary module files where applicable.

Depending on the connection and pipelining configuration, Ansible may transfer module code through SSH or execute it without creating the same temporary files.

---

## 9. Does Ansible Use HTTP or SSH?

It depends on the managed system and connection plugin.

| Managed system | Typical communication |
|---|---|
| Linux | SSH |
| Windows | WinRM, PSRP or supported SSH configurations |
| AWS infrastructure | HTTPS APIs |
| Azure infrastructure | HTTPS APIs |
| Google Cloud infrastructure | HTTPS APIs |
| Kubernetes | Kubernetes HTTPS API |
| Network devices | SSH, NETCONF, REST APIs |
| Local machine | Local execution |

For example, when Ansible installs Nginx on EC2, it normally uses SSH.

When Ansible creates an EC2 instance using an AWS collection module, it communicates with AWS APIs.

```text
Ansible
   |
   | HTTPS
   v
AWS API
   |
   v
EC2 Instance Created
```

Therefore, Ansible is not restricted to SSH-based automation.

---

## 10. How SSH Authentication Works

SSH supports multiple authentication methods.

| Method | Description |
|---|---|
| Password authentication | Authenticate using a Linux username and password |
| Public-key authentication | Authenticate using a private and public key pair |
| SSH certificates | Authenticate using certificates signed by a trusted SSH CA |
| Keyboard-interactive | Interactive authentication mechanisms |
| Bastion-based access | Connect through an intermediate SSH host |

For AWS EC2, public-key authentication is commonly used.

```text
Control Node                         Managed Node

Private Key                          Public Key
id_ed25519                           authorized_keys
      |                                    |
      -------- SSH Authentication ----------
```

The private key remains on the control node.

The managed node stores the corresponding public key.

SSH verifies that the client possesses the private key without transmitting the private key to the server.

---

## 11. Understanding SSH Files

| File | Purpose |
|---|---|
| `~/.ssh/id_ed25519` | Private key |
| `~/.ssh/id_ed25519.pub` | Public key |
| `~/.ssh/authorized_keys` | Public keys permitted to access a user account |
| `~/.ssh/known_hosts` | Previously trusted remote SSH host keys |
| `~/.ssh/config` | SSH client configuration |
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/ssh/sshd_config.d/` | Additional SSH server configuration files |

### Recommended permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

| Permission | Explanation |
|---|---|
| `700` | Only the owner can access the directory |
| `600` | Only the owner can read and write the file |
| `644` | Owner can read/write; others can read |

SSH private keys must be protected.

Never commit private keys into Git repositories.

---

## 12. SSH Host Key Verification

There are two different identities involved in an SSH connection.

```text
Client Authentication
Server verifies the user's identity.

Host Key Verification
Client verifies the server's identity.
```

When connecting to a server for the first time:

```bash
ssh ubuntu@172.31.10.11
```

You may see:

```text
The authenticity of host '172.31.10.11' can't be established.

Are you sure you want to continue connecting?
```

SSH is asking whether you trust the remote server's host key.

After verifying the fingerprint through a trusted source, accepting it records the host key in:

```text
~/.ssh/known_hosts
```

Ansible may fail with:

```text
Host key verification failed.
```

This can happen when:

- The server has never been connected to before.
- The server was rebuilt.
- The IP address was reassigned.
- The stored host key no longer matches.
- The server identity cannot be verified.

Inspect a stored key:

```bash
ssh-keygen -F 172.31.10.11
```

Remove an outdated entry only after confirming that the server was legitimately replaced:

```bash
ssh-keygen -R 172.31.10.11
```

Then reconnect and verify the new fingerprint.

Avoid permanently disabling host key verification in production.

---

# Part 3 — Installing and Configuring Ansible

## 13. Practical Training Architecture

For your AWS training environment, we can use three EC2 instances.

| Instance | Role | Instance type | Operating system |
|---|---|---|---|
| Ansible-Control | Control node | t3.micro | Ubuntu 24.04 |
| Ansible-Worker-1 | Managed node | t3.micro | Ubuntu 24.04 |
| Ansible-Worker-2 | Managed node | t3.micro | Ubuntu 24.04 |

For larger automation exercises, the control node can use `t3.medium`.

Example architecture:

```text
AWS Region: us-east-1

VPC
 |
 |-- Ansible-Control
 |   172.31.10.10
 |
 |-- Ansible-Worker-1
 |   172.31.10.11
 |
 |-- Ansible-Worker-2
     172.31.10.12
```

The managed nodes should allow inbound SSH from the control node, preferably using a security group reference.

| Security group | Inbound rule | Source |
|---|---|---|
| Control-SG | TCP 22 | Authorized administrator IP |
| Managed-SG | TCP 22 | Control-SG |
| Managed-SG | TCP 80, if needed | Control-SG or approved clients |

Use private IP addresses for communication between EC2 instances when possible.

Public IP addresses are not required on managed nodes if private connectivity and any necessary package repository access are available.

---

## 14. Installing Ansible on Ubuntu 24.04

There are several installation methods.

| Method | Suitable scenario |
|---|---|
| APT | Simple training environment |
| pipx | Isolated installation with Python package management |
| Python virtual environment | Controlled project dependencies |
| Execution environment container | Reproducible enterprise automation |
| Automation Platform | Centralized enterprise automation |

For our exercises, we can use `pipx`.

### Step 1: Install prerequisites

On the control node:

```bash
sudo apt update

sudo apt install -y \
  python3 \
  python3-venv \
  pipx \
  openssh-client
```

### Step 2: Configure pipx executable path

```bash
pipx ensurepath

export PATH="$HOME/.local/bin:$PATH"
```

### Step 3: Install Ansible

```bash
pipx install --include-deps ansible
```

### Step 4: Verify installation

```bash
ansible --version
```

```bash
ansible-playbook --version
```

```bash
pipx list
```

### Command explanation

| Command or flag | Purpose |
|---|---|
| `python3-venv` | Enables Python virtual environments |
| `pipx` | Installs Python CLI applications in isolated environments |
| `pipx ensurepath` | Adds pipx application directory to shell PATH configuration |
| `--include-deps` | Exposes applications supplied by package dependencies |
| `ansible --version` | Displays Ansible Core, Python and configuration information |
| `pipx list` | Displays installed isolated applications |

For a reproducible production environment, select and pin a tested Ansible release instead of automatically installing whichever release is newest.

Official reference: [Installing Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html?utm_source=chatgpt.com).

---

## 15. Ansible vs Ansible Core

These terms are related but different.

### Ansible Core

Provides the fundamental automation engine.

It includes:

- Ansible CLI commands.
- Playbook execution engine.
- Inventory processing.
- Built-in modules.
- Built-in plugins.

### Ansible community package

Includes Ansible Core and a curated collection of additional community-maintained content.

```text
Ansible Community Package
          |
          |-- Ansible Core
          |
          |-- Community Collections
          |
          |-- Additional Modules
          |
          |-- Additional Plugins
```

| Ansible Core | Ansible community package |
|---|---|
| Minimal automation engine | Broader automation distribution |
| Smaller installation | Larger installation |
| Built-in modules | Built-in and additional collection modules |
| Install additional collections as required | Many collections already included |

Install only Ansible Core:

```bash
pipx install ansible-core
```

This is useful when you want precise control over installed collections.

For beginner training, the full Ansible community package is convenient.

---

## 16. Preparing Managed Nodes

On each managed node, verify Python:

```bash
python3 --version
```

Verify the SSH service:

```bash
sudo systemctl status ssh
```

Verify listening ports:

```bash
sudo ss -lntp | grep ':22'
```

If Python is missing:

```bash
sudo apt update
sudo apt install -y python3
```

Ubuntu 24.04 EC2 images normally include Python and SSH support.

Most Ansible modules use Python on the managed node, but some modules, such as `ansible.builtin.raw`, do not require remote Python.

---

## 17. Configuring SSH Access Between Nodes

Instead of copying your original AWS private key to the control node, we can generate a dedicated automation key.

On the control node:

```bash
ssh-keygen -t ed25519 \
  -C "ansible-training" \
  -f ~/.ssh/ansible_lab
```

### Flags explained

| Flag | Purpose |
|---|---|
| `-t ed25519` | Selects the Ed25519 key algorithm |
| `-C` | Adds a descriptive comment |
| `-f` | Specifies the output filename |

This creates:

```text
~/.ssh/ansible_lab
~/.ssh/ansible_lab.pub
```

Display the public key:

```bash
cat ~/.ssh/ansible_lab.pub
```

Using your existing authorized EC2 access, log into each managed node and add that public key to the `ubuntu` user's authorized keys.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

nano ~/.ssh/authorized_keys
```

Append the generated public key on a new line. Do not remove the existing authorized keys.

```bash
chmod 600 ~/.ssh/authorized_keys
```

From the control node, test the connection:

```bash
ssh -i ~/.ssh/ansible_lab ubuntu@172.31.10.11
```

```bash
ssh -i ~/.ssh/ansible_lab ubuntu@172.31.10.12
```

The `-i` flag specifies the private identity file.

If you protected the private key with a passphrase, you can use an SSH agent:

```bash
eval "$(ssh-agent -s)"

ssh-add ~/.ssh/ansible_lab
```

Ansible can then use the loaded key for SSH authentication.

---

# Part 4 — Inventory and Configuration

## 18. What Is an Ansible Inventory?

An inventory defines which systems Ansible should manage.

Imagine a company with several types of servers.

```text
Frontend Servers
Backend Servers
Database Servers
Monitoring Servers
```

An inventory allows Ansible to organize them into groups.

Create a project:

```bash
mkdir -p ~/ansible-labs/lab1
cd ~/ansible-labs/lab1
```

Create `inventory.ini`:

```ini
[webservers]
web1 ansible_host=172.31.10.11
web2 ansible_host=172.31.10.12

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/ansible_lab
ansible_python_interpreter=/usr/bin/python3
```

### Understanding the inventory

| Component | Meaning |
|---|---|
| `[webservers]` | Group name |
| `web1` | Ansible inventory hostname or alias |
| `ansible_host` | Actual IP address or DNS hostname |
| `ansible_user` | Remote SSH username |
| `ansible_ssh_private_key_file` | SSH private key location on control node |
| `ansible_python_interpreter` | Python executable on managed node |
| `[webservers:vars]` | Variables shared by the group |

The alias `web1` does not need to match the actual Linux hostname.

---

## 19. Inventory Groups and Child Groups

A larger organization might use an inventory like this:

```ini
[frontend]
frontend1 ansible_host=172.31.10.11
frontend2 ansible_host=172.31.10.12

[backend]
backend1 ansible_host=172.31.20.11
backend2 ansible_host=172.31.20.12

[database]
db1 ansible_host=172.31.30.11

[application:children]
frontend
backend

[production:children]
application
database

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/ansible_lab
```

Architecture:

```text
all
 |
 └── production
      |
      |-- application
      |    |-- frontend
      |    |-- backend
      |
      └── database
```

We can target:

```bash
ansible frontend -i inventory.ini -m ansible.builtin.ping
```

```bash
ansible application -i inventory.ini -m ansible.builtin.ping
```

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

This is useful when a particular operation should affect only certain systems.

For example, installing Nginx on frontend servers but not on database servers.

---

## 20. YAML Inventory

Ansible also supports YAML inventory files.

Create `inventory.yml`:

```yaml
all:
  vars:
    ansible_user: ubuntu
    ansible_ssh_private_key_file: ~/.ssh/ansible_lab
    ansible_python_interpreter: /usr/bin/python3

  children:
    webservers:
      hosts:
        web1:
          ansible_host: 172.31.10.11

        web2:
          ansible_host: 172.31.10.12
```

| INI inventory | YAML inventory |
|---|---|
| Simple and compact | Structured and expressive |
| Suitable for small inventories | Suitable for complex inventories |
| Some variable type interpretation differences | Explicit YAML data structures |
| Easy to read for beginners | Easier to integrate with structured automation |

Both formats are supported.

---

## 21. Inventory Inspection Commands

List inventory contents:

```bash
ansible-inventory -i inventory.ini --list
```

Display group hierarchy:

```bash
ansible-inventory -i inventory.ini --graph
```

Example:

```text
@all:
  |--@ungrouped:
  |--@webservers:
  |  |--web1
  |  |--web2
```

Inspect a particular host:

```bash
ansible-inventory -i inventory.ini --host web1
```

List hosts matching a pattern:

```bash
ansible webservers -i inventory.ini --list-hosts
```

| Flag | Purpose |
|---|---|
| `-i` | Specifies inventory |
| `--list` | Displays processed inventory data |
| `--graph` | Displays inventory group hierarchy |
| `--host` | Displays variables for a host |
| `--list-hosts` | Lists hosts without executing tasks |

These commands are useful for confirming which servers will be affected before executing automation.

---

## 22. Ansible Configuration File

Ansible uses a configuration file named:

```text
ansible.cfg
```

Create it inside the project directory:

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = True
forks = 5
timeout = 30

[privilege_escalation]
become = False
become_method = sudo
```

### Configuration explanation

| Setting | Purpose |
|---|---|
| `inventory` | Default inventory file |
| `host_key_checking` | Enables SSH host identity verification |
| `forks` | Maximum number of parallel worker processes |
| `timeout` | Connection timeout setting |
| `become` | Enables or disables default privilege escalation |
| `become_method` | Privilege escalation mechanism |

Now instead of writing:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

We can write:

```bash
ansible all -m ansible.builtin.ping
```

### Configuration search order

Ansible normally uses the first applicable configuration file from:

```text
ANSIBLE_CONFIG environment variable
              |
./ansible.cfg
              |
~/.ansible.cfg
              |
/etc/ansible/ansible.cfg
```

Ansible may refuse to automatically load a configuration file from an insecure, world-writable working directory.

Check the active configuration:

```bash
ansible --version
```

Display changed settings:

```bash
ansible-config dump --only-changed
```

---

# Part 5 — Ad Hoc Commands and Modules

## 23. Your First Ansible Command

Run:

```bash
ansible all -m ansible.builtin.ping
```

Example output:

```text
web1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

web2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### Command structure

```text
ansible all -m ansible.builtin.ping
   |     |  |           |
   |     |  |           └── Module
   |     |  └── Module flag
   |     └── Target hosts
   └── Ansible CLI
```

**Ansible ping is not the same as Linux ping.**

Linux ping:

```bash
ping -c 4 172.31.10.11
```

Tests ICMP connectivity.

Ansible ping:

```bash
ansible web1 -m ansible.builtin.ping
```

Tests whether Ansible can connect, authenticate and execute the required Python-based module.

| Linux ping | Ansible ping |
|---|---|
| Uses ICMP | Normally uses SSH for Linux |
| Tests basic network reachability | Tests Ansible execution connectivity |
| Does not authenticate a Linux user | Authenticates a remote user |
| Does not require remote Python | Requires suitable remote Python |
| Returns network latency | Returns `pong` on success |

A Linux server may block ICMP but still be manageable using Ansible.

---

## 24. What Are Ad Hoc Commands?

Ad hoc commands are one-time automation commands executed directly from the CLI.

For example:

```bash
ansible all -m ansible.builtin.command -a "hostname"
```

```bash
ansible all -m ansible.builtin.command -a "uptime"
```

```bash
ansible all -m ansible.builtin.command -a "free -h"
```

```bash
ansible all -m ansible.builtin.command -a "df -h"
```

### Common flags

| Flag | Purpose |
|---|---|
| `-m` | Selects a module |
| `-a` | Supplies module arguments |
| `-i` | Specifies inventory |
| `-u` | Specifies remote user |
| `-b` | Enables privilege escalation |
| `-K` | Prompts for privilege escalation password |
| `-k` | Prompts for SSH password |
| `-f` | Sets parallel execution forks |
| `-l` | Limits execution to selected hosts |
| `-v` | Enables verbose output |
| `-C` | Enables check mode where supported |
| `-D` | Displays differences where supported |

### Real-world SRE example

Suppose 50 application servers are experiencing performance issues.

Instead of logging into each server:

```bash
ansible application -m ansible.builtin.command -a "uptime"
```

```bash
ansible application -m ansible.builtin.command -a "free -h"
```

```bash
ansible application -m ansible.builtin.command -a "df -h"
```

Ansible collects the results from all targeted servers.

---

## 25. What Is an Ansible Module?

A module is a reusable unit of automation that performs a specific operation.

For example:

```text
apt       → Manage APT packages
file      → Manage files and directories
user      → Manage Linux users
service   → Manage services
copy      → Copy files
template  → Generate configuration files
```

| Module | Purpose |
|---|---|
| `ansible.builtin.ping` | Test Ansible connectivity |
| `ansible.builtin.command` | Execute a command |
| `ansible.builtin.shell` | Execute a shell command |
| `ansible.builtin.raw` | Execute commands without requiring remote Python |
| `ansible.builtin.apt` | Manage Debian/Ubuntu packages |
| `ansible.builtin.package` | Manage packages across supported distributions |
| `ansible.builtin.file` | Manage files, directories and permissions |
| `ansible.builtin.copy` | Copy files |
| `ansible.builtin.template` | Render Jinja2 templates |
| `ansible.builtin.user` | Manage users |
| `ansible.builtin.group` | Manage groups |
| `ansible.builtin.systemd_service` | Manage systemd services |
| `ansible.builtin.lineinfile` | Manage individual configuration lines |
| `ansible.builtin.blockinfile` | Manage configuration blocks |
| `ansible.builtin.uri` | Communicate with HTTP endpoints |
| `ansible.builtin.setup` | Gather system facts |
| `ansible.builtin.fetch` | Retrieve remote files |
| `ansible.builtin.stat` | Inspect files |
| `ansible.builtin.debug` | Display variables and messages |

List available modules:

```bash
ansible-doc -l
```

Read module documentation:

```bash
ansible-doc ansible.builtin.apt
```

Display available module parameters:

```bash
ansible-doc -s ansible.builtin.apt
```

This is one of the most useful commands when writing playbooks.

---

## 26. Understanding FQCN

FQCN means **Fully Qualified Collection Name**.

Instead of writing:

```yaml
apt:
  name: nginx
  state: present
```

Modern Ansible coding conventions recommend:

```yaml
ansible.builtin.apt:
  name: nginx
  state: present
```

The name has three components:

```text
ansible.builtin.apt
   |       |      |
   |       |      └── Module
   |       └── Collection
   └── Namespace
```

Other examples:

```text
amazon.aws.ec2_instance
community.docker.docker_container
kubernetes.core.k8s
ansible.posix.authorized_key
```

FQCNs help avoid naming conflicts between modules supplied by different collections.

---

## 27. command vs shell vs raw

These three modules are frequently confused.

### command module

Executes a command without processing it through a remote shell.

```bash
ansible all -m ansible.builtin.command -a "df -h"
```

Shell operators such as pipes and redirection are not interpreted normally.

For example:

```text
df -h | grep /dev
```

Requires shell processing.

### shell module

Executes a command through a remote shell.

```bash
ansible all -m ansible.builtin.shell \
  -a "df -h | grep /dev"
```

Supports:

```text
|
>
>>
&&
||
Shell variables
Command substitution
```

### raw module

Executes commands through the remote connection without requiring the usual Python module execution environment.

```bash
ansible all -b -m ansible.builtin.raw \
  -a "apt-get update && apt-get install -y python3"
```

Useful for bootstrapping systems without Python.

| Feature | command | shell | raw |
|---|---|---|---|
| Requires remote Python normally | Yes | Yes | No |
| Shell operators | No | Yes | Depends on remote shell |
| Suitable for simple commands | Yes | Yes | Yes |
| Suitable for Python bootstrap | No | No | Yes |
| Preferred when shell is unnecessary | Yes | No | No |

Whenever possible, use a purpose-built module instead of executing arbitrary shell commands.

---

## 28. Installing Packages Using Ansible

Install Nginx on all web servers:

```bash
ansible webservers -b \
  -m ansible.builtin.apt \
  -a "name=nginx state=present update_cache=yes"
```

| Argument | Meaning |
|---|---|
| `name=nginx` | Package to manage |
| `state=present` | Ensure the package is installed |
| `update_cache=yes` | Refresh APT package information |
| `-b` | Execute using privilege escalation |

Remove Nginx:

```bash
ansible webservers -b \
  -m ansible.builtin.apt \
  -a "name=nginx state=absent"
```

Install multiple packages using a playbook:

```yaml
ansible.builtin.apt:
  name:
    - nginx
    - curl
    - git
  state: present
```

Common package states:

| State | Meaning |
|---|---|
| `present` | Ensure package is installed |
| `absent` | Ensure package is removed |
| `latest` | Ensure latest available package version is installed |

Avoid indiscriminate `state: latest` usage in production because unreviewed upgrades can introduce incompatibilities.

---

## 29. Managing Services

Start and enable Nginx:

```bash
ansible webservers -b \
  -m ansible.builtin.systemd_service \
  -a "name=nginx state=started enabled=true"
```

Stop Nginx:

```bash
ansible webservers -b \
  -m ansible.builtin.systemd_service \
  -a "name=nginx state=stopped"
```

Restart Nginx:

```bash
ansible webservers -b \
  -m ansible.builtin.systemd_service \
  -a "name=nginx state=restarted"
```

| Parameter | Purpose |
|---|---|
| `state=started` | Ensure service is running |
| `state=stopped` | Ensure service is stopped |
| `state=restarted` | Restart service |
| `state=reloaded` | Reload service configuration |
| `enabled=true` | Enable automatic startup |
| `enabled=false` | Disable automatic startup |
| `daemon_reload=true` | Reload systemd unit definitions |

Notice that `started` checks the desired service state, while `restarted` explicitly requests a restart.

---

# Part 6 — Idempotency and Privilege Escalation

## 30. What Is Idempotency?

Idempotency means that repeatedly applying the same desired configuration should not create unnecessary additional changes.

Consider this task:

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

First execution:

```text
changed: true
```

Nginx was missing, so Ansible installed it.

Second execution:

```text
changed: false
```

Nginx is already installed.

Third execution:

```text
changed: false
```

The desired configuration is already satisfied.

Compare this with a shell command:

```bash
echo "Application started" >> application.log
```

Every execution appends another line.

```text
Application started
Application started
Application started
```

Ansible can manage a configuration line idempotently:

```yaml
- name: Configure application port
  ansible.builtin.lineinfile:
    path: /etc/demo-app.conf
    regexp: '^PORT='
    line: 'PORT=8080'
    create: true
    mode: '0644'
```

Ansible checks whether the desired line is already present.

Not every Ansible task is automatically idempotent. Shell commands, explicit service restarts and certain external operations can produce changes on every execution.

---

## 31. Declarative vs Imperative Automation

Ansible supports both styles.

### Imperative approach

```yaml
- name: Install Nginx
  ansible.builtin.shell:
    cmd: apt-get install -y nginx
```

We specify a command to execute.

### Declarative approach

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

We specify the desired package state.

| Imperative | Declarative |
|---|---|
| Defines operations | Defines desired state |
| Commands and execution logic | Resource or configuration requirements |
| May repeatedly execute changes | Can avoid unnecessary changes |
| Requires manual state checks | Modules often perform state checks |

Ansible playbooks are ordered procedures containing tasks, but many modules implement declarative desired-state behavior.

Unlike Terraform, Ansible does not generally maintain a persistent infrastructure state file mapping configuration to remote resources.

---

## 32. What Is become in Ansible?

Suppose Ansible connects to an EC2 instance using:

```text
ubuntu
```

The user can execute:

```bash
hostname
```

But installing packages requires elevated permissions:

```bash
sudo apt install nginx
```

Ansible provides privilege escalation using `become`.

```yaml
- name: Install Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install package
      ansible.builtin.apt:
        name: nginx
        state: present
```

Architecture:

```text
Ansible
   |
   | SSH
   v
ubuntu user
   |
   | sudo
   v
root user
   |
   v
Install Nginx
```

| Keyword | Purpose |
|---|---|
| `remote_user` | SSH login user |
| `become` | Enable privilege escalation |
| `become_user` | User to execute as |
| `become_method` | Privilege escalation mechanism |

Example:

```yaml
become: true
become_user: root
become_method: sudo
```

Execute an operation as an application user:

```yaml
- name: Check application identity
  ansible.builtin.command: whoami
  become: true
  become_user: appuser
  changed_when: false
```

The target user must already exist, and the SSH user must be authorized to switch to it.

---

## 33. SSH Password vs Sudo Password

These are different authentication stages.

```text
Stage 1: SSH Authentication
Can the user log into the server?

Stage 2: Privilege Escalation
Can the user execute administrative operations?
```

Prompt for SSH password:

```bash
ansible all -k -m ansible.builtin.ping
```

Prompt for sudo password:

```bash
ansible all -b -K \
  -m ansible.builtin.command \
  -a "whoami"
```

| Flag | Meaning |
|---|---|
| `-k` | Ask for SSH connection password |
| `-K` | Ask for privilege escalation password |
| `-b` | Enable privilege escalation |

Ubuntu EC2's default `ubuntu` user commonly has passwordless sudo access.

Enterprise systems may enforce more restrictive sudo policies.

Ansible cannot bypass operating system permissions.

---

# Part 7 — Ansible Playbooks

## 34. What Is a Playbook?

A playbook is a YAML file containing one or more plays.

Each play defines:

- Which hosts to target.
- Which user and permissions to use.
- Which tasks to execute.
- Which variables and roles are required.

```text
Playbook
 |
 |-- Play 1: Configure database servers
 |     |-- Task 1
 |     |-- Task 2
 |
 |-- Play 2: Configure application servers
 |     |-- Task 1
 |     |-- Task 2
 |
 └── Play 3: Configure monitoring servers
       |-- Task 1
       |-- Task 2
```

A playbook is useful when automation contains multiple related operations.

---

## 35. Understanding YAML

YAML is a human-readable data serialization language.

Example:

```yaml
application:
  name: banking-app
  port: 8080
  enabled: true
```

### Key-value pairs

```yaml
name: nginx
state: present
```

### Lists

```yaml
packages:
  - nginx
  - git
  - curl
```

### Nested objects

```yaml
database:
  host: 172.31.30.11
  port: 1521
  service: FREEPDB1
```

YAML uses indentation to represent structure.

Correct:

```yaml
tasks:
  - name: Install Nginx
    ansible.builtin.apt:
      name: nginx
      state: present
```

Incorrect:

```yaml
tasks:
- name: Install Nginx
  ansible.builtin.apt:
  name: nginx
  state: present
```

The incorrect example does not nest the module parameters properly.

Use spaces rather than tabs.

For Ansible, two-space indentation is a common convention.

Quote file permission modes:

```yaml
mode: '0644'
```

This avoids unintended numeric interpretation.

---

## 36. Practical Lab — Your First Playbook

Create `webserver.yml`:

```yaml
---
- name: Configure Nginx web servers
  hosts: webservers
  become: true

  tasks:
    - name: Update APT package cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true

    - name: Deploy web page
      ansible.builtin.copy:
        content: |
          <html>
          <body>
            <h1>Configured using Ansible</h1>
          </body>
          </html>
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: '0644'
```

Run:

```bash
ansible-playbook webserver.yml
```

If the project does not have a default inventory configured:

```bash
ansible-playbook -i inventory.ini webserver.yml
```

### Playbook structure explained

| Keyword | Purpose |
|---|---|
| `---` | YAML document start marker |
| `name` | Human-readable play or task description |
| `hosts` | Inventory host pattern |
| `become` | Enables privilege escalation |
| `tasks` | List of operations |
| `ansible.builtin.apt` | Package management module |
| `content` | File content |
| `dest` | Destination path |
| `owner` | File owner |
| `group` | File group |
| `mode` | File permissions |
| `\|` | YAML multiline literal block |

Verify the application from the managed nodes:

```bash
ansible webservers -m ansible.builtin.command \
  -a "curl -fsS http://127.0.0.1"
```

Run the playbook again:

```bash
ansible-playbook webserver.yml
```

Most tasks should report `ok` instead of `changed` because the desired configuration is already present.

---

## 37. Understanding Playbook Output

Example:

```text
PLAY [Configure Nginx web servers]

TASK [Gathering Facts]
ok: [web1]
ok: [web2]

TASK [Install Nginx]
changed: [web1]
changed: [web2]

TASK [Start and enable Nginx]
ok: [web1]
ok: [web2]

PLAY RECAP
web1 : ok=5 changed=2 unreachable=0 failed=0 skipped=0
web2 : ok=5 changed=2 unreachable=0 failed=0 skipped=0
```

| Status | Meaning |
|---|---|
| `ok` | Task completed successfully |
| `changed` | Task reports that a change occurred |
| `failed` | Task execution failed |
| `unreachable` | Ansible could not connect to the host |
| `skipped` | Task was skipped |
| `rescued` | A failure was handled by a rescue block |
| `ignored` | A failure was explicitly ignored |

The `changed` count is a subset of successfully completed tasks.

A `changed` result is not an error.

---

## 38. Important ansible-playbook Commands

| Command or flag | Purpose |
|---|---|
| `ansible-playbook site.yml` | Execute playbook |
| `--syntax-check` | Check playbook syntax |
| `--list-hosts` | List targeted hosts |
| `--list-tasks` | List tasks |
| `--list-tags` | List tags |
| `--check` | Simulate changes where supported |
| `--diff` | Display configuration differences |
| `--limit web1` | Restrict execution to selected hosts |
| `--tags install` | Execute selected tagged tasks |
| `--skip-tags install` | Skip selected tagged tasks |
| `--start-at-task` | Start at a named task |
| `--step` | Prompt before executing tasks |
| `-e` | Supply extra variables |
| `-v`, `-vv`, `-vvv` | Increase verbosity |
| `-f 10` | Set parallel worker count |

Example:

```bash
ansible-playbook webserver.yml --syntax-check
```

```bash
ansible-playbook webserver.yml --list-hosts
```

```bash
ansible-playbook webserver.yml --check --diff
```

```bash
ansible-playbook webserver.yml --limit web1
```

Check mode is useful, but it is not equivalent to Terraform's execution plan. Some modules cannot fully simulate their behavior, and tasks that depend on earlier simulated changes may not behave as expected.

---

# Part 8 — Variables, Facts, Conditions and Loops

## 39. Ansible Variables

Variables make playbooks reusable.

```yaml
---
- name: Configure application
  hosts: webservers
  become: true

  vars:
    application_name: banking-app
    application_port: 8080
    application_user: appuser

  tasks:
    - name: Display application details
      ansible.builtin.debug:
        msg: "{{ application_name }} uses port {{ application_port }}"
```

Ansible uses Jinja2 expressions to access variables.

```yaml
"{{ application_name }}"
```

Example result:

```text
banking-app uses port 8080
```

Variables can represent strings, numbers, booleans, lists and dictionaries.

```yaml
application_name: banking-app

application_port: 8080

monitoring_enabled: true

packages:
  - nginx
  - curl

database:
  host: 172.31.30.11
  port: 1521
```

Access nested values:

```yaml
"{{ database.host }}"
```

```yaml
"{{ database.port }}"
```

---

## 40. Different Ways to Define Variables

| Location | Typical use |
|---|---|
| Playbook `vars` | Play-specific configuration |
| Inventory | Host and group connection settings |
| `group_vars/` | Shared group configuration |
| `host_vars/` | Host-specific configuration |
| `vars_files` | External variable files |
| Role defaults | Default role settings |
| Role vars | Role-specific settings |
| Extra variables | Runtime overrides |
| Registered variables | Results of earlier tasks |
| Facts | Discovered system information |

Example directory:

```text
ansible-project/
├── ansible.cfg
├── inventory.ini
├── site.yml
├── group_vars/
│   ├── all.yml
│   └── webservers.yml
└── host_vars/
    ├── web1.yml
    └── web2.yml
```

`group_vars/all.yml`:

```yaml
environment: training
application_name: banking-app
```

`group_vars/webservers.yml`:

```yaml
http_port: 80
web_root: /var/www/html
```

`host_vars/web1.yml`:

```yaml
server_role: primary
```

`host_vars/web2.yml`:

```yaml
server_role: secondary
```

Override a variable at runtime:

```bash
ansible-playbook site.yml -e "environment=testing"
```

For typed values, JSON is useful:

```bash
ansible-playbook site.yml \
  -e '{"application_port": 8080, "monitoring_enabled": true}'
```

Ansible has a detailed variable precedence system. Extra variables generally have the highest variable precedence, while role defaults have low precedence.

---

## 41. Ansible Facts

Facts are information discovered from managed systems.

Examples include:

- Operating system.
- Linux distribution.
- Kernel version.
- Hostname.
- IP addresses.
- Network interfaces.
- CPU count.
- Memory.
- Mount points.
- Package manager.
- Service manager.

Gather all facts:

```bash
ansible all -m ansible.builtin.setup
```

Filter facts:

```bash
ansible all -m ansible.builtin.setup \
  -a "filter=ansible_distribution*"
```

```bash
ansible all -m ansible.builtin.setup \
  -a "filter=ansible_memtotal_mb"
```

```bash
ansible all -m ansible.builtin.setup \
  -a "filter=ansible_default_ipv4"
```

Use facts in a playbook:

```yaml
---
- name: Collect system information
  hosts: all
  gather_facts: true

  tasks:
    - name: Display operating system
      ansible.builtin.debug:
        msg: "{{ ansible_facts['distribution'] }}"

    - name: Display memory
      ansible.builtin.debug:
        msg: "{{ ansible_facts['memtotal_mb'] }} MB"

    - name: Display hostname
      ansible.builtin.debug:
        msg: "{{ ansible_facts['hostname'] }}"
```

Facts are gathered by default at the beginning of a normal play.

Disable gathering when unnecessary:

```yaml
gather_facts: false
```

This can reduce execution time, but tasks requiring facts must obtain them separately.

---

## 42. Registered Variables

The `register` keyword stores the result of a task.

```yaml
---
- name: Check server uptime
  hosts: all

  tasks:
    - name: Execute uptime command
      ansible.builtin.command: uptime
      register: uptime_result
      changed_when: false

    - name: Display uptime
      ansible.builtin.debug:
        var: uptime_result.stdout
```

A command result may contain:

```text
stdout
stderr
rc
changed
start
end
delta
stdout_lines
stderr_lines
```

| Attribute | Meaning |
|---|---|
| `stdout` | Standard output |
| `stderr` | Standard error |
| `rc` | Return code |
| `stdout_lines` | Output as a list of lines |
| `changed` | Whether the task reported a change |
| `delta` | Command execution duration |

Example:

```yaml
- name: Check disk usage
  ansible.builtin.command: df -h
  register: disk_result
  changed_when: false

- name: Display disk usage
  ansible.builtin.debug:
    var: disk_result.stdout_lines
```

This is particularly useful for SRE diagnostic automation.

---

## 43. Conditional Execution Using when

The `when` keyword controls whether a task should execute.

```yaml
- name: Install Nginx on Ubuntu
  ansible.builtin.apt:
    name: nginx
    state: present
  when: ansible_facts['distribution'] == 'Ubuntu'
```

For Red Hat-based systems:

```yaml
- name: Install Nginx on Red Hat family
  ansible.builtin.dnf:
    name: nginx
    state: present
  when: ansible_facts['os_family'] == 'RedHat'
```

Multiple conditions:

```yaml
when:
  - ansible_facts['distribution'] == 'Ubuntu'
  - ansible_facts['memtotal_mb'] >= 1024
```

Both conditions must be true.

Use logical operators:

```yaml
when: environment == 'production' or environment == 'staging'
```

Check a registered command result:

```yaml
- name: Check Nginx status
  ansible.builtin.command:
    cmd: systemctl is-active nginx
  register: nginx_status
  changed_when: false
  failed_when: false

- name: Start Nginx if inactive
  ansible.builtin.systemd_service:
    name: nginx
    state: started
  become: true
  when: nginx_status.stdout != 'active'
```

In this particular example, directly using `state: started` is simpler because the systemd module already checks the service state.

---

## 44. Loops in Ansible

Suppose we need to create three application directories.

```yaml
- name: Create application directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    owner: root
    group: root
    mode: '0755'
  loop:
    - /opt/banking
    - /opt/banking/config
    - /opt/banking/logs
```

The `item` variable represents the current loop value.

Loop over dictionaries:

```yaml
- name: Create application groups
  ansible.builtin.group:
    name: "{{ item }}"
    state: present
  loop:
    - developers
    - operators
```

```yaml
- name: Create users
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.group }}"
    append: true
    shell: /bin/bash
    create_home: true
    state: present
  loop:
    - name: alice
      group: developers

    - name: bob
      group: operators
```

The groups must exist before the user creation task executes.

| Keyword | Purpose |
|---|---|
| `loop` | Iterates over values |
| `item` | Current loop value |
| `item.name` | Accesses a dictionary field |
| `loop_control` | Customizes loop behavior |

For package installation, supplying a list directly to the package module is usually more efficient than installing each package through a separate loop iteration.

---

## 45. Jinja2 Filters

Ansible uses Jinja2 filters to transform variables.

| Filter | Purpose |
|---|---|
| `default()` | Supplies a fallback value |
| `upper` | Converts text to uppercase |
| `lower` | Converts text to lowercase |
| `length` | Counts elements |
| `join()` | Joins list elements |
| `int` | Converts a value to integer |
| `bool` | Converts supported values to boolean |
| `unique` | Removes duplicate values |
| `sort` | Sorts values |
| `to_json` | Converts data to JSON |
| `to_nice_yaml` | Converts data to readable YAML |
| `dict2items` | Converts dictionary entries into a list |

Example:

```yaml
- name: Display environment
  ansible.builtin.debug:
    msg: "{{ environment | default('development') | upper }}"
```

Example output:

```text
DEVELOPMENT
```

Count inventory hosts:

```yaml
- name: Display number of web servers
  ansible.builtin.debug:
    msg: "{{ groups['webservers'] | length }}"
```

Filters are useful when creating dynamic configurations.

---

# Part 9 — File Management, Users and Permissions

## 46. Managing Files and Directories

Create a directory:

```yaml
- name: Create application directory
  ansible.builtin.file:
    path: /opt/banking-app
    state: directory
    owner: root
    group: root
    mode: '0755'
```

Create an empty file:

```yaml
- name: Create configuration file
  ansible.builtin.file:
    path: /opt/banking-app/application.conf
    state: touch
    access_time: preserve
    modification_time: preserve
    mode: '0644'
```

Remove a file:

```yaml
- name: Remove obsolete configuration
  ansible.builtin.file:
    path: /opt/banking-app/old.conf
    state: absent
```

Create a symbolic link:

```yaml
- name: Create application symlink
  ansible.builtin.file:
    src: /opt/banking-app
    dest: /opt/current-app
    state: link
```

### File module states

| State | Meaning |
|---|---|
| `directory` | Ensure directory exists |
| `touch` | Ensure file exists, normally updating timestamps |
| `file` | Manage attributes of an existing file |
| `absent` | Ensure path does not exist |
| `link` | Create symbolic link |
| `hard` | Create hard link |

Be careful with `state: absent` on directories because it can recursively remove their contents.

---

## 47. Copying Files

Create a file on the control node:

```bash
mkdir -p files

echo "Application managed by Ansible" > files/application.conf
```

Playbook task:

```yaml
- name: Copy application configuration
  ansible.builtin.copy:
    src: files/application.conf
    dest: /etc/application.conf
    owner: root
    group: root
    mode: '0644'
    backup: true
```

Architecture:

```text
Control Node
files/application.conf
          |
          | SSH
          v
Managed Node
/etc/application.conf
```

| Parameter | Purpose |
|---|---|
| `src` | Source file |
| `dest` | Destination file |
| `owner` | Destination owner |
| `group` | Destination group |
| `mode` | Destination permissions |
| `backup` | Preserve a backup before replacing changed content |
| `remote_src` | Indicates that source is already on the managed node |

Ansible normally compares file content and attributes to determine whether changes are required.

---

## 48. Retrieving Files Using fetch

The `fetch` module performs the opposite operation.

```text
Managed Node
/var/log/application.log
          |
          v
Control Node
collected-logs/
```

Example:

```yaml
- name: Retrieve application log
  ansible.builtin.fetch:
    src: /var/log/application.log
    dest: ./collected-logs/
    flat: false
```

Ansible organizes retrieved files using host-specific paths by default.

This is useful for collecting diagnostics from multiple servers.

However, in banking environments, do not indiscriminately retrieve production logs containing customer data. Collect only approved and appropriately sanitized information.

---

## 49. Managing Configuration Lines

The `lineinfile` module manages individual lines.

```yaml
- name: Configure application port
  ansible.builtin.lineinfile:
    path: /etc/banking-app.conf
    regexp: '^APP_PORT='
    line: 'APP_PORT=8080'
    create: true
    owner: root
    group: root
    mode: '0644'
```

If the file contains:

```text
APP_PORT=3000
```

Ansible replaces it with:

```text
APP_PORT=8080
```

### blockinfile

Manage a complete block of configuration:

```yaml
- name: Configure application settings
  ansible.builtin.blockinfile:
    path: /etc/banking-app.conf
    create: true
    mode: '0644'
    block: |
      APP_ENV=production
      LOG_LEVEL=INFO
      APP_PORT=8080
```

Ansible normally inserts markers identifying the managed block.

| Module | Suitable use |
|---|---|
| `lineinfile` | Manage a specific configuration line |
| `blockinfile` | Manage a section of a configuration file |
| `copy` | Manage an entire static file |
| `template` | Manage an entire dynamically generated file |
| `replace` | Replace matching text patterns |

For configuration files that Ansible completely owns, `template` is often the better option.

---

## 50. Managing Linux Users and Groups

Suppose a banking application must run using a dedicated non-root user.

```yaml
---
- name: Configure application user
  hosts: webservers
  become: true

  tasks:
    - name: Create application group
      ansible.builtin.group:
        name: banking
        system: true
        state: present

    - name: Create application service user
      ansible.builtin.user:
        name: bankapp
        group: banking
        system: true
        create_home: false
        shell: /usr/sbin/nologin
        state: present

    - name: Create application directory
      ansible.builtin.file:
        path: /opt/banking-app
        state: directory
        owner: bankapp
        group: banking
        mode: '0750'
```

Verify:

```bash
ansible webservers -m ansible.builtin.command \
  -a "id bankapp"
```

```bash
ansible webservers -m ansible.builtin.command \
  -a "ls -ld /opt/banking-app"
```

| Parameter | Purpose |
|---|---|
| `system: true` | Creates a system account or group |
| `group` | Primary group |
| `groups` | Supplementary groups |
| `append: true` | Preserves existing supplementary memberships |
| `create_home` | Controls home directory creation |
| `shell` | Configures login shell |
| `state: present` | Ensures user exists |
| `state: absent` | Ensures user does not exist |

A service account should generally not have an interactive login shell unless required.

---

## 51. Managing File Permissions

Ansible can automate Linux permission management.

```yaml
- name: Protect application configuration
  ansible.builtin.file:
    path: /etc/banking-app.conf
    owner: root
    group: banking
    mode: '0640'
```

Permission interpretation:

```text
0640

Owner : rw-
Group : r--
Others: ---
```

This allows the root user to modify the configuration and the banking group to read it.

Example security model:

| Path | Owner | Group | Mode |
|---|---|---|---|
| `/opt/banking-app` | bankapp | banking | `0750` |
| `/etc/banking-app.conf` | root | banking | `0640` |
| `/var/log/banking-app` | bankapp | banking | `0750` |
| Application executable | root | banking | `0750` |
| Public web content | root | root | `0644` |

This is how Linux ownership and permissions can be standardized across an entire fleet of servers.

---

# Part 10 — Templates and Handlers

## 52. What Are Jinja2 Templates?

A template is a file containing placeholders that Ansible replaces with actual values.

Suppose we have two web servers.

```text
web1 → Server name: frontend-primary
web2 → Server name: frontend-secondary
```

Instead of maintaining two separate configuration files, we can maintain one template.

```text
Template
   |
   |-- Variables for web1 --> Configuration for web1
   |
   └── Variables for web2 --> Configuration for web2
```

Create a template directory:

```bash
mkdir -p templates
```

Create `templates/index.html.j2`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ application_name }}</title>
</head>
<body>
    <h1>{{ application_name }}</h1>

    <p>Inventory Host: {{ inventory_hostname }}</p>

    <p>Linux Hostname: {{ ansible_facts['hostname'] }}</p>

    <p>Environment: {{ environment }}</p>
</body>
</html>
```

Playbook:

```yaml
---
- name: Deploy dynamic web page
  hosts: webservers
  become: true

  vars:
    application_name: Banking Application
    environment: Training

  tasks:
    - name: Deploy web page from template
      ansible.builtin.template:
        src: templates/index.html.j2
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: '0644'
```

Each managed server receives a configuration containing its own hostname.

Templates are commonly used for Nginx, Apache, systemd, application configuration, monitoring agents and database configuration.

---

## 53. Jinja2 Conditions and Loops

Templates can contain logic.

```jinja2
APP_NAME={{ application_name }}
APP_PORT={{ application_port }}

{% if environment == 'production' %}
LOG_LEVEL=WARNING
{% else %}
LOG_LEVEL=DEBUG
{% endif %}
```

Generate an Nginx upstream configuration:

```jinja2
upstream backend_servers {
{% for server in backend_servers %}
    server {{ server }};
{% endfor %}
}
```

Variables:

```yaml
backend_servers:
  - 172.31.20.11:8080
  - 172.31.20.12:8080
```

Generated configuration:

```nginx
upstream backend_servers {
    server 172.31.20.11:8080;
    server 172.31.20.12:8080;
}
```

This is useful when generating configurations based on inventory or environment variables.

---

## 54. What Are Handlers?

Suppose Ansible updates an Nginx configuration file.

Nginx must reload its configuration.

However, if the configuration has not changed, there is no reason to reload it.

Handlers solve this problem.

```text
Configuration Changed?
        |
    ----+----
    |       |
   Yes      No
    |       |
 Notify     Do Nothing
 Handler
    |
 Reload Nginx
```

Create `nginx.yml`:

```yaml
---
- name: Configure Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Deploy Nginx configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
        validate: '/usr/sbin/nginx -t -c %s'
      notify: Reload Nginx

    - name: Ensure Nginx is running
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload Nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: reloaded
```

This example requires a complete valid `files/nginx.conf` on the control node.

### Understanding handlers

| Keyword | Purpose |
|---|---|
| `notify` | Schedules a handler when the task reports changed |
| `handlers` | Defines handler tasks |
| `validate` | Validates a temporary candidate file before deployment |
| `%s` | Placeholder for temporary file path |

Handlers generally run at designated synchronization points in the play.

If multiple tasks notify the same handler, it normally executes only once per synchronization point.

Force notified handlers to execute immediately:

```yaml
- name: Apply pending handlers
  ansible.builtin.meta: flush_handlers
```

Handlers are particularly useful for reducing unnecessary application restarts.

---

# Part 11 — Roles, Collections and Project Organization

## 55. What Is an Ansible Role?

A role is a standardized structure for organizing reusable automation.

Suppose we have several playbooks.

```text
Install Nginx
Configure Nginx
Create application users
Deploy application
Install monitoring agents
```

Instead of repeating the same tasks across multiple playbooks, we can organize them into roles.

```text
roles/
 |
 |-- common
 |-- nginx
 |-- application
 |-- database
 └── monitoring
```

Each role has a specific responsibility.

---

## 56. Creating an Ansible Role

Create a project directory:

```bash
mkdir -p ~/ansible-labs/roles-project/roles
cd ~/ansible-labs/roles-project
```

Generate a role:

```bash
ansible-galaxy role init roles/nginx
```

Directory structure:

```text
roles/nginx/
├── defaults/
│   └── main.yml
├── files/
├── handlers/
│   └── main.yml
├── meta/
│   └── main.yml
├── tasks/
│   └── main.yml
├── templates/
├── tests/
└── vars/
    └── main.yml
```

| Directory | Purpose |
|---|---|
| `tasks/` | Main automation tasks |
| `handlers/` | Handler definitions |
| `templates/` | Jinja2 templates |
| `files/` | Static files |
| `defaults/` | Default role variables |
| `vars/` | Role variables |
| `meta/` | Role metadata and dependencies |
| `tests/` | Generated testing scaffolding |

Ansible automatically recognizes these standard directories when executing a role.

---

## 57. Practical Role Example

Create `roles/nginx/defaults/main.yml`:

```yaml
---
nginx_package: nginx
nginx_service: nginx
application_name: Banking Application
```

Create `roles/nginx/tasks/main.yml`:

```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: "{{ nginx_package }}"
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Deploy application web page
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: root
    group: root
    mode: '0644'

- name: Start and enable Nginx
  ansible.builtin.systemd_service:
    name: "{{ nginx_service }}"
    state: started
    enabled: true
```

Create `roles/nginx/templates/index.html.j2`:

```html
<h1>{{ application_name }}</h1>

<p>Server: {{ inventory_hostname }}</p>
```

Create `site.yml`:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true

  roles:
    - nginx
```

Copy your inventory and configuration files into this project directory, then execute:

```bash
ansible-playbook -i inventory.ini site.yml
```

A role can be reused in multiple playbooks.

```yaml
roles:
  - role: nginx
    application_name: Payment Application
```

The role defaults can be overridden without modifying the role itself.

---

## 58. Roles vs Playbooks vs Tasks

| Component | Purpose | Example |
|---|---|---|
| Module | Performs a particular operation | Install package |
| Task | Calls a module with arguments | Install Nginx |
| Play | Maps tasks to hosts | Configure web servers |
| Playbook | Contains one or more plays | Deploy banking infrastructure |
| Role | Organizes reusable automation | Nginx configuration |
| Collection | Distributes automation content | AWS modules |

A useful analogy:

```text
Module     → Individual tool

Task       → Operation using a tool

Play       → Work assigned to a team

Playbook   → Complete work plan

Role       → Reusable standard procedure

Collection → Toolbox containing procedures and tools
```

---

## 59. What Is Ansible Galaxy?

Ansible Galaxy is a platform for discovering and distributing reusable Ansible roles and collections.

Official platform: [Ansible Galaxy](https://galaxy.ansible.com/?utm_source=chatgpt.com).

Install a collection:

```bash
ansible-galaxy collection install amazon.aws
```

Install Kubernetes modules:

```bash
ansible-galaxy collection install kubernetes.core
```

Install Docker modules:

```bash
ansible-galaxy collection install community.docker
```

List installed collections:

```bash
ansible-galaxy collection list
```

List installed roles:

```bash
ansible-galaxy role list
```

Create a collection:

```bash
ansible-galaxy collection init company.automation
```

Collections can contain:

- Modules.
- Roles.
- Plugins.
- Documentation.
- Tests.
- Playbooks.

Review third-party collection code, maintainers, dependencies and supported versions before using it in production.

---

## 60. Managing Collection Dependencies

Create `requirements.yml`:

```yaml
---
collections:
  - name: amazon.aws

  - name: community.docker

  - name: kubernetes.core

  - name: ansible.posix
```

Install dependencies:

```bash
ansible-galaxy collection install -r requirements.yml
```

The `-r` flag specifies a requirements file.

For production, pin collection versions that have been tested together with your Ansible Core and Python versions.

Collections may also require external Python libraries.

For example, AWS automation commonly requires:

```text
boto3
botocore
```

When Ansible is installed using pipx, inject dependencies into its environment:

```bash
pipx inject ansible boto3 botocore
```

Installing a collection does not necessarily install all of its Python dependencies.

The dependencies must be available in the Python environment on the host where the relevant module executes.

---

# Part 12 — Advanced Execution and Error Handling

## 61. Ansible Tags

Tags allow selected parts of a playbook to execute.

```yaml
---
- name: Configure application
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
      tags:
        - install

    - name: Deploy application
      ansible.builtin.copy:
        content: "Application version 1"
        dest: /var/www/html/index.html
        mode: '0644'
      tags:
        - deploy

    - name: Start Nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: started
      tags:
        - service
```

Execute installation tasks:

```bash
ansible-playbook site.yml --tags install
```

Execute deployment tasks:

```bash
ansible-playbook site.yml --tags deploy
```

Skip installation:

```bash
ansible-playbook site.yml --skip-tags install
```

List tags:

```bash
ansible-playbook site.yml --list-tags
```

Tags are useful when a large playbook contains multiple independent operational functions.

Be aware that selecting a tag can skip prerequisite tasks.

---

## 62. Error Handling Using block, rescue and always

These keywords provide structured error handling.

```yaml
---
- name: Check application availability
  hosts: webservers

  tasks:
    - name: Application health verification
      block:
        - name: Check application endpoint
          ansible.builtin.uri:
            url: http://127.0.0.1
            status_code: 200

      rescue:
        - name: Collect Nginx status
          ansible.builtin.command:
            cmd: systemctl status nginx --no-pager
          register: service_status
          changed_when: false
          failed_when: false

        - name: Display service diagnostics
          ansible.builtin.debug:
            var: service_status.stdout_lines

        - name: Report unsuccessful health check
          ansible.builtin.fail:
            msg: Application health check failed

      always:
        - name: Display completion message
          ansible.builtin.debug:
            msg: "Health verification finished on {{ inventory_hostname }}"
```

| Keyword | Purpose |
|---|---|
| `block` | Groups normal tasks |
| `rescue` | Executes when a task in the block fails |
| `always` | Executes after the block or rescue under normal block processing |
| `fail` | Explicitly reports failure |

Conceptually similar to:

```python
try:
    perform_operation()
except Exception:
    handle_failure()
finally:
    cleanup()
```

Unreachable hosts and invalid task definitions are not handled in the same way as ordinary failed tasks.

Ansible does not automatically roll back earlier successful configuration changes.

---

## 63. changed_when and failed_when

Sometimes a command is read-only, but Ansible cannot determine that automatically.

```yaml
- name: Read hostname
  ansible.builtin.command: hostname
  changed_when: false
```

This prevents a read-only command from reporting a configuration change.

Customize failure conditions:

```yaml
- name: Check Nginx status
  ansible.builtin.command:
    cmd: systemctl is-active nginx
  register: service_result
  changed_when: false
  failed_when: service_result.rc not in [0, 3]
```

| Keyword | Purpose |
|---|---|
| `changed_when` | Defines when a task reports a change |
| `failed_when` | Defines when a task reports failure |
| `ignore_errors` | Continues after an ordinary task failure |

Avoid using:

```yaml
ignore_errors: true
```

on every task. This can hide genuine production failures.

Use explicit failure conditions or structured error handling instead.

---

## 64. Retries and Waiting

Applications do not always become ready immediately after starting.

Ansible can retry an operation.

```yaml
- name: Wait for application readiness
  ansible.builtin.uri:
    url: http://127.0.0.1:8080/health
    status_code: 200
  register: health_result
  until: health_result.status | default(0) == 200
  retries: 12
  delay: 5
```

| Keyword | Purpose |
|---|---|
| `register` | Stores task result |
| `until` | Defines success condition |
| `retries` | Controls retry attempts |
| `delay` | Wait between attempts in seconds |

Wait for a TCP port:

```yaml
- name: Wait for Oracle listener
  ansible.builtin.wait_for:
    host: 172.31.30.11
    port: 1521
    timeout: 60
```

This confirms that the TCP port becomes reachable from the host executing the module.

It does not prove that Oracle authentication or SQL queries will succeed.

---

## 65. Parallel Execution and Forks

Ansible can manage multiple hosts simultaneously.

```text
                     Control Node
                          |
          ---------------------------------
          |               |               |
        web1            web2            web3
```

The default fork count is commonly five.

Set a higher value:

```bash
ansible-playbook site.yml -f 10
```

Or configure:

```ini
[defaults]
forks = 10
```

Increasing forks can improve execution speed but also increases:

- Control node CPU and memory usage.
- Concurrent SSH connections.
- Network traffic.
- API requests.
- Load on shared services.

For a `t3.micro` control node managing two or three workers, the default fork count is sufficient.

---

## 66. Ansible Execution Strategies

The default strategy is normally `linear`.

```text
Task 1: Execute on all active hosts
                  |
Task 2: Execute on all active hosts
                  |
Task 3: Execute on all active hosts
```

With the `free` strategy:

```text
Host 1: Task 1 → Task 2 → Task 3

Host 2: Task 1 ------→ Task 2 → Task 3
```

Faster hosts can continue without waiting for slower hosts to complete the same task.

Example:

```yaml
- name: Configure independent servers
  hosts: webservers
  strategy: free

  tasks:
    - name: Collect hostname
      ansible.builtin.command: hostname
      changed_when: false
```

| Strategy | Suitable scenario |
|---|---|
| `linear` | Coordinated execution across hosts |
| `free` | Independent hosts with varying execution speeds |

Avoid `free` when tasks require synchronization across multiple hosts.

---

## 67. Rolling Deployments Using serial

Suppose a banking application has 10 backend servers.

Restarting all 10 simultaneously could make the application unavailable.

Ansible supports rolling execution using `serial`.

```yaml
---
- name: Rolling application deployment
  hosts: backend
  become: true
  serial: 2
  any_errors_fatal: true

  tasks:
    - name: Restart application
      ansible.builtin.systemd_service:
        name: banking-app
        state: restarted

    - name: Verify application health
      ansible.builtin.uri:
        url: http://127.0.0.1:8080/health
        status_code: 200
      register: health
      until: health.status | default(0) == 200
      retries: 12
      delay: 5
```

Architecture:

```text
10 Application Servers

Batch 1: Server 1 and Server 2
                  |
            Health Check
                  |
Batch 2: Server 3 and Server 4
                  |
            Health Check
                  |
            Remaining Batches
```

Supported examples:

```yaml
serial: 1
```

```yaml
serial: 2
```

```yaml
serial: "25%"
```

For a real production rolling deployment, you would normally also drain traffic from the selected servers, wait for active connections, deploy, verify readiness and return the servers to the load balancer.

The example demonstrates batching but does not implement load balancer draining or guarantee zero downtime.

---

## 68. Delegation and run_once

Normally, a task executes on the targeted managed node.

Delegation allows execution on another host.

```yaml
- name: Check application from control node
  ansible.builtin.uri:
    url: "http://{{ ansible_host }}"
    status_code: 200
  delegate_to: localhost
```

Architecture:

```text
Play targets web1
        |
Task delegated to localhost
        |
Control node performs HTTP request to web1
```

Execute a task once:

```yaml
- name: Display deployment start
  ansible.builtin.debug:
    msg: Deployment started
  run_once: true
```

Useful scenarios:

| Feature | Example |
|---|---|
| `delegate_to` | Remove a server from a load balancer |
| `delegate_to: localhost` | Execute cloud API operations |
| `run_once` | Perform a shared initialization operation |
| `local` connection | Configure the control node itself |

With `serial`, `run_once` normally means once per batch, not necessarily once for the entire play.

For operations such as database schema migrations, this distinction is important.

---

# Part 13 — Ansible Security and Secrets Management

## 69. What Is Ansible Vault?

Ansible Vault encrypts sensitive files and variables used by Ansible.

Suppose a playbook requires:

```yaml
database_username: bank_app
database_password: example-password
```

Storing this directly in a Git repository would expose the password.

Ansible Vault allows us to encrypt the variable file.

```text
Plaintext Variables
        |
        v
Ansible Vault Encryption
        |
        v
Encrypted Variable File
        |
        v
Ansible decrypts during authorized execution
```

Create an encrypted file:

```bash
ansible-vault create secrets.yml
```

Ansible prompts for a vault password and opens an editor.

Example content:

```yaml
vault_database_username: bank_app
vault_database_password: TRAINING_PLACEHOLDER
```

Use the encrypted file:

```yaml
---
- name: Load protected variables
  hosts: webservers

  vars_files:
    - secrets.yml

  tasks:
    - name: Verify database username is configured
      ansible.builtin.assert:
        that:
          - vault_database_username | length > 0
          - vault_database_password | length > 0
      no_log: true
```

Execute:

```bash
ansible-playbook site.yml --ask-vault-pass
```

---

## 70. Ansible Vault Commands

| Command | Purpose |
|---|---|
| `ansible-vault create secrets.yml` | Create encrypted file |
| `ansible-vault encrypt secrets.yml` | Encrypt existing file |
| `ansible-vault decrypt secrets.yml` | Permanently decrypt file |
| `ansible-vault edit secrets.yml` | Edit encrypted file |
| `ansible-vault view secrets.yml` | View decrypted content |
| `ansible-vault rekey secrets.yml` | Change vault encryption password |
| `ansible-vault encrypt_string` | Encrypt individual variable values |

Use a vault password file:

```bash
ansible-playbook site.yml \
  --vault-password-file ~/.ansible-vault-pass
```

Protect the password file:

```bash
chmod 600 ~/.ansible-vault-pass
```

Do not commit the vault password file to Git.

### Important limitation

Ansible Vault protects encrypted content at rest.

After Ansible decrypts a value, that value can still be exposed through:

- Debug output.
- Application configuration files.
- Temporary files.
- External commands.
- Application logs.
- Inappropriate file permissions.

Vault is not a complete enterprise secrets management system.

---

## 71. Using no_log

Sensitive tasks should avoid displaying secrets.

```yaml
- name: Deploy protected application configuration
  ansible.builtin.template:
    src: database.conf.j2
    dest: /etc/banking/database.conf
    owner: root
    group: banking
    mode: '0640'
  no_log: true
  diff: false
```

| Setting | Purpose |
|---|---|
| `no_log: true` | Suppresses normal task result details |
| `diff: false` | Prevents configuration differences from being displayed |

These settings do not encrypt the destination file or prevent the application itself from logging secrets.

Use appropriate file permissions and external secret management mechanisms.

---

## 72. Ansible Vault vs Other Secret Managers

| Tool | Primary purpose |
|---|---|
| Ansible Vault | Encrypt automation files and variables |
| HashiCorp Vault | Centralized secrets management and dynamic credentials |
| AWS Secrets Manager | Managed secrets storage and rotation |
| AWS Systems Manager Parameter Store | Centralized configuration and secure parameters |
| Azure Key Vault | Secrets, keys and certificates |
| Google Secret Manager | Managed secret storage |
| GitHub Actions Secrets | Secrets for CI/CD workflows |

For a small training environment, Ansible Vault is sufficient for demonstrating encrypted variables.

For a banking production environment, a centralized secrets manager with access control, auditing, credential rotation and temporary credentials is generally preferable.

---

# Part 14 — Dynamic Inventory and Cloud Integration

## 73. Static vs Dynamic Inventory

So far, we have manually entered IP addresses.

```ini
[webservers]
web1 ansible_host=172.31.10.11
web2 ansible_host=172.31.10.12
```

This is a static inventory.

Suppose an Auto Scaling Group creates or terminates EC2 instances automatically.

Manually updating the inventory becomes difficult.

Dynamic inventory solves this problem.

```text
Ansible
   |
   v
Dynamic Inventory Plugin
   |
   v
AWS EC2 API
   |
   v
Discover Running Instances
   |
   v
Generate Inventory
```

| Static inventory | Dynamic inventory |
|---|---|
| Manually maintained | Generated from external systems |
| Fixed hosts | Can discover changing hosts |
| Suitable for small labs | Suitable for cloud environments |
| Requires manual updates | Can reflect current infrastructure |

---

## 74. AWS EC2 Dynamic Inventory

Install the AWS collection:

```bash
ansible-galaxy collection install amazon.aws
```

Install Python dependencies:

```bash
pipx inject ansible boto3 botocore
```

Configure AWS credentials:

```bash
aws configure --profile ansible-lab
```

Select the profile:

```bash
export AWS_PROFILE=ansible-lab
```

Verify:

```bash
aws sts get-caller-identity
```

Create `inventory.aws_ec2.yml`:

```yaml
---
plugin: amazon.aws.aws_ec2

regions:
  - us-east-1

filters:
  instance-state-name: running
  tag:ManagedBy: Ansible

hostnames:
  - instance-id

compose:
  ansible_host: private_ip_address

keyed_groups:
  - key: tags.Role
    prefix: role
```

Example AWS tags:

| Instance | ManagedBy | Role |
|---|---|---|
| Server 1 | Ansible | web |
| Server 2 | Ansible | web |
| Server 3 | Ansible | database |

Ansible can generate groups such as:

```text
role_web
role_database
```

Inspect inventory:

```bash
ansible-inventory -i inventory.aws_ec2.yml --graph
```

Test discovered web servers:

```bash
ansible role_web \
  -i inventory.aws_ec2.yml \
  -u ubuntu \
  --private-key ~/.ssh/ansible_lab \
  -m ansible.builtin.ping
```

Dynamic inventory requires suitable AWS read permissions, such as `ec2:DescribeInstances`.

AWS API credentials discover the instances, while SSH credentials authenticate to the operating systems. These are separate authentication mechanisms.

---

# Part 15 — Ansible Integration With DevOps Tools

## 75. Ansible vs Terraform

This is one of the most important distinctions.

Suppose we need three application servers.

Terraform creates the servers.

Ansible configures them.

```text
Terraform
    |
    v
Create EC2 Instances
    |
    v
Obtain Private IP Addresses
    |
    v
Ansible
    |
    v
Install Packages
Create Users
Configure Permissions
Deploy Applications
```

| Feature | Terraform | Ansible |
|---|---|---|
| Primary purpose | Infrastructure lifecycle | Configuration and operational automation |
| Language | HCL | YAML |
| Communication | Provider APIs | SSH, WinRM, APIs |
| Persistent state | Terraform state | No equivalent general-purpose state file |
| Create EC2 | Yes | Yes |
| Install Linux packages | Possible, not primary purpose | Yes |
| Manage Linux users | Not primary purpose | Yes |
| Manage configuration files | Limited | Yes |
| Dependency management | Resource dependency graph | Ordered tasks and plays |
| Execution preview | Terraform plan | Check mode and diff |
| Continuous enforcement | Not by default | Not by default |

The tools overlap, but their strengths are complementary.

---

## 76. Terraform and Ansible Integration

Terraform can output server IP addresses.

```hcl
output "server_ips" {
  value = {
    for name, instance in aws_instance.server :
    name => instance.private_ip
  }
}
```

Example output:

```json
{
  "frontend": "172.31.10.11",
  "backend": "172.31.10.12"
}
```

Retrieve:

```bash
terraform output -json server_ips
```

These addresses can be used to generate an Ansible inventory.

Ansible can also use AWS dynamic inventory to discover instances based on tags created by Terraform.

```text
Terraform
    |
    | Create EC2 with tags
    v
AWS
    |
    | Discover tagged instances
    v
Ansible Dynamic Inventory
    |
    v
Configure Servers
```

For cloud environments, dynamic inventory is often more maintainable than manually generating and updating inventory files.

---

## 77. Ansible and Docker

Ansible can install Docker, configure the Docker daemon and manage containers.

Install the collection:

```bash
ansible-galaxy collection install community.docker
```

Example task for a server where Docker is already installed:

```yaml
- name: Run Nginx container
  community.docker.docker_container:
    name: nginx-web
    image: nginx:stable
    state: started
    restart_policy: unless-stopped
    published_ports:
      - "127.0.0.1:8080:80"
```

Architecture:

```text
Ansible
   |
   v
Remote Linux Server
   |
   v
Docker API
   |
   v
Docker Container
```

Ansible can manage:

| Component | Automation |
|---|---|
| Docker Engine | Installation and configuration |
| Images | Pull approved images |
| Containers | Create, start and remove |
| Networks | Create container networks |
| Volumes | Manage persistent storage |
| Compose | Deploy multi-container applications |

For reproducible production deployments, use tested image versions or immutable image digests rather than floating tags.

For large-scale container orchestration, Kubernetes is generally more appropriate than managing every container directly with Ansible.

---

## 78. Ansible and Kubernetes

Ansible can be used to configure a self-managed Kubernetes cluster.

```text
Terraform
    |
    v
Create EC2 Instances
    |
    v
Ansible
    |
    |-- Configure Linux prerequisites
    |-- Configure kernel modules
    |-- Configure sysctl settings
    |-- Install containerd
    |-- Install kubeadm
    |-- Install kubelet
    |-- Install kubectl
    |
    v
Initialize Kubernetes Control Plane
    |
    v
Join Worker Nodes
```

Ansible can automate operating system preparation.

Example:

```yaml
- name: Load overlay kernel module
  community.general.modprobe:
    name: overlay
    state: present
```

Configure IPv4 forwarding:

```yaml
- name: Enable IPv4 forwarding
  ansible.posix.sysctl:
    name: net.ipv4.ip_forward
    value: '1'
    state: present
    reload: true
```

The required collections must be installed before using these modules.

Ansible can also communicate directly with the Kubernetes API.

```yaml
- name: Create Kubernetes namespace
  kubernetes.core.k8s:
    state: present
    definition:
      apiVersion: v1
      kind: Namespace
      metadata:
        name: banking
  delegate_to: localhost
  run_once: true
```

This requires valid Kubernetes credentials and the collection's Python dependencies on the execution host.

### Better alternatives for specific requirements

| Requirement | Suitable tool |
|---|---|
| Configure Linux Kubernetes nodes | Ansible |
| Automate complex Kubernetes cluster installation | Kubespray |
| Provision managed EKS infrastructure | Terraform |
| Package Kubernetes applications | Helm |
| Continuously synchronize Kubernetes manifests | Argo CD or Flux |
| Schedule and manage containers | Kubernetes |

Kubespray is an Ansible-based project designed for Kubernetes cluster deployment.

---

## 79. Ansible and GitHub Actions

Ansible playbooks should be stored in Git.

A typical automation pipeline:

```text
Engineer Changes Playbook
           |
           v
       Git Commit
           |
           v
       Pull Request
           |
           v
     YAML Validation
           |
           v
      Ansible Lint
           |
           v
     Syntax Check
           |
           v
     Test Environment
           |
           v
    Production Approval
           |
           v
     Execute Playbook
```

Example workflow:

```yaml
name: Validate Ansible

on:
  push:
    branches:
      - main

  pull_request:

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Configure Python
        uses: actions/setup-python@v6
        with:
          python-version: '3.12'

      - name: Install Ansible tooling
        run: |
          python -m pip install ansible ansible-lint

      - name: Install collections
        run: |
          ansible-galaxy collection install -r requirements.yml

      - name: Check playbook syntax
        run: |
          ansible-playbook \
            -i inventory.ini \
            site.yml \
            --syntax-check

      - name: Run Ansible lint
        run: |
          ansible-lint site.yml
```

This example validates the automation but does not connect to production servers.

For production execution, consider protected environments, approval gates, short-lived credentials, pinned dependencies and a runner with approved network access to private managed nodes.

---

# Part 16 — Enterprise Ansible Architecture

## 80. Ansible CLI vs AWX vs Automation Platform

Ansible CLI is suitable for individual engineers and smaller automation environments.

Large organizations often need centralized automation management.

```text
Engineers
    |
    v
Central Automation Platform
    |
    |-- RBAC
    |-- Credentials
    |-- Inventory
    |-- Schedules
    |-- Job Templates
    |-- Execution Logs
    |-- Approval Workflows
    |
    v
Execution Environments
    |
    v
Managed Infrastructure
```

| Feature | Ansible CLI | AWX | Red Hat Ansible Automation Platform |
|---|---|---|---|
| Command-line execution | Yes | Supported through jobs and interfaces | Supported |
| Centralized UI | No | Yes | Yes |
| Role-based access control | External controls | Yes | Yes |
| Scheduling | External scheduler | Yes | Yes |
| Credential management | Manual or external | Centralized | Centralized |
| Job history | External logging | Yes | Yes |
| Workflows | Playbooks and external tools | Yes | Yes |
| Enterprise vendor support | No bundled enterprise support | Community project | Commercial support |
| Execution environments | Can be used | Yes | Yes |

AWX is an upstream open-source automation project.

Red Hat Ansible Automation Platform is a commercially supported enterprise automation platform.

Ansible Tower is an older product name associated with what evolved into Automation Controller.

---

## 81. What Is an Execution Environment?

An execution environment is a container image containing the automation runtime and its dependencies.

```text
Execution Environment Container
 |
 |-- Python
 |-- Ansible Core
 |-- Collections
 |-- Python Libraries
 |-- System Packages
 └── Automation Dependencies
```

Without execution environments:

```text
Engineer A → Ansible version X

Engineer B → Ansible version Y

CI Runner  → Different Python dependencies
```

This can cause inconsistent execution results.

With execution environments:

```text
Engineer A ----\
                \
Engineer B ------> Same Execution Environment
                /
CI Runner -----/
```

Everyone executes automation using a standardized runtime.

Ansible Builder can be used to construct execution environment images.

This is especially useful in regulated environments where dependencies must be tested, reviewed and controlled.

---

## 82. Event-Driven Ansible

Traditional Ansible execution is initiated manually or through a schedule.

Event-Driven Ansible can initiate automation based on incoming events and predefined rules.

```text
Monitoring System
        |
        v
Operational Event
        |
        v
Event-Driven Ansible
        |
        v
Evaluate Rule
        |
        v
Execute Approved Automation
```

Example SRE scenario:

```text
Prometheus detects application unavailable
                  |
Alertmanager sends approved event
                  |
Event-Driven Ansible evaluates rule
                  |
Collect diagnostic information
                  |
Execute approved remediation
                  |
Verify application health
                  |
Notify operations team
```

Possible use cases include certificate expiration, configuration drift, service failure, operational ticket events and security policy violations.

For critical banking systems, automated remediation should include authorization, deduplication, cooldown periods, bounded retries, audit logs and appropriate approval requirements.

Not every alert should automatically trigger a server restart.

---

# Part 17 — Practical SRE Automation Labs

## 83. Lab — Collect Server Health Information

Create `health-check.yml`:

```yaml
---
- name: Collect Linux server health
  hosts: all
  gather_facts: true

  tasks:
    - name: Collect uptime
      ansible.builtin.command: uptime
      register: uptime_result
      changed_when: false

    - name: Collect memory usage
      ansible.builtin.command: free -h
      register: memory_result
      changed_when: false

    - name: Collect disk usage
      ansible.builtin.command: df -h
      register: disk_result
      changed_when: false

    - name: Collect inode usage
      ansible.builtin.command: df -i
      register: inode_result
      changed_when: false

    - name: Collect failed systemd units
      ansible.builtin.command:
        cmd: systemctl --failed --no-pager
      register: failed_services
      changed_when: false

    - name: Display server health report
      ansible.builtin.debug:
        msg:
          hostname: "{{ inventory_hostname }}"
          os: "{{ ansible_facts['distribution'] }}"
          uptime: "{{ uptime_result.stdout }}"
          memory: "{{ memory_result.stdout_lines }}"
          disk: "{{ disk_result.stdout_lines }}"
          inodes: "{{ inode_result.stdout_lines }}"
          failed_services: "{{ failed_services.stdout_lines }}"
```

Execute:

```bash
ansible-playbook health-check.yml
```

This combines Linux administration commands with Ansible fleet-wide automation.

### Real-world use case

During an incident, an SRE can collect health information from dozens of servers without manually opening individual SSH sessions.

For continuous monitoring, Prometheus and suitable exporters remain a better choice.

---

## 84. Lab — Disk Usage Threshold Validation

Create `disk-check.yml`:

```yaml
---
- name: Validate root filesystem usage
  hosts: all

  vars:
    disk_threshold: 80

  tasks:
    - name: Read root filesystem usage
      ansible.builtin.command:
        cmd: df --output=pcent /
      register: disk_result
      changed_when: false

    - name: Extract disk usage percentage
      ansible.builtin.set_fact:
        disk_usage: >-
          {{
            disk_result.stdout_lines[-1]
            | trim
            | replace('%', '')
            | int
          }}

    - name: Display disk usage
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} disk usage is {{ disk_usage }}%"

    - name: Validate disk threshold
      ansible.builtin.assert:
        that:
          - disk_usage | int < disk_threshold | int
        fail_msg: "Disk usage has reached the configured threshold"
        success_msg: "Disk usage is within the configured threshold"
```

Execute:

```bash
ansible-playbook disk-check.yml
```

Test with a lower threshold:

```bash
ansible-playbook disk-check.yml -e "disk_threshold=1"
```

| Module | Purpose |
|---|---|
| `set_fact` | Defines a host-specific runtime variable |
| `assert` | Validates conditions |
| `command` | Executes Linux command |
| `debug` | Displays results |

This is useful as a pre-deployment check to ensure servers have sufficient available storage.

---

## 85. Lab — Service Remediation

Install Nginx using the earlier playbook.

Create `service-remediation.yml`:

```yaml
---
- name: Ensure Nginx is operational
  hosts: webservers
  become: true

  tasks:
    - name: Ensure Nginx is running
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true

    - name: Verify HTTP response
      ansible.builtin.uri:
        url: http://127.0.0.1
        status_code: 200
      register: http_result
      until: http_result.status | default(0) == 200
      retries: 5
      delay: 3

    - name: Display health status
      ansible.builtin.debug:
        msg: "Nginx is healthy on {{ inventory_hostname }}"
```

Simulate a service failure on a disposable training server:

```bash
ansible web1 -b \
  -m ansible.builtin.systemd_service \
  -a "name=nginx state=stopped"
```

Execute remediation:

```bash
ansible-playbook service-remediation.yml --limit web1
```

Ansible starts the service and verifies the HTTP endpoint.

For continuous local service recovery, a suitable systemd restart policy is usually preferable. For containerized applications, Kubernetes health probes and controllers provide native recovery mechanisms.

Ansible is useful when remediation requires coordinated operations across multiple systems.

---

## 86. Lab — Oracle Database Connectivity Validation

This connects Ansible with the Oracle SQL architecture discussed earlier.

Suppose our application servers communicate with an Oracle database:

```text
Application Server
       |
       | TCP 1521
       v
Oracle Database Server
```

Create `oracle-connectivity.yml`:

```yaml
---
- name: Validate Oracle database connectivity
  hosts: webservers

  vars:
    database_host: 172.31.30.11
    database_port: 1521

  tasks:
    - name: Check Oracle listener connectivity
      ansible.builtin.wait_for:
        host: "{{ database_host }}"
        port: "{{ database_port }}"
        timeout: 10
        state: started

    - name: Report connectivity
      ansible.builtin.debug:
        msg: >-
          {{ inventory_hostname }} can reach
          {{ database_host }}:{{ database_port }}
```

Execute:

```bash
ansible-playbook oracle-connectivity.yml
```

This verifies connectivity from each application server rather than only from the control node.

For a complete database readiness check, the application should also establish an authenticated Oracle connection and execute a lightweight SQL query such as:

```sql
SELECT 1 FROM dual;
```

A reachable TCP port alone does not guarantee database readiness.

---

## 87. Lab — Security Patch Management

Ansible can automate approved patch installation.

For a disposable training environment:

```yaml
---
- name: Install approved package updates
  hosts: webservers
  become: true
  serial: 1

  tasks:
    - name: Refresh package information
      ansible.builtin.apt:
        update_cache: true

    - name: Upgrade approved package
      ansible.builtin.apt:
        name: curl
        state: latest
        only_upgrade: true

    - name: Check whether reboot is required
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_required

    - name: Report reboot requirement
      ansible.builtin.debug:
        msg: "Reboot required on {{ inventory_hostname }}"
      when: reboot_required.stat.exists
```

Ansible also provides a reboot module:

```yaml
- name: Reboot server after approved maintenance
  ansible.builtin.reboot:
    reboot_timeout: 600
    post_reboot_delay: 10
```

| Parameter | Purpose |
|---|---|
| `reboot_timeout` | Time allowed for reboot verification |
| `post_reboot_delay` | Additional wait after reboot |
| `test_command` | Command used to verify system availability |

Production patching requires tested package versions, maintenance windows, workload draining, backups where appropriate and post-maintenance health checks.

Do not automatically reboot every production server at the same time.

---

# Part 18 — Troubleshooting Ansible

## 88. Understanding the Troubleshooting Layers

When Ansible fails, identify which layer is responsible.

```text
Playbook YAML
      |
Inventory
      |
Ansible Configuration
      |
Network Connectivity
      |
SSH Host Verification
      |
SSH Authentication
      |
Linux Permissions
      |
Python Interpreter
      |
Ansible Module
      |
Operating System / Application
```

Troubleshoot from the lowest relevant layer rather than immediately modifying the playbook.

---

## 89. Error: UNREACHABLE

Example:

```text
web1 | UNREACHABLE!
```

Possible reasons:

- Incorrect IP address.
- Server is stopped.
- Security group blocks SSH.
- Incorrect username.
- Missing SSH key.
- Host key verification failed.
- Routing or firewall issue.

### Step 1: Verify inventory

```bash
ansible-inventory --graph
```

```bash
ansible-inventory --host web1
```

### Step 2: Verify network

```bash
ip route get 172.31.10.11
```

```bash
nc -vz -w 5 172.31.10.11 22
```

### Step 3: Verify SSH

```bash
ssh -vvv -i ~/.ssh/ansible_lab ubuntu@172.31.10.11
```

### Step 4: Verify Ansible

```bash
ansible web1 -m ansible.builtin.ping -vvv
```

| Result | Possible interpretation |
|---|---|
| Connection timed out | Network, firewall, routing or security group |
| Connection refused | SSH service not listening or connection rejected |
| Permission denied | Authentication failure |
| Host key verification failed | Server identity verification problem |
| SSH succeeds but Ansible fails | Python, module or configuration issue |

---

## 90. Error: Permission Denied (Publickey)

Example:

```text
Permission denied (publickey).
```

Check private key permissions:

```bash
ls -l ~/.ssh/ansible_lab
```

Correct if necessary:

```bash
chmod 600 ~/.ssh/ansible_lab
```

Check inventory username:

```ini
ansible_user=ubuntu
```

Check whether the corresponding public key exists in the managed user's:

```text
~/.ssh/authorized_keys
```

Verify that the correct private key is being used.

```bash
ssh -i ~/.ssh/ansible_lab ubuntu@172.31.10.11
```

The AWS IAM user who created an EC2 instance is not automatically the Linux SSH user.

AWS IAM permissions and Linux authentication are different security layers.

---

## 91. Error: Missing Sudo Password

Example:

```text
Missing sudo password
```

Possible reason:

Ansible authenticated successfully through SSH but cannot perform the requested privilege escalation.

Try:

```bash
ansible all -b -K \
  -m ansible.builtin.command \
  -a "whoami"
```

Check remote sudo permissions:

```bash
sudo -l
```

Check whether non-interactive sudo is available:

```bash
sudo -n true
```

The `-n` flag prevents sudo from prompting interactively.

Do not grant unrestricted sudo access simply to resolve an automation failure. Determine which administrative permissions the automation actually requires.

---

## 92. Error: Python Interpreter Not Found

Example:

```text
/usr/bin/python3: not found
```

Check using the raw module:

```bash
ansible all -m ansible.builtin.raw \
  -a "command -v python3"
```

If Python is missing on Ubuntu:

```bash
ansible all -b -m ansible.builtin.raw \
  -a "apt-get update && apt-get install -y python3"
```

Specify the interpreter if necessary:

```ini
ansible_python_interpreter=/usr/bin/python3
```

Ansible can also automatically discover a suitable Python interpreter.

---

## 93. Error: Could Not Resolve Module or Action

Example:

```text
couldn't resolve module/action
```

Possible causes:

- Incorrect module name.
- Required collection is missing.
- Incompatible Ansible Core version.
- Collection installation path is incorrect.

Inspect collections:

```bash
ansible-galaxy collection list
```

Inspect module documentation:

```bash
ansible-doc community.docker.docker_container
```

Install the missing collection:

```bash
ansible-galaxy collection install community.docker
```

Check the runtime:

```bash
ansible --version
```

---

## 94. Error: APT Package Manager Lock

Example:

```text
Could not get lock /var/lib/dpkg/lock-frontend
```

Possible causes:

- Ubuntu unattended upgrades are running.
- Another administrator is installing packages.
- Cloud-init is still installing packages.
- Another automation job is running.

Check:

```bash
ps -ef | grep -E 'apt|dpkg|unattended'
```

Check cloud-init:

```bash
sudo cloud-init status --long
```

Ansible APT module supports waiting for package locks:

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    lock_timeout: 120
```

Avoid deleting package manager lock files while an active package operation is running.

---

## 95. Error: Undefined Variable

Example:

```text
'application_port' is undefined
```

Possible reasons:

- Variable name is incorrect.
- Variable file is not loaded.
- Host belongs to the wrong group.
- A task producing the registered variable was skipped.
- Fact gathering is disabled.

Inspect host variables:

```bash
ansible-inventory --host web1
```

Display a non-sensitive variable:

```yaml
- name: Inspect application port
  ansible.builtin.debug:
    var: application_port
```

Provide a default when appropriate:

```yaml
"{{ application_port | default(8080) }}"
```

For mandatory configuration, fail explicitly:

```yaml
- name: Validate required variable
  ansible.builtin.assert:
    that:
      - application_port is defined
```

Do not use defaults to silently hide missing critical production configuration.

---

## 96. Ansible Debugging and Validation Tools

Increase verbosity:

```bash
ansible-playbook site.yml -v
```

```bash
ansible-playbook site.yml -vvv
```

Check syntax:

```bash
ansible-playbook site.yml --syntax-check
```

Check target hosts:

```bash
ansible-playbook site.yml --list-hosts
```

Preview supported changes:

```bash
ansible-playbook site.yml --check --diff
```

Install Ansible Lint:

```bash
pipx install ansible-lint
```

Run:

```bash
ansible-lint site.yml
```

Ansible Lint helps identify problems such as:

| Problem | Example |
|---|---|
| Non-standard module names | Using short names instead of FQCN |
| Poor idempotency | Unnecessary shell commands |
| Missing task names | Unclear automation output |
| YAML formatting | Invalid or inconsistent formatting |
| Risky file permissions | Missing explicit modes |
| Unnecessary command execution | Using shell instead of purpose-built modules |

For testing reusable roles and collections, Molecule can provide scenario-based automation testing.

Verbose logs and diff output may expose sensitive information. Use them carefully in production.

---

# Part 19 — Ansible in a Real-World Banking Environment

## 97. Enterprise Application Architecture

Consider a banking application with frontend, backend, database and monitoring servers.

```text
                        Customers
                            |
                          HTTPS
                            |
                      Load Balancer
                            |
              ---------------------------
              |                         |
         Frontend 1                Frontend 2
              |                         |
              ---------------------------
                            |
                     Backend Services
                            |
                      Oracle Database
                            |
                       Persistent Storage

                            |
                     Monitoring Stack
              Prometheus / Grafana / Loki
```

Ansible can configure different layers.

| Infrastructure | Ansible responsibility |
|---|---|
| Frontend servers | Nginx configuration and certificates |
| Backend servers | Application runtime and service configuration |
| Oracle servers | OS prerequisites and approved database operations |
| Monitoring servers | Install and configure monitoring components |
| Linux users | Create service accounts |
| Permissions | Protect configuration and application files |
| Security | Apply approved OS hardening |
| Logging | Configure log collectors and filtering |
| Networking | Configure approved host firewall settings |
| Patch management | Coordinate operating system updates |
| Incident response | Collect diagnostics and execute approved remediation |

---

## 98. Recommended Production Project Structure

```text
banking-automation/
│
├── ansible.cfg
├── requirements.yml
├── site.yml
│
├── inventories/
│   ├── development/
│   │   ├── hosts.yml
│   │   ├── group_vars/
│   │   └── host_vars/
│   │
│   ├── staging/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   │
│   └── production/
│       ├── hosts.yml
│       ├── group_vars/
│       └── host_vars/
│
├── playbooks/
│   ├── deploy.yml
│   ├── health-check.yml
│   ├── patch.yml
│   └── remediation.yml
│
├── roles/
│   ├── common/
│   ├── security/
│   ├── nginx/
│   ├── application/
│   ├── monitoring/
│   └── logging/
│
├── .github/
│   └── workflows/
│       └── validate.yml
│
├── .ansible-lint
├── .gitignore
└── README.md
```

Execute against development:

```bash
ansible-playbook \
  -i inventories/development/hosts.yml \
  site.yml
```

Execute against staging:

```bash
ansible-playbook \
  -i inventories/staging/hosts.yml \
  site.yml
```

Execute against production:

```bash
ansible-playbook \
  -i inventories/production/hosts.yml \
  site.yml
```

Production execution should normally occur through an approved automation platform or protected CI/CD workflow.

Separate environments should also have appropriately isolated credentials and access permissions.

---

## 99. Ansible Security Best Practices

| Area | Recommended practice |
|---|---|
| SSH authentication | Dedicated automation identity or short-lived SSH certificates |
| SSH host verification | Keep enabled |
| Privilege escalation | Apply least privilege |
| Secrets | Use Vault or centralized secrets manager |
| Inventory | Separate development and production |
| Dependencies | Pin tested Ansible and collection versions |
| Playbooks | Store in Git and require peer review |
| Execution | Use controlled runners or automation platforms |
| Production changes | Require approval |
| Configuration | Prefer idempotent modules |
| File permissions | Explicitly define owner, group and mode |
| Logs | Prevent secret and customer-data exposure |
| Patching | Use rolling batches and health checks |
| Third-party roles | Review source code and maintainers |
| Recovery | Maintain backups and tested rollback procedures |
| Auditing | Record automation identity, targets and results |

For banking environments, Ansible automation should be treated as privileged administrative software because it may have the ability to modify hundreds or thousands of servers.

---

## 100. Ansible vs Other Configuration Management Tools

| Feature | Ansible | Puppet | Chef | Salt |
|---|---|---|---|---|
| Typical architecture | Agentless | Agent-based | Agent-based | Agent-based or SSH |
| Configuration language | YAML | Puppet DSL | Ruby-based DSL | YAML/Jinja and Python ecosystem |
| Typical communication | SSH, WinRM, APIs | Agent-server HTTPS | Client-server HTTPS | Salt transport or SSH |
| Default execution model | Push | Pull | Pull | Push/event-driven |
| Continuous enforcement | Requires repeated execution | Commonly supported | Commonly supported | Supported |
| Initial setup | Relatively simple | More involved | More involved | Architecture-dependent |
| Cloud integration | Extensive | Supported | Supported | Supported |
| Operational orchestration | Strong | Supported | Supported | Strong |

### When should you use each?

**Ansible:** When you need straightforward agentless automation, application deployment, configuration management and operational tasks.

**Puppet:** When you need continuous configuration enforcement across a large managed fleet.

**Chef:** When you prefer code-oriented infrastructure configuration and an established Chef ecosystem.

**Salt:** When you need high-scale remote execution and event-driven infrastructure management.

**AWS Systems Manager:** When most infrastructure runs on AWS and you want native managed-node administration, patching and remote execution.

These tools overlap, and the best choice depends on the organization's infrastructure, security requirements and existing operational ecosystem.

---

# Part 20 — Ansible Command Cheat Sheet

## 101. Installation and Configuration Commands

| Command | Purpose |
|---|---|
| `ansible --version` | Display Ansible runtime information |
| `ansible-config dump` | Display configuration |
| `ansible-config dump --only-changed` | Display overridden settings |
| `ansible-doc -l` | List modules |
| `ansible-doc MODULE` | Display module documentation |
| `ansible-doc -s MODULE` | Display module parameter summary |

## 102. Inventory Commands

| Command | Purpose |
|---|---|
| `ansible-inventory --list` | Display processed inventory |
| `ansible-inventory --graph` | Display group hierarchy |
| `ansible-inventory --host web1` | Inspect host variables |
| `ansible all --list-hosts` | List targeted hosts |
| `ansible all -m ansible.builtin.ping` | Verify Ansible connectivity |

## 103. Playbook Commands

| Command | Purpose |
|---|---|
| `ansible-playbook site.yml` | Execute playbook |
| `ansible-playbook site.yml --syntax-check` | Validate syntax |
| `ansible-playbook site.yml --check` | Simulate supported operations |
| `ansible-playbook site.yml --diff` | Display supported changes |
| `ansible-playbook site.yml --limit web1` | Restrict target hosts |
| `ansible-playbook site.yml --tags deploy` | Execute tagged tasks |
| `ansible-playbook site.yml -e "env=test"` | Supply extra variable |
| `ansible-playbook site.yml -vvv` | Enable detailed debugging |
| `ansible-playbook site.yml -f 10` | Set parallel worker count |

## 104. Galaxy and Vault Commands

| Command | Purpose |
|---|---|
| `ansible-galaxy role init nginx` | Generate role structure |
| `ansible-galaxy role list` | List installed roles |
| `ansible-galaxy collection list` | List installed collections |
| `ansible-galaxy collection install amazon.aws` | Install AWS collection |
| `ansible-galaxy collection install -r requirements.yml` | Install collection dependencies |
| `ansible-vault create secrets.yml` | Create encrypted file |
| `ansible-vault edit secrets.yml` | Edit encrypted file |
| `ansible-vault encrypt secrets.yml` | Encrypt existing file |
| `ansible-vault rekey secrets.yml` | Change encryption password |
| `ansible-lint site.yml` | Analyze automation coding practices |

---

# Part 21 — Recommended Hands-on Learning Sequence

## 105. Beginner-to-Advanced Ansible Learning Path

| Level | Topic | Practical exercise |
|---|---|---|
| 1 | Architecture | Create control and managed nodes |
| 2 | SSH | Configure public-key authentication |
| 3 | Installation | Install Ansible using pipx |
| 4 | Inventory | Create host groups |
| 5 | Connectivity | Execute Ansible ping |
| 6 | Ad hoc commands | Collect Linux system information |
| 7 | Modules | Install packages and manage services |
| 8 | Permissions | Configure Linux users and directories |
| 9 | Playbooks | Deploy Nginx |
| 10 | Idempotency | Execute the same playbook repeatedly |
| 11 | Variables | Configure multiple environments |
| 12 | Facts | Collect operating system information |
| 13 | Conditions | Install packages based on distribution |
| 14 | Loops | Create multiple users and directories |
| 15 | Templates | Generate dynamic configuration |
| 16 | Handlers | Reload services only after changes |
| 17 | Roles | Create reusable Nginx automation |
| 18 | Collections | Install AWS and Docker modules |
| 19 | Vault | Encrypt application credentials |
| 20 | Error handling | Implement block, rescue and always |
| 21 | Rolling deployment | Configure servers in batches |
| 22 | Dynamic inventory | Discover EC2 instances |
| 23 | Terraform integration | Provision and configure EC2 |
| 24 | Docker integration | Deploy containers |
| 25 | Kubernetes integration | Configure cluster prerequisites |
| 26 | CI/CD | Validate playbooks using GitHub Actions |
| 27 | SRE automation | Health checks and remediation |
| 28 | Enterprise automation | Understand AWX and Automation Platform |
| 29 | Event-driven automation | Trigger approved incident workflows |
| 30 | Production architecture | Build reusable multi-environment automation |

---

# Part 22 — Official Learning Resources

| Resource | Reference |
|---|---|
| Ansible documentation | [Ansible Documentation](https://docs.ansible.com/ansible/latest/?utm_source=chatgpt.com) |
| Installation guide | [Installing Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html?utm_source=chatgpt.com) |
| Inventory guide | [Building an Inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html?utm_source=chatgpt.com) |
| Playbook guide | [Ansible Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html?utm_source=chatgpt.com) |
| Built-in modules | [Ansible Built-in Collection](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/index.html?utm_source=chatgpt.com) |
| Collections and roles | [Ansible Galaxy](https://galaxy.ansible.com/?utm_source=chatgpt.com) |
| Ansible Vault | [Vault Guide](https://docs.ansible.com/ansible/latest/vault_guide/index.html?utm_source=chatgpt.com) |
| Ansible Lint | [Ansible Lint Documentation](https://ansible.readthedocs.io/projects/lint/?utm_source=chatgpt.com) |
| AWS collection | [Amazon AWS Collection](https://docs.ansible.com/ansible/latest/collections/amazon/aws/index.html?utm_source=chatgpt.com) |
| Docker collection | [Community Docker Collection](https://docs.ansible.com/ansible/latest/collections/community/docker/index.html?utm_source=chatgpt.com) |
| Kubernetes collection | [Kubernetes Core Collection](https://docs.ansible.com/ansible/latest/collections/kubernetes/core/index.html?utm_source=chatgpt.com) |
| AWX | [AWX Project](https://github.com/ansible/awx?utm_source=chatgpt.com) |
| Execution environments | [Ansible Builder](https://ansible.readthedocs.io/projects/builder/?utm_source=chatgpt.com) |
| Kubernetes cluster automation | [Kubespray](https://github.com/kubernetes-sigs/kubespray?utm_source=chatgpt.com) |
| Role testing | [Molecule](https://ansible.readthedocs.io/projects/molecule/?utm_source=chatgpt.com) |

---

# Part 23 — Final Understanding of the Complete DevOps Ecosystem

Now that we have discussed Linux, Shell Scripting, Oracle SQL, Git, GitHub Actions, Docker, Kubernetes, Terraform and Ansible, we can understand how these technologies work together.

```text
                     Developer
                         |
                         v
                        Git
                         |
                         v
                       GitHub
                         |
                         v
                   GitHub Actions
                         |
             -------------------------
             |                       |
             v                       v
         Terraform               Build Application
             |                       |
             v                       v
       AWS Infrastructure       Docker Image
             |                       |
             v                       v
          Ansible              Container Registry
             |                       |
             v                       |
       Configure Linux               |
             |                       |
             v                       |
      Kubernetes Cluster <-----------
             |
             v
      Deploy Application
             |
             v
       Oracle Database
             |
             v
    Prometheus / Grafana / Loki
             |
             v
       SRE Operations
             |
             v
     Ansible Remediation
```

| Technology | Primary responsibility | Real-world example |
|---|---|---|
| Linux | Operating system | Run application servers |
| Shell scripting | Command automation | Generate server health reports |
| Oracle SQL | Database and data management | Store banking transactions |
| Git | Version control | Track application and infrastructure changes |
| GitHub | Repository collaboration | Review code through pull requests |
| GitHub Actions | CI/CD automation | Build, test and deploy |
| Docker | Application packaging | Package a Python application |
| Kubernetes | Container orchestration | Manage application replicas |
| Terraform | Infrastructure provisioning | Create EC2 instances and VPCs |
| Ansible | Configuration and operational automation | Configure EC2 instances |
| Prometheus | Metrics collection and querying | Monitor CPU and application latency |
| Grafana | Visualization | Display operational dashboards |
| Loki | Log aggregation | Query sanitized application logs |
| Alertmanager | Alert routing | Notify operations teams |
| Argo CD | GitOps application delivery | Synchronize Kubernetes applications |
| Vault | Secrets management | Protect application credentials |

## The most important distinction

```text
Terraform creates and manages the infrastructure.

Ansible configures the infrastructure.

Docker packages the application.

Kubernetes manages the application containers.

Git tracks changes.

GitHub Actions automates delivery.

Prometheus monitors operational metrics.

Grafana visualizes operational information.

Ansible can help remediate operational problems.
```

Ansible acts as a bridge between infrastructure provisioning, operating system administration, application configuration and SRE operational automation.

**Lab assumptions and limitations:** I have used Ubuntu 24.04, AWS `us-east-1`, `t3.micro` and `t3.medium` instances, SSH-based Linux management, fully qualified module names and modern Ansible coding conventions. IP addresses, application names and credentials are illustrative. The examples have not been executed against your EC2 instances, and the exact latest Ansible, collection and GitHub Actions release versions have not been independently verified. AWS dynamic inventory and cloud operations remain subject to your restricted IAM permissions.
