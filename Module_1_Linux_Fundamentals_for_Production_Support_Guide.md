# Module 1 — Linux Fundamentals for Production Support

**Lab platform:** AWS EC2 · Ubuntu Server 24.04 LTS (Noble), x86-64 · **t2.medium** · Bash and systemd

Use this module to build a baseline, investigate host and service symptoms, and explain a recovery using evidence. The final demo takes you from an empty Ubuntu instance to a working Python service, then through a controlled production-style incident.

- [Prepare the EC2 lab](#prepare-the-ec2-lab)
- [Topics and mini exercises](#topics-and-mini-exercises)
- [End-to-end demo — inventory status API](#end-to-end-demo)
- [Cleanup](#cleanup)

## Prepare the EC2 lab

1. In the approved AWS training region, launch the official **Ubuntu Server 24.04 LTS, 64-bit (x86)** AMI from Canonical on a **t2.medium**. Allow about **16 GiB of gp3 root storage** for the OS and lab files. Reuse your assigned Ubuntu 24.04 EC2 instance if it meets the lab requirements.
2. Select the approved VPC and subnet. Use the assigned key pair or create a lab key pair during launch and save its private key. Select a security group with TCP 22 allowed from your approved source, or use the approved bastion or EC2 Instance Connect route. For direct SSH over the internet, use the approved public IPv4 and a subnet with a route to an internet gateway. For a private VM, use the approved access route and repository egress, such as an existing NAT. The instance must reach the Ubuntu repositories. The demo listens on **127.0.0.1:18120**.
3. Wait for the instance status checks. From your computer, use the instance’s approved SSH address or use the approved connection method in the EC2 console. Replace both placeholders in this command. On a Linux or macOS client, set the private key file to mode `0600` first. On Windows, ensure your own account controls read access to the key. Confirm the server’s host fingerprint using your approved source before accepting it.

```bash
ssh -i "PATH_TO_PRIVATE_KEY" ubuntu@EC2_SSH_ADDRESS
```
### Set private key permissions on Windows

Open **PowerShell** as the Windows user who will run SSH. Change the filename below to match your downloaded `.pem` file. These commands give only your Windows account read access to that file.

```powershell
$key = "$env:USERPROFILE\Downloads\my-ec2-key.pem"

$me = [System.Security.Principal.WindowsIdentity]::GetCurrent().User
$acl = Get-Acl -LiteralPath $key -ErrorAction Stop

# Remove inherited permissions and clear existing access rules on this file.
$acl.SetAccessRuleProtection($true, $false)
foreach ($rule in @($acl.Access)) {
    $acl.RemoveAccessRuleSpecific($rule)
}

# Set your account as the owner and grant it read access.
$acl.SetOwner($me)
$readRule = [System.Security.AccessControl.FileSystemAccessRule]::new(
    $me, "Read", "Allow"
)
$acl.AddAccessRule($readRule)
Set-Acl -LiteralPath $key -AclObject $acl -ErrorAction Stop

# Confirm the file lists only your account with read access.
icacls.exe $key
```

Replace `EC2_PUBLIC_IP` with the instance’s public IPv4 address or public DNS name. For the Ubuntu AMI, connect as `ubuntu`.

```powershell
ssh -i "$key" ubuntu@EC2_PUBLIC_IP
```

[AWS EC2 SSH prerequisites](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html)  
Run the remaining commands in the **EC2 Ubuntu shell** as your regular user. Use sudo only for the marked administrator tasks. Keep this shell open for the mini exercises. If you reconnect, re-create the lab variable with the same value.

```bash
. /etc/os-release
printf '%s\n' "$PRETTY_NAME"
uname -m
ps -p 1 -o comm=
id
nproc
free -h
```

Expect Ubuntu 24.04 LTS, `x86_64` and PID 1 named `systemd`. A t2.medium provides two vCPUs and 4 GiB of memory. The local process and filesystem exercises use small, bounded samples. Available CPU performance can vary on a burstable instance.

### Install and record dependencies

Install the current **Noble repository versions** of the lab tools. Ubuntu supplies Python 3.12 via the `python3` package on this release. The demo needs **only the Python standard library**. No PyPI packages, virtual environment, database, or Docker are required.

```bash
sudo apt-get update
if ! apt-cache show htop >/dev/null 2>&1 ||
   ! apt-cache show traceroute >/dev/null 2>&1; then
  sudo apt-get install -y software-properties-common
  sudo add-apt-repository -y universe
  sudo apt-get update
fi

sudo apt-get install -y python3 curl ca-certificates procps coreutils \
  util-linux iproute2 iputils-ping bind9-dnsutils openssh-client htop traceroute
```

Record the **exact installed patch versions** for this lab run. A later Ubuntu security update can change the patch or package revision.

```bash
LAB="$HOME/sre-module1"
mkdir -p "$LAB"/{files,logs,evidence}
python3 --version
systemctl --version | head -n 1
dpkg-query -W -f='${binary:Package}\t${Version}\n' \
  python3 curl ca-certificates procps coreutils util-linux iproute2 \
  iputils-ping bind9-dnsutils openssh-client htop traceroute systemd \
  | tee "$LAB/evidence/package-versions.tsv"
```

[EC2 instance specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html) · [EC2 SSH connection prerequisites](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html) · [Ubuntu 24.04 Python package](https://packages.ubuntu.com/noble/python3)

## Topics and mini exercises

### 1. Linux architecture and distributions

The **kernel** manages CPU scheduling, memory, devices, filesystems and networking. **User space** includes your shell, Python, package manager and system services. Applications request kernel services through system calls. A Linux distribution combines the kernel with tooling, repositories and defaults. Ubuntu and Debian use APT. RHEL and compatible distributions generally use DNF. systemd is the service manager used in this Ubuntu lab.

**Production scenario.** An installation instruction fails on a new host. Check the distribution and CPU architecture before choosing the package source or binary. Check the kernel version when diagnosing platform or driver behavior.

```bash
cat /etc/os-release
uname -r
uname -m
ps -p 1 -o pid,comm,args
command -v apt-get
```

**Check your result.** Identify which output describes the distribution, which describes the kernel, and which shows the service manager.

[Ubuntu Server administration guide](https://ubuntu.com/server/docs/)

### 2. Filesystem hierarchy

| Location | Common production use |
| --- | --- |
| `/etc` | Host and service configuration |
| `/var/log` and the systemd journal | Operational logs, depending on service configuration |
| `/var/lib` | Persistent service state |
| `/run` | Runtime state such as sockets and PID files |
| `/proc` and `/sys` | Kernel-exposed process and system information |
| `/opt` | A common location for locally deployed application files |

**Production scenario.** A service loses its state after reboot. Check where it writes. Files under `/run` are normally transient. A service needing persistent state should use an appropriate persistent directory.

```bash
pwd
ls -ld /etc /var/log /var/lib /run /proc /sys /opt
findmnt --target /
findmnt --target /run
ls /proc/$$
```

**Check your result.** Explain why `/proc/$$` can show information about your shell even though it is not a directory of ordinary application files.

[Linux filesystem hierarchy](https://www.freedesktop.org/software/systemd/man/latest/file-hierarchy.html)

### 3. Users, groups and permissions

Linux checks the requesting process’s identity against file ownership and access bits. A file mode such as `0640` gives the owner read and write access, the group read access, and other users no access. For a directory, `x` means **traverse**. A process must be able to traverse the parent directories as well as read the file.

**Production scenario.** An administrator can read a configuration file but the application gets `Permission denied`. Identify the service account and check both the file and each parent directory. Fix the narrow ownership or mode that caused the failure.

```bash
id
getent passwd "$(id -un)"
getent group "$(id -gn)"
printf 'inventory=ready\n' > "$LAB/files/settings.env"
chmod 0640 "$LAB/files/settings.env"
stat -c '%A %a %U:%G %n' "$LAB/files/settings.env"
namei -l "$LAB/files/settings.env"
```

**Check your result.** Show which user can write the file and which group can read it. Point to a parent directory that the reader must be able to traverse.

[Ubuntu user management](https://ubuntu.com/server/docs/how-to/security/user-management/) · [GNU file permissions](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html)

### 4. File operations and ownership

Use `ls` and `stat` to inspect a path, `cp` to copy, `mv` to rename or archive, and `find` to locate matching files. `chmod` changes permissions and `chown` changes ownership. Compare the source and backup before changing a configuration. Use precise paths when deleting files.

**Production scenario.** Before editing a local app configuration, save a known-good copy and verify it. If the deployment fails, inspect the file and restore the approved version and permissions.

```bash
cp -p -- "$LAB/files/settings.env" "$LAB/files/settings.env.bak"
cmp "$LAB/files/settings.env" "$LAB/files/settings.env.bak"
cp -- "$LAB/files/settings.env" "$LAB/files/settings.env.tmp"
mv -- "$LAB/files/settings.env.tmp" "$LAB/files/settings.preview"
sudo chown "$(id -un):$(id -gn)" "$LAB/files/settings.preview"
chmod 0600 "$LAB/files/settings.preview"
find "$LAB/files" -maxdepth 1 -type f -printf '%m %u:%g %p\n'
rm -- "$LAB/files/settings.preview"
```

**Check your result.** The backup remains and matches the original. Explain what `cp -p` preserved and which copy you removed.

[GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/index.html)

### 5. Process inspection and signals

A **process** is a running program with a PID, owner, state, and resource usage. `ps` gives a snapshot. `top` and `htop` update interactively. `kill` sends a signal. `SIGTERM` asks a process to shut down and is the normal starting point when stopping a process you own. Inspect the command and PID before sending a signal.

**Production scenario.** CPU alarms fire after a scheduled job begins. Identify the actual CPU consumer and its owner first. A busy job, a stuck worker, and normal peak traffic call for different responses.

Create one CPU-bound Python process limited to **45 seconds**. It ends on its own if you lose the shell. Inspect it after a short warm-up, then stop only this lab process.

```bash
python3 -c 'import time; end=time.monotonic()+45; exec("while time.monotonic()<end: pass")' &
CPU_PID=$!
sleep 2
ps -p "$CPU_PID" -o pid,ppid,user,stat,%cpu,%mem,etime,args
top -b -n 2 -d 1 -p "$CPU_PID"
kill -TERM "$CPU_PID"
wait "$CPU_PID" || true
```

Optionally run `htop` while the process is active. Search for the PID and press `q` to exit. On a two-vCPU host, a single-threaded job can use nearly one full core without using the entire machine. The observed number also depends on CPU credits and what else is running.

**Check your result.** Record the PID and the highest CPU figure you observed.

[Linux ps reference](https://man7.org/linux/man-pages/man1/ps.1.html) · [Linux top reference](https://man7.org/linux/man-pages/man1/top.1.html) · [Ubuntu htop reference](https://manpages.ubuntu.com/manpages/noble/man1/htop.1.html)

### 6. CPU, memory, disk and filesystem checks

| Question | Start with | Read the result |
| --- | --- | --- |
| Is the host busy? | `uptime`, `top` | Load includes runnable tasks and tasks in uninterruptible sleep. Compare it with vCPU count, utilization and I/O. |
| Is memory tight? | `free -h`, `vmstat 1 3`, `ps` | Look at available memory, swap activity and per-process RSS. Available memory accounts for reclaimable cache. |
| Is a filesystem full? | `df -h`, `df -i` | Check free blocks and inodes on the filesystem used by the app. |
| Which directory uses space? | `du`, `find` | Measure files under the relevant mount. A deleted file held open by a process can still consume blocks. |

**Production scenario.** A service cannot write logs. Compare free space and inodes on the relevant mount. Identify the largest visible files and escalate before touching data that must be retained.

```bash
uptime
free -h
vmstat 1 3
df -h /
df -i /
du -sh "$LAB"
ps -eo pid,user,rss,args --sort=-rss | head -n 8
```

To observe memory use without putting the VM under pressure, run a process that allocates **24 MiB** and then exits automatically.

```bash
python3 -c 'import time; data=bytearray(24*1024*1024); time.sleep(30)' &
MEM_PID=$!
sleep 1
ps -p "$MEM_PID" -o pid,rss,%mem,args
kill -TERM "$MEM_PID"
wait "$MEM_PID" || true
```

Reproduce `No space left on device` on a **12 MiB lab-only tmpfs**, separate from the root filesystem. Confirm that the directory is a mount point before writing. The small mount is restricted to your normal lab user.

```bash
DISK_LAB=$(mktemp -d "$LAB/disk-sandbox.XXXXXX")
if sudo mount -t tmpfs \
  -o "size=12M,mode=0700,uid=$(id -u),gid=$(id -g),nodev,nosuid,noexec" \
  tmpfs "$DISK_LAB"; then
  findmnt --target "$DISK_LAB"
  df -h "$DISK_LAB"
  if dd if=/dev/zero of="$DISK_LAB/lab.log" bs=1M count=16 status=none; then
    printf 'Unexpected success. Check the mount size.\n'
  else
    printf 'Expected write failure on the bounded lab filesystem.\n'
  fi
  df -h "$DISK_LAB"
  du -h "$DISK_LAB/lab.log"
  rm -f -- "$DISK_LAB/lab.log"
  sudo umount "$DISK_LAB"
fi
rmdir -- "$DISK_LAB"
```

**Check your result.** Record the full sandbox mount and the root mount separately. Explain why the incident affected the sandbox without filling the root disk.

[Linux free command](https://man7.org/linux/man-pages/man1/free.1.html) · [GNU df](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html) · [GNU du](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html)

### 7. Service management with systemd

A **unit** tells systemd how to manage a service or other resource. `systemctl start` starts it now. `systemctl enable` configures boot-time start when the unit supports it. `systemctl status` shows runtime state and recent messages. `daemon-reload` rereads changed unit definitions. An active process can still fail an application-level check.

**Production scenario.** A deployment copies a changed unit file, but the service still runs with old settings. Inspect the definition, reload systemd's definitions, and verify the new runtime configuration after the authorized restart.

Create a **temporary** service that runs `sleep`. It expires automatically after 90 seconds.

```bash
sudo systemd-run --unit=sre-m1-inspect --property=Type=exec /usr/bin/sleep 90
systemctl status sre-m1-inspect.service --no-pager
systemctl show sre-m1-inspect.service -p MainPID -p ActiveState -p SubState
sudo journalctl -u sre-m1-inspect.service -n 10 --no-pager
sudo systemctl stop sre-m1-inspect.service
```

**Check your result.** Identify the MainPID and distinguish the unit's active state from the application health check you will add in the demo.

[systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) · [systemd execution settings](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)

### 8. Logs and text inspection

A service may log to the journal, to a file, or to both. Start with a time window and the service name. `tail` shows recent records, `grep` filters matching lines, `awk` extracts fields or counts patterns, and `sed` transforms the displayed text.

**Production scenario.** Operators see intermittent errors. Narrow the search to the incident window, count repeated symptoms, and capture enough evidence to correlate the error with the affected request.

```bash
cat > "$LAB/logs/sample.log" <<'EOF'
2026-12-14T08:00:00Z INFO route=/readyz status=200
2026-12-14T08:00:15Z ERROR route=/readyz status=503
2026-12-14T08:00:25Z ERROR route=/readyz status=503
2026-12-14T08:00:40Z INFO route=/readyz status=200
EOF
tail -n 3 "$LAB/logs/sample.log"
grep -n 'ERROR' "$LAB/logs/sample.log"
awk '$2=="ERROR" {count++} END {print "error_count=" count+0}' "$LAB/logs/sample.log"
sed -n 's/.*status=\([0-9]*\).*/HTTP \1/p' "$LAB/logs/sample.log"
sudo journalctl -u sre-m1-inspect.service --since '15 minutes ago' --no-pager
```

**Check your result.** You should find two errors. Explain why the filtered sample alone cannot establish a root cause.

[journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) · [GNU grep](https://www.gnu.org/software/grep/manual/grep.html) · [GNU awk](https://www.gnu.org/software/gawk/manual/gawk.html) · [GNU sed](https://www.gnu.org/software/sed/manual/sed.html)

### 9. Network troubleshooting

Check in order: **interface and address → route → name resolution → listening socket → application response**. `ping` tests ICMP reachability, `traceroute` traces responding hops, `dig` and `nslookup` query DNS, and `curl` tests the application protocol. Cloud networks may filter ICMP or traceroute probes. An HTTP response is stronger evidence for an HTTP service than a successful ping.

**Production scenario.** A client cannot reach an API. If the server listens on loopback only, a local request can work while a remote client cannot connect. Use `ss` to check the bind address before changing a firewall rule.

```bash
ip -br address
ip route
ping -c 2 127.0.0.1
dig +short example.com
nslookup example.com
traceroute -m 4 -q 1 -w 1 example.com
curl -I --max-time 8 https://example.com
```

For a local check, launch a bounded training listener in the current shell. Confirm port 18090 is free before the launch. It serves only the lab files created earlier.

```bash
sudo ss -ltnp 'sport = :18090'
python3 -m http.server 18090 --bind 127.0.0.1 --directory "$LAB/files" \
  > "$LAB/logs/http-sandbox.log" 2>&1 &
NET_PID=$!
sleep 1
if kill -0 "$NET_PID" 2>/dev/null; then
  sudo ss -ltnp 'sport = :18090'
  curl -i --max-time 3 http://127.0.0.1:18090/settings.env
  kill -TERM "$NET_PID"
  wait "$NET_PID" || true
fi
```

**Check your result.** Identify the protocol, bind address, local port and HTTP status. DNS and external probes depend on the approved lab egress.

[Linux ip](https://man7.org/linux/man-pages/man8/ip.8.html) · [Linux ss](https://man7.org/linux/man-pages/man8/ss.8.html) · [BIND tools](https://bind9.readthedocs.io/en/latest/manpages.html) · [curl reference](https://curl.se/docs/manpage.html)

### 10. SSH connectivity and remote administration

SSH authenticates **the server** with its host key and authenticates **the user** with a permitted login method. Your EC2 private key stays on your computer. Use the AMI login user, the correct instance address, and the approved connection route.

**Production scenario.** A replacement VM has a new fingerprint. Verify the new server identity with the approved source before updating any saved SSH record. If the connection times out, start with reachability and TCP 22. If the server responds with `Permission denied (publickey)`, check the username and the authorized key.

From a **second terminal on your computer**, replace the placeholders and run a read-only command through SSH. Leave your first terminal connected.

```bash
ssh -o ConnectTimeout=5 -i "PATH_TO_PRIVATE_KEY" \
  ubuntu@EC2_SSH_ADDRESS "hostname; id"
```

If it fails, repeat with `ssh -v` to see the connection and authentication stages. On the VM check the listener and service or socket evidence:

```bash
sudo ss -ltnp 'sport = :22'
systemctl status ssh.service ssh.socket --no-pager
sudo journalctl -u ssh.service -n 15 --no-pager
```

**Check your result.** Explain the difference between a timeout, a refused connection, a host-key failure, and a login-key failure.

[Ubuntu OpenSSH server](https://ubuntu.com/server/docs/how-to/security/openssh-server/) · [AWS SSH and host fingerprint prerequisites](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html)

### 11. Triage common production symptoms

| Symptom | First evidence | What to decide |
| --- | --- | --- |
| High CPU or latency | `top`, `ps`, service logs | Identify the process and correlate it with traffic or jobs. |
| Memory pressure | `free -h`, `vmstat`, RSS, kernel journal | Decide whether demand is transient, a process is growing, or the kernel killed a process. |
| Disk or inode exhaustion | `df -h`, `df -i`, scoped `du` | Identify the affected mount and the approved cleanup or capacity action. |
| Service failure | `systemctl status` and `journalctl -u` | Determine whether startup, configuration, permissions or a dependency failed. |
| Connectivity failure | `ip route`, `ss`, DNS checks, `curl` | Find which layer failed and distinguish host reachability from application health. |

**Production scenario.** A ticket says “the application is down.” Separate observation from diagnosis. Capture time, target host, symptom, resource evidence, and what you validated before proposing a change.

```bash
{
  date -u '+%Y-%m-%dT%H:%M:%SZ'
  hostname
  uptime
  free -h
  df -h /
  df -i /
  sudo ss -ltnp | head -n 12
} | tee "$LAB/evidence/host-baseline.txt"
```

**Check your result.** Write a brief support update with the symptom, measured impact, evidence, next action, and recovery test. The demo below supplies a concrete ticket.

[Linux performance troubleshooting checklist](https://www.brendangregg.com/USEmethod/use-linux.html)

## End-to-end demo

### Scenario and expected service behavior

You support a small **Inventory Status API**. A local caller checks `GET /healthz` for process liveness and `GET /readyz` to verify that the application can read its required configuration. After a configuration sync, callers receive HTTP **503** on the readiness endpoint. Find the cause, make the smallest approved correction, and show evidence that the service recovered.

| Component | Lab choice |
| --- | --- |
| Python runtime | Ubuntu's `/usr/bin/python3`, using the standard library |
| Service identity | Unprivileged `sre-m1-inv` Linux user and group |
| Application | `/opt/sre-m1-inventory/app.py` |
| Configuration | `/etc/sre-m1-inventory/message.txt` |
| Unit and log stream | `sre-m1-inventory.service` and the systemd journal |
| Listener | `127.0.0.1:18120` on the EC2 VM |

The fixed loopback bind and Python's simple HTTP server are sufficient for this isolated teaching service. The server is a lab example and is not intended as an internet-facing application.

### A. Build the service from scratch

If this is your first run, check that the unit and port are free. If the unit or the dedicated user already exists, identify it before proceeding. Reuse it only if it belongs to this same exercise.

```bash
test -e /etc/systemd/system/sre-m1-inventory.service &&
  printf 'The lab unit file already exists.\n'
getent passwd sre-m1-inv || true
sudo ss -ltnp 'sport = :18120'
```

Create a dedicated service identity and directories. The shell is set to `nologin` because the identity only runs the service.

```bash
if ! getent passwd sre-m1-inv >/dev/null; then
  sudo useradd --system --user-group --no-create-home \
    --home-dir /nonexistent --shell /usr/sbin/nologin sre-m1-inv
fi
getent passwd sre-m1-inv
getent group sre-m1-inv
sudo install -d -m 0755 -o root -g root /opt/sre-m1-inventory
sudo install -d -m 0750 -o root -g sre-m1-inv /etc/sre-m1-inventory
printf 'inventory service available\n' > "$LAB/files/inventory-message.txt"
sudo install -m 0640 -o root -g sre-m1-inv \
  "$LAB/files/inventory-message.txt" /etc/sre-m1-inventory/message.txt
sudo -u sre-m1-inv test -r /etc/sre-m1-inventory/message.txt
```

Create the application. It emits a small structured event when a readiness request fails, while keeping the liveness endpoint independent of the configuration.

```bash
cat > "$LAB/files/app.py" <<'PY'
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json
from pathlib import Path

CONFIG = Path("/etc/sre-m1-inventory/message.txt")


class InventoryHandler(BaseHTTPRequestHandler):
    def log_message(self, format, *args):
        pass

    def send_json(self, status, payload):
        body = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/healthz":
            self.send_json(200, {"status": "alive"})
            return
        if self.path != "/readyz":
            self.send_json(404, {"status": "not_found"})
            return
        try:
            message = CONFIG.read_text(encoding="utf-8").strip()
        except (OSError, UnicodeError) as exc:
            print(json.dumps({"event": "config_read_failed",
                              "error": type(exc).__name__}), flush=True)
            self.send_json(503, {"status": "not_ready"})
            return
        self.send_json(200, {"status": "ready", "message": message})


if __name__ == "__main__":
    with ThreadingHTTPServer(("127.0.0.1", 18120), InventoryHandler) as server:
        print("inventory API listening on 127.0.0.1:18120", flush=True)
        server.serve_forever()
PY
python3 -m py_compile "$LAB/files/app.py"
sudo install -m 0644 -o root -g root "$LAB/files/app.py" /opt/sre-m1-inventory/app.py
```

Install a systemd unit. `Type=exec` makes systemd confirm that it could execute Python. The readiness request is the separate test that the app has finished starting and can read its configuration.

```bash
sudo tee /etc/systemd/system/sre-m1-inventory.service >/dev/null <<'UNIT'
[Unit]
Description=Module 1 Inventory Status API
After=network.target

[Service]
Type=exec
User=sre-m1-inv
Group=sre-m1-inv
WorkingDirectory=/opt/sre-m1-inventory
ExecStart=/usr/bin/python3 -u /opt/sre-m1-inventory/app.py
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
UNIT

sudo systemd-analyze verify /etc/systemd/system/sre-m1-inventory.service
sudo systemctl daemon-reload
sudo systemctl start sre-m1-inventory.service
```

[Python HTTP server reference](https://docs.python.org/3/library/http.server.html) · [systemd execution settings](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)

### B. Capture a healthy baseline

Run these commands from the EC2 VM. Both endpoints should return **HTTP 200**. Capture the working file mode and process identity before changing anything. If the first request races startup, wait briefly and rerun the block.

```bash
date -u '+%Y-%m-%dT%H:%M:%SZ'
systemctl is-active sre-m1-inventory.service
systemctl show sre-m1-inventory.service -p User -p Group -p MainPID
sudo ss -ltnp 'sport = :18120'
sudo stat -c '%A %a %U:%G %n' /etc/sre-m1-inventory/message.txt
{
  curl --fail-with-body -sS -i --max-time 3 http://127.0.0.1:18120/healthz
  printf '\n'
  curl --fail-with-body -sS -i --max-time 3 http://127.0.0.1:18120/readyz
  printf '\n'
} | tee "$LAB/evidence/inventory-baseline.txt"
```

### C. Reproduce, diagnose and repair the incident

Simulate a configuration sync that makes the configuration readable only by root. Change only the file created by this demo.

```bash
FAULT_UTC=$(date -u '+%Y-%m-%dT%H:%M:%SZ')
printf '%s\n' "$FAULT_UTC" | tee "$LAB/evidence/fault-utc.txt"
sudo chmod 0600 /etc/sre-m1-inventory/message.txt
curl -si --max-time 3 http://127.0.0.1:18120/healthz
curl -si --max-time 3 http://127.0.0.1:18120/readyz
```

**Expected incident:** `/healthz` still returns **200** and `/readyz` returns **503**. Follow the evidence:

1. **Service.** An active unit and MainPID indicate a running process.
2. **Network.** The loopback socket is still listening.
3. **Application.** The failing endpoint produces a `config_read_failed` event with `PermissionError`.
4. **Files and identity.** The process runs as `sre-m1-inv`. Mode `0600` and root ownership deny that account the file read it needs.

```bash
systemctl show sre-m1-inventory.service -p User -p Group -p MainPID -p ActiveState
sudo ss -ltnp 'sport = :18120'
sudo journalctl -u sre-m1-inventory.service -n 20 --no-pager -o short-iso-precise \
  | tee "$LAB/evidence/inventory-incident.log"
sudo namei -l /etc/sre-m1-inventory/message.txt
sudo stat -c '%A %a %U:%G %n' /etc/sre-m1-inventory/message.txt
sudo -u sre-m1-inv test -r /etc/sre-m1-inventory/message.txt ||
  printf 'The service user cannot read the config.\n'
```

Restore the known-good root owner, dedicated group, and mode **0640**. The app reads the file per request, so readiness can recover on the same process. Compare MainPID before and after.

```bash
sudo chown root:sre-m1-inv /etc/sre-m1-inventory/message.txt
sudo chmod 0640 /etc/sre-m1-inventory/message.txt
sudo -u sre-m1-inv test -r /etc/sre-m1-inventory/message.txt
for i in 1 2 3; do
  curl -fsS --max-time 3 http://127.0.0.1:18120/readyz || break
  printf '\n'
done
systemctl show sre-m1-inventory.service -p MainPID -p ActiveState
date -u '+%Y-%m-%dT%H:%M:%SZ' | tee "$LAB/evidence/recovery-utc.txt"
```

**Write the incident update.** Include UTC start and recovery times, readiness impact, process health, the matching log event, the file mode change, and the successful readiness calls. A preventive action could set the owner and mode explicitly in the configuration deployment, then test readiness before sending traffic.

### D. Optional second incident — a port conflict

Use the same shell. Stop the lab API, then start a temporary listener on its port. Confirm the listener PID before trying to restart the API. If the temporary Python process exits, inspect its log and stop this exercise.

```bash
sudo systemctl stop sre-m1-inventory.service
python3 -m http.server 18120 --bind 127.0.0.1 --directory "$LAB/files" \
  > "$LAB/logs/port-owner.log" 2>&1 &
BLOCKER_PID=$!
sleep 1
ps -p "$BLOCKER_PID" -o pid,user,args
sudo ss -ltnp 'sport = :18120'
```

When `ss` shows that the temporary process owns the port, start the API and inspect its service state. The failure can appear just after the start command returns.

```bash
sudo systemctl start sre-m1-inventory.service
sleep 1
systemctl status sre-m1-inventory.service --no-pager
sudo journalctl -u sre-m1-inventory.service -n 15 --no-pager
```

Expect `Address already in use`. Stop only the temporary listener you created, then start and verify the API.

```bash
ps -p "$BLOCKER_PID" -o pid,user,args
kill -TERM "$BLOCKER_PID"
wait "$BLOCKER_PID" || true
sudo systemctl reset-failed sre-m1-inventory.service
sudo systemctl start sre-m1-inventory.service
curl -fsS --retry 5 --retry-delay 1 --retry-connrefused \
  --max-time 3 http://127.0.0.1:18120/readyz
```

**Check your result.** In the permission incident the listener remained active. In the port-collision incident the API could not bind.

## Cleanup

Keep `$LAB/evidence` for the next module or for your exercise notes. To remove the disposable service and its system files, run:

```bash
sudo systemctl stop sre-m1-inventory.service
sudo rm -- /etc/systemd/system/sre-m1-inventory.service
sudo systemctl daemon-reload
sudo rm -- /opt/sre-m1-inventory/app.py /etc/sre-m1-inventory/message.txt
sudo rmdir -- /opt/sre-m1-inventory /etc/sre-m1-inventory
sudo ss -ltnp 'sport = :18120'
```

If you created `sre-m1-inv` solely for this lab and no other exercise uses it, remove it with `sudo userdel sre-m1-inv`. Check `getent group sre-m1-inv` and remove an empty lab-only group if it remains. Keep your SSH setup and installed tools for later modules.

[systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) · [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
