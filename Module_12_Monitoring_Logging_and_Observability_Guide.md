# Module 12 — Monitoring, Logging and Observability

Run a synthetic inventory API with Prometheus, Grafana and Loki. Correlate an alert, a metric and a request log during a simulated dependency failure.

## 1. Prepare the Ubuntu EC2 host

Use an x86-64 Ubuntu 24.04 EC2 VM with Bash and outbound registry/package access. Prefer a medium lab VM for the stack. Run as your regular Ubuntu user. Keep all application and monitoring ports bound to loopback.

~~~bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl openssl python3
sudo docker version
sudo docker compose version
mkdir -p "$HOME/sre-labs/module12"/{state,prometheus,loki,grafana/datasources}
cd "$HOME/sre-labs/module12"
~~~

If Docker is missing, install it on a **general-purpose lab VM** using the next block. Use your existing working Docker installation when available. On a Kubernetes node without Docker, use a separate VM so you do not replace the cluster runtime.

~~~bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
printf 'deb [arch=%s signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu noble stable\n' "$(dpkg --print-architecture)" |
  sudo tee /etc/apt/sources.list.d/sre-docker.list
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
~~~

`mkdir -p` creates missing parents and Bash expands the braces to sibling paths. `install -m 0755 -d` creates the keyring directory with that mode. `curl -fsSL` fails on HTTP errors, displays errors and follows redirects. `chmod a+r` allows apt to read the key. `signed-by` limits the key to this repository. `enable --now` starts Docker and enables it at boot. [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

## 2. Monitoring, observability and the three signals

Monitoring answers known questions such as whether error rates are above a threshold. Observability combines signals to investigate unfamiliar failures. Metrics show frequency and duration. Logs record events and context. Traces connect the steps of an individual request. A healthy EC2 host and a successful Prometheus scrape can coexist with user-visible API errors.

Create the API fixture. Copy each entire file-writing block through its closing marker. Quoting the marker keeps Bash from expanding characters in the file.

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

## 3. Configure the scrape, alerts and Grafana data sources

Prometheus pulls samples from endpoints. A metric and its unique labels form a time series. The app directly exposes metrics. For a dependency that does not expose metrics, use an exporter, such as node exporter for Linux. Keep metric labels bounded, for example route and status. A separate request ID for every metric sample would raise cardinality.

~~~bash
cat > prometheus/prometheus.yml <<'EOF'
global:
  scrape_interval: 5s
  evaluation_interval: 5s
rule_files:
  - /etc/prometheus/alerts.yml
scrape_configs:
  - job_name: inventory
    static_configs:
      - targets: ["app:18082"]
EOF

cat > prometheus/alerts.yml <<'EOF'
groups:
  - name: inventory
    rules:
      - alert: InventoryDependencyDown
        expr: inventory_dependency_ready{job="inventory"} == 0
        for: 15s
        labels:
          severity: warning
      - alert: InventoryScrapeUnavailable
        expr: up{job="inventory"} == 0
        for: 15s
        labels:
          severity: warning
EOF

cat > loki/loki.yml <<'EOF'
auth_enabled: false
server:
  http_listen_port: 3100
common:
  instance_addr: 127.0.0.1
  path_prefix: /tmp/loki
  storage:
    filesystem:
      chunks_directory: /tmp/loki/chunks
      rules_directory: /tmp/loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
analytics:
  reporting_enabled: false
EOF

cat > grafana/datasources/lab.yml <<'EOF'
apiVersion: 1
datasources:
  - name: Prometheus
    uid: lab-prom
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
  - name: Loki
    uid: lab-loki
    type: loki
    access: proxy
    url: http://loki:3100
EOF

cat > compose.yml <<'EOF'
services:
  app:
    image: python:3.12.12-slim-bookworm
    working_dir: /lab
    command: ["python", "-u", "app.py"]
    environment:
      APP_BIND: 0.0.0.0
      APP_PORT: "18082"
    volumes:
      - ./app.py:/lab/app.py:ro
      - ./state:/lab/state:ro
    ports:
      - "127.0.0.1:18082:18082"
  prometheus:
    image: prom/prometheus:v3.5.0
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./prometheus/alerts.yml:/etc/prometheus/alerts.yml:ro
    ports:
      - "127.0.0.1:19090:9090"
  loki:
    image: grafana/loki:3.7.0
    command: ["-config.file=/etc/loki/lab.yml"]
    volumes:
      - ./loki/loki.yml:/etc/loki/lab.yml:ro
    ports:
      - "127.0.0.1:13100:3100"
  grafana:
    image: grafana/grafana:12.3.0-ubuntu
    environment:
      GF_SECURITY_ADMIN_PASSWORD: "${GRAFANA_PASSWORD:?Create .env first}"
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - ./grafana/datasources:/etc/grafana/provisioning/datasources:ro
    ports:
      - "127.0.0.1:13000:3000"
EOF

umask 077
printf 'GRAFANA_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env
sudo docker compose -p sre-m12 config --quiet
sudo docker compose -p sre-m12 up -d
sudo docker compose -p sre-m12 ps
curl -fsS http://127.0.0.1:18082/healthz
curl -fsS http://127.0.0.1:19090/-/ready
curl -fsS http://127.0.0.1:13100/ready
~~~

`python -u` emits logs immediately. `:ro` makes mounts read-only inside a container. `umask 077` restricts new file permissions. `openssl rand -hex 16` generates a random Grafana password. `-p sre-m12` scopes Compose commands to this project. `config --quiet` validates Compose without printing credentials. `up -d` starts it in the background. Retry readiness checks after startup. If needed, use `sudo docker compose -p sre-m12 logs --tail 30 SERVICE`, replacing `SERVICE` with the Compose name. Grafana queries Prometheus and Loki. Prometheus does not push data into Grafana. [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) · [Grafana on Docker](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/) · [Loki on Docker](https://grafana.com/docs/loki/latest/setup/install/docker/)

## 4. Compare host, application and service monitoring

~~~bash
uptime
free -h
df -h /
ip -s link
ss -ltn
curl -fsS http://127.0.0.1:18082/items
curl -fsS http://127.0.0.1:19090/api/v1/targets | python3 -m json.tool
sudo journalctl -u docker -n 20 --no-pager
~~~

`uptime` reports load averages, `free -h` memory, `df -h /` root filesystem space, and `ip -s link` interface counters. `ss -ltn` lists listening TCP sockets. `json.tool` formats JSON. `journalctl -u docker -n 20` reads recent Docker service logs. Verify the `inventory` scrape target is up and the API gives a valid result. A production dashboard would typically collect CPU, memory, disk and network statistics through node exporter and compare them against the signals from the application. [Node exporter](https://prometheus.io/docs/guides/node-exporter/)

## 5. PromQL, Grafana panels and alert routing

On your laptop, open a browser SSH tunnel. Replace the key and address with your normal lab values.

~~~bash
ssh -i PATH_TO_KEY.pem -N -L 13000:127.0.0.1:13000 -L 19090:127.0.0.1:19090 ubuntu@EC2_ADDRESS
~~~

`-i` selects a key. `-N` requests no remote shell. `-L LOCAL:HOST:PORT` forwards a laptop port to a destination reached from EC2. Leave the tunnel open. Open `http://127.0.0.1:19090/targets` and `http://127.0.0.1:13000`. Sign in to Grafana as `admin` using the password in `.env` on the EC2 VM. Keep it private.

In the EC2 terminal generate traffic and wait for at least two scrapes.

~~~bash
for n in $(seq 1 15); do
  curl -fsS -o /dev/null http://127.0.0.1:18082/items
  sleep 1
done
~~~

`seq` supplies the loop count. `-o /dev/null` discards response bodies. In Grafana open **Explore → Prometheus** and test these queries. To save them, use **Dashboards → New → New dashboard → Add visualization**. Select the Prometheus data source and paste each query in Code mode.

| Panel | PromQL | Expected meaning |
| --- | --- | --- |
| Scrape health | `up{job="inventory"}` | 1 means scrape succeeds. |
| Request rate | `sum(rate(inventory_requests_total[1m]))` | Requests per second. |
| Error percentage | `100 * sum(rate(inventory_requests_total{status=~"5.."}[1m])) / clamp_min(sum(rate(inventory_requests_total[1m])), 0.000001)` | Percentage of recent server errors. Zero traffic needs separate interpretation. |
| Estimated p95 | `histogram_quantile(0.95, sum by (le) (rate(inventory_request_duration_seconds_bucket[1m])))` | Approximate 95th percentile in seconds. |
| Dependency ready | `inventory_dependency_ready{job="inventory"}` | 1 means the dependency is ready. |

`rate` computes a per-second counter rate. `sum by (le)` preserves histogram bucket boundaries. For a dashboard variable go to dashboard settings → **Variables → Add variable**. Name it `job`, select **Query**, the Prometheus data source, **Label values**, label `job` and metric `up`. Modify the scrape panel to use `job="$job"` and select `inventory`.

In Prometheus open **Alerts** and inspect both rules. `for: 15s` prevents a brief blip from immediately firing. Prometheus can send firing alerts to Alertmanager, which groups, deduplicates and routes them. Grafana-managed rules use notification policies and contact points. This lab exercises alert state in Prometheus. In production, page for sustained customer impact and send lower-urgency warnings to the support queue. [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/) · [Alert rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) · [Grafana variables](https://grafana.com/docs/grafana/latest/dashboards/variables/) · [Notification policies](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/notification-policies/)

## 6. End-to-end demo — correlate a dependency incident

~~~bash
touch state/outage
for n in $(seq 1 24); do
  curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18082/items
  sleep 1
done
curl -sS -i http://127.0.0.1:18082/items
sudo docker compose -p sre-m12 logs --no-color --no-log-prefix --tail 30 app > sample.jsonl
grep '"level": "ERROR"' sample.jsonl | tail -n 4
~~~

`touch` creates the scoped marker. `-w` prints HTTP status. `-i` includes response headers and the request ID. `logs --no-log-prefix` keeps JSON lines without service prefixes. `grep` filters error entries, and `tail -n 4` shows the last four. Search for an individual request using `grep -F 'PASTE_REQUEST_ID' sample.jsonl`. The API returns 503 while the Prometheus scrape stays up. The dependency gauge falls, latency rises, and the dependency alert becomes firing. Correlate the two span events by matching their trace IDs.

### Search the same logs centrally in Grafana

Push a bounded synthetic batch through Loki’s HTTP API. A production collector would stream logs continuously, redact sensitive fields and assign a few stable labels.

~~~bash
python3 - <<'PY' > loki-batch.json
import json
from datetime import datetime
from pathlib import Path

values = []
for line in Path("sample.jsonl").read_text().splitlines():
    try:
        row = json.loads(line)
        stamp = datetime.fromisoformat(row["ts"])
        values.append([str(int(stamp.timestamp() * 1_000_000_000)), line])
    except (ValueError, KeyError):
        continue
assert values, "Generate and capture app logs first"
values.sort(key=lambda row: int(row[0]))
print(json.dumps({"streams": [{"stream": {"app": "inventory", "lab": "module12"},
                               "values": values}]}))
PY
curl -fsS -o /dev/null -w '%{http_code}\n' \
  -H 'Content-Type: application/json' --data-binary @loki-batch.json \
  http://127.0.0.1:13100/loki/api/v1/push
~~~

`python3 -` reads the program from stdin. `-H` sets the content type. `--data-binary @FILE` submits the exact file via POST. Expect 204. In **Grafana → Explore → Loki**, select the last 15 minutes and try each LogQL query.

~~~text
{app="inventory",lab="module12"} | json | level="ERROR"
{app="inventory",lab="module12"} | json | request_id="PASTE_REQUEST_ID"
~~~

The first selects failures, and the second isolates a request. Store only fields required for diagnosis and keep private data out of logs. [Loki HTTP API](https://grafana.com/docs/loki/latest/reference/loki-http-api/) · [LogQL](https://grafana.com/docs/loki/latest/query/log_queries/)

### Recover and verify

~~~bash
rm -f -- state/outage
curl -fsS http://127.0.0.1:18082/healthz
curl -fsS http://127.0.0.1:18082/items
~~~

`rm -f --` deletes the named marker. Both endpoints should return HTTP 200 and the alert should clear after evaluation. Allow old errors to age out of the graph’s query window. Save the alert state, error rate and one correlated log entry as evidence.

## Cleanup

~~~bash
cd "$HOME/sre-labs/module12"
sudo docker compose -p sre-m12 down --volumes
rm -f -- .env loki-batch.json state/outage
~~~

`down --volumes` removes the lab containers, network and Compose volumes. Keep sanitized evidence. Stop the laptop tunnel with **Ctrl+C**.

## Verification

Compose and the embedded YAML parsed successfully. The Python API returned a healthy response, generated a 503 and correlated log entries during the injected failure, then recovered. The live container stack and Grafana query steps require the Ubuntu lab host. Official links were opened on 19 December 2026.
