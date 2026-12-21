# Module 15 — Production Automation and Reliability Engineering Practices

Turn a recurring inventory health check into a read-only report, a scheduled job and an explicitly approved recovery. Run the Bash and Ansible paths against the same lab fixture. Use the existing Ubuntu 24.04 EC2 VM. No AWS API calls or extra inbound ports are required.

## Prepare the local lab

Use the existing Ubuntu 24.04 EC2 controller as your normal Ubuntu user. Python and curl are the only application dependencies. The service runs on loopback and needs no security group change.

~~~bash
sudo apt-get update
sudo apt-get install -y python3 curl
python3 --version
mkdir -p "$HOME/sre-labs/module15"/{state,evidence}
cd "$HOME/sre-labs/module15"
ss -ltn 'sport = :18085'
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

## 1. Identify what to automate

Measure frequency, effort and repeatability. A health or disk report and recent log scan tend to be good first candidates because they gather evidence without changing state. A recovery that touches multiple hosts or modifies data needs more guardrails. For this lab, the recovery action can only remove its local synthetic outage marker after a matching failure.

~~~bash
APP_PORT=18085 python3 -u app.py > evidence/app.jsonl 2>&1 &
APP_PID=$!
sleep 1
curl -fsS http://127.0.0.1:18085/items
~~~

`-u` keeps logs current, `2>&1` captures errors in the same log, and `$!` records the background process PID. The fixture binds to loopback. Keep this shell open so it can stop the process safely at cleanup.

## 2. Write and test a read-only health report

In production, use an exit code for the scheduler and structured fields for alerting or dashboards. Keep probes bounded and distinguish application failures from transport failures.

~~~bash
cat > health-report.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd -- "$(dirname -- "$0")"
url='http://127.0.0.1:18085'
status() {
    curl -sS --connect-timeout 2 --max-time 3 \
        -o /dev/null -w '%{http_code}' "$url/$1" || :
}
items=$(status items)
health=$(status healthz)
disk=$(df -P . | awk 'NR == 2 { sub(/%$/, "", $5); print $5 }')
errors=$(tail -n 50 evidence/app.jsonl |
    awk '/"level": "ERROR"/ { n++ } END { print n+0 }')
result=ok
if [[ "$items" != 200 || "$health" != 200 || "$disk" -ge 90 ]]; then
    result=unhealthy
fi
printf '{"ts":"%s","items":"%s","health":"%s","disk_pct":%s,"recent_error_events":%s,"result":"%s"}\n' \
    "$(date -u +%FT%TZ)" "$items" "$health" "$disk" "$errors" "$result" |
    tee -a evidence/health.jsonl
[[ "$result" == ok ]]
EOF

bash -n health-report.sh
bash health-report.sh
~~~

`set -euo pipefail` checks command exit status, unbound variables and pipeline failures. `dirname -- "$0"` anchors execution to the script location. `--connect-timeout` and `--max-time` bound network waiting. `df -P .` gives a stable format for the lab filesystem and `awk` extracts disk percentage. `tail -n 50` limits log inspection. `tee -a` appends while also printing. `bash -n` checks syntax. The final comparison returns exit status 0 for healthy and 1 for unhealthy. Curl status `000` indicates the probe could not complete.

## 3. Schedule the report and map the event path

A timer runs on a schedule. Event-driven automation starts when a monitoring alert or approved operator action arrives. In production an alert should include a service identifier and evidence link. Use a trusted route, idempotency and approval as appropriate. This lab schedules only the read-only report.

Run the next block if `systemctl --user status` can connect to the Ubuntu user service manager. If it cannot, use `bash health-report.sh` and the captured JSON for the rest of the exercise.

~~~bash
mkdir -p "$HOME/.config/systemd/user"
cat > "$HOME/.config/systemd/user/sre-m15-report.service" <<'EOF'
[Unit]
Description=Module 15 read-only inventory health report

[Service]
Type=oneshot
ExecStart=/bin/bash %h/sre-labs/module15/health-report.sh
EOF

cat > "$HOME/.config/systemd/user/sre-m15-report.timer" <<'EOF'
[Unit]
Description=Schedule the Module 15 health report

[Timer]
OnActiveSec=15s
OnUnitActiveSec=1min
AccuracySec=1s

[Install]
WantedBy=timers.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now sre-m15-report.timer
systemctl --user list-timers sre-m15-report.timer
~~~

`--user` targets the current user’s systemd manager. `daemon-reload` rereads unit files. `enable --now` enables and starts the timer, and `list-timers` shows the next run. `%h` expands to the user home. After about 15 seconds, inspect:

~~~bash
journalctl --user -u sre-m15-report.service -n 10 --no-pager
tail -n 3 evidence/health.jsonl
~~~

`journalctl --user -u` selects the user unit, `-n 10` keeps ten entries and `--no-pager` prints them directly. In production, send the JSON to your logging pipeline and alert on sustained failure or missing reports. A single sample should feed investigation before triggering a broad action.

## 4. Add narrowly scoped, approval-based recovery

This recovery runs only when the fixture marker exists and the API returns the simulated 503. With no argument it previews the action. `--apply` is the operator’s explicit approval. A production equivalent would capture an approver and change ID through an authenticated workflow.

~~~bash
cat > recover.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd -- "$(dirname -- "$0")"
if (( $# > 1 )) || [[ "${1:-}" != "" && "${1:-}" != "--apply" ]]; then
    printf 'Usage: bash recover.sh [--apply]\n' >&2
    exit 2
fi
audit() {
    printf '%s user=%s %s\n' "$(date -u +%FT%TZ)" "$(id -un)" "$1" |
        tee -a evidence/recovery.log
}
url='http://127.0.0.1:18085'
code=$(curl -sS --max-time 3 -o /dev/null -w '%{http_code}' "$url/items" || :)
if [[ ! -f state/outage || "$code" != 503 ]]; then
    audit "no action: marker/503 precondition not met"
    exit 0
fi
if [[ "${1:-}" != "--apply" ]]; then
    audit "preview: would clear the local outage marker"
    exit 0
fi
rm -- state/outage
audit "applied: removed the local outage marker"
if curl -fsS --max-time 3 "$url/items" |
    python3 -c 'import json,sys; assert "adapter" in json.load(sys.stdin)["items"]'; then
    audit "verified: inventory content restored"
else
    audit "verification failed: investigate and escalate"
    exit 1
fi
EOF

bash -n recover.sh
touch state/outage
if bash health-report.sh; then
  printf 'Unexpected result: expected the injected failure\n'
else
  printf 'Expected failure recorded in health.jsonl\n'
fi
bash recover.sh
test -f state/outage
bash recover.sh --apply
test ! -e state/outage
bash health-report.sh
bash recover.sh --apply
tail -n 5 evidence/recovery.log
~~~

`$#` counts arguments and `${1:-}` supplies an empty default. `id -un` prints the operator’s effective username. `test -f` checks a regular file, and `test ! -e` confirms it is absent. The preview leaves the marker intact. The first approved run clears it and verifies response content. The repeat is a no-op. A connection failure or unknown error leaves the fixture untouched. An audit log should be forwarded to a store with appropriate retention and access controls.

## 5. Repeat recovery through Ansible

Install Ansible Core if it is not already on this host. Use the local connection and your ordinary account because the marker belongs to this lab user.

~~~bash
sudo apt-get install -y pipx
pipx install 'ansible-core==2.20.*'
export PATH="$HOME/.local/bin:$PATH"
ansible --version

cat > inventory.ini <<'EOF'
[automation_lab]
localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3
EOF

cat > recovery.yml <<'EOF'
---
- name: Recover the designated local fixture
  hosts: automation_lab
  gather_facts: false
  vars:
    marker: "{{ playbook_dir }}/state/outage"
    items_url: http://127.0.0.1:18085/items
  tasks:
    - name: Inspect the lab marker
      ansible.builtin.stat:
        path: "{{ marker }}"
      register: lab_marker
    - name: Check the customer endpoint without changing it
      ansible.builtin.uri:
        url: "{{ items_url }}"
        status_code: [200, 503]
        timeout: 3
      register: before
      check_mode: false
    - name: Clear the named simulated failure
      ansible.builtin.file:
        path: "{{ marker }}"
        state: absent
      when: lab_marker.stat.isreg | default(false) and before.status == 503
    - name: Verify contents after approved changes
      ansible.builtin.uri:
        url: "{{ items_url }}"
        status_code: 200
        return_content: true
        timeout: 3
      register: after
      failed_when: after.status | default(0) != 200 or 'adapter' not in (after.content | default(''))
      when: not ansible_check_mode
EOF

touch state/outage
ansible-playbook -i inventory.ini --syntax-check recovery.yml
ansible-playbook -i inventory.ini --check --diff recovery.yml
test -f state/outage
ansible-playbook -i inventory.ini --limit automation_lab recovery.yml
ansible-playbook -i inventory.ini --limit automation_lab recovery.yml
~~~

`pipx` isolates the CLI environment. `-i` selects inventory, `--check` predicts changes, `--diff` reports changes and `--limit` restricts targets. `check_mode: false` runs a read-only probe even in preview. The first real run fixes the simulated condition. The second should show zero changes. [Ansible check mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html) · [Ansible URI module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/uri_module.html)

## 6. Rehearse the production workflow

Use the table as a review exercise. Treat the trigger and recovery as two distinct permissions. A self-service runbook should have bounded parameters, an approved inventory, a recorded approver and links to evidence.

| Stage | Evidence to review | Hand-off |
| --- | --- | --- |
| Terraform | Plan, intended AWS account and EC2 resources | Approved apply exposes the target address. |
| Ansible preview | Host list and check-mode diff | Reviewer approves the scoped apply. |
| Deploy | Tested image or package and change record | Stop promotion if smoke tests fail. |
| Verify or roll back | Correct status, response content and error threshold | Return to a reviewed known-good version if compatible. Database or infrastructure changes need their own recovery plan. |

**Try it.** Write a one-paragraph improvement plan. Pick one toil baseline such as minutes per report, one safety measure such as zero out-of-scope actions and one reliability measure such as time to verified recovery. Test failure, repeat runs and unknown input before exposing a runbook to operators. A release job can use the same health checks automatically; recovery should follow policy rather than run for every alert. [Automation at Google](https://sre.google/sre-book/automation-at-google/) · [Release Engineering](https://sre.google/sre-book/release-engineering/)

## Cleanup

If you scheduled the timer, run the first three commands. Stop the app only in the shell that started it. Keep the evidence files.

~~~bash
systemctl --user disable --now sre-m15-report.timer
rm -f -- "$HOME/.config/systemd/user/sre-m15-report.timer" "$HOME/.config/systemd/user/sre-m15-report.service"
systemctl --user daemon-reload
kill "$APP_PID"
wait "$APP_PID" 2>/dev/null || true
ss -ltn 'sport = :18085'
~~~

## Verification

The HTTP fixture was exercised locally and the Ansible YAML parsed. The Bash recovery, user systemd timer and Ansible runs require Ubuntu 24.04. Official links were opened on 19 December 2026.
