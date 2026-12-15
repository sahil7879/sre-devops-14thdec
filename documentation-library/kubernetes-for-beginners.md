# Kubernetes — Complete Guide from Fundamentals to Production for DevOps and SRE

Kubernetes, also known as **K8s**, is an open-source container orchestration platform that automates the deployment, management, scaling, networking, recovery and lifecycle of containerized applications.

In Docker, we learned how to package applications into images, execute containers, configure networking, manage persistent storage and troubleshoot application failures.

Kubernetes takes these concepts further by managing containerized applications across multiple machines.

To understand Kubernetes properly, we will cover not only `kubectl` commands and YAML files but also what happens internally, how components communicate, how networking works, how applications are scheduled, how storage is provisioned and how Kubernetes recovers from failures.

We will use the following environment and examples throughout this guide:

| Component | Technology |
|---|---|
| Cloud provider | AWS |
| Operating system | Ubuntu 24.04 |
| Kubernetes installation | kubeadm |
| Container runtime | containerd |
| Container image building | Docker |
| Application | Python banking application |
| Database | Oracle Database |
| CI/CD | GitHub Actions |
| Infrastructure provisioning | Terraform |
| Configuration management | Ansible |
| Monitoring | Prometheus and Grafana |
| Logging | Grafana Alloy and Loki |

---

# Part 1 — Why Do We Need Kubernetes?

## 1. Understanding the limitations of Docker

Suppose we have deployed a banking application using Docker on an EC2 instance.

```text
AWS EC2 Instance
│
├── Ubuntu
├── Linux Kernel
├── Docker Engine
│
├── Nginx Container
├── Banking Application Container
├── Payment Application Container
└── Oracle Database Container
```

This architecture works for a small application.

However, suppose the bank starts receiving millions of requests every day.

We now require:

- Multiple application instances.
- Multiple servers.
- Load balancing between application instances.
- Automatic application recovery.
- Automatic scaling.
- Application updates without unnecessary downtime.
- Centralized configuration and secret management.
- Persistent storage management.
- Monitoring across multiple machines.

Docker Engine alone does not provide a complete multi-node orchestration platform.

---

## 2. Problems Kubernetes solves

| Problem | Kubernetes solution |
|---|---|
| Application container crashes | Container restart policies |
| Entire server fails | Workload replacement on healthy nodes |
| Increased customer traffic | Horizontal Pod Autoscaler |
| Uneven workload distribution | Kubernetes Scheduler |
| Application IP changes | Services and DNS |
| Application updates | Rolling deployments |
| Failed application release | Deployment rollback |
| Configuration management | ConfigMaps |
| Credential management | Secrets and external secret integrations |
| Persistent database storage | PersistentVolumes and PVCs |
| Network access restrictions | NetworkPolicies |
| Resource contention | Requests, limits and scheduling |
| Multiple application teams | Namespaces and RBAC |

Kubernetes continuously works to maintain the desired application state.

---

## 3. What is container orchestration?

Container orchestration means automatically coordinating the deployment and operation of multiple containerized workloads.

```text
Container Orchestration
│
├── Deployment
├── Scheduling
├── Networking
├── Service Discovery
├── Load Balancing
├── Scaling
├── Failure Recovery
├── Configuration
├── Security
└── Storage
```

Kubernetes is responsible for coordinating these activities across a cluster.

---

## 4. Docker vs Docker Compose vs Kubernetes

| Feature | Docker | Docker Compose | Kubernetes |
|---|---|---|---|
| Run containers | Yes | Yes | Through container runtime |
| Build images | Yes | Through Docker Build | No |
| Multi-container applications | Manual | Yes | Yes |
| Multi-node scheduling | No | Normally no | Yes |
| Automatic workload replacement | Limited | Limited | Yes |
| Horizontal autoscaling | No | No native equivalent | Yes |
| Service discovery | Docker networking | Compose DNS | Kubernetes DNS |
| Rolling deployments | Manual | Limited | Yes |
| Storage orchestration | Volumes | Volumes | PV, PVC and CSI |
| Network policies | Limited | Limited | Yes, with supporting CNI |
| Complexity | Low | Medium | High |

Docker and Kubernetes are complementary technologies.

```text
Docker builds the application image.

Kubernetes manages the application workload.
```

---

# Part 2 — Kubernetes Cluster Architecture

## 5. What is a Kubernetes cluster?

A Kubernetes cluster is a collection of machines working together to run containerized applications.

Each machine participating in the cluster is called a **node**.

```text
Kubernetes Cluster
│
├── Control Plane Node
│
├── Worker Node 1
│   ├── Banking Application
│   └── Payment Application
│
├── Worker Node 2
│   ├── Banking Application
│   └── Notification Application
│
└── Worker Node 3
    ├── Banking Application
    └── Reporting Application
```

Nodes can be physical servers, virtual machines, cloud instances or other supported compute environments.

---

## 6. Control plane vs worker nodes

| Component | Control plane | Worker node |
|---|---|---|
| Primary responsibility | Manage cluster | Execute workloads |
| API Server | Yes | Normally no |
| etcd | Commonly yes | Normally no |
| Scheduler | Yes | No |
| Controller Manager | Yes | No |
| kubelet | Yes in kubeadm setups | Yes |
| Container runtime | Yes in kubeadm setups | Yes |
| Application Pods | Normally restricted | Yes |

The control plane is responsible for making cluster-level decisions.

Worker nodes execute the applications.

---

## 7. Complete Kubernetes architecture

```text
                  Developer / DevOps Engineer
                              │
                              ▼
                           kubectl
                              │
                              │ HTTPS
                              ▼
┌──────────────────────────────────────────────────────┐
│                    CONTROL PLANE                     │
│                                                      │
│                   kube-apiserver                     │
│                   /      │      \                    │
│                  /       │       \                   │
│               etcd   Scheduler   Controller Manager  │
│                                                      │
└──────────────────────────┬───────────────────────────┘
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
┌─────────────────────────┐  ┌─────────────────────────┐
│      WORKER NODE 1      │  │      WORKER NODE 2      │
│                         │  │                         │
│        kubelet          │  │        kubelet          │
│           │             │  │           │             │
│       containerd        │  │       containerd        │
│           │             │  │           │             │
│          runc           │  │          runc           │
│           │             │  │           │             │
│     ┌─────┴─────┐       │  │     ┌─────┴─────┐       │
│     │ Pod A     │       │  │     │ Pod C     │       │
│     │ Pod B     │       │  │     │ Pod D     │       │
│     └───────────┘       │  │     └───────────┘       │
│                         │  │                         │
│  kube-proxy / CNI       │  │  kube-proxy / CNI       │
└─────────────────────────┘  └─────────────────────────┘
```

Some networking implementations replace kube-proxy with an alternative service dataplane.

---

# Part 3 — Control Plane Components

## 8. kube-apiserver

The Kubernetes API Server is the central communication interface of Kubernetes.

Almost every Kubernetes operation communicates with the API Server.

For example:

```bash
kubectl get pods
```

The communication is:

```text
kubectl
   │
   │ HTTPS Request
   ▼
kube-apiserver
   │
   ▼
Authentication
   │
   ▼
Authorization
   │
   ▼
API Processing
   │
   ▼
Return Pod Information
```

When creating or modifying resources, applicable admission controls are also evaluated.

### API Server responsibilities

| Responsibility | Explanation |
|---|---|
| Authentication | Identify the requesting user or component |
| Authorization | Determine whether the action is permitted |
| Admission control | Validate or modify applicable resource requests |
| API validation | Check resource structure and constraints |
| State management | Persist Kubernetes resource state |
| Communication | Provide APIs to cluster components |

The standard kubeadm API Server port is:

```text
TCP 6443
```

---

## 9. etcd

etcd is a distributed key-value database used to store Kubernetes cluster state.

```text
etcd
│
├── Pod definitions
├── Deployment definitions
├── Service definitions
├── ConfigMaps
├── Secrets
├── Node information
├── RBAC configuration
└── Other Kubernetes API resources
```

Suppose you execute:

```bash
kubectl create deployment banking-app --image=nginx --replicas=3
```

The desired Deployment configuration is stored through the API Server in etcd.

Conceptually:

```text
Resource: Deployment
Name: banking-app
Desired replicas: 3
Image: nginx
```

### What etcd does not normally store

etcd does not store:

- Container image layers.
- Oracle customer transaction records.
- Application log files.
- PersistentVolume file contents.
- Container filesystem contents.

Those belong to separate storage systems.

### etcd ports

| Port | Purpose |
|---|---|
| TCP 2379 | Client communication |
| TCP 2380 | Communication between etcd members |

These ports should not be exposed publicly.

---

## 10. kube-scheduler

The Scheduler determines which node should run a newly created Pod.

Suppose we have three worker nodes.

| Node | Available CPU | Available memory |
|---|---:|---:|
| Worker 1 | 500m | 512 MiB |
| Worker 2 | 1500m | 2 GiB |
| Worker 3 | 1000m | 1 GiB |

A new application requests:

```yaml
resources:
  requests:
    cpu: "1000m"
    memory: "1Gi"
```

Worker 1 does not have sufficient available requested resources.

The Scheduler evaluates eligible nodes and selects a suitable node according to its scheduling configuration.

```text
New Pod
   │
   ▼
Scheduler
   │
   ├── Filter unsuitable nodes
   │
   ├── Score suitable nodes
   │
   └── Bind Pod to selected node
```

### Scheduling factors

| Factor | Purpose |
|---|---|
| Resource requests | CPU and memory availability |
| Node selectors | Required node labels |
| Node affinity | Advanced node selection |
| Pod affinity | Place related Pods together |
| Pod anti-affinity | Separate selected Pods |
| Taints and tolerations | Restrict node eligibility |
| Topology spread | Distribute workloads |
| Volume topology | Ensure storage accessibility |

The Scheduler does not directly start containers.

It assigns Pods to nodes through the Kubernetes API.

---

## 11. kube-controller-manager

The Controller Manager runs multiple Kubernetes controllers.

A controller continuously compares desired state with observed state.

```text
Desired State
3 Application Pods
        │
        ▼
Controller
        │
        ▼
Observed State
2 Application Pods
        │
        ▼
Create Replacement Pod
```

### Important controllers

| Controller | Responsibility |
|---|---|
| Deployment Controller | Manage Deployment rollouts and ReplicaSets |
| ReplicaSet Controller | Maintain desired Pod count |
| Node Controller | Monitor node health |
| Job Controller | Manage completion-based workloads |
| StatefulSet Controller | Manage stateful workloads |
| DaemonSet Controller | Maintain node-specific Pods |
| EndpointSlice Controller | Maintain Service endpoint information |

This continuous reconciliation process is fundamental to Kubernetes.

---

## 12. Cloud Controller Manager

The Cloud Controller Manager integrates Kubernetes with cloud-provider functionality.

Depending on the cloud provider and installed integration, it can manage:

| Component | Example |
|---|---|
| Cloud load balancers | AWS load balancers |
| Node lifecycle integration | Cloud virtual machine information |
| Cloud routes | Provider-specific network routes |
| Node addresses | Cloud network information |

A manually installed kubeadm cluster on AWS does not automatically receive all these integrations.

You may need additional controllers and IAM permissions.

For example, an AWS Load Balancer Controller installation is separate from the basic kubeadm installation.

---

# Part 4 — Worker Node Components

## 13. kubelet

The kubelet is a node-level Kubernetes agent.

It communicates with the API Server and ensures that Pods assigned to its node are running according to their specifications.

```text
API Server
    │
    │ Assigned Pod specification
    ▼
kubelet
    │
    ├── Prepare Pod configuration
    ├── Prepare volumes
    ├── Communicate with runtime
    ├── Execute health probes
    └── Report Pod status
```

Check kubelet:

```bash
sudo systemctl status kubelet
```

View logs:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

Follow logs continuously:

```bash
sudo journalctl -u kubelet -f
```

| Flag | Meaning |
|---|---|
| `-u kubelet` | Select kubelet service |
| `-n 100` | Show latest 100 entries |
| `-f` | Follow new log entries |
| `--no-pager` | Print directly to terminal |

The standard secure kubelet API port is TCP 10250.

---

## 14. Container runtime

Kubernetes requires a container runtime compatible with the Container Runtime Interface (CRI).

Common runtimes include:

| Runtime | Purpose |
|---|---|
| containerd | General-purpose container runtime |
| CRI-O | Kubernetes-oriented container runtime |
| cri-dockerd | Adapter for Docker Engine |
| Kata Containers | Additional VM-backed workload isolation |
| gVisor | Additional application sandboxing |

For our kubeadm cluster, we use containerd.

```text
kubelet
   │
   │ CRI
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
   ▼
Container Process
```

---

## 15. What is CRI?

CRI stands for **Container Runtime Interface**.

It is the interface through which kubelet communicates with compatible container runtimes.

```text
kubelet
   │
   │ Standard CRI requests
   ▼
Container Runtime
   │
   ├── Pull image
   ├── Create Pod sandbox
   ├── Create container
   ├── Start container
   ├── Stop container
   └── Report status
```

The kubelet does not need to know every internal detail of containerd.

The runtime implements the standardized interface.

---

## 16. kube-proxy

kube-proxy helps implement Kubernetes Service networking.

Suppose a Service represents three banking application Pods.

```text
Banking Service
10.96.10.20:80
       │
       ├── Pod A: 10.244.1.10:5000
       ├── Pod B: 10.244.2.15:5000
       └── Pod C: 10.244.2.16:5000
```

kube-proxy watches Services and EndpointSlices through the API Server and configures the node's service networking rules.

Depending on Kubernetes version and configuration, implementations can use iptables, nftables or other supported mechanisms.

Some CNI implementations provide an eBPF-based replacement for kube-proxy.

### Important distinction

kube-proxy does not normally operate like an Nginx application-layer reverse proxy.

It primarily implements Service traffic forwarding at the network and transport layers.

---

## 17. CNI — Container Network Interface

CNI is a specification used by container networking implementations.

It enables the runtime and networking components to configure Pod networking.

```text
kubelet
   │
   ▼
Container Runtime
   │
   ▼
CNI Plugin
   │
   ├── Configure Pod network interface
   ├── Assign IP address
   ├── Configure routes
   └── Establish network connectivity
```

Popular Kubernetes networking solutions:

| CNI solution | Common use |
|---|---|
| Flannel | Simple cluster networking |
| Calico | Networking and NetworkPolicies |
| Cilium | eBPF networking, security and observability |
| Antrea | Kubernetes networking |
| AWS VPC CNI | Native AWS VPC networking, commonly EKS |
| Multus | Multiple network interfaces per Pod |

For a beginner kubeadm lab, Flannel is relatively simple.

For networking and security training, Calico or Cilium provides more advanced capabilities.

---

# Part 5 — Understanding Kubernetes Communication

## 18. How do Kubernetes components communicate?

| Source | Destination | Communication |
|---|---|---|
| kubectl | API Server | HTTPS REST API |
| Scheduler | API Server | Kubernetes API |
| Controller Manager | API Server | Kubernetes API |
| API Server | etcd | etcd client API |
| kubelet | API Server | HTTPS Kubernetes API |
| API Server | kubelet | HTTPS for applicable node operations |
| kubelet | containerd | CRI over Unix socket |
| Runtime | CNI plugins | CNI operations |
| Pods | Other Pods | Cluster networking |
| Pods | CoreDNS | DNS |
| kube-proxy | API Server | Watches Services and endpoints |

The API Server is the central coordination point.

The Scheduler does not normally send direct container creation commands to worker nodes.

---

## 19. What happens when we create a Deployment?

Execute:

```bash
kubectl create deployment banking-app \
  --image=nginx:alpine \
  --replicas=3
```

Internally:

```text
Step 1: kubectl sends Deployment request
                  │
                  ▼
Step 2: API Server authenticates and authorizes
                  │
                  ▼
Step 3: Deployment state persisted in etcd
                  │
                  ▼
Step 4: Deployment Controller creates ReplicaSet
                  │
                  ▼
Step 5: ReplicaSet Controller creates Pods
                  │
                  ▼
Step 6: Scheduler assigns Pods to nodes
                  │
                  ▼
Step 7: kubelet observes assigned Pods
                  │
                  ▼
Step 8: Container runtime prepares Pod sandbox
                  │
                  ▼
Step 9: CNI configures Pod networking
                  │
                  ▼
Step 10: Runtime pulls required image
                  │
                  ▼
Step 11: Runtime starts application containers
                  │
                  ▼
Step 12: kubelet reports status to API Server
```

The precise ordering of image preparation and sandbox operations can vary with runtime implementation.

---

# Part 6 — Installing Kubernetes Using kubeadm

## 20. Kubernetes installation alternatives

| Tool or platform | Best suited for |
|---|---|
| kubeadm | Learning cluster administration and self-managed clusters |
| Minikube | Local Kubernetes learning |
| kind | Local clusters and CI testing |
| k3s | Lightweight Kubernetes environments |
| MicroK8s | Compact Kubernetes installations |
| Amazon EKS | Managed Kubernetes on AWS |
| Azure AKS | Managed Kubernetes on Azure |
| Google GKE | Managed Kubernetes on GCP |
| Kubespray | Automated cluster installation using Ansible |
| OpenShift | Enterprise Kubernetes platform |

For understanding Kubernetes internals and preparing for cluster administration, kubeadm is a strong choice.

---

## 21. Recommended AWS training infrastructure

| Machine | Instance type | CPU | RAM | Storage |
|---|---|---:|---:|---:|
| Control plane | t3.medium | 2 vCPU | 4 GiB | 30 GiB |
| Worker 1 | t3.medium | 2 vCPU | 4 GiB | 25 GiB |
| Worker 2 | t3.medium | 2 vCPU | 4 GiB | 25 GiB |

Use Ubuntu 24.04 and deploy the instances in `us-east-1`.

A t3.micro is generally unsuitable for a kubeadm control plane and can be restrictive even for worker nodes.

This three-node configuration is intended for training, not production high availability.

---

## 22. Important Kubernetes network ports

| Port | Protocol | Component |
|---|---|---|
| 6443 | TCP | API Server |
| 2379–2380 | TCP | etcd |
| 10250 | TCP | kubelet |
| 10257 | TCP | Controller Manager |
| 10259 | TCP | Scheduler |
| 30000–32767 | TCP/UDP | Default NodePort range |
| 22 | TCP | SSH administration |

Additional ports depend on the CNI implementation.

For example, a VXLAN-based networking implementation may require an additional UDP port between nodes.

For AWS security groups, restrict cluster-internal communication to authorized cluster nodes. Do not expose etcd, kubelet or administrative interfaces to the entire internet.

---

## 23. Prepare hostnames

On the control plane:

```bash
sudo hostnamectl set-hostname k8s-control-plane
```

On Worker 1:

```bash
sudo hostnamectl set-hostname k8s-worker-1
```

On Worker 2:

```bash
sudo hostnamectl set-hostname k8s-worker-2
```

Verify:

```bash
hostname
```

```bash
hostnamectl
```

Unique hostnames help identify and administer cluster nodes.

---

## 24. Disable swap

For a conventional kubeadm training installation, disable swap.

```bash
sudo swapoff -a
```

Verify:

```bash
swapon --show
```

```bash
free -h
```

To prevent configured swap entries from being activated after reboot:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

```bash
sudo nano /etc/fstab
```

Comment out the applicable swap entries.

### Why disable swap?

Kubernetes uses resource requests, limits, eviction thresholds and cgroups to manage workload memory.

Swap can change memory behavior and introduce additional latency.

Modern Kubernetes supports configurable swap behavior in supported configurations, but disabling it simplifies beginner kubeadm installations.

---

## 25. Configure Linux kernel modules

Execute on all nodes:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

Load immediately:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Verify:

```bash
lsmod | grep -E 'overlay|br_netfilter'
```

### What do these modules do?

| Module | Responsibility |
|---|---|
| `overlay` | Provides OverlayFS layered filesystem support |
| `br_netfilter` | Enables applicable bridged traffic processing through netfilter |

OverlayFS is commonly used by container runtimes for image and container filesystem layers.

`br_netfilter` is commonly required by traditional bridge-based Kubernetes networking configurations.

The exact requirements depend on the selected CNI.

---

## 26. Configure Linux networking parameters

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

```bash
sysctl net.bridge.bridge-nf-call-iptables
```

### Understanding each parameter

| Parameter | Purpose |
|---|---|
| `net.ipv4.ip_forward=1` | Allow Linux to forward IPv4 packets between interfaces |
| `bridge-nf-call-iptables=1` | Enable applicable IPv4 bridged packet processing through iptables hooks |
| `bridge-nf-call-ip6tables=1` | Enable applicable IPv6 bridged packet processing |

Without appropriate IP forwarding and networking configuration, traffic between Pod networks may fail.

---

## 27. Install containerd

On all nodes:

```bash
sudo apt update
sudo apt install -y containerd
```

Create the configuration directory:

```bash
sudo mkdir -p /etc/containerd
```

Generate default configuration on a fresh installation:

```bash
containerd config default |
  sudo tee /etc/containerd/config.toml > /dev/null
```

Edit:

```bash
sudo nano /etc/containerd/config.toml
```

Locate the runc runtime options and configure:

```toml
SystemdCgroup = true
```

Also ensure the CRI plugin is not disabled.

The exact configuration section differs between containerd major versions.

Restart:

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
```

Verify:

```bash
sudo systemctl status containerd
```

```bash
containerd --version
```

### Why use systemd cgroups?

Both kubelet and containerd should use compatible cgroup management.

```text
systemd
   │
   ├── Host services
   ├── kubelet
   └── Kubernetes workload cgroups
```

On a systemd-based operating system such as Ubuntu, the systemd cgroup driver is generally recommended.

---

## 28. Install kubeadm, kubelet and kubectl

Kubernetes provides version-specific package repositories.

Choose a currently supported Kubernetes minor version from the official release information before installation.

For illustration, the following commands use a variable rather than claiming a particular version is the latest.

```bash
K8S_MINOR="v1.XX"
```

Replace `v1.XX` with the supported minor version you intend to install.

Install prerequisites:

```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl gpg
```

Create keyring directory:

```bash
sudo mkdir -p /etc/apt/keyrings
```

Download the repository signing key:

```bash
curl -fsSL \
  "https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key" |
  sudo gpg --dearmor \
  -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Configure repository:

```bash
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" |
  sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Install:

```bash
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
```

Prevent unintended upgrades:

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

Enable kubelet:

```bash
sudo systemctl enable --now kubelet
```

Verify:

```bash
kubeadm version
kubectl version --client
kubelet --version
```

Before cluster initialization or joining, kubelet may repeatedly restart because its cluster configuration has not yet been generated.

---

## 29. Initialize the control plane

Execute only on the intended control plane node.

For a Flannel-style lab network:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=CONTROL_PLANE_PRIVATE_IP \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Replace `CONTROL_PLANE_PRIVATE_IP` with the actual EC2 private IP address.

| Flag | Purpose |
|---|---|
| `--apiserver-advertise-address` | Address advertised by the API Server |
| `--pod-network-cidr` | Cluster Pod address range |
| `--cri-socket` | Container runtime communication socket |

The Pod CIDR must be compatible with the selected CNI and must not overlap with existing network ranges.

### What kubeadm init does

```text
kubeadm init
│
├── Runs preflight checks
├── Generates certificates
├── Generates kubeconfig files
├── Creates static Pod manifests
├── Initializes etcd
├── Starts API Server
├── Starts Scheduler
├── Starts Controller Manager
├── Configures cluster resources
├── Deploys core add-ons
└── Generates worker join command
```

---

## 30. Configure kubectl access

On the control plane:

```bash
mkdir -p "$HOME/.kube"
```

```bash
sudo cp -i /etc/kubernetes/admin.conf \
  "$HOME/.kube/config"
```

```bash
sudo chown "$(id -u):$(id -g)" \
  "$HOME/.kube/config"
```

### Command explanation

| Component | Meaning |
|---|---|
| `mkdir -p` | Create directory and missing parents |
| `cp -i` | Ask before overwriting an existing file |
| `id -u` | Display current numeric user ID |
| `id -g` | Display current primary group ID |
| `chown` | Change file ownership |
| `$(...)` | Shell command substitution |

Verify:

```bash
kubectl get nodes
```

The control plane may initially appear as `NotReady` until cluster networking is installed.

---

## 31. Install the CNI plugin

A CNI implementation must be installed after initializing the cluster.

For example, Flannel can be installed using its official release manifest.

The installation generally follows this pattern:

```bash
kubectl apply -f VERIFIED_CNI_RELEASE_MANIFEST
```

Use a release explicitly compatible with the installed Kubernetes version and configured Pod CIDR.

Verify:

```bash
kubectl get pods -A
```

```bash
kubectl get nodes
```

```bash
kubectl get daemonsets -A
```

Avoid installing multiple primary CNI solutions simultaneously unless the networking architecture specifically requires it.

---

## 32. Join worker nodes

The `kubeadm init` command provides a worker join command similar to:

```bash
sudo kubeadm join CONTROL_PLANE_PRIVATE_IP:6443 \
  --token BOOTSTRAP_TOKEN \
  --discovery-token-ca-cert-hash sha256:CA_HASH
```

Execute the actual generated command on each worker node.

If the original token has expired, generate a new join command on the control plane:

```bash
sudo kubeadm token create --print-join-command
```

Verify:

```bash
kubectl get nodes -o wide
```

Expected structure:

```text
NAME                STATUS   ROLES
k8s-control-plane   Ready    control-plane
k8s-worker-1        Ready    <none>
k8s-worker-2        Ready    <none>
```

A worker node does not require an explicit `worker` role label to run workloads.

---

# Part 7 — Kubernetes Configuration Files and Directories

## 33. Important directories

| Path | Purpose |
|---|---|
| `/etc/kubernetes/` | Kubernetes configuration |
| `/etc/kubernetes/manifests/` | Control plane static Pod manifests |
| `/etc/kubernetes/pki/` | Kubernetes certificates and keys |
| `/etc/kubernetes/admin.conf` | Administrative kubeconfig |
| `/etc/kubernetes/kubelet.conf` | kubelet API credentials and configuration |
| `/var/lib/kubelet/` | kubelet working directory |
| `/var/lib/kubelet/config.yaml` | kubelet configuration |
| `/var/lib/etcd/` | Default stacked etcd data directory |
| `/etc/containerd/config.toml` | containerd configuration |
| `/etc/cni/net.d/` | CNI configuration |
| `/opt/cni/bin/` | Common CNI binary directory |
| `/var/lib/containerd/` | Common containerd data directory |
| `/var/log/pods/` | Pod log files |
| `/var/log/containers/` | Common container log symlinks |

Actual paths can differ with installation and configuration.

---

## 34. Static Pods

In a kubeadm cluster, important control plane components normally run as static Pods.

```bash
sudo ls -l /etc/kubernetes/manifests/
```

Typical files:

```text
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
```

The kubelet monitors this directory.

```text
Static Pod Manifest
         │
         ▼
       kubelet
         │
         ▼
Container Runtime
         │
         ▼
Control Plane Container
```

Unlike ordinary Pods, static Pods are managed directly by kubelet rather than created through normal Kubernetes workload controllers.

Changing these manifests can restart critical cluster components.

---

## 35. Kubernetes kubeconfig

A kubeconfig file tells kubectl:

- Which cluster to connect to.
- Which API Server address to use.
- Which credentials to use.
- Which namespace and context to select.

Conceptually:

```yaml
clusters:
  - name: training-cluster

users:
  - name: training-admin

contexts:
  - name: training-context
    context:
      cluster: training-cluster
      user: training-admin
      namespace: default

current-context: training-context
```

Commands:

```bash
kubectl config get-contexts
```

```bash
kubectl config current-context
```

```bash
kubectl config view
```

```bash
kubectl config use-context training-context
```

Always verify the current context before modifying or deleting resources, particularly when managing both development and production clusters.

---

# Part 8 — Kubernetes Objects and YAML

## 36. What is a Kubernetes object?

A Kubernetes object represents a resource or desired configuration in the cluster.

Examples:

| Object | Responsibility |
|---|---|
| Pod | Application execution unit |
| Deployment | Stateless application management |
| ReplicaSet | Maintain Pod replicas |
| Service | Stable network access |
| Namespace | Logical resource organization |
| ConfigMap | Non-sensitive configuration |
| Secret | Sensitive configuration |
| StatefulSet | Stateful workload management |
| DaemonSet | Node-specific workload management |
| Job | Completion-based workload |
| CronJob | Scheduled workload |
| PersistentVolume | Persistent storage resource |
| PersistentVolumeClaim | Storage request |
| NetworkPolicy | Network access policy |
| Ingress | HTTP/HTTPS routing configuration |

---

## 37. Kubernetes YAML structure

Most Kubernetes resource manifests contain:

```yaml
apiVersion: v1

kind: Pod

metadata:
  name: banking-pod

spec:
  containers:
    - name: nginx
      image: nginx:alpine
```

| Field | Meaning |
|---|---|
| `apiVersion` | API group and version |
| `kind` | Resource type |
| `metadata` | Name, labels, annotations and other metadata |
| `spec` | Desired configuration |
| `status` | Observed state, generally managed by Kubernetes |

The `spec` describes what you want.

The `status` describes what Kubernetes currently observes.

---

## 38. Imperative vs declarative commands

### Imperative

Tell Kubernetes what operation to perform.

```bash
kubectl run banking-pod --image=nginx:alpine
```

### Declarative

Define the desired state in YAML.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: banking-pod
spec:
  containers:
    - name: nginx
      image: nginx:alpine
```

Apply:

```bash
kubectl apply -f pod.yaml
```

| Feature | Imperative | Declarative |
|---|---|---|
| Quick testing | Excellent | Good |
| Version control | Less convenient | Excellent |
| Repeatable deployment | Limited | Excellent |
| Production management | Less preferred | Preferred |
| GitOps | Limited | Fundamental |

---

## 39. Generate YAML using kubectl

```bash
kubectl run banking-pod \
  --image=nginx:alpine \
  --dry-run=client \
  -o yaml > pod.yaml
```

| Flag | Purpose |
|---|---|
| `--dry-run=client` | Generate locally without creating the resource |
| `-o yaml` | Display YAML output |
| `>` | Redirect output to a file |

Generate a Deployment:

```bash
kubectl create deployment banking-app \
  --image=nginx:alpine \
  --replicas=3 \
  --dry-run=client \
  -o yaml > deployment.yaml
```

This is particularly useful during Kubernetes administration exercises and CKA preparation.

---

# Part 9 — Pods in Detail

## 40. What is a Pod?

A Pod is the smallest deployable execution unit in Kubernetes.

A Pod contains one or more containers.

```text
Worker Node
│
└── Pod
    │
    ├── Application Container
    ├── Supporting Container
    ├── Shared Network Namespace
    └── Configured Shared Volumes
```

Kubernetes schedules Pods, not individual application containers independently.

---

## 41. Pod vs Docker container

| Feature | Docker container | Kubernetes Pod |
|---|---|---|
| Execution unit | Container | One or more containers |
| IP address | Usually container-specific | Pod-specific |
| Shared localhost | Not by default | Yes, among Pod containers |
| Scheduling | Docker host | Kubernetes node |
| Health management | Docker health check | Kubernetes probes |
| Lifecycle management | Docker Engine | kubelet and controllers |
| Storage sharing | Explicit mounts | Explicit Pod volumes |

---

## 42. Create your first Pod

```bash
kubectl run first-pod --image=nginx:alpine
```

Verify:

```bash
kubectl get pods
```

Detailed information:

```bash
kubectl get pods -o wide
```

```bash
kubectl describe pod first-pod
```

Logs:

```bash
kubectl logs first-pod
```

Access shell:

```bash
kubectl exec -it first-pod -- sh
```

Inside the container:

```bash
hostname
```

```bash
ip address
```

```bash
cat /etc/os-release
```

Exit:

```bash
exit
```

Cleanup:

```bash
kubectl delete pod first-pod
```

---

## 43. Create a Pod using YAML

Create `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: banking-pod
  labels:
    app: banking

spec:
  containers:
    - name: web
      image: nginx:alpine

      ports:
        - containerPort: 80
```

Apply:

```bash
kubectl apply -f pod.yaml
```

Verify:

```bash
kubectl get pod banking-pod -o wide
```

`containerPort` documents the intended container port and supports applicable named-port references.

It does not automatically expose the application outside the Pod.

---

## 44. Pod lifecycle

| Phase | Meaning |
|---|---|
| Pending | Accepted but not fully started |
| Running | Pod assigned and at least one applicable container running or starting/restarting |
| Succeeded | All containers completed successfully and will not restart |
| Failed | Containers terminated and at least one failed |
| Unknown | Pod state could not be obtained |

Common displayed container or Pod status reasons:

| Status | Meaning |
|---|---|
| ContainerCreating | Runtime preparing the container |
| ImagePullBackOff | Repeated image download failure |
| ErrImagePull | Image download error |
| CrashLoopBackOff | Repeated container failures |
| OOMKilled | Container killed due to memory conditions |
| Terminating | Resource deletion in progress |
| CreateContainerConfigError | Container configuration problem |

`CrashLoopBackOff` and `ImagePullBackOff` are not formal Pod phases. They are commonly displayed waiting reasons.

---

## 45. What is a Pod sandbox?

The runtime creates a Pod sandbox to establish the execution environment shared by Pod containers.

In common Linux implementations, an infrastructure or pause container helps maintain shared namespaces.

```text
Pod Sandbox
│
├── Network Namespace
│   ├── Pod IP
│   ├── eth0
│   └── localhost
│
├── Application Container
└── Supporting Container
```

If an application container restarts, the Pod sandbox and Pod IP can remain unchanged.

If the entire Pod is replaced, the new Pod may receive a different IP address.

---

## 46. Multi-container Pods

Containers within the same Pod normally share the network namespace.

```text
Pod IP: 10.244.1.10
│
├── Nginx Container
│   └── Port 80
│
└── Supporting Container
    └── Can access localhost:80
```

Unlike two ordinary Docker containers, containers in the same Kubernetes Pod can communicate through `localhost`.

They cannot independently bind the same IP and port combination.

### Multi-container design patterns

| Pattern | Purpose |
|---|---|
| Sidecar | Support the main application |
| Ambassador | Handle communication with external systems |
| Adapter | Transform application output |
| Init container | Perform initialization before application startup |

---

## 47. Practical lab — Multi-container Pod

Create `multi-container.yaml`:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: multi-container-demo

spec:
  containers:
    - name: web
      image: nginx:alpine

    - name: client
      image: busybox:1.36
      command:
        - sh
        - -c
        - sleep 3600
```

Apply:

```bash
kubectl apply -f multi-container.yaml
```

Access Nginx from the BusyBox container:

```bash
kubectl exec multi-container-demo \
  -c client -- wget -qO- http://localhost
```

| Flag | Purpose |
|---|---|
| `-c client` | Select the container named client |
| `--` | Separate kubectl options from container command |
| `wget -q` | Quiet output |
| `-O-` | Write downloaded content to standard output |

Cleanup:

```bash
kubectl delete -f multi-container.yaml
```

---

# Part 10 — Labels, Selectors and Annotations

## 48. Labels

Labels are key-value pairs attached to Kubernetes resources.

```yaml
metadata:
  labels:
    app: banking
    environment: production
    tier: backend
    version: v1
```

Labels help Kubernetes organize and select resources.

```bash
kubectl get pods --show-labels
```

Filter:

```bash
kubectl get pods -l app=banking
```

Multiple conditions:

```bash
kubectl get pods -l app=banking,tier=backend
```

Add a label:

```bash
kubectl label pod banking-pod environment=development
```

Remove a label:

```bash
kubectl label pod banking-pod environment-
```

---

## 49. Selectors

Selectors identify resources based on labels.

A Service might use:

```yaml
selector:
  app: banking
```

A Deployment might use:

```yaml
selector:
  matchLabels:
    app: banking
```

```text
Service Selector: app=banking
          │
          ├── Pod A: app=banking
          ├── Pod B: app=banking
          └── Pod C: app=banking

Pod D: app=insurance → Not selected
```

Incorrect labels and selectors are a common cause of Kubernetes networking failures.

---

## 50. Annotations

Annotations provide additional resource metadata.

```yaml
metadata:
  annotations:
    owner: platform-team
    description: Banking application
```

| Feature | Labels | Annotations |
|---|---|---|
| Resource selection | Yes | No |
| Grouping | Yes | Not normally |
| Additional metadata | Limited | Yes |
| Controller-specific configuration | Sometimes | Common |
| Long descriptive values | Restricted | More suitable |

---

# Part 11 — ReplicaSets and Deployments

## 51. Why not create standalone Pods in production?

Suppose a standalone Pod is deleted.

```bash
kubectl delete pod banking-pod
```

It is gone.

No Deployment or ReplicaSet exists to recreate it.

Although kubelet can restart containers according to Pod restart policy, a standalone Pod is not automatically replaced on another node simply because its original node fails.

Controllers solve this problem.

---

## 52. ReplicaSet

A ReplicaSet maintains the desired number of matching Pods.

```text
ReplicaSet
Desired replicas: 3
│
├── Pod A
├── Pod B
└── Pod C
```

If Pod B is deleted:

```text
ReplicaSet observes only 2 Pods
             │
             ▼
Creates replacement Pod
```

---

## 53. ReplicaSet YAML

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: banking-rs

spec:
  replicas: 3

  selector:
    matchLabels:
      app: banking-rs

  template:
    metadata:
      labels:
        app: banking-rs

    spec:
      containers:
        - name: web
          image: nginx:alpine
```

Apply:

```bash
kubectl apply -f replicaset.yaml
```

Verify:

```bash
kubectl get rs
```

```bash
kubectl get pods -l app=banking-rs
```

Delete one matching Pod using its actual name:

```bash
kubectl delete pod POD_NAME
```

Watch:

```bash
kubectl get pods -l app=banking-rs -w
```

`-w` continuously watches resource changes.

Cleanup:

```bash
kubectl delete -f replicaset.yaml
```

---

## 54. Deployment

A Deployment manages ReplicaSets and provides application rollout functionality.

```text
Deployment
    │
    ▼
ReplicaSet
    │
    ├── Pod A
    ├── Pod B
    └── Pod C
```

For stateless web applications and APIs, Deployments are usually preferred over directly managed ReplicaSets.

---

## 55. Create a Deployment using kubectl

```bash
kubectl create deployment banking-app \
  --image=nginx:alpine \
  --replicas=3
```

Verify:

```bash
kubectl get deployments
```

```bash
kubectl get rs
```

```bash
kubectl get pods -o wide
```

Inspect:

```bash
kubectl describe deployment banking-app
```

---

## 56. Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: banking-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: banking

  template:
    metadata:
      labels:
        app: banking

    spec:
      containers:
        - name: web
          image: nginx:alpine

          ports:
            - containerPort: 80
```

Important distinction:

```text
Deployment metadata
    → Identifies the Deployment

Pod template metadata
    → Identifies the Pods created by Deployment
```

The Deployment selector must match its Pod template labels.

---

## 57. Scaling applications

Scale to five replicas:

```bash
kubectl scale deployment banking-app --replicas=5
```

Verify:

```bash
kubectl get pods -o wide
```

Scale down:

```bash
kubectl scale deployment banking-app --replicas=2
```

Scale to zero:

```bash
kubectl scale deployment banking-app --replicas=0
```

The Deployment still exists, but it has no running application Pods.

If using declarative management, update the YAML replica count as well to avoid unintentionally restoring the previous value.

---

# Part 12 — Application Updates and Rollbacks

## 58. Rolling updates

Suppose the banking application currently uses version 1.

```text
Version 1
├── Pod A
├── Pod B
└── Pod C
```

We deploy version 2.

```text
During rollout
├── Pod A: v1
├── Pod B: v1
├── Pod C: v2
└── Pod D: v2
```

Kubernetes gradually replaces old Pods with new Pods.

The objective is to maintain application availability during the update.

Actual zero downtime depends on readiness checks, capacity, graceful termination, application compatibility and other factors.

---

## 59. Deployment strategies

| Strategy | Behavior |
|---|---|
| RollingUpdate | Gradually replace old Pods |
| Recreate | Remove old Pods before creating new ones |
| Blue-green | Maintain separate old and new environments |
| Canary | Gradually expose a new release to selected traffic |

RollingUpdate and Recreate are native Deployment strategies.

Blue-green and canary usually require additional Deployment, Service, routing or progressive-delivery configurations.

---

## 60. Rolling update configuration

```yaml
spec:
  replicas: 3

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

| Parameter | Meaning |
|---|---|
| `maxSurge: 1` | Allow one extra Pod above desired replicas during rollout |
| `maxUnavailable: 0` | Do not intentionally reduce available replicas below desired count during rollout |

For three desired replicas, Kubernetes may temporarily run four Pods.

Ensure the cluster has sufficient resources for this additional Pod.

---

## 61. Update an application image

```bash
kubectl set image deployment/banking-app \
  web=nginx:stable-alpine
```

Watch rollout:

```bash
kubectl rollout status deployment/banking-app
```

View history:

```bash
kubectl rollout history deployment/banking-app
```

Rollback:

```bash
kubectl rollout undo deployment/banking-app
```

Rollback to a specific available revision:

```bash
kubectl rollout undo deployment/banking-app --to-revision=1
```

A Deployment rollback restores a previous Pod template revision. It does not automatically reverse database schema changes or external configuration changes.

---

# Part 13 — Kubernetes Networking Fundamentals

## 62. Kubernetes networking model

Kubernetes networking is designed around several principles:

- Pods receive their own IP addresses.
- Containers within the same Pod share the Pod network namespace.
- Pods can generally communicate across nodes without application-level address translation, subject to network policies and implementation.
- Services provide stable access to changing Pod endpoints.

```text
Worker Node 1                     Worker Node 2
│                                 │
├── Pod A                         ├── Pod C
│   10.244.1.10                   │   10.244.2.10
│                                 │
└── Pod B                         └── Pod D
    10.244.1.11                       10.244.2.11

           Cluster Pod Network
```

---

## 63. Different IP addresses in Kubernetes

| IP type | Example | Purpose |
|---|---|---|
| Node private IP | `10.0.1.25` | Communication between AWS nodes |
| Node public IP | Public AWS address | Authorized external access |
| Pod IP | `10.244.1.10` | Pod communication |
| Service ClusterIP | `10.96.10.20` | Stable internal service address |
| Loopback IP | `127.0.0.1` | Communication inside a network namespace |
| Load balancer address | Provider assigned | External or private service entry point |

A Service ClusterIP is usually a virtual address implemented by the Service dataplane.

It is not necessarily assigned to a normal network interface.

---

## 64. Pod CIDR vs Service CIDR

Example:

```text
AWS VPC CIDR
10.0.0.0/16

Pod CIDR
10.244.0.0/16

Service CIDR
10.96.0.0/12
```

| Network | Purpose |
|---|---|
| VPC CIDR | AWS infrastructure networking |
| Pod CIDR | Pod network addresses |
| Service CIDR | Kubernetes virtual Service addresses |

These networks must be planned to avoid conflicting routes and overlapping address spaces.

Inspect Pod CIDRs:

```bash
kubectl get nodes \
  -o custom-columns=NAME:.metadata.name,POD-CIDR:.spec.podCIDR
```

---

## 65. How Pods communicate on the same node

A typical bridge-based implementation:

```text
Pod A
eth0
  │
veth pair
  │
  ▼
Linux Bridge
  │
veth pair
  │
  ▼
Pod B
eth0
```

The Linux kernel and CNI-created networking configuration forward packets between Pod interfaces.

Not every CNI uses a Linux bridge. Some use direct routing or eBPF-based networking.

---

## 66. How Pods communicate across nodes

Consider:

```text
Pod A: 10.244.1.10
Node A: 10.0.1.10

Pod B: 10.244.2.20
Node B: 10.0.1.11
```

With a VXLAN-based overlay implementation:

```text
Pod A
  │
  ▼
Node A Networking
  │
  ▼
VXLAN Encapsulation
  │
  ▼
AWS VPC Network
  │
  ▼
Node B Networking
  │
  ▼
VXLAN Decapsulation
  │
  ▼
Pod B
```

VXLAN allows the original network traffic to be carried inside another network packet.

Other implementations may use direct routing, BGP or cloud-native networking instead.

---

## 67. Kubernetes networking troubleshooting commands

On a node:

```bash
ip address
```

```bash
ip route
```

```bash
ip -br link
```

```bash
sudo ss -lntup
```

```bash
sudo iptables -t nat -L -n -v
```

```bash
sudo nft list ruleset
```

Inspect CNI configuration:

```bash
sudo ls -l /etc/cni/net.d/
```

Inspect network-related Pods:

```bash
kubectl get pods -A -o wide
```

These commands help identify problems involving interfaces, routes, listeners, CNI components and service forwarding.

---

# Part 14 — Kubernetes Services

## 68. Why do we need Services?

Suppose the banking application has three Pods.

```text
Pod A: 10.244.1.10
Pod B: 10.244.2.15
Pod C: 10.244.2.16
```

Pod B fails and is replaced.

```text
New Pod B: 10.244.2.25
```

If clients use individual Pod IP addresses, they may lose connectivity.

A Service provides a stable network identity.

```text
Client
   │
   ▼
banking-service
10.96.10.20
   │
   ├── Pod A
   ├── Pod B
   └── Pod C
```

---

## 69. Types of Kubernetes Services

| Service type | Purpose |
|---|---|
| ClusterIP | Internal cluster access |
| NodePort | Access through a port on cluster nodes |
| LoadBalancer | Integrate with an external load balancer implementation |
| ExternalName | DNS alias to an external name |

A headless Service is a special Service configuration using `clusterIP: None`, not a separate Service type.

---

## 70. ClusterIP Service

ClusterIP is the default Service type.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: banking-service

spec:
  type: ClusterIP

  selector:
    app: banking

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f service.yaml
```

Verify:

```bash
kubectl get svc
```

Architecture:

```text
Client Pod
    │
    ▼
banking-service:80
    │
    ▼
Selected Banking Pods:80
```

The Service is normally reachable within the cluster.

---

## 71. Understanding port, targetPort and nodePort

```yaml
ports:
  - port: 80
    targetPort: 5000
    nodePort: 30080
```

| Field | Meaning |
|---|---|
| `port` | Port exposed by the Service |
| `targetPort` | Port on the destination Pod |
| `nodePort` | Port exposed on eligible node addresses |
| `containerPort` | Container port metadata |

Example:

```text
NodeIP:30080
      │
      ▼
Service:80
      │
      ▼
Application Pod:5000
```

These ports do not need to be numerically identical.

---

## 72. NodePort Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: banking-nodeport

spec:
  type: NodePort

  selector:
    app: banking

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

Apply:

```bash
kubectl apply -f nodeport.yaml
```

Verify:

```bash
kubectl get svc banking-nodeport
```

Test using a reachable node address:

```bash
curl http://NODE_PRIVATE_IP:30080
```

External access additionally requires appropriate AWS security group and network configuration.

By default, NodePort can forward traffic to eligible endpoints on other nodes as well.

---

## 73. LoadBalancer Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: banking-lb

spec:
  type: LoadBalancer

  selector:
    app: banking

  ports:
    - port: 80
      targetPort: 80
```

In a supported cloud-integrated cluster:

```text
External Client
       │
       ▼
Cloud Load Balancer
       │
       ▼
Kubernetes Service Dataplane
       │
       ▼
Application Pods
```

In a basic kubeadm cluster without a load balancer implementation, the external address may remain:

```text
<pending>
```

Possible solutions include:

| Environment | Solution |
|---|---|
| Amazon EKS | AWS load balancer integration |
| Self-managed AWS Kubernetes | Appropriately configured AWS controllers |
| Bare-metal cluster | MetalLB or another supported implementation |
| Local training | NodePort or port-forward |

Simply creating a LoadBalancer Service does not guarantee that AWS will provision a load balancer.

---

## 74. EndpointSlices

EndpointSlices contain network endpoint information used by Services and other components.

```text
Service
   │
   ▼
EndpointSlice
│
├── Pod IP 1
├── Pod IP 2
└── Pod IP 3
```

Inspect:

```bash
kubectl get endpointslices
```

For a particular Service:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=banking-service
```

Detailed information:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=banking-service \
  -o yaml
```

If a Service has no usable endpoints, investigate labels, selectors, Pod readiness and application configuration.

---

## 75. Port forwarding

```bash
kubectl port-forward service/banking-service 8080:80
```

Communication:

```text
Localhost:8080
      │
      ▼
kubectl / API Server
      │
      ▼
Selected Application Pod:80
```

Test from another terminal:

```bash
curl http://localhost:8080
```

Port forwarding is useful for development and troubleshooting.

It is not a production load balancing solution.

---

# Part 15 — Kubernetes DNS and Service Discovery

## 76. CoreDNS

CoreDNS provides DNS resolution inside Kubernetes clusters.

```text
Application Pod
      │
      │ Resolve oracle-db
      ▼
CoreDNS
      │
      ▼
Oracle Service ClusterIP
      │
      ▼
Oracle Database Pod
```

Inspect:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

```bash
kubectl get svc -n kube-system
```

---

## 77. Kubernetes DNS naming

A Service named:

```text
oracle-db
```

In namespace:

```text
banking
```

Typically has the fully qualified domain name:

```text
oracle-db.banking.svc.cluster.local
```

| DNS name | Usage |
|---|---|
| `oracle-db` | Same namespace |
| `oracle-db.banking` | Cross-namespace lookup |
| `oracle-db.banking.svc.cluster.local` | Fully qualified Service name |

The default cluster DNS domain is commonly `cluster.local`, but it is configurable.

---

## 78. Practical lab — DNS testing

Create a temporary diagnostic Pod:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

Inspect DNS configuration:

```bash
kubectl exec dns-test -- cat /etc/resolv.conf
```

Resolve the Kubernetes API Service:

```bash
kubectl exec dns-test -- nslookup kubernetes.default
```

Resolve banking Service:

```bash
kubectl exec dns-test -- nslookup banking-service
```

Test HTTP:

```bash
kubectl exec dns-test -- wget -qO- http://banking-service
```

Cleanup:

```bash
kubectl delete pod dns-test
```

The banking Service must exist in the same namespace for the short name used here.

---

# Part 16 — Ingress and Gateway API

## 79. Why do we need Ingress?

Suppose an e-commerce application contains:

```text
Product Service
Payment Service
Order Service
User Service
```

Without shared application-layer routing, you might expose each Service separately.

Ingress provides HTTP/HTTPS routing configuration.

```text
shop.example.com
        │
        ▼
Ingress Controller
        │
        ├── /products → Product Service
        ├── /payments → Payment Service
        ├── /orders   → Order Service
        └── /users    → User Service
```

---

## 80. Layer 4 vs Layer 7 load balancing

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| Operates on | TCP/UDP | Application protocols |
| Routing based on | IP and port | Host, path, headers and other HTTP information |
| HTTP awareness | Not required | Yes |
| Example | TCP database traffic | Web application routing |
| Kubernetes example | Service forwarding | HTTP Ingress or HTTPRoute |

Ingress primarily provides Layer 7 HTTP/HTTPS routing configuration.

A Service and an Ingress solve different networking problems.

---

## 81. Ingress resource vs Ingress Controller

| Component | Responsibility |
|---|---|
| Ingress resource | Defines routing rules |
| Ingress Controller | Implements those rules |
| Service | Identifies application endpoints |
| Pod | Runs the application |

Creating an Ingress resource without an appropriate controller will not make the routing functional.

Controller options include Traefik, HAProxy-based implementations, cloud-specific controllers and other supported implementations.

For new deployments, verify controller maintenance status before choosing one. The community ingress-nginx project reached its announced retirement period in 2026, so it should not be the default choice for new production installations.

---

## 82. Ingress YAML example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: banking-ingress

spec:
  ingressClassName: traefik

  rules:
    - host: banking.example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: banking-service

                port:
                  number: 80
```

This requires an installed controller supporting the specified IngressClass.

Verify:

```bash
kubectl get ingress
```

```bash
kubectl get ingressclass
```

```bash
kubectl describe ingress banking-ingress
```

---

## 83. Gateway API

Gateway API is a more expressive Kubernetes networking API designed to improve routing and separation of responsibilities.

```text
GatewayClass
      │
      ▼
Gateway
      │
      ▼
HTTPRoute
      │
      ▼
Service
      │
      ▼
Pods
```

| Resource | Responsibility |
|---|---|
| GatewayClass | Identifies the gateway implementation |
| Gateway | Defines listeners and traffic entry points |
| HTTPRoute | Defines HTTP routing |
| GRPCRoute | Defines gRPC routing |
| ReferenceGrant | Authorizes applicable cross-namespace references |

### Ingress vs Gateway API

| Feature | Ingress | Gateway API |
|---|---|---|
| HTTP routing | Yes | Yes |
| Advanced traffic splitting | Often controller-specific | Standardized capabilities |
| Role separation | Limited | Stronger |
| Header-based routing | Often annotations | Supported through route configuration |
| Extensibility | Controller-specific | More structured |
| New advanced architectures | Possible | Often preferable |

Gateway API requires its CRDs and a compatible implementation.

---

# Part 17 — Namespaces

## 84. What is a Namespace?

A Namespace logically organizes namespaced Kubernetes resources.

```text
Kubernetes Cluster
│
├── development
│   ├── Banking Deployment
│   └── Banking Service
│
├── testing
│   ├── Banking Deployment
│   └── Banking Service
│
└── production
    ├── Banking Deployment
    └── Banking Service
```

Namespaces help organize applications, permissions, quotas and network policies.

They are not automatically complete security or network isolation boundaries.

---

## 85. Default Namespaces

| Namespace | Purpose |
|---|---|
| `default` | Default user workload namespace |
| `kube-system` | Kubernetes system components |
| `kube-public` | Publicly readable information where configured |
| `kube-node-lease` | Node lease objects used for heartbeats |

List:

```bash
kubectl get namespaces
```

Create:

```bash
kubectl create namespace banking
```

Deploy into it:

```bash
kubectl create deployment banking-app \
  --image=nginx:alpine \
  -n banking
```

View:

```bash
kubectl get pods -n banking
```

View across all namespaces:

```bash
kubectl get pods -A
```

---

## 86. Set default Namespace

```bash
kubectl config set-context --current --namespace=banking
```

Now:

```bash
kubectl get pods
```

Uses the banking namespace for namespaced operations.

Return to default:

```bash
kubectl config set-context --current --namespace=default
```

---

# Part 18 — ConfigMaps

## 87. Why do we need ConfigMaps?

Suppose the same application image is deployed in development and production.

```text
Development
DB_HOST=dev-oracle
APP_ENV=development

Production
DB_HOST=prod-oracle
APP_ENV=production
```

We should not need to rebuild the image just to change environment-specific configuration.

ConfigMaps store non-sensitive configuration separately from application images.

---

## 88. Create ConfigMap from literals

```bash
kubectl create configmap banking-config \
  --from-literal=APP_ENV=development \
  --from-literal=DB_HOST=oracle-db \
  --from-literal=DB_PORT=1521
```

Inspect:

```bash
kubectl get configmaps
```

```bash
kubectl describe configmap banking-config
```

```bash
kubectl get configmap banking-config -o yaml
```

---

## 89. Create ConfigMap from a file

Create `application.properties`:

```properties
APP_ENV=development
DB_HOST=oracle-db
DB_PORT=1521
DB_SERVICE=FREEPDB1
```

Create:

```bash
kubectl create configmap application-config \
  --from-file=application.properties
```

This stores the file contents under a ConfigMap key.

To create separate keys from environment-style entries:

```bash
kubectl create configmap application-env \
  --from-env-file=application.properties
```

---

## 90. ConfigMap as environment variables

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: config-demo

spec:
  containers:
    - name: application
      image: busybox:1.36

      command:
        - sh
        - -c
        - sleep 3600

      envFrom:
        - configMapRef:
            name: banking-config
```

Apply:

```bash
kubectl apply -f config-demo.yaml
```

Verify:

```bash
kubectl exec config-demo -- printenv APP_ENV DB_HOST DB_PORT
```

---

## 91. ConfigMap as a mounted file

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: config-file-demo

spec:
  containers:
    - name: application
      image: busybox:1.36

      command:
        - sh
        - -c
        - sleep 3600

      volumeMounts:
        - name: config-volume
          mountPath: /etc/application
          readOnly: true

  volumes:
    - name: config-volume

      configMap:
        name: application-config
```

Verify:

```bash
kubectl exec config-file-demo -- \
  cat /etc/application/application.properties
```

### What happens when a ConfigMap changes?

| Consumption method | Update behavior |
|---|---|
| Environment variables | Existing container does not automatically receive new values |
| Mounted ConfigMap volume | Files generally update eventually |
| ConfigMap mounted using `subPath` | Does not receive normal automatic updates |
| Application configuration | Application may need to reload changed files |

A Deployment restart can be used when appropriate:

```bash
kubectl rollout restart deployment/banking-app
```

---

# Part 19 — Kubernetes Secrets

## 92. What is a Secret?

Secrets store sensitive configuration such as:

- Database credentials.
- API tokens.
- TLS private keys.
- Registry authentication information.

```text
Application Image
       │
       ├── ConfigMap: DB_HOST
       └── Secret: DB_PASSWORD
```

Sensitive information should not be hardcoded in Dockerfiles or application source code.

---

## 93. Secret YAML structure

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: banking-secret

type: Opaque

stringData:
  DB_USER: bankapp
  DB_PASSWORD: REPLACE_WITH_LAB_PASSWORD
```

`stringData` allows plaintext input that the API converts into the Secret's data representation.

Do not commit actual credential values into Git.

---

## 94. Base64 is not encryption

Kubernetes Secret data is commonly represented using Base64.

Example:

```bash
printf '%s' 'demo-value' | base64
```

Decode:

```bash
printf '%s' 'ZGVtby12YWx1ZQ==' | base64 -d
```

Output:

```text
demo-value
```

Anyone who obtains the encoded value can decode it.

Base64 provides representation, not confidentiality.

Kubernetes Secrets require appropriate RBAC, encryption at rest, secure transport and operational controls.

---

## 95. Consume Secret as environment variable

```yaml
env:
  - name: DB_USER
    valueFrom:
      secretKeyRef:
        name: banking-secret
        key: DB_USER

  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: banking-secret
        key: DB_PASSWORD
```

The application can retrieve these environment variables at runtime.

For example, in Python:

```python
import os

db_user = os.environ["DB_USER"]
db_password = os.environ["DB_PASSWORD"]
```

Avoid printing the values into logs.

---

## 96. Production secret management

| Technology | Purpose |
|---|---|
| Kubernetes Secrets | Native secret distribution |
| AWS Secrets Manager | Managed secret storage and rotation |
| HashiCorp Vault | Centralized secret management |
| External Secrets Operator | Synchronize external secrets into Kubernetes |
| Secrets Store CSI Driver | Mount supported external secrets into Pods |
| SOPS | Encrypt configuration files for Git workflows |
| Sealed Secrets | Encrypted Secret manifests for Kubernetes workflows |

For banking applications, external secret management, workload identities, credential rotation and auditing are generally preferable to manually maintained plaintext Secret manifests.

---

# Part 20 — Kubernetes Health Probes

## 97. Why are health probes required?

A container can be running while its application is unable to process requests.

```text
Container Status: Running

Application:
├── Process exists
├── Database connection failed
├── Requests timing out
└── Customers receiving errors
```

Kubernetes supports three types of probes.

| Probe | Question answered | Failure behavior |
|---|---|---|
| Liveness | Is the application still functioning sufficiently to remain running? | Container restart |
| Readiness | Is the application ready to receive traffic? | Endpoint becomes not ready for normal Service traffic |
| Startup | Has the application finished starting? | Container restart after configured failure threshold |

---

## 98. Liveness probe

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 5000

  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

If the liveness probe repeatedly fails, kubelet restarts the affected container according to applicable behavior.

```text
Application Deadlock
       │
       ▼
Liveness Probe Fails
       │
       ▼
kubelet Restarts Container
```

Liveness checks should generally avoid unnecessary dependencies on external systems.

For example, restarting every banking application container because Oracle is temporarily unavailable may make the outage worse.

---

## 99. Readiness probe

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 5000

  periodSeconds: 5
  failureThreshold: 2
```

```text
Application temporarily unable to serve
               │
               ▼
Readiness Probe Fails
               │
               ▼
Pod marked Not Ready
               │
               ▼
Normal Service traffic avoids that endpoint
```

Readiness failure does not automatically restart the container.

---

## 100. Startup probe

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 5000

  periodSeconds: 5
  failureThreshold: 30
```

This provides approximately 150 seconds of startup attempts, subject to probe timing.

While a configured startup probe has not succeeded, liveness and readiness probes are suppressed.

Useful for:

- Java applications with long initialization.
- Applications loading large AI models.
- Database-related workloads.
- Applications requiring startup preparation.

---

## 101. Probe mechanisms

| Mechanism | Example |
|---|---|
| HTTP | Request `/health` |
| TCP | Connect to port 1521 |
| Exec | Execute a command inside the container |
| gRPC | Use the supported gRPC health-check protocol |

TCP success only proves that a connection can be established. It does not necessarily prove that application operations succeed.

---

## 102. Practical lab — Liveness and readiness

Create `probe-demo.yaml`:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: probe-demo

spec:
  containers:
    - name: web
      image: nginx:alpine

      ports:
        - containerPort: 80

      livenessProbe:
        httpGet:
          path: /
          port: 80

        initialDelaySeconds: 5
        periodSeconds: 5

      readinessProbe:
        httpGet:
          path: /
          port: 80

        initialDelaySeconds: 2
        periodSeconds: 3
```

Apply:

```bash
kubectl apply -f probe-demo.yaml
```

Inspect:

```bash
kubectl describe pod probe-demo
```

Watch:

```bash
kubectl get pod probe-demo -w
```

On this disposable lab Pod, change the served content so the default index page becomes unavailable:

```bash
kubectl exec probe-demo -- \
  mv /usr/share/nginx/html/index.html \
  /usr/share/nginx/html/index.html.backup
```

Observe readiness and restart behavior:

```bash
kubectl get pod probe-demo -w
```

```bash
kubectl describe pod probe-demo
```

A restarted container normally receives a fresh writable layer from its image, so the original index file should return.

Cleanup:

```bash
kubectl delete -f probe-demo.yaml
```

---

# Part 21 — CPU and Memory Resource Management

## 103. Requests vs limits

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"

  limits:
    cpu: "500m"
    memory: "256Mi"
```

| Resource setting | Purpose |
|---|---|
| CPU request | Scheduling requirement and CPU weighting |
| CPU limit | CPU consumption quota |
| Memory request | Scheduling requirement and memory-related behavior |
| Memory limit | Container memory ceiling enforced through applicable mechanisms |

Requests are not necessarily physically dedicated resources.

Limits restrict resource consumption.

---

## 104. Understanding Kubernetes CPU units

| Value | Meaning |
|---|---|
| `1` | One CPU unit |
| `1000m` | One CPU unit |
| `500m` | Half a CPU unit |
| `250m` | Quarter CPU unit |
| `100m` | One-tenth CPU unit |

For a t3.medium instance:

```text
Node Capacity
2 vCPU = 2000m
```

Not all 2000m will necessarily be allocatable to application workloads.

Kubernetes and operating system services require resources.

---

## 105. Understanding memory units

| Value | Meaning |
|---|---|
| `128Mi` | 128 mebibytes |
| `256Mi` | 256 mebibytes |
| `512Mi` | 512 mebibytes |
| `1Gi` | 1024 MiB |
| `1G` | One decimal gigabyte |

For Kubernetes memory configuration, use appropriate units such as `Mi` and `Gi`.

---

## 106. What happens when limits are exceeded?

### CPU limit

```text
Application requires more CPU
           │
           ▼
CPU quota reached
           │
           ▼
CPU throttling
           │
           ▼
Application may become slower
```

### Memory limit

```text
Application memory increases
           │
           ▼
Memory limit reached
           │
           ▼
Kernel memory enforcement / OOM handling
           │
           ▼
Container may be OOMKilled
```

Check:

```bash
kubectl describe pod POD_NAME
```

```bash
kubectl get pod POD_NAME -o yaml
```

---

## 107. Kubernetes QoS classes

| QoS class | General configuration |
|---|---|
| Guaranteed | Every container has CPU and memory requests and limits configured equally |
| Burstable | At least some CPU or memory requests or limits configured, without meeting Guaranteed criteria |
| BestEffort | No CPU or memory requests or limits |

Inspect:

```bash
kubectl get pod POD_NAME \
  -o jsonpath='{.status.qosClass}'
```

QoS influences resource management and eviction behavior, but it is not the only factor in eviction decisions.

---

## 108. ResourceQuota

ResourceQuota limits aggregate resource usage within a namespace.

```yaml
apiVersion: v1
kind: ResourceQuota

metadata:
  name: banking-quota
  namespace: banking

spec:
  hard:
    pods: "10"
    requests.cpu: "2"
    requests.memory: "2Gi"
    limits.cpu: "4"
    limits.memory: "4Gi"
```

Verify:

```bash
kubectl get resourcequota -n banking
```

Useful when multiple teams share the same cluster.

---

## 109. LimitRange

LimitRange provides namespace-level resource constraints and defaults.

```yaml
apiVersion: v1
kind: LimitRange

metadata:
  name: default-limits
  namespace: banking

spec:
  limits:
    - type: Container

      default:
        cpu: "500m"
        memory: "256Mi"

      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
```

This helps prevent developers from accidentally creating workloads without appropriate resource settings.

---

# Part 22 — Kubernetes Autoscaling

## 110. Types of autoscaling

| Autoscaling type | Responsibility |
|---|---|
| HPA | Increase or decrease Pod replicas |
| VPA | Recommend or adjust Pod resource requests |
| Cluster Autoscaler | Increase or decrease eligible node groups |
| Karpenter | Provision nodes according to workload requirements in supported environments |
| KEDA | Event-driven workload scaling |

---

## 111. Horizontal Pod Autoscaler

Suppose the banking application has three Pods.

```text
Normal traffic
3 Pods
```

During increased customer traffic:

```text
High CPU utilization
       │
       ▼
Horizontal Pod Autoscaler
       │
       ▼
6 Pods
```

When traffic decreases, HPA can scale the workload down.

---

## 112. Metrics Server

Metrics Server provides resource metrics used by commands such as:

```bash
kubectl top nodes
```

```bash
kubectl top pods
```

It is not installed automatically in every kubeadm cluster.

Install a compatible official Metrics Server release and verify kubelet connectivity and certificate requirements.

Metrics Server is different from Prometheus.

| Feature | Metrics Server | Prometheus |
|---|---|---|
| Basic CPU and memory metrics | Yes | Yes |
| HPA resource metrics | Yes | Through applicable integrations |
| Long-term monitoring | No | Yes |
| Application metrics | No | Yes |
| PromQL | No | Yes |
| SRE dashboards | Limited | Yes |

---

## 113. HPA YAML

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: banking-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: banking-app

  minReplicas: 2
  maxReplicas: 6

  metrics:
    - type: Resource

      resource:
        name: cpu

        target:
          type: Utilization
          averageUtilization: 60
```

The Deployment should have appropriate CPU requests.

For example:

```yaml
resources:
  requests:
    cpu: "200m"
    memory: "128Mi"
```

A CPU utilization target of 60% is relative to the configured CPU requests, not necessarily 60% of the entire node CPU.

Inspect:

```bash
kubectl get hpa
```

```bash
kubectl describe hpa banking-hpa
```

---

## 114. How HPA calculates replicas

A simplified calculation is:

```text
Desired Replicas =
ceil(
    Current Replicas × Current Metric / Target Metric
)
```

Example:

```text
Current replicas: 3
Current CPU utilization: 90%
Target utilization: 60%
```

Calculation:

```text
3 × 90 / 60 = 4.5

Desired replicas = 5
```

Actual HPA behavior also considers tolerance, missing metrics, stabilization windows and scaling policies.

---

# Part 23 — Kubernetes Storage in Detail

## 115. Why Kubernetes storage is important

Suppose Oracle Database runs inside a Pod.

```text
Oracle Pod
│
├── Oracle Software
├── Database Configuration
└── Database Files
```

If database files exist only inside the container's writable layer, container replacement can cause data loss.

Kubernetes provides storage abstractions to separate persistent data from application lifecycle.

---

## 116. Kubernetes storage architecture

```text
Application Pod
      │
      ▼
PersistentVolumeClaim
      │
      ▼
PersistentVolume
      │
      ▼
Storage System
      │
      ├── AWS EBS
      ├── AWS EFS
      ├── NFS
      ├── Ceph
      └── Other supported storage
```

---

## 117. Types of Kubernetes volumes

| Volume type | Purpose |
|---|---|
| `emptyDir` | Temporary storage shared within a Pod |
| `hostPath` | Mount a node filesystem path |
| ConfigMap | Mount configuration files |
| Secret | Mount secret files |
| Projected | Combine supported volume sources |
| PersistentVolumeClaim | Request persistent storage |
| CSI volumes | Integrate supported storage systems |

---

## 118. emptyDir

An `emptyDir` volume is created for a Pod.

It survives individual container restarts within that Pod but is removed when the Pod is removed from its node.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: shared-storage-demo

spec:
  containers:
    - name: writer
      image: busybox:1.36

      command:
        - sh
        - -c
        - echo "Shared Data" > /data/demo.txt; sleep 3600

      volumeMounts:
        - name: shared-data
          mountPath: /data

    - name: reader
      image: busybox:1.36

      command:
        - sh
        - -c
        - sleep 3600

      volumeMounts:
        - name: shared-data
          mountPath: /data

  volumes:
    - name: shared-data
      emptyDir: {}
```

Verify:

```bash
kubectl exec shared-storage-demo \
  -c reader -- cat /data/demo.txt
```

Both containers can access the shared volume.

---

## 119. hostPath

A hostPath volume mounts a path from the Kubernetes node.

```yaml
volumes:
  - name: host-data

    hostPath:
      path: /data/application
      type: DirectoryOrCreate
```

Architecture:

```text
Worker Node
/data/application
        │
        ▼
Application Pod
/app/data
```

### Limitation

If the Pod moves from Worker 1 to Worker 2, the same host path may contain different data or no data.

hostPath also introduces significant security considerations.

It is useful for certain node-level workloads and controlled labs, but generally unsuitable as a portable production database storage solution.

---

## 120. PersistentVolume

A PersistentVolume represents storage available to the cluster.

```text
PersistentVolume
│
├── Capacity
├── Access Modes
├── Reclaim Policy
├── Storage Backend
└── Topology Constraints
```

The PV exists independently of an individual application Pod.

---

## 121. PersistentVolumeClaim

A PVC is a request for storage.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: banking-data

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi
```

Kubernetes attempts to bind the claim to a suitable PV or dynamically provision storage using a StorageClass.

---

## 122. Storage access modes

| Access mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Read-write mounting by one node |
| ReadOnlyMany (ROX) | Read-only mounting by multiple nodes |
| ReadWriteMany (RWX) | Read-write mounting by multiple nodes |
| ReadWriteOncePod (RWOP) | Read-write access by a single Pod, with supported CSI storage |

ReadWriteOnce does not necessarily mean only one Pod. Multiple Pods on the same node may access an RWO volume depending on the storage implementation.

---

## 123. Static PersistentVolume lab

This lab uses node-local storage to demonstrate PV and PVC behavior.

Label a worker:

```bash
kubectl label node k8s-worker-1 storage=lab
```

On that worker:

```bash
sudo mkdir -p /mnt/k8s-lab-data
```

Create `pv.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: lab-pv

spec:
  capacity:
    storage: 1Gi

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: ""

  local:
    path: /mnt/k8s-lab-data

  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: storage
              operator: In
              values:
                - lab
```

Create `pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: lab-pvc

spec:
  storageClassName: ""

  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
```

Verify:

```bash
kubectl get pv
kubectl get pvc
```

Expected claim status:

```text
Bound
```

---

## 124. Mount PVC inside a Pod

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: persistent-demo

spec:
  containers:
    - name: application
      image: busybox:1.36

      command:
        - sh
        - -c
        - sleep 3600

      volumeMounts:
        - name: application-data
          mountPath: /data

  volumes:
    - name: application-data

      persistentVolumeClaim:
        claimName: lab-pvc
```

Apply:

```bash
kubectl apply -f persistent-demo.yaml
```

Write data:

```bash
kubectl exec persistent-demo -- \
  sh -c 'echo "Persistent Banking Data" > /data/demo.txt'
```

Delete the Pod:

```bash
kubectl delete pod persistent-demo
```

Recreate:

```bash
kubectl apply -f persistent-demo.yaml
```

Verify:

```bash
kubectl exec persistent-demo -- cat /data/demo.txt
```

The data survives because the Pod uses persistent storage.

The local PV remains dependent on its original node.

---

## 125. StorageClass

StorageClass defines how storage should be dynamically provisioned.

```text
PVC requests 20Gi
       │
       ▼
StorageClass
       │
       ▼
CSI Driver
       │
       ▼
Cloud Storage API
       │
       ▼
Storage Volume Created
       │
       ▼
PV Bound to PVC
```

Example AWS EBS StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass

metadata:
  name: ebs-gp3

provisioner: ebs.csi.aws.com

parameters:
  type: gp3
  encrypted: "true"

volumeBindingMode: WaitForFirstConsumer

allowVolumeExpansion: true

reclaimPolicy: Retain
```

This requires a functioning AWS EBS CSI driver and authorized AWS IAM configuration.

---

## 126. What is CSI?

CSI stands for **Container Storage Interface**.

It standardizes how container orchestration platforms integrate with storage systems.

```text
Kubernetes
    │
    ▼
CSI Driver
    │
    ├── Provision storage
    ├── Attach storage
    ├── Mount storage
    ├── Expand storage
    └── Remove storage
```

Common CSI drivers support AWS EBS, AWS EFS, Azure Disk, Google Persistent Disk, Ceph and other storage systems.

---

## 127. AWS EBS vs EFS for Kubernetes

| Feature | EBS | EFS |
|---|---|---|
| Storage type | Block storage | Network file storage |
| Typical access | RWO | RWX |
| Availability scope | Availability Zone | Regional or One Zone configurations |
| Common use | Database and block storage workloads | Shared file access |
| Multi-node shared writes | Not ordinary default behavior | Supported |
| Kubernetes integration | EBS CSI driver | EFS CSI driver |

For Oracle Database, use storage configurations supported by Oracle and appropriate to database performance, consistency and recovery requirements.

---

## 128. PersistentVolume reclaim policies

| Policy | Behavior |
|---|---|
| Retain | Preserve underlying storage for manual recovery or cleanup |
| Delete | Delete associated storage through applicable provisioner behavior |

Deleting a PVC can cause underlying storage deletion when the reclaim policy and provisioner are configured accordingly.

Always inspect:

```bash
kubectl get pv
```

Before deleting production storage resources.

---

# Part 24 — StatefulSets

## 129. Deployment vs StatefulSet

Deployments are generally suitable for stateless applications.

StatefulSets provide stable workload identities and persistent storage associations.

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod names | Generated | Stable ordinal names |
| Network identity | Replaceable | Stable identity through appropriate Services |
| Storage | Shared or separately configured | Individual persistent claims commonly used |
| Scaling order | Generally flexible | Ordered by default |
| Common use | Web applications | Databases and distributed stateful systems |

---

## 130. StatefulSet architecture

```text
StatefulSet: oracle
│
├── oracle-0
│   └── PVC: data-oracle-0
│
├── oracle-1
│   └── PVC: data-oracle-1
│
└── oracle-2
    └── PVC: data-oracle-2
```

A StatefulSet does not automatically implement database replication.

For example, creating three Oracle Pods does not automatically configure Oracle RAC, Data Guard or a highly available database cluster.

Database replication requires database-specific architecture.

---

## 131. Headless Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: database-headless

spec:
  clusterIP: None

  selector:
    app: database

  ports:
    - port: 1521
      targetPort: 1521
```

A headless Service does not allocate a normal ClusterIP.

DNS can return individual endpoint addresses.

StatefulSets use an appropriate governing Service to provide stable Pod DNS identities.

---

# Part 25 — DaemonSets, Jobs and CronJobs

## 132. DaemonSet

A DaemonSet ensures a Pod runs on every eligible node or a selected subset of nodes.

```text
Worker 1
└── Log Collector

Worker 2
└── Log Collector

Worker 3
└── Log Collector
```

Common use cases:

| Application | Purpose |
|---|---|
| Grafana Alloy | Log and telemetry collection |
| Fluent Bit | Log collection |
| Node Exporter | Node monitoring |
| CNI agent | Node networking |
| Security agent | Node security monitoring |

---

## 133. DaemonSet YAML

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: node-agent-demo

spec:
  selector:
    matchLabels:
      app: node-agent-demo

  template:
    metadata:
      labels:
        app: node-agent-demo

    spec:
      containers:
        - name: agent
          image: busybox:1.36

          command:
            - sh
            - -c
            - sleep 3600
```

Apply:

```bash
kubectl apply -f daemonset.yaml
```

Verify:

```bash
kubectl get daemonsets
```

```bash
kubectl get pods -l app=node-agent-demo -o wide
```

A control plane taint can prevent this example from running on the control plane node.

---

## 134. Job

A Job executes a workload until the required successful completion count is reached.

Examples include:

- Database migration.
- Batch report generation.
- Data processing.
- One-time maintenance.
- Backup operations.

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: report-job

spec:
  backoffLimit: 3

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: report
          image: busybox:1.36

          command:
            - sh
            - -c
            - echo "Banking report generated"; date
```

Verify:

```bash
kubectl get jobs
```

```bash
kubectl logs job/report-job
```

---

## 135. CronJob

CronJob creates Jobs according to a schedule.

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: banking-report

spec:
  schedule: "*/5 * * * *"

  concurrencyPolicy: Forbid

  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 2

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never

          containers:
            - name: report
              image: busybox:1.36

              command:
                - sh
                - -c
                - echo "Scheduled report"; date
```

Verify:

```bash
kubectl get cronjobs
```

```bash
kubectl get jobs
```

### CronJob concurrency policies

| Policy | Behavior |
|---|---|
| Allow | Permit overlapping Jobs |
| Forbid | Prevent concurrent Jobs from the same CronJob |
| Replace | Replace an existing running Job with the new scheduled Job |

For a daily banking backup, `Forbid` may help prevent overlapping backup executions.

CronJob workloads should still be designed to tolerate duplicate or missed scheduling events.

---

# Part 26 — Kubernetes Scheduling in Detail

## 136. Node labels

Label a node:

```bash
kubectl label node k8s-worker-1 workload=banking
```

Verify:

```bash
kubectl get nodes --show-labels
```

Labels can identify node characteristics.

Examples:

```text
workload=banking
disk=ssd
environment=production
accelerator=gpu
```

---

## 137. nodeSelector

```yaml
spec:
  nodeSelector:
    workload: banking

  containers:
    - name: web
      image: nginx:alpine
```

The Pod can only be scheduled on eligible nodes matching the selector.

If no suitable node exists, the Pod may remain Pending.

---

## 138. Node affinity

Node affinity provides more expressive node selection.

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:

      nodeSelectorTerms:
        - matchExpressions:
            - key: workload
              operator: In
              values:
                - banking
                - payment
```

| Affinity type | Meaning |
|---|---|
| Required | Must match for scheduling |
| Preferred | Scheduler attempts to satisfy preference |

The `IgnoredDuringExecution` part means an existing Pod is not automatically evicted merely because the relevant node label changes after scheduling.

---

## 139. Taints and tolerations

A taint restricts which Pods can be scheduled onto a node.

Apply:

```bash
kubectl taint nodes k8s-worker-2 \
  dedicated=banking:NoSchedule
```

Pod toleration:

```yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: banking
    effect: NoSchedule
```

### Taint effects

| Effect | Behavior |
|---|---|
| NoSchedule | Prevent new non-tolerating Pods from scheduling |
| PreferNoSchedule | Prefer avoiding non-tolerating Pods |
| NoExecute | Prevent scheduling and evict applicable existing non-tolerating Pods |

A toleration allows a Pod to use a tainted node. It does not force the Pod onto that node.

Combine tolerations with node affinity when dedicated placement is required.

Remove taint:

```bash
kubectl taint nodes k8s-worker-2 \
  dedicated=banking:NoSchedule-
```

---

## 140. Pod affinity and anti-affinity

### Pod affinity

Place related workloads close together.

```text
Application Pod
       +
Cache Pod
       │
       ▼
Preferred same node or topology
```

### Pod anti-affinity

Separate workloads to reduce shared failure risk.

```text
Worker 1
└── Banking Pod A

Worker 2
└── Banking Pod B

Worker 3
└── Banking Pod C
```

For production applications, spreading replicas across nodes and availability zones can improve resilience.

---

## 141. Topology spread constraints

```yaml
topologySpreadConstraints:
  - maxSkew: 1

    topologyKey: kubernetes.io/hostname

    whenUnsatisfiable: DoNotSchedule

    labelSelector:
      matchLabels:
        app: banking
```

This asks Kubernetes to distribute matching Pods across eligible node topology domains according to the configured skew.

For AWS production environments, availability-zone topology can also be used.

---

# Part 27 — Kubernetes Node Maintenance

## 142. Cordon

Mark a node unschedulable for ordinary new workloads.

```bash
kubectl cordon k8s-worker-1
```

Existing Pods continue running.

```text
Node
├── Existing Pods continue
└── Ordinary new scheduling restricted
```

---

## 143. Drain

Drain safely evicts applicable workloads before node maintenance.

```bash
kubectl drain k8s-worker-1 \
  --ignore-daemonsets \
  --delete-emptydir-data
```

| Flag | Purpose |
|---|---|
| `--ignore-daemonsets` | Allow drain to proceed despite DaemonSet-managed Pods |
| `--delete-emptydir-data` | Permit eviction of Pods using emptyDir, accepting loss of that temporary data |

Drain can be blocked by PodDisruptionBudgets, unmanaged Pods or other constraints.

Do not add force options without understanding the affected workloads.

---

## 144. Uncordon

After maintenance:

```bash
kubectl uncordon k8s-worker-1
```

The node becomes eligible for ordinary scheduling again.

---

## 145. PodDisruptionBudget

A PodDisruptionBudget limits applicable voluntary disruptions.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget

metadata:
  name: banking-pdb

spec:
  minAvailable: 2

  selector:
    matchLabels:
      app: banking
```

If the application has three healthy replicas, the PDB generally allows one applicable voluntary disruption at a time.

A PDB does not prevent physical server failure, unexpected crashes or every type of workload deletion.

---

# Part 28 — Kubernetes Authentication and Authorization

## 146. Kubernetes security request flow

```text
User
  │
  ▼
API Server
  │
  ├── Authentication
  │      Who are you?
  │
  ├── Authorization
  │      What are you allowed to do?
  │
  ├── Admission Control
  │      Is this resource request acceptable?
  │
  └── API Processing
```

---

## 147. Kubernetes users

Kubernetes distinguishes between human users and ServiceAccounts.

| Identity | Purpose |
|---|---|
| Human user | Developer, administrator, SRE |
| ServiceAccount | Application or automation identity |
| Node identity | kubelet authentication |
| Component identity | Kubernetes component authentication |

Kubernetes does not normally maintain human users as ordinary `User` API objects.

Human identities commonly come from client certificates, OIDC providers, cloud IAM integrations or external authentication mechanisms.

---

## 148. What is RBAC?

RBAC stands for Role-Based Access Control.

```text
User or ServiceAccount
          │
          ▼
RoleBinding
          │
          ▼
Role
          │
          ▼
Allowed API Operations
```

### RBAC resources

| Resource | Scope |
|---|---|
| Role | Namespaced permissions |
| ClusterRole | Cluster-scoped permission definition |
| RoleBinding | Grant permissions within a namespace |
| ClusterRoleBinding | Grant permissions cluster-wide |

A RoleBinding can also reference a ClusterRole while limiting applicable namespaced permissions to the binding's namespace.

---

## 149. Create a read-only Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-reader
  namespace: banking

rules:
  - apiGroups:
      - ""

    resources:
      - pods

    verbs:
      - get
      - list
      - watch
```

This permits reading Pod resources in the banking namespace.

It does not permit creating or deleting Pods.

---

## 150. Create a RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: developer-pod-reader
  namespace: banking

subjects:
  - kind: User
    name: developer1
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

The identity `developer1` must be authenticated separately.

Creating the RoleBinding does not create login credentials for that user.

---

## 151. Create a ServiceAccount

```bash
kubectl create serviceaccount monitoring-agent -n banking
```

Verify:

```bash
kubectl get serviceaccounts -n banking
```

Associate with a Pod:

```yaml
spec:
  serviceAccountName: monitoring-agent
```

Modern Kubernetes normally uses projected, time-limited ServiceAccount tokens for Pod API authentication.

Applications that do not require Kubernetes API access can disable automatic token mounting:

```yaml
automountServiceAccountToken: false
```

---

## 152. Test permissions

```bash
kubectl auth can-i get pods -n banking
```

```bash
kubectl auth can-i delete pods -n banking
```

As an administrator with impersonation permissions:

```bash
kubectl auth can-i get pods \
  --as=developer1 \
  -n banking
```

```bash
kubectl auth can-i delete pods \
  --as=developer1 \
  -n banking
```

Expected for the configured read-only Role:

```text
yes
no
```

---

# Part 29 — Kubernetes NetworkPolicies

## 153. Why do we need NetworkPolicies?

Consider a banking application.

```text
Frontend
   │
   ▼
Backend
   │
   ▼
Oracle Database
```

We do not want unrelated application Pods to communicate directly with Oracle.

By default, Kubernetes networking is generally permissive unless restricted by network policy or other controls.

NetworkPolicies allow us to define permitted Pod traffic.

---

## 154. Default-deny NetworkPolicy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: default-deny-ingress
  namespace: banking

spec:
  podSelector: {}

  policyTypes:
    - Ingress
```

This isolates selected Pods from ordinary incoming Pod traffic unless permitted by applicable policies.

NetworkPolicy enforcement requires a compatible CNI or network policy implementation.

Flannel alone does not provide general Kubernetes NetworkPolicy enforcement.

---

## 155. Allow backend access to Oracle

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-backend-to-oracle
  namespace: banking

spec:
  podSelector:
    matchLabels:
      app: oracle

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend

      ports:
        - protocol: TCP
          port: 1521
```

Architecture:

```text
Backend Pod
app=backend
     │
     │ TCP 1521 Allowed
     ▼
Oracle Pod
app=oracle

Unrelated Pod
     │
     └── Not permitted by this policy
```

NetworkPolicies are additive. Other applicable policies can also allow traffic.

If restricting egress, remember to allow required DNS and application dependencies.

---

# Part 30 — Kubernetes Pod Security

## 156. SecurityContext

SecurityContext defines security-related settings for Pods and containers.

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  runAsGroup: 10001
```

Container-specific example:

```yaml
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true

  capabilities:
    drop:
      - ALL

  seccompProfile:
    type: RuntimeDefault
```

| Setting | Purpose |
|---|---|
| `runAsNonRoot` | Require non-root execution |
| `runAsUser` | Set process UID |
| `runAsGroup` | Set process GID |
| `allowPrivilegeEscalation` | Restrict gaining additional privileges |
| `readOnlyRootFilesystem` | Prevent ordinary root filesystem modification |
| `capabilities.drop` | Remove unnecessary Linux capabilities |
| `seccompProfile` | Apply system-call restrictions |

The application image must support these restrictions.

---

## 157. Pod Security Standards

Kubernetes defines three Pod Security Standards.

| Level | Purpose |
|---|---|
| Privileged | Unrestricted policy level |
| Baseline | Prevent common privilege escalation configurations |
| Restricted | Stronger security requirements |

Apply Restricted enforcement to a namespace after verifying workload compatibility:

```bash
kubectl label namespace banking \
  pod-security.kubernetes.io/enforce=restricted
```

For existing workloads, first evaluate warning and audit modes before enforcing restrictive policies.

---

## 158. Additional production security tools

| Tool | Purpose |
|---|---|
| Kyverno | Kubernetes-native policy management |
| OPA Gatekeeper | Policy enforcement |
| Falco | Runtime security detection |
| Trivy | Image and configuration scanning |
| Cosign | Image signing and verification |
| Cilium | Networking and security capabilities |
| Vault | Secret management |

Security must be implemented across the image supply chain, Kubernetes API, workload configuration, network and underlying infrastructure.

---

# Part 31 — Init Containers and Sidecars

## 159. Init containers

Init containers run before ordinary application containers start.

```text
Pod Creation
     │
     ▼
Init Container 1
     │
     ▼
Init Container 2
     │
     ▼
Application Container
```

Use cases:

- Prepare configuration files.
- Check prerequisite services.
- Initialize shared directories.
- Perform controlled setup operations.

Example:

```yaml
initContainers:
  - name: initialize

    image: busybox:1.36

    command:
      - sh
      - -c
      - echo "Initialization completed"
```

Ordinary init containers must complete successfully before application containers start.

---

## 160. Sidecar containers

A sidecar supports the main application.

```text
Application Pod
│
├── Banking Application
│
└── Supporting Sidecar
    ├── Log processing
    ├── Proxy
    └── Supporting functionality
```

Kubernetes supports native sidecar semantics through restartable init containers in supported releases.

Example structure:

```yaml
initContainers:
  - name: supporting-agent

    image: busybox:1.36

    restartPolicy: Always

    command:
      - sh
      - -c
      - sleep 3600
```

Unlike an ordinary init container, a native sidecar can remain running alongside the application.

---

# Part 32 — Oracle Database with Kubernetes

## 161. Application and database architecture

```text
Customer
   │
   ▼
Ingress / Gateway
   │
   ▼
Banking Service
   │
   ▼
Banking Deployment
│
├── Application Pod 1
├── Application Pod 2
└── Application Pod 3
          │
          ▼
Oracle Service:1521
          │
          ▼
Oracle Database StatefulSet
          │
          ▼
PersistentVolumeClaim
          │
          ▼
Persistent Storage
```

The application does not need to know the Oracle Pod's current IP address.

It connects using the Oracle Service DNS name.

---

## 162. Oracle connection configuration

ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: oracle-config
  namespace: banking

data:
  DB_HOST: oracle-db
  DB_PORT: "1521"
  DB_SERVICE: FREEPDB1
```

The application receives database credentials from a Secret or external secret integration.

Python example:

```python
import os

import oracledb

dsn = (
    f"{os.environ['DB_HOST']}:"
    f"{os.environ['DB_PORT']}/"
    f"{os.environ['DB_SERVICE']}"
)

with oracledb.connect(
    user=os.environ["DB_USER"],
    password=os.environ["DB_PASSWORD"],
    dsn=dsn,
) as connection:

    with connection.cursor() as cursor:
        cursor.execute("SELECT USER FROM dual")
        print(cursor.fetchone())
```

---

## 163. How the communication happens

```text
Python Application
        │
        ▼
python-oracledb Driver
        │
        ▼
CoreDNS resolves oracle-db
        │
        ▼
Oracle Service ClusterIP
        │
        ▼
Service Endpoint Selection
        │
        ▼
Oracle Pod IP:1521
        │
        ▼
Oracle Listener
        │
        ▼
FREEPDB1 Database Service
        │
        ▼
Database Authentication
        │
        ▼
SQL Privilege Verification
        │
        ▼
SQL Execution
        │
        ▼
Result returned to application
```

Kubernetes handles application execution, networking and storage orchestration.

Oracle handles database authentication, permissions, SQL execution, transactions and database consistency.

---

## 164. Should production databases run inside Kubernetes?

| Scenario | Suitable approach |
|---|---|
| Training environment | Database container inside Kubernetes |
| Development testing | StatefulSet or database operator |
| Temporary integration testing | Containerized database |
| Enterprise production Oracle | Supported database architecture or managed database |
| Advanced Kubernetes database platform | Supported operator, storage and recovery design |

For your training, running Oracle inside Kubernetes helps participants understand networking, Secrets, StatefulSets and persistent storage.

For a production banking environment, a separately managed and supported Oracle database platform may be more appropriate.

---

# Part 33 — Helm

## 165. What is Helm?

Helm is a package manager and templating tool for Kubernetes applications.

A complex application may require many manifests:

```text
Application
│
├── Deployment
├── Service
├── ConfigMap
├── Secret
├── ServiceAccount
├── Role
├── RoleBinding
├── Ingress
└── PersistentVolumeClaim
```

Helm packages related configuration into a Chart.

---

## 166. Helm Chart structure

```text
banking-chart/
│
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── configmap.yaml
```

| Component | Purpose |
|---|---|
| Chart.yaml | Chart metadata |
| values.yaml | Default configurable values |
| templates | Kubernetes manifest templates |
| Release | Installed instance of a Chart |

---

## 167. Helm commands

```bash
helm version
```

```bash
helm create banking-chart
```

Validate:

```bash
helm lint banking-chart
```

Render manifests without installation:

```bash
helm template banking banking-chart
```

Install:

```bash
helm install banking banking-chart
```

Upgrade:

```bash
helm upgrade banking banking-chart
```

Install or upgrade:

```bash
helm upgrade --install banking banking-chart
```

List releases:

```bash
helm list -A
```

History:

```bash
helm history banking
```

Rollback:

```bash
helm rollback banking 1
```

Uninstall:

```bash
helm uninstall banking
```

Helm manages Kubernetes release resources, but database migrations and persistent data recovery still require separate planning.

---

# Part 34 — Kustomize

## 168. What is Kustomize?

Kustomize allows you to customize Kubernetes manifests without traditional template substitution.

```text
banking-app/
│
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
│
└── overlays/
    ├── development/
    ├── staging/
    └── production/
```

Example:

```yaml
resources:
  - deployment.yaml
  - service.yaml

namePrefix: dev-
```

Render:

```bash
kubectl kustomize .
```

Apply:

```bash
kubectl apply -k .
```

### Helm vs Kustomize

| Feature | Helm | Kustomize |
|---|---|---|
| Packaging | Yes | Primarily customization |
| Templates | Yes | Overlay-based |
| Release history | Yes | No equivalent built-in release system |
| Third-party application installation | Excellent | Possible |
| Environment-specific manifests | Excellent | Excellent |
| GitOps integration | Yes | Yes |

---

# Part 35 — CRDs and Operators

## 169. What is a CRD?

CRD stands for CustomResourceDefinition.

It extends the Kubernetes API with additional resource types.

Standard resources:

```text
Pod
Deployment
Service
```

Custom resources might include:

```text
Certificate
Prometheus
ServiceMonitor
DatabaseCluster
```

A CRD defines the resource structure and makes the resource available through the Kubernetes API.

It does not automatically implement the desired behavior.

---

## 170. What is an Operator?

An Operator is a controller that automates application-specific operational knowledge.

```text
Custom Resource
      │
      ▼
Operator
      │
      ├── Create application resources
      ├── Configure application
      ├── Manage lifecycle
      ├── Perform supported upgrades
      └── Reconcile desired state
```

Examples include Prometheus Operator, cert-manager and database-specific operators.

Inspect installed CRDs:

```bash
kubectl get crds
```

Inspect available API resources:

```bash
kubectl api-resources
```

---

# Part 36 — Kubernetes with GitHub Actions and GitOps

## 171. CI/CD architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Actions
    │
    ├── Unit Tests
    ├── Docker Build
    ├── Vulnerability Scan
    ├── Integration Tests
    └── Push Image
           │
           ▼
Container Registry
           │
           ▼
Kubernetes Deployment
```

A basic deployment pipeline might update an application image:

```bash
kubectl set image deployment/banking-app \
  web=REGISTRY/banking-app:NEW_VERSION
```

Verify:

```bash
kubectl rollout status deployment/banking-app
```

The pipeline requires secure Kubernetes API access and narrowly scoped deployment permissions.

Avoid storing unrestricted cluster administrator kubeconfig files in CI systems.

---

## 172. What is GitOps?

GitOps uses a Git repository as the declared source of truth for application and infrastructure configuration.

```text
Application Source Repository
             │
             ▼
       GitHub Actions
             │
             ▼
      Container Registry

Configuration Repository
             │
             ▼
       Argo CD / Flux
             │
             ▼
      Kubernetes Cluster
```

If Git declares three replicas but the cluster configuration is manually changed, a configured GitOps controller can detect the drift and reconcile it according to its synchronization policy.

---

## 173. Push-based CI/CD vs GitOps

| Feature | Push-based deployment | GitOps |
|---|---|---|
| Deployment initiated by | CI pipeline | Cluster reconciliation controller |
| Cluster access | CI system needs deployment access | Controller manages cluster access |
| Drift detection | Requires additional implementation | Commonly built in |
| Desired state | Pipeline or configuration | Git repository |
| Auditability | Pipeline logs and Git | Git history and controller status |
| Common tools | GitHub Actions, Jenkins | Argo CD, Flux |

A strong production architecture combines GitHub Actions for CI with Argo CD or Flux for GitOps deployment.

---

# Part 37 — Kubernetes Monitoring for SRE

## 174. Complete monitoring architecture

```text
Kubernetes Cluster
│
├── Node Metrics
│   └── Node Exporter
│
├── Container Metrics
│   └── kubelet / cAdvisor
│
├── Kubernetes Object State
│   └── kube-state-metrics
│
├── Application Metrics
│   └── Prometheus Client Libraries
│
├── Application Logs
│   └── Grafana Alloy / Fluent Bit
│
└── Distributed Traces
    └── OpenTelemetry
             │
             ▼
      Observability Backends
      │         │          │
 Prometheus    Loki       Tempo
      │         │          │
      └─────────┴──────────┘
                │
                ▼
              Grafana
```

---

## 175. Important Kubernetes monitoring components

| Component | Responsibility |
|---|---|
| Node Exporter | Linux host metrics |
| cAdvisor | Container resource metrics |
| kube-state-metrics | Kubernetes object state metrics |
| Metrics Server | Current resource metrics for Kubernetes |
| Prometheus | Collect and query time-series metrics |
| Alertmanager | Alert grouping and routing |
| Grafana | Visualization |
| Loki | Log aggregation and querying |
| Alloy | Telemetry collection and forwarding |
| Tempo | Distributed tracing backend |

---

## 176. What should an SRE monitor?

| Metric | Possible problem |
|---|---|
| Node CPU | Host saturation |
| Node memory | Memory pressure |
| Node disk | Storage exhaustion |
| Inodes | Excessive file creation |
| Pod restarts | Application instability |
| Pending Pods | Scheduling failure |
| Unavailable replicas | Reduced application availability |
| CPU throttling | CPU limits affecting performance |
| OOMKilled containers | Memory problems |
| API Server latency | Control plane degradation |
| etcd latency | Cluster state storage problems |
| HTTP error rate | Application failure |
| P99 latency | Slow user requests |
| Database connections | Database saturation |

---

## 177. Example PromQL queries

### Container restart rate

```promql
sum by (namespace, pod) (
  increase(
    kube_pod_container_status_restarts_total[15m]
  )
)
```

### Deployment unavailable replicas

```promql
kube_deployment_status_replicas_unavailable
```

### Container CPU usage

```promql
sum by (namespace, pod) (
  rate(
    container_cpu_usage_seconds_total{
      container!="",
      container!="POD"
    }[5m]
  )
)
```

### Container memory usage

```promql
sum by (namespace, pod) (
  container_memory_working_set_bytes{
    container!="",
    container!="POD"
  }
)
```

### Application P99 latency

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(
      day5_request_duration_seconds_bucket[5m]
    )
  )
)
```

The final query calculates an estimated 99th-percentile request duration from classic Prometheus histogram buckets.

These queries require the corresponding metrics to be collected by your monitoring configuration.

---

# Part 38 — Kubernetes Logging

## 178. Where are Kubernetes logs stored?

Applications generally write logs to stdout and stderr.

```text
Application Container
        │
        ▼
Container Runtime
        │
        ▼
Node Log Files
        │
        ▼
Log Collection Agent
        │
        ▼
Centralized Log Storage
```

Common node locations:

```text
/var/log/pods/
/var/log/containers/
```

Inspect application logs:

```bash
kubectl logs POD_NAME
```

Follow:

```bash
kubectl logs -f POD_NAME
```

Previous terminated container instance:

```bash
kubectl logs POD_NAME --previous
```

Specific container:

```bash
kubectl logs POD_NAME -c CONTAINER_NAME
```

---

## 179. Why centralized logging is necessary

When a Pod is deleted, its node-local logs may eventually disappear.

If the entire node fails, local logs may become inaccessible.

Centralized logging allows SRE teams to investigate application failures across nodes and namespaces.

For banking workloads:

```text
Application-side sanitization
             │
             ▼
Container Logs
             │
             ▼
Alloy / Fluent Bit
             │
             ▼
Additional filtering and routing
             │
             ▼
Restricted Log Storage
```

Passwords, OTPs, PINs, CVVs, full authentication tokens and unnecessary customer information should not enter ordinary application logs.

---

# Part 39 — Kubernetes Troubleshooting

## 180. General troubleshooting workflow

```text
Application Failure
        │
        ▼
Check Deployment
        │
        ▼
Check Pods
        │
        ▼
Check Events
        │
        ▼
Check Logs
        │
        ▼
Check Resource Usage
        │
        ▼
Check Service and Endpoints
        │
        ▼
Check DNS and NetworkPolicies
        │
        ▼
Check Storage and Dependencies
        │
        ▼
Check Node and Runtime
        │
        ▼
Identify Root Cause
```

---

## 181. Scenario 1 — Node NotReady

Investigate:

```bash
kubectl get nodes -o wide
```

```bash
kubectl describe node NODE_NAME
```

On the affected node:

```bash
sudo systemctl status kubelet
```

```bash
sudo systemctl status containerd
```

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

```bash
free -h
df -h
df -i
ip route
```

Possible causes:

| Cause | Explanation |
|---|---|
| kubelet stopped | Node cannot report status |
| Runtime failure | Container runtime unavailable |
| CNI failure | Pod networking unavailable |
| Disk pressure | Insufficient storage |
| Memory pressure | Insufficient memory |
| Network failure | API Server unreachable |
| Certificate problem | Authentication failure |

---

## 182. Scenario 2 — Pod Pending

```bash
kubectl describe pod POD_NAME
```

Check Events.

Common reasons:

| Reason | Investigation |
|---|---|
| Insufficient CPU | Resource requests and node allocatable CPU |
| Insufficient memory | Memory requests |
| Untolerated taint | Taints and tolerations |
| Node affinity mismatch | Node labels |
| Unbound PVC | Storage configuration |
| Topology conflict | Node and volume placement |
| Unschedulable nodes | Cordon status |

Inspect:

```bash
kubectl get nodes
kubectl get pvc
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 183. Scenario 3 — ImagePullBackOff

```bash
kubectl describe pod POD_NAME
```

Possible causes:

| Cause | Explanation |
|---|---|
| Incorrect image name | Repository unavailable |
| Incorrect tag | Image version does not exist |
| Private registry | Authentication required |
| Missing imagePullSecret | Registry credentials unavailable |
| Network problem | Registry unreachable |
| Architecture mismatch | Unsupported image platform |

Inspect the configured image:

```bash
kubectl get pod POD_NAME \
  -o jsonpath='{.spec.containers[*].image}'
```

On the node:

```bash
sudo crictl images
```

---

## 184. Scenario 4 — CrashLoopBackOff

```bash
kubectl logs POD_NAME
```

```bash
kubectl logs POD_NAME --previous
```

```bash
kubectl describe pod POD_NAME
```

Common causes:

- Application startup error.
- Missing environment variables.
- Invalid database credentials.
- Incorrect startup command.
- Liveness probe failure.
- Filesystem permission problems.
- Memory limit exceeded.

CrashLoopBackOff describes repeated failures and restart backoff. It is not the root cause itself.

---

## 185. Scenario 5 — Service not working

Check:

```bash
kubectl get svc
```

```bash
kubectl describe svc banking-service
```

```bash
kubectl get pods --show-labels
```

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=banking-service
```

Verify:

```text
Service selector matches Pod labels?

Pod is Ready?

Service targetPort matches application port?

Application listens on an accessible address?

NetworkPolicy allows communication?
```

A Service can exist successfully even when it has no usable application endpoints.

---

## 186. Scenario 6 — DNS resolution failure

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

```bash
kubectl logs -n kube-system deployment/coredns
```

From a diagnostic Pod:

```bash
nslookup kubernetes.default
```

```bash
cat /etc/resolv.conf
```

Check:

- CoreDNS health.
- DNS Service.
- Pod DNS configuration.
- NetworkPolicies.
- Upstream DNS connectivity.
- CNI networking.

---

## 187. Scenario 7 — PVC remains Pending

```bash
kubectl get pvc
```

```bash
kubectl describe pvc CLAIM_NAME
```

```bash
kubectl get pv
```

```bash
kubectl get storageclass
```

Possible causes:

| Cause | Explanation |
|---|---|
| No matching PV | Static storage unavailable |
| Missing StorageClass | Dynamic provisioning configuration absent |
| CSI driver failure | Storage provisioner unavailable |
| IAM permissions | Cloud storage creation denied |
| Access mode mismatch | Storage does not support requested mode |
| Topology conflict | Storage unavailable in selected zone |
| WaitForFirstConsumer | Waiting for Pod scheduling |

---

## 188. Scenario 8 — Application permission denied

Inspect container identity:

```bash
kubectl exec POD_NAME -- id
```

Inspect mounted files:

```bash
kubectl exec POD_NAME -- ls -ln /app
```

Inspect configuration:

```bash
kubectl get pod POD_NAME -o yaml
```

Investigate:

| Area | Possible problem |
|---|---|
| runAsUser | Incorrect UID |
| runAsGroup | Incorrect GID |
| fsGroup | Volume group access |
| Volume ownership | Files owned by incompatible user |
| Read-only mount | Application attempts writes |
| Linux capabilities | Required operation restricted |
| AppArmor / SELinux | Security policy denial |

Avoid solving every permission problem with `chmod 777` or privileged containers.

---

# Part 40 — containerd Troubleshooting

## 189. Configure crictl

A common containerd CRI endpoint is:

```text
unix:///run/containerd/containerd.sock
```

Configure:

```bash
sudo tee /etc/crictl.yaml > /dev/null <<EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

Verify:

```bash
sudo crictl info
```

List containers:

```bash
sudo crictl ps
```

Include stopped containers:

```bash
sudo crictl ps -a
```

List Pod sandboxes:

```bash
sudo crictl pods
```

List images:

```bash
sudo crictl images
```

Inspect container:

```bash
sudo crictl inspect CONTAINER_ID
```

View logs:

```bash
sudo crictl logs CONTAINER_ID
```

---

## 190. Using ctr

List containerd namespaces:

```bash
sudo ctr namespaces ls
```

List Kubernetes containers:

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

### Kubernetes namespace vs containerd namespace

These are different concepts.

| Namespace | Purpose |
|---|---|
| Kubernetes Namespace | Logical organization of Kubernetes API resources |
| containerd namespace | Internal separation of containerd resources |
| Linux namespace | Kernel-level isolation |

The containerd namespace `k8s.io` can contain workloads from many Kubernetes Namespaces.

---

## 191. kubectl vs crictl vs ctr

| Tool | Communication target | Purpose |
|---|---|---|
| kubectl | Kubernetes API Server | Cluster administration |
| crictl | CRI runtime endpoint | Kubernetes runtime troubleshooting |
| ctr | containerd API | Low-level containerd administration |
| nerdctl | containerd | Docker-like container management |
| runc | OCI runtime environment | Low-level runtime operations |

For normal Kubernetes workload management, use kubectl.

For node-level runtime troubleshooting, use crictl.

---

# Part 41 — etcd Backup and Recovery

## 192. Why etcd backup is important

If etcd data is lost, the cluster may lose its Kubernetes resource state.

```text
etcd failure
│
├── Deployment definitions affected
├── Service definitions affected
├── Secret state affected
├── RBAC state affected
└── Cluster configuration affected
```

A production Kubernetes disaster recovery strategy must include etcd backups or an equivalent managed control plane recovery capability.

---

## 193. Create an etcd snapshot

For a typical kubeadm stacked etcd configuration, using a compatible installed `etcdctl`:

```bash
sudo mkdir -p /var/backups/etcd
```

```bash
sudo etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  snapshot save /var/backups/etcd/snapshot.db
```

### Flag explanation

| Flag | Purpose |
|---|---|
| `--endpoints` | etcd client endpoint |
| `--cacert` | Trusted CA certificate |
| `--cert` | Client authentication certificate |
| `--key` | Client private key |
| `snapshot save` | Create a snapshot |

Inspect snapshot using a compatible `etcdutl` version:

```bash
sudo etcdutl snapshot status \
  /var/backups/etcd/snapshot.db \
  -w table
```

etcd backups may contain highly sensitive cluster data and must be encrypted and access-controlled.

---

## 194. etcd restoration concept

```text
Verified Snapshot
       │
       ▼
Restore etcd Data Directory
       │
       ▼
Configure etcd Members
       │
       ▼
Restart Required Control Plane Components
       │
       ▼
Validate Kubernetes State
```

Restoration procedures depend on etcd version, topology, member configuration and Kubernetes recovery requirements.

Modern etcd recovery procedures for Kubernetes can require revision bumping and marking revisions compacted to ensure controllers invalidate stale caches.

Do not restore over a running production etcd data directory using an unverified generic command.

Also remember that etcd snapshots do not back up Oracle database files or other PersistentVolume contents.

---

# Part 42 — Kubernetes Certificates and Upgrades

## 195. Kubernetes certificates

kubeadm generates certificates for secure communication.

Inspect:

```bash
sudo ls -l /etc/kubernetes/pki/
```

Check expiration:

```bash
sudo kubeadm certs check-expiration
```

Certificates authenticate components and protect cluster communication.

Expired certificates can cause API Server, kubelet and etcd connectivity failures.

Certificate renewal must follow the appropriate kubeadm procedure, including required component restarts and kubeconfig updates.

---

## 196. Kubernetes upgrade workflow

A typical kubeadm upgrade follows this general sequence:

```text
Check Supported Version Upgrade Path
              │
              ▼
Backup etcd and Configuration
              │
              ▼
Upgrade kubeadm
              │
              ▼
kubeadm upgrade plan
              │
              ▼
Upgrade Control Plane
              │
              ▼
Drain Worker Node
              │
              ▼
Upgrade Worker Components
              │
              ▼
Uncordon Worker
              │
              ▼
Validate Applications
```

Inspect upgrade options:

```bash
sudo kubeadm upgrade plan
```

Kubernetes version-skew policies must be respected.

Do not upgrade all components independently to arbitrary latest versions.

---

# Part 43 — Kubernetes Reset and Cleanup

## 197. Remove application resources

Delete a Deployment:

```bash
kubectl delete deployment banking-app
```

Delete a Service:

```bash
kubectl delete service banking-service
```

Delete resources defined in a file:

```bash
kubectl delete -f deployment.yaml
```

Delete a namespace:

```bash
kubectl delete namespace banking
```

Namespace deletion can remove many application resources and may trigger associated storage cleanup.

---

## 198. Remove a worker node

From the control plane, where appropriate:

```bash
kubectl drain k8s-worker-1 \
  --ignore-daemonsets \
  --delete-emptydir-data
```

```bash
kubectl delete node k8s-worker-1
```

On the worker being removed:

```bash
sudo kubeadm reset -f
```

This is useful when rebuilding a training cluster or removing a worker permanently.

---

## 199. What does kubeadm reset do?

```bash
sudo kubeadm reset
```

Performs best-effort cleanup of changes made by kubeadm initialization or joining.

It does not necessarily remove:

- CNI configuration.
- All networking rules.
- User kubeconfig files.
- Container images.
- Application data.
- External storage resources.

For a disposable training node being rebuilt, inspect remaining files and networking configuration before performing additional cleanup.

Never run `kubeadm reset` on an active production control plane without an approved recovery or maintenance procedure.

---

# Part 44 — Production Kubernetes Architecture

## 200. Highly available cluster architecture

```text
                      Users
                        │
                        ▼
                Application Load Balancer
                        │
                        ▼
                 Gateway / Ingress
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
      AZ 1            AZ 2            AZ 3
    Worker A        Worker B        Worker C
    Banking Pod     Banking Pod     Banking Pod

                 CONTROL PLANE

             API Server Load Balancer
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
     Control Plane 1 Control Plane 2 Control Plane 3
          │             │             │
        etcd 1        etcd 2        etcd 3

                 DATABASE PLATFORM
                        │
                Persistent Storage
                        │
                 Backup and Recovery
```

A production cluster should account for control plane redundancy, etcd quorum, availability zones, workload distribution, network security, storage resilience and disaster recovery.

---

## 201. Understanding etcd quorum

etcd uses a consensus mechanism to maintain consistent distributed state.

A majority of voting members is required for normal consensus operations.

| etcd members | Majority required | Member failures tolerated |
|---:|---:|---:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

This is why odd-sized etcd clusters, commonly three or five voting members, are often preferred.

---

## 202. kubeadm vs managed Kubernetes

| Feature | kubeadm | Amazon EKS / AKS / GKE |
|---|---|---|
| Control plane installation | Self-managed | Provider-managed |
| etcd management | Self-managed | Provider-managed |
| Control plane upgrades | Administrator responsibility | Managed workflows |
| Cloud integration | Additional configuration | Stronger native integration |
| Learning Kubernetes internals | Excellent | Less direct control plane visibility |
| Operational overhead | Higher | Generally lower |
| Infrastructure flexibility | High | Provider-dependent |
| Production support | Self-managed or external support | Provider support options |

For learning Kubernetes administration, kubeadm is highly valuable.

For many enterprise production workloads, managed Kubernetes reduces operational responsibilities.

---

# Part 45 — Kubernetes, Terraform and Ansible

## 203. How all DevOps technologies work together

```text
Terraform
    │
    ├── Create VPC
    ├── Create Security Groups
    ├── Create EC2 Instances
    └── Create Supporting Infrastructure
             │
             ▼
Ansible
    │
    ├── Configure Linux
    ├── Install containerd
    ├── Install Kubernetes Components
    └── Configure Nodes
             │
             ▼
kubeadm
    │
    ├── Initialize Control Plane
    └── Join Worker Nodes
             │
             ▼
Kubernetes
    │
    ├── Deploy Applications
    ├── Manage Networking
    ├── Manage Storage
    └── Recover and Scale Workloads
```

Application delivery:

```text
Git
 │
 ▼
GitHub
 │
 ▼
GitHub Actions
 │
 ▼
Docker Build
 │
 ▼
Container Registry
 │
 ▼
Kubernetes / GitOps
 │
 ▼
Prometheus + Grafana + Loki
```

### Responsibility of each technology

| Technology | Primary responsibility |
|---|---|
| Linux | Operating system |
| Shell scripting | Command automation |
| Git | Source version control |
| GitHub | Repository and collaboration |
| GitHub Actions | CI/CD |
| Docker | Application image construction |
| containerd | Container execution |
| Kubernetes | Workload orchestration |
| Terraform | Infrastructure provisioning |
| Ansible | System configuration |
| Helm | Kubernetes application packaging |
| Argo CD | GitOps reconciliation |
| Prometheus | Metrics |
| Grafana | Visualization |
| Loki | Logs |
| Oracle | Relational database |

---

# Part 46 — Recommended Kubernetes Practical Learning Sequence

For your SRE and DevOps training, I recommend the following progression.

| Lab | Topic | Practical outcome |
|---:|---|---|
| 1 | Linux preparation | Configure swap, kernel modules and sysctl |
| 2 | containerd | Install and verify runtime |
| 3 | kubeadm | Create control plane |
| 4 | CNI | Establish cluster networking |
| 5 | Worker nodes | Join nodes |
| 6 | Cluster inspection | Understand system components |
| 7 | Static Pods | Inspect control plane manifests |
| 8 | kubectl | Execute basic administrative commands |
| 9 | YAML | Create declarative resources |
| 10 | Pods | Run first application |
| 11 | Multi-container Pods | Understand shared networking |
| 12 | Labels and selectors | Organize workloads |
| 13 | ReplicaSets | Observe self-healing |
| 14 | Deployments | Manage applications |
| 15 | Scaling | Change replica count |
| 16 | Rolling updates | Update application |
| 17 | Rollback | Recover previous release |
| 18 | Pod networking | Inspect IPs and interfaces |
| 19 | ClusterIP | Internal application communication |
| 20 | NodePort | External application access |
| 21 | EndpointSlices | Troubleshoot Service routing |
| 22 | CoreDNS | Test service discovery |
| 23 | Ingress | HTTP routing |
| 24 | Gateway API | Advanced routing concepts |
| 25 | Namespaces | Organize applications |
| 26 | ConfigMaps | Application configuration |
| 27 | Secrets | Credential injection |
| 28 | Liveness | Container recovery |
| 29 | Readiness | Traffic management |
| 30 | Startup probes | Slow application startup |
| 31 | Resource requests and limits | Resource management |
| 32 | ResourceQuota and LimitRange | Namespace governance |
| 33 | Metrics Server | Resource monitoring |
| 34 | HPA | Automatic Pod scaling |
| 35 | emptyDir | Shared temporary storage |
| 36 | hostPath | Understand node-local storage |
| 37 | PV and PVC | Persistent storage |
| 38 | StorageClass and CSI | Dynamic storage |
| 39 | StatefulSet | Stateful application identity |
| 40 | Oracle connectivity | Application-to-database communication |
| 41 | DaemonSet | Node-level workloads |
| 42 | Job | Batch workloads |
| 43 | CronJob | Scheduled workloads |
| 44 | Scheduling | Node selectors and affinity |
| 45 | Taints and tolerations | Dedicated workloads |
| 46 | Node maintenance | Cordon, drain and uncordon |
| 47 | RBAC | Restricted access |
| 48 | NetworkPolicy | Network security |
| 49 | SecurityContext | Container hardening |
| 50 | Helm | Application packaging |
| 51 | GitHub Actions | Automated deployment |
| 52 | Prometheus and Grafana | Monitoring |
| 53 | Centralized logging | Application troubleshooting |
| 54 | etcd backup | Cluster state recovery |
| 55 | Runtime troubleshooting | crictl and containerd |
| 56 | Production incident | End-to-end root cause analysis |

---

# Part 47 — Kubernetes Command Cheat Sheet

## Cluster administration

| Command | Purpose |
|---|---|
| `kubectl cluster-info` | Cluster endpoint information |
| `kubectl get nodes` | List nodes |
| `kubectl describe node` | Detailed node information |
| `kubectl api-resources` | Available API resources |
| `kubectl api-versions` | Available API versions |
| `kubectl get events -A` | Cluster-wide events |
| `kubectl top nodes` | Node resource metrics |

## Application management

| Command | Purpose |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get pods -A` | Pods across namespaces |
| `kubectl get pods -o wide` | Additional Pod details |
| `kubectl describe pod` | Detailed Pod information |
| `kubectl apply -f` | Apply manifest |
| `kubectl delete -f` | Delete manifest resources |
| `kubectl edit deployment` | Edit live Deployment |
| `kubectl scale deployment` | Change replica count |
| `kubectl rollout status` | Check rollout |
| `kubectl rollout undo` | Rollback |
| `kubectl rollout restart` | Restart managed workload |
| `kubectl logs` | Container logs |
| `kubectl logs --previous` | Previous container logs |
| `kubectl exec -it` | Execute interactive command |

## Networking

| Command | Purpose |
|---|---|
| `kubectl get svc` | List Services |
| `kubectl get endpointslices` | Inspect Service endpoints |
| `kubectl get ingress` | List Ingress resources |
| `kubectl get networkpolicy` | List network policies |
| `kubectl port-forward` | Temporary application access |
| `kubectl get pods -o wide` | Inspect Pod IP addresses |

## Storage

| Command | Purpose |
|---|---|
| `kubectl get pv` | PersistentVolumes |
| `kubectl get pvc` | PersistentVolumeClaims |
| `kubectl get sc` | StorageClasses |
| `kubectl describe pvc` | Storage troubleshooting |
| `kubectl get csidrivers` | CSI drivers |

## Security

| Command | Purpose |
|---|---|
| `kubectl get roles` | Namespaced Roles |
| `kubectl get clusterroles` | ClusterRoles |
| `kubectl get rolebindings` | Namespaced bindings |
| `kubectl get clusterrolebindings` | Cluster-wide bindings |
| `kubectl get sa` | ServiceAccounts |
| `kubectl auth can-i` | Permission verification |
| `kubectl get secrets` | Secret metadata |

## Node maintenance

| Command | Purpose |
|---|---|
| `kubectl cordon` | Restrict new scheduling |
| `kubectl drain` | Evict applicable workloads |
| `kubectl uncordon` | Enable scheduling |
| `kubectl taint` | Configure scheduling restrictions |
| `kubectl label node` | Assign node labels |

## Runtime troubleshooting

| Command | Purpose |
|---|---|
| `sudo crictl ps` | Running containers |
| `sudo crictl ps -a` | All containers |
| `sudo crictl pods` | Pod sandboxes |
| `sudo crictl images` | Runtime images |
| `sudo crictl logs` | Container logs |
| `sudo ctr -n k8s.io containers ls` | containerd container metadata |
| `sudo ctr -n k8s.io tasks ls` | Running containerd tasks |
| `sudo journalctl -u kubelet` | kubelet logs |
| `sudo journalctl -u containerd` | Runtime logs |

---

# Part 48 — Important kubectl Flags

| Flag | Purpose |
|---|---|
| `-n` | Select namespace |
| `-A` | All namespaces |
| `-o wide` | Additional information |
| `-o yaml` | YAML output |
| `-o json` | JSON output |
| `-o jsonpath` | Extract selected fields |
| `-l` | Label selector |
| `-w` | Watch changes |
| `-f` | Resource manifest file |
| `-k` | Kustomize directory |
| `-c` | Select container |
| `-i` | Interactive standard input |
| `-t` | Allocate terminal |
| `--dry-run=client` | Generate or validate locally without creation |
| `--dry-run=server` | Ask server to process without persisting resource |
| `--context` | Select kubeconfig context |
| `--previous` | Previous container logs |
| `--show-labels` | Display resource labels |

Discover supported fields directly from the cluster:

```bash
kubectl explain deployment
```

```bash
kubectl explain deployment.spec
```

```bash
kubectl explain pod.spec.containers.resources
```

```bash
kubectl explain service.spec --recursive
```

`kubectl explain` is particularly useful because it provides API schema information relevant to the connected Kubernetes environment.

---

# Official Learning Resources

| Resource | Purpose |
|---|---|
| [Kubernetes Documentation](https://kubernetes.io/docs/?utm_source=chatgpt.com) | Complete Kubernetes documentation |
| [Kubernetes Releases](https://kubernetes.io/releases/?utm_source=chatgpt.com) | Supported Kubernetes versions |
| [Kubernetes Architecture](https://kubernetes.io/docs/concepts/architecture/?utm_source=chatgpt.com) | Cluster architecture |
| [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/?utm_source=chatgpt.com) | Official installation |
| [Creating a kubeadm Cluster](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/?utm_source=chatgpt.com) | Cluster creation |
| [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/?utm_source=chatgpt.com) | Runtime configuration |
| [Kubernetes Workloads](https://kubernetes.io/docs/concepts/workloads/?utm_source=chatgpt.com) | Pods and controllers |
| [Kubernetes Networking](https://kubernetes.io/docs/concepts/services-networking/?utm_source=chatgpt.com) | Services and networking |
| [Gateway API](https://gateway-api.sigs.k8s.io/?utm_source=chatgpt.com) | Modern traffic routing |
| [Kubernetes Storage](https://kubernetes.io/docs/concepts/storage/?utm_source=chatgpt.com) | Persistent storage |
| [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/?utm_source=chatgpt.com) | Authorization |
| [Kubernetes Security](https://kubernetes.io/docs/concepts/security/?utm_source=chatgpt.com) | Security concepts |
| [Kubernetes Troubleshooting](https://kubernetes.io/docs/tasks/debug/?utm_source=chatgpt.com) | Troubleshooting |
| [Helm Documentation](https://helm.sh/docs/?utm_source=chatgpt.com) | Kubernetes packaging |
| [Argo CD Documentation](https://argo-cd.readthedocs.io/?utm_source=chatgpt.com) | GitOps |
| [Prometheus Documentation](https://prometheus.io/docs/?utm_source=chatgpt.com) | Monitoring |
| [Cilium Documentation](https://docs.cilium.io/?utm_source=chatgpt.com) | Advanced networking |
| [Calico Documentation](https://docs.tigera.io/?utm_source=chatgpt.com) | Networking and policies |
| [etcd Documentation](https://etcd.io/docs/?utm_source=chatgpt.com) | Cluster state storage |

---

# The Most Important Kubernetes Concepts to Remember

```text
Cluster              → Collection of participating nodes

Control Plane        → Manages cluster state

API Server           → Central communication interface

etcd                 → Stores Kubernetes resource state

Scheduler            → Selects nodes for Pods

Controller Manager   → Reconciles desired and observed state

kubelet              → Manages Pods on a node

containerd           → Container runtime

CRI                  → Runtime communication interface

CNI                  → Container networking interface

CSI                  → Container storage interface

Pod                  → Smallest deployable execution unit

ReplicaSet           → Maintains desired Pod count

Deployment           → Manages stateless workload rollouts

Service              → Stable application network access

EndpointSlice        → Service endpoint information

CoreDNS              → Cluster DNS and service discovery

Ingress              → HTTP/HTTPS routing configuration

Gateway API          → Advanced traffic routing APIs

Namespace            → Logical resource organization

ConfigMap            → Non-sensitive configuration

Secret               → Sensitive configuration

Liveness Probe       → Determines when a container needs restarting

Readiness Probe      → Determines traffic eligibility

Startup Probe        → Handles application initialization

Resource Request     → Scheduling resource requirement

Resource Limit       → Resource consumption constraint

HPA                  → Horizontal workload scaling

PersistentVolume     → Persistent storage resource

PVC                  → Storage request

StorageClass         → Storage provisioning configuration

StatefulSet          → Stable stateful workload identity

DaemonSet            → Node-specific workload management

Job                  → Completion-based workload

CronJob              → Scheduled workload

RBAC                 → Kubernetes API permissions

NetworkPolicy        → Pod network access restrictions

SecurityContext      → Workload security configuration

Helm                 → Kubernetes application packaging

Operator             → Application-specific automation

GitOps               → Git-based desired state reconciliation
```

---

# The Fundamental Difference Between Docker and Kubernetes

```text
Docker:

Run this container on this machine.


Kubernetes:

Maintain this application in its desired state
across the available cluster infrastructure.
```

The most important skill of a Kubernetes engineer is understanding how the individual components work together.

When an application fails, you should be able to determine whether the problem originates from:

```text
Application Code
      ↓
Container Image
      ↓
Container Runtime
      ↓
Pod Configuration
      ↓
Resource Management
      ↓
Scheduling
      ↓
Service Networking
      ↓
DNS
      ↓
NetworkPolicy
      ↓
Persistent Storage
      ↓
Linux Operating System
      ↓
Cloud Infrastructure
```

Once you understand these layers, Kubernetes troubleshooting becomes a systematic extension of Linux, networking, storage, Docker and application troubleshooting rather than simply memorizing kubectl commands.

---

**Training assumptions and limitations:** This guide follows your existing Ubuntu 24.04, AWS `us-east-1`, t3.medium, kubeadm and containerd training architecture. I have selected Flannel as a simple introductory networking example and Calico or Cilium for advanced network security. The installation commands, manifests and practical exercises have not been executed against your actual cluster. Current Kubernetes releases, CNI compatibility, controller releases and container image tags have not been live-verified, so the installation section deliberately uses a version placeholder. AWS load balancer and dynamic EBS provisioning exercises will also require additional controllers and IAM permissions beyond your restricted EC2-only participant permissions.
