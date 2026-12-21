# Module 14 — Incident Management, RCA and Production Reliability

Run a service incident from detection through closure. Capture the evidence for a blameless postmortem and test the recovery of a small lab artifact. This guide uses a dedicated local fixture and needs no prior monitoring stack.

## Prepare the local lab

Use the existing Ubuntu 24.04 EC2 controller as your normal Ubuntu user. Python and curl are the only application dependencies. The service runs on loopback and needs no security group change.

~~~bash
sudo apt-get update
sudo apt-get install -y python3 curl
python3 --version
mkdir -p "$HOME/sre-labs/module14"/{state,evidence}
cd "$HOME/sre-labs/module14"
ss -ltn 'sport = :18084'
~~~

`mkdir -p` initializes every lab directory. `ss -ltn` lists listening TCP sockets with numeric ports. Confirm the chosen port has no existing listener before you start. Copy each file block including its final delimiter.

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

## 1. Prepare the baseline, ownership and severity rules

The incident lifecycle includes detection, triage, response, recovery and closure. Severity describes impact. Priority describes how urgently work must be scheduled. An incident commander coordinates the response, an operations lead investigates and applies approved recovery, and a communications lead owns updates. A scribe records the timeline. In a one-person exercise, record each action under the role that would own it.

| Lab severity | Use when | Escalation decision |
| --- | --- | --- |
| SEV1 | Broad critical business impact or severe data risk | Page the incident commander and service owners immediately. |
| SEV2 | Key inventory reads fail and a workaround may exist | Page the inventory on-call and coordinate next update. |
| SEV3 | Limited degradation with little customer impact | Create a tracked issue and agree on response time. |

Production teams define their own severity levels. A runbook handles a known problem and gives exact checks and recovery steps. A playbook coordinates response to a broader scenario. An SOP defines the standard way to do recurring work. [Managing Incidents](https://sre.google/workbook/incident-response/)

Run the fixture in one EC2 shell and keep that shell open. Capture a baseline before introducing a fault.

~~~bash
APP_PORT=18084 python3 -u app.py > evidence/app.jsonl 2>&1 &
APP_PID=$!
printf 'App PID: %s\n' "$APP_PID"
sleep 1
curl -fsS http://127.0.0.1:18084/items
curl -fsS http://127.0.0.1:18084/metrics > evidence/baseline.prom
printf '%s baseline: health and items verified\n' "$(date -u +%FT%TZ)" >> evidence/timeline.log
~~~

`APP_PORT=18084` sets the port for the process. `-u` writes logs immediately. `2>&1` merges stderr into stdout. `&` backgrounds the process and `$!` captures its PID. `sleep` gives the local service time to bind. `date -u +%FT%TZ` prints a UTC timestamp. The baseline returns items and creates a first scrape sample.

## 2. Detect, triage and communicate

Simulate a deployment that leaves the lab dependency marker in place. These commands only alter the named fixture directory.

~~~bash
cat > evidence/change.log <<'EOF'
Lab change CHG-014: a mock dependency drill placed state/outage.
Expected control: remove the marker before accepting the release.
The simulated release reported process startup but skipped /items verification.
EOF

touch state/outage
printf '%s detection: synthetic inventory request failed\n' "$(date -u +%FT%TZ)" >> evidence/timeline.log
for n in $(seq 1 5); do
  curl -sS -o /dev/null -w 'items=%{http_code}\n' http://127.0.0.1:18084/items
done
curl -sS -i http://127.0.0.1:18084/items | tee evidence/failed-request.txt
curl -fsS http://127.0.0.1:18084/metrics > evidence/incident.prom
~~~

`touch` creates the marker. `seq 1 5` supplies request count. `-w` prints status and `-i` includes headers. `tee` saves a copy while showing output. HTTP 503 indicates customer-path failure. Assign a provisional severity using evidence. In the exercise, classify the simulated inventory read failure as SEV2 and keep its scope explicit.

~~~bash
ss -ltn 'sport = :18084' | tee evidence/socket.txt
ps -p "$APP_PID" -o pid,stat,etime,cmd | tee evidence/process.txt
grep -E '^inventory_(requests_total|dependency_ready)' evidence/incident.prom
grep -F '"level": "ERROR"' evidence/app.jsonl | tail -n 6
grep -F 'CHG-014' evidence/change.log
~~~

`ps -p` selects one process; `-o` names its output fields. `grep -E` uses a pattern that matches two metric names. `grep -F` searches literal text. `tail -n 6` prints the last six lines. The process and listener are healthy, the 503 count rises, and the dependency gauge is zero. Link the response’s `X-Request-ID` to its dependency error by running `grep -F 'PASTE_REQUEST_ID' evidence/app.jsonl`. This distinction helps avoid restarting a healthy process during a dependency incident. Record the scope and which claims the current evidence supports.

~~~bash
cat > evidence/status-update.md <<'EOF'
# Inventory incident status
- Time (UTC):
- Severity and user impact:
- Confirmed scope:
- Evidence and action underway:
- Incident owner and next update time:
EOF
~~~

Fill in the fields. A good first update states the failing endpoint, known scope and next update time without speculating about root cause. In a real incident keep detailed diagnostics in the incident channel and send a shorter update to stakeholders.

## 3. Recover, verify and close

Confirm the marker is the cause, capture its state, and remove only it. Recovery requires the customer endpoint to work again.

~~~bash
ls -l -- state/outage | tee evidence/failure-marker.txt
rm -f -- state/outage
for n in $(seq 1 3); do
  curl -fsS http://127.0.0.1:18084/items || break
  printf '\n'
done
curl -fsS http://127.0.0.1:18084/healthz
curl -fsS http://127.0.0.1:18084/metrics > evidence/recovered.prom
printf '%s recovery verified by HTTP and readiness\n' "$(date -u +%FT%TZ)" >> evidence/timeline.log
~~~

`ls -l --` records the exact file shown without option ambiguity. `rm -f --` deletes only that marker. `|| break` stops the verification loop if the HTTP command fails. Confirm readiness is 1, three responses are successful and the cumulative error count stopped increasing. If checks still fail, keep the incident open and compare the current log against the original evidence. Close only once the scoped checks and stakeholder update are complete.

## 4. Reconstruct the timeline and write a blameless RCA

Five Whys asks why a failure escaped, using evidence at each step. A fishbone analysis groups potential contributing factors such as code, dependencies, change process, monitoring and people or handoffs. Start from the first timestamp and reconstruct detection, decision, repair and verification.

~~~bash
cat > evidence/postmortem.md <<'EOF'
# Inventory failure postmortem
- Summary and simulated scope:
- Impact and duration (UTC):
- Timeline and evidence paths:
- Trigger:
- Contributing conditions:
- Detection and response:
- What worked and what delayed recovery:
- Corrective action, owner and due date:
- Preventive action, owner and verification:
- Open questions:
EOF

cat evidence/timeline.log
~~~

Use this Five Whys chain as a hypothesis and mark any step you cannot verify: items returned 503 → the synthetic dependency reported unavailable → the marker remained in place → release validation checked only startup → the release checklist had no customer-path gate. The immediate corrective action removed the marker. A preventive action adds a readiness and customer-path check to release gates. A problem record tracks the recurring failure across incidents and records control owners, due dates and verification. Blameless writing focuses on how the safeguards allowed the outcome. [Postmortems](https://sre.google/workbook/postmortem-culture/) · [Canarying Releases](https://sre.google/workbook/canarying-releases/)

## 5. Practise restore and update the runbook

Backup recovery objectives are different from service objectives. **RPO** is the maximum acceptable data loss measured in time, and **RTO** is the target time to restore service. A backup is only useful if you can restore a valid copy. This lab backs up a synthetic incident artifact in one directory and restores it to a separate directory. Production disaster recovery needs an independent failure domain, access controls and restore drills.

~~~bash
mkdir -p backup restore-check
cp -- evidence/change.log backup/change.log
sha256sum backup/change.log | tee backup/change.sha256
sha256sum -c backup/change.sha256
cp -- backup/change.log restore-check/change.log
cmp -- evidence/change.log restore-check/change.log
~~~

`cp --` copies the named file and protects against option interpretation. `sha256sum` computes a checksum and `-c` validates the stored checksum. `cmp` verifies byte equality and is silent on success. Record time required to restore and which point in time the copy represents.

~~~bash
cat > evidence/runbook.md <<'EOF'
# Inventory returns 503
- Verify user impact using /items and capture the response request ID.
- Check process/listener, readiness and the error counter.
- Correlate request and dependency logs before choosing an action.
- In this fixture only, record and clear the lab's outage marker.
- Verify readiness and three correct item responses, then update the incident.
- Escalate if recovery fails or there is credible data impact.
EOF
~~~

## Cleanup

~~~bash
kill "$APP_PID"
wait "$APP_PID" 2>/dev/null || true
ss -ltn 'sport = :18084'
~~~

Run cleanup in the same shell that started the app. `kill` sends a normal termination request to the captured PID. `wait` reaps the background job and may return nonzero after a signal. Keep `evidence/` and the restore exercise records.

## Verification

The HTTP fixture, failure injection, request correlation, metrics and verification ran locally. The Ubuntu process commands and full incident exercise require the lab VM. Official links were opened on 19 December 2026.
