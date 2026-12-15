# Module 3 - Oracle SQL and Application Connectivity Troubleshooting

**Platform:** Ubuntu Server 24.04 LTS x86-64 on EC2 `t2.medium`, with a 30 GiB gp3 root volume for the lab.  
**Outcome:** Start Oracle Database Free in Docker, validate a real schema, and diagnose connection, transaction and application-pool problems.

## Prepare the environment

Use a fresh EC2 VM or an existing course VM with enough memory and disk space. Select the official Canonical Ubuntu Server 24.04 x86-64 AMI when launching a new instance. Keep the approved SSH access rule and allow outbound HTTPS to Ubuntu repositories, Docker’s repository, Docker Hub and PyPI. Keep inbound TCP `1521` and `11521` closed in the security group. All database traffic in the guide stays on the VM.

| Client location | Host | Port | Service |
| --- | --- | --- | --- |
| Python or `nc` on the EC2 host | `127.0.0.1` | `11521` | `FREEPDB1` |
| SQL*Plus inside the Oracle container | `127.0.0.1` | `1521` | `FREEPDB1` |

Run Bash commands as the regular SSH user on EC2. Use `sudo` for Docker and the package setup. SQL blocks run at a `SQL>` prompt. `EXIT` takes you back to Bash. Each setup block creates its own prerequisites. Module 1 and 2 are optional.

```bash
. /etc/os-release
printf '%s\n' "$PRETTY_NAME"
uname -m
free -h
df -h /
LAB="$HOME/sre-module3"
umask 077
mkdir -p "$LAB"/{sql,logs,evidence}
```

**Command notes**

- `. /etc/os-release` loads distribution variables into the current shell. `printf '%s\n' "$PRETTY_NAME"` prints the OS label and `uname -m` prints architecture. `free -h` shows memory and `df -h /` shows space on the root filesystem; `-h` uses human-readable units. Use these to check host compatibility and capacity before deploying a database.
- `LAB=...` sets the workspace path, `umask 077` masks group and other permission bits on new files, and `mkdir -p` creates missing parents. Brace expansion supplies `sql`, `logs` and `evidence`. Use this setup to keep local lab and incident files in known paths.

Check for Ubuntu 24.04, `x86_64`, approximately 4 GiB RAM at the instance level, and at least 12 GiB of **currently available** filesystem space before pulling. The 30 GiB root volume leaves room for the extracted image, database files and lab evidence. Shut down unrelated memory-heavy lab processes first if the VM is busy. `t2.medium` has burstable CPU, so allow time for the initial database start.

[AWS general-purpose instance specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html) · [Oracle Database Free limits](https://docs.oracle.com/en/database/oracle/oracle-database/26/xeinl/licensing-restrictions.html)

### Install Docker Engine and the host tools

Install the current Ubuntu 24.04 packages from the signed Ubuntu and Docker APT repositories. If Docker Engine 28 or later is already installed and working, use it and skip the repository and Engine installation block. If the VM already uses Ubuntu's `docker.io` or a separately installed `containerd`, keep that runtime or use a fresh VM. Avoid replacing an Engine that already hosts other labs.

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl netcat-openbsd python3 python3-venv
```

**Command notes**

- `sudo apt-get update` refreshes Ubuntu's package indexes. `sudo apt-get install -y` installs the packages and answers yes to confirmation prompts. `ca-certificates` supplies trust roots, `curl` downloads or checks endpoints, `netcat-openbsd` supplies `nc` for TCP probes, and `python3-venv` supports an isolated Python environment. Use this step when preparing the lab VM.

Run this block only when Docker is absent on the fresh VM.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl --fail --silent --show-error --location \
  https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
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
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```

**Command notes**

- `install -m 0755 -d PATH` creates the keyring directory (`-d`) with a specified mode (`-m`). `curl --fail --silent --show-error --location ... -o FILE` fails on HTTP errors, hides progress, shows errors, follows redirects and writes to the designated path. `chmod a+r` makes the public signing key readable to all users, including APT's unprivileged helper.
- `sudo tee PATH >/dev/null <<'APT'` writes the repository definition as root from a literal here-document and suppresses the echoed copy. `Types: deb` selects binary packages; `URIs`, `Suites`, `Components` and `Architectures` scope the source to Docker stable for Noble amd64. `Signed-By` ties verification to that key file.
- The second `apt-get update` fetches the new indexes and `install -y` installs the Engine, CLI and container runtime. Use this procedure on a fresh VM without a working Docker installation.

```bash
sudo systemctl enable --now docker
sudo docker version | tee "$LAB/evidence/docker-version.txt"
dpkg-query -W -f='${binary:Package}\t${Version}\n' \
  ca-certificates curl netcat-openbsd python3 python3-venv \
  > "$LAB/evidence/host-packages.tsv"
```

**Command notes**

- `systemctl enable --now docker` enables startup at boot and starts Docker now. `docker version` checks the client and daemon; `tee` shows and saves the output. `dpkg-query -W -f=...` lists the selected packages using a tab-separated format, and `>` writes the manifest. Use the two version records to compare lab hosts.

The stable repository supplies a Docker version for Noble. Record the actual Engine and client versions rather than installing from a floating shell script. Docker 28 or later avoids the documented older localhost port-publishing issue on hosts sharing a layer-2 segment.

[Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) · [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

### Pull and start the Oracle Database Free container

Use the community-maintained `gvenzl/oracle-free:23.26.4-slim-faststart` image. This versioned build includes Oracle Database Free, a prebuilt database, SQL*Plus and the default `FREEPDB1` service. The `ORACLE_RANDOM_PASSWORD` setting generates an administrator password on initialization. Docker logs can contain that password. Keep those raw logs private and use a separate lab schema for application work.

```bash
sudo docker ps -a --filter name='^/sre-m3-oracle$'
sudo ss -ltn 'sport = :11521'
```

**Command notes**

- `docker ps -a` lists containers in all states. `--filter name='^/sre-m3-oracle$'` matches the exact lab name using Docker's slash-prefixed name. `ss -ltn 'sport = :11521'` checks listening TCP sockets with numeric output and filters the local port. Use these checks to detect a prior lab run or a port conflict before creating a container.

Proceed with new container creation only if both results show no matching entries. If an existing `sre-m3-oracle` belongs to this lab, run `sudo docker start sre-m3-oracle` and continue with readiness. Choose a free port consistently across all host-side examples if there is a conflict.

```bash
IMAGE='gvenzl/oracle-free:23.26.4-slim-faststart'
sudo docker pull --platform linux/amd64 "$IMAGE"
sudo docker image inspect --format '{{index .RepoDigests 0}}' "$IMAGE" \
  | tee "$LAB/evidence/oracle-image.txt"
sudo docker volume create sre-m3-oradata
sudo docker run -d --name sre-m3-oracle --platform linux/amd64 \
  --shm-size=1g \
  --publish 127.0.0.1:11521:1521 \
  --mount type=volume,source=sre-m3-oradata,target=/opt/oracle/oradata \
  --env ORACLE_RANDOM_PASSWORD=true \
  --health-cmd=healthcheck.sh --health-interval=10s \
  --health-timeout=5s --health-start-period=2m --health-retries=12 \
  "$IMAGE"
```

**Command notes**

- `docker pull --platform linux/amd64` fetches the x86-64 variant of the pinned tag. `docker image inspect --format '{{index .RepoDigests 0}}'` prints the first repository digest using a Go template, and `tee` saves it. Use the digest as evidence of the image retrieved.
- `docker volume create` prepares named storage. `docker run -d` starts the container in the background; `--name` sets its name, and `--platform` selects the architecture. `--shm-size=1g` sets the shared-memory filesystem size. `--publish 127.0.0.1:11521:1521` binds host port 11521 only to loopback and forwards it to TCP 1521 in the container.
- `--mount type=volume,source=...,target=...` mounts persistent data at Oracle's data path. `--env ORACLE_RANDOM_PASSWORD=true` asks the image to generate the administrator password at initialization. Use separate credentials for the application account and keep the raw startup log private.
- `--health-cmd` runs the image's readiness script; `--health-interval=10s` sets the check interval, `--health-timeout=5s` bounds each check, `--health-start-period=2m` allows a startup grace period, and `--health-retries=12` sets the consecutive failure threshold. Use health plus a real SQL login to confirm that startup is usable.

`--shm-size` increases the container's shared-memory filesystem limit. The named volume preserves Oracle data across container replacement. The publish rule maps host TCP `11521` to the container listener on `1521` and binds to loopback.

```bash
for i in $(seq 1 60); do
  state=$(sudo docker inspect --format '{{.State.Status}}/{{.State.Health.Status}}' sre-m3-oracle) || break
  case "$state" in
    running/healthy) break ;;
exited/?*|dead/?*) break ;;
  esac
  sleep 5
done
sudo docker inspect --format '{{.State.Status}}/{{.State.Health.Status}}' sre-m3-oracle
sudo docker port sre-m3-oracle 1521/tcp
nc -vz -w 3 127.0.0.1 11521
sudo docker exec sre-m3-oracle lsnrctl services
```

**Command notes**

- `seq 1 60` produces a bounded loop. `docker inspect --format` reads the state and health fields. The `case` pattern exits early for healthy, exited or dead states. `|| break` ends polling if inspect fails, and `sleep 5` spaces checks.
- `docker port ... 1521/tcp` displays Docker's publish mapping. `nc -vz -w 3 HOST PORT` enables verbose output (`-v`), tests connection establishment without sending application data (`-z`), and uses a three-second timeout (`-w`). Use it to isolate TCP reachability.
- `docker exec ... lsnrctl services` runs Oracle's listener utility in the existing container to list registered services. For startup triage, `docker logs --tail 100` shows the last 100 log lines and `docker inspect --format '{{.State.OOMKilled}}'` reports whether an out-of-memory kill was recorded. Use these to separate a container failure from a service registration issue.

Expect `running/healthy`, `127.0.0.1:11521`, a successful TCP check, and `FREEPDB1` in the registered services. If startup is still in progress, repeat the wait block. For an exited or unhealthy container, inspect `sudo docker logs --tail 100 sre-m3-oracle` privately, then check `free -h`, `df -h /`, and `sudo docker inspect --format '{{.State.OOMKilled}}' sre-m3-oracle`. A TCP check proves the port accepts connections. The SQL login verifies the service and authentication.

[Versioned Oracle Free image tag](https://hub.docker.com/r/gvenzl/oracle-free/tags?page=2) · [Image environment variables and health probe](https://github.com/gvenzl/oci-oracle-free)

### Create the application schema and sample rows

Use local OS authentication inside the container for one-time administrative work.

```bash
sudo docker exec -it --user oracle sre-m3-oracle sqlplus -L / as sysdba
```

**Command notes**

- `docker exec -it` runs a command inside the existing container, keeping stdin open (`-i`) and allocating a terminal (`-t`). `--user oracle` chooses the container OS identity. SQL*Plus `-L` tries login once, and `/ as sysdba` requests local OS-authenticated administration. Use this for authorized setup and PDB diagnostics.

At `SQL>`, verify the PDB context before creating its local user.

```sql
SHOW PDBS
ALTER SESSION SET CONTAINER = FREEPDB1;
SELECT username FROM dba_users WHERE username = 'SRE_LAB';
```

**Command notes**

- SQL*Plus `SHOW PDBS` lists visible PDBs and their open modes. `ALTER SESSION SET CONTAINER = FREEPDB1` switches only the current privileged session. `SELECT ... FROM dba_users WHERE ...` looks up a specific schema account in that context. Verify the target before issuing account changes.

If the account doesn't exist, copy the next block. Enter a lab-only password of 12–24 ASCII letters and digits with uppercase, lowercase and numbers. Save it securely for the later prompts. On a rerun, skip the user creation if the account already exists.

```sql
ACCEPT lab_password CHAR PROMPT 'New SRE_LAB password: ' HIDE
SET VERIFY OFF
CREATE USER sre_lab IDENTIFIED BY "&lab_password"
    DEFAULT TABLESPACE users QUOTA 10M ON users;
GRANT CREATE SESSION, CREATE TABLE TO sre_lab;
UNDEFINE lab_password
```

**Command notes**

- SQL*Plus `ACCEPT ... CHAR PROMPT ... HIDE` reads a text value with a custom prompt and suppresses keyboard echo. `SET VERIFY OFF` stops SQL*Plus from printing the pre- and post-substitution SQL. `&lab_password` substitutes the prompted value. `UNDEFINE` clears the SQL*Plus variable when finished.
- `CREATE USER ... IDENTIFIED BY` creates the local account, chooses the `USERS` default tablespace, and sets a `10M` quota there. `GRANT CREATE SESSION, CREATE TABLE` allows login and fixture creation. Apply the equivalent least-privilege grants appropriate to the application. `EXIT` closes SQL*Plus to return to Bash.

`CREATE SESSION` enables login. `CREATE TABLE` permits a fixture table within the assigned quota. Type `EXIT` before opening the lab-user session from Bash. Enter the password at the prompt.

```bash
sudo docker exec -it sre-m3-oracle sqlplus -L sre_lab@//127.0.0.1:1521/FREEPDB1
```

**Command notes**

- `docker exec -it` starts an interactive client inside the running container and `sqlplus -L` limits login attempts. In `sre_lab@//127.0.0.1:1521/FREEPDB1`, the part before `@` is the schema login, `127.0.0.1:1521` is the listener from inside the container, and `FREEPDB1` is the requested service. Use a real application identity to distinguish connectivity from authentication errors.

Run this block once in a fresh schema. If the table already exists, inspect the current rows first and use the existing baseline if it matches.

```sql
SHOW USER
SHOW CON_NAME
CREATE TABLE inventory (
    item_id NUMBER PRIMARY KEY,
    item_name VARCHAR2(40) NOT NULL,
    quantity NUMBER NOT NULL CHECK (quantity >= 0)
);
INSERT INTO inventory VALUES (1, 'adapter', 12);
INSERT INTO inventory VALUES (2, 'cable', 7);
COMMIT;
SELECT item_id, item_name, quantity FROM inventory ORDER BY item_id;
```

**Command notes**

- SQL*Plus `SHOW USER` and `SHOW CON_NAME` confirm the connected account and database container. `CREATE TABLE` defines a unique primary key, a required `VARCHAR2` name and a required numeric quantity with a nonnegative `CHECK`. Use these constraints to make the lab data predictable.
- `INSERT INTO ... VALUES` creates the two rows, `COMMIT` saves those inserts, and `SELECT ... ORDER BY item_id` reads them in primary-key order. Use the same repeatable query to validate schema and baseline data before an incident test.

Expect `SRE_LAB`, `FREEPDB1`, `adapter=12` and `cable=7`. SQL*Plus comes with the container. The EC2 host uses Docker to run it.

[Oracle SQL*Plus user guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqpug/) · [Oracle multitenant architecture](https://docs.oracle.com/en/database/oracle/oracle-database/26/multi/overview-of-the-multitenant-architecture.html)

## Topics and mini exercises

These exercises expect the container, PDB and rows from setup. Reopen the application SQL session with the `sqlplus -L sre_lab@...` Docker command above whenever an exercise begins at `SQL>`. On a new Bash connection, set `LAB="$HOME/sre-module3"` again.

### 1. Database connectivity architecture and application communication

An application resolves the configured host, opens TCP to a listener, selects a database service, authenticates, and runs SQL. In production this makes the application host or pod the useful first vantage point.

```bash
sudo docker port sre-m3-oracle 1521/tcp
nc -vz -w 3 127.0.0.1 11521
```

**Command notes**

- `docker port ... 1521/tcp` reports the host mapping for the container's listener port. `nc -vz -w 3` performs a verbose TCP connection probe without application data and bounds the wait to three seconds. Use this from the EC2 host before trying an Oracle login through the published port.

Confirm the mapped host port and compare the TCP result with the already-verified SQL query. A green port check tests an earlier stage than the login and query.

### 2. Oracle database concepts for production support

The database stores data and metadata. The Oracle instance is the memory and processes that provide access. The `FREE` container database hosts `FREEPDB1`, which contains the lab schema. In production, check PDB and schema on reports of missing tables.

```sql
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') AS pdb,
       SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') AS schema_name
FROM dual;
```

**Command notes**

- `SYS_CONTEXT('USERENV', 'CON_NAME')` gives the session's container name. `CURRENT_SCHEMA` gives the schema used for resolving unqualified names. `AS` labels the output column, and `FROM dual` evaluates these expressions once. Use this check when an expected table or schema appears missing.

Expect `FREEPDB1` and `SRE_LAB`. [Oracle SYS_CONTEXT](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/SYS_CONTEXT.html)

### 3. Connection strings, listener, service names, ports and authentication

Easy Connect uses `host:port/service`. A Java Thin client running on EC2 can use `jdbc:oracle:thin:@//127.0.0.1:11521/FREEPDB1`. After a configuration rollout, compare the exact host, port and service requested with the listener.

```bash
sudo docker exec sre-m3-oracle lsnrctl services
sudo docker exec -it sre-m3-oracle sqlplus -L sre_lab@//127.0.0.1:1521/FREEPDB1
```

**Command notes**

- `lsnrctl services` checks service registrations; `sqlplus -L ...` attempts a login to the specific service. `docker exec -it` supplies the SQL client with an interactive terminal; the listener command does not require one. Run them in this order when a destination port responds but a service request fails.

Enter the lab password. A registered service lets the listener route requests and successful authentication opens a session. Type `EXIT` before the next Bash block. [Oracle Easy Connect](https://docs.oracle.com/en/database/oracle/oracle-database/26/netag/understanding-easy-connect-naming-method.html)

### 4. Basic SQL for validating availability and application data

A minimal `DUAL` query verifies SQL execution. A selective query checks actual application data. In production both are useful when a service reports healthy transport but application requests are failing.

```sql
SELECT 1 AS sql_ok FROM dual;
SELECT COUNT(*) AS item_count FROM inventory;
SELECT item_name, quantity FROM inventory WHERE item_id = 1;
```

**Command notes**

- `SELECT 1 ... FROM dual` checks basic SQL execution. `COUNT(*)` counts rows in the target table, and `WHERE item_id = 1` reads only the known record. `AS` names results for easy review. Use targeted checks to distinguish a reachable database from a broken application schema or missing data.

Expect `1`, `2`, and `adapter, 12`. Prefer narrow, read-only checks on production data.

### 5. Sessions, locks and blocking

A session tracks database work. An uncommitted update can hold a row lock and make another writer wait even when connectivity and reads are healthy.

Open two application SQL sessions using the setup command. In session A, execute the update and leave the session open.

```sql
UPDATE inventory SET quantity = 13 WHERE item_id = 1;
```

**Command notes**

- `UPDATE inventory SET quantity = 13 WHERE item_id = 1` changes one identified row in the current transaction and holds its write lock until the transaction ends. Leaving it open creates the blocker for the second session. In production, inspect transaction scope when writers start waiting.

In session B, execute:

```sql
SELECT quantity FROM inventory WHERE item_id = 1;
SELECT quantity FROM inventory WHERE item_id = 1 FOR UPDATE NOWAIT;
```

**Command notes**

- A plain `SELECT ... WHERE...` reads the committed value visible to session B. `FOR UPDATE` requests a row lock, and `NOWAIT` fails promptly if that lock is held. In the optional bounded check, `WAIT 15` waits up to 15 seconds for the row. Use a controlled wait to distinguish lock contention from a connection failure.

The first statement reads the committed `12`. The second should return a lock conflict, typically `ORA-00054`. To observe a bounded active wait, rerun the locking query with `WAIT 15` in place of `NOWAIT`. While it waits, use the setup's administrative login in a third terminal and run:

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
SELECT sid, serial#, event, blocking_session
FROM v$session
WHERE username = 'SRE_LAB' AND blocking_session IS NOT NULL;
```

**Command notes**

- `ALTER SESSION SET CONTAINER` selects the PDB for diagnosis. `v$session` exposes live session state. `SID` and `SERIAL#` identify a session, `EVENT` reports the current or last wait, and `BLOCKING_SESSION` identifies the blocker when available. `WHERE ... AND ... IS NOT NULL` narrows to the lab's waiting sessions. Use as authorized DBA evidence, then `ROLLBACK` in each relevant test session to release locks and undo uncommitted changes.

After the test, run `ROLLBACK;` in A. Retry the locking query in B, then run `ROLLBACK;` there as well. Exit both sessions. [Oracle data concurrency and consistency](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/data-concurrency-and-consistency.html)

### 6. Common database errors and connection failure symptoms

A TCP error points at transport or the listener endpoint. A service registration or credential error signals a later stage. In an incident, collect the exact code and the point where it occurred.

```bash
nc -vz -w 3 127.0.0.1 11521
sudo ss -ltn 'sport = :11522'
nc -vz -w 3 127.0.0.1 11522
sudo docker exec -it sre-m3-oracle sqlplus -L sre_lab@//127.0.0.1:1521/NO_SUCH_SERVICE
```

**Command notes**

- `nc -vz -w 3` compares a reachable host port with an alternate port; `ss -ltn 'sport = :11522'` confirms whether the alternate port is listening. Use the controls to separate a refused TCP connection from a response from Oracle.
- The `sqlplus -L` login keeps the real listener port and changes only the requested service to `NO_SUCH_SERVICE`. The resulting Oracle error confirms the request reached the listener. Use a known-good port and one changed parameter when testing a connectivity hypothesis.

Use `11522` for this test only if it is unused. Expect a refused connection there and a registration error such as `ORA-12514` for `NO_SUCH_SERVICE`. Enter the lab password if prompted. To see an authentication error, connect to the correct service and deliberately enter a wrong password once. Expect `ORA-01017` or equivalent. Repeated attempts can lock an account.

[ORA-12514](https://docs.oracle.com/en/error-help/db/ora-12514/) · [ORA-01017](https://docs.oracle.com/en/error-help/db/ora-01017/)

### 7. Connection pool exhaustion and timeouts

A pool bounds and reuses database connections. Track network connect time, pool acquisition time and query time independently. In production, a slot can be held by a slow request even when a separate client can still connect.

Run `--hold-slot` in the final demo. It checks out the sole connection and attempts a second acquisition. Observe the error code, a busy slot count of one, and how long the retry waited. In production, compare pool wait and busy metrics with database sessions before changing pool size. [python-oracledb pool API](https://python-oracledb.readthedocs.io/en/stable/api_manual/connection_pool.html)

### 8. Slow query symptoms and execution plan awareness

An execution plan describes access paths, joins and estimated work. Compare the query, elapsed time, waits and plan. An estimated plan from `EXPLAIN PLAN` can differ from the actual cursor plan.

```sql
SET LINESIZE 120
EXPLAIN PLAN FOR SELECT quantity FROM inventory WHERE item_id = 1;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
EXPLAIN PLAN FOR SELECT SUM(quantity) FROM inventory;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

**Command notes**

- SQL*Plus `SET LINESIZE 120` widens output. `EXPLAIN PLAN FOR SELECT ...` records the estimated execution plan without running the statement, and `TABLE(DBMS_XPLAN.DISPLAY)` exposes the saved plan as queryable rows. `SUM(quantity)` chooses an aggregate to compare with a selective primary-key lookup. Use estimated plans to discuss access paths and separately corroborate real runtime behavior.

Compare predicates, estimates and access paths. The primary-key lookup may use an index, and the aggregate may scan the table. This fixture illustrates plan reading with two rows. [Generating and displaying Oracle execution plans](https://docs.oracle.com/en/database/oracle/oracle-database/26/tgsql/generating-and-displaying-execution-plans.html)

### 9. Transactions, commit and rollback

`COMMIT` makes changes durable and visible to new reads in other sessions. `ROLLBACK` discards uncommitted changes. In production, an application can show success but leave records unavailable to other sessions if its transaction is left open.

```sql
UPDATE inventory SET quantity = 13 WHERE item_id = 1;
SELECT quantity FROM inventory WHERE item_id = 1;
ROLLBACK;
SELECT quantity FROM inventory WHERE item_id = 1;
UPDATE inventory SET quantity = 13 WHERE item_id = 1;
COMMIT;
SELECT quantity FROM inventory WHERE item_id = 1;
UPDATE inventory SET quantity = 12 WHERE item_id = 1;
COMMIT;
```

**Command notes**

- `UPDATE ... WHERE item_id = 1` changes only the seeded record. `SELECT` verifies the value seen by the current session. `ROLLBACK` discards uncommitted changes, while `COMMIT` makes the transaction durable and visible to subsequent reads elsewhere. The final update and commit restore `12`. Use this sequence to explain why a second connection may still see old data.

Expect `13`, `12`, and the committed `13` before the final block restores the baseline. [Oracle COMMIT](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/COMMIT.html)

### 10. Application logs and database evidence

Use UTC timestamps, request identifiers and error stages to group symptoms before changing anything. In production, pair application evidence with targeted listener, session or query details.

```bash
cat > "$LAB/logs/sample-app.log" <<'LOG'
2026-01-01T08:03:01Z req=inventory-a stage=connect error=ORA-01017
2026-01-01T08:04:01Z req=inventory-b stage=connect error=TCP_TIMEOUT
2026-01-01T08:05:01Z req=inventory-c stage=pool_acquire error=POOL_TIMEOUT
LOG
grep -E 'ORA-01017|TCP_TIMEOUT|POOL_TIMEOUT' "$LAB/logs/sample-app.log"
```

**Command notes**

- `cat > FILE <<'LOG'` writes the literal sample log. `grep -E` selects extended regular expressions, so `|` inside the quoted pattern means any of the listed symptoms. Use this to pull a small relevant log sample by error code or failing stage.

For `inventory-a`, verify account and credential configuration. For `inventory-b`, check the application’s network path. For `inventory-c`, correlate pool usage and active sessions.

### 11. Evidence collection and escalation to DBA teams

Include UTC start time, impact, application and service, error code, recent change, test result and the specific DBA check needed. For blocking, include waiter and blocker SIDs when available. For the pool case, include acquire latency, busy slots and maximum size.

```bash
{
  printf 'captured=%s\n' "$(date -u -Is)"
  sudo docker inspect --format 'container={{.State.Status}} health={{.State.Health.Status}}' sre-m3-oracle
  sudo docker port sre-m3-oracle 1521/tcp
  nc -vz -w 3 127.0.0.1 11521 2>&1
} | tee "$LAB/evidence/connectivity-baseline.txt"
```

**Command notes**

- `date -u -Is` generates an ISO 8601 UTC timestamp for `printf`. `docker inspect --format` reports state and health fields; `docker port` records the mapped listener; `nc -vz -w 3` probes it. `2>&1` merges netcat diagnostics into the report stream.
- Braces group the commands and `tee` displays and stores the collected baseline. Use it as a matched snapshot when escalating an Oracle connectivity incident.

Create a short escalation note using the report and one incident from this guide. Leave passwords and raw startup logs out of it.

## End-to-end demo - inventory application connectivity

A Python inventory probe connects from the EC2 host to the mapped Oracle listener. Establish a healthy query, reproduce a wrong service and an exhausted pool, then verify recovery. Use the Docker setup and `SRE_LAB` schema created earlier.

### A. Install the pinned Python dependency and build the probe

```bash
python3 -m venv "$LAB/.venv"
"$LAB/.venv/bin/python" -m pip install --only-binary=:all: 'oracledb==26.2.0'
"$LAB/.venv/bin/python" -m pip freeze > "$LAB/evidence/python-packages.txt"
```

**Command notes**

- `python3 -m venv PATH` creates an isolated environment. Calling its `bin/python` explicitly selects that environment. `-m pip install --only-binary=:all: 'oracledb==26.2.0'` pins the driver and accepts only wheels for the driver and dependencies. This avoids silently building from source on the EC2 lab host.
- `pip freeze > FILE` records resolved versions for comparison or reproduction. Use a separate environment and dependency record when a production check depends on a particular client driver.

Thin mode connects directly and the release supplies a wheel for CPython 3.12 on Linux x86-64. The package report records exact resolved dependencies. Use an interactive SSH session so `getpass` can read a hidden password.

```bash
cat > "$LAB/inventory_probe.py" <<'PY'
import argparse
from datetime import datetime, timezone
from getpass import getpass
import json
from time import monotonic
from uuid import uuid4

import oracledb


def event(run_id, stage, **fields):
    print(json.dumps({
        "utc": datetime.now(timezone.utc).isoformat(timespec="seconds"),
        "run_id": run_id,
        "stage": stage,
        **fields,
    }), flush=True)


def error_code(exc):
    detail = exc.args[0] if exc.args else None
    return getattr(detail, "full_code", None) or type(exc).__name__


def main():
    parser = argparse.ArgumentParser(description="Read the lab inventory")
    parser.add_argument("--service", default="FREEPDB1")
    parser.add_argument("--hold-slot", action="store_true")
    args = parser.parse_args()
    run_id = uuid4().hex[:10]
    password = getpass("SRE_LAB password: ")
    dsn = f"127.0.0.1:11521/{args.service}"
    stage = "pool_create"
    pool = None
    try:
        pool = oracledb.create_pool(
            user="sre_lab", password=password, dsn=dsn,
            min=0, max=1, increment=1,
            getmode=oracledb.POOL_GETMODE_TIMEDWAIT,
            wait_timeout=1000, tcp_connect_timeout=3, retry_count=0,
        )
        stage = "connect_or_acquire"
        with pool.acquire() as connection:
            if args.hold_slot:
                started = monotonic()
                try:
                    with pool.acquire():
                        event(run_id, "pool_acquire", result="unexpected_extra_slot")
                        return 1
                except oracledb.Error as exc:
                    code = error_code(exc)
                    event(run_id, "pool_acquire", code=code, busy=pool.busy,
                          maximum=pool.max, elapsed_ms=round((monotonic() - started) * 1000))
                    return 3 if code in {"DPY-4005", "ORA-24459"} else 1

            stage = "query"
            connection.call_timeout = 3000
            with connection.cursor() as cursor:
                cursor.execute(
                    "select item_name, quantity from inventory where item_id = :id",
                    id=1,
                )
                row = cursor.fetchone()
            if row is None:
                event(run_id, stage, result="missing_fixture")
                return 1
            event(run_id, stage, result="ok", item=row[0], quantity=row[1])
            return 0
    except oracledb.Error as exc:
        event(run_id, stage, result="error", code=error_code(exc), service=args.service)
        return 1
    finally:
        if pool is not None:
            pool.close()


if __name__ == "__main__":
    raise SystemExit(main())
PY
"$LAB/.venv/bin/python" -m py_compile "$LAB/inventory_probe.py"
```

**Command notes**

- `cat > FILE <<'PY'` writes the probe literally. `python -m py_compile FILE` checks Python syntax without connecting to Oracle. Use syntax checks before running an operational script, then confirm connectivity separately.
- The probe uses `--service` to choose the listener service and `--hold-slot` to acquire the only connection before attempting another. `max=1` limits capacity, `POOL_GETMODE_TIMEDWAIT` and `wait_timeout=1000` bound the pool wait, `tcp_connect_timeout=3` bounds TCP establishment, and `call_timeout=3000` bounds an individual database round trip. The `:id` bind supplies data separately from SQL text. Use these stages to distinguish network, acquisition and query failures.

`min=0` defers connection creation until a slot is acquired. The bind argument passes the ID as data. Context managers return the acquired slot when the check exits, and `finally` closes the pool. The app records error codes without logging credentials.

[Versioned Python driver](https://pypi.org/project/oracledb/26.2.0/) · [python-oracledb 26.2 API](https://python-oracledb.readthedocs.io/en/v26.2.0/api_manual/module.html)

### B. Baseline, failure and recovery

Each invocation prompts for the same lab password. Bash `PIPESTATUS[0]` captures Python’s exit status while `tee` saves the JSON record.

```bash
"$LAB/.venv/bin/python" "$LAB/inventory_probe.py" | tee "$LAB/logs/baseline.jsonl"
printf 'baseline exit=%s\n' "${PIPESTATUS[0]}"
"$LAB/.venv/bin/python" "$LAB/inventory_probe.py" --service NO_SUCH_SERVICE \
  | tee "$LAB/logs/wrong-service.jsonl"
printf 'wrong-service exit=%s\n' "${PIPESTATUS[0]}"
nc -vz -w 3 127.0.0.1 11521
sudo docker exec sre-m3-oracle lsnrctl services
```

**Command notes**

- The first probe uses the default `FREEPDB1`; `--service NO_SUCH_SERVICE` changes only the service for the fault case. `tee` saves each JSON output. `${PIPESTATUS[0]}` reads Python's exit status from the immediately preceding pipeline, separately from `tee`'s result.
- `nc -vz -w 3` confirms host-side TCP still works. `docker exec ... lsnrctl services` verifies which services the listener knows. Use the three pieces together when the port is reachable but the configured service is rejected.

Expect exit `0` with `adapter, 12` and exit `1` with an Oracle or driver service error such as `DPY-6001`. TCP remains reachable. Compare the configured service against the listener listing.

```bash
"$LAB/.venv/bin/python" "$LAB/inventory_probe.py" --hold-slot \
  | tee "$LAB/logs/pool-timeout.jsonl"
printf 'pool-test exit=%s\n' "${PIPESTATUS[0]}"
"$LAB/.venv/bin/python" "$LAB/inventory_probe.py" | tee "$LAB/logs/recovery.jsonl"
printf 'recovery exit=%s\n' "${PIPESTATUS[0]}"
```

**Command notes**

- `--hold-slot` deliberately occupies the only connection and reports a pool acquisition failure separately from service routing. `tee` captures the structured log, and `${PIPESTATUS[0]}` records whether Python observed the expected fault. The next invocation uses a fresh pool and tests the baseline service. Use this pair to validate the expected error and verify normal operation afterward.

Expect exit `3` and roughly a one-second acquisition wait, with one busy slot and maximum one. The final run should return exit `0` and the baseline row. Record which error occurred at service selection and which occurred while waiting for a connection slot.

## Cleanup

```bash
sudo docker stop sre-m3-oracle
sudo docker ps -a --filter name='^/sre-m3-oracle$'
```

**Command notes**

- `docker stop sre-m3-oracle` requests an orderly container stop, and `docker ps -a --filter name=...` confirms its retained state. `docker start` resumes it. `docker rm` removes the stopped container, while `docker volume rm` deletes the named data volume and its contents. Use stop/start to free resources between sessions and volume removal only for a deliberate lab reset.

Stopping frees the Oracle process memory. The named volume retains the database. To resume, run `sudo docker start sre-m3-oracle` and repeat the readiness and SQL checks. To remove the stopped container and keep its data, run `sudo docker rm sre-m3-oracle`. To deliberately reset this isolated lab database, also run `sudo docker volume rm sre-m3-oradata`. Volume removal deletes the schema and fixture rows. Keep `$LAB/evidence` and `$LAB/logs` for review.

