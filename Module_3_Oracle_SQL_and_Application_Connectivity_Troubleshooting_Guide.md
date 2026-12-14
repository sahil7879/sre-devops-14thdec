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

Check for Ubuntu 24.04, `x86_64`, approximately 4 GiB RAM at the instance level, and at least 12 GiB of **currently available** filesystem space before pulling. The 30 GiB root volume leaves room for the extracted image, database files and lab evidence. Shut down unrelated memory-heavy lab processes first if the VM is busy. `t2.medium` has burstable CPU, so allow time for the initial database start.

[AWS general-purpose instance specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html) · [Oracle Database Free limits](https://docs.oracle.com/en/database/oracle/oracle-database/26/xeinl/licensing-restrictions.html)

### Install Docker Engine and the host tools

Install the current Ubuntu 24.04 packages from the signed Ubuntu and Docker APT repositories. If Docker Engine 28 or later is already installed and working, use it and skip the repository and Engine installation block. If the VM already uses Ubuntu's `docker.io` or a separately installed `containerd`, keep that runtime or use a fresh VM. Avoid replacing an Engine that already hosts other labs.

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl netcat-openbsd python3 python3-venv
```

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

```bash
sudo systemctl enable --now docker
sudo docker version | tee "$LAB/evidence/docker-version.txt"
dpkg-query -W -f='${binary:Package}\t${Version}\n' \
  ca-certificates curl netcat-openbsd python3 python3-venv \
  > "$LAB/evidence/host-packages.tsv"
```

The stable repository supplies a Docker version for Noble. Record the actual Engine and client versions rather than installing from a floating shell script. Docker 28 or later avoids the documented older localhost port-publishing issue on hosts sharing a layer-2 segment.

[Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) · [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

### Pull and start the Oracle Database Free container

Use the community-maintained `gvenzl/oracle-free:23.26.4-slim-faststart` image. This versioned build includes Oracle Database Free, a prebuilt database, SQL*Plus and the default `FREEPDB1` service. The `ORACLE_RANDOM_PASSWORD` setting generates an administrator password on initialization. Docker logs can contain that password. Keep those raw logs private and use a separate lab schema for application work.

```bash
sudo docker ps -a --filter name='^/sre-m3-oracle$'
sudo ss -ltn 'sport = :11521'
```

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

Expect `running/healthy`, `127.0.0.1:11521`, a successful TCP check, and `FREEPDB1` in the registered services. If startup is still in progress, repeat the wait block. For an exited or unhealthy container, inspect `sudo docker logs --tail 100 sre-m3-oracle` privately, then check `free -h`, `df -h /`, and `sudo docker inspect --format '{{.State.OOMKilled}}' sre-m3-oracle`. A TCP check proves the port accepts connections. The SQL login verifies the service and authentication.

[Versioned Oracle Free image tag](https://hub.docker.com/r/gvenzl/oracle-free/tags?page=2) · [Image environment variables and health probe](https://github.com/gvenzl/oci-oracle-free)

### Create the application schema and sample rows

Use local OS authentication inside the container for one-time administrative work.

```bash
sudo docker exec -it --user oracle sre-m3-oracle sqlplus -L / as sysdba
```

At `SQL>`, verify the PDB context before creating its local user.

```sql
SHOW PDBS
ALTER SESSION SET CONTAINER = FREEPDB1;
SELECT username FROM dba_users WHERE username = 'SRE_LAB';
```

If the account doesn't exist, copy the next block. Enter a lab-only password of 12–24 ASCII letters and digits with uppercase, lowercase and numbers. Save it securely for the later prompts. On a rerun, skip the user creation if the account already exists.

```sql
ACCEPT lab_password CHAR PROMPT 'New SRE_LAB password: ' HIDE
SET VERIFY OFF
CREATE USER sre_lab IDENTIFIED BY "&lab_password"
    DEFAULT TABLESPACE users QUOTA 10M ON users;
GRANT CREATE SESSION, CREATE TABLE TO sre_lab;
UNDEFINE lab_password
```

`CREATE SESSION` enables login. `CREATE TABLE` permits a fixture table within the assigned quota. Type `EXIT` before opening the lab-user session from Bash. Enter the password at the prompt.

```bash
sudo docker exec -it sre-m3-oracle sqlplus -L sre_lab@//127.0.0.1:1521/FREEPDB1
```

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

Confirm the mapped host port and compare the TCP result with the already-verified SQL query. A green port check tests an earlier stage than the login and query.

### 2. Oracle database concepts for production support

The database stores data and metadata. The Oracle instance is the memory and processes that provide access. The `FREE` container database hosts `FREEPDB1`, which contains the lab schema. In production, check PDB and schema on reports of missing tables.

```sql
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') AS pdb,
       SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') AS schema_name
FROM dual;
```

Expect `FREEPDB1` and `SRE_LAB`. [Oracle SYS_CONTEXT](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/SYS_CONTEXT.html)

### 3. Connection strings, listener, service names, ports and authentication

Easy Connect uses `host:port/service`. A Java Thin client running on EC2 can use `jdbc:oracle:thin:@//127.0.0.1:11521/FREEPDB1`. After a configuration rollout, compare the exact host, port and service requested with the listener.

```bash
sudo docker exec sre-m3-oracle lsnrctl services
sudo docker exec -it sre-m3-oracle sqlplus -L sre_lab@//127.0.0.1:1521/FREEPDB1
```

Enter the lab password. A registered service lets the listener route requests and successful authentication opens a session. Type `EXIT` before the next Bash block. [Oracle Easy Connect](https://docs.oracle.com/en/database/oracle/oracle-database/26/netag/understanding-easy-connect-naming-method.html)

### 4. Basic SQL for validating availability and application data

A minimal `DUAL` query verifies SQL execution. A selective query checks actual application data. In production both are useful when a service reports healthy transport but application requests are failing.

```sql
SELECT 1 AS sql_ok FROM dual;
SELECT COUNT(*) AS item_count FROM inventory;
SELECT item_name, quantity FROM inventory WHERE item_id = 1;
```

Expect `1`, `2`, and `adapter, 12`. Prefer narrow, read-only checks on production data.

### 5. Sessions, locks and blocking

A session tracks database work. An uncommitted update can hold a row lock and make another writer wait even when connectivity and reads are healthy.

Open two application SQL sessions using the setup command. In session A, execute the update and leave the session open.

```sql
UPDATE inventory SET quantity = 13 WHERE item_id = 1;
```

In session B, execute:

```sql
SELECT quantity FROM inventory WHERE item_id = 1;
SELECT quantity FROM inventory WHERE item_id = 1 FOR UPDATE NOWAIT;
```

The first statement reads the committed `12`. The second should return a lock conflict, typically `ORA-00054`. To observe a bounded active wait, rerun the locking query with `WAIT 15` in place of `NOWAIT`. While it waits, use the setup's administrative login in a third terminal and run:

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
SELECT sid, serial#, event, blocking_session
FROM v$session
WHERE username = 'SRE_LAB' AND blocking_session IS NOT NULL;
```

After the test, run `ROLLBACK;` in A. Retry the locking query in B, then run `ROLLBACK;` there as well. Exit both sessions. [Oracle data concurrency and consistency](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/data-concurrency-and-consistency.html)

### 6. Common database errors and connection failure symptoms

A TCP error points at transport or the listener endpoint. A service registration or credential error signals a later stage. In an incident, collect the exact code and the point where it occurred.

```bash
nc -vz -w 3 127.0.0.1 11521
sudo ss -ltn 'sport = :11522'
nc -vz -w 3 127.0.0.1 11522
sudo docker exec -it sre-m3-oracle sqlplus -L sre_lab@//127.0.0.1:1521/NO_SUCH_SERVICE
```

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

Create a short escalation note using the report and one incident from this guide. Leave passwords and raw startup logs out of it.

## End-to-end demo - inventory application connectivity

A Python inventory probe connects from the EC2 host to the mapped Oracle listener. Establish a healthy query, reproduce a wrong service and an exhausted pool, then verify recovery. Use the Docker setup and `SRE_LAB` schema created earlier.

### A. Install the pinned Python dependency and build the probe

```bash
python3 -m venv "$LAB/.venv"
"$LAB/.venv/bin/python" -m pip install --only-binary=:all: 'oracledb==26.2.0'
"$LAB/.venv/bin/python" -m pip freeze > "$LAB/evidence/python-packages.txt"
```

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

Expect exit `0` with `adapter, 12` and exit `1` with an Oracle or driver service error such as `DPY-6001`. TCP remains reachable. Compare the configured service against the listener listing.

```bash
"$LAB/.venv/bin/python" "$LAB/inventory_probe.py" --hold-slot \
  | tee "$LAB/logs/pool-timeout.jsonl"
printf 'pool-test exit=%s\n' "${PIPESTATUS[0]}"
"$LAB/.venv/bin/python" "$LAB/inventory_probe.py" | tee "$LAB/logs/recovery.jsonl"
printf 'recovery exit=%s\n' "${PIPESTATUS[0]}"
```

Expect exit `3` and roughly a one-second acquisition wait, with one busy slot and maximum one. The final run should return exit `0` and the baseline row. Record which error occurred at service selection and which occurred while waiting for a connection slot.

## Cleanup

```bash
sudo docker stop sre-m3-oracle
sudo docker ps -a --filter name='^/sre-m3-oracle$'
```

Stopping frees the Oracle process memory. The named volume retains the database. To resume, run `sudo docker start sre-m3-oracle` and repeat the readiness and SQL checks. To remove the stopped container and keep its data, run `sudo docker rm sre-m3-oracle`. To deliberately reset this isolated lab database, also run `sudo docker volume rm sre-m3-oradata`. Volume removal deletes the schema and fixture rows. Keep `$LAB/evidence` and `$LAB/logs` for review.

