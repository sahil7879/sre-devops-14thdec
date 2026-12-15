# Docker — Complete Guide from Fundamentals to Production for DevOps and SRE

Docker is a containerization platform that allows you to package an application, its dependencies, libraries and runtime into a portable unit called a **container image**, and execute that image as a **container**.

However, to understand Docker properly, we need to go beyond commands such as `docker run`, `docker build` and `docker ps`.

We need to understand how Docker interacts with Linux, how containers use the kernel, how processes are isolated, how networking and storage work, how applications communicate with databases, and how Docker integrates with CI/CD and Kubernetes.

Throughout this guide, we will use Ubuntu 24.04, AWS EC2, a Python banking application and Oracle Database as practical examples.

---

# Part 1 — Why Do We Need Docker?

## 1. Traditional application deployment

Suppose we have developed a banking application that requires the following:

| Component | Requirement |
|---|---|
| Operating system | Ubuntu |
| Programming language | Python 3.12 |
| Application framework | Flask |
| Application server | Gunicorn |
| Database | Oracle Database |
| Database driver | python-oracledb |
| Application port | 5000 |
| System libraries | Application-specific libraries |

Traditionally, a DevOps engineer prepares a server and installs these dependencies manually.

```text
AWS EC2 Instance
│
├── Ubuntu Operating System
├── Python
├── Python Libraries
├── Flask
├── Gunicorn
├── Oracle Database Driver
├── Application Code
└── Application Configuration
```

The application works successfully on this server.

Now suppose we need to deploy another application that requires Python 3.10 and different library versions.

```text
Same EC2 Instance
│
├── Banking Application
│   ├── Python 3.12
│   └── Library Version A
│
└── Insurance Application
    ├── Python 3.10
    └── Library Version B
```

Managing multiple runtime versions and dependencies becomes increasingly complicated.

Python virtual environments can solve some dependency conflicts, but they do not provide complete operating-system-level process, filesystem and network isolation.

---

## 2. Problems with traditional deployment

| Problem | Real-world impact |
|---|---|
| Dependency conflicts | Applications require incompatible libraries |
| Environment differences | Application works on development but fails in production |
| Manual configuration | Every server must be configured |
| Slow deployment | Installing dependencies takes time |
| Difficult scaling | New servers need application setup |
| Configuration drift | Servers become different over time |
| Difficult rollback | Previous application dependencies may be unavailable |
| Limited isolation | Applications share the host environment |
| Inconsistent testing | Testing environment differs from production |

Docker addresses many of these problems by packaging the application and its runtime together.

---

## 3. How Docker solves these problems

```text
AWS EC2 Instance
│
├── Ubuntu Operating System
├── Linux Kernel
├── Docker Engine
│
├── Container A
│   ├── Python 3.12
│   ├── Flask
│   ├── Libraries
│   └── Banking Application
│
├── Container B
│   ├── Python 3.10
│   ├── Libraries
│   └── Insurance Application
│
└── Container C
    ├── Java
    ├── Spring Boot
    └── Payment Application
```

Each container can have its own application dependencies, filesystem view, process namespace, network configuration and environment variables.

All these Linux containers share the host Linux kernel.

This is one of the fundamental differences between containers and virtual machines.

---

# Part 2 — Understanding Virtual Machines and Containers

## 4. Virtual machine architecture

```text
Physical Server
        │
        ▼
    Hypervisor
        │
 ┌──────┴─────────┐
 ▼                ▼
Virtual Machine 1  Virtual Machine 2
│                  │
├── Guest OS       ├── Guest OS
├── Guest Kernel   ├── Guest Kernel
├── Libraries      ├── Libraries
└── Application    └── Application
```

Each virtual machine has its own guest operating system and kernel.

Examples of virtualization technologies include KVM, VMware ESXi, Hyper-V and AWS Nitro-based virtualization.

---

## 5. Container architecture

```text
Physical Server / Virtual Machine
               │
               ▼
       Host Operating System
               │
               ▼
          Linux Kernel
               │
               ▼
       Container Runtime
               │
     ┌─────────┼─────────┐
     ▼         ▼         ▼
 Container A Container B Container C
     │         │         │
 Application Application Application
 Libraries   Libraries   Libraries
```

Containers do not normally boot separate kernels.

They are isolated processes running on the host operating system.

---

## 6. Virtual machines vs containers

| Feature | Virtual machine | Container |
|---|---|---|
| Kernel | Separate guest kernel | Shared host kernel |
| Operating system | Complete guest OS | Packaged userspace |
| Startup time | Usually seconds to minutes | Often milliseconds to seconds |
| Size | Commonly several GB | Commonly MB to GB |
| Resource overhead | Higher | Generally lower |
| Isolation | Hardware virtualization boundary | OS-level isolation |
| Portability | VM images | Container images |
| Scaling | Generally slower | Generally faster |
| Resource density | Lower | Generally higher |
| Different OS kernels | Supported | Requires compatible host kernel |
| Typical use | Infrastructure isolation | Application packaging and execution |

Containers are not universally better than virtual machines.

In production, both are frequently used together.

```text
AWS Physical Infrastructure
           │
           ▼
      EC2 Virtual Machine
           │
           ▼
        Linux Kernel
           │
           ▼
     Docker / containerd
           │
           ▼
     Application Containers
```

---

## 7. Does a Docker container contain an operating system?

Consider:

```bash
docker run -it ubuntu:24.04 bash
```

You can execute:

```bash
cat /etc/os-release
```

You will see Ubuntu operating system information.

However, this does not mean that Docker has booted another complete Ubuntu virtual machine.

The Ubuntu image contains userspace components such as:

- Bash and system utilities.
- Shared libraries.
- Package manager.
- Configuration files.
- Filesystem directories.

It does not normally contain a running independent Linux kernel.

You can verify this later using `uname -r` inside and outside a container.

---

# Part 3 — Understanding the Linux Kernel

## 8. What is a kernel?

The kernel is the core component of an operating system.

It acts as an interface between applications and hardware.

```text
Applications
     │
     ▼
System Calls
     │
     ▼
Linux Kernel
     │
     ├── Process Management
     ├── Memory Management
     ├── Networking
     ├── Filesystem Management
     ├── Device Drivers
     ├── Security
     └── Resource Scheduling
              │
              ▼
           Hardware
```

Docker relies heavily on Linux kernel capabilities.

Docker itself does not implement all container isolation from scratch.

---

## 9. Kernel components used by Docker

| Kernel feature | Responsibility |
|---|---|
| Namespaces | Isolate system resources |
| Control groups (cgroups) | Control and account for resource usage |
| OverlayFS | Provide layered filesystem functionality |
| Linux capabilities | Divide traditional root privileges |
| Seccomp | Restrict system calls |
| AppArmor | Apply mandatory access control policies |
| SELinux | Apply security policies on supported distributions |
| Netfilter | Implement packet filtering and network translation |
| Virtual Ethernet | Connect container network namespaces |
| Linux bridge | Connect virtual network interfaces |
| Mount propagation | Control visibility of filesystem mounts |

The three most important concepts for beginners are:

**Namespaces provide isolation, cgroups provide resource control, and layered filesystems provide efficient image and container storage.**

---

# Part 4 — Linux Namespaces

## 10. What is a namespace?

A namespace provides a process with an isolated view of a system resource.

Suppose the host contains 150 running processes.

A container may see only three processes because it has a separate PID namespace.

```text
Host Linux
│
├── Process 1
├── Process 250
├── Process 251
├── Process 252
│
└── Container
    │
    ├── PID 1
    ├── PID 2
    └── PID 3
```

The container processes still exist on the host, but their identifiers and visibility can differ inside the container.

---

## 11. Types of Linux namespaces

| Namespace | Isolates | Example |
|---|---|---|
| PID | Process IDs | Container has its own PID 1 |
| NET | Network resources | Container has its own interfaces and IP |
| MNT | Filesystem mounts | Container has its own filesystem view |
| UTS | Hostname and domain name | Container has its own hostname |
| IPC | Inter-process communication | Isolated shared memory resources |
| USER | User and group ID mappings | Container UID mapped to another host UID |
| CGROUP | Cgroup hierarchy visibility | Isolated resource hierarchy view |
| TIME | Certain system clock offsets | Different monotonic clock offsets |

Linux supports these namespace types, but Docker does not necessarily create a separate namespace of every type for every container. The configuration determines which namespaces are shared or isolated.

---

## 12. PID namespace

The PID namespace isolates process identifiers.

Inside a container:

```text
PID    COMMAND
1      nginx
25     nginx worker
26     nginx worker
```

On the host:

```text
PID      COMMAND
18452    nginx
18478    nginx worker
18479    nginx worker
```

These can represent the same processes with different PID mappings.

The host can generally see the container processes.

The container normally cannot see unrelated host processes.

---

## 13. Network namespace

Each container normally has its own network namespace.

```text
Host Network Namespace
├── eth0
├── lo
└── docker0

Container A Network Namespace
├── eth0
└── lo

Container B Network Namespace
├── eth0
└── lo
```

Each network namespace can have its own:

| Resource | Purpose |
|---|---|
| IP addresses | Network identity |
| Network interfaces | Send and receive packets |
| Routing table | Select network paths |
| Socket ports | Application communication |
| Firewall configuration | Packet filtering |

This is why multiple containers can listen on port 80 simultaneously.

They have separate network namespaces.

---

## 14. Mount namespace

A mount namespace isolates filesystem mount points.

```text
Host Filesystem
├── /home
├── /etc
├── /var
└── /opt

Container Filesystem
├── /app
├── /etc
├── /usr
└── /tmp
```

The container's `/etc` directory is not necessarily the host's `/etc` directory.

Docker can selectively expose host directories through bind mounts.

---

## 15. UTS namespace

The UTS namespace allows a container to have a separate hostname.

```bash
docker run --rm --hostname banking-server ubuntu:24.04 hostname
```

Expected output:

```text
banking-server
```

The host machine's hostname remains unchanged.

---

## 16. USER namespace

Linux identifies users through numeric user IDs and group IDs.

```text
root   → UID 0
ubuntu → UID 1000
```

User namespaces allow user IDs inside a container to be mapped to different IDs outside the container.

For example:

```text
Container UID 0
       │
       ▼
Host UID 100000
```

This reduces the privileges associated with container root when properly configured.

However, standard rootful Docker does not automatically remap container root to an unprivileged host user in every installation.

Rootless Docker and user namespace remapping are important security options.

---

# Part 5 — Control Groups (cgroups)

## 17. What are cgroups?

Control groups are a Linux kernel mechanism for organizing processes and controlling or accounting for their resource usage.

Namespaces determine what a process can see.

Cgroups determine how much of certain resources a process can consume.

```text
EC2 Instance
├── 2 vCPU
└── 4 GiB RAM

Container A
├── CPU limit: 0.5 CPU
└── Memory limit: 512 MiB

Container B
├── CPU limit: 1 CPU
└── Memory limit: 1 GiB

Container C
└── Other available resources
```

---

## 18. Resources controlled by cgroups

| Resource | Responsibility |
|---|---|
| CPU | CPU scheduling and consumption |
| Memory | Memory accounting and limits |
| I/O | Storage I/O control |
| PIDs | Number of processes |
| CPU sets | Allowed CPU cores |
| Huge pages | Huge-page memory accounting and limits |

Modern Ubuntu systems generally use cgroups v2.

Verify using:

```bash
stat -fc %T /sys/fs/cgroup
```

Typical output:

```text
cgroup2fs
```

| Flag | Meaning |
|---|---|
| `-f` | Display filesystem information |
| `-c` | Use the specified output format |
| `%T` | Display filesystem type |

You can also inspect:

```bash
ls /sys/fs/cgroup
```

And:

```bash
cat /proc/self/cgroup
```

---

## 19. Why resource limits matter

Suppose your banking application contains a memory leak.

Without resource limits:

```text
Banking Container
       │
       ▼
Consumes increasing memory
       │
       ▼
Host memory exhausted
       │
       ▼
Other applications affected
```

With an appropriate memory limit:

```text
Banking Container
       │
       ▼
Reaches memory limit
       │
       ▼
Memory allocation failure / OOM handling
       │
       ▼
Impact is more contained
```

Resource limits help protect other workloads, although they do not eliminate every possible resource contention issue.

---

# Part 6 — Docker Architecture

## 20. Docker architecture in detail

```text
User / DevOps Engineer
          │
          ▼
      Docker CLI
          │
          │ Docker Engine API
          ▼
     Docker Daemon
        dockerd
          │
          ├── Images
          ├── Networks
          ├── Volumes
          ├── BuildKit
          │
          ▼
       containerd
          │
          ▼
   containerd-shim
          │
          ▼
         runc
          │
          ▼
      Linux Kernel
          │
          ├── Namespaces
          ├── Cgroups
          ├── Filesystems
          └── Container Processes
```

### Major components

| Component | Responsibility |
|---|---|
| Docker CLI | Accepts user commands |
| Docker Engine API | Communication interface |
| Docker daemon (`dockerd`) | Manages Docker resources |
| BuildKit | Builds container images |
| containerd | Manages container lifecycle and related resources |
| containerd-shim | Supports running container processes independently of runtime invocation |
| runc | Creates OCI-compatible containers |
| Linux kernel | Provides isolation and resource management |
| Registry | Stores and distributes container images |

---

## 21. Docker CLI

The Docker CLI is the client application.

Examples:

```bash
docker ps
docker images
docker run nginx
docker stop web
```

The CLI sends requests to the Docker Engine API.

The CLI itself does not directly create Linux namespaces and containers.

---

## 22. Docker daemon

The Docker daemon is commonly named:

```text
dockerd
```

It manages Docker objects, including containers, images, volumes and networks.

Check the service:

```bash
sudo systemctl status docker
```

Inspect the process:

```bash
ps -ef | grep '[d]ockerd'
```

View logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

| Flag | Purpose |
|---|---|
| `-u docker` | Select Docker systemd service |
| `-n 100` | Display the latest 100 log entries |
| `--no-pager` | Print directly to the terminal |

---

## 23. Docker socket

By default, a typical rootful Docker installation on Linux exposes its local API through a Unix domain socket:

```text
/var/run/docker.sock
```

Architecture:

```text
Docker CLI
     │
     ▼
/var/run/docker.sock
     │
     ▼
Docker Daemon
```

Inspect it:

```bash
ls -l /var/run/docker.sock
```

Example:

```text
srw-rw---- 1 root docker ... /var/run/docker.sock
```

The initial `s` indicates a socket.

You can communicate directly with the Docker API:

```bash
sudo curl \
  --unix-socket /var/run/docker.sock \
  http://localhost/_ping
```

Expected output:

```text
OK
```

The `localhost` URL here is used for the HTTP request format. Communication actually takes place through the Unix socket.

### Security importance

Access to a standard rootful Docker socket effectively provides root-equivalent control over the host.

A user with Docker access can potentially create containers with powerful privileges or mount sensitive host directories.

Do not expose the Docker socket to untrusted users or applications.

---

## 24. What is containerd?

containerd is a container runtime service responsible for container lifecycle operations and related image and snapshot management.

Docker Engine uses containerd as part of its runtime architecture.

Kubernetes can also use containerd directly through its Container Runtime Interface (CRI).

```text
Docker Architecture

Docker CLI
    │
 dockerd
    │
 containerd
    │
 OCI Runtime
```

```text
Kubernetes Architecture

kubectl
    │
API Server
    │
 kubelet
    │
   CRI
    │
 containerd
    │
 OCI Runtime
```

This is why Kubernetes does not require Docker Engine to be installed on every worker node.

---

## 25. What is runc?

runc is a low-level container runtime implementing the OCI Runtime Specification.

It interacts with Linux kernel capabilities to create and start container processes.

```text
containerd
     │
     ▼
    runc
     │
     ├── Configure namespaces
     ├── Configure cgroups
     ├── Configure filesystem
     ├── Configure capabilities
     └── Start application process
```

runc does not normally remain running as a long-lived process for the entire container lifetime.

The shim supports the running container after the initial runtime operation.

---

## 26. Docker vs containerd vs runc

| Feature | Docker Engine | containerd | runc |
|---|---|---|---|
| Abstraction level | High | Intermediate | Low |
| User-friendly CLI | Yes | Limited administrative CLI | Low-level CLI |
| Image building | Yes, through BuildKit | Not its primary responsibility | No |
| Container lifecycle | Yes | Yes | Low-level operations |
| Networking management | Yes | Depends on integration | Not a complete network manager |
| Kubernetes CRI | Requires adapter for Docker Engine | Supported through CRI plugin | No |
| Direct kernel interaction | Through runtime components | Through OCI runtime | Yes |

Related tools:

| Tool | Purpose |
|---|---|
| `docker` | Docker Engine CLI |
| `ctr` | Low-level containerd administration and debugging |
| `nerdctl` | Docker-like CLI for containerd |
| `crictl` | Debugging CRI-compatible runtimes |
| `runc` | Low-level OCI container execution |

---

# Part 7 — Installing Docker on Ubuntu

## 27. Training environment

For Docker labs on AWS EC2:

| Configuration | Recommendation |
|---|---|
| Region | `us-east-1` |
| OS | Ubuntu 24.04 |
| Instance type | `t3.medium` |
| CPU | 2 vCPU |
| RAM | 4 GiB |
| Storage | 25–30 GiB |
| SSH | Restricted to authorized source IP |
| Internet access | Required for downloading packages and images |

A `t3.micro` can run basic Docker exercises, but `t3.medium` is more suitable for builds and multiple containers.

Oracle Database containers may require additional memory, particularly when running alongside other services.

---

## 28. Install Docker Engine

Install Docker using its official APT repository.

### Step 1: Update package information

```bash
sudo apt update
```

### Step 2: Install prerequisites

```bash
sudo apt install -y ca-certificates curl
```

### Step 3: Create the keyring directory

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

### Step 4: Download Docker's signing key

```bash
sudo curl -fsSL \
  https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
```

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Step 5: Configure the Docker repository

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

### Step 6: Install Docker packages

```bash
sudo apt update
```

```bash
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

### Understanding the packages

| Package | Purpose |
|---|---|
| `docker-ce` | Docker Engine |
| `docker-ce-cli` | Docker command-line client |
| `containerd.io` | Container runtime components |
| `docker-buildx-plugin` | Advanced image-building functionality |
| `docker-compose-plugin` | Multi-container application management |

### Understanding the command flags

| Flag | Purpose |
|---|---|
| `apt install -y` | Automatically confirm package installation |
| `install -d` | Create directory |
| `install -m 0755` | Set directory permissions |
| `curl -f` | Fail on HTTP errors |
| `curl -s` | Silent mode |
| `curl -S` | Show errors despite silent mode |
| `curl -L` | Follow redirects |
| `curl -o` | Write output to specified file |
| `chmod a+r` | Grant read permission to all user classes |
| `dpkg --print-architecture` | Display package architecture |

These installation steps assume a fresh Ubuntu machine without conflicting Docker packages.

Do not blindly replace containerd packages on an existing kubeadm worker node.

---

## 29. Start and verify Docker

```bash
sudo systemctl enable --now docker
```

```bash
sudo systemctl status docker
```

```bash
sudo docker version
```

```bash
sudo docker info
```

```bash
sudo docker compose version
```

| Command | Purpose |
|---|---|
| `systemctl enable` | Configure service startup at boot |
| `--now` | Start the service immediately |
| `docker version` | Display client and server version information |
| `docker info` | Display Docker configuration and runtime information |
| `docker compose version` | Display Compose plugin version |

---

## 30. Execute Docker without sudo

For a disposable training server:

```bash
sudo usermod -aG docker "$USER"
```

Apply group membership in a new login session or execute:

```bash
newgrp docker
```

Verify:

```bash
id
```

```bash
docker ps
```

| Flag | Purpose |
|---|---|
| `usermod -a` | Append rather than replace group membership |
| `usermod -G` | Specify supplementary groups |
| `$USER` | Current username |
| `newgrp` | Start a shell with updated group context |

**Security warning:** Membership in the `docker` group grants root-equivalent access in standard rootful Docker installations. For restricted production users, consider rootless Docker or a controlled automation interface.

---

# Part 8 — Docker Images

## 31. What is a Docker image?

A Docker image is a packaged, read-only application template.

It contains filesystem layers and metadata required to create containers.

```text
Banking Application Image
│
├── Base Userspace
├── Python Runtime
├── Application Dependencies
├── Application Code
├── Environment Defaults
└── Startup Configuration
```

An image is not a running application.

A container is an execution instance created from an image.

---

## 32. Image vs container

| Image | Container |
|---|---|
| Application template | Execution instance |
| Read-only image layers | Adds writable container storage |
| Does not execute by itself | Can run processes |
| Can create multiple containers | Created from an image |
| Stored locally or in registry | Managed by runtime |
| Comparable to application package | Comparable to running application instance |

```text
             Nginx Image
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
   Container 1 Container 2 Container 3
```

You do not need to download the same image separately for each container on the same host.

---

## 33. Docker registries

A registry stores and distributes container images.

```text
Developer / CI Pipeline
          │
          │ docker push
          ▼
   Container Registry
          │
          │ docker pull
          ▼
     Docker Server
```

Examples:

| Registry | Typical use |
|---|---|
| Docker Hub | Public and private images |
| Amazon ECR | AWS workloads |
| GitHub Container Registry | GitHub-based CI/CD |
| Azure Container Registry | Azure workloads |
| Google Artifact Registry | Google Cloud workloads |
| Harbor | Self-managed enterprise registry |
| Quay | Enterprise and cloud-native images |

A registry is not responsible for running the application. It stores and distributes its image.

---

## 34. Understanding image names

```text
docker.io/library/nginx:alpine
    │       │       │      │
    │       │       │      └── Tag
    │       │       └───────── Repository
    │       └──────────────── Namespace
    └──────────────────────── Registry
```

Examples:

```bash
docker pull nginx
```

```bash
docker pull nginx:alpine
```

```bash
docker pull ubuntu:24.04
```

```bash
docker pull python:3.12-slim
```

When no tag is specified, Docker normally uses the `latest` tag.

---

## 35. Image tags vs digests

A tag is a human-readable reference.

```text
banking-app:v1.0
banking-app:v2.0
banking-app:latest
```

A digest is a content-based identifier.

```text
banking-app@sha256:...
```

| Feature | Tag | Digest |
|---|---|---|
| Human-readable | Yes | Less readable |
| Can reference different content over time | Yes | No |
| Reproducible deployments | Not guaranteed | Stronger |
| Common use | Development and release naming | Immutable production references |

The `latest` tag does not guarantee that an image is the newest version. It is simply a conventional tag name.

For production, use versioned tags and preferably verified digests.

---

## 36. Docker image commands

```bash
docker pull nginx:alpine
```

```bash
docker image ls
```

```bash
docker image inspect nginx:alpine
```

```bash
docker image history nginx:alpine
```

```bash
docker image rm nginx:alpine
```

| Command | Purpose |
|---|---|
| `docker pull` | Download image |
| `docker image ls` | List local images |
| `docker image inspect` | Display detailed image metadata |
| `docker image history` | Display image build history |
| `docker image rm` | Remove local image reference |

Shorter equivalent commands include:

```bash
docker images
docker rmi nginx:alpine
```

---

# Part 9 — Image Layers and Docker Storage Internals

## 37. What are image layers?

Docker images consist of reusable filesystem layers.

Consider:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y python3

COPY app.py /app/app.py
```

Conceptually:

```text
Layer 3: Application Code
─────────────────────────
Layer 2: Python Installation
─────────────────────────
Layer 1: Ubuntu Base Filesystem
```

Filesystem-changing build instructions generally create layers. Other instructions may update image metadata without creating a filesystem layer.

---

## 38. Why layers are useful

Suppose two images use the same Python base image.

```text
Banking Image             Insurance Image
─────────────             ───────────────
Banking Code              Insurance Code
─────────────             ───────────────
Banking Libraries         Insurance Libraries
─────────────             ───────────────
           Shared Python Layers
           Shared Base Layers
```

Docker can reuse common image layers.

Benefits include reduced storage usage, faster downloads and improved build performance.

---

## 39. What is OverlayFS?

OverlayFS is a Linux filesystem mechanism that combines multiple directory layers into a unified filesystem view.

```text
Read-only Image Layers
        │
        ▼
      lowerdir

Writable Container Layer
        │
        ▼
      upperdir

Combined Filesystem View
        │
        ▼
       merged
```

A container sees the merged filesystem rather than manually accessing each layer.

Depending on the Docker Engine version and configuration, Docker may use a classic `overlay2` storage driver or a containerd image store with an OverlayFS snapshotter.

---

## 40. Copy-on-write

Suppose an image contains:

```text
/etc/application.conf
```

When a container modifies the file, the underlying image layer is not modified.

Conceptually:

```text
Original Image File
        │
        │ First modification
        ▼
Copied into Writable Layer
        │
        ▼
Container modifies its own copy
```

This is called copy-on-write.

Two containers created from the same image can modify their respective writable layers independently.

---

## 41. Practical Lab — Verify container filesystem isolation

Create the first container:

```bash
docker run -dit --name storage-demo-a ubuntu:24.04 bash
```

Create the second container:

```bash
docker run -dit --name storage-demo-b ubuntu:24.04 bash
```

Create a file inside the first container:

```bash
docker exec storage-demo-a \
  bash -c 'echo "Banking Data" > /demo.txt'
```

Verify:

```bash
docker exec storage-demo-a cat /demo.txt
```

Now check the second container:

```bash
docker exec storage-demo-b ls /demo.txt
```

Expected result:

```text
ls: cannot access '/demo.txt': No such file or directory
```

Both containers use the same image but have independent writable filesystem layers.

Cleanup:

```bash
docker rm -f storage-demo-a storage-demo-b
```

---

# Part 10 — Understanding Containers

## 42. Your first Docker container

```bash
docker run hello-world
```

Docker performs the following operations:

```text
Docker CLI receives command
           │
           ▼
Checks local image store
           │
           ▼
Image unavailable?
           │
           ▼
Downloads image from registry
           │
           ▼
Creates container
           │
           ▼
Configures filesystem and namespaces
           │
           ▼
Starts application process
           │
           ▼
Application prints message
           │
           ▼
Application exits
           │
           ▼
Container stops
```

---

## 43. What happens when you run `docker run`?

Consider:

```bash
docker run -d --name web -p 8080:80 nginx:alpine
```

| Component | Meaning |
|---|---|
| `docker run` | Create and start a container |
| `-d` | Run in detached mode |
| `--name web` | Assign container name |
| `-p 8080:80` | Publish container port 80 on host port 8080 |
| `nginx:alpine` | Image used to create the container |

Conceptually:

```text
docker run = docker create + docker start
```

Additional operations, such as image pulling and network setup, may also take place.

---

## 44. Container lifecycle

```text
Image
  │
  │ docker create
  ▼
Created
  │
  │ docker start
  ▼
Running ◄────────── Unpaused
  │                     ▲
  ├── docker pause ──► Paused
  │
  ├── Process exits
  │
  └── docker stop
          │
          ▼
        Exited
          │
          ├── docker start → Running
          │
          └── docker rm → Removed
```

### Container lifecycle commands

| Command | Purpose |
|---|---|
| `docker create` | Create without starting |
| `docker start` | Start an existing container |
| `docker run` | Create and start |
| `docker stop` | Request graceful termination |
| `docker kill` | Send a signal, SIGKILL by default |
| `docker restart` | Stop and restart |
| `docker pause` | Suspend container processes |
| `docker unpause` | Resume container processes |
| `docker rm` | Remove container |
| `docker wait` | Wait for container termination and return exit code |

---

## 45. Practical Lab — Container lifecycle

Create:

```bash
docker create --name lifecycle-demo nginx:alpine
```

Check:

```bash
docker ps -a
```

Start:

```bash
docker start lifecycle-demo
```

Check running containers:

```bash
docker ps
```

Pause:

```bash
docker pause lifecycle-demo
```

Resume:

```bash
docker unpause lifecycle-demo
```

Stop:

```bash
docker stop lifecycle-demo
```

Remove:

```bash
docker rm lifecycle-demo
```

This exercise demonstrates the difference between creating, starting, stopping and deleting a container.

---

## 46. Foreground vs background containers

Foreground:

```bash
docker run nginx:alpine
```

The terminal attaches to the container's output.

Background:

```bash
docker run -d --name background-web nginx:alpine
```

The terminal returns immediately.

Inspect logs:

```bash
docker logs background-web
```

Follow logs:

```bash
docker logs -f background-web
```

`-f` means follow, similar to Linux `tail -f`.

Cleanup:

```bash
docker rm -f background-web
```

---

## 47. Interactive containers

```bash
docker run -it --rm ubuntu:24.04 bash
```

| Flag | Purpose |
|---|---|
| `-i` | Keep standard input open |
| `-t` | Allocate a pseudo-terminal |
| `--rm` | Automatically remove the container when it exits |
| `bash` | Override the image's default command |

Inside the container:

```bash
whoami
hostname
pwd
ls /
cat /etc/os-release
```

Exit:

```bash
exit
```

The container is removed because `--rm` was specified.

---

## 48. `docker exec` vs `docker attach`

### Docker exec

```bash
docker exec -it web sh
```

Starts a new shell process inside an already running container.

### Docker attach

```bash
docker attach web
```

Attaches to the standard streams of the existing main container process.

| Feature | `docker exec` | `docker attach` |
|---|---|---|
| Creates new process | Yes | No |
| Access interactive shell | If available | Depends on main process |
| Troubleshooting | Commonly used | Less commonly used |
| Risk of interrupting main process | Lower | Higher |

Use `Ctrl+P`, followed by `Ctrl+Q`, to detach from an attached interactive container without intentionally stopping it.

---

# Part 11 — Container Processes and PID 1

## 49. Why does a container stop automatically?

A container's lifetime is tied to its main process.

```text
Container
│
└── Main Process (PID 1)
```

If PID 1 exits, the container stops.

Example:

```bash
docker run --name process-demo ubuntu:24.04 echo "Hello"
```

The `echo` command completes immediately.

Therefore, the container stops.

Verify:

```bash
docker ps -a
```

---

## 50. Containers are not complete servers

A traditional VM normally runs many system services.

```text
Virtual Machine
├── systemd
├── SSH
├── Cron
├── Logging Services
├── Networking Services
└── Application
```

A typical application container runs a main application process and any processes it needs.

```text
Nginx Container
├── Nginx Master Process
└── Nginx Worker Processes
```

You generally do not need to install SSH or systemd inside an application container.

Use `docker exec` for authorized troubleshooting.

---

## 51. Practical Lab — Compare host and container processes

Start:

```bash
docker run -dit --name pid-demo ubuntu:24.04 bash
```

Inspect the host PID:

```bash
docker inspect \
  --format '{{.State.Pid}}' \
  pid-demo
```

Save it:

```bash
PID=$(docker inspect --format '{{.State.Pid}}' pid-demo)
```

Inspect the process on the host:

```bash
ps -p "$PID" -o pid,ppid,user,comm
```

Inspect the process inside the container:

```bash
docker exec pid-demo bash -c 'echo "Shell PID: $$"'
```

Inspect the container's PID 1:

```bash
docker exec pid-demo cat /proc/1/comm
```

Compare namespaces:

```bash
sudo ls -l /proc/1/ns
```

```bash
sudo ls -l "/proc/$PID/ns"
```

Inspect the container's cgroup:

```bash
sudo cat "/proc/$PID/cgroup"
```

### Command explanation

| Command | Purpose |
|---|---|
| `docker inspect --format` | Extract specific metadata using a Go template |
| `ps -p` | Select a specific process ID |
| `ps -o` | Select output columns |
| `/proc/PID/ns` | Namespace references for a process |
| `/proc/PID/cgroup` | Cgroup membership information |
| `$$` | Current shell PID |

Cleanup:

```bash
docker rm -f pid-demo
```

---

# Part 12 — Docker Networking in Detail

## 52. Why do containers need networking?

Suppose we have a banking application and an Oracle database.

```text
Customer
    │
    ▼
Banking Application Container
    │
    ▼
Oracle Database Container
```

The application must establish a TCP connection to the database.

Docker networking provides the mechanisms through which containers communicate with each other, the host and external systems.

---

## 53. Docker network architecture

A typical bridge-network configuration looks like this:

```text
                 Internet
                    │
                    ▼
             EC2 Network Interface
                  ens5
                    │
              Linux Networking
                    │
          Routing / NAT / Firewall
                    │
                 docker0
               Linux Bridge
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
        veth A              veth B
          │                   │
          ▼                   ▼
   Container A          Container B
   eth0                 eth0
   172.17.0.2           172.17.0.3
```

The IP addresses and interface names are illustrative. Docker allocates actual values according to network configuration.

---

## 54. What is a Linux bridge?

A Linux bridge acts like a virtual Layer 2 network switch.

It connects virtual network interfaces and forwards Ethernet frames.

```text
Container A ──┐
              │
Container B ──┼── Linux Bridge
              │
Container C ──┘
```

Docker commonly creates a default bridge interface named:

```text
docker0
```

User-defined bridge networks normally receive their own bridge interfaces.

Inspect:

```bash
ip link show
```

```bash
ip address show docker0
```

```bash
ip route
```

---

## 55. What is a veth pair?

A virtual Ethernet pair consists of two connected virtual network interfaces.

```text
Host Network Namespace       Container Network Namespace

veth1234 ◄──────────────────────────► eth0
```

Packets entering one end can emerge from the other end.

Docker uses this mechanism to connect container network namespaces to host-side networking.

Inspect host interfaces:

```bash
ip -br link
```

| Flag | Purpose |
|---|---|
| `-br` | Brief output |
| `link` | Network interface information |

---

## 56. Docker network drivers

| Driver | Purpose |
|---|---|
| `bridge` | Container communication on a single host |
| `host` | Share host network namespace |
| `none` | No ordinary external network connectivity |
| `overlay` | Multi-host container networking, commonly with Swarm |
| `macvlan` | Give containers network identities on a physical network |
| `ipvlan` | Alternative direct network integration |

For most standalone Docker and Docker Compose applications, user-defined bridge networks are the best starting point.

---

## 57. Default bridge network

List networks:

```bash
docker network ls
```

Typical output:

```text
NETWORK ID    NAME      DRIVER
...           bridge    bridge
...           host      host
...           none      null
```

Inspect:

```bash
docker network inspect bridge
```

Run:

```bash
docker run -d --name bridge-demo nginx:alpine
```

Inspect the assigned IP:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  bridge-demo
```

The container receives an IP address from the bridge network's configured subnet.

Cleanup:

```bash
docker rm -f bridge-demo
```

---

## 58. User-defined bridge networks

A user-defined bridge network provides better application-level network organization and automatic DNS resolution between containers on that network.

Create:

```bash
docker network create banking-network
```

Start a web container:

```bash
docker run -d \
  --name banking-web \
  --network banking-network \
  nginx:alpine
```

Start a temporary client:

```bash
docker run --rm \
  --network banking-network \
  alpine \
  wget -qO- http://banking-web
```

The client can communicate with the server using its container name.

### How the communication works

```text
Client Container
      │
      │ Resolve banking-web
      ▼
Docker Embedded DNS
      │
      │ Returns container IP
      ▼
Client establishes TCP connection
      │
      ▼
banking-web:80
```

Docker's embedded DNS commonly appears as:

```text
127.0.0.11
```

inside containers attached to user-defined networks.

Cleanup:

```bash
docker rm -f banking-web
docker network rm banking-network
```

---

## 59. Container IP vs host IP vs public IP

In an AWS environment:

```text
EC2 Public IP
      │
      ▼
AWS Internet Gateway / Public Address Mapping
      │
      ▼
EC2 Private IP
10.0.1.25
      │
      ▼
Docker Network
172.18.0.0/16
      │
      ▼
Container IP
172.18.0.2
```

| IP type | Purpose |
|---|---|
| Public IP | External connectivity through AWS networking |
| EC2 private IP | Communication within VPC |
| Docker bridge IP | Communication within Docker network |
| Loopback IP | Communication within a network namespace |

A container's bridge IP is not normally directly accessible from the internet.

---

## 60. Understanding localhost

This is one of the most common Docker networking mistakes.

```text
Host localhost
127.0.0.1
```

```text
Container A localhost
127.0.0.1
```

```text
Container B localhost
127.0.0.1
```

Although all three use the same numerical IP address, they normally refer to different network namespaces.

If the banking application runs in Container A and Oracle Database runs in Container B:

```text
localhost:1521
```

inside Container A does not refer to Container B.

Instead, use:

```text
oracle-db:1521
```

when both containers are connected to an appropriate user-defined Docker network.

---

## 61. Port publishing

Consider:

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx:alpine
```

```text
Client
   │
   ▼
EC2_IP:8080
   │
   ▼
Docker Port Publishing
   │
   ▼
Container_IP:80
   │
   ▼
Nginx
```

Syntax:

```text
-p HOST_PORT:CONTAINER_PORT
```

Examples:

| Mapping | Meaning |
|---|---|
| `8080:80` | Host 8080 → Container 80 |
| `8081:80` | Host 8081 → Container 80 |
| `5000:5000` | Host 5000 → Container 5000 |
| `127.0.0.1:8080:80` | Publish only on host loopback |
| `1521:1521` | Host 1521 → Container 1521 |

By default, publishing without a host address generally exposes the port on available host interfaces, subject to network and firewall configuration.

---

## 62. Can multiple containers use the same port?

Yes.

```bash
docker run -d --name web-a -p 8080:80 nginx:alpine
```

```bash
docker run -d --name web-b -p 8081:80 nginx:alpine
```

Architecture:

```text
Host Port 8080 ──► Container A Port 80

Host Port 8081 ──► Container B Port 80
```

Both containers can listen internally on port 80.

However, they cannot ordinarily publish the same host IP, protocol and port combination simultaneously.

Verify:

```bash
docker ps
```

```bash
curl http://localhost:8080
```

```bash
curl http://localhost:8081
```

Cleanup:

```bash
docker rm -f web-a web-b
```

---

## 63. `EXPOSE` vs `-p` vs `-P`

| Feature | Purpose |
|---|---|
| `EXPOSE 80` | Image metadata documenting intended container port |
| `-p 8080:80` | Explicitly publish a port |
| `-P` | Publish exposed ports using automatically selected host ports |

Dockerfile:

```dockerfile
EXPOSE 5000
```

This does not automatically make the application externally accessible.

Run:

```bash
docker run -d -p 8080:5000 banking-app
```

This publishes the port.

Containers on the same permitted network can communicate directly without publishing their ports to the host.

---

## 64. Docker NAT and masquerading

NAT stands for Network Address Translation.

For a typical Docker bridge network, outbound communication may look like this:

```text
Container
172.18.0.2
     │
     ▼
Docker Bridge
     │
     ▼
Source NAT / Masquerading
     │
     ▼
EC2 Private IP
10.0.1.25
     │
     ▼
External Network
```

For incoming published-port traffic:

```text
EC2_IP:8080
     │
     ▼
Destination NAT / Port Forwarding
     │
     ▼
Container_IP:80
```

Docker commonly configures firewall and NAT rules using Linux networking mechanisms.

Inspect:

```bash
sudo iptables -t nat -L -n -v
```

On systems using nftables, inspect:

```bash
sudo nft list ruleset
```

| Flag | Purpose |
|---|---|
| `-t nat` | Select NAT table |
| `-L` | List rules |
| `-n` | Display numerical addresses and ports |
| `-v` | Verbose output |

The exact rules depend on Docker's version, firewall backend and networking configuration.

Do not manually delete Docker-managed firewall rules during normal operation.

---

## 65. Docker networking and AWS security groups

Suppose you execute:

```bash
docker run -d -p 8080:80 nginx:alpine
```

External access requires multiple layers to permit communication.

```text
Internet
    │
    ▼
AWS Security Group
    │
    ▼
Network ACL / VPC Routing
    │
    ▼
EC2 Host Firewall
    │
    ▼
Docker Port Publishing
    │
    ▼
Container Application
```

If AWS security groups do not allow port 8080, the container can work locally while remaining inaccessible externally.

Also, Docker-published ports may interact with host firewall rules in unexpected ways. Do not assume a UFW rule alone provides the desired isolation.

---

## 66. Host networking

```bash
docker run -d \
  --name host-web \
  --network host \
  nginx:alpine
```

On a Linux host, the container shares the host network namespace.

```text
Host Network Namespace
│
├── Host Applications
└── Container Application
```

There is no separate bridge IP for that container.

Port publishing with `-p` is unnecessary and ignored in host networking mode.

### Benefits and limitations

| Benefits | Limitations |
|---|---|
| Reduced networking indirection | Reduced network isolation |
| Direct access to host interfaces | Host port conflicts |
| Useful for some monitoring agents | Greater security considerations |

Cleanup:

```bash
docker rm -f host-web
```

---

## 67. None networking

```bash
docker run --rm \
  --network none \
  alpine \
  ip address
```

The container has loopback connectivity but no ordinary external network interface.

Useful for isolated batch jobs and workloads that do not require networking.

---

## 68. Docker networking commands

| Command | Purpose |
|---|---|
| `docker network ls` | List networks |
| `docker network create NAME` | Create network |
| `docker network inspect NAME` | Display network configuration |
| `docker network connect NETWORK CONTAINER` | Attach container |
| `docker network disconnect NETWORK CONTAINER` | Detach container |
| `docker network rm NAME` | Remove unused network |
| `docker port CONTAINER` | Display published ports |

Create a custom subnet:

```bash
docker network create \
  --driver bridge \
  --subnet 172.30.50.0/24 \
  --gateway 172.30.50.1 \
  custom-network
```

Avoid overlapping Docker subnets with AWS VPC, VPN, Kubernetes or existing host networks.

---

# Part 13 — Docker Storage and Data Persistence

## 69. Why do we need persistent storage?

Suppose Oracle Database is running inside a container.

```text
Oracle Container
│
├── Oracle Software
├── Configuration
└── Database Files
    ├── Customer Records
    ├── Transactions
    └── Database Metadata
```

If database files exist only in the container's writable layer, deleting the container can delete the data.

Stopping and restarting a container normally preserves its writable layer.

Removing and recreating it does not.

---

## 70. Docker storage types

| Storage type | Managed by | Persistence | Typical use |
|---|---|---|---|
| Writable layer | Docker | Until container removal | Temporary application files |
| Named volume | Docker | Independent of container lifecycle | Database data |
| Anonymous volume | Docker | Depends on removal options | Automatically allocated storage |
| Bind mount | Host administrator | Host filesystem lifecycle | Configuration and source files |
| tmpfs | Linux memory-backed filesystem | Temporary | Sensitive or temporary runtime files |

---

## 71. Named volumes

```text
Container A
    │
    ▼
Docker Volume
    ▲
    │
Container B
```

A named volume exists independently of a particular container.

Create:

```bash
docker volume create banking-data
```

List:

```bash
docker volume ls
```

Inspect:

```bash
docker volume inspect banking-data
```

Mount:

```bash
docker run --rm \
  --mount type=volume,source=banking-data,target=/data \
  ubuntu:24.04 \
  bash -c 'echo "Transaction Data" > /data/transactions.txt'
```

The container is automatically removed.

Now create another container:

```bash
docker run --rm \
  --mount type=volume,source=banking-data,target=/data \
  ubuntu:24.04 \
  cat /data/transactions.txt
```

Expected output:

```text
Transaction Data
```

This proves that the volume survived container removal.

Cleanup:

```bash
docker volume rm banking-data
```

Only remove the volume after confirming its data is no longer required.

---

## 72. Where are Docker volumes stored?

For a common rootful Docker installation using the local volume driver:

```text
/var/lib/docker/volumes/
```

Inspect the actual location:

```bash
docker volume inspect banking-data
```

Or:

```bash
docker volume inspect \
  --format '{{.Mountpoint}}' \
  banking-data
```

The actual location depends on the Docker configuration and volume driver.

Avoid directly modifying Docker-managed volume directories unless you understand the application and storage consistency requirements.

---

## 73. Bind mounts

A bind mount exposes an existing host path inside a container.

```text
EC2 Host
/home/ubuntu/website
        │
        ▼
Container
/usr/share/nginx/html
```

Create a website:

```bash
mkdir -p "$HOME/docker-website"
```

```bash
echo "<h1>Banking Application</h1>" \
  > "$HOME/docker-website/index.html"
```

Run:

```bash
docker run -d \
  --name website \
  -p 127.0.0.1:8080:80 \
  --mount type=bind,source="$HOME/docker-website",target=/usr/share/nginx/html,readonly \
  nginx:alpine
```

Test:

```bash
curl http://localhost:8080
```

Modify the host file:

```bash
echo "<h1>Updated Banking Application</h1>" \
  > "$HOME/docker-website/index.html"
```

Test again:

```bash
curl http://localhost:8080
```

The updated content becomes available without rebuilding the image.

Cleanup:

```bash
docker rm -f website
```

---

## 74. Bind mounts vs volumes

| Feature | Bind mount | Named volume |
|---|---|---|
| Source | Specific host path | Docker-managed storage |
| Host dependency | High | Lower |
| Portability | Depends on host layout | Easier to manage |
| Development source code | Excellent | Possible |
| Database storage | Possible | Common choice |
| Host configuration files | Excellent | Less direct |
| Backup | Host-level tools | Volume-aware tools |
| Permissions | Host UID/GID important | UID/GID still important |

A named volume is not automatically a backup or a distributed storage system.

---

## 75. `-v` vs `--mount`

Short syntax:

```bash
docker run -v banking-data:/data ubuntu:24.04
```

Explicit syntax:

```bash
docker run \
  --mount type=volume,source=banking-data,target=/data \
  ubuntu:24.04
```

Bind mount:

```bash
docker run \
  -v "$HOME/config:/app/config:ro" \
  ubuntu:24.04
```

| Component | Meaning |
|---|---|
| Source | Host directory or volume |
| Target | Container path |
| `ro` | Read-only |
| `rw` | Read-write, generally default |

`--mount` is more explicit and is often preferable for production documentation.

For bind mounts, `--mount` normally reports an error when the source path does not exist, whereas `-v` can create a missing host directory.

---

## 76. tmpfs mounts

```bash
docker run --rm \
  --tmpfs /temporary:rw,noexec,nosuid,size=64m \
  ubuntu:24.04 \
  df -h /temporary
```

| Option | Purpose |
|---|---|
| `rw` | Read-write |
| `noexec` | Prevent direct execution from the mount |
| `nosuid` | Ignore set-user-ID and set-group-ID behavior |
| `size=64m` | Limit filesystem size |

tmpfs is useful for temporary files that should not remain in ordinary persistent container storage.

However, memory-backed data may be written to swap depending on host configuration.

---

## 77. Docker storage and AWS EBS

```text
AWS EBS Volume
      │
      ▼
EC2 Filesystem
      │
      ▼
Docker Data Directory
      │
      ▼
Docker Named Volume
      │
      ▼
Oracle Database Container
```

A Docker named volume using the local driver ultimately stores data on storage available to the Docker host.

If that host's EBS volume is deleted, the Docker volume data may also be lost.

For production database workloads, plan EBS persistence, encryption, database-consistent backups, snapshots, recovery procedures and storage performance.

---

## 78. Understanding Docker storage consumption

```bash
docker system df
```

Detailed output:

```bash
docker system df -v
```

Linux filesystem capacity:

```bash
df -h
```

Inode usage:

```bash
df -i
```

Block devices:

```bash
lsblk
```

Docker directory size on a standard installation:

```bash
sudo du -sh /var/lib/docker
```

| Command | Purpose |
|---|---|
| `docker system df` | Docker resource disk usage |
| `-v` | Detailed Docker storage information |
| `df -h` | Filesystem capacity |
| `df -i` | Inode availability |
| `lsblk` | Block device information |
| `du -sh` | Summarized directory size in human-readable units |

---

# Part 14 — Linux Permissions Inside Containers

## 79. Container users and permissions

Linux permissions continue to apply inside containers.

```text
Owner | Group | Others
```

Example:

```text
-rw-r----- 1 appuser appgroup application.conf
```

Docker does not replace the Linux permission model.

The kernel evaluates file access using process credentials, filesystem permissions and applicable security policies.

---

## 80. Running containers as root

Many base images run as root unless configured otherwise.

```bash
docker run --rm ubuntu:24.04 whoami
```

Expected output:

```text
root
```

Root inside a container is constrained by namespaces, capabilities and other security mechanisms.

However, container root is not harmless, especially with host mounts, privileged mode or access to the Docker socket.

---

## 81. Running as a non-root user

```bash
docker run --rm \
  --user 1000:1000 \
  ubuntu:24.04 \
  id
```

Example output:

```text
uid=1000 gid=1000 groups=1000
```

Syntax:

```text
--user UID:GID
```

A numeric UID can be used even if the image does not contain a corresponding named user.

Applications may still require an appropriate home directory and writable paths.

---

## 82. Bind mount permission problems

Suppose the host file is owned by UID 1000:

```text
Host file owner: UID 1000
Container process: UID 10001
```

The container process may not have permission to access the file.

```text
Container Application
        │
        ▼
Bind-mounted Host File
        │
        ▼
Linux Permission Check
        │
        ▼
Permission Denied
```

Investigate on the host:

```bash
ls -ln "$HOME/docker-website"
```

```bash
stat "$HOME/docker-website/index.html"
```

Investigate container identity:

```bash
docker exec CONTAINER_NAME id
```

`ls -n` displays numeric user and group IDs rather than names.

The solution is to align ownership, group access or appropriate permissions.

Avoid using `chmod -R 777` as a general solution.

---

# Part 15 — Dockerfiles and Building Images

## 83. What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a container image.

```text
Application Source Code
          │
          ▼
      Dockerfile
          │
          ▼
        BuildKit
          │
          ▼
     Container Image
          │
          ▼
       Container
```

---

## 84. Common Dockerfile instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Select base image |
| `RUN` | Execute build-time commands |
| `COPY` | Copy files into image |
| `ADD` | Copy with additional supported behavior |
| `WORKDIR` | Set working directory |
| `ENV` | Define environment variables |
| `ARG` | Define build-time arguments |
| `USER` | Select execution user |
| `EXPOSE` | Document intended application ports |
| `CMD` | Define default runtime command or arguments |
| `ENTRYPOINT` | Define primary runtime executable |
| `HEALTHCHECK` | Define container health check |
| `VOLUME` | Declare a mount point |
| `LABEL` | Add image metadata |
| `STOPSIGNAL` | Configure default stop signal |
| `SHELL` | Configure shell used for shell-form instructions |

---

## 85. Practical Lab — Build a custom Nginx image

Create a directory:

```bash
mkdir -p ~/docker-labs/custom-nginx
cd ~/docker-labs/custom-nginx
```

Create `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Banking Application</title>
</head>
<body>
    <h1>Welcome to the Banking Application</h1>
    <p>Application deployed using Docker.</p>
</body>
</html>
```

Create `Dockerfile`:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Build:

```bash
docker build -t banking-web:v1 .
```

| Component | Purpose |
|---|---|
| `docker build` | Build image |
| `-t` | Assign image name and tag |
| `banking-web:v1` | Image name and version |
| `.` | Build context directory |

Run:

```bash
docker run -d \
  --name custom-web \
  -p 127.0.0.1:8080:80 \
  banking-web:v1
```

Test:

```bash
curl http://localhost:8080
```

Cleanup:

```bash
docker rm -f custom-web
```

---

## 86. Understanding build context

When you execute:

```bash
docker build -t banking-app .
```

The final `.` identifies the build context.

```text
Build Context
├── Dockerfile
├── app.py
├── requirements.txt
├── tests/
├── .git/
└── Other Files
```

Docker makes relevant context files available to the builder.

The context determines which local files are available for normal `COPY` operations.

Use `.dockerignore` to exclude unnecessary or sensitive files.

---

## 87. `.dockerignore`

Create:

```dockerignore
.git
.github
.venv
__pycache__
.pytest_cache
*.pyc
*.log
.env
.env.*
*.pem
*.key
```

Benefits:

| Benefit | Explanation |
|---|---|
| Security | Excludes sensitive local files |
| Performance | Reduces unnecessary context |
| Image efficiency | Avoids accidentally copying unwanted files |
| Build caching | Reduces irrelevant changes |

Do not depend solely on `.dockerignore` to protect credentials. Secrets should be kept outside the ordinary build context whenever possible.

---

## 88. `RUN` vs `CMD` vs `ENTRYPOINT`

These are three of the most important Dockerfile instructions.

### RUN

```dockerfile
RUN pip install flask
```

Executes during image building.

### CMD

```dockerfile
CMD ["python", "app.py"]
```

Defines the default command executed when a container starts.

### ENTRYPOINT

```dockerfile
ENTRYPOINT ["python"]
```

Defines the primary executable.

### ENTRYPOINT with CMD

```dockerfile
ENTRYPOINT ["python"]

CMD ["app.py"]
```

The default runtime command becomes:

```bash
python app.py
```

If you execute:

```bash
docker run IMAGE another.py
```

The effective command becomes:

```bash
python another.py
```

### Comparison

| Feature | RUN | CMD | ENTRYPOINT |
|---|---|---|---|
| Build time | Yes | No | No |
| Container runtime | No | Yes | Yes |
| Installs dependencies | Commonly | No | No |
| Defines default arguments | No | Yes | Can work with CMD |
| Defines primary executable | No | Possible | Yes |

---

## 89. Shell form vs exec form

Shell form:

```dockerfile
CMD python app.py
```

Conceptually executes through:

```text
/bin/sh -c "python app.py"
```

Exec form:

```dockerfile
CMD ["python", "app.py"]
```

Executes the specified program directly.

Exec form is generally preferable for application startup because it avoids an unnecessary shell and improves signal-handling behavior.

---

## 90. COPY vs ADD

```dockerfile
COPY app.py /app/app.py
```

Copies a local file into the image.

```dockerfile
ADD application.tar.gz /app/
```

`ADD` supports additional behavior, such as extracting recognized local tar archives and handling certain remote sources.

| Feature | COPY | ADD |
|---|---|---|
| Copy local files | Yes | Yes |
| Automatic local tar extraction | No | Yes |
| Supported remote sources | No, for ordinary local copy | Yes |
| Predictable simple file copy | Preferred | More behavior |

Use `COPY` unless you specifically need functionality provided by `ADD`.

---

## 91. ARG vs ENV

```dockerfile
ARG APP_VERSION=1.0

ENV APP_ENV=production
```

| Feature | ARG | ENV |
|---|---|---|
| Build-time configuration | Yes | Yes, after declaration |
| Available at container runtime by default | No | Yes |
| Override | `--build-arg` | `docker run -e` |
| Suitable for secrets | No | No |

Build:

```bash
docker build \
  --build-arg APP_VERSION=2.0 \
  -t banking-app:v2 .
```

Runtime:

```bash
docker run \
  -e APP_ENV=development \
  banking-app:v2
```

Do not use ordinary build arguments to pass private package credentials. Use BuildKit secret mounts.

---

# Part 16 — BuildKit and Image Optimization

## 92. What is BuildKit?

BuildKit is a modern container image build engine used by Docker.

It provides efficient caching, parallel build execution, multi-stage builds, secret mounts and advanced build features.

```text
Dockerfile
    │
    ▼
BuildKit
    │
    ├── Dependency Analysis
    ├── Layer Cache
    ├── Parallel Operations
    └── Image Generation
```

Inspect available builders:

```bash
docker buildx ls
```

Inspect builder:

```bash
docker buildx inspect
```

---

## 93. Docker build caching

Consider this inefficient Dockerfile:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt
```

Every application code change can invalidate the dependency installation cache.

Better:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .
```

Now dependency installation can be reused when only application code changes.

---

## 94. Multi-stage builds

A multi-stage build separates build-time tools from runtime requirements.

```text
Build Stage
├── Compiler
├── Development Tools
├── Source Code
└── Compiled Application
           │
           ▼
Runtime Stage
├── Runtime Libraries
└── Compiled Application
```

Example using Go:

```dockerfile
FROM golang:1.25 AS builder

WORKDIR /src

COPY main.go .

RUN CGO_ENABLED=0 go build -o /out/app main.go

FROM scratch

COPY --from=builder /out/app /app

ENTRYPOINT ["/app"]
```

The final image does not contain the Go compiler.

A `scratch` image has no shell or ordinary userspace tools, and applications requiring certificates or other runtime files must include them explicitly.

### Benefits

| Benefit | Explanation |
|---|---|
| Smaller images | Exclude build tools |
| Reduced attack surface | Fewer unnecessary packages |
| Faster distribution | Less image data |
| Cleaner separation | Build and runtime dependencies differ |

---

## 95. Build secrets

Avoid:

```dockerfile
ARG PRIVATE_TOKEN
```

A better BuildKit pattern is:

```dockerfile
RUN --mount=type=secret,id=package_token \
    test -s /run/secrets/package_token
```

Build:

```bash
docker build \
  --secret id=package_token,src=token.txt \
  -t banking-app .
```

The secret is temporarily mounted for that build instruction.

The build command must not copy it into image layers or print it into logs.

---

# Part 17 — Practical Application Containerization

## 96. Create a Python banking application

Create the project:

```bash
mkdir -p ~/docker-labs/banking-app
cd ~/docker-labs/banking-app
```

Project structure:

```text
banking-app/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

### `app.py`

```python
import os

from flask import Flask, jsonify

app = Flask(__name__)


@app.get("/")
def home():
    return jsonify(
        application="Banking Application",
        environment=os.getenv("APP_ENV", "development"),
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
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN useradd \
    --uid 10001 \
    --create-home \
    appuser

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=10001:10001 app.py .

USER 10001:10001

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=3)"]

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--access-logfile", "-", "app:app"]
```

### `.dockerignore`

```dockerignore
.git
.venv
__pycache__
*.pyc
.env
.env.*
*.pem
*.key
```

Build:

```bash
docker build -t banking-app:v1 .
```

Run:

```bash
docker run -d \
  --name banking-app \
  -p 127.0.0.1:5000:5000 \
  -e APP_ENV=production \
  banking-app:v1
```

Test:

```bash
curl http://localhost:5000/
```

Expected output:

```json
{
  "application": "Banking Application",
  "environment": "production",
  "status": "running"
}
```

Check health:

```bash
curl http://localhost:5000/health
```

Inspect:

```bash
docker ps
docker logs banking-app
docker stats --no-stream banking-app
```

Cleanup:

```bash
docker rm -f banking-app
```

---

# Part 18 — Resource Management

## 97. CPU limits

```bash
docker run -d \
  --name cpu-demo \
  --cpus="0.5" \
  nginx:alpine
```

`--cpus="0.5"` limits the container's CPU time to approximately half of one CPU's capacity over the scheduling period.

It does not necessarily dedicate a physical CPU core.

Other CPU options:

| Option | Purpose |
|---|---|
| `--cpus` | CPU quota |
| `--cpu-shares` | Relative CPU scheduling weight under contention |
| `--cpuset-cpus` | Restrict execution to selected logical CPUs |

Example:

```bash
docker run --rm \
  --cpuset-cpus="0" \
  ubuntu:24.04 \
  nproc
```

---

## 98. Memory limits

```bash
docker run -d \
  --name memory-demo \
  --memory=256m \
  --memory-swap=256m \
  nginx:alpine
```

| Option | Purpose |
|---|---|
| `--memory=256m` | Memory limit |
| `--memory-swap=256m` | Combined memory and swap limit |
| `--memory-reservation` | Soft memory constraint |

Setting memory and memory-swap to the same value generally prevents additional swap usage for that container when supported by the host.

---

## 99. PID limits

```bash
docker run -d \
  --name pid-limit-demo \
  --pids-limit=100 \
  nginx:alpine
```

Limits the number of tasks available through the container's PID cgroup.

This can help contain uncontrolled process or thread creation.

---

## 100. Inspect resource usage

```bash
docker stats
```

Single snapshot:

```bash
docker stats --no-stream
```

Typical columns:

| Column | Meaning |
|---|---|
| CPU % | CPU usage |
| MEM USAGE / LIMIT | Current memory and limit |
| MEM % | Memory utilization |
| NET I/O | Network traffic |
| BLOCK I/O | Block device traffic |
| PIDS | Process and thread accounting |

Update limits for an existing container:

```bash
docker update \
  --cpus="1.0" \
  --memory=512m \
  --memory-swap=512m \
  memory-demo
```

Cleanup:

```bash
docker rm -f cpu-demo memory-demo pid-limit-demo
```

---

# Part 19 — Environment Variables and Application Configuration

## 101. Passing environment variables

```bash
docker run --rm \
  -e APP_NAME=banking \
  -e APP_ENV=production \
  ubuntu:24.04 \
  printenv APP_NAME APP_ENV
```

Environment variables allow the same image to be used in different environments.

```text
Same Banking Image
       │
       ├── Development Configuration
       ├── Staging Configuration
       └── Production Configuration
```

---

## 102. Environment files

Create `application.env`:

```dotenv
APP_NAME=banking
APP_ENV=development
DB_HOST=oracle-db
DB_PORT=1521
DB_SERVICE=FREEPDB1
```

Run:

```bash
docker run --rm \
  --env-file application.env \
  ubuntu:24.04 \
  printenv APP_NAME DB_HOST DB_PORT
```

Environment variables can be visible through Docker inspection and process-related interfaces to sufficiently privileged users.

For production credentials, prefer an appropriate secrets manager and controlled secret injection.

---

# Part 20 — Docker Compose

## 103. Why do we need Docker Compose?

A real-world application often consists of multiple services.

```text
Banking Application
│
├── Nginx Reverse Proxy
├── Python Application
├── Oracle Database
├── Redis
├── Prometheus
└── Grafana
```

Running every container manually requires many commands and configuration options.

Docker Compose allows you to define the application in a YAML file.

```text
compose.yaml
     │
     ▼
docker compose up
     │
     ├── Creates Networks
     ├── Creates Volumes
     ├── Builds Images
     └── Starts Services
```

Use the modern Compose plugin command:

```bash
docker compose
```

rather than relying on the legacy standalone `docker-compose` command.

---

## 104. Compose file structure

```yaml
services:
  application:
    image: banking-app:v1

    ports:
      - "5000:5000"

    environment:
      APP_ENV: development

    networks:
      - banking-network

networks:
  banking-network:
    driver: bridge

volumes:
  application-data:
```

| Keyword | Purpose |
|---|---|
| `services` | Application components |
| `image` | Image used by service |
| `build` | Build configuration |
| `ports` | Published ports |
| `environment` | Runtime variables |
| `env_file` | Environment variable file |
| `volumes` | Storage mounts |
| `networks` | Network configuration |
| `depends_on` | Startup dependencies |
| `healthcheck` | Service health validation |
| `restart` | Restart policy |
| `secrets` | Secret file configuration |

Modern Compose files do not require the obsolete top-level `version` field.

---

## 105. Practical Lab — Nginx and Python application

Use the banking application files created earlier.

Create `nginx.conf`:

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://application:5000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Create `compose.yaml`:

```yaml
services:
  application:
    build: .

    environment:
      APP_ENV: development

    networks:
      - banking-network

  proxy:
    image: nginx:alpine

    ports:
      - "127.0.0.1:8080:80"

    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro

    depends_on:
      application:
        condition: service_healthy

    networks:
      - banking-network

networks:
  banking-network:
    driver: bridge
```

Start:

```bash
docker compose up -d --build
```

Inspect:

```bash
docker compose ps
```

Test:

```bash
curl http://localhost:8080
```

Architecture:

```text
Client
   │
   ▼
Host Port 8080
   │
   ▼
Nginx Proxy Container :80
   │
   │ Docker DNS: application
   ▼
Python Application Container :5000
```

The Python application's port is not published to the host.

Only the Nginx proxy is accessible through the published port.

Cleanup:

```bash
docker compose down
```

---

## 106. Docker Compose commands

| Command | Purpose |
|---|---|
| `docker compose up` | Create and start services |
| `docker compose up -d` | Start in background |
| `docker compose up --build` | Build before starting |
| `docker compose ps` | List service containers |
| `docker compose logs` | Display logs |
| `docker compose logs -f` | Follow logs |
| `docker compose exec SERVICE sh` | Execute shell in service container |
| `docker compose stop` | Stop services |
| `docker compose start` | Start existing services |
| `docker compose restart` | Restart services |
| `docker compose config` | Validate and render configuration |
| `docker compose pull` | Download service images |
| `docker compose down` | Remove service containers and associated networks |
| `docker compose down -v` | Also remove applicable Compose-managed volumes |

**Be especially careful with `docker compose down -v` when running databases. It can delete persistent database volumes.**

---

# Part 21 — Docker with Oracle Database

## 107. Application and database architecture

```text
Customer
    │
    ▼
Nginx Container
    │
    ▼
Python Banking Application
    │
    │ Oracle Net Protocol / TCP
    ▼
Oracle Database Container
    │
    ▼
Persistent Docker Volume
```

The database is a separate service.

The application uses a database driver to communicate with it.

| Component | Purpose |
|---|---|
| Python application | Business logic |
| python-oracledb | Oracle client driver |
| Docker DNS | Resolve database service name |
| TCP port 1521 | Common Oracle listener port |
| Oracle listener | Accept and route database connection requests |
| Database service | Select target database service |
| Database user | Authenticate application |
| SQL privileges | Authorize database operations |
| Docker volume | Persist database files |

---

## 108. Practical Lab — Start Oracle Database

A commonly used community-maintained Oracle Free container image is:

```text
gvenzl/oracle-free
```

For this example, use a supported `23-slim` tag if available.

For an enterprise deployment, evaluate Oracle's official container distribution and support requirements.

Create a network:

```bash
docker network create oracle-network
```

Create persistent storage:

```bash
docker volume create oracle-data
```

Create an environment file:

```bash
umask 077
nano oracle.env
```

Contents:

```dotenv
ORACLE_PASSWORD=REPLACE_WITH_STRONG_LAB_ADMIN_PASSWORD
APP_USER=bankapp
APP_USER_PASSWORD=REPLACE_WITH_STRONG_LAB_APP_PASSWORD
```

Start:

```bash
docker run -d \
  --name oracle-db \
  --network oracle-network \
  --env-file oracle.env \
  --mount type=volume,source=oracle-data,target=/opt/oracle/oradata \
  --memory=3g \
  gvenzl/oracle-free:23-slim
```

Follow startup:

```bash
docker logs -f oracle-db
```

Check status:

```bash
docker ps
```

Inspect health information:

```bash
docker inspect \
  --format '{{json .State.Health}}' \
  oracle-db
```

Wait until the database is ready before attempting SQL connections.

This database is not published to the host or internet. Other containers on `oracle-network` can access its listener.

---

## 109. Connect to Oracle using SQL*Plus

```bash
docker exec -it oracle-db sqlplus /nolog
```

Inside SQL*Plus:

```sql
CONNECT bankapp@//localhost:1521/FREEPDB1
```

Enter the application user password when prompted.

Execute:

```sql
SELECT USER FROM dual;
```

```sql
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') FROM dual;
```

Expected database service context:

```text
FREEPDB1
```

Create a simple table if the lab user has the required privileges:

```sql
CREATE TABLE accounts (
    account_id NUMBER PRIMARY KEY,
    customer_name VARCHAR2(100),
    balance NUMBER(12,2)
);
```

Insert synthetic test data:

```sql
INSERT INTO accounts
VALUES (101, 'Test Customer', 5000);
```

```sql
COMMIT;
```

```sql
SELECT * FROM accounts;
```

Use synthetic data only.

---

## 110. Connect a Python application container to Oracle

Create a new project:

```bash
mkdir -p ~/docker-labs/oracle-client
cd ~/docker-labs/oracle-client
```

Create `client.py`:

```python
import os

import oracledb


with oracledb.connect(
    user=os.environ["DB_USER"],
    password=os.environ["DB_PASSWORD"],
    dsn=os.environ["DB_DSN"],
) as connection:

    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT account_id, customer_name, balance FROM accounts"
        )

        for row in cursor:
            print(row)
```

Create `requirements.txt`:

```text
oracledb>=3,<5
```

Create `Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY client.py .

USER 10001:10001

CMD ["python", "client.py"]
```

Build:

```bash
docker build -t oracle-client:v1 .
```

Create `client.env` with restrictive permissions:

```bash
umask 077
nano client.env
```

Contents:

```dotenv
DB_USER=bankapp
DB_PASSWORD=REPLACE_WITH_LAB_APP_PASSWORD
DB_DSN=oracle-db:1521/FREEPDB1
```

Execute:

```bash
docker run --rm \
  --network oracle-network \
  --env-file client.env \
  oracle-client:v1
```

Expected output:

```text
(101, 'Test Customer', 5000)
```

### What happened internally?

```text
Python Application
       │
       ▼
python-oracledb Driver
       │
       ▼
Docker DNS resolves oracle-db
       │
       ▼
TCP connection to port 1521
       │
       ▼
Oracle Listener
       │
       ▼
FREEPDB1 Database Service
       │
       ▼
Authenticate bankapp
       │
       ▼
Authorize SELECT operation
       │
       ▼
Execute SQL
       │
       ▼
Return result to Python
```

Docker provides the execution and networking environment. Oracle itself remains responsible for database authentication, privileges, SQL execution and transaction management.

---

## 111. Database container persistence

Stop Oracle:

```bash
docker stop oracle-db
```

Remove the container:

```bash
docker rm oracle-db
```

The named volume remains:

```bash
docker volume ls
```

Recreate the Oracle container using the same compatible image and volume configuration.

The database should reuse its existing persistent files.

Initial database creation variables generally do not reset existing database passwords when a previously initialized volume is reused.

For cleanup after the lab:

```bash
docker network rm oracle-network
```

Only if the database data is no longer required:

```bash
docker volume rm oracle-data
```

For production Oracle backups, use supported database-consistent mechanisms such as RMAN rather than assuming that copying live database files produces a recoverable backup.

---

# Part 22 — Health Checks and Restart Policies

## 112. Container running vs application healthy

A running container does not necessarily mean that its application is working.

```text
Container Status: Running

Application:
├── Process exists
├── Database unavailable
├── Requests failing
└── Application unhealthy
```

Docker health checks provide additional application health information.

---

## 113. Docker health checks

Dockerfile:

```dockerfile
HEALTHCHECK --interval=30s \
    --timeout=5s \
    --start-period=10s \
    --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=3)"]
```

| Option | Purpose |
|---|---|
| `--interval` | Time between checks |
| `--timeout` | Maximum check execution time |
| `--start-period` | Initial startup grace period |
| `--retries` | Consecutive failures before unhealthy status |

Possible health states:

```text
starting
healthy
unhealthy
```

Inspect:

```bash
docker inspect \
  --format '{{.State.Health.Status}}' \
  banking-app
```

A standalone Docker health check marks health status. It does not automatically restart an unhealthy container merely because the health check fails.

---

## 114. Restart policies

```bash
docker run -d \
  --name restart-demo \
  --restart unless-stopped \
  nginx:alpine
```

| Policy | Behavior |
|---|---|
| `no` | Do not automatically restart |
| `on-failure` | Restart after eligible nonzero process exit |
| `always` | Restart according to Docker's always policy |
| `unless-stopped` | Restart unless explicitly stopped |

Example:

```bash
docker update \
  --restart unless-stopped \
  restart-demo
```

Restart policies are based primarily on container termination and daemon lifecycle behavior, not application health-check failure.

Kubernetes provides more comprehensive health-based workload management through liveness, readiness and startup probes.

---

# Part 23 — Docker Logging

## 115. How Docker collects application logs

Applications commonly write logs to standard output and standard error.

```text
Application
     │
     ├── stdout
     └── stderr
          │
          ▼
Docker Logging Driver
          │
          ▼
Local Storage / External Logging System
```

This is why applications inside containers often log to the console instead of maintaining their own unmanaged log files.

---

## 116. Docker logging commands

```bash
docker logs CONTAINER
```

```bash
docker logs -f CONTAINER
```

```bash
docker logs --tail 100 CONTAINER
```

```bash
docker logs --since 10m CONTAINER
```

```bash
docker logs --timestamps CONTAINER
```

| Option | Purpose |
|---|---|
| `-f` | Follow new logs |
| `--tail 100` | Latest 100 lines |
| `--since 10m` | Logs from the last ten minutes |
| `--timestamps` | Include timestamps |

---

## 117. Docker logging drivers

| Driver | Purpose |
|---|---|
| `json-file` | Store logs as JSON records |
| `local` | Efficient local log storage with rotation |
| `journald` | Send logs to systemd journal |
| `syslog` | Send logs to syslog |
| `fluentd` | Forward logs to Fluentd |
| `awslogs` | Send logs to CloudWatch Logs |
| `gelf` | Send GELF-formatted logs |
| `none` | Disable logging driver output |

Inspect default logging driver:

```bash
docker info --format '{{.LoggingDriver}}'
```

Inspect container configuration:

```bash
docker inspect \
  --format '{{json .HostConfig.LogConfig}}' \
  CONTAINER
```

---

## 118. Configure log rotation

A common rootful Docker daemon configuration file is:

```text
/etc/docker/daemon.json
```

Example configuration:

```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

This limits log growth for newly created containers using these defaults.

Alternatively, configure an individual container:

```bash
docker run -d \
  --name logging-demo \
  --log-driver local \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  nginx:alpine
```

Changing daemon configuration may require a restart and can affect workloads. Existing containers generally need recreation to inherit changed logging defaults.

---

## 119. Logging banking applications

A production banking architecture should avoid writing sensitive customer data into ordinary container logs.

```text
Banking Application
       │
       ▼
Structured and Sanitized Logs
       │
       ▼
Docker Logging
       │
       ▼
Grafana Alloy / Fluent Bit
       │
       ▼
Loki / CloudWatch / OpenSearch
       │
       ▼
Authorized SRE Team
```

Example safe application log:

```json
{
  "service": "payment-service",
  "event": "transaction_failed",
  "transaction_ref": "TXN-8F92A",
  "reason": "database_timeout",
  "duration_ms": 1250
}
```

Avoid logging passwords, OTPs, PINs, CVVs, full access tokens and unnecessary personal or financial information.

Sanitization should begin inside the application, not only after logs have already been written to disk.

---

# Part 24 — Docker Security

## 120. Docker security architecture

```text
Container Application
        │
        ├── Non-root User
        ├── Restricted Capabilities
        ├── Seccomp
        ├── AppArmor / SELinux
        ├── Read-only Filesystem
        ├── Resource Limits
        └── Network Isolation
                 │
                 ▼
             Linux Kernel
```

Containers share the host kernel, making kernel security particularly important.

---

## 121. Linux capabilities

Traditionally, Linux root has broad privileges.

Capabilities divide these privileges into smaller units.

| Capability | Purpose |
|---|---|
| `CAP_NET_BIND_SERVICE` | Bind certain privileged ports |
| `CAP_NET_ADMIN` | Perform network administration |
| `CAP_CHOWN` | Change file ownership |
| `CAP_KILL` | Bypass certain signal permission checks |
| `CAP_SYS_ADMIN` | Broad system administration capabilities |
| `CAP_SYS_PTRACE` | Trace processes under applicable conditions |

Docker removes many capabilities from containers by default.

Example:

```bash
docker run --rm \
  --cap-drop=ALL \
  ubuntu:24.04 \
  id
```

Add only a capability that is genuinely required:

```text
--cap-add CAPABILITY_NAME
```

---

## 122. Privileged containers

```text
--privileged
```

This grants a container significantly expanded access to host resources and devices and relaxes important isolation controls.

Privileged mode is sometimes used for specialized infrastructure workloads, but it should not be the default for ordinary applications.

A banking web application should not require privileged mode.

---

## 123. Seccomp

Seccomp stands for Secure Computing Mode.

It restricts which system calls a process can perform.

```text
Application
     │
     ▼
System Call
     │
     ▼
Seccomp Policy
     │
     ├── Allowed → Kernel
     └── Restricted → Denied
```

Docker applies a default seccomp profile in typical supported Linux configurations.

Avoid disabling it without a documented requirement.

---

## 124. AppArmor and SELinux

These technologies implement additional mandatory access controls.

| Technology | Common environment |
|---|---|
| AppArmor | Ubuntu and other supported distributions |
| SELinux | RHEL, Fedora and related distributions |

They can restrict application access beyond ordinary Linux owner/group/other permissions.

On Ubuntu:

```bash
sudo aa-status
```

Inspect Docker security configuration:

```bash
docker info --format '{{json .SecurityOptions}}'
```

---

## 125. Read-only container filesystem

```bash
docker run --rm \
  --read-only \
  --tmpfs /tmp \
  ubuntu:24.04 \
  bash -c 'echo hello > /tmp/test.txt && cat /tmp/test.txt'
```

The container's root filesystem is read-only, but `/tmp` is explicitly writable.

This reduces unnecessary persistent filesystem modification.

Applications must be designed to work with their required writable directories.

---

## 126. Hardened application container

For the Python banking image:

```bash
docker run -d \
  --name secure-banking \
  --user 10001:10001 \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --security-opt no-new-privileges:true \
  --memory=256m \
  --cpus=0.5 \
  --pids-limit=100 \
  -p 127.0.0.1:5000:5000 \
  banking-app:v1
```

| Option | Security purpose |
|---|---|
| `--user` | Non-root execution |
| `--read-only` | Restrict root filesystem modification |
| `--tmpfs` | Controlled temporary writable storage |
| `--cap-drop=ALL` | Remove unnecessary capabilities |
| `no-new-privileges` | Prevent gaining new privileges through execution |
| `--memory` | Limit memory |
| `--cpus` | Limit CPU |
| `--pids-limit` | Limit process/thread growth |
| Loopback publishing | Avoid unnecessary external exposure |

These controls should be tested against the application's actual runtime requirements.

---

## 127. Rootless Docker

Rootless Docker allows the Docker daemon and containers to run under an unprivileged user.

```text
Rootful Docker

Root-owned Docker Daemon
        │
        ▼
Containers
```

```text
Rootless Docker

Unprivileged User
        │
        ▼
User-owned Docker Daemon
        │
        ▼
Containers
```

Rootless Docker reduces certain host privilege risks but has different networking, storage and resource-control considerations.

For multi-user or security-sensitive environments, it is worth evaluating.

---

## 128. Container image security

| Practice | Benefit |
|---|---|
| Use trusted base images | Reduce supply-chain risk |
| Pin image digests | Reproducible image references |
| Use minimal runtime images | Reduce attack surface |
| Run as non-root | Limit privileges |
| Scan vulnerabilities | Identify known security issues |
| Generate SBOM | Identify included components |
| Sign images | Verify image identity and integrity |
| Use provenance attestations | Verify build information |
| Avoid secrets in image layers | Prevent credential leakage |
| Rebuild regularly | Incorporate security updates |

Common tools:

| Tool | Purpose |
|---|---|
| Docker Scout | Image analysis |
| Trivy | Vulnerability and configuration scanning |
| Grype | Vulnerability scanning |
| Syft | Software bill of materials |
| Cosign | Container image signing and verification |
| Hadolint | Dockerfile linting |

---

# Part 25 — Docker Registries and Image Distribution

## 129. Push an image to Docker Hub

Authenticate:

```bash
docker login
```

Tag:

```bash
docker tag \
  banking-app:v1 \
  YOUR_USERNAME/banking-app:v1
```

Push:

```bash
docker push YOUR_USERNAME/banking-app:v1
```

On another server:

```bash
docker pull YOUR_USERNAME/banking-app:v1
```

Run:

```bash
docker run -d \
  -p 127.0.0.1:5000:5000 \
  YOUR_USERNAME/banking-app:v1
```

This is one of Docker's major benefits: the target server does not need to install Python, Flask and Gunicorn separately.

It needs a compatible container runtime and access to the image.

---

## 130. Docker with Amazon ECR

```text
GitHub Actions Runner
          │
          ▼
     Build Image
          │
          ▼
      Amazon ECR
          │
          ▼
EC2 / ECS / Kubernetes
```

Authenticate:

```bash
aws ecr get-login-password --region us-east-1 |
  docker login \
    --username AWS \
    --password-stdin \
    ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
```

Tag:

```bash
docker tag \
  banking-app:v1 \
  ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/banking-app:v1
```

Push:

```bash
docker push \
  ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/banking-app:v1
```

The ECR repository must already exist, and the authenticated AWS identity must have the necessary permissions.

For your restricted EC2-only training IAM users, this exercise may require trainer credentials or separately authorized ECR permissions.

---

# Part 26 — Docker with GitHub Actions

## 131. Container CI/CD architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Actions
    │
    ├── Run Unit Tests
    ├── Build Docker Image
    ├── Start Test Container
    ├── Execute Health Check
    ├── Scan Image
    └── Publish Image
             │
             ▼
        Container Registry
             │
             ▼
        Deployment Target
```

---

## 132. Example Docker CI workflow

Create:

```text
.github/workflows/docker-ci.yaml
```

```yaml
name: Docker CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  container-test:
    runs-on: ubuntu-24.04

    timeout-minutes: 15

    steps:
      - name: Checkout
        uses: actions/checkout@v4

        with:
          persist-credentials: false

      - name: Build image
        run: |
          docker build -t banking-app:"$GITHUB_SHA" .

      - name: Start container
        run: |
          docker run -d \
            --name banking-test \
            -p 127.0.0.1:5000:5000 \
            banking-app:"$GITHUB_SHA"

      - name: Verify application
        run: |
          curl --fail \
            --retry 10 \
            --retry-delay 2 \
            --retry-connrefused \
            http://127.0.0.1:5000/health

      - name: Inspect logs
        if: failure()
        run: docker logs banking-test || true

      - name: Cleanup
        if: always()
        run: docker rm -f banking-test || true
```

This workflow builds the container image and verifies that the application starts successfully.

A production pipeline should additionally include unit tests, dependency scanning, image scanning, provenance, registry publishing and controlled deployment.

---

# Part 27 — Docker and Kubernetes

## 133. Does Kubernetes use Docker?

Kubernetes can run images built using Docker without requiring Docker Engine on the worker nodes.

```text
Developer
    │
    ▼
Docker Build
    │
    ▼
OCI-compatible Container Image
    │
    ▼
Container Registry
    │
    ▼
Kubernetes Worker Node
    │
    ▼
containerd
    │
    ▼
OCI Runtime
    │
    ▼
Container
```

Docker and Kubernetes-compatible runtimes use standardized container image formats.

The removal of dockershim from Kubernetes 1.24 did not make Docker-built images incompatible with Kubernetes.

---

## 134. Docker commands vs Kubernetes commands

| Docker | Kubernetes | Purpose |
|---|---|---|
| `docker run` | `kubectl run` or workload manifests | Start workloads |
| `docker ps` | `kubectl get pods` | List workloads |
| `docker logs` | `kubectl logs` | Read logs |
| `docker exec` | `kubectl exec` | Execute commands |
| `docker inspect` | `kubectl describe` / `get -o yaml` | Inspect configuration |
| `docker stats` | `kubectl top` | Resource metrics |
| `docker rm` | `kubectl delete` | Remove resources |
| Docker volume | Kubernetes PV/PVC | Persistent storage |
| Docker health check | Kubernetes probes | Health management |
| Docker restart policy | Pod restart policy and controllers | Recovery |
| Docker Compose | Kubernetes manifests and related tooling | Multi-service definition |

These are conceptual equivalents, not exact one-to-one implementations.

---

## 135. Inspect containers on a Kubernetes worker

For a kubeadm cluster using containerd:

```bash
sudo crictl ps
```

Include stopped containers:

```bash
sudo crictl ps -a
```

List images:

```bash
sudo crictl images
```

Inspect containerd namespaces:

```bash
sudo ctr namespaces ls
```

List Kubernetes-managed containers:

```bash
sudo ctr -n k8s.io containers ls
```

List running tasks:

```bash
sudo ctr -n k8s.io tasks ls
```

List images:

```bash
sudo ctr -n k8s.io images ls
```

`crictl` is generally preferable for Kubernetes runtime troubleshooting because it communicates through the CRI interface.

Avoid manually deleting Kubernetes-managed containers using low-level runtime commands during normal operation. Kubernetes controllers and kubelet manage their lifecycle.

---

# Part 28 — Docker Monitoring for SRE

## 136. Docker monitoring architecture

```text
Docker Host
│
├── Linux Host Metrics
│        └── Node Exporter
│
├── Container Metrics
│        └── cAdvisor
│
├── Application Metrics
│        └── Prometheus Client Library
│
└── Application Logs
         └── Grafana Alloy / Fluent Bit
                   │
          ┌────────┴────────┐
          ▼                 ▼
      Prometheus           Loki
          │                 │
          └────────┬────────┘
                   ▼
                 Grafana
```

---

## 137. What should an SRE monitor?

| Metric | Possible problem |
|---|---|
| Container CPU usage | CPU saturation |
| CPU throttling | CPU limit too restrictive |
| Memory usage | Memory leak |
| OOM events | Memory limit exceeded |
| Restart count | Application instability |
| Container health | Application failure |
| Disk usage | Storage exhaustion |
| Inode usage | Excessive file creation |
| Network traffic | Connectivity or load problems |
| Application error rate | Application failure |
| Request latency | Performance degradation |
| P99 latency | Slow requests affecting users |
| Database connection usage | Database saturation |

Container metrics tell you about the execution environment.

Application metrics tell you whether the application is delivering the expected service.

Both are necessary for SRE.

---

# Part 29 — Docker Troubleshooting

## 138. General troubleshooting workflow

```text
Application Failure
       │
       ▼
Is container running?
       │
       ▼
Is main process healthy?
       │
       ▼
Check logs
       │
       ▼
Check CPU and memory
       │
       ▼
Check networking
       │
       ▼
Check filesystem and permissions
       │
       ▼
Check dependencies and database
       │
       ▼
Identify root cause
```

---

## 139. Scenario 1 — Cannot connect to Docker daemon

Error:

```text
Cannot connect to the Docker daemon
```

Investigate:

```bash
sudo systemctl status docker
```

```bash
ls -l /var/run/docker.sock
```

```bash
id
```

```bash
docker context ls
```

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Possible causes:

| Cause | Explanation |
|---|---|
| Docker service stopped | Daemon unavailable |
| Socket permission | User cannot access API |
| Incorrect Docker context | CLI targets wrong daemon |
| Invalid daemon configuration | Service startup failure |
| Runtime problem | containerd unavailable |

---

## 140. Scenario 2 — Container exits immediately

Check:

```bash
docker ps -a
```

```bash
docker logs CONTAINER
```

```bash
docker inspect \
  --format '{{.State.ExitCode}}' \
  CONTAINER
```

Common exit codes:

| Code | Common meaning |
|---:|---|
| 0 | Successful process completion |
| 1 | General application failure |
| 126 | Command cannot be executed |
| 127 | Command not found |
| 137 | Process received SIGKILL, possibly OOM |
| 139 | Segmentation fault |
| 143 | Process terminated by SIGTERM |

Exit code 137 alone does not prove an out-of-memory event.

Check:

```bash
docker inspect \
  --format '{{.State.OOMKilled}}' \
  CONTAINER
```

---

## 141. Scenario 3 — Port already allocated

Error:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Investigate:

```bash
docker ps
```

```bash
sudo ss -lntp
```

Filter:

```bash
sudo ss -lntp 'sport = :8080'
```

| Flag | Purpose |
|---|---|
| `-l` | Listening sockets |
| `-n` | Numerical addresses and ports |
| `-t` | TCP sockets |
| `-p` | Associated processes |

Choose another host port or safely stop the conflicting service.

---

## 142. Scenario 4 — Application inaccessible externally

Check the container:

```bash
docker ps
```

Check port publishing:

```bash
docker port CONTAINER
```

Test locally:

```bash
curl -v http://localhost:8080
```

Inspect host listening sockets:

```bash
sudo ss -lntp
```

Check AWS security groups, routing and host firewall configuration.

Also verify that the application listens on:

```text
0.0.0.0
```

inside the container when external container-network access is required.

An application bound only to container loopback may not be reachable through published ports.

---

## 143. Scenario 5 — Container cannot connect to database

Inspect networks:

```bash
docker network ls
```

```bash
docker network inspect oracle-network
```

Verify both containers are attached to the intended network.

From a temporary diagnostic container:

```bash
docker run --rm \
  --network oracle-network \
  alpine \
  nslookup oracle-db
```

Test TCP connectivity:

```bash
docker run --rm \
  --network oracle-network \
  alpine \
  nc -vz -w 5 oracle-db 1521
```

Possible Oracle-related failures:

| Error | Likely investigation |
|---|---|
| Connection refused | Listener unavailable or incorrect port |
| Connection timeout | Networking or firewall |
| Name resolution failure | Docker network or DNS |
| ORA-01017 | Invalid database credentials |
| ORA-12514 | Listener does not recognize requested service |
| ORA-01031 | Insufficient database privileges |

A successful TCP connection proves only that a network connection can be established, not that database authentication or SQL authorization will succeed.

---

## 144. Scenario 6 — Container out of memory

Check:

```bash
docker stats --no-stream
```

```bash
docker inspect \
  --format '{{.State.OOMKilled}}' \
  CONTAINER
```

Check kernel logs:

```bash
sudo journalctl -k --since "30 minutes ago" |
  grep -Ei 'oom|out of memory|killed process'
```

Inspect configured memory limit:

```bash
docker inspect \
  --format '{{.HostConfig.Memory}}' \
  CONTAINER
```

Possible solutions include fixing memory leaks, adjusting application worker counts, increasing appropriate resource limits or selecting a larger host.

Increasing memory alone may only postpone a memory leak.

---

## 145. Scenario 7 — Docker disk full

Error:

```text
No space left on device
```

Investigate:

```bash
df -h
```

```bash
df -i
```

```bash
docker system df -v
```

```bash
docker ps -a --size
```

```bash
sudo du -h --max-depth=1 /var/lib/docker |
  sort -hr
```

Potential causes include accumulated images, build cache, container logs, stopped containers and database volumes.

Do not directly delete Docker internal storage directories.

---

## 146. Scenario 8 — Permission denied

Investigate container identity:

```bash
docker exec CONTAINER id
```

Inspect mounts:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  CONTAINER
```

Inspect host permissions:

```bash
ls -ln /path/to/directory
```

```bash
namei -l /path/to/directory
```

`namei -l` displays permissions and ownership for each component of a path.

Check security policies:

```bash
sudo aa-status
```

```bash
sudo journalctl -k -n 100
```

Identify whether the problem originates from UID/GID permissions, read-only mounts, capabilities or mandatory access controls.

---

## 147. Scenario 9 — Image pull fails

Possible errors:

```text
pull access denied
manifest unknown
no matching manifest
TLS handshake timeout
```

Investigate:

```bash
docker image ls
```

```bash
docker login
```

```bash
docker buildx imagetools inspect IMAGE:TAG
```

Check:

| Cause | Explanation |
|---|---|
| Incorrect tag | Image version unavailable |
| Private repository | Authentication required |
| Registry authorization | Insufficient permissions |
| CPU architecture | Image incompatible with host |
| Network failure | Registry unreachable |
| Certificate issue | TLS trust problem |

---

## 148. Scenario 10 — Architecture mismatch

A container image built for one CPU architecture may not run natively on another.

```text
linux/amd64
linux/arm64
```

Check host architecture:

```bash
uname -m
```

Inspect image:

```bash
docker image inspect \
  --format '{{.Architecture}}' \
  IMAGE
```

Build a multi-platform image using an appropriately configured builder:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t REGISTRY/IMAGE:TAG \
  --push .
```

Cross-platform builds may require emulation or native build nodes.

---

# Part 30 — Docker Cleanup and Maintenance

## 149. Docker cleanup commands

| Command | Removes |
|---|---|
| `docker container prune` | Stopped containers |
| `docker image prune` | Dangling images by default |
| `docker image prune -a` | Images not associated with containers |
| `docker network prune` | Unused networks |
| `docker builder prune` | Eligible build cache |
| `docker volume prune` | Eligible unused volumes |
| `docker system prune` | Multiple categories of unused resources |

Inspect first:

```bash
docker system df -v
```

List stopped containers:

```bash
docker ps -a
```

List volumes:

```bash
docker volume ls
```

List images:

```bash
docker image ls
```

Avoid indiscriminate pruning on production hosts, particularly commands that include volume removal.

An unused database volume can still contain important business data.

---

## 150. Docker backup and recovery

Different Docker resources require different backup approaches.

| Resource | Backup strategy |
|---|---|
| Dockerfile | Git repository |
| Compose file | Git repository |
| Container image | Registry |
| Application configuration | Version control or configuration management |
| Secrets | Secrets manager and recovery policy |
| Database volume | Database-consistent backup |
| Ordinary file volume | Filesystem backup or snapshot |
| Application logs | Centralized logging |

`docker commit` can create an image from container filesystem changes, but it is not a replacement for reproducible Dockerfiles or persistent-volume backups.

---

# Part 31 — Docker vs Alternative Container Technologies

## 151. Docker vs Podman

| Feature | Docker | Podman |
|---|---|---|
| Architecture | Commonly daemon-based | Daemonless-oriented |
| Rootless support | Yes | Yes |
| OCI images | Yes | Yes |
| CLI compatibility | Native Docker CLI | Similar commands |
| Compose support | Docker Compose | Supported through appropriate integrations |
| Common environment | General development and CI/CD | Linux and security-oriented environments |
| Kubernetes integration | Through compatible images and runtimes | Kubernetes-oriented tooling available |

Podman is a strong alternative when daemonless and rootless workflows are important.

---

## 152. Docker vs other container tools

| Technology | Primary responsibility |
|---|---|
| Docker | Container development and execution platform |
| Podman | OCI container and pod management |
| containerd | Container runtime service |
| CRI-O | Kubernetes-oriented container runtime |
| Buildah | OCI image building |
| Skopeo | Image inspection and registry operations |
| BuildKit | Advanced image building |
| nerdctl | Docker-like containerd CLI |
| runc | Low-level OCI runtime |
| crun | Alternative OCI runtime |
| gVisor | Additional container sandboxing |
| Kata Containers | VM-backed container isolation |
| LXC | System container management |
| Kubernetes | Container orchestration |

---

## 153. Docker Compose vs Kubernetes

| Feature | Docker Compose | Kubernetes |
|---|---|---|
| Primary use | Multi-container applications | Container orchestration |
| Typical deployment | Single host | Multi-node cluster |
| Setup complexity | Lower | Higher |
| Service discovery | Docker DNS | Kubernetes Services and DNS |
| Automatic rescheduling | Limited | Built-in controllers |
| Rolling deployments | Limited | Built-in workload support |
| Horizontal autoscaling | Not built-in like Kubernetes | Supported |
| Persistent storage | Docker volumes | PV/PVC and CSI |
| Network policies | Limited | Supported with appropriate CNI |
| High availability | Requires external design | Supported through cluster architecture |

Docker Compose is excellent for training, development, integration testing and many single-host applications.

Kubernetes is more suitable when you require multi-node scheduling, workload reconciliation, scaling and sophisticated deployment management.

---

# Part 32 — Complete Production Architecture

## 154. Banking application architecture using Docker

```text
                    DEVELOPERS
                         │
                         ▼
                  GitHub Repository
                         │
                         ▼
                  GitHub Actions CI
             ┌─────────────────────────┐
             │ Unit Tests              │
             │ Docker Build            │
             │ Vulnerability Scan      │
             │ Integration Tests       │
             │ Image Signing           │
             └────────────┬────────────┘
                          │
                          ▼
                   Amazon ECR
                          │
                          ▼
                 Deployment Platform
                          │
                          ▼
                 AWS EC2 / Kubernetes
                          │
               ┌──────────┴──────────┐
               ▼                     ▼
         Nginx Container       Application Containers
                                      │
                                      ▼
                               Oracle Database
                                      │
                                      ▼
                             Persistent Storage

                 Monitoring and Logging
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
         Prometheus      Loki        Tempo
              │           │           │
              └───────────┼───────────┘
                          ▼
                       Grafana
                          │
                          ▼
                       SRE Team
```

### Responsibility of each component

| Component | Responsibility |
|---|---|
| Git | Source version control |
| GitHub | Repository and collaboration |
| GitHub Actions | CI/CD automation |
| Dockerfile | Reproducible application packaging |
| BuildKit | Image construction |
| Docker image | Portable application package |
| Registry | Image storage and distribution |
| containerd | Container runtime management |
| Linux kernel | Isolation and resource control |
| Nginx | Reverse proxy |
| Oracle | Database |
| EBS | Persistent block storage |
| Terraform | Infrastructure provisioning |
| Ansible | Server configuration |
| Kubernetes | Workload orchestration |
| Prometheus | Metrics |
| Grafana | Visualization |
| Loki | Logs |
| Tempo | Distributed tracing |

---

# Part 33 — Recommended Docker Practical Learning Sequence

For your SRE and DevOps training, the following order progressively increases difficulty.

| Lab | Topic | Practical outcome |
|---:|---|---|
| 1 | Docker installation | Prepare Ubuntu EC2 |
| 2 | Docker architecture | Understand CLI, daemon and runtime |
| 3 | First container | Run hello-world |
| 4 | Container lifecycle | Create, start, stop and remove |
| 5 | Interactive containers | Execute Linux commands |
| 6 | Linux namespaces | Verify process isolation |
| 7 | cgroups | Understand resource control |
| 8 | Docker images | Pull, inspect and remove |
| 9 | Image layers | Understand filesystem reuse |
| 10 | Writable layers | Verify container filesystem isolation |
| 11 | Bridge networking | Understand container IPs |
| 12 | User-defined networks | Container DNS communication |
| 13 | Port publishing | Access applications |
| 14 | Host and none networks | Compare isolation |
| 15 | Named volumes | Persistent storage |
| 16 | Bind mounts | Host-container file sharing |
| 17 | Linux permissions | Resolve UID/GID problems |
| 18 | Dockerfile | Build custom image |
| 19 | Build context | Use `.dockerignore` |
| 20 | Build caching | Optimize image builds |
| 21 | Multi-stage builds | Separate build and runtime |
| 22 | Python application | Containerize a real application |
| 23 | Resource limits | Configure CPU and memory |
| 24 | Environment variables | Runtime configuration |
| 25 | Docker Compose | Multi-container application |
| 26 | Nginx reverse proxy | Service-to-service communication |
| 27 | Oracle Database | Persistent database container |
| 28 | Oracle application connection | Database networking and authentication |
| 29 | Health checks | Application health validation |
| 30 | Restart policies | Container recovery |
| 31 | Logging | Inspect and rotate logs |
| 32 | Container security | Harden application runtime |
| 33 | Container registry | Push and pull images |
| 34 | GitHub Actions | Automated image build and testing |
| 35 | Kubernetes integration | Understand containerd and CRI |
| 36 | Monitoring | Container and application metrics |
| 37 | Troubleshooting | Diagnose production-style failures |

---

# Part 34 — Docker Command Cheat Sheet

## Container management

| Command | Purpose |
|---|---|
| `docker run` | Create and start |
| `docker create` | Create container |
| `docker start` | Start existing container |
| `docker stop` | Stop container |
| `docker restart` | Restart container |
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker exec -it` | Execute interactive command |
| `docker inspect` | Detailed metadata |
| `docker logs` | Container logs |
| `docker top` | Container processes |
| `docker stats` | Resource utilization |
| `docker diff` | Writable filesystem changes |
| `docker cp` | Copy files |
| `docker rm` | Remove container |

## Image management

| Command | Purpose |
|---|---|
| `docker pull` | Download image |
| `docker push` | Upload image |
| `docker build` | Build image |
| `docker image ls` | List images |
| `docker image inspect` | Inspect image |
| `docker image history` | Image build history |
| `docker tag` | Assign additional image reference |
| `docker image rm` | Remove image |
| `docker save` | Export image archive |
| `docker load` | Import saved image archive |

## Network management

| Command | Purpose |
|---|---|
| `docker network ls` | List networks |
| `docker network create` | Create network |
| `docker network inspect` | Inspect network |
| `docker network connect` | Attach container |
| `docker network disconnect` | Detach container |
| `docker network rm` | Remove network |
| `docker port` | Published ports |

## Storage management

| Command | Purpose |
|---|---|
| `docker volume create` | Create volume |
| `docker volume ls` | List volumes |
| `docker volume inspect` | Inspect volume |
| `docker volume rm` | Remove volume |
| `docker system df` | Docker storage usage |
| `docker builder prune` | Clean eligible build cache |

## Linux troubleshooting commands

| Command | Purpose |
|---|---|
| `ps -ef` | Host process information |
| `ip address` | Network interfaces and IPs |
| `ip route` | Routing table |
| `ss -lntp` | Listening TCP sockets |
| `df -h` | Filesystem capacity |
| `df -i` | Inode usage |
| `du -sh` | Directory size |
| `lsblk` | Block storage devices |
| `free -h` | Memory information |
| `journalctl -u docker` | Docker daemon logs |
| `journalctl -k` | Kernel logs |
| `ls -ln` | Numeric file ownership |
| `namei -l` | Path permissions |
| `stat` | File metadata |
| `nsenter` | Enter selected process namespaces |

---

# Official Learning Resources

| Resource | Purpose |
|---|---|
| [Docker Documentation](https://docs.docker.com/?utm_source=chatgpt.com) | Complete Docker documentation |
| [Docker Engine Installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com) | Official installation procedure |
| [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/?utm_source=chatgpt.com) | Dockerfile instructions |
| [Docker Networking](https://docs.docker.com/engine/network/?utm_source=chatgpt.com) | Networking architecture and drivers |
| [Docker Storage](https://docs.docker.com/engine/storage/?utm_source=chatgpt.com) | Volumes, mounts and storage |
| [Docker Build](https://docs.docker.com/build/?utm_source=chatgpt.com) | BuildKit and image optimization |
| [Docker Compose](https://docs.docker.com/compose/?utm_source=chatgpt.com) | Multi-container applications |
| [Docker Security](https://docs.docker.com/engine/security/?utm_source=chatgpt.com) | Security architecture |
| [Rootless Docker](https://docs.docker.com/engine/security/rootless/?utm_source=chatgpt.com) | Unprivileged Docker execution |
| [containerd](https://containerd.io/?utm_source=chatgpt.com) | Container runtime |
| [Open Container Initiative](https://opencontainers.org/?utm_source=chatgpt.com) | Container standards |
| [Linux Namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html?utm_source=chatgpt.com) | Linux isolation internals |
| [Linux Cgroups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html?utm_source=chatgpt.com) | Linux resource management |
| [Oracle Database Container Images](https://github.com/oracle/docker-images?utm_source=chatgpt.com) | Official Oracle container build resources |
| [Oracle Free Community Container Image](https://github.com/gvenzl/oci-oracle-free?utm_source=chatgpt.com) | Oracle container lab reference |
| [Python Oracle Driver](https://python-oracledb.readthedocs.io/?utm_source=chatgpt.com) | Application-to-Oracle communication |
| [Kubernetes Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/?utm_source=chatgpt.com) | Kubernetes runtime architecture |

---

# The Most Important Concepts to Remember

```text
Docker CLI       → Accepts user commands

Docker Daemon    → Manages Docker resources

Docker Socket    → Communication interface

BuildKit         → Builds container images

containerd       → Manages container lifecycle

runc             → Creates OCI-compatible containers

Linux Kernel     → Provides actual OS-level mechanisms

Namespaces       → Isolate system resources

Cgroups          → Control and account for resource usage

OverlayFS        → Combines filesystem layers

Image            → Packaged application template

Container        → Isolated application execution instance

Registry         → Stores and distributes images

Dockerfile       → Defines image construction

Bridge           → Virtual Layer 2 networking

veth             → Connects network namespaces

Docker DNS       → Resolves container service names

NAT              → Translates network addresses

Port Publishing  → Exposes container services through host ports

Volume           → Persistent Docker-managed storage

Bind Mount       → Exposes a host path inside a container

Docker Compose   → Defines multi-container applications

Health Check     → Determines application health status

Restart Policy   → Controls container restart behavior

Kubernetes       → Orchestrates containerized workloads
```

**The fundamental skill of a Docker engineer is understanding that a container is an isolated Linux process environment, not a miniature virtual machine.**

Once you understand which processes are running, which namespaces they use, how their resources are controlled, how their filesystems are mounted, how network packets reach them and under which permissions they execute, Docker troubleshooting becomes an extension of Linux troubleshooting.

---

**Lab assumptions and limitations:** This guide is designed around your Ubuntu 24.04, AWS `us-east-1`, EC2, Oracle Database, GitHub Actions and kubeadm training environment. I have selected Python, Flask, Gunicorn and Nginx for application demonstrations. The commands and examples have not been executed against your actual EC2 instances. Image tags, dependency versions and installation procedures have not been live-verified against the latest releases. The Oracle lab also requires sufficient available memory and compatible image availability. For production use, verify supported versions, pin image digests and dependencies, and test security, storage and recovery configurations independently.
