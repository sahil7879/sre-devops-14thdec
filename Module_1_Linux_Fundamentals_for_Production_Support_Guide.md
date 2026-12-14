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

**Command notes**

- `ssh -i PATH_TO_PRIVATE_KEY ubuntu@EC2_SSH_ADDRESS` opens an encrypted session. `-i` selects the identity file, `ubuntu` is the login name for this AMI, and the value after `@` is the target address. Run it from the client when administering an EC2 host. On Linux or macOS, `chmod 0600 PATH_TO_PRIVATE_KEY` gives the local owner read and write access and clears group and other access.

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

**Command notes**

- `. /etc/os-release` reads the OS variables into the current shell. `printf '%s\n' "$PRETTY_NAME"` prints the distribution label as a string (`%s`) followed by a newline (`\n`). Use these before installing software or opening a support ticket.
- `uname -m` prints machine architecture. `ps -p 1 -o comm=` selects PID 1 with `-p` and displays the command name with `-o`; the empty name after `=` suppresses the header. Use these to confirm binary compatibility and identify the init process.
- `id` lists your UID, primary group and other group memberships. `nproc` counts processing units available to the current process. `free -h` reports memory and swap in human-readable units. Use these to baseline login identity, CPU capacity and available memory.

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

**Command notes**

- `sudo` runs the following command with administrative privileges. `apt-get update` refreshes APT package indexes; `apt-get install -y` installs the named packages and answers yes to confirmation prompts. Review the planned package changes before using `-y` on a production host.
- `apt-cache show PACKAGE` checks the package metadata already available locally. Here `>/dev/null` discards standard output, then `2>&1` sends standard error to the same place. `!` reverses the result and `||` tests the second package if needed. The `if … then … fi` body runs if either package lookup fails.
- `add-apt-repository -y universe` enables Ubuntu's Universe component and accepts the prompt. `software-properties-common` supplies that command. Use this branch on the lab host if those packages are unavailable, then refresh the indexes to pick up the repository change. A trailing `\` continues the install command on the next line.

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

**Command notes**

- `LAB="$HOME/sre-module1"` sets the lab path. `$HOME` is the login user's home directory. Bash expands `{files,logs,evidence}` into three directory names, and `mkdir -p` creates missing parent directories and tolerates directories that already exist. Use the pattern to make setup repeatable.
- `python3 --version` and `systemctl --version` report the installed runtime and systemd versions. `|` passes the output of the preceding command to the next command; `head -n 1` keeps only the first line. Use version checks when comparing hosts or reproducing a failure.
- `dpkg-query -W` lists the named packages and `-f` sets the output format. `${binary:Package}` and `${Version}` are dpkg fields held literally by single quotes. `\t` separates the fields with a tab and `\n` ends each row. `tee` displays the report and writes it to the named file. Use this version inventory as incident or change evidence.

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

**Command notes**

- `cat /etc/os-release` displays the distribution metadata. `uname -r` shows the running kernel release and `-m` shows the machine architecture. Use both when selecting a package, checking a driver issue or comparing two hosts.
- `ps -p 1 -o pid,comm,args` selects PID 1 and formats the output as PID, executable name and full argument list. `command -v apt-get` reports how Bash resolves `apt-get`. Use it in setup checks to find missing tools or unexpected executables on `PATH`.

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

**Command notes**

- `pwd` shows the current working directory. In `ls -ld`, `-l` displays metadata and `-d` lists each directory itself. Use this to confirm the path, ownership and access bits before changing files.
- `findmnt --target PATH` finds the filesystem containing the path, including when that path is a directory within a larger mount. Check `/` and `/run` separately when investigating space or transient state.
- `ls /proc/$$` lists the current shell's process data. Bash expands `$$` to the shell PID. Use `/proc/PID` when checking a running process's kernel-exposed information.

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

**Command notes**

- `id` reports your active identity. `id -un` shows the effective user name (`-u` user ID, `-n` name); `id -gn` shows the effective primary group name (`-g` group ID). `$(...)` substitutes command output. `getent passwd` and `getent group` use the host's configured identity sources for the lookup. Use these together when checking whether an account and a group resolve.
- `printf 'inventory=ready\n' > FILE` writes a sample line and replaces the file's contents. `chmod 0640` sets owner read/write (`6`), group read (`4`) and no access for others (`0`). The leading `0` leaves special mode bits clear. Use this pattern for a config a service group can read.
- `stat -c FORMAT` prints the requested fields. `%A` is symbolic mode, `%a` is numeric mode, `%U` is owner name, `%G` is group name, and `%n` is the path. `namei -l` lists each path component in long format, including permissions and ownership. Use both for `Permission denied`, since the account needs execute (traverse) access through the parent directories.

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

**Command notes**

- `cp -p -- SOURCE DEST` attempts to preserve mode, ownership and timestamps on a copy, subject to your privileges. `cmp FILE1 FILE2` compares bytes; matching files normally produce no output and return `0`. Use these to capture and verify a configuration backup.
- `cp --` creates a working copy. `mv --` renames it within the lab directory. `--` ends option parsing, so subsequent names are treated as paths. `sudo chown "$(id -un):$(id -gn)" FILE` assigns your effective user and group to the file. Bash runs both `id` substitutions before `sudo`. `chmod 0600` gives the owner read/write access and clears group and other access. These are common steps when handing a root-created working file back to a regular operator.
- `find PATH -maxdepth 1 -type f` limits the search to one level below the starting path and filters to regular files. `-printf '%m %u:%g %p\n'` prints mode, owner, group and path. `rm -- FILE` deletes the single preview. Use a scoped listing before removing an approved file.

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

**Command notes**

- `python3 -c CODE` executes inline Python. This sample uses a monotonic clock to limit a deliberate busy loop to 45 seconds. `&` puts it in the background, `$!` captures its PID, and `sleep 2` allows it to start. The workload is a controlled way to get a CPU sample.
- `ps -p PID -o ...` snapshots one process. The requested columns show PID, parent PID, owner, state, CPU and memory percentages, elapsed time and arguments. `top -b -n 2 -d 1 -p PID` uses batch output, takes two samples, waits one second between updates and filters to one PID. Use both to confirm the process identity and observe CPU usage over time.
- `kill -TERM PID` requests termination with `SIGTERM`. `wait PID` reaps the background child and returns its status. `|| true` lets the shell continue if the signal produces a nonzero exit. Use this sequence on the identified lab process when ending a controlled test.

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

**Command notes**

- `uptime` shows recent one-, five- and fifteen-minute load averages. `free -h` displays memory and swap in human-readable units; check the `available` field when assessing headroom. `vmstat 1 3` samples at one-second intervals for three reports. Its first line generally reflects averages since boot for rates, with subsequent lines describing the sampling interval. Use these to distinguish sustained load from a brief spike.
- `df -h /` checks storage blocks on the root filesystem in human-readable units. `df -i /` checks inode usage there. An inode is a filesystem record containing metadata for a file or directory. Millions of tiny files can exhaust `IFree` while `df -h` still shows free space. `du -sh "$LAB"` summarizes (`-s`) the disk space used under the lab directory in human-readable units (`-h`). Use `df` for the affected filesystem and `du` for a particular directory within it.
- `ps -eo pid,user,rss,args --sort=-rss` selects all processes (`-e`), formats the columns (`-o`), and sorts by descending resident memory (`--sort=-rss`). RSS is resident memory in KiB in this output. `head -n 8` keeps eight lines including the header. Use this to find candidates for a memory investigation.

To observe memory use without putting the VM under pressure, run a process that allocates **24 MiB** and then exits automatically.

```bash
python3 -c 'import time; data=bytearray(24*1024*1024); time.sleep(30)' &
MEM_PID=$!
sleep 1
ps -p "$MEM_PID" -o pid,rss,%mem,args
kill -TERM "$MEM_PID"
wait "$MEM_PID" || true
```

**Command notes**

- `python3 -c CODE` allocates a 24 MiB byte array and sleeps for 30 seconds so the process remains observable. `&`, `$!` and `sleep 1` start it in the background, save its PID and allow startup.
- `ps -p "$MEM_PID" -o pid,rss,%mem,args` selects that process and prints its PID, resident memory, memory percentage and command line. RSS can include interpreter overhead and shared pages. Use it as a quick per-process indicator. `kill -TERM` and `wait ... || true` stop the sample and collect its status.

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

**Command notes**

- `mktemp -d "$LAB/disk-sandbox.XXXXXX"` creates a unique directory (`-d`) and returns its name. `mount -t tmpfs` selects an in-memory filesystem. `-o` passes options: `size=12M` caps the mount; `mode=0700` grants only the owner access; `uid` and `gid` use your numeric IDs from `id -u` and `id -g`; `nodev`, `nosuid` and `noexec` restrict device use, set-ID execution and direct execution within this mount. Use a bounded filesystem to reproduce a write failure on a disposable path.
- `findmnt --target` verifies the mount. `df -h` measures available blocks on it. `dd if=/dev/zero of=PATH bs=1M count=16 status=none` tries to copy up to sixteen 1 MiB blocks from a stream of NUL bytes into the lab log. `status=none` suppresses progress and summaries while leaving errors visible. The `if … else` branch reports whether the write failed as expected. Use `du -h` to measure the partial file.
- `rm -f --` removes the lab file and allows it to be missing. `umount` detaches the filesystem. `rmdir --` removes the empty mount directory. Use this order to avoid leaving a test mount behind.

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

**Command notes**

- `systemd-run --unit=sre-m1-inspect --property=Type=exec /usr/bin/sleep 90` starts a temporary named unit. `--unit` sets the name and `--property` sets a unit property. `Type=exec` makes startup depend on successful execution of the program. `sleep 90` gives you an observation window. Use transient units for a short systemd-managed test.
- `systemctl status UNIT --no-pager` shows a readable status summary without an interactive pager. `systemctl show UNIT -p PROPERTY` selects machine-readable fields, with repeated `-p` for `MainPID`, `ActiveState` and `SubState`. `journalctl -u UNIT -n 10 --no-pager` scopes recent messages to one unit, limits them to ten lines and prints them directly. Use these to gather startup or process evidence before restarting anything.
- `systemctl stop UNIT` stops the transient test if it is still running. Use it to end a specific service deliberately.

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

**Command notes**

- `cat > FILE <<'EOF'` creates the sample log from a here-document. The closing `EOF` marks the end. Quoting the delimiter keeps shell variables and substitutions literal in the body. Use the technique to create repeatable lab fixtures.
- `tail -n 3` shows the last three lines. `grep -n 'ERROR'` filters lines and shows their original line numbers. `awk` increments a counter when field `$2` is `ERROR` and prints a numeric total in `END`; `+0` ensures a numeric zero for no matches. Use these to sample, locate and count log events.
- `sed -n 's/…/…/p'` skips default printing (`-n`) and prints only lines on which the substitution succeeds (`p`). The basic regex captures the status digits with `\(` and `\)` and inserts them with `\1`. `journalctl --since '15 minutes ago'` restricts messages to that time window, while `-u` keeps the unit filter and `--no-pager` prints directly. Use these to normalize an incident sample and inspect the same period in the live journal.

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

**Command notes**

- `ip -br address` displays a brief interface and address summary. An address such as `10.0.1.24/24` includes its CIDR prefix length. `ip route` lists routing entries such as the default gateway. Use these to check local addressing and the configured route before testing a dependency. On EC2, check the console for the public IPv4 assigned to the instance.
- `ping -c 2 127.0.0.1` sends two ICMP echo requests to loopback. `dig +short example.com` prints a compact DNS answer and `nslookup example.com` displays resolver and answer information. Use these to separate basic local network behavior and name resolution from application errors.
- `traceroute -m 4 -q 1 -w 1 example.com` limits probes to four hops (`-m`), one query per hop (`-q`) and up to one second per reply (`-w`). A silent hop can reflect filtering. `curl -I --max-time 8 URL` requests HTTP headers with HEAD and caps a transfer at eight seconds. Use this progression to check network paths and HTTPS separately.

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

**Command notes**

- `ss -ltnp 'sport = :18090'` shows listening (`-l`) TCP (`-t`) sockets with numeric (`-n`) addresses and ports and process details (`-p`). The filter selects local source port `18090`; `sudo` helps expose process ownership. Use it to identify who owns a port and where they listen.
- `python3 -m http.server 18090` runs the standard-library server as a module on that port. `--bind 127.0.0.1` limits it to loopback and `--directory` selects the files it serves. `> LOG 2>&1 &` writes output and errors to a log and backgrounds the command; `$!` supplies the PID. Use a local fixture to verify a client request without opening a firewall port.
- `kill -0 PID` checks whether a process exists and can be signaled without delivering a signal; `2>/dev/null` hides the diagnostic. `curl -i --max-time 3 URL` includes response headers alongside the body and limits the request to three seconds. `kill -TERM` and `wait` clean up the fixture after the local check.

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

**Command notes**

- `ssh -o ConnectTimeout=5 -i KEY USER@HOST "hostname; id"` sends a remote command. `-o` passes an SSH setting; `ConnectTimeout=5` bounds connection and initial SSH negotiation to five seconds. `-i` selects the key. The quoted text runs on the remote server: `hostname` confirms the host and `id` confirms the login identity. Use this as a quick SSH path check before automating host work.

If it fails, repeat with `ssh -v` to see the connection and authentication stages. On the VM check the listener and service or socket evidence:

```bash
sudo ss -ltnp 'sport = :22'
systemctl status ssh.service ssh.socket --no-pager
sudo journalctl -u ssh.service -n 15 --no-pager
```

**Command notes**

- `ss -ltnp 'sport = :22'` checks who owns local TCP port `22`. `systemctl status ssh.service ssh.socket --no-pager` checks both the service and activation socket in one summary. Ubuntu can use socket activation; look at both when SSH behaves unexpectedly.
- `journalctl -u ssh.service -n 15 --no-pager` prints the latest fifteen SSH service messages. Use them to correlate accepted connections or authentication failures with the client error.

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

**Command notes**

- `date -u '+%Y-%m-%dT%H:%M:%SZ'` prints the timestamp in UTC (`-u`). The format expands year, month, day, hour, minute and second; `T` and `Z` are literal separators. `hostname` labels the evidence by machine.
- `uptime`, `free -h`, `df -h /` and `df -i /` record load, memory, disk blocks and inodes. `ss -ltnp | head -n 12` captures up to twelve socket output lines, including its header. `{ ...; }` groups the outputs so `tee` shows and writes one report. Use this as the first snapshot for an incident timeline.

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

**Command notes**

- `test -e PATH` checks whether the unit path exists. `&&` prints a message only when that test succeeds. `getent passwd sre-m1-inv` checks for the account, and `|| true` makes an absent user an acceptable preflight outcome. `ss -ltnp 'sport = :18120'` checks whether something already owns the test port. Use these checks to avoid overwriting an existing service setup.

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

**Command notes**

- `useradd --system --user-group --no-create-home --home-dir /nonexistent --shell /usr/sbin/nologin` creates a system account with a same-name group, skips creating a home, sets a placeholder home path and prevents a normal login shell. The `if ! getent ...` condition creates it only if absent. Use a dedicated identity so a service gets only its intended file access.
- `install -d -m MODE -o OWNER -g GROUP PATH` creates a directory with explicit permissions and ownership. In the file-copy form, `install -m 0640 -o root -g sre-m1-inv SOURCE DEST` copies the generated config and sets permissions in the same step. `0755` permits general traversal and reading, `0750` restricts the config directory to its owner and group, and `0640` gives the group read access to the config file.
- `sudo -u sre-m1-inv test -r PATH` switches to the service identity (`-u`) and tests whether it can read the file (`-r`). A successful check is normally silent. Use this as the actual service account before declaring a permission fix complete.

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

**Command notes**

- `cat > FILE <<'PY'` writes the Python program exactly as provided. The application uses `/healthz` as a process-level check and `/readyz` to confirm the service can read its config. This demonstrates why readiness can fail while a listener is still running.
- `python3 -m py_compile FILE` runs the compiler module to catch syntax errors and may write a cache file under `__pycache__`. `install -m 0644 -o root -g root SOURCE DEST` copies the checked script into the deployment directory, makes it readable by the service account and reserves writing for root. Use both steps when staging a small service on a VM.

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

**Command notes**

- `sudo tee PATH >/dev/null <<'UNIT'` writes the unit file with elevated access. The here-document supplies the text, and redirecting standard output hides the echoed copy.
- `Type=exec` waits for successful execution. `User` and `Group` set the service identity. `WorkingDirectory` sets the starting directory. In `ExecStart`, Python `-u` uses unbuffered standard output and error so service logs appear promptly. `After=network.target` sets startup ordering. `NoNewPrivileges=true` blocks gaining additional privileges through execution and `PrivateTmp=true` gives the service private temporary directories. `WantedBy=multi-user.target` provides the target used if you later enable the unit for boot.
- `systemd-analyze verify FILE` checks the unit definition. `systemctl daemon-reload` has systemd reread unit definitions, and `systemctl start UNIT` launches this service. Use this order to verify and start a newly installed unit.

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

**Command notes**

- `systemctl is-active UNIT` gives a status and exit code for systemd's active state. `systemctl show -p User -p Group -p MainPID` identifies the service identity and live PID. `ss -ltnp` identifies the socket and owner, and `stat -c` records the config mode and identity. Use them as known-good evidence before making a change.
- `curl --fail-with-body -sS -i --max-time 3 URL` returns a failure status for HTTP errors while keeping the response body, suppresses progress (`-s`) while showing transfer errors (`-S`), includes response headers (`-i`) and bounds the transfer at three seconds. `printf '\n'` separates responses and `tee` saves the combined evidence. Probe both endpoints to validate process health and readiness.

### C. Reproduce, diagnose and repair the incident

Simulate a configuration sync that makes the configuration readable only by root. Change only the file created by this demo.

```bash
FAULT_UTC=$(date -u '+%Y-%m-%dT%H:%M:%SZ')
printf '%s\n' "$FAULT_UTC" | tee "$LAB/evidence/fault-utc.txt"
sudo chmod 0600 /etc/sre-m1-inventory/message.txt
curl -si --max-time 3 http://127.0.0.1:18120/healthz
curl -si --max-time 3 http://127.0.0.1:18120/readyz
```

**Command notes**

- `FAULT_UTC=$(date -u ...)` captures the start time and `printf '%s\n' ... | tee FILE` records it in the evidence directory. Use a UTC timestamp so the log and service evidence can be correlated.
- `sudo chmod 0600 FILE` removes access from the service group because the file belongs to root. `curl -si --max-time 3 URL` suppresses progress and transfer error text (`-s`), includes headers (`-i`), and limits the request to three seconds. With no `--fail`, curl can display HTTP `503` as a normal completed HTTP transfer. Use both status lines to reproduce and classify the incident.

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

**Command notes**

- `systemctl show ... -p ActiveState` and `ss -ltnp` show whether the unit and socket survived the fault. `journalctl -u UNIT -n 20 --no-pager -o short-iso-precise` scopes to the unit, keeps twenty lines, prints directly and formats timestamps in ISO style with microsecond precision. `tee` keeps the log excerpt. Use matching timestamps to tie the HTTP error to the service event.
- `sudo namei -l PATH` shows permissions along the path and `sudo stat -c FORMAT` shows the final file mode and ownership. `sudo -u ... test -r PATH || printf ...` checks access as the service identity and prints a message only on failure. These checks distinguish service-account access from administrator access.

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

**Command notes**

- `chown root:sre-m1-inv FILE` restores the owner and service group. `chmod 0640` restores group read access. `sudo -u ... test -r` verifies that the account can read the change. Use the smallest owner and mode correction supported by the evidence.
- `for i in 1 2 3` repeats the readiness check. `curl -fsS` fails on HTTP errors (`-f`), hides progress (`-s`), and displays errors (`-S`). `--max-time 3` bounds each call; `|| break` stops the loop on the first failure. `systemctl show -p MainPID -p ActiveState` lets you compare the process before and after, and `date -u ... | tee` captures recovery time. Use all three successful responses as recovery evidence.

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

**Command notes**

- `systemctl stop UNIT` releases the app listener. `python3 -m http.server 18120 --bind 127.0.0.1 --directory PATH` deliberately takes the same local port. The log redirection captures both output streams, `&` starts it in the background, and `$!` records its PID. Use this fixture to reproduce a port collision.
- `sleep 1` gives the fixture time to bind. `ps -p PID -o pid,user,args` identifies the process; `ss -ltnp 'sport = :18120'` identifies the actual port owner. Check both before starting the app against the busy socket.

When `ss` shows that the temporary process owns the port, start the API and inspect its service state. The failure can appear just after the start command returns.

```bash
sudo systemctl start sre-m1-inventory.service
sleep 1
systemctl status sre-m1-inventory.service --no-pager
sudo journalctl -u sre-m1-inventory.service -n 15 --no-pager
```

**Command notes**

- `systemctl start UNIT` tries to start the app while the test listener owns its port. `sleep 1` gives Python time to attempt the bind. `systemctl status --no-pager` shows recent unit state, and `journalctl -u UNIT -n 15 --no-pager` prints the unit's latest fifteen messages. Use journal evidence to confirm a startup fault such as an occupied socket.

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

**Command notes**

- `ps -p PID -o pid,user,args` verifies the blocker identity before `kill -TERM PID` sends the termination request. `wait ... || true` collects the child exit status. `systemctl reset-failed UNIT` clears the failed state and start-rate counter, then `systemctl start` attempts a clean start. Use this after removing the cause of a failed start.
- `curl -fsS --retry 5 --retry-delay 1 --retry-connrefused --max-time 3 URL` allows up to five retries after the initial attempt, waits one second between retries, treats connection refusal as retryable and applies a three-second transfer limit per attempt. Use bounded retries when testing readiness during startup. `-f`, `-s` and `-S` keep the success check strict and errors visible.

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

**Command notes**

- `systemctl stop UNIT` stops the lab service before you remove its files. `rm --` removes only the named unit, code and configuration files. `systemctl daemon-reload` updates systemd after unit removal. `rmdir --` removes only empty directories, and `ss -ltnp 'sport = :18120'` verifies the listener is gone. Use this order to retire a scoped lab service.
- `sudo userdel sre-m1-inv` removes the dedicated account if it belongs only to this lab. `getent group sre-m1-inv` checks whether the group still resolves. If the group is empty and lab-only, `sudo groupdel sre-m1-inv` removes it. Use these checks before removing a service identity shared by other workloads.

If you created `sre-m1-inv` solely for this lab and no other exercise uses it, remove it with `sudo userdel sre-m1-inv`. Check `getent group sre-m1-inv` and remove an empty lab-only group if it remains. Keep your SSH setup and installed tools for later modules.

[systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) · [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
