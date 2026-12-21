# Module 16 — End-to-End Capstone Exercise

Deliver a synthetic inventory API, verify its Docker deployment, respond to a dependency outage and capture a postmortem. The full cloud path combines Terraform, Ansible, Docker and live telemetry. The standalone path lets you practise configuration, deployment and incident response on the existing lab VM.

## 1. Decide the scope and prepare the target

| Requirement | Lab choice |
| --- | --- |
| Controller | Existing Ubuntu 24.04 LTS x86-64 EC2 lab host. |
| Cloud target | One separate EC2 instance in `us-east-1`, `t3.micro` or `t3.medium`. Use the approved lab subnet and a group that permits SSH only from the controller’s group. |
| Service | Synthetic inventory API, container port 18086, published to host loopback only. No real credentials or records in the image. |
| Objectives | Successful and correct inventory reads. Treat 503 responses as a simulated incident. |
| Change gate | Review Terraform before apply, Ansible inventory and task scope before execution, and customer-path verification after deploy. |

### Cloud path — Terraform provisioning

Use [Module 9](./Module_9_Terraform_for_Production_Infrastructure_Automation_Guide.md), **Prepare the existing EC2 control host**, then Sections 1–3. That creates the exact Terraform configuration, profile, key, subnet selection and approved child instance. On a fresh controller follow that dependency from its first AWS CLI installation step. Sections 4–8 are optional for this capstone. If you already have the Module 9 instance, reuse it. Terraform state must still track the instance before handoff. On a new cloud run, retain the approved one-create plan output as your provisioning evidence. Record the account, region, intended subnet and ID. Do not publish binary plans.

~~~bash
terraform -chdir="$HOME/sre-labs/terraform/module9" state list
terraform -chdir="$HOME/sre-labs/terraform/module9" output -raw instance_id
terraform -chdir="$HOME/sre-labs/terraform/module9" output -raw private_ip
~~~

`-chdir` selects the working root and `output -raw` returns a plain value. Expect `module.web.aws_instance.node` and its identifiers. If the instance was destroyed, use the Module 9 plan and apply steps again before continuing. Keep outbound registry/package access on the target.

### Standalone path — existing lab VM

Skip the cloud provisioning commands and use the controller as the managed host. Use a general-purpose training VM with working Docker. If Docker is missing on a fresh general-purpose VM, the Ansible setup below installs Ubuntu’s `docker.io`. On a Kubernetes node without Docker, use another VM so the container runtime stays intact.

## 2. Set up Ansible and select one inventory

Run as the ordinary user on the controller. Do not put private keys or state files in Git.

~~~bash
sudo apt-get update
sudo apt-get install -y pipx python3 curl openssh-client
pipx install 'ansible-core==2.20.*'
export PATH="$HOME/.local/bin:$PATH"
ansible --version
mkdir -p "$HOME/sre-labs/module16"/{evidence,source}
cd "$HOME/sre-labs/module16"
~~~

`pipx` gives Ansible its own environment. `export PATH` exposes the executable to this shell. Record the version. Run one of the inventory blocks. For a cloud target, verify its SSH fingerprint against the trusted EC2 system log or an administrator source before accepting the first connection. If your key is passphrase-protected run `eval "$(ssh-agent -s)"` and `ssh-add "$HOME/.ssh/sre-m9-ed25519"` first. The agent makes the unlocked key available to the current shell’s SSH clients.

~~~bash
# Cloud inventory
TARGET_IP=$(terraform -chdir="$HOME/sre-labs/terraform/module9" output -raw private_ip)
ssh -i "$HOME/.ssh/sre-m9-ed25519" "ubuntu@$TARGET_IP" 'hostname; sudo -n true'
cat > inventory.ini <<EOF
[capstone]
inventory-ec2 ansible_host=$TARGET_IP ansible_user=ubuntu ansible_ssh_private_key_file=$HOME/.ssh/sre-m9-ed25519 ansible_python_interpreter=/usr/bin/python3 install_lab_docker=true
EOF
~~~

~~~bash
# Standalone inventory
cat > inventory.ini <<'EOF'
[capstone]
inventory-local ansible_connection=local ansible_python_interpreter=/usr/bin/python3 install_lab_docker=false
EOF
~~~

If using the standalone path on a fresh **non-Kubernetes** VM without Docker, change `install_lab_docker=false` in `inventory.ini` to `true`. If your local sudo requests a password, add `-K` to operations with `-b` or playbooks with `become: true`. `ssh -i` selects the key, and `sudo -n true` confirms noninteractive sudo. `ansible.builtin.ping` checks transport and Python.

~~~bash
ansible-inventory -i inventory.ini --graph
ansible capstone -i inventory.ini -m ansible.builtin.ping
ansible capstone -i inventory.ini -m ansible.builtin.command -a 'ss -ltn sport = :18086'
~~~

`--graph` shows hosts and groups. `-m` selects a module and `-a` supplies arguments. `ss -ltn` verifies port 18086 is free.

## 3. Build and deploy with Docker

First create the full app source. Copy the complete block while in the `source` directory. Return to the root directory before using Ansible.

~~~bash
cd "$HOME/sre-labs/module16/source"
~~~

~~~bash
cat > app.py <<'PY'
import json
import os
import threading
import time
import uuid
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

failure_file = Path(os.getenv("FAILURE_FILE", "state/outage"))
counts = {200: 0, 503: 0}
limits = (0.05, 0.1, 0.3, 1.0)
buckets = [0] * len(limits)
total_seconds = 0.0
stats_lock = threading.Lock()


def emit(**fields):
    print(json.dumps({"ts": datetime.now(timezone.utc).isoformat(), **fields}),
          flush=True)


def metrics():
    with stats_lock:
        lines = [
            "# HELP inventory_requests_total Number of completed items requests.",
            "# TYPE inventory_requests_total counter",
        ]
        lines.extend(f'inventory_requests_total{{route="/items",status="{code}"}} {n}'
                     for code, n in counts.items())
        lines.extend([
            "# HELP inventory_request_duration_seconds Items request duration.",
            "# TYPE inventory_request_duration_seconds histogram",
        ])
        lines.extend(f'inventory_request_duration_seconds_bucket{{route="/items",le="{limit:g}"}} {n}'
                     for limit, n in zip(limits, buckets))
        total = sum(counts.values())
        lines.extend([
            f'inventory_request_duration_seconds_bucket{{route="/items",le="+Inf"}} {total}',
            f'inventory_request_duration_seconds_count{{route="/items"}} {total}',
            f'inventory_request_duration_seconds_sum{{route="/items"}} {total_seconds}',
            "# HELP inventory_dependency_ready Readiness of the synthetic dependency.",
            "# TYPE inventory_dependency_ready gauge",
            f"inventory_dependency_ready {int(not failure_file.exists())}",
        ])
    return "\n".join(lines) + "\n"


class Handler(BaseHTTPRequestHandler):
    def log_message(self, *_args):
        pass

    def respond(self, status, body, media="application/json", request_id=None):
        payload = body.encode()
        self.send_response(status)
        self.send_header("Content-Type", media)
        self.send_header("Content-Length", str(len(payload)))
        if request_id:
            self.send_header("X-Request-ID", request_id)
        self.end_headers()
        self.wfile.write(payload)

    def do_GET(self):
        global total_seconds
        if self.path == "/metrics":
            self.respond(200, metrics(), "text/plain; version=0.0.4")
            return

        down = failure_file.exists()
        if self.path == "/healthz":
            self.respond(503 if down else 200, json.dumps({"ready": not down}))
            return
        if self.path != "/items":
            self.respond(404, '{"error":"unknown endpoint"}')
            return

        request_id, trace_id = uuid.uuid4().hex, uuid.uuid4().hex
        start = time.monotonic()
        time.sleep(0.25 if down else 0.02)
        duration = time.monotonic() - start
        status = 503 if down else 200

        with stats_lock:
            counts[status] += 1
            total_seconds += duration
            for i, limit in enumerate(limits):
                if duration <= limit:
                    buckets[i] += 1

        emit(event="dependency", level="ERROR" if down else "INFO",
             request_id=request_id, trace_id=trace_id, span="inventory_store",
             result="unavailable" if down else "ok")
        emit(event="request", level="ERROR" if down else "INFO",
             request_id=request_id, trace_id=trace_id, span="GET /items",
             status=status, duration_ms=round(duration * 1000))
        body = {"error": "inventory unavailable"} if down else {"items": ["adapter", "cable"]}
        self.respond(status, json.dumps(body), request_id=request_id)


if __name__ == "__main__":
    address = os.getenv("APP_BIND", "127.0.0.1")
    port = int(os.getenv("APP_PORT", "18082"))
    emit(event="listening", level="INFO", bind=address, port=port)
    ThreadingHTTPServer((address, port), Handler).serve_forever()
PY
~~~

The fixture uses only Python 3.12’s standard library. `/items` returns synthetic inventory, `/healthz` reports dependency readiness, and `/metrics` exposes counters, a histogram and a readiness gauge. The file `state/outage` triggers a local simulated dependency failure. Each API request generates structured logs with a request ID and a shared trace ID. The two span labels illustrate where a real tracing SDK would instrument the request and its dependency. The fixture does not require a tracing backend.

~~~bash
cat > Dockerfile <<'EOF'
FROM python:3.12.12-slim-bookworm
WORKDIR /lab
COPY --chown=65534:65534 app.py /lab/app.py
RUN mkdir -p /lab/state
USER 65534:65534
ENV APP_BIND=0.0.0.0 APP_PORT=18086 FAILURE_FILE=/lab/state/outage
EXPOSE 18086
CMD ["python", "-u", "app.py"]
EOF

cat > .dockerignore <<'EOF'
*
!app.py
!Dockerfile
EOF

cd "$HOME/sre-labs/module16"
cat > setup.yml <<'EOF'
---
- name: Configure the dedicated inventory host
  hosts: capstone
  become: true
  tasks:
    - name: Install Docker on a fresh non-cluster host when requested
      ansible.builtin.apt:
        name: docker.io
        state: present
        update_cache: true
        cache_valid_time: 3600
      when: install_lab_docker | bool
    - name: Verify Docker is available
      ansible.builtin.command: docker --version
      changed_when: false
    - name: Ensure Docker daemon is running
      ansible.builtin.systemd_service:
        name: docker
        state: started
        enabled: true
    - name: Create the dedicated source and state folders
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        owner: root
        group: root
        mode: "0755"
      loop:
        - /opt/sre-m16
        - /opt/sre-m16/source
        - /opt/sre-m16/state
    - name: Copy the build context
      ansible.builtin.copy:
        src: "source/{{ item }}"
        dest: "/opt/sre-m16/source/{{ item }}"
        owner: root
        group: root
        mode: "0644"
      loop:
        - app.py
        - Dockerfile
        - .dockerignore
EOF

ansible-playbook -i inventory.ini --syntax-check setup.yml
ansible-playbook -i inventory.ini --list-hosts setup.yml
ansible-playbook -i inventory.ini --limit capstone setup.yml
ansible capstone -i inventory.ini -b -m ansible.builtin.command \
  -a 'docker build --pull -t sre-m16-inventory:1.0.0 /opt/sre-m16/source'
ansible capstone -i inventory.ini -b -m ansible.builtin.command \
  -a 'docker run -d --name sre-m16-inventory -p 127.0.0.1:18086:18086 -v /opt/sre-m16/state:/lab/state:ro sre-m16-inventory:1.0.0'
ansible capstone -i inventory.ini -b -m ansible.builtin.command \
  -a 'docker inspect sre-m16-inventory'
~~~

`--list-hosts` checks scope, `--limit` restricts the run and `-b` uses sudo. `docker build --pull` checks for the requested base tag and `-t` assigns the lab release tag. `docker run -d` starts in the background, `--name` gives the container a stable name, `-p` binds it only to host loopback, and `-v …:ro` mounts the failure fixture read-only. `docker inspect` reports container attributes, including image and port mappings. If you rerun after a prior deployment, inspect the named lab container and remove only that exact container before relaunch. Keep the image and pulled base restricted to lab use. [Docker build](https://docs.docker.com/reference/cli/docker/buildx/build/) · [Docker container run](https://docs.docker.com/reference/cli/docker/container/run/)

## 4. Verify and record a healthy baseline

Run these from the controller. Ansible’s URI module executes on the managed host, so the loopback URL is evaluated where the container runs.

~~~bash
cat > verify.yml <<'EOF'
---
- name: Verify the deployed inventory service
  hosts: capstone
  gather_facts: false
  tasks:
    - name: Wait for readiness
      ansible.builtin.uri:
        url: http://127.0.0.1:18086/healthz
        status_code: 200
      register: health
      until: health.status | default(0) == 200
      retries: 5
      delay: 2
    - name: Verify a correct inventory response
      ansible.builtin.uri:
        url: http://127.0.0.1:18086/items
        status_code: 200
        return_content: true
      register: items
      failed_when: (items.status | default(0)) != 200 or 'adapter' not in (items.content | default(''))
EOF

ansible-playbook -i inventory.ini --limit capstone verify.yml
ansible capstone -i inventory.ini -m ansible.builtin.command \
  -a 'curl -fsS http://127.0.0.1:18086/metrics' | tee evidence/baseline.prom
date -u +%FT%TZ | tee evidence/baseline-utc.txt
~~~

`until`, `retries` and `delay` bound the readiness wait. `failed_when` checks user-visible content. `curl -fsS` fails on HTTP errors and suppresses progress, and `tee` stores the output. This standalone telemetry path uses the app’s live Prometheus-format counters and logs. If you also have an approved Prometheus deployment, compare equivalent request and readiness panels without opening a public metrics port. Do not point the Module 12 scraper at a different host’s loopback address.

## 5. End-to-end incident — detect, repair and confirm

Insert the marker on the managed host. Gather the customer response, the current metrics and container logs before changing the service.

~~~bash
ansible capstone -i inventory.ini -b -m ansible.builtin.file \
  -a 'path=/opt/sre-m16/state/outage state=touch mode=0644'
ansible capstone -i inventory.ini -m ansible.builtin.command \
  -a 'curl -sS -i http://127.0.0.1:18086/items' | tee evidence/incident-http.txt
ansible capstone -i inventory.ini -m ansible.builtin.command \
  -a 'curl -fsS http://127.0.0.1:18086/metrics' | tee evidence/incident.prom
ansible capstone -i inventory.ini -b -m ansible.builtin.command \
  -a 'docker logs --tail 20 sre-m16-inventory' | tee evidence/incident-logs.txt
grep -F '503' evidence/incident-http.txt
grep -F 'inventory_dependency_ready 0' evidence/incident.prom
~~~

`state=touch` creates the scoped marker. `curl -i` includes the request ID. `docker logs --tail 20` shows the latest entries. `grep -F` matches literal evidence. Look for the request ID in the dependency error and record which signals rule out a stopped service. A platform or process restart is unnecessary in the fixture because the monitored process is running and the marker explains the failure.

Preview the narrow change and apply after checking the target. Confirm the user path recovers.

~~~bash
ansible capstone -i inventory.ini -b --check --diff -m ansible.builtin.file \
  -a 'path=/opt/sre-m16/state/outage state=absent'
ansible capstone -i inventory.ini -b -m ansible.builtin.file \
  -a 'path=/opt/sre-m16/state/outage state=absent'
ansible-playbook -i inventory.ini --limit capstone verify.yml
ansible capstone -i inventory.ini -m ansible.builtin.command \
  -a 'curl -fsS http://127.0.0.1:18086/metrics' | tee evidence/recovered.prom
~~~

`--check` previews the change and `--diff` displays the module’s predicted differences when supported. `state=absent` idempotently clears the marker. Check `inventory_dependency_ready 1` and a correct customer response. The counter of historic failures remains cumulative.

## 6. Optional Kubernetes inspection

Use the existing Module 7 cluster or the inventory GitHub Actions capstone. This optional branch inspects the already deployed course application. It does not move the local Docker image or incident marker into the cluster. On a shell with the approved Kubernetes context, use the actual namespace and deployment name from your previous lab.

~~~bash
kubectl config current-context
kubectl -n inventory-pipeline get deploy,svc,pods -o wide
kubectl -n inventory-pipeline rollout status deployment/inventory --timeout=90s
kubectl -n inventory-pipeline logs deployment/inventory --tail=20
~~~

`current-context` shows the active cluster identity. `-n` scopes to a namespace. `-o wide` shows scheduling and network columns where available. `rollout status` waits for the target to become ready. `--tail=20` limits logs. If this earlier workload is absent, use [the runner capstone guide](./Capstone_GitHub_Actions_Docker_Kubernetes_Control_Plane_Runner_Lab.md) or skip the optional branch. Avoid creating a second deployment in a shared namespace.

## 7. Capture deliverables and clean up

~~~bash
cat > evidence/incident-report.md <<'EOF'
# Inventory capstone
- Target, account/region and approved Terraform plan summary:
- Ansible inventory scope and configuration result:
- Docker image version and healthy response:
- Detection timestamp, simulated impact and relevant signals:
- Triage evidence and timeline in UTC:
- Recovery approval and scoped action:
- Verified response and recovered readiness:
- Root cause, contributing condition and preventive action:
- Runbook and automation improvement:
- Cleanup proof and retained artifacts:
EOF
~~~

Fill in the record. Include one improvement that would have detected the failure earlier and one that would prevent recurrence. Keep the known-good check, failure evidence and recovered evidence linked to the timeline.

~~~bash
ansible capstone -i inventory.ini -b -m ansible.builtin.command \
  -a 'docker rm -f sre-m16-inventory'
ansible capstone -i inventory.ini -b -m ansible.builtin.file \
  -a 'path=/opt/sre-m16 state=absent'
ansible capstone -i inventory.ini -m ansible.builtin.command -a 'ss -ltn sport = :18086'
~~~

`docker rm -f` removes only the named lab container. The Ansible file task removes the named capstone directory after evidence is copied to the controller. Verify the port is no longer listening. On the cloud path return to Module 9’s **EC2 cleanup** section, review a one-instance destroy plan, apply it, and confirm termination. Keep the controller, shared network and Kubernetes resources outside this lab’s scope.

## Verification

The application fixture was exercised locally and both playbooks parsed as YAML. AWS provisioning, Docker deployment, Ansible task execution and optional Kubernetes inspection require the approved lab environment. Official links were opened on 19 December 2026.
