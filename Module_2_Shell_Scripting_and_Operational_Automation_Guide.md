# Module 2 - Shell Scripting and Operational Automation

**Platform:** Ubuntu Server 24.04 LTS x86-64 on EC2 `t2.medium`, Bash 5.2, and systemd.  
**Outcome:** Build and schedule an operational check that records failures and verifies recovery.

## Prepare the environment

Use an Ubuntu 24.04 EC2 instance with SSH access, `sudo`, and access to Ubuntu's package repositories. Run these blocks in Bash as the regular Ubuntu login user. Earlier modules are optional. The sample service and input files are created below.

```bash
cat /etc/os-release
bash --version | head -n 1
sudo apt-get update
sudo apt-get install -y bash coreutils procps findutils mawk grep curl cron python3 iproute2 hostname
sudo systemctl enable --now cron
LAB="$HOME/sre-module2"
umask 077
mkdir -p "$LAB"/{bin,fixtures,reports,history,backups,retention}
dpkg-query -W -f='${binary:Package}\t${Version}\n' \
  bash coreutils procps findutils mawk grep curl cron python3 iproute2 hostname \
  > "$LAB/reports/package-versions.tsv"
```

APT installs the available Noble packages and the report records exact versions. Python 3.12 is used only to serve a local fixture in the demo. If you reconnect, set `LAB="$HOME/sre-module2"` again. Each shell block includes the whole command or file to copy. Run the demo after the exercises because it combines their scripts.

[GNU Bash manual](https://www.gnu.org/software/bash/manual/html_node/index.html)

## Topics and mini exercises

### 1. Bash scripting fundamentals and script execution

Bash executes commands and gives you variables, tests, loops and functions. The shebang selects an interpreter for direct execution. In production, use a script to make a repeated diagnostic deterministic and reviewable.

```bash
cat > "$LAB/bin/hello-ops" <<'BASH'
#!/bin/bash
printf 'Checking host %s\n' "$(hostname)"
BASH
bash -n "$LAB/bin/hello-ops"
bash "$LAB/bin/hello-ops"
chmod 700 "$LAB/bin/hello-ops"
"$LAB/bin/hello-ops"
```

`bash -n` checks syntax without executing the script. Invoking `bash file` supplies the interpreter explicitly. The last command uses the shebang and requires execute permission. Both invocations should print the hostname. [Bash shell scripts](https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html)

### 2. Variables, command-line arguments and environment variables

Shell variables belong to the current shell. Exported variables and `NAME=value command` assignments can be visible to a child process. Positional parameters let an operator select a target without changing the script. In production, pass the health URL as an argument and use an environment value for a default site label.

```bash
cat > "$LAB/bin/check-inputs" <<'BASH'
#!/bin/bash
printf 'target=%s site=%s arguments=%s\n' "${1:-localhost}" "${SITE:-training}" "$#"
BASH
bash "$LAB/bin/check-inputs"
SITE=use1 bash "$LAB/bin/check-inputs" 'inventory api'
```

`$1` is the first argument, `$#` is the count, and `:-` supplies a default for an unset or empty value. The second command prints `target=inventory api site=use1 arguments=1` because the quotes preserve the space. [Bash shell parameters](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameters.html)

### 3. Conditional statements, loops and functions

A condition directs the next action. A loop handles a list of similar resources. A function groups a small operation you can call repeatedly. For example, validate every path in a maintenance checklist before copying artifacts.

```bash
printf 'sample\n' > "$LAB/fixtures/ready.txt"
check_file() {
  if [[ -f $1 && -r $1 ]]; then
    printf 'readable %s\n' "$1"
  else
    printf 'missing or unreadable %s\n' "$1"
  fi
}
for file in "$LAB/fixtures/ready.txt" "$LAB/fixtures/missing.txt"; do
  check_file "$file"
done
```

Expect one readable path and one missing path. The function prints a result for each file. [Bash conditional constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html)

### 4. Exit codes, return values and command chaining

Processes return `0` for success and a nonzero status for other outcomes. Define your script's statuses so callers can distinguish a warning from a bad invocation. In production, a deployment gate can proceed on `0` and stop on a failed check.

```bash
false
printf 'last command status=%s\n' "$?"
test -s "$LAB/fixtures/ready.txt" && printf 'continue\n'
test -s "$LAB/fixtures/missing.txt" || printf 'missing input\n'
bash -o pipefail -c 'false | true'
printf 'pipeline status=%s\n' "$?"
```

Read `$?` immediately. `&&` runs the next command on success and `||` on failure. With `pipefail`, the pipeline reports the last nonzero stage, so the final status here is `1`. `return` ends a function and `exit` ends the script. [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html)

### 5. Input validation and error handling

Check inputs before acting and send diagnostics to standard error. For a production quota check, rejecting malformed thresholds protects against misleading alerts.

```bash
cat > "$LAB/bin/validate-percent" <<'BASH'
#!/bin/bash
value=${1:-}
if ! [[ $value =~ ^(0|[1-9][0-9]?|100)$ ]]; then
  printf 'Expected an integer from 0 to 100\n' >&2
  exit 2
fi
printf 'threshold=%s\n' "$value"
BASH
bash "$LAB/bin/validate-percent" 85
bash "$LAB/bin/validate-percent" -1
printf 'invalid-input status=%s\n' "$?"
```

The invalid value returns `2`. Handle expected nonzero results explicitly when the script must keep going. [Bash conditional expressions](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html)

### 6. Files, directories and text output

Use quoted paths, establish an input format, and give reports a stable output location. In production, first categorize responses to identify which failure is rising.

```bash
cat > "$LAB/fixtures/http.log" <<'LOG'
2026-01-01T09:00:00Z GET /healthz 200
2026-01-01T09:00:01Z GET /items 404
2026-01-01T09:00:02Z GET /items 503
2026-01-01T09:00:03Z GET /items 404
LOG
awk '$4 ~ /^[45][0-9][0-9]$/ { count[$4]++ }
     END { for (code in count) print code, count[code] }' "$LAB/fixtures/http.log" \
  | sort | tee "$LAB/reports/http-errors.txt"
```

`awk` counts status codes in field four, `sort` fixes the display order, and `tee` saves and displays the report. Expect `404 2` and `503 1`. Use a parser that matches the real log format in production. [Ubuntu awk manual](https://manpages.ubuntu.com/manpages/noble/man1/mawk.1.html)

### 7. Scheduling scripts using cron

Cron starts commands on a schedule in a minimal environment. Use absolute paths and capture both output streams. In production, schedule small reports or checks with a run window and a known owner.

Run this exercise from the normal EC2 account with the same terminal variables. It installs a dedicated `/etc/cron.d` entry and does not edit a personal crontab.

```bash
sudo test ! -e /etc/cron.d/sre-module2-tick
```

Proceed when the exit status is `0`. If the file exists from an earlier run, inspect it and use the cleanup block before recreating it.

```bash
{
  printf 'SHELL=/bin/bash\nPATH=/usr/local/bin:/usr/bin:/bin\nMAILTO=""\n'
  printf '* * * * * %s /usr/bin/date -u -Is >> "%s/history/cron-tick.log" 2>&1\n' \
    "$(id -un)" "$LAB"
} | sudo tee /etc/cron.d/sre-module2-tick >/dev/null
sudo chown root:root /etc/cron.d/sre-module2-tick
sudo chmod 0644 /etc/cron.d/sre-module2-tick
sudo systemctl is-active cron
```

After the next minute boundary, `tail "$LAB/history/cron-tick.log"` should show a UTC timestamp. Redirecting output and setting `MAILTO=""` avoids dependence on a mail transfer agent. If no file appears, check `sudo journalctl -u cron -n 25 --no-pager` and confirm the username, absolute path and output directory.

```bash
sudo rm -- /etc/cron.d/sre-module2-tick
```

[Ubuntu crontab format](https://manpages.ubuntu.com/manpages/noble/man5/crontab.5.html)

### 8. Logging, timestamps and execution history

Give each event a UTC timestamp, result and context so it can be correlated across systems. Append to the execution history and write a separate current-state report.

```bash
printf '%s level=INFO check=inventory result=ok\n' "$(date -u -Is)" \
  >> "$LAB/history/ops.log"
printf '%s level=WARN check=inventory result=slow\n' "$(date -u -Is)" \
  >> "$LAB/history/ops.log"
grep 'level=WARN' "$LAB/history/ops.log" | tail -n 1
```

Expect the newest warning line. `>>` appends and `>` truncates the target before writing. [GNU date manual](https://www.gnu.org/software/coreutils/manual/html_node/date-invocation.html)

### 9. Health checks, log cleanup, service validation and backup checks

Collect health signals, validate what a service actually serves, and check backup integrity. `systemctl is-active` describes unit state. An HTTP probe checks the endpoint. A checksum detects changed backup bytes, and a restore test is needed to verify usability.

```bash
uptime
free -h
df -h /
systemctl is-active cron
cp -- "$LAB/fixtures/http.log" "$LAB/backups/http.log"
(
  cd "$LAB/backups" || exit 2
  sha256sum http.log > http.log.sha256
  sha256sum --check http.log.sha256
)
touch -d '10 days ago' "$LAB/retention/expired.log"
touch "$LAB/retention/current.log"
find "$LAB/retention" -maxdepth 1 -type f -name '*.log' -mtime +6 -print
```

Expect `http.log: OK` and just `expired.log` in the retention preview. After confirming the match, run `rm -- "$LAB/retention/expired.log"` to remove that fixture only. The final demo automates disk and HTTP checks. [GNU find age tests](https://www.gnu.org/software/findutils/manual/html_mono/find.html)

### 10. Safe scripting and secure handling of credentials

Quote expansions, guard destructive operations and keep secrets out of arguments, history, logs and traced commands. A protected file can hold temporary lab input. In production, use the application's approved secret injection mechanism and restrict access to its process and files.

```bash
umask 077
printf '%s\n' 'dummy-example-only' > "$LAB/fixtures/demo-secret"
chmod 600 "$LAB/fixtures/demo-secret"
stat -c '%a %U %n' "$LAB/fixtures/demo-secret"
test -s "$LAB/fixtures/demo-secret" && printf 'Secret input exists\n'
rm -- "$LAB/fixtures/demo-secret"
```

Expect file mode `600` and a presence check without revealing the dummy value. Keep `set -x` off around real secret handling. [Bash set builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)

### 11. Building reusable operational scripts

Use parameters for predictable differences, distinct exit statuses and functions with a clear task. In production, the same probe can check several services when each endpoint and timeout is explicit.

```bash
cat > "$LAB/bin/check-endpoint" <<'BASH'
#!/bin/bash
if [[ $# -ne 1 || $1 != http://127.0.0.1:* ]]; then
  printf 'Usage: %s http://127.0.0.1:PORT/PATH\n' "$0" >&2
  exit 2
fi
if curl --noproxy '*' --fail --silent --show-error --max-time 3 \
    --output /dev/null "$1"; then
  printf 'http=ok\n'
else
  printf 'http=fail\n' >&2
  exit 1
fi
BASH
chmod 700 "$LAB/bin/check-endpoint"
bash -n "$LAB/bin/check-endpoint"
"$LAB/bin/check-endpoint" invalid
printf 'probe status=%s\n' "$?"
```

Expect status `2` for invalid input. The demo supplies a valid, locally hosted endpoint to check status `0` and status `1`. [curl command-line manual](https://curl.se/docs/manpage.html)

## End-to-end demo - scheduled operations report

An inventory status endpoint and local filesystem need a repeatable first check. Create a sample HTTP service, generate a baseline, then remove the specific health document to produce an HTTP 404. The check must report the failure and verify recovery after the document is restored.

### A. Create the endpoint and the report script

Requires environment setup and the `check-endpoint` script from Topic 11. Confirm the lab listener port is free. Use a dedicated folder so the server can only serve the demo fixtures.

```bash
ss -ltn 'sport = :18122'
mkdir -p "$LAB/fixtures/web"
printf 'inventory ready\n' > "$LAB/fixtures/web/healthz"
python3 -m http.server 18122 --bind 127.0.0.1 --directory "$LAB/fixtures/web" \
  > "$LAB/history/http-server.log" 2>&1 &
DEMO_PID=$!
ps -p "$DEMO_PID" -o pid,args
```

If a listener already exists or the process exits, stop and inspect the port and log before continuing.

```bash
cat > "$LAB/bin/ops-report" <<'BASH'
#!/bin/bash
set -u
lab=$(cd -- "$(dirname -- "$0")/.." && pwd) || exit 2
threshold=${1:-90}

if ! [[ $threshold =~ ^(0|[1-9][0-9]?|100)$ ]]; then
  printf 'Expected a disk warning threshold from 0 to 100\n' >&2
  exit 2
fi
if ! reading=$(LC_ALL=C df --output=pcent /) ||
    ! used=$(awk 'NR == 2 { sub(/%$/, "", $1); print $1 }' <<< "$reading") ||
    ! [[ $used =~ ^[0-9]+$ ]]; then
  printf 'Could not read root filesystem usage\n' >&2
  exit 2
fi

status=0
if (( used >= threshold )); then status=1; fi
if "$lab/bin/check-endpoint" http://127.0.0.1:18122/healthz; then
  endpoint=ok
else
  endpoint=failed
  status=1
fi
load=$(cut -d ' ' -f 1-3 /proc/loadavg) || exit 2
mem=$(awk '/MemAvailable:/ { print $2 }' /proc/meminfo) || exit 2
printf '%s disk_used=%s%% threshold=%s%% mem_available_kib=%s load="%s" http=%s status=%s\n' \
  "$(date -u -Is)" "$used" "$threshold" "$mem" "$load" "$endpoint" "$status"
exit "$status"
BASH
chmod 700 "$LAB/bin/ops-report"
bash -n "$LAB/bin/ops-report"
```

The script returns `0` for healthy, `1` for a disk threshold or HTTP warning, and `2` for unusable input or data. It records available memory and load averages as evidence. It doesn't treat either as an alert threshold.

### B. Capture baseline, reproduce failure and recover

```bash
"$LAB/bin/ops-report" 100
printf 'baseline status=%s\n' "$?"
mv -- "$LAB/fixtures/web/healthz" "$LAB/fixtures/healthz.saved"
"$LAB/bin/ops-report" 100
printf 'incident status=%s\n' "$?"
tail -n 5 "$LAB/history/http-server.log"
mv -- "$LAB/fixtures/healthz.saved" "$LAB/fixtures/web/healthz"
"$LAB/bin/ops-report" 100
printf 'recovery status=%s\n' "$?"
```

On a root filesystem below 100%, expect statuses `0`, `1`, `0`. While the fixture is moved, the HTTP server remains alive and the access log shows `404`. Try a threshold of `0` after recovery to test a disk alert without filling the filesystem.

### C. Run under cron and retain evidence

Use a separate schedule from Topic 7. Check that it does not exist before installing:

```bash
sudo test ! -e /etc/cron.d/sre-module2-report
```

When the check returns `0`, install the schedule.

```bash
{
  printf 'SHELL=/bin/bash\nPATH=/usr/local/bin:/usr/bin:/bin\nMAILTO=""\n'
  printf '* * * * * %s "%s/bin/ops-report" 100 >> "%s/history/ops-scheduled.log" 2>&1\n' \
    "$(id -un)" "$LAB" "$LAB"
} | sudo tee /etc/cron.d/sre-module2-report >/dev/null
sudo chown root:root /etc/cron.d/sre-module2-report
sudo chmod 0644 /etc/cron.d/sre-module2-report
```

After a minute boundary, run `tail -n 10 "$LAB/history/ops-scheduled.log"`. Verify one run logs the expected status and timestamp. Keep the report and access log together for an incident review.

## Cleanup

```bash
sudo rm -f -- /etc/cron.d/sre-module2-tick /etc/cron.d/sre-module2-report
if [[ -n ${DEMO_PID:-} ]] &&
   ps -p "$DEMO_PID" -o args= | grep -Fq -- "http.server 18122 --bind 127.0.0.1 --directory $LAB/fixtures/web"; then
  kill -TERM "$DEMO_PID"
  wait "$DEMO_PID" || true
fi
ss -ltn 'sport = :18122'
```

Keep `$LAB/history`, `$LAB/bin` and `$LAB/reports` for reference. Use an empty listener result and absence of the two dedicated cron entries to confirm cleanup.

