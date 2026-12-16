# Module 6 - Docker and Container Operations

**Platform:** Ubuntu Server 24.04 LTS x86-64 on EC2, Docker Engine and the Docker Compose v2 plugin.  
**Outcome:** Build and run an inventory API, connect a second container, persist data, and recover from a failed container replacement.

## Prepare the EC2 host

Run the Bash blocks in an SSH session as your normal Ubuntu user. Use `sudo` for Docker and package installation. This guide starts with a fresh application directory and does not require the Module 3 Oracle database or the Module 5 pipeline. Use an approved medium lab VM with outbound HTTPS to Ubuntu repositories, Docker's APT repository and Docker Hub. Keep ports `18086` and `18087` closed in EC2 Security Group inbound rules. The commands publish only to loopback and run host checks through SSH.

```bash
. /etc/os-release
printf '%s\n' "$PRETTY_NAME"
uname -m
free -h
df -h /
command -v docker
```

**Command notes**

- `. /etc/os-release` loads OS variables, `printf '%s\n'` prints the distro label, and `uname -m` reports the architecture. `free -h` and `df -h /` check RAM and disk in human-readable units. `command -v docker` shows whether the shell resolves Docker. Use the checks before choosing packages or creating containers.

If you installed Docker's official Engine in Module 3 and its APT source is still configured, use this block to add the plugins and host curl if needed. Skip the fresh Engine install that follows.

```bash
sudo apt-get update
sudo apt-get install -y curl docker-buildx-plugin docker-compose-plugin
```

**Command notes**

- Refresh the package indexes and install curl and the matching Buildx and Compose plugins from the configured repositories. APT keeps compatible installed versions when they are already current.

If Docker is absent on a fresh host, install it from Docker's signed Noble APT repo. Keep an existing Engine in place if it already runs other labs, and use its matching package source for plugins.

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<'APT'
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Architectures: amd64
Signed-By: /etc/apt/keyrings/docker.asc
APT
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Command notes**

- `apt-get update` refreshes package metadata. `apt-get install -y` installs packages and answers yes to prompts. `install -m 0755 -d` creates the key directory with an explicit mode.
- `curl -fsSL` fails on HTTP errors (`-f`), hides progress (`-s`), displays transfer errors (`-S`), and follows redirects (`-L`). `-o` writes the signing key to the given path. `chmod a+r` lets APT read the public key. The quoted here-document and `sudo tee` write the source file as root. `Signed-By` ties package verification to the specified key.
- The final package list includes the Engine, CLI, container runtime, Buildx for image builds, and Compose for multi-container applications. The stable source picks currently available Noble builds.

```bash
sudo systemctl enable --now docker
sudo docker version
sudo docker buildx version
sudo docker compose version
LAB="$HOME/sre-module6"
mkdir -p "$LAB"/{inventory,evidence}
cd "$LAB/inventory"
```

**Command notes**

- `enable --now` starts the service immediately and enables boot-time startup. `docker version` reports client and daemon versions. `buildx version` and `compose version` confirm the plugins are available. `mkdir -p` creates the workspace directories and tolerates existing ones. If you reconnect, reassign `LAB="$HOME/sre-module6"` and enter `$LAB/inventory`.

[Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) · [Docker Engine architecture](https://docs.docker.com/get-started/docker-overview/)

## 1. Containerisation and architecture

Images package application code and dependencies. Containers are processes running from images. The Docker CLI talks to the Engine daemon. On Linux, Docker uses a runtime such as containerd and runc to start the container process. Linux namespaces isolate views of resources such as process IDs, networking and filesystems. Cgroups track and limit resource use. These layers help identify whether the failure is in the daemon, runtime, image or application.

```bash
sudo docker info --format 'Runtime={{.DefaultRuntime}} Cgroups={{.CgroupDriver}}/{{.CgroupVersion}}'
```

**Command notes**

- `docker info` queries the daemon. `--format` selects named fields with a Go template. Run this during host comparison or runtime troubleshooting.

## 2. Containers versus virtual machines

The EC2 VM has a guest Linux kernel. Linux containers inside that VM share the guest kernel and have isolated views of selected resources. A separate VM can run a different kernel. Use a container when you need consistent application dependencies and fast replacement. Use a VM boundary where the workload needs its own OS kernel or instance-level isolation.

```bash
uname -r
sudo docker run --rm python:3.12.16-slim-bookworm uname -r
```

**Command notes**

- `uname -r` displays the running kernel release. `docker run --rm` starts a temporary container and removes it on exit. Supplying `uname -r` after the image replaces its default command. Expect the same kernel version on the EC2 host and in its container on Linux.

## 3. Engine, images, containers and registries

A registry stores images. A tag names a version and can be moved by whoever manages it. A digest identifies image content. Docker creates a container with a writable layer above the image. Use image and container inventory to identify which build actually ran.

```bash
sudo docker pull python:3.12.16-slim-bookworm
sudo docker image ls python
sudo docker image inspect --format '{{index .RepoDigests 0}}' python:3.12.16-slim-bookworm \
  | tee "$LAB/evidence/base-image.txt"
sudo docker ps -a
```

**Command notes**

- `pull` retrieves a tag from the registry, which is Docker Hub for this unqualified image. `image ls python` limits the list to the Python repository. `image inspect --format` prints the first repository digest and `tee` saves it. `ps -a` includes stopped containers. Use the digest to correlate what was pulled with the running workload.

[Python official image tags](https://hub.docker.com/_/python/tags?name=bookworm)

## 4. Dockerfile and image build

Create an API using only Python's standard library. It reports readiness on `/healthz`, reads a counter on `/count`, and increments it with `POST /increment`. Run from `$LAB/inventory`.

```bash
cat > app.py <<'PY'
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path
import json
import os

COUNTER = Path("/data/count.txt")
APP_LABEL = os.getenv("APP_LABEL", "inventory")
APP_MODE = os.getenv("APP_MODE", "ready")


class InventoryHandler(BaseHTTPRequestHandler):
    def reply(self, status, payload):
        body = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def read_count(self):
        return int(COUNTER.read_text(encoding="utf-8"))

    def do_GET(self):
        if self.path == "/healthz":
            if APP_MODE != "ready":
                self.log_error("readiness rejected APP_MODE=%s", APP_MODE)
                self.reply(503, {"status": "not_ready"})
                return
            self.reply(200, {"status": "ready", "label": APP_LABEL})
            return
        if self.path == "/count":
            self.reply(200, {"count": self.read_count()})
            return
        self.reply(404, {"error": "not_found"})

    def do_POST(self):
        if self.path != "/increment":
            self.reply(404, {"error": "not_found"})
            return
        count = self.read_count() + 1
        temp = COUNTER.with_name("count.new")
        temp.write_text(f"{count}\n", encoding="utf-8")
        temp.replace(COUNTER)
        self.reply(200, {"count": count})


if __name__ == "__main__":
    print(f"label={APP_LABEL} mode={APP_MODE} listening on :8080", flush=True)
    with HTTPServer(("0.0.0.0", 8080), InventoryHandler) as server:
        server.serve_forever()
PY

cat > Dockerfile <<'DOCKER'
FROM python:3.12.16-slim-bookworm
WORKDIR /app
RUN mkdir -p /data && printf '0\n' > /data/count.txt \
    && chown -R 10001:10001 /data
COPY app.py .
USER 10001:10001
EXPOSE 8080
HEALTHCHECK --interval=5s --timeout=3s --start-period=3s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2).close()"]
CMD ["python", "-u", "app.py"]
DOCKER

cat > .dockerignore <<'IGNORE'
.git/
.env
*.pem
*.key
__pycache__/
IGNORE

sudo docker build -t sre-m6-inventory:1.0 .
```

**Command notes**

- `cat ... <<'MARKER'` writes literal files. The lab API binds `0.0.0.0` **inside** its container so other containers can reach it. It uses a single request handler at a time and stores the counter in `/data`. The temporary file and replace operation keep completed writes intact during a process interruption.
- `FROM` pins the base image tag and `WORKDIR` selects the current directory. `RUN` creates a seeded and writable data directory. `chown -R` sets the directory and file owner recursively. `COPY` puts the script in the image and `USER` runs subsequent commands and the container as a numeric, unprivileged identity. `EXPOSE` documents the container port.
- `HEALTHCHECK` probes the endpoint every five seconds, allows three seconds per Docker check, waits through a startup grace period and marks the container unhealthy after three consecutive failures. The probe's request timeout is two seconds. An unhealthy status is evidence for diagnosis. The main `CMD` runs Python with unbuffered logs (`-u`).
- `.dockerignore` keeps common local-only paths out of the build context. `docker build -t NAME:TAG .` selects the current directory as context and tags the result. Use a small context and a version tag for reproducible builds.

[Dockerfile reference](https://docs.docker.com/reference/dockerfile/)

## 5. Run, inspect and manage containers

```bash
sudo docker run -d --init --name sre-m6-api sre-m6-inventory:1.0
sudo docker ps --filter name=sre-m6-api
sudo docker inspect --format '{{.State.Status}}/{{.State.Health.Status}}' sre-m6-api
sudo docker logs --tail 10 sre-m6-api
sudo docker exec sre-m6-api id
```

**Command notes**

- `docker run -d` starts a detached container, `--init` inserts a small init process to forward signals and reap children, and `--name` provides a stable identifier. No host port is published yet.
- `ps --filter` narrows the listing. `inspect --format` shows container and health state. `logs --tail 10` limits the output and `exec ... id` verifies the application runs under UID `10001`. Use these before replacing a service.

Initial health may display `starting`. Repeat `inspect` after the next health checks and expect `running/healthy`.

## 6. Container networking and port mapping

The same user-defined bridge gives containers DNS resolution by name. Host port publishing is a separate rule. Recreate the test container with a dedicated network and publish only on EC2 loopback.

```bash
sudo docker stop sre-m6-api
sudo docker rm sre-m6-api
sudo docker network create sre-m6-net
sudo docker run -d --init --name sre-m6-api --network sre-m6-net \
  --publish 127.0.0.1:18086:8080 sre-m6-inventory:1.0
sudo docker port sre-m6-api 8080/tcp
curl -fsS --max-time 3 http://127.0.0.1:18086/healthz
sudo docker run --rm --network sre-m6-net sre-m6-inventory:1.0 \
  python -c "from urllib.request import urlopen; print(urlopen('http://sre-m6-api:8080/healthz', timeout=3).read().decode())"
```

**Command notes**

- `stop` shuts down the named container and `rm` removes it. `network create` provisions a user-defined bridge, and `--network` attaches containers to it.
- `--publish HOST_IP:HOST_PORT:CONTAINER_PORT` maps `127.0.0.1:18086` to container TCP `8080`. `docker port` reports that mapping. `curl -fsS` fails on HTTP errors, hides progress and displays transfer errors. `--max-time 3` bounds the request. If the process has just started, retry the curl command once it is healthy.
- The second `run --rm` launches a temporary client on the bridge. `python -c` executes inline code, which tests the server's container name and port. Use the first probe to check host mapping and the second to check container DNS and service reachability.

[Docker bridge networks](https://docs.docker.com/engine/network/drivers/bridge/) · [Port publishing](https://docs.docker.com/engine/network/port-publishing/)

## 7. Volumes and persistent data

A named volume has its own lifecycle. Reattach the same volume to a replacement container and verify the counter survives. Start after Lab 6. Use a disposable volume name for first-run expectations.

```bash
sudo docker stop sre-m6-api
sudo docker rm sre-m6-api
sudo docker volume create sre-m6-data
sudo docker run -d --init --name sre-m6-api --network sre-m6-net \
  --publish 127.0.0.1:18086:8080 \
  --mount type=volume,source=sre-m6-data,target=/data sre-m6-inventory:1.0
```

**Command notes**

- `docker volume create` provisions named storage. `--mount type=volume` selects volume storage, `source` names the volume and `target` mounts it at `/data`. With a fresh empty volume, Docker copies the image's existing `/data` contents into it, including the seeded counter. Use persistent storage for data that must outlive one container.

Once healthy, run the increment and recreate the container.

```bash
curl -fsS --max-time 3 -X POST http://127.0.0.1:18086/increment
sudo docker stop sre-m6-api
sudo docker rm sre-m6-api
sudo docker run -d --init --name sre-m6-api --network sre-m6-net \
  --publish 127.0.0.1:18086:8080 \
  --mount type=volume,source=sre-m6-data,target=/data sre-m6-inventory:1.0
```

**Command notes**

- `-X POST` selects the HTTP method that increments the counter. The stop, remove and run sequence replaces the container while preserving the same volume. Once it is healthy, use `curl -fsS --max-time 3 http://127.0.0.1:18086/count` and expect the same count returned by the POST. A fresh volume starts at `0`, so the initial POST returns `1`.

[Docker volumes](https://docs.docker.com/engine/storage/volumes/)

## 8. Environment variables and container configuration

Set a non-secret display label without rebuilding the image. Environment values passed at container creation take effect in the replacement process. Keep the same standalone data volume from Lab 7.

```bash
sudo docker stop sre-m6-api
sudo docker rm sre-m6-api
sudo docker run -d --init --name sre-m6-api --network sre-m6-net \
  --publish 127.0.0.1:18086:8080 \
  --mount type=volume,source=sre-m6-data,target=/data \
  --env APP_LABEL=inventory-staging sre-m6-inventory:1.0
sudo docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' sre-m6-api \
  | sed -n '/^APP_LABEL=/p'
```

**Command notes**

- `--env NAME=VALUE` supplies one value at process startup. `inspect --format` loops through configured environment entries and prints each. `sed -n '/^APP_LABEL=/p'` prints only the intended lab setting. Use this for non-secret settings in a disposable workload. Container metadata can expose environment values to operators with daemon access.

Once healthy, request `/healthz` and verify the new label. The counter should still match Lab 7.

## 9. Docker Compose

Compose records image, network, environment and volume settings as one project. Use a separate project with its own named volume and port `18087`. The API is long-running and a short-lived `probe` container waits for API health before making its request.

```bash
cat > compose.yaml <<'YAML'
services:
  api:
    image: sre-m6-inventory:1.0
    init: true
    environment:
      APP_LABEL: inventory-compose
      APP_MODE: ${INVENTORY_MODE:-ready}
    ports:
      - "127.0.0.1:18087:8080"
    volumes:
      - inventory-data:/data
  probe:
    image: sre-m6-inventory:1.0
    depends_on:
      api:
        condition: service_healthy
    command:
      - python
      - -c
      - "from urllib.request import urlopen; print(urlopen('http://api:8080/healthz', timeout=3).read().decode())"
volumes:
  inventory-data:
YAML

sudo docker compose -p sre-m6 config
sudo docker compose -p sre-m6 up -d --wait api
sudo docker compose -p sre-m6 ps
sudo docker compose -p sre-m6 run --rm --no-deps probe
```

**Command notes**

- `compose config` renders the final configuration and catches YAML or substitution errors. `-p sre-m6` gives resources a project name. `${INVENTORY_MODE:-ready}` uses the shell environment, or `ready` when it is unset or empty. `depends_on` declares the readiness relationship for normal service startup.
- `up -d --wait api` starts just the API in the background and waits for its health check. `ps` lists project services. `run --rm --no-deps probe` runs a disposable client after the explicit health wait; `--no-deps` avoids starting the already checked API anew. The client reaches `api` by DNS inside the project network. Use Compose for repeatable local integration environments.

[Compose application model](https://docs.docker.com/compose/intro/compose-application-model/)

## 10. Logs, resource usage and troubleshooting

Capture state, recent logs and one resource sample for the Compose API. Run from `$LAB/inventory` after Lab 9.

```bash
sudo docker compose -p sre-m6 ps
sudo docker compose -p sre-m6 logs --tail 25 api
API_ID=$(sudo docker compose -p sre-m6 ps -q api)
sudo docker stats --no-stream "$API_ID"
sudo docker inspect --format 'state={{.State.Status}} health={{.State.Health.Status}} oom={{.State.OOMKilled}}' "$API_ID"
```

**Command notes**

- `compose logs --tail 25 api` selects the service and limits recent log output. `ps -q` returns only its container ID. `stats --no-stream` gives a single resource snapshot. `inspect --format` reports whether the container is running, its health state and whether Docker recorded an out-of-memory kill. Use these signals together with an HTTP check. An OOM kill and a readiness failure require different recovery actions.

## 11. Image tagging, versions and security basics

```bash
sudo docker image tag sre-m6-inventory:1.0 sre-m6-inventory:checked
sudo docker image inspect --format 'id={{.Id}} user={{.Config.User}}' \
  sre-m6-inventory:1.0 sre-m6-inventory:checked
```

**Command notes**

- `image tag SOURCE TARGET` adds a name for the same image. `image inspect --format` shows the image ID and configured runtime user. Expect matching IDs and `10001:10001`. Use image content digests for repeatable deployment identity, and prefer reviewed fixed-version bases, minimal contents and unprivileged runtime users.

The extra `checked` tag is local. For production delivery, use your approved registry and scan the build and its dependencies before promotion. The `docker` group provides root-equivalent control of a standard Docker daemon. This guide uses explicit `sudo` to keep the access path visible. [Docker Linux post-installation permissions](https://docs.docker.com/engine/install/linux-postinstall/)

## End-to-end demo - unhealthy container replacement

This demo continues from the healthy Compose API in Lab 9. The API is still running when a bad runtime setting makes its health endpoint return HTTP 503. Diagnose the issue and restore service without deleting the named data volume.

### A. Establish a baseline and inject a bad configuration

```bash
curl -fsS --max-time 3 -X POST http://127.0.0.1:18087/increment \
  | tee "$LAB/evidence/compose-count-before.json"
sudo env INVENTORY_MODE=broken docker compose -p sre-m6 up -d --force-recreate api
curl -si --max-time 3 http://127.0.0.1:18087/healthz
```

**Command notes**

- The POST increments the Compose counter, and `tee` saves the expected retained value. `sudo env INVENTORY_MODE=broken ...` supplies the replacement setting to Compose even when `sudo` clears inherited variables. `--force-recreate` replaces the API container with the current settings.
- `curl -si` suppresses progress and includes HTTP response headers. `--max-time 3` bounds the check. The response should eventually show HTTP `503`. If startup races the request, repeat it after a short pause.

### B. Gather evidence and recover

After the failing endpoint has been observed, allow the health check retries to elapse and inspect state and logs.

```bash
API_ID=$(sudo docker compose -p sre-m6 ps -q api)
sudo docker inspect --format '{{.State.Status}}/{{.State.Health.Status}}' "$API_ID"
sudo docker compose -p sre-m6 logs --tail 20 api \
  | tee "$LAB/evidence/compose-incident.log"

sudo env INVENTORY_MODE=ready docker compose -p sre-m6 up -d --wait --force-recreate api
curl -fsS --max-time 3 http://127.0.0.1:18087/healthz
curl -fsS --max-time 3 http://127.0.0.1:18087/count \
  | tee "$LAB/evidence/compose-count-after.json"
cmp "$LAB/evidence/compose-count-before.json" "$LAB/evidence/compose-count-after.json"
```

**Command notes**

- `ps -q` discovers the new container ID. `inspect` should show `running/unhealthy` after enough failures. `logs --tail 20` and `tee` capture the readiness rejection. This distinguishes a bad runtime setting from a stopped process or wrong published port.
- `INVENTORY_MODE=ready` restores the known-good runtime setting. Compose recreates the container and `--wait` holds until it becomes healthy. The two curl calls confirm readiness and data. `cmp` exits silently with code `0` when both count responses have identical bytes. Use a health check and a persistent-data check to verify both sides of the recovery.

## Cleanup

```bash
sudo docker compose -p sre-m6 down
sudo docker stop sre-m6-api
sudo docker rm sre-m6-api
sudo docker network rm sre-m6-net
sudo docker volume ls --filter name=sre-m6
```

**Command notes**

- `compose down` removes this project's containers and network while retaining its named volume under the default behavior. `stop`, `rm` and `network rm` remove only the named standalone lab resources. `volume ls --filter` shows volume candidates. Do not remove a volume unless you have decided to erase its data.
- For a deliberate reset, `docker volume rm sre-m6-data` removes the standalone data, and `docker compose -p sre-m6 down --volumes` removes the Compose lab data. Use these only for disposable lab state.

Keep `$LAB/evidence` and the project files for review.
