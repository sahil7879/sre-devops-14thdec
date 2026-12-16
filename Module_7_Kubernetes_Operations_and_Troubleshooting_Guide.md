# Module 7 - Kubernetes Operations and Troubleshooting

**Platform:** Ubuntu Server 24.04 LTS x86-64 on EC2, Kubernetes 1.35 with kubeadm and containerd, Bash, and kubectl.  
**Outcome:** Deploy an inventory web application, verify Kubernetes routing and configuration, and recover from workload, Service and rollout problems.

## Prepare the training cluster

Use your existing training kubeadm cluster if it has at least one `Ready` node that accepts Pods and healthy DNS. Otherwise, the setup below creates a single-node cluster on a **fresh `t3.medium`** in `us-east-1`. The exercises use regular SSH and only a few small Pods. Use your approved subnet and allow outbound HTTPS to Ubuntu and Kubernetes repositories, GitHub and the image registries. Allow SSH only from your approved source. The single-node lab does not require public API, kubelet, NodePort or Ingress access.

On the machine where you run `kubectl`, create the lab directories. On an existing cluster use your approved kubeconfig and verify the target context first.

```bash
LAB="$HOME/sre-module7"
NS=sre-module7
mkdir -p "$LAB"/{manifests,evidence,bin}
kubectl config current-context
kubectl get nodes -o wide
```

**Command notes**

- `LAB` and `NS` hold the local workspace and namespace. `mkdir -p` creates missing parent directories. `kubectl config current-context` identifies the target cluster and credentials, and `get nodes -o wide` lists extra details such as node IP, Kubernetes version and container runtime. Set `LAB` and `NS` again after reconnecting.
- If you are building the fresh cluster and `kubectl` is absent or has no context, complete the next two sections before running the Kubernetes checks. On a working training cluster skip both setup sections and start at Topic 1.

### Fresh setup A. Install the runtime and Kubernetes tooling

Use this block only on a fresh dedicated EC2 VM. It writes host-level runtime and networking settings and restarts containerd. These steps are also the common preparation if you choose to add a dedicated worker later.

```bash
sudo apt-get update
sudo apt-get install -y containerd ca-certificates curl gpg
sudo swapoff -a
swapon --show

printf 'overlay\nbr_netfilter\n' | sudo tee /etc/modules-load.d/sre-kubernetes.conf
sudo modprobe overlay
sudo modprobe br_netfilter
sudo tee /etc/sysctl.d/99-sre-kubernetes.conf >/dev/null <<'SYSCTL'
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
SYSCTL
sudo sysctl --system

sudo install -d -m 0755 /etc/containerd /etc/apt/keyrings
containerd config default > "$LAB/containerd.toml"
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' "$LAB/containerd.toml"
grep -n 'SystemdCgroup = true' "$LAB/containerd.toml"
sudo install -m 0644 "$LAB/containerd.toml" /etc/containerd/config.toml
sudo systemctl enable --now containerd
sudo systemctl restart containerd
sudo systemctl is-active containerd
```

**Command notes**

- `apt-get update` refreshes package indexes. `install -y` installs the runtime and helper tools and answers yes to prompts. `swapoff -a` disables active swap, and `swapon --show` lists any still-active devices. If the EC2 image enables swap at boot, keep it disabled across reboots on this dedicated lab host before proceeding.
- `/etc/modules-load.d` makes the modules load at boot. `modprobe` loads them now. `overlay` supports the runtime's filesystem layers. `br_netfilter` enables filtering of bridged packets. `sysctl --system` reloads system settings, including bridge filtering and IPv4 forwarding for Pod traffic.
- `install -d -m 0755` creates the directories with an explicit mode. `containerd config default` writes a baseline configuration to the lab workspace. `sed -i` edits it in place to use the systemd cgroup driver; `grep -n` confirms the setting. Install only after the matching line appears. `enable --now` enables and starts the service, `restart` reads the installed settings and `is-active` verifies the daemon is up.

Install from the official 1.35 minor-version repository. Ubuntu's package and the Kubernetes patch versions can vary with repository updates.

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-1-35.gpg
printf '%s\n' 'deb [signed-by=/etc/apt/keyrings/kubernetes-1-35.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes-1-35.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
dpkg-query -W kubelet kubeadm kubectl containerd | tee "$LAB/evidence/node-packages.txt"
```

**Command notes**

- `curl -fsSL` fails on HTTP errors, hides progress, prints errors and follows redirects. `gpg --dearmor -o` converts the downloaded public signing key to an APT-readable keyring. `signed-by` scopes verification to that key.
- `apt-mark hold` prevents unplanned Kubernetes package upgrades. `dpkg-query -W` reports installed package versions and `tee` saves them. Use a planned upgrade process for all nodes.

[Installing kubeadm](https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) · [Kubernetes container runtimes](https://v1-35.docs.kubernetes.io/docs/setup/production-environment/container-runtimes/)

### Fresh setup B. Initialize the control plane and Pod network

Replace the placeholder with this instance's **primary private IPv4**. The Flannel Pod network is `10.244.0.0/16`; ensure it and the standard `10.96.0.0/12` Service CIDR do not overlap the VPC or routed networks in your lab.

```bash
PRIVATE_IP="REPLACE_WITH_EC2_PRIVATE_IP"
sudo kubeadm init --apiserver-advertise-address="$PRIVATE_IP" \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock \
  --kubernetes-version="$(kubeadm version -o short)"

mkdir -p "$HOME/.kube"
sudo install -m 0600 -o "$(id -un)" -g "$(id -gn)" \
  /etc/kubernetes/admin.conf "$HOME/.kube/config"
curl -fsSL https://github.com/flannel-io/flannel/releases/download/v0.28.11/kube-flannel.yml \
  -o "$LAB/manifests/kube-flannel.yml"
kubectl apply -f "$LAB/manifests/kube-flannel.yml"
kubectl -n kube-flannel rollout status daemonset/kube-flannel-ds --timeout=180s
kubectl wait --for=condition=Ready nodes --all --timeout=180s
```

**Command notes**

- `kubeadm init` initializes the API server and other control-plane components. `--apiserver-advertise-address` selects the private interface address, `--pod-network-cidr` matches Flannel, `--cri-socket` selects containerd and `--kubernetes-version` matches the installed kubeadm version. Treat bootstrap output and the admin kubeconfig as sensitive.
- `install -m 0600 -o ... -g ...` copies kubeconfig with owner-only permissions and sets it to your username and primary group. `curl -o` saves a pinned release manifest locally, and `kubectl apply -f` creates or updates the resources in that manifest. `-n` selects a namespace. `rollout status` waits for the Flannel DaemonSet, and `wait --for=condition=Ready ... --all --timeout=180s` bounds the node-readiness check.
- Do not apply this Flannel manifest to a cluster that already has a CNI plugin. If the fresh node stays `NotReady`, inspect Flannel and kubelet status before moving on.

For a **single-node lab only**, allow workloads on the control-plane node.

```bash
CP_NODE=$(kubectl get nodes -l node-role.kubernetes.io/control-plane \
  -o jsonpath='{.items[0].metadata.name}')
kubectl taint node "$CP_NODE" node-role.kubernetes.io/control-plane:NoSchedule-
kubectl -n kube-system rollout status deployment/coredns --timeout=180s
kubectl get nodes -o wide
```

**Command notes**

- `-l` filters by the control-plane label and JSONPath extracts the first matching name from this fresh, one-node cluster. The trailing `-` in `taint ...:NoSchedule-` removes that taint, allowing lab Pods on the node. Wait for CoreDNS after scheduling is possible and verify the node is `Ready`.

**Optional dedicated worker.** Keep the control-plane taint if using a separate worker from the start. Prepare the worker as in Setup A with the same Kubernetes version. Use private networking between the dedicated lab nodes. Ensure the approved private security-group rules allow the API server on TCP 6443, kubelet on TCP 10250, and Flannel VXLAN on UDP 8472 between the relevant nodes. Run `sudo kubeadm token create --print-join-command` on the control plane to generate a short-lived bootstrap command. Execute its output with `sudo` only on the intended worker, adding `--cri-socket=unix:///run/containerd/containerd.sock`. Do not include the token in your lab evidence. Confirm both nodes are ready and wait for CoreDNS. Delete the temporary bootstrap token using `sudo kubeadm token delete TOKEN_ID` once the worker has joined. For the storage lab, manually create the local directory on whichever node you select.

[Creating a cluster with kubeadm](https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/) · [Flannel releases](https://github.com/flannel-io/flannel/releases/tag/v0.28.11)

## 1. Control plane and worker nodes

The API server accepts and validates operations, etcd stores cluster state, the scheduler assigns Pods to nodes and controllers reconcile desired state. The worker runs Pods through kubelet and the container runtime. During an incident, first determine whether the API is reachable and whether one or all nodes are affected.

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get --raw='/readyz'
```

**Command notes**

- `cluster-info` reports cluster endpoints. `get` lists resources and `-o wide` exposes extra fields such as nodes and IPs. `--raw='/readyz'` requests the API server readiness endpoint and requires appropriate permissions. A healthy API does not guarantee healthy Pods.

## 2. Pods, Deployments, ReplicaSets and Namespaces

A Pod groups one or more containers. A Deployment manages ReplicaSets, and a ReplicaSet keeps the desired number of Pods. Use a Namespace to scope application objects and support commands. Start with a standalone Pod, then deploy the managed application.

```bash
kubectl create namespace "$NS"
kubectl -n "$NS" run intro --image=python:3.12.16-slim-bookworm \
  --restart=Never --command -- python -c "print('pod started')"
kubectl -n "$NS" wait --for=jsonpath='{.status.phase}'=Succeeded pod/intro --timeout=120s
kubectl -n "$NS" logs pod/intro
```

**Command notes**

- `create namespace` scopes the exercises. `run --image` uses a pinned example image and `--restart=Never` creates a standalone one-shot Pod. `--command --` passes the following command to the container. `wait --for=jsonpath=...` waits for phase `Succeeded`. `logs` reads the short output before you move to a persistent workload. On a rerun use the existing namespace and delete the completed lab Pod before creating its replacement.

Create the Deployment from this manifest. Subsequent topics continue with this Deployment unless stated otherwise.

```bash
cat > "$LAB/manifests/web.yaml" <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inventory-web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: inventory-web
  template:
    metadata:
      labels:
        app: inventory-web
    spec:
      containers:
        - name: web
          image: python:3.12.16-slim-bookworm
          command: ["/bin/sh", "-c"]
          args:
            - |
              printf 'inventory release %s\n' "$RELEASE" > /tmp/index.html
              exec python -u -m http.server 8080 --directory /tmp
          env:
            - name: RELEASE
              value: v1
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 3
            timeoutSeconds: 2
          resources:
            requests:
              cpu: 50m
              memory: 48Mi
            limits:
              cpu: 250m
              memory: 128Mi
YAML
kubectl -n "$NS" apply -f "$LAB/manifests/web.yaml"
kubectl -n "$NS" rollout status deployment/inventory-web --timeout=120s
kubectl -n "$NS" get deploy,rs,pods -l app=inventory-web -o wide
```

**Command notes**

- The quoted here-document writes literal YAML. `spec.selector` matches the Pod template labels. The shell writes a versioned document and uses `exec` to replace itself with Python. Python `-u` flushes logs promptly, `-m http.server` runs the standard-library server, and `--directory /tmp` serves the document. `apply -f` submits the manifest, `rollout status` waits for readiness, and `get deploy,rs,pods -l ...` shows the related resources. Use a Deployment for workloads that need controlled replacement.

## 3. Services, labels, selectors and discovery

A `ClusterIP` Service supplies a stable name and internally reachable port. Its selector connects it to Pods through EndpointSlices. Kubernetes DNS resolves the Service name. A selector typo can leave the DNS name present while connections fail.

```bash
kubectl -n "$NS" expose deployment inventory-web --name=inventory-web \
  --port=80 --target-port=8080 --type=ClusterIP \
  --dry-run=client -o yaml > "$LAB/manifests/service.yaml"
kubectl -n "$NS" apply -f "$LAB/manifests/service.yaml"
kubectl -n "$NS" get endpointslice -l kubernetes.io/service-name=inventory-web -o wide
kubectl -n "$NS" run client --image=python:3.12.16-slim-bookworm \
  --restart=Never --command -- sleep 7200
kubectl -n "$NS" wait --for=condition=Ready pod/client --timeout=120s
kubectl -n "$NS" exec client -- python -c \
  "from urllib.request import urlopen; print(urlopen('http://inventory-web/', timeout=3).read().decode())"
```

**Command notes**

- `expose ... --port=80 --target-port=8080 --type=ClusterIP` describes Service port 80 forwarded to Pod port 8080. `--dry-run=client -o yaml` prints the generated manifest without creating it. Inspect it, then apply it to use a reproducible YAML definition.
- `get endpointslice -l ...` shows the selected backends. `run client ... sleep 7200` creates a temporary troubleshooting Pod. `exec ... -- python -c` runs an inline HTTP check from inside the namespace. Expect `inventory release v1`. Use this to test the application from an actual client network path.

## 4. ConfigMaps and Secrets

A ConfigMap stores non-sensitive settings. A Secret supplies sensitive application inputs. Use only a dummy value in this lab. Base64 in Kubernetes Secret manifests is an encoding, so use approved RBAC, encryption and secret administration for production credentials.

```bash
printf 'feature=inventory\n' > "$LAB/feature.properties"
kubectl -n "$NS" create configmap inventory-config --from-literal=APP_MODE=training \
  --from-file="$LAB/feature.properties" --dry-run=client -o yaml \
  > "$LAB/manifests/configmap.yaml"
kubectl -n "$NS" apply -f "$LAB/manifests/configmap.yaml"
kubectl -n "$NS" create secret generic inventory-example --from-literal=DEMO_TOKEN=dummy-only
kubectl -n "$NS" describe secret inventory-example
```

**Command notes**

- `--from-literal` creates a key from an inline value and `--from-file` uses the filename as the key and its contents as the value. Generate and apply the ConfigMap YAML. `create secret generic` creates an opaque Secret. `describe secret` shows key names and sizes. Keep real credentials out of command arguments, shell history and checked-in YAML.

```bash
cat > "$LAB/manifests/config-reader.yaml" <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: config-reader
spec:
  restartPolicy: Never
  containers:
    - name: reader
      image: python:3.12.16-slim-bookworm
      command: ["/bin/sh", "-c"]
      args: ['printf "mode=%s\n" "$APP_MODE"; cat /config/feature.properties; test -n "$DEMO_TOKEN" && printf "dummy secret present\n"']
      env:
        - name: APP_MODE
          valueFrom:
            configMapKeyRef:
              name: inventory-config
              key: APP_MODE
        - name: DEMO_TOKEN
          valueFrom:
            secretKeyRef:
              name: inventory-example
              key: DEMO_TOKEN
      volumeMounts:
        - name: config
          mountPath: /config
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: inventory-config
        items:
          - key: feature.properties
            path: feature.properties
YAML
kubectl -n "$NS" apply -f "$LAB/manifests/config-reader.yaml"
kubectl -n "$NS" wait --for=jsonpath='{.status.phase}'=Succeeded pod/config-reader --timeout=120s
kubectl -n "$NS" logs pod/config-reader
```

**Command notes**

- `configMapKeyRef` and `secretKeyRef` inject individual keys into the process environment. `items` projects only the file-based key, mounted read-only. `test -n` confirms a nonempty dummy value without printing it. `logs` should show training mode, the file's contents and the presence check. Environment-injected values require recreating the Pod to see later changes. Mounted configuration can update for running Pods, subject to kubelet propagation and application reload behavior.

## 5. Ingress and external access

A ClusterIP Service is internal. A NodePort exposes a port on nodes, subject to network rules. A LoadBalancer Service needs a load-balancer implementation. An Ingress defines HTTP host and path routing, which an Ingress controller implements. Use the lab Traefik controller below to test routing through a local port-forward. For new platform designs, evaluate Gateway API alongside the existing Ingress API.

Install this controller on a dedicated training cluster if you have permission. If a controller is already provided, use its IngressClass and Service and skip installing Traefik. Change the YAML class and the port-forward command to match that controller.

```bash
HELM_VERSION=v4.2.4
HELM_FILE="helm-$HELM_VERSION-linux-amd64.tar.gz"
curl -fsSL "https://get.helm.sh/$HELM_FILE" -o "$LAB/$HELM_FILE"
printf '%s  %s\n' 'c306b46f719b0a4da32d0f78ee21bf90ce8d602f15b22ab753f0674d1670a7f3' \
  "$LAB/$HELM_FILE" | sha256sum --check
```

**Command notes**

- `curl -o` fetches the fixed Linux x86-64 Helm release to the workspace. `printf ... | sha256sum --check` verifies it against the checksum listed in the official release. Proceed only if the check returns `OK`. Use checksum verification before extracting executable tooling.

```bash
tar -xzf "$LAB/$HELM_FILE" -C "$LAB" linux-amd64/helm
install -m 0755 "$LAB/linux-amd64/helm" "$LAB/bin/helm"
"$LAB/bin/helm" repo add traefik https://traefik.github.io/charts
"$LAB/bin/helm" repo update
"$LAB/bin/helm" upgrade --install m7-traefik traefik/traefik \
  --namespace sre-module7-ingress --create-namespace --version 43.3.0 \
  --set fullnameOverride=m7-traefik \
  --set ingressClass.name=m7-traefik --set ingressClass.isDefaultClass=false \
  --set service.type=ClusterIP --set providers.kubernetesGateway.enabled=false \
  --wait --timeout 180s
kubectl get ingressclass
kubectl -n sre-module7-ingress get service m7-traefik
```

**Command notes**

- `tar -xzf ... -C` extracts the named executable from a gzip archive into the provided directory. `install -m 0755` makes the lab copy executable. `helm repo add` names the official chart source and `repo update` refreshes chart indexes.
- `upgrade --install` installs or updates the named release. `--namespace` and `--create-namespace` scope the release, and `--version` pins the chart. `--set` configures an explicit non-default class, internal ClusterIP service and disabled Gateway API provider. `--wait --timeout` limits the readiness wait. Check for `m7-traefik` and a listed HTTP Service port before creating the route.

```bash
cat > "$LAB/manifests/ingress.yaml" <<'YAML'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: inventory-web
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
  ingressClassName: m7-traefik
  rules:
    - host: inventory.lab.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: inventory-web
                port:
                  number: 80
YAML
kubectl -n "$NS" apply -f "$LAB/manifests/ingress.yaml"
kubectl -n "$NS" describe ingress inventory-web
kubectl -n sre-module7-ingress port-forward --address 127.0.0.1 service/m7-traefik 18097:80
```

**Command notes**

- `ingressClassName` identifies the controller and the Traefik annotation uses the HTTP entrypoint. `host` and `pathType: Prefix` route matching HTTP traffic to Service port 80. `describe` shows the route and backend. A blank external address in this private setup can coexist with successful loopback testing.
- `port-forward --address 127.0.0.1 ... 18097:80` starts a foreground listener on EC2 loopback and forwards to the controller Service. Keep it running while you use a second SSH session for the probe.

```bash
curl -fsS --max-time 5 -H 'Host: inventory.lab.test' http://127.0.0.1:18097/
```

**Command notes**

- `-H` sends the HTTP Host header expected by the Ingress rule. `-f` treats HTTP errors as failure, `-sS` hides progress but shows transfer errors, and `--max-time 5` bounds the request. Expect the current inventory release. Stop the forward with `Ctrl+C` after verification. Use this method to isolate Ingress rule behavior from cloud load-balancer or external DNS behavior.

[Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Traefik chart](https://github.com/traefik/traefik-helm-chart) · [Helm release checksums](https://github.com/helm/helm/releases/tag/v4.2.4)

## 6. Requests, limits and resource scheduling

The scheduler uses requests and node allocatable capacity. CPU limits may cause throttling. A container exceeding its memory limit may be killed. Compare current requests, node capacity and scheduling events before increasing limits.

```bash
kubectl -n "$NS" set resources deployment/inventory-web -c web \
  --requests=cpu=100m,memory=64Mi --limits=cpu=250m,memory=128Mi
kubectl -n "$NS" rollout status deployment/inventory-web --timeout=120s
kubectl -n "$NS" describe deployment inventory-web
kubectl get nodes -o custom-columns='NAME:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory'
```

**Command notes**

- `set resources -c web` updates the named container's requests and limits. `100m` is one tenth of a CPU and `64Mi` is 64 mebibytes. A Pod template change triggers a rollout, which `rollout status` checks. `describe` shows resource settings and recent events. `-o custom-columns=...` reads selected allocatable fields. Use these for scheduling checks without installing a metrics server.

## 7. Rolling updates, rollbacks and scaling

A rolling update creates a new ReplicaSet and replaces Pods based on the rollout settings. Scaling changes the desired replica count. Rollback restores an earlier Pod template. In a version-controlled environment, also update the source manifest when changing desired state.

```bash
kubectl -n "$NS" scale deployment/inventory-web --replicas=2
kubectl -n "$NS" set env deployment/inventory-web RELEASE=v2
kubectl -n "$NS" rollout status deployment/inventory-web --timeout=120s
kubectl -n "$NS" rollout history deployment/inventory-web
kubectl -n "$NS" exec client -- python -c \
  "from urllib.request import urlopen; print(urlopen('http://inventory-web/', timeout=3).read().decode())"
kubectl -n "$NS" rollout undo deployment/inventory-web
kubectl -n "$NS" rollout status deployment/inventory-web --timeout=120s
kubectl -n "$NS" exec client -- python -c \
  "from urllib.request import urlopen; print(urlopen('http://inventory-web/', timeout=3).read().decode())"
kubectl -n "$NS" scale deployment/inventory-web --replicas=1
```

**Command notes**

- `scale --replicas=2` changes the desired count. `set env ... RELEASE=v2` modifies the Pod template; `rollout history` lists its revisions. The in-cluster probe should read `v2` after replacement completes.
- `rollout undo` returns to the preceding revision. `rollout status` verifies that replacement and the second probe should read `v1`. The last command scales down for the remaining exercises. If the debugging Pod has expired after two hours, delete it and recreate it using the client lines in Topic 3.

## 8. Persistent Volumes and Persistent Volume Claims

A PersistentVolume (PV) represents storage, and a PersistentVolumeClaim (PVC) is a workload's request for it. This lab uses a node-local directory and static binding. Local storage keeps data tied to one node. A production CSI-backed volume can provide different placement and durability properties.

```bash
kubectl get nodes -L kubernetes.io/hostname
```

**Command notes**

- `-L` displays the selected label as a column. Note the `kubernetes.io/hostname` value of a node that schedules lab workloads. On that node's SSH session, create the backing directory with the next command.

```bash
sudo install -d -m 0755 /var/lib/sre-module7-storage
```

**Command notes**

- `install -d -m 0755` creates the named directory and sets its mode. This is the backing directory for the local PV. On a multi-node cluster, create it on the selected worker. Use a separate path for disposable data.

Back in the kubectl shell, set the label value and generate the manifest.

```bash
STORAGE_NODE="REPLACE_WITH_KUBERNETES_HOSTNAME_LABEL"
cat > "$LAB/manifests/storage.yaml" <<YAML
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: sre-m7-local
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: sre-m7-local-pv
spec:
  capacity:
    storage: 64Mi
  volumeMode: Filesystem
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: sre-m7-local
  local:
    path: /var/lib/sre-module7-storage
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values: ["$STORAGE_NODE"]
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: inventory-data
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: sre-m7-local
  resources:
    requests:
      storage: 64Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: storage-check
spec:
  containers:
    - name: shell
      image: python:3.12.16-slim-bookworm
      command: ["sleep", "7200"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: inventory-data
YAML
kubectl -n "$NS" apply -f "$LAB/manifests/storage.yaml"
kubectl -n "$NS" wait --for=condition=Ready pod/storage-check --timeout=120s
kubectl -n "$NS" get pvc inventory-data
kubectl -n "$NS" exec storage-check -- sh -c "printf 'inventory=42\n' > /data/checkpoint.txt"
kubectl -n "$NS" delete pod storage-check
kubectl -n "$NS" apply -f "$LAB/manifests/storage.yaml"
kubectl -n "$NS" wait --for=condition=Ready pod/storage-check --timeout=120s
kubectl -n "$NS" exec storage-check -- cat /data/checkpoint.txt
```

**Command notes**

- The unquoted `<<YAML` expands the selected node label. `WaitForFirstConsumer` lets the scheduler consider the Pod's placement before binding. `nodeAffinity` constrains the PV to the backing node. `ReadWriteOnce` requests read/write attachment on one node and `Retain` keeps backing data after the claim is released. The listed capacity guides matching; it does not enforce a filesystem quota for this local directory.
- `apply -f` creates the claim and its consumer along with the cluster-scoped resources. `get pvc` should report `Bound`. `exec ... sh -c` writes to the volume from inside the Pod, so the `>` redirection applies there. `delete pod` removes only the consumer. Reapplying the manifest recreates the Pod and `cat` should still return `inventory=42`. Use this sequence to separate Pod lifecycle from data lifecycle.

[Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

## 9. Operational commands and evidence

Start an incident with a namespace-scoped snapshot. Inspect the controller state, container output, backend selection and recent events before changing anything.

```bash
kubectl -n "$NS" get deploy,rs,pods,svc -o wide | tee "$LAB/evidence/workload-state.txt"
kubectl -n "$NS" describe deployment inventory-web
kubectl -n "$NS" logs deployment/inventory-web -c web --tail=25
kubectl -n "$NS" exec deployment/inventory-web -c web -- printenv RELEASE
kubectl -n "$NS" get events --sort-by=.metadata.creationTimestamp | tail -n 20
```

**Command notes**

- `get -o wide` inventories related resources and `tee` saves the output. `describe` expands conditions and event context. `logs -c web --tail=25` chooses the container and limits recent output. `exec ... -- printenv RELEASE` reads only the named lab variable from the container. `--sort-by` orders events by their creation timestamp and `tail -n 20` retains the most recent visible rows.

## 10. Crash loops, image pulls, Pending Pods and failed probes

Use four named, isolated Pods. These expected failures leave the working Deployment in place.

```bash
kubectl -n "$NS" run crash-demo --image=python:3.12.16-slim-bookworm \
  --restart=Always --command -- sh -c 'echo "missing required lab setting" >&2; exit 17'
kubectl -n "$NS" run image-demo --image=python:sre-m7-tag-does-not-exist --restart=Never

cat > "$LAB/manifests/faults.yaml" <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: pending-demo
spec:
  nodeSelector:
    training.sre.example/availability: deliberately-missing
  containers:
    - name: web
      image: python:3.12.16-slim-bookworm
---
apiVersion: v1
kind: Pod
metadata:
  name: probe-demo
spec:
  containers:
    - name: web
      image: python:3.12.16-slim-bookworm
      command: ["python", "-m", "http.server", "8080", "--directory", "/tmp"]
      readinessProbe:
        httpGet:
          port: 8080
          path: /missing-probe-path
        periodSeconds: 3
YAML
kubectl -n "$NS" apply -f "$LAB/manifests/faults.yaml"
kubectl -n "$NS" get pods crash-demo image-demo pending-demo probe-demo -o wide
kubectl -n "$NS" logs pod/crash-demo --previous
kubectl -n "$NS" describe pod image-demo
kubectl -n "$NS" describe pod pending-demo
kubectl -n "$NS" describe pod probe-demo
```

**Command notes**

- `--restart=Always` causes a restart after the deliberate `exit 17`. `--restart=Never` avoids restarting the process if it exits, but the kubelet can still retry an image pull. `nodeSelector` prevents placement on unlabelled nodes. The readiness URL returns `404` while the server still runs.
- `logs --previous` reads the prior terminated container after the first restart. `describe` shows image pull, scheduling or probe events. Image and restart failures may take a short time to progress to `ImagePullBackOff` or `CrashLoopBackOff`. Retry inspection after the first events arrive.

| Symptom | Evidence | Recovery in a real workload |
| --- | --- | --- |
| `CrashLoopBackOff` | Previous logs show the error and container termination shows exit 17. | Fix the failing configuration or command in the owning controller. |
| `ErrImagePull` or `ImagePullBackOff` | Pod events show a missing tag or image pull failure. | Verify registry, tag or digest and authorized image access. |
| `Pending` | `FailedScheduling` reports the unmatched node selector. | Correct placement, taints, storage or requests according to the event. |
| Running with `0/1` ready | Readiness event shows HTTP 404 while the process remains alive. | Correct the readiness path, port or dependency. |

A readiness failure removes the Pod from normal Service routing when selected. A liveness probe can trigger a restart. A startup probe delays readiness and liveness checks until startup succeeds.

```bash
kubectl -n "$NS" delete pod crash-demo image-demo pending-demo probe-demo
```

**Command notes**

- This deletes only the four fault fixtures so they stop consuming resources or producing retries. Use named cleanup in a shared training namespace.

## 11. End-to-end incident - Service connectivity and rollout recovery

Investigate a broken Service selector first. Then reproduce a bad Deployment readiness change and roll it back. Start after Topics 2, 3 and 7 with `v1` healthy and the one-shot client still running. The troubleshooting order is cluster context and nodes, Deployment and Pods, Service and EndpointSlice, then optional Ingress and external routing.

### A. Baseline and selector failure

```bash
kubectl -n "$NS" get pods -l app=inventory-web --show-labels
kubectl -n "$NS" get endpointslice -l kubernetes.io/service-name=inventory-web -o wide \
  | tee "$LAB/evidence/service-before.txt"
kubectl -n "$NS" patch service inventory-web --type=merge -p '{"spec":{"selector":{"app":"inventory-mismatch"}}}'
kubectl -n "$NS" get service inventory-web -o jsonpath='{.spec.selector.app}{"\n"}'
kubectl -n "$NS" get endpointslice -l kubernetes.io/service-name=inventory-web -o wide \
  | tee "$LAB/evidence/service-during.txt"
kubectl -n "$NS" exec client -- python -c \
  "from urllib.request import urlopen; print(urlopen('http://inventory-web/', timeout=3).read().decode())"
```

**Command notes**

- `--show-labels` prints actual Pod labels and `tee` records the baseline backends. `patch --type=merge -p` applies a JSON merge patch to only the Service selector. `get -o jsonpath=...` prints the current selection key. Repeat inspection after controllers converge if you still see a previous endpoint.
- The in-cluster client should fail even though Pods are ready and the Service object exists. Use this evidence to distinguish an empty backend list from an application crash.

### B. Restore the Service and verify

```bash
kubectl -n "$NS" apply -f "$LAB/manifests/service.yaml"
kubectl -n "$NS" get endpointslice -l kubernetes.io/service-name=inventory-web -o wide
kubectl -n "$NS" exec client -- python -c \
  "from urllib.request import urlopen; print(urlopen('http://inventory-web/', timeout=3).read().decode())"
```

**Command notes**

- Apply the reviewed Service manifest to restore the selector. Wait for a ready EndpointSlice backend, then probe through the Service and expect the `v1` response. Retry the probe once if reconciliation was still in progress. If you ran the Ingress exercise, retest its host-based route as an additional verification point.

### C. Fail a readiness rollout and undo it

```bash
kubectl -n "$NS" patch deployment inventory-web --type=strategic -p \
  '{"spec":{"template":{"spec":{"containers":[{"name":"web","readinessProbe":{"httpGet":{"path":"/invalid-readiness"}}}]}}}}'
kubectl -n "$NS" rollout status deployment/inventory-web --timeout=25s
kubectl -n "$NS" get pods -l app=inventory-web
kubectl -n "$NS" get events --sort-by=.metadata.creationTimestamp | tail -n 20
kubectl -n "$NS" rollout undo deployment/inventory-web
kubectl -n "$NS" rollout status deployment/inventory-web --timeout=120s
kubectl -n "$NS" exec client -- python -c \
  "from urllib.request import urlopen; print(urlopen('http://inventory-web/', timeout=3).read().decode())"
```

**Command notes**

- The strategic merge patch finds the container named `web` and changes only the readiness path. The short `--timeout=25s` is expected to return nonzero because the candidate does not become ready. Events should include HTTP 404. The older ready replica can still serve traffic during the blocked rollout.
- `rollout undo` restores the preceding Pod template. Wait for convergence and verify through the Service. Record which condition failed, the affected revision, and the passing request after rollback.

## Cleanup

Keep the evidence and manifests. If the resources were created solely for this lab, stop the port-forward and run:

```bash
kubectl delete namespace "$NS"
kubectl delete pv sre-m7-local-pv --ignore-not-found
kubectl delete storageclass sre-m7-local --ignore-not-found
```

**Command notes**

- Namespace deletion removes its lab workloads. `--ignore-not-found` allows cleanup when the storage exercise was skipped. The `Retain` policy leaves the node's local folder and its data in place. If clearing disposable state, remove the named `checkpoint.txt` and empty backing directory on its node after reviewing the contents.

If you installed the dedicated Traefik release, remove it with `"$LAB/bin/helm" uninstall m7-traefik --namespace sre-module7-ingress`. `uninstall` removes release-managed resources in that namespace. Keep the cluster if it is used by later exercises. A dedicated temporary EC2 node can be stopped or terminated through the approved lab lifecycle when you finish.
