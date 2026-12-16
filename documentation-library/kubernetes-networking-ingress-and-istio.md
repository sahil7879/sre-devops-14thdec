# Kubernetes Networking, Ingress and Istio
## Complete Beginner-to-Advanced Guide for DevOps and SRE with End-to-End Incident Troubleshooting Labs

Kubernetes networking is one of the most important concepts for a DevOps or SRE engineer. Understanding how to deploy an application is only the beginning. In production, you must also understand how requests reach applications, how containers communicate across nodes, how traffic is distributed, how services are secured and how networking failures are diagnosed.

We will build upon Linux networking, Docker networking and Kubernetes fundamentals.

The learning progression will be:

```text
Linux Networking
       |
Docker Networking
       |
Kubernetes Pod Networking
       |
Container Network Interface (CNI)
       |
Kubernetes Services
       |
CoreDNS and Service Discovery
       |
Network Policies
       |
Ingress and Gateway API
       |
Istio Service Mesh
       |
Traffic Management and Security
       |
Observability
       |
End-to-End Incident Troubleshooting
```

For the practical exercises, we will use a kubeadm-based Kubernetes cluster on Ubuntu 24.04 EC2 instances with containerd as the container runtime.

---

# Part 1 — Networking Fundamentals

## 1. Why Does Kubernetes Need Its Own Networking Model?

Consider a traditional application deployed on three Linux servers.

```text
Frontend Server
192.168.1.10
       |
       v
Backend Server
192.168.1.20
       |
       v
Database Server
192.168.1.30
```

Each server has a relatively stable IP address. Applications can communicate using IP addresses or DNS names.

Now consider Kubernetes.

```text
Worker Node 1
 |
 |-- Frontend Pod: 10.244.1.5
 |-- Backend Pod:  10.244.1.6

Worker Node 2
 |
 |-- Backend Pod:  10.244.2.8
 |-- Backend Pod:  10.244.2.9
```

Pods are temporary resources.

When a Pod crashes, is deleted, or is rescheduled:

- Its replacement may have a different IP address.
- It may run on another worker node.
- The number of application replicas may change.
- Existing connections may be interrupted.

Hardcoding Pod IP addresses into application configurations would make the application unreliable.

Kubernetes therefore provides networking mechanisms for dynamic workloads.

| Requirement | Kubernetes mechanism |
|---|---|
| Give workloads IP addresses | CNI plugin |
| Communication between Pods | Pod networking |
| Stable application endpoint | Service |
| Application discovery | CoreDNS |
| External application access | NodePort, LoadBalancer, Ingress, Gateway API |
| Network isolation | NetworkPolicy |
| Advanced service-to-service traffic management | Service mesh |
| Encrypted workload communication | Istio mTLS or alternative mechanisms |
| Network observability | Prometheus, Istio telemetry, CNI observability tools |

---

## 2. The Kubernetes Networking Model

The fundamental Kubernetes networking model expects that:

1. Pods can communicate with other Pods without requiring NAT between their Pod IP addresses.
2. Nodes can communicate with Pods.
3. Containers inside the same Pod share a network namespace.
4. Every Pod has its own IP address within the cluster network.

Network policies and other security mechanisms can restrict otherwise permitted communication.

```text
                     Kubernetes Cluster

        Worker Node 1                 Worker Node 2
       172.31.10.11                  172.31.10.12
              |                             |
       ----------------              ----------------
       |              |              |              |
     Pod A          Pod B          Pod C          Pod D
  10.244.1.5     10.244.1.6     10.244.2.5     10.244.2.6
       |                                            |
       ----------------------------------------------
                   Pod-to-Pod Communication
```

Pod IP addresses belong to the Pod network, while node IP addresses belong to the underlying infrastructure network.

---

## 3. Important IP Address Types in Kubernetes

| IP address type | Example | Purpose |
|---|---|---|
| Node private IP | `172.31.10.11` | Communication between infrastructure nodes |
| Node public IP | `54.x.x.x` | External access where configured |
| Pod IP | `10.244.1.5` | Identifies an individual Pod |
| Service ClusterIP | `10.96.20.15` | Stable virtual application endpoint |
| LoadBalancer IP | Provider-assigned address | External or internal load balancing |
| Loopback IP | `127.0.0.1` | Communication within a network namespace |
| External IP | Environment-dependent | Access from outside the cluster |

Inspect node addresses:

```bash
kubectl get nodes -o wide
```

Inspect Pod addresses:

```bash
kubectl get pods -A -o wide
```

Inspect Service addresses:

```bash
kubectl get services -A
```

### Command explanation

| Flag | Purpose |
|---|---|
| `-A` | Display resources from all namespaces |
| `-o wide` | Display additional information, including IP addresses and node placement |
| `-n` | Select a namespace |
| `-o yaml` | Display the complete resource definition in YAML |

---

## 4. Kubernetes Network CIDRs

A Kubernetes cluster generally has multiple network address ranges.

Example:

```text
AWS VPC CIDR:       172.31.0.0/16

Pod Network CIDR:  10.244.0.0/16

Service CIDR:      10.96.0.0/12
```

| Network | Allocates addresses to |
|---|---|
| VPC CIDR | EC2 instances and other VPC resources |
| Pod CIDR | Kubernetes Pods |
| Service CIDR | Kubernetes Services |

The ranges should not overlap with each other or with networks that the cluster needs to access.

During kubeadm initialization, a Pod network CIDR may be specified:

```bash
sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.96.0.0/12
```

The selected Pod CIDR must be compatible with the CNI configuration.

Do not rerun `kubeadm init` on an existing working cluster simply to change these settings.

Inspect an existing cluster:

```bash
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,POD-CIDR:.spec.podCIDR'
```

On the control-plane node:

```bash
sudo grep -E 'cluster-cidr|service-cluster-ip-range' \
  /etc/kubernetes/manifests/*.yaml
```

---

# Part 2 — Linux Networking Behind Kubernetes

## 5. Network Namespaces

A Linux network namespace provides an isolated networking environment.

Each network namespace can have its own:

- Network interfaces.
- IP addresses.
- Routing tables.
- Network sockets.
- Firewall configuration.
- Loopback interface.

```text
Linux Kernel
 |
 |-- Host Network Namespace
 |     |-- ens5
 |     |-- 172.31.10.11
 |
 |-- Pod A Network Namespace
 |     |-- eth0
 |     |-- 10.244.1.5
 |
 |-- Pod B Network Namespace
       |-- eth0
       |-- 10.244.1.6
```

Containers in different Pods normally have separate network namespaces.

Containers in the same Pod share the Pod's network namespace.

This is why containers in the same Pod can communicate using `localhost`.

Inspect Linux namespaces:

```bash
sudo lsns -t net
```

| Flag | Meaning |
|---|---|
| `-t net` | Display network namespaces only |

Inspect the current network namespace:

```bash
readlink /proc/self/ns/net
```

---

## 6. Virtual Ethernet Interfaces — veth

A veth pair acts like a virtual Ethernet cable connecting two networking environments.

```text
Pod Network Namespace             Host Network Namespace

       eth0 <--------------------------> veth1234
   10.244.1.5
```

Packets entering one end of the veth pair emerge from the other end.

Many CNI implementations use veth interfaces to connect Pods to the node network.

Inspect interfaces:

```bash
ip link show
```

Display only veth interfaces:

```bash
ip link show type veth
```

Display addresses in a compact format:

```bash
ip -br addr
```

The exact interface architecture depends on the CNI. Some implementations use different datapaths or interface types.

---

## 7. Linux Bridges

A Linux bridge acts like a virtual Layer 2 network switch.

```text
                Linux Bridge
                   cni0
              /      |      \
             /       |       \
          veth1    veth2    veth3
            |        |        |
          Pod A    Pod B    Pod C
```

A bridge-based CNI can use this mechanism to connect multiple Pods on the same node.

Inspect bridges:

```bash
ip link show type bridge
```

```bash
bridge link
```

Inspect the forwarding database:

```bash
bridge fdb show
```

Not every CNI uses a Linux bridge. For example, routed and eBPF-based networking implementations may use different mechanisms.

---

## 8. Linux Routing

When a Pod sends a packet to another Pod on a different node, the network must determine how to reach the destination.

Inspect routing tables:

```bash
ip route
```

Inspect all routing tables:

```bash
ip route show table all
```

Determine how a destination would be reached:

```bash
ip route get 10.244.2.5
```

Illustrative output:

```text
10.244.2.5 via 10.244.2.0 dev flannel.1
```

This indicates that traffic for the destination is routed through a Flannel interface.

Actual output depends on the CNI configuration.

---

## 9. IP Forwarding

Linux must be able to forward packets between network interfaces when the networking implementation requires it.

Check:

```bash
sysctl net.ipv4.ip_forward
```

Expected in many Kubernetes configurations:

```text
net.ipv4.ip_forward = 1
```

Enable temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persist:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-network.conf
net.ipv4.ip_forward = 1
EOF
```

Apply:

```bash
sudo sysctl --system
```

| Command | Purpose |
|---|---|
| `sysctl` | Read or modify kernel parameters |
| `-w` | Write a kernel parameter |
| `tee` | Write input to a file while displaying it |
| `--system` | Load system-wide sysctl configuration files |

Follow the requirements of your selected CNI rather than applying unrelated kernel settings blindly.

---

## 10. Netfilter, iptables, nftables and eBPF

Kubernetes networking implementations use Linux networking capabilities to process packets.

| Technology | Purpose |
|---|---|
| Netfilter | Linux kernel packet processing framework |
| iptables | Configure packet filtering and NAT rules |
| nftables | Modern Linux packet filtering framework |
| IPVS | Kernel-based Layer 4 load balancing |
| eBPF | Programmable kernel-level networking and observability |

Inspect iptables rules:

```bash
sudo iptables -L -n -v
```

Inspect NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

Inspect nftables:

```bash
sudo nft list ruleset
```

### Flag explanation

| Flag | Meaning |
|---|---|
| `-L` | List rules |
| `-n` | Display numeric IP addresses and ports |
| `-v` | Display detailed information |
| `-t nat` | Select the NAT table |

Do not flush iptables or nftables rules on a Kubernetes node. Doing so can disrupt cluster networking.

---

# Part 3 — Container Network Interface (CNI)

## 11. What Is CNI?

CNI stands for **Container Network Interface**.

It is a specification and ecosystem for configuring container networking.

Kubernetes does not independently implement every aspect of Pod networking. A compatible networking implementation provides that functionality.

```text
Kubernetes Scheduler
         |
         v
Pod Assigned to Node
         |
         v
Kubelet
         |
         v
Container Runtime
         |
         v
CNI Plugin
         |
         |-- Allocate Pod IP
         |-- Configure Interfaces
         |-- Configure Routes
         |-- Establish Connectivity
         |
         v
Pod Network Ready
```

With containerd, the runtime invokes the configured CNI plugins when setting up Pod sandbox networking.

---

## 12. Popular Kubernetes CNI Implementations

| CNI | Networking approach | NetworkPolicy support | Typical use |
|---|---|---|---|
| Flannel | Overlay or routed networking | Not by itself | Simple training clusters |
| Calico | Routing, overlays and optional eBPF | Yes | Enterprise networking and security |
| Cilium | eBPF-based networking | Yes | Advanced networking and observability |
| AWS VPC CNI | AWS VPC-native Pod networking | Supported configurations | Amazon EKS |
| Azure CNI | Azure-integrated networking | Depends on configuration | AKS |
| GKE networking | Google Cloud-integrated networking | Supported configurations | GKE |
| Antrea | Open vSwitch-based networking | Yes | Enterprise environments |
| Multus | Multiple network interfaces | Depends on delegated plugins | Telecom and specialized workloads |

### Which CNI should you use?

| Scenario | Suitable choice |
|---|---|
| Learning basic Pod communication | Flannel |
| Learning NetworkPolicy and enterprise networking | Calico |
| Learning eBPF and advanced network observability | Cilium |
| AWS-managed Kubernetes | AWS VPC CNI or supported alternative |
| Multiple interfaces per Pod | Multus |

For the complete practical guide, Calico or Cilium is preferable because the NetworkPolicy exercises require a policy-enforcing CNI.

If your existing kubeadm cluster uses Flannel alone, you can still perform most of the networking, Ingress and Istio labs, but the NetworkPolicy enforcement exercises require additional support.

---

## 13. CNI Configuration Files

On a Kubernetes node:

```bash
sudo ls -lah /etc/cni/net.d/
```

Typical CNI binaries:

```bash
sudo ls -lah /opt/cni/bin/
```

Inspect containerd configuration:

```bash
sudo containerd config dump
```

Inspect system networking Pods:

```bash
kubectl get pods -A -o wide
```

Inspect DaemonSets:

```bash
kubectl get daemonsets -A
```

CNI agents commonly run as DaemonSets because networking components are needed on every participating node.

---

## 14. Overlay Networking

An overlay network creates a logical network over an existing physical or virtual network.

Consider two EC2 instances.

```text
Node 1: 172.31.10.11
Node 2: 172.31.10.12

Pod A: 10.244.1.5
Pod B: 10.244.2.5
```

The AWS VPC may not directly know how to route to the Pod IP ranges.

An overlay CNI can encapsulate Pod traffic inside packets addressed to the node IP addresses.

```text
Original Packet

Source:      10.244.1.5
Destination: 10.244.2.5

Encapsulated Packet

Outer Source:      172.31.10.11
Outer Destination: 172.31.10.12

Inner Source:      10.244.1.5
Inner Destination: 10.244.2.5
```

The receiving node removes the encapsulation and delivers the original packet to the destination Pod.

---

## 15. VXLAN

VXLAN stands for Virtual Extensible LAN.

It is a common encapsulation technology used in overlay networks.

```text
Pod A
  |
Node A
  |
VXLAN Encapsulation
  |
AWS VPC Network
  |
VXLAN Decapsulation
  |
Node B
  |
Pod B
```

Common VXLAN ports include UDP 4789 and, for typical Linux Flannel VXLAN configurations, UDP 8472.

The actual port depends on the implementation.

Inspect VXLAN interfaces:

```bash
ip -d link show type vxlan
```

Capture a small number of VXLAN packets:

```bash
sudo tcpdump -ni any -c 10 'udp port 8472 or udp port 4789'
```

Only perform packet captures on authorized training systems.

---

## 16. Overlay vs Underlay Networking

| Feature | Overlay networking | Native/routed networking |
|---|---|---|
| Pod traffic | May be encapsulated | Routed without overlay encapsulation |
| Infrastructure routing requirements | Often simpler | May require route integration |
| Packet overhead | Additional encapsulation overhead | Usually lower |
| MTU considerations | Important | Still relevant |
| Examples | Flannel VXLAN, Calico VXLAN | Calico routed modes, cloud-native CNI modes |

---

## 17. MTU and Kubernetes Networking

MTU stands for Maximum Transmission Unit.

A typical Ethernet MTU is 1500 bytes.

Overlay encapsulation adds extra headers, reducing the space available for the original packet.

```text
Physical Network MTU: 1500

Overlay Header:       Approximately 50 bytes
Pod Network MTU:      Approximately 1450 bytes
```

These numbers are illustrative; the actual overhead depends on encapsulation and IP version.

Inspect MTU:

```bash
ip link show
```

Test IPv4 packet size where ICMP is permitted:

```bash
ping -M do -s 1400 -c 4 DESTINATION_IP
```

| Flag | Purpose |
|---|---|
| `-M do` | Prevent fragmentation for the test |
| `-s 1400` | Set ICMP payload size |
| `-c 4` | Send four packets |

An MTU mismatch can cause a particularly confusing incident: small requests succeed, while large requests or TLS connections fail.

---

# Part 4 — Pod-to-Pod Communication

## 18. Containers Inside the Same Pod

```text
Pod
 |
 |-- Application Container
 |     Port 8080
 |
 |-- Sidecar Container
       Port 9090

Shared Pod IP: 10.244.1.5
```

The containers share the network namespace.

The sidecar can access the application using:

```text
http://127.0.0.1:8080
```

They cannot normally bind the same IP address and port simultaneously.

This networking behavior is fundamental to Istio's sidecar architecture.

---

## 19. Pods on the Same Node

```text
Pod A
10.244.1.5
     |
Virtual Network Interface
     |
Node Networking Datapath
     |
Virtual Network Interface
     |
Pod B
10.244.1.6
```

Traffic may remain within the node's networking datapath.

The physical EC2 network interface may not carry that traffic.

---

## 20. Pods on Different Nodes

```text
Pod A
10.244.1.5
     |
Worker Node 1
172.31.10.11
     |
Underlying VPC Network
     |
Worker Node 2
172.31.10.12
     |
Pod B
10.244.2.5
```

The CNI is responsible for providing the required network path.

Common failure causes include:

| Problem | Impact |
|---|---|
| CNI agent unavailable | Pod networking failure |
| Missing routes | Cross-node connectivity failure |
| Security Group blocking overlay traffic | Same-node communication may work, cross-node fails |
| Incorrect MTU | Large packets fail |
| NetworkPolicy | Selected communication denied |
| Incorrect IP allocation | Pod cannot obtain an IP |

---

# Part 5 — Kubernetes Services

## 21. Why Do We Need a Service?

Suppose a backend Deployment contains three Pods.

```text
Backend Pod 1: 10.244.1.5
Backend Pod 2: 10.244.2.6
Backend Pod 3: 10.244.2.7
```

If the frontend directly connects to `10.244.1.5`, the application may fail when that Pod is replaced.

A Service provides a stable endpoint.

```text
Frontend
    |
    v
backend-service
10.96.20.15:80
    |
    |-------------------|-------------------|
    v                   v                   v
Backend Pod 1      Backend Pod 2      Backend Pod 3
```

The Service selects Pods using labels and selectors.

---

## 22. How Services Select Pods

Deployment labels:

```yaml
metadata:
  labels:
    app: backend
```

Service selector:

```yaml
selector:
  app: backend
```

Inspect labels:

```bash
kubectl get pods --show-labels
```

Select Pods:

```bash
kubectl get pods -l app=backend
```

| Flag | Purpose |
|---|---|
| `--show-labels` | Display resource labels |
| `-l` | Filter resources using a label selector |

A Service can exist successfully even when it has no usable backend Pods.

---

## 23. Service Port vs TargetPort vs NodePort

```yaml
ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

```text
External Client
       |
       | NodePort 30080
       v
Kubernetes Node
       |
       | Service Port 80
       v
Kubernetes Service
       |
       | TargetPort 8080
       v
Application Container
```

| Field | Meaning |
|---|---|
| `port` | Port exposed by the Service |
| `targetPort` | Destination port on the backend Pod |
| `nodePort` | Port exposed through participating nodes |
| `containerPort` | Declarative information about the container port |

Declaring `containerPort: 8080` does not automatically start an application listening on that port.

---

## 24. ClusterIP Service

ClusterIP is the default Kubernetes Service type.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
```

Typical use:

```text
Frontend Pod → Backend Service → Backend Pods
```

ClusterIP is primarily intended for access from within the cluster network.

---

## 25. NodePort Service

A NodePort Service exposes an application through a port on participating Kubernetes nodes.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: NodePort
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

The default NodePort allocation range is:

```text
30000–32767
```

Access:

```bash
curl http://NODE_PRIVATE_IP:30080
```

If accessing through an EC2 public IP, the appropriate routing and Security Group rules must exist.

Do not open the entire NodePort range to the internet.

---

## 26. LoadBalancer Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  type: LoadBalancer
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 8080
```

Architecture:

```text
External Client
       |
Cloud Load Balancer
       |
Kubernetes Service / Backend Targets
       |
Application Pods
```

In a managed Kubernetes environment, a cloud integration may provision the corresponding load balancer.

On a plain kubeadm EC2 cluster without a load balancer implementation, the Service may remain:

```text
EXTERNAL-IP: <pending>
```

This does not necessarily mean the Service YAML is incorrect.

Alternatives include:

- A supported cloud load balancer controller.
- An externally configured AWS load balancer.
- MetalLB in a compatible network environment.
- NodePort for training.
- Port forwarding for local testing.

MetalLB is not automatically suitable for every AWS VPC networking configuration.

---

## 27. ExternalName Service

An ExternalName Service creates a DNS-based alias for an external hostname.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-database
spec:
  type: ExternalName
  externalName: database.example.com
```

Example:

```text
Application Pod
      |
external-database.default.svc.cluster.local
      |
DNS CNAME
      |
database.example.com
```

It does not create a traditional Service load-balancing datapath.

Be aware that HTTP host headers and TLS certificate hostname verification may require the original external hostname.

---

## 28. Headless Service

A headless Service does not allocate a normal ClusterIP.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - port: 5432
```

DNS can return backend Pod addresses directly.

Typical uses include:

- StatefulSets.
- Database clusters.
- Distributed messaging systems.
- Applications requiring individual replica discovery.

---

## 29. Service Type Comparison

| Feature | ClusterIP | NodePort | LoadBalancer | ExternalName | Headless |
|---|---|---|---|---|---|
| Stable internal virtual IP | Yes | Yes | Usually | No | No |
| Node port exposure | No | Yes | Often | No | No |
| External load balancer | No | No | With integration | No | No |
| DNS discovery | Yes | Yes | Yes | CNAME | Backend addresses |
| Typical use | Internal APIs | Training/external entry | Production entry | External DNS alias | Stateful workloads |

---

## 30. EndpointSlices

EndpointSlices represent backend endpoints associated with a Service.

```text
Service: backend
       |
EndpointSlice
       |
       |-- 10.244.1.5:8080
       |-- 10.244.2.6:8080
       |-- 10.244.2.7:8080
```

Inspect:

```bash
kubectl get endpointslices
```

Inspect endpoints for a particular Service:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend \
  -o yaml
```

EndpointSlice information includes:

- Backend IP addresses.
- Ports.
- Endpoint readiness.
- Node information.
- Endpoint conditions.

EndpointSlices are the preferred API for inspecting modern Kubernetes Service backends.

---

# Part 6 — kube-proxy and Service Networking

## 31. What Is kube-proxy?

kube-proxy implements Kubernetes Service networking on nodes in clusters using it.

```text
Kubernetes API Server
        |
        | Service and EndpointSlice Updates
        v
kube-proxy
        |
        v
Linux Networking Rules
        |
        v
Traffic Forwarded to Backend Pods
```

kube-proxy generally configures the kernel datapath rather than acting as a conventional user-space proxy for every request.

Some CNI implementations, such as supported Cilium configurations, can replace kube-proxy functionality.

Inspect:

```bash
kubectl get daemonset kube-proxy -n kube-system
```

```bash
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

Inspect configuration:

```bash
kubectl get configmap kube-proxy \
  -n kube-system \
  -o yaml
```

---

## 32. Service ClusterIP Is a Virtual Address

Suppose:

```text
Service IP: 10.96.20.15
Backend Pod: 10.244.1.5
```

You may not find the Service IP assigned to a normal interface using:

```bash
ip addr
```

The Service address is implemented through the selected networking datapath.

Depending on the implementation, traffic can be translated and forwarded using iptables, nftables, IPVS or eBPF mechanisms.

---

## 33. kube-proxy Modes

| Mode | Description |
|---|---|
| iptables | Service forwarding using Linux iptables rules |
| nftables | Service forwarding using nftables |
| IPVS | Kernel IP virtual server-based forwarding |
| eBPF replacement | Alternative implementation provided by compatible CNIs |

IPVS is a legacy direction in upstream Kubernetes Service networking; check the support and lifecycle status for your installed Kubernetes version before choosing it for new clusters.

---

## 34. DNAT and SNAT

### DNAT — Destination Network Address Translation

```text
Original Destination:
10.96.20.15:80

Translated Destination:
10.244.1.5:8080
```

This is conceptually how a Service request can be forwarded to a backend Pod.

### SNAT — Source Network Address Translation

```text
Original Source:
10.244.1.5

Translated Source:
172.31.10.11
```

SNAT may be used for Pod traffic leaving the cluster or in certain Service traffic paths.

The exact behavior depends on CNI, traffic policy and networking implementation.

---

## 35. External Traffic Policy

```yaml
spec:
  type: NodePort
  externalTrafficPolicy: Local
```

| Policy | Behavior |
|---|---|
| `Cluster` | External traffic can be forwarded to suitable endpoints across nodes |
| `Local` | External traffic is directed to suitable node-local endpoints |

`Local` can help preserve client source IP addresses in supported traffic paths.

However, a node without a suitable local endpoint may not serve the request.

This can cause uneven traffic distribution if Pods are not evenly distributed.

---

## 36. Internal Traffic Policy

```yaml
spec:
  internalTrafficPolicy: Local
```

This can restrict internal Service traffic to node-local endpoints.

If no suitable local endpoint exists, the Service may be unavailable from that node.

It is useful in selected latency-sensitive or node-local architectures, but it should not be enabled without understanding endpoint placement.

---

# Part 7 — CoreDNS and Service Discovery

## 37. Why Is DNS Important in Kubernetes?

Applications should generally connect to Services using DNS names rather than hardcoded Pod IP addresses.

```text
Frontend
    |
http://backend:80
    |
CoreDNS
    |
10.96.20.15
    |
Backend Service
```

Kubernetes commonly uses CoreDNS for cluster DNS.

Inspect:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

```bash
kubectl get svc -n kube-system kube-dns
```

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

---

## 38. Kubernetes DNS Naming Convention

```text
SERVICE.NAMESPACE.svc.CLUSTER-DOMAIN
```

Example:

```text
payment.banking.svc.cluster.local
```

| Component | Meaning |
|---|---|
| `payment` | Service name |
| `banking` | Namespace |
| `svc` | Kubernetes Service DNS hierarchy |
| `cluster.local` | Common default cluster domain |

The cluster domain is configurable.

Within the same namespace:

```bash
curl http://payment
```

From another namespace:

```bash
curl http://payment.banking
```

Using the fully qualified name:

```bash
curl http://payment.banking.svc.cluster.local
```

---

## 39. Pod DNS Configuration

Inspect from a Pod:

```bash
kubectl exec POD_NAME -- cat /etc/resolv.conf
```

Illustrative output:

```text
nameserver 10.96.0.10

search banking.svc.cluster.local svc.cluster.local cluster.local

options ndots:5
```

| Setting | Purpose |
|---|---|
| `nameserver` | DNS resolver address |
| `search` | DNS suffixes used for short names |
| `ndots` | Influences whether a name is tried with search suffixes |

High DNS query volumes can sometimes result from search-domain expansion, especially when applications frequently resolve external hostnames.

---

## 40. DNS Policies

| DNS policy | Behavior |
|---|---|
| `ClusterFirst` | Use cluster DNS with external forwarding |
| `Default` | Inherit node DNS configuration |
| `ClusterFirstWithHostNet` | Cluster DNS for host-network Pods |
| `None` | Use explicitly supplied DNS configuration |

Example:

```yaml
spec:
  dnsPolicy: ClusterFirst
```

For most ordinary application Pods, the default policy is appropriate.

---

## 41. DNS Troubleshooting Commands

From a diagnostic Pod containing the necessary tools:

```bash
nslookup backend
```

```bash
dig backend.banking.svc.cluster.local
```

```bash
getent hosts backend
```

```bash
cat /etc/resolv.conf
```

Inspect CoreDNS logs:

```bash
kubectl logs \
  -n kube-system \
  -l k8s-app=kube-dns \
  --tail=100
```

| Symptom | Possible cause |
|---|---|
| NXDOMAIN | Incorrect Service name or namespace |
| DNS timeout | CoreDNS unavailable or DNS traffic blocked |
| Service resolves but connection fails | Service datapath, endpoints or application problem |
| Internal DNS works but external fails | Upstream DNS or egress issue |
| DNS resolves slowly | Resolver overload, search expansion or upstream delays |

---

# Part 8 — Kubernetes NetworkPolicy

## 42. Why Do We Need Network Policies?

Consider a banking cluster.

```text
Frontend
    |
Payment Service
    |
Database
```

Without suitable network isolation, other workloads may also be able to reach the database.

```text
Reporting Pod --------> Database

Unknown Pod ----------> Database

Compromised Pod ------> Database
```

NetworkPolicy allows us to restrict communication between selected workloads.

```text
Frontend ---- Allowed ----> Payment

Payment ----- Allowed ----> Database

Unknown ----- Denied -----> Database
```

NetworkPolicy is primarily a Layer 3 and Layer 4 security mechanism.

---

## 43. Ingress vs Egress in NetworkPolicy

These terms are relative to the selected Pod.

```text
Incoming Traffic
       |
       v
     [Pod]
       |
       v
Outgoing Traffic
```

| Term | Meaning |
|---|---|
| Ingress | Traffic entering a selected Pod |
| Egress | Traffic leaving a selected Pod |

NetworkPolicy ingress is not the same thing as a Kubernetes Ingress resource.

---

## 44. Default Deny Ingress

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

This isolates selected Pods for incoming traffic, subject to applicable allow policies and implementation-specific exceptions.

An empty `podSelector` selects all Pods in the namespace.

---

## 45. Allow Frontend to Backend

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: banking
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

Only matching source Pods in the same namespace are allowed by this policy to access the selected backend Pods on TCP 8080.

NetworkPolicy ports refer to the destination workload port, not necessarily the Service port.

---

## 46. Namespace Selectors

Allow traffic from Pods in a particular namespace:

```yaml
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: monitoring
```

Combine namespace and Pod selection:

```yaml
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: monitoring
        podSelector:
          matchLabels:
            app: prometheus
```

In the second example, both conditions must match.

Separate entries in the `from` list would instead represent alternatives.

---

## 47. Default Deny Egress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: banking
spec:
  podSelector: {}
  policyTypes:
    - Egress
```

This can also block DNS, database connections and external API access.

Therefore, appropriate allow policies must be planned before introducing default-deny egress.

---

## 48. Allow DNS Traffic

For a typical kubeadm cluster using CoreDNS:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: banking
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

Verify the actual DNS labels and architecture first.

NodeLocal DNSCache and different CNI implementations may require different policy rules.

---

## 49. NetworkPolicy Important Behavior

| Concept | Explanation |
|---|---|
| Policies are additive | Allowed traffic is the union of applicable allow policies |
| Ingress isolation | Begins when an ingress policy selects a Pod |
| Egress isolation | Begins when an egress policy selects a Pod |
| Both directions | Source egress and destination ingress must permit communication when isolated |
| CNI enforcement | Requires a compatible implementation |
| Application identity | Standard NetworkPolicy uses selectors and IP-based rules, not application-level authenticated identity |
| Layer 7 filtering | Not provided by standard Kubernetes NetworkPolicy |

---

# Part 9 — External Access and Ingress

## 50. The Problem With Exposing Every Service

Suppose a banking application has five microservices.

```text
Frontend
Accounts
Payments
Transactions
Reporting
```

Exposing every service using NodePort could result in:

```text
frontend:     30001
accounts:     30002
payments:     30003
transactions:30004
reporting:    30005
```

Using a separate cloud load balancer for every service can also increase costs and management complexity.

Instead, we can provide a centralized HTTP entry point.

```text
bank.example.com
       |
       v
Ingress Controller
       |
       |-- /             → Frontend
       |-- /accounts     → Accounts Service
       |-- /payments     → Payments Service
       |-- /transactions → Transactions Service
```

---

## 51. What Is Kubernetes Ingress?

Ingress is a Kubernetes API resource that describes HTTP and HTTPS routing rules.

It commonly supports:

- Host-based routing.
- Path-based routing.
- TLS termination.
- Routing multiple applications through a shared entry point.

However, an Ingress resource does not independently process network traffic.

It requires an implementation called an Ingress controller.

---

## 52. Ingress vs Ingress Controller

| Ingress resource | Ingress controller |
|---|---|
| Declarative routing configuration | Running software |
| Kubernetes API object | Proxy/controller implementation |
| Specifies hosts and paths | Implements routing |
| Does not listen on ports itself | Receives and forwards requests |
| Similar to desired state | Reconciles desired state |

```text
Ingress YAML
      |
Kubernetes API Server
      |
Ingress Controller watches configuration
      |
Proxy Configuration Updated
      |
Incoming HTTP Requests Routed
```

---

## 53. Ingress Controller Alternatives

| Controller or implementation | Typical use |
|---|---|
| Traefik | Kubernetes ingress and Gateway API |
| NGINX Gateway Fabric | Gateway API-based networking |
| F5 NGINX Ingress Controller | NGINX-based enterprise ingress |
| HAProxy Kubernetes Ingress Controller | High-performance HTTP/TCP proxying |
| Kong | API gateway and ingress |
| Envoy Gateway | Gateway API implementation |
| AWS Load Balancer Controller | AWS ALB/NLB integration |
| Istio ingress gateway | Service mesh entry point |
| Cilium Gateway API | Cilium-integrated gateway networking |

**Important:** The community Kubernetes `ingress-nginx` project reached its announced retirement in March 2026. It should not be the default choice for new production deployments. This is different from other independently maintained NGINX-based controllers.

For new training environments, Traefik is a suitable option for learning traditional Ingress, followed by Gateway API and Istio.

Official references:

- [Kubernetes Ingress documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/?utm_source=chatgpt.com)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/?utm_source=chatgpt.com)
- [Traefik documentation](https://doc.traefik.io/traefik/?utm_source=chatgpt.com)

---

## 54. Layer 4 vs Layer 7 Load Balancing

Consider an Amazon-like e-commerce website.

### Layer 4

```text
Client
   |
TCP Port 443
   |
Layer 4 Load Balancer
   |
Backend Servers
```

The load balancer makes forwarding decisions primarily using transport-layer information.

### Layer 7

```text
Client
   |
HTTPS Request
   |
Layer 7 Proxy
   |
   |-- /products → Product Service
   |-- /cart     → Cart Service
   |-- /payment  → Payment Service
```

The proxy can inspect HTTP-level information.

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| TCP/UDP forwarding | Yes | Depends on implementation |
| HTTP path routing | No | Yes |
| HTTP host routing | No | Yes |
| HTTP header routing | No | Yes |
| HTTP retries | No | Supported implementations |
| HTTP response manipulation | No | Supported implementations |

Kubernetes Ingress is primarily a Layer 7 HTTP/HTTPS routing API.

---

## 55. Host-Based Routing

```text
accounts.bank.example.com → Accounts Service

payments.bank.example.com → Payments Service
```

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: banking-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: accounts.bank.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: accounts
                port:
                  number: 80

    - host: payments.bank.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: payments
                port:
                  number: 80
```

The HTTP `Host` header identifies the requested hostname.

---

## 56. Path-Based Routing

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: banking-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: bank.example.com
      http:
        paths:
          - path: /accounts
            pathType: Prefix
            backend:
              service:
                name: accounts
                port:
                  number: 80

          - path: /payments
            pathType: Prefix
            backend:
              service:
                name: payments
                port:
                  number: 80
```

### Path types

| Type | Meaning |
|---|---|
| `Exact` | Exact path match |
| `Prefix` | Match path prefixes according to Kubernetes rules |
| `ImplementationSpecific` | Controller-specific interpretation |

Ingress path routing does not automatically remove the matching path prefix.

For example, forwarding `/accounts/101` to a backend may preserve `/accounts/101` unless a rewrite is configured.

---

## 57. IngressClass

An IngressClass identifies the controller implementation responsible for an Ingress.

Inspect:

```bash
kubectl get ingressclass
```

```bash
kubectl describe ingressclass traefik
```

Reference:

```yaml
spec:
  ingressClassName: traefik
```

This is important when multiple ingress controllers exist in the same cluster.

---

## 58. TLS Termination

```text
Client
   |
HTTPS 443
   |
Ingress Controller
   |
HTTP or HTTPS
   |
Backend Service
```

TLS termination means the ingress proxy handles the client's TLS connection.

The connection from the ingress controller to the backend is a separate connection.

It may use HTTP or HTTPS depending on configuration.

External HTTPS does not automatically mean that every internal connection is encrypted.

---

## 59. TLS Secrets

Create a Kubernetes TLS Secret:

```bash
kubectl create secret tls banking-tls \
  --cert=tls.crt \
  --key=tls.key \
  -n banking
```

Reference it:

```yaml
spec:
  tls:
    - hosts:
        - bank.example.com
      secretName: banking-tls
```

Inspect metadata:

```bash
kubectl get secret banking-tls -n banking
```

Avoid printing private key contents.

For production, certificate management can be automated using cert-manager and an approved certificate authority.

---

## 60. Kubernetes Ingress Request Flow

```text
Browser
   |
DNS Resolution
   |
Public Load Balancer or NodePort
   |
Ingress Controller
   |
HTTP Host and Path Matching
   |
Backend Service / Endpoint Selection
   |
Application Pod
   |
Application Response
```

Some ingress controllers communicate directly with backend Pod endpoints rather than forwarding every request through the Service ClusterIP.

The Service remains the logical backend reference.

---

# Part 10 — Kubernetes Gateway API

## 61. Why Was Gateway API Introduced?

Traditional Ingress provides a relatively simple HTTP routing model.

Advanced features often require controller-specific annotations.

Gateway API provides a more expressive and role-oriented networking model.

The traditional Ingress API remains available, but it is frozen for new feature development.

Gateway API is the preferred direction for new Kubernetes networking capabilities.

---

## 62. Gateway API Components

| Resource | Responsibility |
|---|---|
| GatewayClass | Identifies a gateway implementation |
| Gateway | Defines network listeners and entry points |
| HTTPRoute | Defines HTTP routing |
| GRPCRoute | Defines gRPC routing |
| ReferenceGrant | Authorizes selected cross-namespace references |
| Other route types | Available according to API release channel and implementation support |

```text
Infrastructure Administrator
          |
      GatewayClass
          |
Platform Administrator
          |
        Gateway
          |
Application Developer
          |
       HTTPRoute
          |
      Backend Service
```

---

## 63. Gateway Example

Assuming a compatible Gateway API implementation and an existing GatewayClass:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: banking-gateway
  namespace: banking
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      hostname: bank.example.com
```

The controller reconciles this resource into the required gateway infrastructure.

---

## 64. HTTPRoute Example

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: banking-route
  namespace: banking
spec:
  parentRefs:
    - name: banking-gateway
  hostnames:
    - bank.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /accounts
      backendRefs:
        - name: accounts
          port: 80
```

Inspect:

```bash
kubectl get gatewayclass
```

```bash
kubectl get gateway,httproute -n banking
```

```bash
kubectl describe httproute banking-route -n banking
```

Check conditions such as `Accepted`, `ResolvedRefs` and gateway `Programmed` status.

---

## 65. Gateway API vs Ingress

| Feature | Ingress | Gateway API |
|---|---|---|
| HTTP routing | Yes | Yes |
| Host routing | Yes | Yes |
| Path routing | Yes | Yes |
| Weighted traffic | Controller-specific | Standard HTTPRoute capability |
| Header matching | Controller-specific | Supported by HTTPRoute |
| Role separation | Limited | Stronger design |
| Cross-namespace controls | Limited | Explicit mechanisms |
| Future feature development | Frozen | Active |
| Controller required | Yes | Yes |

---

# Part 11 — Introduction to Service Mesh

## 66. Why Do We Need a Service Mesh?

Ingress primarily addresses traffic entering applications.

But microservices also communicate extensively with one another.

```text
External Customer
       |
Ingress Gateway
       |
Frontend
       |
       |-- Accounts
       |-- Payments
       |-- Reporting
       |-- Fraud Detection
                 |
             Database
```

Questions arise:

- How do we encrypt service-to-service communication?
- How do we allow only the frontend to call the payment service?
- How do we route 10% of traffic to a new application version?
- How do we measure latency between microservices?
- How do we apply consistent timeouts?
- How do we prevent unhealthy service instances from receiving traffic?
- How do we simulate failures?

A service mesh provides infrastructure-level capabilities for these communication requirements.

---

## 67. North-South vs East-West Traffic

```text
                  External Customer
                         |
                         | North-South
                         v
                   Ingress Gateway
                         |
                         v
                     Frontend
                         |
             East-West Traffic
                         |
             ---------------------
             |                   |
          Payments            Accounts
```

| Traffic | Meaning |
|---|---|
| North-South | Traffic entering or leaving an environment |
| East-West | Communication between internal workloads |

Ingress and Gateway API commonly manage north-south traffic.

A service mesh can manage both north-south and east-west communication.

---

## 68. Popular Service Mesh Solutions

| Solution | Architecture or focus |
|---|---|
| Istio | Advanced traffic management, security and observability |
| Linkerd | Simpler service mesh experience |
| Cilium service mesh capabilities | eBPF-integrated networking and selected L7 features |
| Consul service mesh | Service connectivity across environments |
| Kuma | Envoy-based service mesh |

Istio is a strong choice for learning advanced traffic management, workload identity, mTLS and authorization policies.

---

# Part 12 — Istio Architecture

## 69. What Is Istio?

Istio is an open-source service mesh that provides capabilities such as:

- Service-to-service encryption.
- Workload identity.
- Traffic routing.
- Canary releases.
- Timeouts and retries.
- Fault injection.
- Outlier detection.
- Authorization policies.
- Telemetry and distributed tracing.
- Ingress and egress gateways.

Istio does not replace the Kubernetes CNI.

The CNI provides underlying network connectivity, while Istio adds higher-level communication capabilities.

---

## 70. Istio Control Plane and Data Plane

```text
                   Istio Control Plane
                         istiod
                            |
             Configuration and Certificates
                            |
             -------------------------------
             |                             |
          Proxy A                       Proxy B
             |                             |
       Application A                 Application B
```

| Component | Purpose |
|---|---|
| `istiod` | Configuration distribution, service discovery and certificate management |
| Envoy | Proxy used for advanced traffic processing |
| Ingress gateway | Entry point for external traffic |
| Egress gateway | Optional controlled exit point |
| ztunnel | Node-level secure transport in ambient mode |
| Waypoint proxy | Optional Layer 7 processing in ambient mode |
| Istio CNI | Traffic redirection setup, especially important in ambient architecture |

The Istio control plane distributes configuration. It does not normally sit directly in the application request path.

---

## 71. Istio Sidecar Mode

```text
Pod A                              Pod B
------------------                 ------------------
| Application A  |                 | Application B  |
|       |        |                 |       ^        |
| Envoy Sidecar  |---------------->| Envoy Sidecar  |
------------------                 ------------------
                  Encrypted Traffic
```

Each participating Pod receives an Envoy proxy container.

Application traffic can be intercepted and processed by the proxy.

Benefits:

- Fine-grained Layer 7 routing.
- Workload-level telemetry.
- mTLS.
- Traffic management.
- Authorization.

Trade-offs:

- Additional CPU and memory per Pod.
- More containers to troubleshoot.
- Proxy lifecycle considerations.

---

## 72. Istio Ambient Mode

Ambient mode separates secure transport from optional Layer 7 processing.

```text
Worker Node
 |
 |-- Application Pod A
 |-- Application Pod B
 |
 |-- ztunnel
       |
       | Secure Workload Transport
       |
       v
Optional Waypoint Proxy
       |
       | Layer 7 Routing and Policy
       v
Destination Workload
```

| Component | Responsibility |
|---|---|
| ztunnel | Layer 4 secure transport, workload identity and associated policy |
| Waypoint | Layer 7 traffic management and authorization |
| istiod | Control plane |
| Istio CNI | Traffic redirection |

Ambient mode avoids injecting a dedicated Envoy sidecar into every participating application Pod.

---

## 73. Sidecar vs Ambient Mode

| Feature | Sidecar mode | Ambient mode |
|---|---|---|
| Dedicated proxy per Pod | Yes | No |
| Node-level secure transport | Not the primary model | ztunnel |
| Layer 7 processing | Sidecar Envoy | Waypoint where configured |
| Enrollment | Sidecar injection and Pod recreation | Namespace/workload enrollment |
| Resource overhead | Per-Pod proxy | Shared transport and optional waypoint resources |
| Troubleshooting | Pod-level proxy inspection | ztunnel and waypoint inspection |
| Compatibility | Broad established ecosystem | Verify feature and version compatibility |

For the main hands-on exercises, we will use sidecar mode because it makes the relationship between application containers and proxies easier to observe.

Ambient mode is included as an advanced alternative.

---

## 74. Istio Traffic Interception

In sidecar mode, traffic redirection mechanisms send selected application traffic through Envoy.

```text
Application
    |
Outgoing Socket
    |
Traffic Redirection
    |
Envoy Outbound Listener
    |
Destination Proxy
    |
Destination Application
```

Common Istio proxy-related ports include:

| Port | Purpose |
|---|---|
| 15001 | Common outbound interception listener |
| 15006 | Common inbound interception listener |
| 15000 | Envoy administration |
| 15020 | Agent and merged telemetry functions |
| 15021 | Health status |
| 15090 | Envoy Prometheus telemetry |
| 15012 | Secure control-plane communication |

These ports should not be indiscriminately exposed externally.

---

## 75. Istio and Kubernetes Service Discovery

Istio observes Kubernetes Services, EndpointSlices and workload information.

```text
Kubernetes API
      |
    istiod
      |
Service Discovery Configuration
      |
Envoy Proxies
```

When a new backend Pod becomes available, Istio can distribute updated endpoint information to relevant proxies.

This allows Envoy to perform endpoint selection without necessarily sending the request through kube-proxy's Service ClusterIP datapath.

---

# Part 13 — Istio Traffic Management

## 76. Important Istio Resources

| Resource | Purpose |
|---|---|
| Gateway | Configure an Istio gateway listener |
| VirtualService | Define traffic routing behavior |
| DestinationRule | Define destination subsets and traffic policies |
| ServiceEntry | Register additional services in the mesh |
| Sidecar | Configure sidecar scope and related settings |
| PeerAuthentication | Configure workload mTLS requirements |
| AuthorizationPolicy | Allow or deny requests |
| RequestAuthentication | Validate supported request authentication, such as JWT |
| Telemetry | Configure telemetry behavior |

Istio's own `Gateway` resource and Kubernetes Gateway API's `Gateway` resource are different API objects.

---

## 77. VirtualService

A VirtualService defines how requests should be routed.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payment
spec:
  hosts:
    - payment
  http:
    - route:
        - destination:
            host: payment
            subset: v1
```

The subset must be defined in a compatible DestinationRule.

---

## 78. DestinationRule

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payment
spec:
  host: payment
  subsets:
    - name: v1
      labels:
        version: v1

    - name: v2
      labels:
        version: v2
```

```text
Payment Service
      |
      |-- Subset v1
      |      |-- Pods labeled version=v1
      |
      |-- Subset v2
             |-- Pods labeled version=v2
```

A subset is a logical group of endpoints associated with a destination.

It does not create a new Deployment or Kubernetes Service.

---

## 79. Canary Deployment

Suppose payment version 2 is ready for testing.

Instead of immediately sending all traffic to it:

```text
100% Traffic
     |
     |-- 90% → Payment v1
     |
     |-- 10% → Payment v2
```

VirtualService:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payment
spec:
  hosts:
    - payment
  http:
    - route:
        - destination:
            host: payment
            subset: v1
          weight: 90

        - destination:
            host: payment
            subset: v2
          weight: 10
```

Gradual release:

```text
100/0 → 90/10 → 75/25 → 50/50 → 0/100
```

Monitor error rates and latency at each stage.

The observed distribution over a small number of requests will not necessarily be exactly 90/10.

---

## 80. Header-Based Routing

Send internal testers to version 2.

```yaml
http:
  - match:
      - headers:
          x-test-user:
            exact: internal
    route:
      - destination:
          host: payment
          subset: v2

  - route:
      - destination:
          host: payment
          subset: v1
```

Test:

```bash
curl -H "x-test-user: internal" http://payment
```

A client-controlled header should not be treated as proof of identity or authorization.

---

## 81. Request Timeouts

```yaml
http:
  - timeout: 3s
    route:
      - destination:
          host: payment
          subset: v1
```

If the backend does not respond within the configured route timeout, the proxy can terminate the request.

This prevents requests from waiting indefinitely.

Timeouts should be coordinated across the complete application call chain.

---

## 82. Retries

```yaml
http:
  - retries:
      attempts: 2
      perTryTimeout: 1s
      retryOn: connect-failure,reset,503
    timeout: 4s
    route:
      - destination:
          host: payment
          subset: v1
```

Retries can help recover from transient failures.

However, retries also increase backend load.

For banking applications, automatically retrying a money transfer without idempotency controls can result in duplicate financial operations.

Retries should be enabled only for appropriate operations.

---

## 83. Circuit Breaking and Outlier Detection

A DestinationRule can configure connection limits and outlier detection.

```yaml
trafficPolicy:
  connectionPool:
    tcp:
      maxConnections: 100
    http:
      http1MaxPendingRequests: 50
      http2MaxRequests: 100

  outlierDetection:
    consecutive5xxErrors: 5
    interval: 10s
    baseEjectionTime: 30s
    maxEjectionPercent: 50
```

| Setting | Purpose |
|---|---|
| `maxConnections` | Limit upstream connections |
| `http1MaxPendingRequests` | Limit pending requests in applicable connection pools |
| `http2MaxRequests` | Limit active requests according to proxy semantics |
| `consecutive5xxErrors` | Detect consecutive upstream failures |
| `baseEjectionTime` | Initial endpoint ejection duration |
| `maxEjectionPercent` | Limit proportion of endpoints ejected |

These limits and observations generally apply at proxy scope, not as one global counter for the entire cluster.

---

## 84. Fault Injection

Fault injection deliberately introduces failures for resilience testing.

### Introduce a delay

```yaml
fault:
  delay:
    percentage:
      value: 100
    fixedDelay: 5s
```

### Introduce HTTP errors

```yaml
fault:
  abort:
    percentage:
      value: 50
    httpStatus: 503
```

Use cases:

- Validate alerting.
- Test application timeout handling.
- Observe retry behavior.
- Test fallback mechanisms.
- Demonstrate customer-facing dependency failures.

Only perform these exercises against isolated training workloads.

---

## 85. Traffic Mirroring

```text
Production Request
        |
        |--------------------|
        v                    v
Payment v1              Payment v2
Primary Response        Mirrored Request
```

Mirroring allows a secondary service version to receive a copy of selected requests.

Its response is not normally returned to the original client.

Do not mirror financial write operations to a backend that can execute real transactions.

---

# Part 14 — Istio Security

## 86. What Is Mutual TLS?

Traditional TLS normally authenticates the server to the client.

Mutual TLS authenticates both participating endpoints.

```text
Frontend Proxy
      |
      | Client Certificate
      | Server Certificate
      |
Payment Proxy
```

mTLS provides:

- Encryption in transit.
- Authentication of participating workloads.
- A foundation for identity-based authorization.

It does not automatically authorize every authenticated workload to access every service.

---

## 87. Istio Workload Identity

Istio commonly derives workload identity from Kubernetes service accounts.

Example identity:

```text
spiffe://cluster.local/ns/banking/sa/frontend
```

| Component | Meaning |
|---|---|
| `spiffe://` | Workload identity URI scheme |
| `cluster.local` | Example trust domain |
| `ns/banking` | Kubernetes namespace |
| `sa/frontend` | Kubernetes service account |

This is more useful than trusting a changing Pod IP address as the sole identity of an application.

---

## 88. PeerAuthentication

PeerAuthentication configures incoming mTLS requirements.

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: strict-mtls
  namespace: banking
spec:
  mtls:
    mode: STRICT
```

| Mode | Meaning |
|---|---|
| `PERMISSIVE` | Accept supported plaintext and mTLS connections |
| `STRICT` | Require mTLS for applicable inbound mesh traffic |
| `DISABLE` | Disable mTLS for applicable sidecar traffic; not supported as a general ambient-mode setting |
| `UNSET` | Inherit applicable configuration |

A typical migration starts with permissive behavior, enrolls workloads and then enables strict mTLS.

---

## 89. AuthorizationPolicy

Allow only a particular workload identity to access payment Pods.

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend
  namespace: banking
spec:
  selector:
    matchLabels:
      app: payment
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/banking/sa/frontend
```

When an applicable ALLOW policy exists, requests that do not match any applicable allow rule are denied, subject to the full policy evaluation model.

---

## 90. HTTP-Level Authorization

```yaml
rules:
  - from:
      - source:
          principals:
            - cluster.local/ns/banking/sa/frontend
    to:
      - operation:
          methods:
            - GET
          paths:
            - /health
            - /accounts/*
```

This can restrict communication using:

- Workload identity.
- HTTP methods.
- Request paths.
- Other supported attributes.

Layer 7 policies in ambient mode require the appropriate waypoint architecture.

---

## 91. NetworkPolicy vs Istio AuthorizationPolicy

| Feature | NetworkPolicy | Istio AuthorizationPolicy |
|---|---|---|
| Network layer | L3/L4 | L4 and supported L7 attributes |
| Pod selectors | Yes | Yes |
| Namespace restrictions | Yes | Yes |
| Authenticated workload identity | Not natively | Yes |
| HTTP method restriction | No | Yes |
| HTTP path restriction | No | Yes |
| Requires service mesh | No | Yes |
| Requires enforcing CNI | Yes | No, but underlying connectivity is still required |

Use them together for defense in depth.

---

## 92. RequestAuthentication and JWT

RequestAuthentication can configure validation of supported JWT credentials.

```text
Customer
    |
JWT Access Token
    |
Istio Gateway or Workload Proxy
    |
Token Validation
    |
AuthorizationPolicy
    |
Application
```

RequestAuthentication alone does not necessarily require every request to contain a token.

An appropriate AuthorizationPolicy is needed to enforce token presence and authorized claims.

Application-level authorization is still necessary for business-specific access, such as determining whether a customer owns a particular bank account.

---

# Part 15 — Istio Observability

## 93. Observability Architecture

```text
Microservices
     |
Envoy Proxies
     |
     |-- Metrics ------> Prometheus
     |                       |
     |                    Grafana
     |
     |-- Traces -------> Jaeger / Tempo
     |
     |-- Access Logs --> Loki / Logging Platform
     |
     |-- Service Graph -> Kiali
```

| Tool | Purpose |
|---|---|
| Prometheus | Metrics collection |
| Grafana | Dashboards |
| Kiali | Service mesh topology and health |
| Jaeger | Distributed tracing |
| Tempo | Distributed trace storage and querying |
| Loki | Log aggregation |

---

## 94. Istio Metrics

Common Istio metrics include:

```text
istio_requests_total

istio_request_duration_milliseconds_bucket

istio_request_bytes_bucket

istio_response_bytes_bucket

istio_tcp_connections_opened_total

istio_tcp_connections_closed_total
```

These metrics help identify which service is failing and which dependency is causing latency.

---

## 95. PromQL for Istio

### Requests per second

```promql
sum by (destination_workload) (
  rate(istio_requests_total{
    reporter="destination"
  }[5m])
)
```

### HTTP 5xx error rate

```promql
100 *
sum by (destination_workload) (
  rate(istio_requests_total{
    reporter="destination",
    response_code=~"5.."
  }[5m])
)
/
sum by (destination_workload) (
  rate(istio_requests_total{
    reporter="destination"
  }[5m])
)
```

### P99 latency

```promql
histogram_quantile(
  0.99,
  sum by (le, destination_workload) (
    rate(
      istio_request_duration_milliseconds_bucket{
        reporter="destination"
      }[5m]
    )
  )
)
```

The latency result is in milliseconds for this metric.

Using a single reporter perspective helps avoid double-counting requests.

---

## 96. Distributed Tracing

Consider a customer making a payment.

```text
Frontend          50 ms
    |
Payment Service  100 ms
    |
Fraud Service    800 ms
    |
Database          20 ms
```

Without tracing, we may only know that the payment request is slow.

Distributed tracing can identify which component contributed to the delay.

Applications must propagate appropriate trace context for end-to-end traces across multiple service calls.

---

## 97. Banking Application Logging

Do not log sensitive financial or customer data merely because Istio makes traffic logging easier.

| Safe operational information | Avoid logging |
|---|---|
| Service name | Passwords |
| HTTP response code | OTPs |
| Request duration | Access tokens |
| Sanitized trace ID | Full account numbers |
| Application version | Card numbers and CVV |
| Approved error category | Sensitive request bodies |

Proxy logs should also be reviewed for sensitive headers, query parameters and URL paths.

---

# Part 16 — End-to-End Hands-on Project

# Banking Microservices Networking and Service Mesh Lab

## 98. Project Architecture

We will progressively build the following environment:

```text
                     Client
                       |
                 Ingress Controller
                       |
                   Frontend
                       |
              Kubernetes Service
                       |
               Payment Service
                       |
              -----------------
              |               |
          Payment v1      Payment v2
```

Then we will introduce Istio:

```text
                     Client
                       |
                Istio Gateway
                       |
              Frontend + Envoy
                       |
                  mTLS Traffic
                       |
             --------------------
             |                  |
       Payment v1          Payment v2
         + Envoy             + Envoy
```

The payment workloads will return fictional version information. They will not process real financial transactions.

---

## 99. Recommended Infrastructure

For your kubeadm-based training environment:

| Component | Recommended configuration |
|---|---|
| Control-plane node | Ubuntu 24.04, t3.medium |
| Worker nodes | Two t3.medium instances for the initial labs |
| Container runtime | containerd |
| CNI | Calico or Cilium for NetworkPolicy labs |
| AWS region | us-east-1 |
| Ingress controller | Traefik |
| Service mesh | Istio sidecar mode |
| Monitoring | Optional Prometheus, Grafana and Kiali |

A t3.medium provides 2 vCPUs and 4 GiB RAM. It can be restrictive when running Kubernetes, Istio, ingress controllers and observability components simultaneously.

Use minimal Istio components for the core labs. Install monitoring components separately or increase cluster capacity if permitted.

---

## 100. Cluster Networking Prerequisites

| Port | Protocol | Purpose |
|---|---|---|
| 6443 | TCP | Kubernetes API |
| 10250 | TCP | Kubelet API |
| 2379–2380 | TCP | etcd, restricted to required control-plane communication |
| 10257 | TCP | Controller manager, where required |
| 10259 | TCP | Scheduler, where required |
| 8472 | UDP | Typical Flannel VXLAN |
| 4789 | UDP | Common VXLAN implementations |
| 179 | TCP | BGP, if the CNI uses it |
| 30000–32767 | TCP/UDP | Default NodePort range, expose only required ports |

Do not open every port listed above publicly. Use Security Group references and the minimum required internal communication for your cluster architecture.

Verify:

```bash
kubectl get nodes -o wide

kubectl get pods -A

kubectl get daemonsets -A
```

All required cluster components should be healthy before continuing.

---

# Lab 1 — Create the Networking Environment

## 101. Create Namespace and Workloads

```bash
kubectl create namespace banking
```

Create a file:

```bash
nano banking-network.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-v1
  namespace: banking
spec:
  replicas: 2
  selector:
    matchLabels:
      app: payment
      version: v1
  template:
    metadata:
      labels:
        app: payment
        version: v1
    spec:
      containers:
        - name: payment
          image: hashicorp/http-echo:1.0.0
          args:
            - "-listen=:8080"
            - "-text=payment-v1"
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-v2
  namespace: banking
spec:
  replicas: 2
  selector:
    matchLabels:
      app: payment
      version: v2
  template:
    metadata:
      labels:
        app: payment
        version: v2
    spec:
      containers:
        - name: payment
          image: hashicorp/http-echo:1.0.0
          args:
            - "-listen=:8080"
            - "-text=payment-v2"
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: payment
  namespace: banking
spec:
  selector:
    app: payment
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

Apply:

```bash
kubectl apply -f banking-network.yaml
```

Verify:

```bash
kubectl get pods,svc -n banking -o wide
```

```bash
kubectl rollout status deployment/payment-v1 -n banking

kubectl rollout status deployment/payment-v2 -n banking
```

The two Deployments are selected by the same Service.

---

# Lab 2 — Pod Networking and Service Discovery

## 102. Create a Diagnostic Pod

```bash
kubectl run net-debug \
  -n banking \
  --image=nicolaka/netshoot:v0.13 \
  --restart=Never \
  --command -- sleep 36000
```

Wait:

```bash
kubectl wait \
  --for=condition=Ready \
  pod/net-debug \
  -n banking \
  --timeout=120s
```

Connect:

```bash
kubectl exec -it net-debug -n banking -- bash
```

| Flag | Purpose |
|---|---|
| `-i` | Keep standard input open |
| `-t` | Allocate a terminal |
| `--restart=Never` | Create a standalone Pod |
| `--command` | Override the image's default command |
| `--` | Separate kubectl arguments from the container command |

Inside the Pod:

```bash
ip addr

ip route

cat /etc/resolv.conf
```

Test DNS:

```bash
nslookup payment
```

Test Service connectivity:

```bash
curl -sS http://payment
```

Generate requests:

```bash
for i in $(seq 1 20); do
  curl -sS http://payment
done
```

Possible output:

```text
payment-v1
payment-v2
payment-v2
payment-v1
```

Exit:

```bash
exit
```

---

# Lab 3 — Direct Pod Connectivity

## 103. Test Individual Pod IPs

Retrieve Pod addresses:

```bash
kubectl get pods \
  -n banking \
  -l app=payment \
  -o wide
```

Store a Pod IP:

```bash
POD_IP=$(kubectl get pods \
  -n banking \
  -l app=payment,version=v1 \
  -o jsonpath='{.items[0].status.podIP}')
```

Test:

```bash
kubectl exec net-debug -n banking -- \
  curl -sS --max-time 5 "http://$POD_IP:8080"
```

Expected:

```text
payment-v1
```

Compare:

```text
Direct Pod access:
Pod-IP:8080

Service access:
payment:80
```

---

# Lab 4 — Observe Endpoint Changes

## 104. Scale the Application

```bash
kubectl scale deployment/payment-v1 \
  --replicas=3 \
  -n banking
```

Watch EndpointSlices:

```bash
kubectl get endpointslices \
  -n banking \
  -l kubernetes.io/service-name=payment \
  -w
```

The `-w` flag watches resource changes.

Delete one application Pod:

```bash
kubectl get pods -n banking -l app=payment,version=v1
```

```bash
kubectl delete pod ACTUAL_POD_NAME -n banking
```

Observe the replacement Pod:

```bash
kubectl get pods -n banking -o wide
```

The Pod IP may change, but the Service name remains stable.

---

# Lab 5 — NetworkPolicy Enforcement

## 105. Restrict Payment Access

Label the diagnostic Pod:

```bash
kubectl label pod net-debug \
  app=frontend \
  -n banking
```

Create a second client:

```bash
kubectl run unauthorized-client \
  -n banking \
  --image=nicolaka/netshoot:v0.13 \
  --restart=Never \
  --command -- sleep 36000
```

Create `payment-policy.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: restrict-payment
  namespace: banking
spec:
  podSelector:
    matchLabels:
      app: payment
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

Apply:

```bash
kubectl apply -f payment-policy.yaml
```

Authorized request:

```bash
kubectl exec net-debug -n banking -- \
  curl -sS --max-time 5 http://payment
```

Unauthorized request:

```bash
kubectl exec unauthorized-client -n banking -- \
  curl -sS --max-time 5 http://payment
```

With a compatible enforcing CNI, the second request should fail or time out.

Cleanup before the Ingress and Istio exercises:

```bash
kubectl delete networkpolicy restrict-payment -n banking
```

This avoids accidentally blocking the gateway and mesh components during subsequent labs.

---

# Lab 6 — Install Traefik Ingress Controller

## 106. Install Using Helm

Ensure Helm is installed:

```bash
helm version
```

Official installation reference: [Helm installation guide](https://helm.sh/docs/intro/install/?utm_source=chatgpt.com).

Add the repository:

```bash
helm repo add traefik https://traefik.github.io/charts
```

Update chart metadata:

```bash
helm repo update
```

Inspect available chart versions:

```bash
helm search repo traefik/traefik --versions | head
```

Install:

```bash
helm upgrade --install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --set service.type=NodePort \
  --wait \
  --timeout=5m
```

For repeatable training, select a reviewed compatible chart version using `--version`.

### Command explanation

| Flag | Purpose |
|---|---|
| `upgrade --install` | Upgrade an existing release or install a new one |
| `--namespace` | Select release namespace |
| `--create-namespace` | Create namespace if missing |
| `--set` | Override Helm chart values |
| `--wait` | Wait for supported resources to become ready |
| `--timeout` | Maximum operation wait duration |

Verify:

```bash
kubectl get pods,svc -n traefik
```

```bash
kubectl get ingressclass
```

---

# Lab 7 — Configure Ingress Routing

## 107. Create an Ingress

Create `banking-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: banking-ingress
  namespace: banking
spec:
  ingressClassName: traefik
  rules:
    - host: bank.example.com
      http:
        paths:
          - path: /payment
            pathType: Prefix
            backend:
              service:
                name: payment
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f banking-ingress.yaml
```

Verify:

```bash
kubectl get ingress -n banking

kubectl describe ingress banking-ingress -n banking
```

For a local test without opening additional AWS ports:

```bash
kubectl port-forward \
  -n traefik \
  svc/traefik \
  8080:80
```

In another terminal on the same machine:

```bash
curl -H "Host: bank.example.com" \
  http://127.0.0.1:8080/payment
```

Expected:

```text
payment-v1
```

or:

```text
payment-v2
```

The `Host` header allows us to test hostname-based routing without creating a public DNS record.

---

# Lab 8 — TLS With Ingress

## 108. Create a Self-Signed Training Certificate

```bash
mkdir -p ~/banking-tls

cd ~/banking-tls
```

```bash
openssl req -x509 \
  -newkey rsa:2048 \
  -nodes \
  -keyout tls.key \
  -out tls.crt \
  -days 7 \
  -subj "/CN=bank.example.com" \
  -addext "subjectAltName=DNS:bank.example.com"
```

| Flag | Purpose |
|---|---|
| `-x509` | Generate a self-signed certificate |
| `-newkey` | Generate a new private key |
| `-nodes` | Do not encrypt the generated private key |
| `-days 7` | Certificate validity period |
| `-subj` | Certificate subject |
| `-addext` | Add certificate extension |

Protect the key:

```bash
chmod 600 tls.key
```

Create Secret:

```bash
kubectl create secret tls banking-tls \
  --cert=tls.crt \
  --key=tls.key \
  -n banking
```

Add the following under the Ingress `spec`:

```yaml
tls:
  - hosts:
      - bank.example.com
    secretName: banking-tls
```

Apply the updated Ingress.

Port-forward HTTPS:

```bash
kubectl port-forward \
  -n traefik \
  svc/traefik \
  8443:443
```

Test with certificate verification:

```bash
curl --cacert tls.crt \
  --resolve bank.example.com:8443:127.0.0.1 \
  https://bank.example.com:8443/payment
```

`--resolve` overrides DNS resolution for the selected host and port while preserving the hostname used for TLS verification.

---

# Lab 9 — Install Istio

## 109. Prepare for the Service Mesh

Remove the traditional Ingress resource to keep the two gateway demonstrations separate:

```bash
kubectl delete ingress banking-ingress -n banking
```

You can retain Traefik for later comparisons.

If memory is limited, uninstall it:

```bash
helm uninstall traefik -n traefik
```

Install a supported version of `istioctl` using:

[Istio installation documentation](https://istio.io/latest/docs/setup/install/istioctl/?utm_source=chatgpt.com).

Check:

```bash
istioctl version
```

Check cluster compatibility:

```bash
istioctl x precheck
```

Install the minimal profile:

```bash
istioctl install --set profile=minimal -y
```

| Profile | Purpose |
|---|---|
| `minimal` | Control plane without the full demonstration stack |
| `default` | Standard installation profile |
| `demo` | Demonstration-oriented configuration |
| `ambient` | Ambient mesh installation profile |

Check:

```bash
kubectl get pods -n istio-system
```

```bash
istioctl analyze -A
```

---

# Lab 10 — Enable Sidecar Injection

## 110. Enroll the Banking Namespace

```bash
kubectl label namespace banking \
  istio-injection=enabled \
  --overwrite
```

Restart existing Deployments:

```bash
kubectl rollout restart deployment/payment-v1 -n banking

kubectl rollout restart deployment/payment-v2 -n banking
```

Wait:

```bash
kubectl rollout status deployment/payment-v1 -n banking

kubectl rollout status deployment/payment-v2 -n banking
```

Inspect:

```bash
kubectl get pods -n banking
```

Expected application Pod readiness:

```text
NAME                  READY
payment-v1-xxxxx       2/2
payment-v2-xxxxx       2/2
```

The application container and Istio proxy container should both be ready.

Inspect containers:

```bash
kubectl get pods \
  -n banking \
  -l app=payment \
  -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.containers[*].name}{"\n"}{end}'
```

Existing standalone diagnostic Pods will not automatically receive sidecars. Recreate them where mesh enrollment is required.

---

# Lab 11 — Create an Authenticated Frontend Client

## 111. Create Service Account and Client Deployment

Create `frontend-client.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: frontend
  namespace: banking
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-client
  namespace: banking
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend-client
  template:
    metadata:
      labels:
        app: frontend-client
    spec:
      serviceAccountName: frontend
      containers:
        - name: client
          image: nicolaka/netshoot:v0.13
          command:
            - sleep
            - "36000"
```

Apply:

```bash
kubectl apply -f frontend-client.yaml
```

Wait:

```bash
kubectl rollout status deployment/frontend-client -n banking
```

Test:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- curl -sS http://payment
```

The `-c client` flag selects the application container instead of the Istio proxy container.

---

# Lab 12 — Configure Istio DestinationRule and VirtualService

## 112. Route All Traffic to Version 1

Create `payment-routing.yaml`:

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payment
  namespace: banking
spec:
  host: payment
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payment
  namespace: banking
spec:
  hosts:
    - payment
  http:
    - route:
        - destination:
            host: payment
            subset: v1
          weight: 100
```

Apply:

```bash
kubectl apply -f payment-routing.yaml
```

Test:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- sh -c 'for i in $(seq 1 10); do curl -sS http://payment; done'
```

Expected:

```text
payment-v1
payment-v1
payment-v1
```

Even though both versions are selected by the Kubernetes Service, Istio routes participating mesh requests to version 1.

---

# Lab 13 — Canary Deployment

## 113. Configure 90/10 Traffic Distribution

Replace the VirtualService routing section:

```yaml
http:
  - route:
      - destination:
          host: payment
          subset: v1
        weight: 90

      - destination:
          host: payment
          subset: v2
        weight: 10
```

Apply:

```bash
kubectl apply -f payment-routing.yaml
```

Generate requests:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- sh -c 'for i in $(seq 1 100); do curl -sS http://payment; done' \
  | sort | uniq -c
```

Illustrative output:

```text
89 payment-v1
11 payment-v2
```

Repeat with 50/50 and then 0/100.

| Stage | v1 | v2 |
|---|---:|---:|
| Initial | 100% | 0% |
| Canary | 90% | 10% |
| Expansion | 50% | 50% |
| Final release | 0% | 100% |

---

# Lab 14 — Enable Strict mTLS

## 114. Require Encrypted Workload Communication

Create `strict-mtls.yaml`:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: strict-mtls
  namespace: banking
spec:
  mtls:
    mode: STRICT
```

Apply:

```bash
kubectl apply -f strict-mtls.yaml
```

Test the enrolled frontend:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- curl -sS --max-time 5 http://payment
```

This should succeed.

Test the original non-mesh diagnostic Pod:

```bash
kubectl exec net-debug -n banking -- \
  curl -sS --max-time 5 http://payment
```

This should fail because the client is not participating in the required mesh mTLS communication.

---

# Lab 15 — Workload Identity-Based Authorization

## 115. Allow Only the Frontend Service Account

Create `payment-auth.yaml`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payment-frontend-only
  namespace: banking
spec:
  selector:
    matchLabels:
      app: payment
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/banking/sa/frontend
```

Apply:

```bash
kubectl apply -f payment-auth.yaml
```

Authorized request:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- curl -i http://payment
```

Create a different mesh client:

```bash
kubectl run mesh-unauthorized \
  -n banking \
  --image=nicolaka/netshoot:v0.13 \
  --restart=Never \
  --command -- sleep 36000
```

Wait for readiness:

```bash
kubectl wait \
  --for=condition=Ready \
  pod/mesh-unauthorized \
  -n banking \
  --timeout=120s
```

Test:

```bash
kubectl exec mesh-unauthorized \
  -n banking \
  -- curl -i http://payment
```

Expected:

```text
HTTP/1.1 403 Forbidden

RBAC: access denied
```

Both clients may have encrypted communication, but only the authorized service account is allowed to access the payment workload.

---

# Lab 16 — Istio Gateway Using Kubernetes Gateway API

## 116. Configure External Access

Install the Gateway API CRDs from a release compatible with your Istio version.

Use the official installation procedure:

[Istio Gateway API documentation](https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/?utm_source=chatgpt.com).

Verify:

```bash
kubectl get gatewayclass
```

Before this lab, remove the frontend-only authorization policy because the gateway uses a different workload identity:

```bash
kubectl delete authorizationpolicy \
  payment-frontend-only \
  -n banking
```

Create `istio-gateway.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: banking-gateway
  namespace: banking
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      hostname: bank.example.com
      port: 80
      protocol: HTTP
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: payment-route
  namespace: banking
spec:
  parentRefs:
    - name: banking-gateway
  hostnames:
    - bank.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /payment
      backendRefs:
        - name: payment
          port: 80
```

Apply:

```bash
kubectl apply -f istio-gateway.yaml
```

Inspect:

```bash
kubectl get gateway,httproute -n banking

kubectl get pods,svc -n banking
```

Istio can provision gateway workloads automatically in supported Gateway API configurations.

On the kubeadm cluster, the gateway's external load balancer address may remain pending.

Locate the generated gateway Service:

```bash
kubectl get svc -n banking \
  -l gateway.networking.k8s.io/gateway-name=banking-gateway
```

Port-forward the actual generated Service:

```bash
kubectl port-forward \
  -n banking \
  svc/banking-gateway-istio \
  8081:80
```

The generated Service name can vary; use the name returned by the previous command.

Test:

```bash
curl -H "Host: bank.example.com" \
  http://127.0.0.1:8081/payment
```

The internal VirtualService can remain useful for mesh-client routing, but its internal traffic weights should not be assumed to apply automatically to this HTTPRoute. Configure gateway-specific traffic splitting separately when required.

---

# Part 17 — Incident Simulation and Troubleshooting

The following incidents build upon the previous labs.

Perform one incident at a time, verify recovery and restore the baseline before moving to the next exercise.

---

# Incident 1 — Incorrect Service Selector

## 117. Scenario

The payment Pods are running, but the Service is unavailable.

Introduce the failure:

```bash
kubectl patch svc payment \
  -n banking \
  --type=merge \
  -p '{"spec":{"selector":{"app":"payment-wrong"}}}'
```

Observe:

```bash
kubectl get pods -n banking
```

All payment Pods may still show `Running`.

Inspect:

```bash
kubectl describe svc payment -n banking
```

```bash
kubectl get endpointslices \
  -n banking \
  -l kubernetes.io/service-name=payment \
  -o yaml
```

### Root cause

The Service selector does not match the application Pod labels.

### Remediation

```bash
kubectl patch svc payment \
  -n banking \
  --type=merge \
  -p '{"spec":{"selector":{"app":"payment"}}}'
```

### SRE learning

Running Pods do not guarantee that a Service has usable endpoints.

---

# Incident 2 — Incorrect TargetPort

## 118. Scenario

The Service has endpoints, but requests fail.

Introduce:

```bash
kubectl patch svc payment \
  -n banking \
  --type=json \
  -p='[
    {
      "op":"replace",
      "path":"/spec/ports/0/targetPort",
      "value":9999
    }
  ]'
```

Troubleshoot:

```bash
kubectl describe svc payment -n banking
```

```bash
kubectl get endpointslices \
  -n banking \
  -l kubernetes.io/service-name=payment \
  -o yaml
```

The application listens on port 8080, but traffic is directed to port 9999.

Restore:

```bash
kubectl patch svc payment \
  -n banking \
  --type=json \
  -p='[
    {
      "op":"replace",
      "path":"/spec/ports/0/targetPort",
      "value":8080
    }
  ]'
```

---

# Incident 3 — DNS Resolution Failure

## 119. Scenario

The application uses an incorrect Service name.

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- curl --max-time 5 http://payment-wrong
```

Diagnose:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- nslookup payment-wrong
```

Compare:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- nslookup payment
```

Inspect Services:

```bash
kubectl get svc -n banking
```

### Remediation

Correct the application endpoint configuration.

### Prevention

Use deployment configuration validation and integration tests.

---

# Incident 4 — NetworkPolicy Blocking Traffic

## 120. Scenario

An incorrect security policy blocks all payment ingress.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: incident-deny-payment
  namespace: banking
spec:
  podSelector:
    matchLabels:
      app: payment
  policyTypes:
    - Ingress
```

Apply the policy and test the frontend request.

Diagnose:

```bash
kubectl get networkpolicy -n banking
```

```bash
kubectl describe networkpolicy \
  incident-deny-payment \
  -n banking
```

Verify that:

- DNS resolves.
- Payment Pods are running.
- Service endpoints exist.
- Requests still time out or fail.

Restore:

```bash
kubectl delete networkpolicy \
  incident-deny-payment \
  -n banking
```

This exercise requires an enforcing CNI.

---

# Incident 5 — DNS Blocked by Egress Policy

## 121. Scenario

A newly introduced egress policy blocks DNS for the original diagnostic Pod.

Create:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: incident-deny-client-egress
  namespace: banking
spec:
  podSelector:
    matchLabels:
      run: net-debug
  policyTypes:
    - Egress
```

Apply and test:

```bash
kubectl exec net-debug -n banking -- \
  nslookup payment
```

Expected: DNS timeout or failure, assuming policy enforcement and the expected DNS architecture.

Troubleshoot:

```bash
kubectl get pod net-debug -n banking --show-labels

kubectl get networkpolicy -n banking
```

Restore:

```bash
kubectl delete networkpolicy \
  incident-deny-client-egress \
  -n banking
```

---

# Incident 6 — Incorrect Ingress Hostname

## 122. Scenario

The gateway is reachable, but the hostname does not match a routing rule.

```bash
curl -i \
  -H "Host: wrong.bank.example.com" \
  http://127.0.0.1:8081/payment
```

Expected: commonly HTTP 404 or another implementation-specific unmatched-route response.

Correct:

```bash
curl -i \
  -H "Host: bank.example.com" \
  http://127.0.0.1:8081/payment
```

### Root cause

The request did not match the configured hostname.

---

# Incident 7 — Incorrect Ingress Path

## 123. Scenario

The application is exposed at `/payment`, but a client requests `/payments`.

```bash
curl -i \
  -H "Host: bank.example.com" \
  http://127.0.0.1:8081/payments
```

Inspect:

```bash
kubectl describe httproute payment-route -n banking
```

Correct:

```bash
curl -i \
  -H "Host: bank.example.com" \
  http://127.0.0.1:8081/payment
```

Remember that HTTP path matching and path rewriting are separate operations.

---

# Incident 8 — TLS Certificate Verification Failure

## 124. Scenario

A client connects using a hostname not covered by the certificate.

During the Traefik TLS lab:

```bash
curl --cacert tls.crt \
  --resolve wrong.example.com:8443:127.0.0.1 \
  https://wrong.example.com:8443/payment
```

Inspect the certificate:

```bash
openssl x509 \
  -in tls.crt \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName
```

Inspect a live TLS connection:

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -servername bank.example.com \
  -CAfile tls.crt \
  -verify_hostname bank.example.com \
  -verify_return_error </dev/null
```

### Possible root causes

| Problem | Explanation |
|---|---|
| Wrong hostname | Certificate SAN does not match |
| Expired certificate | Certificate validity ended |
| Untrusted issuer | Client lacks the appropriate CA |
| Incorrect TLS Secret | Gateway presents another certificate |

Do not treat disabling certificate verification as a production remediation.

---

# Incident 9 — Missing Istio Sidecar

## 125. Scenario

Strict mTLS is enabled, but an application Pod has no Istio proxy.

Inspect:

```bash
kubectl get pods -n banking
```

A non-enrolled application may show:

```text
1/1
```

Instead of:

```text
2/2
```

Inspect namespace:

```bash
kubectl get namespace banking --show-labels
```

Inspect Pod containers:

```bash
kubectl get pod net-debug \
  -n banking \
  -o jsonpath='{.spec.containers[*].name}'
```

### Remediation

For a Deployment, enable the intended injection configuration and recreate its Pods through a rollout.

```bash
kubectl rollout restart deployment/frontend-client -n banking
```

For a standalone Pod, recreate it after verifying namespace enrollment.

---

# Incident 10 — Istio Authorization Failure

## 126. Scenario

A service is reachable and mTLS succeeds, but the request receives HTTP 403.

Reapply:

```bash
kubectl apply -f payment-auth.yaml
```

Test:

```bash
kubectl exec mesh-unauthorized \
  -n banking \
  -- curl -i http://payment
```

Inspect policies:

```bash
kubectl get authorizationpolicy -n banking
```

Inspect client service account:

```bash
kubectl get pod mesh-unauthorized \
  -n banking \
  -o jsonpath='{.spec.serviceAccountName}'
```

### Root cause

The authenticated workload identity does not match the authorization policy.

### Remediation

Use the approved service account or correct the intended authorization rule.

For subsequent labs:

```bash
kubectl delete authorizationpolicy \
  payment-frontend-only \
  -n banking
```

Do not resolve an authorization incident by indiscriminately allowing all traffic.

---

# Incident 11 — Incorrect DestinationRule Subset

## 127. Scenario

The VirtualService routes traffic to a subset with no matching endpoints.

Modify the `v2` subset in `payment-routing.yaml`:

```yaml
subsets:
  - name: v1
    labels:
      version: v1

  - name: v2
    labels:
      version: nonexistent
```

Route 100% of internal mesh traffic to `v2`.

Apply and test.

Expected: HTTP 503 or an upstream endpoint availability error.

Diagnose:

```bash
kubectl get pods -n banking --show-labels
```

```bash
kubectl get destinationrule payment -n banking -o yaml
```

```bash
istioctl analyze -n banking
```

Restore:

```yaml
- name: v2
  labels:
    version: v2
```

Reapply the file.

---

# Incident 12 — Canary Version Failure

## 128. Scenario

Version 2 becomes unavailable during a canary release.

Configure 50/50 routing.

Then:

```bash
kubectl scale deployment/payment-v2 \
  --replicas=0 \
  -n banking
```

Generate requests from the enrolled frontend:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- sh -c '
    for i in $(seq 1 20); do
      curl -s -o /dev/null -w "%{http_code}\n" http://payment
    done
  ' | sort | uniq -c
```

Illustrative output:

```text
11 200
 9 503
```

### Immediate mitigation

Route 100% of traffic to the healthy `v1` subset.

### Permanent remediation

Restore and investigate version 2:

```bash
kubectl scale deployment/payment-v2 \
  --replicas=2 \
  -n banking
```

Verify readiness before gradually restoring canary traffic.

---

# Incident 13 — Inject HTTP 503 Errors

## 129. Scenario

We want to validate whether the application and monitoring system detect a failing dependency.

Create a temporary VirtualService:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payment
  namespace: banking
spec:
  hosts:
    - payment
  http:
    - fault:
        abort:
          percentage:
            value: 50
          httpStatus: 503
      route:
        - destination:
            host: payment
            subset: v1
```

Apply:

```bash
kubectl apply -f payment-fault.yaml
```

Generate requests and count status codes.

Observe:

```text
200 OK

503 Service Unavailable
```

Restore:

```bash
kubectl apply -f payment-routing.yaml
```

This is a controlled way to demonstrate availability alerts without crashing the actual application Pods.

---

# Incident 14 — Inject Application Latency

## 130. Scenario

The payment service responds slowly.

Create:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payment
  namespace: banking
spec:
  hosts:
    - payment
  http:
    - fault:
        delay:
          percentage:
            value: 100
          fixedDelay: 5s
      route:
        - destination:
            host: payment
            subset: v1
```

Apply and test:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- curl -sS \
  --max-time 10 \
  -o /dev/null \
  -w 'HTTP=%{http_code} TIME=%{time_total}s\n' \
  http://payment
```

Expected: approximately five seconds of additional latency.

Test with a shorter client timeout:

```bash
kubectl exec \
  -n banking \
  deployment/frontend-client \
  -c client \
  -- curl --max-time 2 http://payment
```

Expected: client timeout.

Restore:

```bash
kubectl apply -f payment-routing.yaml
```

---

# Incident 15 — Readiness Probe Failure

## 131. Scenario

Application containers are running, but Kubernetes considers them unready.

Introduce a readiness probe targeting an unused port:

```bash
kubectl patch deployment payment-v1 \
  -n banking \
  --type=strategic \
  -p='{
    "spec":{
      "template":{
        "spec":{
          "containers":[
            {
              "name":"payment",
              "readinessProbe":{
                "httpGet":{
                  "path":"/",
                  "port":9999
                }
              }
            }
          ]
        }
      }
    }
  }'
```

Inspect:

```bash
kubectl get pods -n banking
```

```bash
kubectl describe deployment payment-v1 -n banking
```

```bash
kubectl get events \
  -n banking \
  --sort-by=.metadata.creationTimestamp
```

```bash
kubectl get endpointslices \
  -n banking \
  -l kubernetes.io/service-name=payment \
  -o yaml
```

During a rolling update, Kubernetes may retain older ready replicas to preserve availability.

### Remediation

Restore the correct Deployment definition:

```bash
kubectl apply -f banking-network.yaml
```

Verify:

```bash
kubectl rollout status deployment/payment-v1 -n banking
```

---

# Incident 16 — Cross-Node Networking Failure

## 132. Scenario

Pods on the same worker node communicate successfully, but communication across nodes fails.

This is a common symptom of:

- CNI routing failures.
- Overlay traffic blocked by infrastructure firewalls.
- Incorrect BGP configuration.
- MTU mismatches.
- Missing routes.

For a controlled trainer demonstration on a disposable Flannel VXLAN cluster, temporarily remove the dedicated internal Security Group rule permitting the configured VXLAN port between the worker nodes.

Do not perform this on a shared cluster.

### Troubleshoot

```bash
kubectl get pods -A -o wide
```

On the affected worker:

```bash
ip route

ip -d link show type vxlan

sudo journalctl -u kubelet -n 100 --no-pager
```

Inspect CNI Pods:

```bash
kubectl get daemonsets -A

kubectl get pods -A -o wide
```

Capture limited overlay traffic:

```bash
sudo tcpdump -ni any -c 10 'udp port 8472'
```

Use the port appropriate for the installed CNI.

Restore the approved network rule and verify cross-node Pod connectivity.

---

# Incident 17 — Gateway External IP Pending

## 133. Scenario

A gateway Service shows:

```text
TYPE           EXTERNAL-IP
LoadBalancer   <pending>
```

Inspect:

```bash
kubectl describe svc \
  banking-gateway-istio \
  -n banking
```

```bash
kubectl get events \
  -n banking \
  --sort-by=.metadata.creationTimestamp
```

### Possible root causes

| Cause | Explanation |
|---|---|
| No cloud controller | kubeadm cluster lacks load balancer integration |
| IAM permissions missing | Controller cannot provision cloud resources |
| Incorrect subnet configuration | Load balancer cannot select suitable subnets |
| Cloud quota exceeded | Resource allocation rejected |
| Controller failure | Reconciliation is not working |

For training, use port forwarding.

For production, install and configure the appropriate supported load balancer integration.

---

# Incident 18 — Istio Control Plane or Proxy Configuration Problem

## 134. Scenario

A routing change is applied, but one workload does not receive the expected configuration.

Inspect:

```bash
istioctl proxy-status
```

Possible indicators include synchronized, stale or missing configuration.

Inspect control-plane health:

```bash
kubectl get pods -n istio-system
```

```bash
kubectl logs deployment/istiod \
  -n istio-system \
  --tail=100
```

Identify the frontend Pod:

```bash
FRONTEND_POD=$(kubectl get pods \
  -n banking \
  -l app=frontend-client \
  -o jsonpath='{.items[0].metadata.name}')
```

Inspect proxy configuration:

```bash
istioctl proxy-config listeners \
  "$FRONTEND_POD" -n banking
```

```bash
istioctl proxy-config routes \
  "$FRONTEND_POD" -n banking
```

```bash
istioctl proxy-config clusters \
  "$FRONTEND_POD" -n banking
```

```bash
istioctl proxy-config endpoints \
  "$FRONTEND_POD" -n banking
```

| Command | Purpose |
|---|---|
| `listeners` | Inspect traffic listeners |
| `routes` | Inspect HTTP routing configuration |
| `clusters` | Inspect upstream destinations |
| `endpoints` | Inspect available upstream endpoints |
| `secret` | Inspect certificate and secret metadata |
| `proxy-status` | Inspect proxy/control-plane synchronization |

This is one of the most useful troubleshooting capabilities provided by Istio.

---

# Part 18 — Advanced Ambient Mesh Exercise

## 135. Ambient Mode Architecture Lab

Use a separate disposable cluster or follow the official migration procedure. Do not simply install ambient mode over the existing sidecar lab without reviewing compatibility.

Install:

```bash
istioctl install \
  --set profile=ambient \
  -y
```

Create a dedicated namespace:

```bash
kubectl create namespace ambient-lab
```

Enroll:

```bash
kubectl label namespace ambient-lab \
  istio.io/dataplane-mode=ambient
```

Inspect:

```bash
kubectl get daemonsets -n istio-system
```

Verify the ztunnel and Istio CNI components.

For supported Layer 7 functionality, deploy a waypoint using the official Istio procedure.

```bash
istioctl waypoint apply \
  --namespace ambient-lab \
  --enroll-namespace
```

Inspect:

```bash
kubectl get gateway -n ambient-lab
```

Compare the architecture and resource consumption with the sidecar deployment.

Official reference: [Istio ambient mesh documentation](https://istio.io/latest/docs/ambient/?utm_source=chatgpt.com).

---

# Part 19 — Kubernetes Networking Troubleshooting Runbook

## 136. End-to-End Diagnostic Flow

When a user reports that an application is unavailable:

```text
Is the Gateway Reachable?
          |
          v
Does DNS Resolve?
          |
          v
Does TCP Connectivity Work?
          |
          v
Does TLS Negotiation Work?
          |
          v
Does Host/Path Routing Match?
          |
          v
Does the Service Exist?
          |
          v
Are EndpointSlices Populated?
          |
          v
Are Backend Pods Ready?
          |
          v
Is the Application Listening?
          |
          v
Are Network Policies Allowing Traffic?
          |
          v
Is Istio mTLS Compatible?
          |
          v
Does Authorization Permit the Request?
          |
          v
Are Istio Routes and Subsets Correct?
          |
          v
Is the Application Dependency Healthy?
```

Do not immediately restart all Pods when an application becomes unavailable.

Collect evidence and identify the failing layer first.

---

## 137. HTTP Error Code Troubleshooting

| Error | Possible networking or application cause |
|---|---|
| 400 | Invalid HTTP request |
| 401 | Authentication required or invalid |
| 403 | Authorization policy or application permission denial |
| 404 | Incorrect host, path or application resource |
| 429 | Rate limiting or overload protection |
| 500 | Application internal error |
| 502 | Invalid or failed upstream response |
| 503 | No healthy upstream, connection failure, injected error or overload |
| 504 | Upstream timeout |
| Connection refused | No listener or actively rejected connection |
| Connection timeout | Network policy, firewall, routing or unresponsive destination |
| DNS failure | Incorrect hostname or resolver problem |

The status code alone does not establish the root cause.

---

## 138. Common Envoy Response Flags

| Flag | Typical meaning |
|---|---|
| `UH` | No healthy upstream |
| `UF` | Upstream connection failure |
| `UT` | Upstream request timeout |
| `NR` | No route configured |
| `UO` | Upstream overflow |
| `UC` | Upstream connection termination |
| `URX` | Retry limit exceeded |
| `FI` | Fault injected |
| `DI` | Delay injected |

These flags are particularly useful when Envoy access logging is enabled.

---

## 139. Kubernetes Networking Command Cheat Sheet

| Command | Purpose |
|---|---|
| `kubectl get nodes -o wide` | Inspect node IP addresses |
| `kubectl get pods -A -o wide` | Inspect Pod addresses and placement |
| `kubectl get svc -A` | Inspect Services |
| `kubectl get endpointslices -A` | Inspect Service backends |
| `kubectl get ingress -A` | Inspect Ingress resources |
| `kubectl get ingressclass` | Inspect ingress implementations |
| `kubectl get gatewayclass` | Inspect gateway implementations |
| `kubectl get gateway -A` | Inspect gateways |
| `kubectl get httproute -A` | Inspect HTTP routing |
| `kubectl get networkpolicy -A` | Inspect network policies |
| `kubectl describe pod POD` | Inspect Pod configuration and events |
| `kubectl logs POD -c CONTAINER` | Inspect container logs |
| `kubectl port-forward svc/NAME 8080:80` | Test a Service through local forwarding |
| `kubectl get events -A` | Inspect cluster events |

---

## 140. Linux Networking Command Cheat Sheet

| Command | Purpose |
|---|---|
| `ip addr` | Inspect IP addresses |
| `ip -br addr` | Compact interface addresses |
| `ip link` | Inspect interfaces |
| `ip route` | Inspect routing |
| `ip route get IP` | Determine route to destination |
| `ip neigh` | Inspect neighbor information |
| `bridge link` | Inspect bridge ports |
| `ss -lntp` | Inspect listening TCP sockets |
| `ss -lunp` | Inspect listening UDP sockets |
| `nc -vz -w 5 HOST PORT` | Test TCP connectivity |
| `dig HOST` | Diagnose DNS |
| `curl -v URL` | Inspect HTTP/TLS connection behavior |
| `tcpdump -ni any -c 10` | Capture a limited number of packets |
| `iptables -t nat -L -n -v` | Inspect NAT rules |
| `nft list ruleset` | Inspect nftables |
| `lsns -t net` | Inspect network namespaces |

---

## 141. Istio Command Cheat Sheet

| Command | Purpose |
|---|---|
| `istioctl version` | Inspect Istio versions |
| `istioctl x precheck` | Check installation prerequisites |
| `istioctl analyze -A` | Analyze configuration |
| `istioctl proxy-status` | Inspect proxy synchronization |
| `istioctl proxy-config listeners POD` | Inspect listeners |
| `istioctl proxy-config routes POD` | Inspect routes |
| `istioctl proxy-config clusters POD` | Inspect upstream clusters |
| `istioctl proxy-config endpoints POD` | Inspect upstream endpoints |
| `istioctl proxy-config secret POD` | Inspect proxy certificate metadata |
| `kubectl get virtualservice -A` | Inspect Istio routing |
| `kubectl get destinationrule -A` | Inspect subsets and destination policies |
| `kubectl get peerauthentication -A` | Inspect mTLS configuration |
| `kubectl get authorizationpolicy -A` | Inspect authorization rules |

---

# Part 20 — Production Architecture Across AWS, Azure and Google Cloud

## 142. Managed Kubernetes Networking Comparison

| Capability | Amazon EKS | Azure AKS | Google GKE |
|---|---|---|---|
| Cloud network | AWS VPC | Azure VNet | Google Cloud VPC |
| Native networking | AWS VPC CNI | Azure CNI options | GKE networking |
| External load balancing | AWS ALB/NLB | Azure Load Balancer/Application Gateway options | Google Cloud Load Balancing |
| Network security | Security Groups and network policies | NSGs and network policies | VPC firewall and network policies |
| Gateway API | Supported implementations | Supported implementations | Supported implementations |
| Istio | Self-managed or supported mesh offerings | Istio-based service mesh add-on | Cloud Service Mesh offerings |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| Managed SQL | Amazon RDS/Aurora | Azure PostgreSQL/Azure SQL | Cloud SQL/AlloyDB |

Exact supported features depend on the service tier, cluster version and networking configuration.

---

## 143. Enterprise Banking Architecture

```text
                         Customer
                            |
                         HTTPS
                            |
                       Public DNS
                            |
                    WAF / DDoS Protection
                            |
                    Cloud Load Balancer
                            |
                     Kubernetes Gateway
                            |
                    Istio Ingress Gateway
                            |
                    Frontend Microservice
                            |
                     Authenticated mTLS
                            |
         -----------------------------------------
         |                  |                    |
     Accounts           Payments             Reporting
         |                  |                    |
         |             Fraud Detection           |
         |                  |                    |
         -----------------------------------------
                            |
                  Private Database Network
                            |
                 Managed PostgreSQL / Oracle
                            |
                    Encrypted Backups
```

Observability:

```text
Application and Mesh Metrics
             |
         Prometheus
             |
           Grafana
             |
        Alertmanager

Application and Proxy Logs
             |
            Loki

Distributed Traces
             |
       Tempo / Jaeger

Service Mesh Topology
             |
            Kiali
```

Istio workload mTLS does not automatically secure the separate database protocol connection to an external managed database. Configure database TLS and authentication independently.

---

# Part 21 — Integration With DevOps Tools

## 144. Terraform

Terraform can provision:

- VPC and subnets.
- Kubernetes clusters.
- Cloud load balancers.
- Security Groups.
- Managed databases.
- IAM identities.
- DNS infrastructure.

Terraform manages infrastructure lifecycle, while Kubernetes manifests and GitOps controllers can manage application networking configuration.

---

## 145. Ansible

Ansible can configure kubeadm nodes with:

- Required Linux packages.
- containerd.
- Kernel networking parameters.
- Kubernetes installation.
- Diagnostic tools.
- Approved networking configurations.

---

## 146. GitHub Actions

A CI/CD pipeline can validate:

```text
Kubernetes YAML
       |
Schema Validation
       |
Policy Validation
       |
Istio Configuration Analysis
       |
Container Build
       |
Staging Deployment
       |
Connectivity Tests
       |
Canary Deployment
       |
Production Approval
```

Useful validation tools include:

| Tool | Purpose |
|---|---|
| kubeconform | Kubernetes schema validation |
| Helm lint | Helm chart validation |
| istioctl analyze | Istio configuration analysis |
| Kyverno | Kubernetes policy enforcement |
| OPA Gatekeeper | Admission policy enforcement |
| Argo CD | GitOps deployment |
| Argo Rollouts | Progressive delivery |
| Flagger | Automated canary analysis |

---

## 147. GitOps and Istio Canary Releases

```text
Developer
    |
Git Commit
    |
GitHub Actions
    |
Build Application v2
    |
Update GitOps Repository
    |
Argo CD / Argo Rollouts
    |
Istio Traffic Distribution
    |
Prometheus Metrics
    |
Promote or Roll Back
```

Example:

```text
Version 1: 90%
Version 2: 10%

Monitor:
- HTTP 5xx error rate
- P95/P99 latency
- Application readiness
- Business success rate

If healthy:
Increase v2 traffic.

If unhealthy:
Restore v1 traffic.
```

This combines CI/CD, service mesh networking and SRE reliability practices.

---

# Part 22 — Incident Report Template

## 148. Participant Incident Workbook

Participants should document each incident using the following structure.

| Field | Details |
|---|---|
| Incident ID | INC-NET-001 |
| Incident title | |
| Affected namespace | |
| Affected application | |
| Customer impact | |
| Detection time | |
| Recovery time | |
| HTTP response or error | |
| DNS status | |
| TCP connectivity status | |
| Service endpoint status | |
| Pod readiness | |
| NetworkPolicy status | |
| Istio mTLS status | |
| Authorization status | |
| Diagnostic commands | |
| Evidence collected | |
| Root cause | |
| Immediate remediation | |
| Permanent corrective action | |
| Preventive monitoring | |

---

## 149. Incident Summary Matrix

| Incident | Main symptom | Primary diagnostic |
|---|---|---|
| Incorrect Service selector | No usable endpoints | EndpointSlices |
| Wrong targetPort | Connection failure | Service and application port |
| Wrong Service name | DNS failure | nslookup/dig |
| NetworkPolicy deny | Timeout or denied traffic | NetworkPolicy |
| DNS egress blocked | DNS timeout | DNS and egress rules |
| Wrong gateway hostname | HTTP 404 | Gateway/Ingress host rules |
| Wrong path | HTTP 404 | HTTPRoute/Ingress paths |
| TLS failure | Certificate error | OpenSSL/curl |
| Missing sidecar | mTLS connectivity failure | Pod containers |
| Authorization failure | HTTP 403 | AuthorizationPolicy |
| Wrong subset | HTTP 503 | DestinationRule |
| Canary failure | Partial HTTP 503 | Replica and route health |
| Fault injection | Controlled HTTP errors | VirtualService |
| Injected latency | Slow response | curl timing/Prometheus |
| Readiness failure | Unready endpoints | Pod events and probes |
| Cross-node failure | Node-dependent connectivity | CNI/routes/firewall |
| External IP pending | Gateway not externally available | Service events |
| Stale proxy configuration | Inconsistent routing | istioctl proxy-status |

---

# Part 23 — Cost Management and Cleanup

## 150. Remove Training Resources

Delete the banking namespace after confirming it contains only disposable resources:

```bash
kubectl delete namespace banking
```

Delete the optional ambient namespace:

```bash
kubectl delete namespace ambient-lab
```

If Traefik is still installed:

```bash
helm list -A
```

```bash
helm uninstall traefik -n traefik
```

Remove Istio only if the cluster is dedicated to this training:

```bash
istioctl uninstall --purge -y
```

```bash
kubectl delete namespace istio-system
```

Review remaining resources:

```bash
kubectl get pods,svc -A

kubectl get gateway -A

kubectl get persistentvolumeclaims -A
```

Also review AWS resources for remaining EC2 instances, EBS volumes, load balancers, Elastic IP addresses and monitoring resources.

Deleting Kubernetes resources does not necessarily remove every associated cloud resource immediately.

---

# Part 24 — Recommended Learning Roadmap

## 151. Beginner-to-Advanced Progression

| Level | Topic | Practical outcome |
|---:|---|---|
| 1 | Linux networking | Understand interfaces and routing |
| 2 | Network namespaces | Understand network isolation |
| 3 | veth and bridges | Understand virtual networking |
| 4 | CNI | Understand Pod network creation |
| 5 | Overlay networking | Understand cross-node traffic |
| 6 | Pod communication | Test direct Pod connectivity |
| 7 | ClusterIP | Create stable application endpoints |
| 8 | NodePort | Expose applications through nodes |
| 9 | LoadBalancer | Understand cloud integration |
| 10 | EndpointSlices | Diagnose Service backends |
| 11 | kube-proxy | Understand Service forwarding |
| 12 | CoreDNS | Implement service discovery |
| 13 | NetworkPolicy | Restrict workload communication |
| 14 | Ingress | Configure HTTP routing |
| 15 | TLS | Secure external communication |
| 16 | Gateway API | Configure modern gateway routing |
| 17 | Istio architecture | Understand mesh control and data planes |
| 18 | Sidecar injection | Enroll application workloads |
| 19 | DestinationRule | Define application versions |
| 20 | VirtualService | Manage application traffic |
| 21 | Canary deployment | Perform progressive releases |
| 22 | Header routing | Implement targeted testing |
| 23 | Timeouts and retries | Improve dependency resilience |
| 24 | Fault injection | Test controlled failures |
| 25 | mTLS | Encrypt workload communication |
| 26 | AuthorizationPolicy | Enforce workload identity |
| 27 | Ambient mesh | Understand alternative mesh architecture |
| 28 | Prometheus and Grafana | Monitor service communication |
| 29 | Distributed tracing | Diagnose dependency latency |
| 30 | Incident troubleshooting | Identify networking root causes |
| 31 | GitOps integration | Automate controlled networking changes |
| 32 | Production architecture | Design secure microservices connectivity |

---

# Part 25 — Official Learning Resources

| Topic | Documentation |
|---|---|
| Kubernetes networking | [Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/?utm_source=chatgpt.com) |
| Kubernetes Services | [Service Documentation](https://kubernetes.io/docs/concepts/services-networking/service/?utm_source=chatgpt.com) |
| EndpointSlices | [EndpointSlice Documentation](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/?utm_source=chatgpt.com) |
| Kubernetes DNS | [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/?utm_source=chatgpt.com) |
| NetworkPolicy | [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/?utm_source=chatgpt.com) |
| Ingress | [Ingress Documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/?utm_source=chatgpt.com) |
| Gateway API | [Gateway API Documentation](https://gateway-api.sigs.k8s.io/?utm_source=chatgpt.com) |
| CNI | [Container Network Interface](https://www.cni.dev/?utm_source=chatgpt.com) |
| Calico | [Calico Documentation](https://docs.tigera.io/calico/latest/about/?utm_source=chatgpt.com) |
| Cilium | [Cilium Documentation](https://docs.cilium.io/?utm_source=chatgpt.com) |
| Traefik | [Traefik Documentation](https://doc.traefik.io/traefik/?utm_source=chatgpt.com) |
| Istio | [Istio Documentation](https://istio.io/latest/docs/?utm_source=chatgpt.com) |
| Istio architecture | [Istio Architecture](https://istio.io/latest/docs/ops/deployment/architecture/?utm_source=chatgpt.com) |
| Istio traffic management | [Traffic Management](https://istio.io/latest/docs/concepts/traffic-management/?utm_source=chatgpt.com) |
| Istio security | [Istio Security](https://istio.io/latest/docs/concepts/security/?utm_source=chatgpt.com) |
| Istio troubleshooting | [Istio Diagnostic Tools](https://istio.io/latest/docs/ops/diagnostic-tools/?utm_source=chatgpt.com) |
| Envoy | [Envoy Proxy Documentation](https://www.envoyproxy.io/docs/envoy/latest/?utm_source=chatgpt.com) |
| Kiali | [Kiali Documentation](https://kiali.io/docs/?utm_source=chatgpt.com) |
| Prometheus | [Prometheus Documentation](https://prometheus.io/docs/?utm_source=chatgpt.com) |
| cert-manager | [cert-manager Documentation](https://cert-manager.io/docs/?utm_source=chatgpt.com) |
| Argo Rollouts | [Argo Rollouts Documentation](https://argo-rollouts.readthedocs.io/?utm_source=chatgpt.com) |

---

# Final Understanding — How All Networking Components Fit Together

```text
Linux Kernel
     |
Network Namespaces, Interfaces, Routes
     |
Container Runtime
     |
CNI
     |
Pod Networking
     |
Kubernetes Services
     |
CoreDNS + EndpointSlices
     |
NetworkPolicy
     |
Ingress / Gateway API
     |
Istio Service Mesh
     |
mTLS + Authorization + Traffic Management
     |
Prometheus + Grafana + Logs + Traces
     |
SRE Incident Management
```

| Component | Question it answers |
|---|---|
| Linux networking | How does a packet move through the operating system? |
| CNI | How does a Pod obtain an IP and network connectivity? |
| Service | How does an application obtain a stable endpoint? |
| EndpointSlice | Which backend endpoints are available? |
| CoreDNS | How does an application discover another service? |
| kube-proxy or replacement | How does Service traffic reach backend endpoints? |
| NetworkPolicy | Which workloads can communicate at the network layer? |
| Ingress | How does external HTTP traffic reach applications? |
| Gateway API | How do we define modern, expressive gateway routing? |
| Istio | How do we manage, secure and observe service communication? |
| mTLS | How do workloads authenticate and encrypt communication? |
| AuthorizationPolicy | Which authenticated workloads are allowed to make requests? |
| VirtualService | How should requests be routed? |
| DestinationRule | Which destination versions and traffic policies should be used? |
| Prometheus | How do we measure network and application behavior? |
| Grafana | How do we visualize service health? |
| Kiali | How do we understand service mesh relationships? |

**Training assumptions and limitations:** I have selected your existing Ubuntu 24.04, kubeadm, containerd and AWS us-east-1 environment as the foundation. Traefik is used for traditional Ingress, Gateway API for modern external routing, and Istio sidecar mode for the primary mesh exercises. The guide contains 16 core hands-on labs, 18 incident simulations and an optional ambient mesh exercise. The commands and manifests have not been executed against your cluster, and the example container image tags, Helm chart versions and Kubernetes–Istio compatibility matrix have not been live-verified. Verify these before conducting the training. NetworkPolicy exercises require an enforcing CNI, and the complete observability stack may exceed the practical capacity of your restricted t3.medium training instances.
