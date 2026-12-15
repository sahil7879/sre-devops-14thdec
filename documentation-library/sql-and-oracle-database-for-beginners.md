# Oracle SQL and Oracle Database — From SQL Fundamentals to Application Architecture

Since you already know basic SQL, we will focus on what happens beyond SQL queries:

- What an Oracle Database server actually is.
- How Oracle Database runs on a Linux server.
- Oracle Database internal architecture.
- How clients communicate with the database.
- How applications establish database connections.
- How databases, users, schemas and permissions work.
- How to troubleshoot database-related incidents as an SRE or DevOps engineer.

For the practical examples, we will use Oracle Database Free running inside a Docker container on an Ubuntu server.

---

# 1. Understanding SQL vs Oracle Database

SQL and Oracle Database are not the same thing.

**SQL (Structured Query Language)** is a language used to communicate with relational databases.

For example:

```sql
SELECT * FROM customers;
```

This SQL statement describes what information you want, but something must receive the statement, interpret it, locate the data and return the result.

That is the responsibility of a **Database Management System (DBMS)**.

| Technology | Responsibility |
|---|---|
| SQL | Language used to interact with a relational database |
| Oracle Database | Relational database management system |
| MySQL | Relational database management system |
| PostgreSQL | Relational database management system |
| Microsoft SQL Server | Relational database management system |
| SQLite | Embedded relational database engine |
| SQL Developer | Client application used to interact with Oracle Database |
| SQL*Plus | Command-line Oracle Database client |
| SQLcl | Modern Oracle command-line SQL client |
| PL/SQL | Oracle's procedural programming extension to SQL |

Consider the following analogy:

| Banking analogy | Database equivalent |
|---|---|
| Customer | Application or database user |
| Language used to request information | SQL |
| Bank employee processing the request | Database engine |
| Bank's record storage | Database files |
| Bank branch | Database server |
| Customer identification | Database authentication |
| Authorization to access an account | Database permissions |

Knowing SQL means you know how to request and manipulate data. Understanding Oracle Database means understanding the system that processes those requests.

---

# 2. What is a database server?

A database server is a computer or computing environment running database management software.

Suppose you create an AWS EC2 instance.

Initially, the instance contains:

```text
AWS EC2 Instance
├── CPU
├── RAM
├── EBS Storage
├── Network Interface
└── Ubuntu Operating System
```

At this point, it is simply a Linux server.

After installing Oracle Database software and configuring a database, the architecture becomes:

```text
AWS EC2 Instance
│
├── Ubuntu Operating System
│
├── Oracle Database Software
│   ├── Database Listener
│   ├── SQL Processing Engine
│   ├── Memory Structures
│   └── Background Processes
│
└── Persistent Storage
    ├── Data Files
    ├── Control Files
    └── Redo Log Files
```

The EC2 instance can now act as a database server.

Other computers and applications can communicate with it over a network.

A database server does not necessarily need a dedicated physical machine. It can run on a virtual machine, Docker container, managed cloud database service or dedicated physical server.

---

# 3. Client-server architecture

Oracle Database normally follows a client-server architecture.

```text
                  DATABASE CLIENTS

     SQL Developer       Python Application
           │                     │
           │                     │
       Java Application       SQL*Plus
           │                     │
           └──────────┬──────────┘
                      │
                 TCP/IP Network
                      │
                 Port 1521
                      │
                      ▼
              ORACLE DB SERVER
              ┌───────────────┐
              │ Oracle Listener│
              ├───────────────┤
              │ Server Process │
              ├───────────────┤
              │ Database Engine │
              ├───────────────┤
              │ Database Files │
              └───────────────┘
```

The client sends a database request.

The database server authenticates the client, verifies permissions, executes the SQL statement and returns the result.

For example, you can have:

| Component | Private IP address |
|---|---|
| Application server | `172.31.10.10` |
| Oracle Database server | `172.31.10.20` |
| Administration server | `172.31.10.30` |

Oracle Database is installed only on the database server.

The application server does not need a complete Oracle Database installation. It only needs an appropriate database driver or client library.

---

# 4. Understanding Oracle Database architecture

Oracle has two particularly important concepts:

1. Oracle Database
2. Oracle Database Instance

These terms are related but technically different.

```text
               ORACLE DATABASE SERVER

┌─────────────────────────────────────────────┐
│             ORACLE INSTANCE                 │
│                                             │
│   Memory Structures                         │
│   ├── SGA                                   │
│   └── Process-specific PGA memory           │
│                                             │
│   Background Processes                      │
│   ├── DBWn                                  │
│   ├── LGWR                                  │
│   ├── CKPT                                  │
│   ├── SMON                                  │
│   └── PMON                                  │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│              ORACLE DATABASE                │
│                                             │
│   Data Files                                │
│   Control Files                             │
│   Online Redo Log Files                     │
└─────────────────────────────────────────────┘
```

## 4.1 Oracle Database

The database consists of persistent files containing data and information required to manage and recover that data.

These files remain on disk when the database instance shuts down.

Examples include:

```text
system01.dbf
sysaux01.dbf
users01.dbf
undotbs01.dbf
control01.ctl
redo01.log
redo02.log
```

These are illustrative filenames. Actual locations and filenames depend on the installation.

## 4.2 Oracle Instance

An Oracle instance consists primarily of:

- Shared memory structures.
- Oracle background processes.

The instance accesses and manages the database files.

When the Oracle instance starts, memory is allocated and background processes are started.

When the instance shuts down, its memory is released and processes stop, but the database files remain on persistent storage.

### Comparison with Docker

Since you have worked with Docker, consider this conceptual comparison:

| Docker concept | Oracle concept |
|---|---|
| Running container | Running Oracle instance |
| Persistent Docker volume | Persistent database files |
| Container memory and processes | Oracle memory and processes |
| Stopping a container | Shutting down the database instance |
| Restarting a container with its volume | Restarting an instance using existing database files |

This is an analogy, not an exact architectural equivalence.

---

# 5. Oracle memory architecture

Oracle uses memory to improve database performance and reduce unnecessary disk operations.

The two major memory concepts are:

| Memory structure | Full form | Purpose |
|---|---|---|
| SGA | System Global Area | Shared instance memory |
| PGA | Program Global Area | Private memory associated with an Oracle process |

## 5.1 System Global Area (SGA)

The SGA is shared by Oracle processes associated with an instance.

```text
System Global Area
│
├── Database Buffer Cache
├── Shared Pool
│   ├── Library Cache
│   └── Data Dictionary Cache
├── Redo Log Buffer
├── Large Pool
├── Java Pool
└── Other Memory Components
```

### Database Buffer Cache

The database buffer cache stores copies of database blocks read from data files.

Suppose an application executes:

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;
```

Oracle first determines which database blocks are required.

If the required blocks are already cached in memory, Oracle may not need to read them from disk.

```text
SQL Query
    │
    ▼
Database Buffer Cache
    │
    ├── Data available → Read from memory
    │
    └── Data unavailable → Read from disk
                              │
                              ▼
                       Cache the blocks
```

This reduces disk I/O and improves response time.

### Shared Pool

The shared pool stores information such as parsed SQL statements, execution plans and database metadata.

Suppose 1,000 users execute:

```sql
SELECT balance
FROM accounts
WHERE account_id = :account_id;
```

Oracle may reuse an existing parsed SQL statement and execution plan instead of performing a complete hard parse every time.

This is one reason applications should use bind variables.

### Redo Log Buffer

The redo log buffer temporarily holds redo information describing changes made to the database.

For example:

```sql
UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;
```

Oracle generates redo information describing the changes.

This information is eventually written to online redo log files, helping Oracle recover committed changes after a failure.

## 5.2 Program Global Area (PGA)

The PGA is private memory associated with an Oracle process.

It can be used for operations such as:

- Sorting.
- Hash joins.
- SQL execution work areas.
- Process-specific information.

For example:

```sql
SELECT *
FROM transactions
ORDER BY transaction_amount DESC;
```

Oracle may use PGA memory to perform sorting. If insufficient work-area memory is available, temporary disk space may be used.

### SGA vs PGA

| Feature | SGA | PGA |
|---|---|---|
| Memory type | Shared | Process-private |
| Used by | Oracle instance processes | Individual Oracle processes |
| Data caching | Yes | Not its primary responsibility |
| SQL sorting and hashing | Not its primary responsibility | Yes |
| Lifetime | Instance lifetime | Process lifetime |

For an SRE, insufficient memory allocation or excessive memory consumption can cause increased disk I/O, slow SQL queries and application latency.

---

# 6. Oracle background processes

Oracle runs multiple background processes to manage database operations.

| Process | Full name | Responsibility |
|---|---|---|
| DBWn | Database Writer | Writes modified database blocks to data files |
| LGWR | Log Writer | Writes redo information to online redo log files |
| CKPT | Checkpoint Process | Coordinates checkpoint information |
| SMON | System Monitor | Performs instance recovery and other system tasks |
| PMON | Process Monitor | Monitors processes and coordinates cleanup |
| LREG | Listener Registration Process | Registers database services with the listener |
| ARCn | Archiver Process | Archives filled redo logs when archiving is enabled |
| MMON | Manageability Monitor | Performs database manageability tasks |

## Real-world example: Bank fund transfer

Suppose a customer transfers ₹500 from one account to another.

```sql
UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 500
WHERE account_id = 102;

COMMIT;
```

Conceptually, Oracle performs the following:

```text
Application sends SQL
         │
         ▼
Oracle modifies database blocks in memory
         │
         ▼
Oracle generates undo and redo information
         │
         ▼
Application executes COMMIT
         │
         ▼
LGWR writes required redo to disk
         │
         ▼
Commit acknowledged to application
         │
         ▼
DBWn writes modified data blocks to disk
as required
```

An important concept is that Oracle does not normally need to write every modified data block to its data file before acknowledging a commit.

Under normal synchronous commit behaviour, the required redo must be persisted.

If the instance crashes before DBWn writes the modified blocks, Oracle can use redo information during recovery.

---

# 7. Oracle database storage architecture

Oracle has physical and logical storage structures.

## 7.1 Physical storage

| File type | Responsibility |
|---|---|
| Data files | Store tables, indexes and other database data |
| Control files | Store database structure and recovery-related metadata |
| Online redo logs | Record information about database changes |
| Archived redo logs | Preserve redo history for recovery when enabled |
| Temporary files | Support temporary database operations |
| SPFILE | Stores persistent instance initialization parameters |
| Password file | Supports certain administrative authentication operations |

## 7.2 Logical storage

```text
Oracle Database
│
├── Tablespace
│   │
│   ├── Segment
│   │   │
│   │   ├── Extent
│   │   │   ├── Database Block
│   │   │   ├── Database Block
│   │   │   └── Database Block
```

| Component | Explanation |
|---|---|
| Tablespace | Logical storage container |
| Segment | Storage allocated to an object such as a table or index |
| Extent | Group of contiguous logical database blocks allocated to a segment |
| Database block | Fundamental unit of Oracle database storage |
| Data file | Physical file supporting a tablespace |

### Common tablespaces

| Tablespace | Purpose |
|---|---|
| SYSTEM | Core database dictionary and system objects |
| SYSAUX | Auxiliary system information |
| USERS | Common default location for user objects |
| UNDOTBS1 | Undo information |
| TEMP | Temporary sorting and other operations |

For example, when you create a table:

```sql
CREATE TABLE customers (
    customer_id NUMBER PRIMARY KEY,
    customer_name VARCHAR2(100)
);
```

Oracle creates metadata for the table and allocates storage as needed.

The table is not stored as a separate ordinary Linux file named `customers.sql`.

Its data is stored in Oracle-managed database blocks within data files.

---

# 8. Modern Oracle architecture — CDB and PDB

Modern Oracle Database uses a multitenant architecture.

Two important terms are:

| Term | Full form |
|---|---|
| CDB | Container Database |
| PDB | Pluggable Database |

```text
Oracle Database Instance
          │
          ▼
Container Database (CDB)
│
├── CDB$ROOT
│   └── Common database metadata
│
├── PDB$SEED
│   └── Template for creating PDBs
│
├── BANKING_PDB
│   ├── Banking users
│   ├── Banking tables
│   └── Banking schemas
│
└── HR_PDB
    ├── HR users
    ├── Employee tables
    └── HR schemas
```

## What is a CDB?

A CDB is the overall container database that contains the root container and pluggable databases.

## What is a PDB?

A PDB is a logically isolated database environment within the CDB.

Applications generally connect to a PDB rather than directly to `CDB$ROOT`.

### Real-world example

A company could maintain separate pluggable databases for:

| PDB | Application |
|---|---|
| BANKING_PDB | Core banking |
| PAYMENT_PDB | Payment processing |
| HR_PDB | Human resources |
| REPORTING_PDB | Business reporting |

They can share underlying instance resources while maintaining logical separation.

This does not automatically provide complete performance or security isolation equivalent to separate database servers.

## Oracle Database Free

In the commonly used Oracle Database Free configuration, you will encounter:

```text
FREE
├── CDB$ROOT
├── PDB$SEED
└── FREEPDB1
```

Here:

- `FREE` is commonly the instance SID and root database service.
- `FREEPDB1` is the default application pluggable database and its usual service name.

For our application examples, we will connect to `FREEPDB1`.

---

# 9. Oracle Listener — How applications reach the database

The Oracle Listener is one of the most important components for understanding database connectivity.

The listener is a network process that receives incoming database connection requests.

Oracle commonly uses TCP port **1521** for Oracle Net connections.

```text
Application Server
172.31.10.10
       │
       │ TCP connection
       │ Destination port 1521
       ▼
Oracle Database Server
172.31.10.20
       │
       ▼
Oracle Listener
       │
       ▼
Requested Database Service
       │
       ▼
Oracle Server Process
       │
       ▼
Database Session
```

The listener helps establish the database connection.

After connection establishment, the client generally communicates with the assigned database server process or appropriate database connection infrastructure.

The listener does not execute SQL statements itself.

## Important Oracle network configuration files

| File | Responsibility |
|---|---|
| `listener.ora` | Listener configuration |
| `tnsnames.ora` | Named database connection definitions |
| `sqlnet.ora` | Oracle Net communication and security settings |

These files are commonly located under:

```text
$ORACLE_HOME/network/admin/
```

The location can also be configured using the `TNS_ADMIN` environment variable.

Not every application requires all three files.

---

# 10. Understanding database connection parameters

An application generally needs the following information to connect to Oracle Database.

| Parameter | Example |
|---|---|
| Hostname or IP | `172.31.10.20` |
| Port | `1521` |
| Service name | `FREEPDB1` |
| Username | `bank_app` |
| Password | Retrieved securely |
| Protocol | TCP or TCPS |

A typical Oracle connection address is:

```text
172.31.10.20:1521/FREEPDB1
```

Breaking it down:

```text
172.31.10.20 : 1521 / FREEPDB1
      │          │        │
      │          │        └── Database service
      │          └─────────── Listener port
      └────────────────────── Database server address
```

## SID vs Service Name vs PDB

These terms are frequently confused.

| Term | Meaning | Example |
|---|---|---|
| SID | Identifier associated with an Oracle instance | `FREE` |
| Service name | Logical database connection destination | `FREEPDB1` |
| PDB name | Name of a pluggable database | `FREEPDB1` |
| Host | Server running Oracle | `172.31.10.20` |
| Port | Listener network port | `1521` |
| Schema | Collection of objects owned by a database user | `BANK_OWNER` |

A service name and PDB name can be identical, but they are not conceptually the same.

A PDB can have multiple services. In Oracle RAC environments, a service can also be available through multiple instances.

For modern applications, service-name-based connections are generally preferable to SID-based connections.

---

# 11. How database communication happens internally

Suppose a customer opens a banking application and checks their balance.

```text
Customer's Mobile Application
             │
             │ HTTPS :443
             ▼
        API Gateway
             │
             ▼
      Banking Backend
             │
             │ Oracle Database Driver
             │ Oracle Net over TCP :1521
             ▼
       Oracle Listener
             │
             ▼
      Oracle Server Process
             │
             ▼
      Oracle Database Engine
             │
             ▼
         Data Storage
```

## Step 1: Customer sends an HTTP request

For example:

```http
GET /api/accounts/101/balance
```

The customer's browser or mobile application communicates with the banking backend.

It does not normally communicate directly with Oracle Database.

## Step 2: Backend obtains a database connection

The backend uses a database driver.

Examples include:

| Programming language | Oracle driver |
|---|---|
| Python | `python-oracledb` |
| Java | Oracle JDBC |
| Node.js | `node-oracledb` |
| .NET | Oracle Data Provider for .NET |
| Go | Drivers such as `godror` |

## Step 3: Network connection is established

The driver resolves the database hostname if required and establishes a TCP connection to the listener.

The database server must be reachable over the network.

## Step 4: Database authentication

Oracle verifies the supplied database credentials.

If the credentials are invalid, the connection is rejected.

## Step 5: Database session is created

After successful authentication and authorization to connect, Oracle creates a database session.

The session maintains information about the connected user, transaction state and other session-specific settings.

## Step 6: Application sends SQL

```sql
SELECT balance
FROM bank_owner.accounts
WHERE account_id = :account_id;
```

The application supplies `101` as the bind parameter.

## Step 7: Oracle checks permissions

Oracle verifies whether the connected database user has permission to read the requested table.

## Step 8: SQL is parsed and executed

Oracle determines an execution plan, accesses the required data blocks and retrieves the result.

## Step 9: Result is returned

Oracle returns the result through the database connection.

The application converts the result into an HTTP response.

```json
{
  "account_id": 101,
  "balance": 25000
}
```

The application must independently verify that the authenticated customer is authorized to access account `101`.

Database authentication alone does not provide this application-level authorization.

---

# 12. Oracle Database connection methods

## Method 1: Easy Connect

```text
username@hostname:1521/service_name
```

Using SQL*Plus:

```bash
sqlplus bank_app@//172.31.10.20:1521/FREEPDB1
```

SQL*Plus prompts for the password.

## Method 2: TNS alias

A `tnsnames.ora` file could contain:

```text
BANKDB =
  (DESCRIPTION =
    (ADDRESS =
      (PROTOCOL = TCP)
      (HOST = 172.31.10.20)
      (PORT = 1521)
    )
    (CONNECT_DATA =
      (SERVICE_NAME = FREEPDB1)
    )
  )
```

Now the client can connect using:

```bash
sqlplus bank_app@BANKDB
```

The alias allows connection details to be centrally configured instead of repeatedly specifying the hostname and port.

## Method 3: JDBC connection

```text
jdbc:oracle:thin:@//172.31.10.20:1521/FREEPDB1
```

This is commonly used in Java and Spring Boot applications.

## Method 4: Graphical database client

Tools such as Oracle SQL Developer and DBeaver allow you to enter the same connection information through a graphical interface.

| Field | Value |
|---|---|
| Connection name | Banking Database |
| Username | bank_app |
| Password | Application password |
| Hostname | 172.31.10.20 |
| Port | 1521 |
| Connection type | Basic |
| Service name | FREEPDB1 |

---

# 13. Practical Lab 1 — Deploy Oracle Database using Docker

For your SRE and DevOps training, Docker is a convenient way to deploy an Oracle database without performing a traditional Oracle software installation.

## Recommended training environment

| Resource | Recommendation |
|---|---|
| Operating system | Ubuntu 24.04 |
| Architecture | x86_64 |
| EC2 instance | t3.medium |
| RAM | 4 GiB |
| Storage | 40–50 GiB gp3 |
| Container runtime | Docker |
| Database | Oracle Database Free |
| Listener port | 1521 |

A t3.medium is suitable for a lightweight, dedicated training database, but running Oracle alongside Kubernetes, monitoring tools and other heavy applications on the same instance can create memory pressure.

## Step 1: Check available resources

```bash
free -h
```

```bash
df -h
```

```bash
nproc
```

```bash
docker version
```

## Step 2: Pull the Oracle Database Free image

For a convenient training setup, use the community-maintained `gvenzl/oracle-free` image.

```bash
docker pull gvenzl/oracle-free:23-slim
```

This is a community-maintained image, not Oracle's official container image.

Oracle also provides official database images through its container registry.

## Step 3: Create persistent storage

```bash
docker volume create oracle-data
```

Verify:

```bash
docker volume ls
```

The volume ensures that database files can persist when the container is removed and recreated.

## Step 4: Configure the database password

```bash
read -r -s -p "Enter Oracle administrator password: " ORACLE_PASSWORD
echo
export ORACLE_PASSWORD
```

Use a strong, lab-specific password.

## Step 5: Start Oracle Database

```bash
docker run -d \
  --name oracle-db \
  --restart unless-stopped \
  -p 1521:1521 \
  -e ORACLE_PASSWORD \
  -v oracle-data:/opt/oracle/oradata \
  gvenzl/oracle-free:23-slim
```

```bash
unset ORACLE_PASSWORD
```

### Understanding the Docker command

| Parameter | Purpose |
|---|---|
| `docker run` | Creates and starts a container |
| `-d` | Runs the container in the background |
| `--name oracle-db` | Assigns a container name |
| `--restart unless-stopped` | Configures automatic container restart |
| `-p 1521:1521` | Maps host port 1521 to container port 1521 |
| `-e ORACLE_PASSWORD` | Passes the password environment variable |
| `-v` | Mounts persistent storage |
| `23-slim` | Selects the image's Oracle 23-series slim variant |

Environment variables supplied to Docker containers can be inspected by users with sufficient Docker privileges. This method is suitable for a controlled lab, not production secret management.

## Step 6: Monitor database initialization

```bash
docker logs -f oracle-db
```

Wait until the database reports that it is ready.

Press `Ctrl+C` to exit log viewing. This does not stop the container.

## Step 7: Verify the container

```bash
docker ps
```

```bash
docker stats --no-stream oracle-db
```

Check the published port:

```bash
docker port oracle-db
```

Check the host's listening sockets:

```bash
sudo ss -lntp | grep ':1521'
```

## Step 8: Connect to the container

```bash
docker exec -it oracle-db bash
```

Inside the container:

```bash
lsnrctl status
```

The listener output should show registered database services, including `FREEPDB1` once the database is ready.

---

# 14. Practical Lab 2 — Connect as database administrator

Inside the Oracle container:

```bash
sqlplus / as sysdba
```

This uses local operating-system authentication where the container's user has the required administrative membership.

You should see a SQL prompt:

```text
SQL>
```

Check the database version:

```sql
SELECT banner_full FROM v$version;
```

Check the instance:

```sql
SELECT instance_name, status
FROM v$instance;
```

Check the database:

```sql
SELECT name, open_mode, cdb
FROM v$database;
```

## Check the current container

```sql
SHOW CON_NAME;
```

Expected:

```text
CDB$ROOT
```

## List pluggable databases

```sql
SHOW PDBS;
```

Illustrative output:

```text
CON_ID  CON_NAME    OPEN MODE
------  ----------  ----------
2       PDB$SEED    READ ONLY
3       FREEPDB1    READ WRITE
```

## Switch to the application PDB

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
```

Verify:

```sql
SHOW CON_NAME;
```

Output:

```text
FREEPDB1
```

We will create application users and tables inside this PDB.

---

# 15. Oracle users vs schemas

This is one of the biggest differences beginners encounter when moving from basic SQL to Oracle Database.

## What is a user?

A database user is an identity that can own database objects and, when appropriately authorized, authenticate to the database.

Examples:

```text
BANK_OWNER
BANK_APP
BANK_REPORT
```

## What is a schema?

A schema is a collection of database objects owned by a database user.

Schema objects can include:

- Tables
- Views
- Indexes
- Sequences
- Procedures
- Functions
- Triggers
- Packages

In Oracle, a user's schema has the same name as the user.

```text
FREEPDB1
│
├── User: BANK_OWNER
│   └── Schema: BANK_OWNER
│       ├── CUSTOMERS
│       ├── ACCOUNTS
│       └── TRANSACTIONS
│
├── User: BANK_APP
│   └── Schema: BANK_APP
│
└── User: BANK_REPORT
    └── Schema: BANK_REPORT
```

If `BANK_OWNER` creates a table called `ACCOUNTS`, its fully qualified name becomes:

```sql
BANK_OWNER.ACCOUNTS
```

Another user can query it only if appropriate permissions are granted.

### Oracle vs PostgreSQL vs MySQL

| Concept | Oracle | PostgreSQL | MySQL |
|---|---|---|---|
| Database environment | CDB/PDB | Database | Database |
| User identity | User | Role with login | User |
| Schema | Associated with an owning user | Independent namespace | Generally synonymous with database |
| Table reference | schema.table | schema.table | database.table |

Do not assume that schemas and users work identically across different database systems.

---

# 16. Oracle administrative users

Oracle provides several administrative accounts and privileges.

| Account or privilege | Responsibility |
|---|---|
| `SYS` | Owns core database dictionary objects |
| `SYSTEM` | General database administration |
| `SYSDBA` | Highly privileged administrative access |
| `SYSOPER` | More limited database operational administration |
| `PDBADMIN` | PDB administrative account where configured |
| Application users | Restricted application access |

An application should never routinely connect using `SYS`, `SYSTEM` or `SYSDBA`.

Doing so is similar to running every Linux application as the root user.

---

# 17. Practical Lab 3 — Create Oracle users

We will create three users for our fictional banking application.

| User | Responsibility |
|---|---|
| `BANK_OWNER` | Owns and manages database tables |
| `BANK_APP` | Used by the application backend |
| `BANK_REPORT` | Used by a reporting application |

## Step 1: Verify the PDB

As administrator:

```sql
SHOW CON_NAME;
```

If required:

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
```

## Step 2: Create the schema owner

```sql
CREATE USER bank_owner
IDENTIFIED BY "OwnerLab_2026#"
DEFAULT TABLESPACE users
TEMPORARY TABLESPACE temp
QUOTA 100M ON users;
```

The password is a fictional lab example. Use a different secure password in an actual environment.

### Understanding the command

| Clause | Responsibility |
|---|---|
| `CREATE USER` | Creates a database user |
| `IDENTIFIED BY` | Configures password authentication |
| `DEFAULT TABLESPACE` | Default storage location for user objects |
| `TEMPORARY TABLESPACE` | Temporary operation storage |
| `QUOTA 100M ON users` | Allows up to 100 MB of allocated storage in the USERS tablespace |

## Step 3: Create the application user

```sql
CREATE USER bank_app
IDENTIFIED BY "AppLab_2026#";
```

## Step 4: Create the reporting user

```sql
CREATE USER bank_report
IDENTIFIED BY "ReportLab_2026#";
```

## Step 5: Verify the users

```sql
SELECT username, account_status, default_tablespace
FROM dba_users
WHERE username IN (
    'BANK_OWNER',
    'BANK_APP',
    'BANK_REPORT'
);
```

### Can these users connect immediately?

Not necessarily.

Creating a user and allowing that user to establish a database session are separate operations.

We need to grant the `CREATE SESSION` privilege.

---

# 18. Oracle permissions — System and object privileges

Oracle permissions can be divided into two major categories.

```text
Oracle Permissions
│
├── System Privileges
│   ├── CREATE SESSION
│   ├── CREATE TABLE
│   ├── CREATE VIEW
│   ├── CREATE PROCEDURE
│   └── CREATE USER
│
└── Object Privileges
    ├── SELECT
    ├── INSERT
    ├── UPDATE
    ├── DELETE
    └── EXECUTE
```

## 18.1 System privileges

System privileges allow a user to perform certain types of operations within the database.

| Privilege | Responsibility |
|---|---|
| `CREATE SESSION` | Connect to the database |
| `CREATE TABLE` | Create tables in the user's schema |
| `CREATE VIEW` | Create views |
| `CREATE SEQUENCE` | Create sequences |
| `CREATE PROCEDURE` | Create stored procedures and related objects |
| `CREATE USER` | Create database users |
| `ALTER SYSTEM` | Perform privileged system configuration operations |

Grant the schema owner the required privileges:

```sql
GRANT CREATE SESSION,
      CREATE TABLE,
      CREATE VIEW,
      CREATE SEQUENCE,
      CREATE PROCEDURE
TO bank_owner;
```

Grant the application and reporting users only connection privileges:

```sql
GRANT CREATE SESSION TO bank_app;
```

```sql
GRANT CREATE SESSION TO bank_report;
```

At this point, the application user can connect but cannot automatically access the schema owner's tables.

## 18.2 Object privileges

Object privileges provide permissions on specific database objects.

For example:

```sql
GRANT SELECT ON bank_owner.accounts TO bank_app;
```

This allows `BANK_APP` to read the `ACCOUNTS` table.

It does not automatically allow the application user to read every table in the database.

### Comparison with Linux permissions

| Linux | Oracle Database |
|---|---|
| Linux user | Database user |
| Linux group | Database role |
| File or directory | Database object |
| Read permission | SELECT |
| Write permission | INSERT, UPDATE, DELETE |
| Execute permission | EXECUTE on procedures and functions |
| Root privileges | Conceptually similar to powerful DBA privileges |

Oracle permissions are more granular than traditional Linux read/write/execute permissions.

---

# 19. Practical Lab 4 — Create banking tables

Connect as the schema owner.

From SQL*Plus:

```sql
CONNECT bank_owner@//localhost:1521/FREEPDB1
```

Enter the schema owner's password when prompted.

Verify the current user:

```sql
SHOW USER;
```

## Create the customers table

```sql
CREATE TABLE customers (
    customer_id NUMBER PRIMARY KEY,
    customer_name VARCHAR2(100) NOT NULL,
    email VARCHAR2(150)
);
```

## Create the accounts table

```sql
CREATE TABLE accounts (
    account_id NUMBER PRIMARY KEY,
    customer_id NUMBER NOT NULL,
    account_type VARCHAR2(20),
    balance NUMBER(12,2) DEFAULT 0 NOT NULL,

    CONSTRAINT fk_account_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id),

    CONSTRAINT chk_balance
        CHECK (balance >= 0)
);
```

## Create the transactions table

```sql
CREATE TABLE transactions (
    transaction_id NUMBER
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    account_id NUMBER NOT NULL,
    transaction_type VARCHAR2(20),
    amount NUMBER(12,2) NOT NULL,
    transaction_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_transaction_account
        FOREIGN KEY (account_id)
        REFERENCES accounts(account_id),

    CONSTRAINT chk_transaction_amount
        CHECK (amount > 0)
);
```

## Insert fictional data

```sql
INSERT INTO customers
VALUES (1, 'Demo Customer A', 'demo-a@example.com');

INSERT INTO customers
VALUES (2, 'Demo Customer B', 'demo-b@example.com');

INSERT INTO accounts
VALUES (101, 1, 'SAVINGS', 25000);

INSERT INTO accounts
VALUES (102, 2, 'CURRENT', 50000);

COMMIT;
```

Verify:

```sql
SELECT * FROM customers;
```

```sql
SELECT * FROM accounts;
```

List the tables owned by the current user:

```sql
SELECT table_name FROM user_tables;
```

Expected:

```text
CUSTOMERS
ACCOUNTS
TRANSACTIONS
```

---

# 20. Practical Lab 5 — Grant application permissions

While connected as `BANK_OWNER`, grant the required object privileges.

```sql
GRANT SELECT ON accounts TO bank_app;
```

```sql
GRANT UPDATE (balance) ON accounts TO bank_app;
```

```sql
GRANT INSERT, SELECT ON transactions TO bank_app;
```

For the reporting user:

```sql
GRANT SELECT ON accounts TO bank_report;
```

```sql
GRANT SELECT ON transactions TO bank_report;
```

Our permissions now look like this:

| Operation | BANK_OWNER | BANK_APP | BANK_REPORT |
|---|---:|---:|---:|
| Connect to database | Yes | Yes | Yes |
| Create tables in own schema | Yes | No | No |
| Read accounts | Yes | Yes | Yes |
| Update account balance | Yes | Yes | No |
| Insert transactions | Yes | Yes | No |
| Read transactions | Yes | Yes | Yes |
| Delete accounts | Yes | No | No |
| Drop banking tables | Yes | No | No |
| Read customers | Yes | No | No |

This demonstrates the **principle of least privilege**.

For an actual banking system, granting direct balance-update permissions to a general application account may still be too broad. A controlled stored procedure with tightly scoped execution permissions would usually be preferable.

---

# 21. Practical Lab 6 — Test user permissions

Connect as the application user:

```sql
CONNECT bank_app@//localhost:1521/FREEPDB1
```

## Test 1: Read the accounts table

```sql
SELECT * FROM bank_owner.accounts;
```

This should succeed.

## Test 2: Access the customers table

```sql
SELECT * FROM bank_owner.customers;
```

This should fail, commonly with:

```text
ORA-00942: table or view does not exist
```

Oracle may return this error when an object exists but the user lacks the required access.

## Test 3: Attempt to delete an account

```sql
DELETE FROM bank_owner.accounts
WHERE account_id = 101;
```

This should fail because the application user was not granted `DELETE`.

## Test 4: Update the permitted column

```sql
UPDATE bank_owner.accounts
SET balance = balance - 500
WHERE account_id = 101;
```

This should succeed.

For testing, undo the modification:

```sql
ROLLBACK;
```

## Test 5: Attempt to create a table

```sql
CREATE TABLE test_table (
    id NUMBER
);
```

This should fail because `BANK_APP` does not have the `CREATE TABLE` privilege.

## Test 6: Connect as the reporting user

```sql
CONNECT bank_report@//localhost:1521/FREEPDB1
```

Execute:

```sql
SELECT * FROM bank_owner.accounts;
```

This should succeed.

Execute:

```sql
UPDATE bank_owner.accounts
SET balance = 0
WHERE account_id = 101;
```

This should fail because the reporting user has read-only access.

---

# 22. Oracle roles — Managing permissions at scale

Suppose a banking organization has 100 reporting users.

Instead of granting the same permissions individually to every user, Oracle allows you to create roles.

A role is a named collection of privileges.

```text
                    REPORTING_ROLE
                    ├── SELECT accounts
                    └── SELECT transactions
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
         REPORT_1       REPORT_2       REPORT_3
```

## Create a role

Connect as an administrator inside `FREEPDB1`:

```sql
CREATE ROLE bank_reporting_role;
```

Grant permissions to the role:

```sql
GRANT SELECT ON bank_owner.accounts
TO bank_reporting_role;
```

```sql
GRANT SELECT ON bank_owner.transactions
TO bank_reporting_role;
```

Grant the role to the reporting user:

```sql
GRANT bank_reporting_role TO bank_report;
```

Since we previously granted permissions directly, remove those direct grants to demonstrate role-based access:

```sql
REVOKE SELECT ON bank_owner.accounts
FROM bank_report;
```

```sql
REVOKE SELECT ON bank_owner.transactions
FROM bank_report;
```

The reporting user should still have access through the role after reconnecting.

### Why roles are useful

Roles simplify onboarding, offboarding, permission auditing and consistent access management.

A banking organization might define:

| Role | Responsibility |
|---|---|
| `BANK_REPORTING_ROLE` | Read-only reporting |
| `BANK_SUPPORT_ROLE` | Restricted support operations |
| `BANK_AUDIT_ROLE` | Authorized audit access |
| `BANK_APP_ROLE` | Application operations |
| `BANK_MONITORING_ROLE` | Restricted database monitoring |

Roles are similar in concept to IAM groups in AWS and groups in Linux, although their implementation differs.

---

# 23. Grant, revoke and inspect permissions

## Grant a permission

```sql
GRANT SELECT ON bank_owner.accounts TO bank_report;
```

## Revoke a permission

```sql
REVOKE SELECT ON bank_owner.accounts FROM bank_report;
```

Revoking a direct grant does not remove equivalent access inherited through another role or grant.

## View system privileges granted to users

As an administrator:

```sql
SELECT grantee, privilege
FROM dba_sys_privs
WHERE grantee IN (
    'BANK_OWNER',
    'BANK_APP',
    'BANK_REPORT'
);
```

## View object privileges

```sql
SELECT grantee, owner, table_name, privilege
FROM dba_tab_privs
WHERE owner = 'BANK_OWNER';
```

## View column-level privileges

```sql
SELECT grantee, owner, table_name,
       column_name, privilege
FROM dba_col_privs
WHERE owner = 'BANK_OWNER';
```

## View assigned roles

```sql
SELECT grantee, granted_role
FROM dba_role_privs
WHERE grantee = 'BANK_REPORT';
```

## View current user's effective system privileges

```sql
SELECT * FROM session_privs;
```

## View enabled roles

```sql
SELECT * FROM session_roles;
```

## Lock a database account

```sql
ALTER USER bank_app ACCOUNT LOCK;
```

## Unlock an account

```sql
ALTER USER bank_app ACCOUNT UNLOCK;
```

## Change a password

```sql
ALTER USER bank_app
IDENTIFIED BY "NewLabPassword_2026#";
```

Account locking generally prevents new authentication attempts; it does not necessarily terminate existing sessions.

Password rotation must also be coordinated with applications and connection pools.

---

# 24. Understanding transactions

Transactions are especially important in banking applications.

Suppose a customer transfers ₹1,000 between two accounts.

Two operations must happen:

```sql
UPDATE bank_owner.accounts
SET balance = balance - 1000
WHERE account_id = 101;
```

```sql
UPDATE bank_owner.accounts
SET balance = balance + 1000
WHERE account_id = 102;
```

What happens if the first operation succeeds but the second fails?

Without proper transaction management, money could be deducted from one account without being credited to the other.

Oracle provides transaction management using:

```sql
COMMIT;
```

```sql
ROLLBACK;
```

## COMMIT

Makes the transaction's changes permanent according to the database's durability guarantees.

## ROLLBACK

Undoes uncommitted changes made by the transaction.

## SAVEPOINT

Creates a point within a transaction to which you can roll back.

```sql
SAVEPOINT before_transfer;
```

```sql
ROLLBACK TO before_transfer;
```

## ACID properties

| Property | Meaning | Banking example |
|---|---|---|
| Atomicity | All operations succeed together or are rolled back | Debit and credit |
| Consistency | Database rules remain satisfied | Balance constraints |
| Isolation | Concurrent transactions are appropriately isolated | Multiple simultaneous transfers |
| Durability | Committed changes survive supported failure scenarios | Completed transfer remains recorded |

Oracle also uses undo information to support transaction rollback and read consistency.

An important distinction is that undo and redo are not the same.

| Undo | Redo |
|---|---|
| Supports rollback and read consistency | Supports recovery of database changes |
| Stores information needed to reconstruct earlier versions | Describes changes to database blocks |
| Used for consistent reads | Used during instance and media recovery |

---

# 25. Connecting Oracle Database to a Python application

We will now create an actual application that connects to Oracle Database.

## Architecture

```text
Python Application
│
├── Application Code
├── Database Credentials
├── python-oracledb Driver
│
└── TCP Connection :1521
            │
            ▼
       Oracle Listener
            │
            ▼
         FREEPDB1
            │
            ▼
    BANK_OWNER.ACCOUNTS
```

## Step 1: Create an application directory

On the application server:

```bash
mkdir -p ~/oracle-app
cd ~/oracle-app
```

## Step 2: Create a Python virtual environment

```bash
sudo apt update
sudo apt install -y python3 python3-venv
```

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

This keeps application dependencies isolated from the system Python installation.

## Step 3: Install the Oracle Python driver

```bash
python -m pip install --upgrade pip
python -m pip install oracledb
```

Verify:

```bash
python -m pip show oracledb
```

The modern `python-oracledb` driver supports Thin mode, which generally does not require Oracle Instant Client libraries.

Thick mode uses Oracle Client libraries and supports additional capabilities.

For this lab, Thin mode is sufficient.

## Step 4: Configure environment variables

```bash
export DB_HOST="172.31.10.20"
export DB_PORT="1521"
export DB_SERVICE="FREEPDB1"
export DB_USER="bank_app"
```

Enter the password:

```bash
read -r -s -p "Enter database password: " DB_PASSWORD
echo
export DB_PASSWORD
```

Replace the database IP address with your actual EC2 private IP.

If Python is running directly on the same Docker host, you can use:

```bash
export DB_HOST="127.0.0.1"
```

## Step 5: Create the Python application

```bash
nano app.py
```

```python
import os

import oracledb


dsn = (
    f"{os.environ['DB_HOST']}:"
    f"{os.environ['DB_PORT']}/"
    f"{os.environ['DB_SERVICE']}"
)

try:
    with oracledb.connect(
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
        dsn=dsn,
    ) as connection:

        print("Database connection successful")

        with connection.cursor() as cursor:

            cursor.execute(
                """
                SELECT account_id, account_type, balance
                FROM bank_owner.accounts
                WHERE account_id = :account_id
                """,
                account_id=101,
            )

            for account_id, account_type, balance in cursor:
                print(f"Account ID: {account_id}")
                print(f"Account Type: {account_type}")
                print(f"Balance: {balance}")

except oracledb.Error as error:
    print(f"Database operation failed: {error}")
    raise SystemExit(1)
```

## Step 6: Execute the application

```bash
python app.py
```

Expected output:

```text
Database connection successful
Account ID: 101
Account Type: SAVINGS
Balance: 25000
```

This is a demonstration using fictional banking data.

Production applications should not routinely print customer balances or unrestricted database error details into operational logs.

## Understanding the Python code

| Code | Responsibility |
|---|---|
| `import oracledb` | Imports the Oracle Database driver |
| `dsn` | Defines the database network destination |
| `oracledb.connect()` | Establishes an authenticated database connection |
| `connection.cursor()` | Creates a cursor for executing SQL |
| `cursor.execute()` | Sends SQL and bind parameters to Oracle |
| `for ... in cursor` | Retrieves query results |
| `with` | Helps automatically close resources |
| `except oracledb.Error` | Handles Oracle driver errors |

---

# 26. Understanding bind variables and SQL injection

Applications should avoid constructing SQL statements by directly concatenating user input.

## Incorrect approach

```python
query = (
    "SELECT * FROM bank_owner.accounts "
    f"WHERE account_id = {user_input}"
)

cursor.execute(query)
```

This can introduce SQL injection vulnerabilities.

## Correct approach

```python
cursor.execute(
    """
    SELECT account_id, balance
    FROM bank_owner.accounts
    WHERE account_id = :account_id
    """,
    account_id=user_input,
)
```

Here, the SQL statement and the input value are passed separately.

### Benefits of bind variables

| Benefit | Explanation |
|---|---|
| Security | Helps prevent SQL injection through bound values |
| Performance | Can improve SQL cursor and execution-plan reuse |
| Maintainability | Separates query structure from input |
| Reliability | Driver handles supported value conversions |

Bind variables should be combined with application-level authentication, authorization and input validation.

---

# 27. Connection pooling

Imagine a banking application receiving 10,000 requests per minute.

If every request creates a new database connection, Oracle and the application must repeatedly perform network connection establishment, authentication and session initialization.

This can introduce significant overhead.

## Without connection pooling

```text
Request 1 → Create connection → Query → Close
Request 2 → Create connection → Query → Close
Request 3 → Create connection → Query → Close
Request 4 → Create connection → Query → Close
```

## With connection pooling

```text
                 APPLICATION
                      │
                      ▼
               CONNECTION POOL
              ┌────────────────┐
              │ Connection 1   │
              │ Connection 2   │
              │ Connection 3   │
              │ Connection 4   │
              │ Connection 5   │
              └────────┬───────┘
                       │
                       ▼
                Oracle Database
```

The application maintains a pool of reusable database connections.

When a request arrives, it borrows an available connection.

After completing its database operation, it returns the connection to the pool.

## Python connection pool example

```python
import os

import oracledb


pool = oracledb.create_pool(
    user=os.environ["DB_USER"],
    password=os.environ["DB_PASSWORD"],
    dsn=(
        f"{os.environ['DB_HOST']}:"
        f"{os.environ['DB_PORT']}/"
        f"{os.environ['DB_SERVICE']}"
    ),
    min=2,
    max=5,
    increment=1,
)

try:
    with pool.acquire() as connection:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1 FROM dual")
            print(cursor.fetchone())
finally:
    pool.close()
```

| Parameter | Purpose |
|---|---|
| `min=2` | Initial/minimum pool size |
| `max=5` | Maximum pool size |
| `increment=1` | Pool growth increment |
| `pool.acquire()` | Borrows a connection |
| Connection context manager | Returns the connection to the pool |
| `pool.close()` | Closes the pool |

In a real web application, the pool is generally created once per application process and closed during application shutdown.

## Why connection pools matter to SREs

Suppose you have:

| Resource | Quantity |
|---|---:|
| Kubernetes application pods | 20 |
| Application processes per pod | 2 |
| Maximum connections per process | 10 |
| Potential database connections | 400 |

Even though each process uses a small pool, horizontal scaling can create hundreds of database connections.

Possible consequences include database resource exhaustion, connection timeouts, increased latency and application failures.

Database connection capacity must therefore be considered when configuring Kubernetes autoscaling.

---

# 28. Practical Lab 7 — Create a REST API connected to Oracle

We will use FastAPI to create a small backend application.

## Install dependencies

Inside the Python virtual environment:

```bash
python -m pip install fastapi uvicorn oracledb
```

## Create the API

```bash
nano api.py
```

```python
import os
from contextlib import asynccontextmanager

import oracledb
from fastapi import FastAPI, HTTPException


@asynccontextmanager
async def lifespan(app: FastAPI):

    app.state.pool = oracledb.create_pool(
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
        dsn=(
            f"{os.environ['DB_HOST']}:"
            f"{os.environ['DB_PORT']}/"
            f"{os.environ['DB_SERVICE']}"
        ),
        min=1,
        max=4,
        increment=1,
    )

    try:
        yield
    finally:
        app.state.pool.close()


app = FastAPI(lifespan=lifespan)


@app.get("/health")
def health():

    return {"status": "running"}


@app.get("/ready")
def readiness():

    try:
        with app.state.pool.acquire() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT 1 FROM dual")
                cursor.fetchone()

        return {"database": "connected"}

    except oracledb.Error:
        raise HTTPException(
            status_code=503,
            detail="Database unavailable",
        )


@app.get("/accounts/{account_id}")
def get_account(account_id: int):

    try:
        with app.state.pool.acquire() as connection:
            with connection.cursor() as cursor:

                cursor.execute(
                    """
                    SELECT account_id, account_type, balance
                    FROM bank_owner.accounts
                    WHERE account_id = :account_id
                    """,
                    account_id=account_id,
                )

                row = cursor.fetchone()

                if row is None:
                    raise HTTPException(
                        status_code=404,
                        detail="Account not found",
                    )

                return {
                    "account_id": row[0],
                    "account_type": row[1],
                    "balance": row[2],
                }

    except oracledb.Error:
        raise HTTPException(
            status_code=503,
            detail="Database operation unavailable",
        )
```

## Start the application

```bash
uvicorn api:app --host 127.0.0.1 --port 8000
```

The API is intentionally bound to localhost because this demonstration does not implement customer authentication or authorization.

## Test the application

From another terminal on the application server:

```bash
curl http://127.0.0.1:8000/health
```

Output:

```json
{
  "status": "running"
}
```

Check database connectivity:

```bash
curl http://127.0.0.1:8000/ready
```

Output:

```json
{
  "database": "connected"
}
```

Retrieve an account:

```bash
curl http://127.0.0.1:8000/accounts/101
```

Output:

```json
{
  "account_id": 101,
  "account_type": "SAVINGS",
  "balance": 25000
}
```

## Complete application communication flow

```text
curl / Browser
       │
       │ HTTP :8000
       ▼
FastAPI Application
       │
       ▼
Oracle Connection Pool
       │
       │ Oracle Net :1521
       ▼
Oracle Listener
       │
       ▼
FREEPDB1
       │
       ▼
BANK_OWNER.ACCOUNTS
       │
       ▼
Query Result
       │
       ▼
FastAPI JSON Response
```

This is a simplified version of how real enterprise applications communicate with relational databases.

---

# 29. Database networking in AWS

A production application should not expose its Oracle database directly to the internet.

A typical architecture would be:

```text
                      INTERNET
                          │
                      HTTPS :443
                          │
                          ▼
                 Application Load Balancer
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
        Application EC2         Application EC2
        Private Subnet          Private Subnet
              │                       │
              └───────────┬───────────┘
                          │
                     TCP :1521
                          │
                          ▼
                 Oracle Database Server
                 Private Database Subnet
                          │
                          ▼
                  Encrypted Storage
```

## Security group configuration

| Security group | Inbound port | Allowed source |
|---|---:|---|
| Load balancer SG | 443 | Internet or approved clients |
| Application SG | 8000 | Load balancer SG |
| Database SG | 1521 | Application SG |
| Administration SG | 22 | Approved administrative access |

The database security group should allow port 1521 only from authorized application or administration systems.

Avoid:

```text
TCP 1521
Source: 0.0.0.0/0
```

For your training environment, if the application and Oracle Database are on separate EC2 instances, use private IP communication and security group references where possible.

---

# 30. Practical Lab 8 — Troubleshoot database connectivity

Suppose the application suddenly reports:

```text
Database connection failed
```

An SRE must identify which layer is failing.

```text
Application Configuration
          │
          ▼
DNS Resolution
          │
          ▼
Network Connectivity
          │
          ▼
Firewall / Security Group
          │
          ▼
Oracle Listener
          │
          ▼
Database Service
          │
          ▼
Authentication
          │
          ▼
Database Permissions
          │
          ▼
SQL Execution
```

## Step 1: Check application configuration

```bash
echo "$DB_HOST"
echo "$DB_PORT"
echo "$DB_SERVICE"
echo "$DB_USER"
```

Do not print the database password.

## Step 2: Check DNS resolution

If using a hostname:

```bash
getent hosts database.internal
```

## Step 3: Check network connectivity

```bash
ping -c 4 172.31.10.20
```

Remember that ICMP may be blocked even when the database is reachable.

A successful ping also does not prove that Oracle is working.

## Step 4: Check the database port

Install Netcat if required:

```bash
sudo apt install -y netcat-openbsd
```

Test:

```bash
nc -vz -w 5 172.31.10.20 1521
```

| Flag | Purpose |
|---|---|
| `-v` | Verbose output |
| `-z` | Test connectivity without normal data transfer |
| `-w 5` | Connection timeout of five seconds |

A successful result indicates TCP connectivity, not successful database authentication.

## Step 5: Check the database container

On the database server:

```bash
docker ps -a
```

```bash
docker logs --tail 100 oracle-db
```

```bash
docker stats --no-stream oracle-db
```

## Step 6: Check the listener

```bash
docker exec oracle-db lsnrctl status
```

List registered services:

```bash
docker exec oracle-db lsnrctl services
```

## Step 7: Check the database instance

```bash
docker exec -it oracle-db sqlplus / as sysdba
```

```sql
SELECT instance_name, status
FROM v$instance;
```

## Step 8: Check the PDB

```sql
SHOW PDBS;
```

If the PDB is closed, the listener may be running but the application database service may be unavailable.

In an authorized maintenance scenario, an administrator can open the PDB:

```sql
ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;
```

## Step 9: Check the database account

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
```

```sql
SELECT username, account_status
FROM dba_users
WHERE username = 'BANK_APP';
```

## Step 10: Check object permissions

```sql
SELECT grantee, owner, table_name, privilege
FROM dba_tab_privs
WHERE grantee = 'BANK_APP';
```

Also check role and column-level grants if necessary.

---

# 31. Common Oracle errors and their meaning

| Error | Meaning | Possible cause |
|---|---|---|
| ORA-01017 | Invalid credentials | Incorrect username or password |
| ORA-01031 | Insufficient privileges | Missing permission |
| ORA-00942 | Table or view does not exist | Incorrect schema, missing table or missing access |
| ORA-12541 | No listener | Listener stopped or incorrect port |
| ORA-12514 | Requested service not known to listener | Wrong service name or unavailable service |
| ORA-12154 | Connect identifier could not be resolved | Incorrect TNS alias or configuration |
| ORA-28000 | Account locked | Administrative lock or failed login policy |
| ORA-28001 | Password expired | Password lifecycle policy |
| ORA-65096 | Invalid common user or role name | Attempting to create a normal local user in CDB root |
| ORA-01950 | No privileges on tablespace | Missing storage quota |
| ORA-00020 | Maximum number of processes exceeded | Database process capacity exhausted |
| ORA-00060 | Deadlock detected | Conflicting transaction locks |
| ORA-01653 | Unable to extend table | Insufficient available tablespace capacity |
| ORA-01555 | Snapshot too old | Required undo information unavailable |
| ORA-01033 | Initialization or shutdown in progress | Database not ready |

Depending on the driver and connection mode, network errors may also appear as driver-specific errors, such as `DPY` errors in Python.

## Common beginner error: ORA-65096

Suppose you connect as administrator and execute:

```sql
CREATE USER bank_app IDENTIFIED BY "ExamplePassword#";
```

You receive:

```text
ORA-65096: invalid common user or role name
```

Check:

```sql
SHOW CON_NAME;
```

If you are in:

```text
CDB$ROOT
```

Switch to the application PDB:

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
```

Then create the local application user.

Do not work around this problem by changing hidden Oracle initialization parameters.

---

# 32. Understanding database sessions and monitoring

Every connected application can create database sessions.

As an administrator, view sessions:

```sql
SELECT username,
       status,
       machine,
       program,
       service_name
FROM v$session
WHERE username IS NOT NULL;
```

Example:

| USERNAME | STATUS | MACHINE | PROGRAM |
|---|---|---|---|
| BANK_APP | ACTIVE | app-server-1 | Python |
| BANK_APP | INACTIVE | app-server-1 | Python |
| BANK_REPORT | INACTIVE | report-server | SQL Developer |

An inactive session is not necessarily a problem. Connection pools commonly maintain idle sessions for reuse.

## Count sessions per user

```sql
SELECT username,
       status,
       COUNT(*) AS session_count
FROM v$session
WHERE username IS NOT NULL
GROUP BY username, status;
```

## Check database resource limits

```sql
SELECT resource_name,
       current_utilization,
       max_utilization,
       limit_value
FROM v$resource_limit
WHERE resource_name IN (
    'processes',
    'sessions'
);
```

## Identify blocked sessions

```sql
SELECT sid,
       serial#,
       username,
       event,
       blocking_session
FROM v$session
WHERE blocking_session IS NOT NULL;
```

## Check tablespace utilization

```sql
SELECT tablespace_name,
       ROUND(used_percent, 2) AS used_percent
FROM dba_tablespace_usage_metrics;
```

## Check data files

```sql
SELECT tablespace_name,
       file_name,
       ROUND(bytes / 1024 / 1024) AS size_mb
FROM dba_data_files;
```

These commands are useful for database-related incident troubleshooting.

They require appropriate privileges and should not be made available to ordinary application users unnecessarily.

---

# 33. Database locks and application performance

Suppose two customers or services attempt to modify the same account simultaneously.

## Session 1

```sql
UPDATE bank_owner.accounts
SET balance = balance - 500
WHERE account_id = 101;
```

Do not commit yet.

## Session 2

From another database connection:

```sql
UPDATE bank_owner.accounts
SET balance = balance - 100
WHERE account_id = 101;
```

The second operation may wait because the first transaction holds a conflicting row lock.

```text
Session 1
    │
    ▼
Locks account 101
    │
    │ Transaction remains open
    │
Session 2
    │
    ▼
Attempts to update account 101
    │
    ▼
Waits for Session 1
```

When Session 1 executes:

```sql
COMMIT;
```

Or:

```sql
ROLLBACK;
```

The lock can be released, allowing Session 2 to proceed.

After the demonstration, roll back any remaining uncommitted changes.

### Why this matters for SRE

A database can be:

- Running normally.
- Reachable over port 1521.
- Accepting authentication.
- Using relatively little CPU.

Yet the application may still be slow because SQL operations are waiting for locks.

This can cause an increase in the P95 and P99 application latency metrics you previously examined using Prometheus.

---

# 34. Oracle database logs

Oracle produces several categories of logs and diagnostic information.

| Log type | Responsibility |
|---|---|
| Alert log | Major database events, startup, shutdown and errors |
| Listener log | Connection-related events |
| Trace files | Detailed database diagnostics |
| Audit records | Audited user actions |
| Application logs | Application-side database errors and request information |
| Redo logs | Database recovery information |

Redo logs are not ordinary application troubleshooting logs.

## Find Oracle diagnostic locations

```sql
SELECT name, value
FROM v$diag_info;
```

This can show the locations of diagnostic directories, alert logs and trace files.

## Check database alert information

Inside the Oracle environment:

```bash
adrci
```

List diagnostic homes:

```text
show homes
```

After selecting the appropriate diagnostic home:

```text
show alert -tail 50
```

## Container logs

```bash
docker logs --tail 100 oracle-db
```

Docker logs and Oracle diagnostic logs are not necessarily identical. Some database diagnostics are written to files inside the Oracle diagnostic directories.

For banking environments, these logs should follow the same data classification, redaction, encryption and access-control practices discussed earlier.

SQL statements, bind values, trace files and diagnostic output may contain confidential information.

---

# 35. Oracle monitoring with Prometheus and Grafana

Oracle Database does not automatically expose all its internal metrics in Prometheus format.

An exporter or monitoring integration is generally required.

```text
Oracle Database
       │
       │ Restricted monitoring queries
       ▼
Oracle Database Exporter
       │
       │ /metrics
       ▼
Prometheus
       │
       ▼
Grafana
       │
       ▼
SRE Dashboard
```

A dedicated monitoring user should be created with access only to the required database views.

Do not configure a monitoring exporter using `SYSDBA` credentials unless a specific, justified administrative operation genuinely requires them.

### Important database metrics

| Metric | Why it matters |
|---|---|
| Database availability | Determines whether the database is operational |
| Active sessions | Indicates current database workload |
| Total sessions | Helps detect connection exhaustion |
| Process utilization | Detects approaching database limits |
| Tablespace utilization | Prevents storage-related incidents |
| Query execution time | Detects slow database operations |
| Lock waits | Identifies transaction contention |
| Physical reads | Indicates disk I/O activity |
| Redo generation | Indicates database change activity |
| CPU utilization | Detects resource saturation |
| Connection pool utilization | Detects application connection bottlenecks |

The exact exporter metric names and required grants depend on the chosen exporter.

---

# 36. Oracle backup and recovery

Stopping a database and copying random database files is not a reliable general-purpose backup strategy.

Oracle provides database-aware backup and recovery tools.

| Tool | Responsibility |
|---|---|
| RMAN | Physical database backup and recovery |
| Data Pump Export (`expdp`) | Logical export of database objects and data |
| Data Pump Import (`impdp`) | Logical import |
| Archived redo logs | Support recovery to later points in time |
| Data Guard | Standby database and disaster recovery capabilities |
| Flashback features | Recovery from certain logical mistakes |

## RMAN

RMAN stands for Recovery Manager.

An authorized administrator can connect using:

```bash
rman target /
```

A basic backup command is:

```text
BACKUP DATABASE;
```

The complete backup strategy depends on whether the database is in `ARCHIVELOG` mode, its open state, recovery requirements and available storage.

## Docker volumes are not backups

```text
Docker Container
       │
       ▼
Docker Volume
       │
       ▼
EC2 Storage
```

A persistent volume protects against ordinary container replacement.

It does not automatically protect against:

- EC2 termination and storage deletion.
- Volume corruption.
- Accidental data deletion.
- Database corruption.
- Unauthorized modifications.
- Regional disasters.

For banking systems, backup encryption, retention, off-server storage and restoration testing are essential.

---

# 37. Oracle Database vs other database technologies

| Feature | Oracle Database | PostgreSQL | MySQL | SQLite |
|---|---|---|---|---|
| Architecture | Client-server | Client-server | Client-server | Embedded |
| Default network port | 1521 | 5432 | 3306 | None |
| SQL support | Yes | Yes | Yes | Yes |
| Procedural language | PL/SQL | PL/pgSQL | Stored program language | Limited |
| Users and roles | Yes | Yes | Yes | No comparable built-in server user model |
| Transactions | Yes | Yes | Yes | Yes |
| Enterprise HA options | RAC, Data Guard | Replication and HA tooling | Replication, InnoDB Cluster | Application-dependent |
| Licensing | Free and commercial editions | Open-source | Community and commercial editions | Public domain |
| Resource requirements | Often higher | Moderate | Moderate | Low |
| Common use | Enterprise, banking, ERP | General enterprise applications | Web applications | Local and embedded applications |

Oracle Database is commonly encountered in large enterprise environments because of its mature transaction processing, security, recovery, performance management and high-availability capabilities.

However, PostgreSQL is also a strong alternative for many enterprise applications, including financial systems.

The choice depends on application requirements, existing architecture, licensing, operational expertise and availability requirements.

---

# 38. Self-managed Oracle vs managed Oracle in AWS

For cloud and DevOps engineers, Oracle can be deployed in different ways.

| Feature | Oracle on EC2 | Oracle in Docker | Amazon RDS for Oracle |
|---|---|---|---|
| OS access | Yes | Host and container access | No direct underlying OS access |
| Database installation | Your responsibility | Container image | AWS-managed |
| Database patching | Your responsibility | Image and database lifecycle management | Managed according to service capabilities |
| Backup management | Your responsibility | Your responsibility | Managed backup capabilities |
| Infrastructure maintenance | Your responsibility | Your responsibility | AWS-managed |
| Administrative flexibility | High | High | Restricted |
| Training suitability | Good | Excellent for introductory labs | Good for managed database concepts |
| Production suitability | Depends on architecture | Requires careful engineering and support evaluation | Suitable for supported workloads |

For your current SRE and DevOps training, Docker is a convenient choice because participants can observe the database container, listener, processes, logs, network connections and storage without needing a separate managed database service.

---

# 39. Oracle database security best practices

For an actual banking application, the architecture should implement multiple layers of security.

| Security practice | Purpose |
|---|---|
| Private database subnet | Prevent unnecessary public exposure |
| Restricted security groups | Allow only authorized network connections |
| Separate application users | Isolate application identities |
| Least-privilege grants | Limit database operations |
| Dedicated schema owners | Separate object ownership from runtime access |
| Database roles | Simplify permission management |
| Bind variables | Prevent SQL injection through parameter values |
| Secret management | Avoid hardcoded database passwords |
| TLS/TCPS | Encrypt database network communication |
| Storage encryption | Protect data at rest |
| Auditing | Record authorized security-relevant operations |
| Restricted views | Expose only necessary columns and rows |
| Database backups | Support disaster recovery |
| Password rotation | Manage credential lifecycle |
| Connection pooling | Control database connection consumption |
| Monitoring | Detect availability and performance issues |

Oracle also offers advanced security capabilities, such as Virtual Private Database, Transparent Data Encryption and Data Redaction, subject to edition, feature and licensing requirements.

## A better banking application permission model

Instead of allowing an application user to directly modify account balances:

```sql
GRANT UPDATE ON bank_owner.accounts TO bank_app;
```

A stronger design can expose a controlled stored procedure:

```sql
GRANT EXECUTE ON bank_owner.transfer_funds TO bank_app;
```

The procedure would be responsible for enforcing approved transaction rules, validating parameters and performing the required database operations.

The application would not necessarily require direct update permissions on the underlying tables.

This approach helps separate business operations from unrestricted data manipulation.

---

# 40. Complete enterprise architecture

Combining the technologies from your SRE and DevOps training, a simplified banking application could use the following architecture.

```text
                         CUSTOMERS
                             │
                          HTTPS
                             │
                             ▼
                     LOAD BALANCER
                             │
                             ▼
                  KUBERNETES INGRESS
                             │
                             ▼
                   KUBERNETES SERVICE
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
          App Pod 1      App Pod 2      App Pod 3
              │              │              │
              └──────────────┼──────────────┘
                             │
                    Database Drivers
                    Connection Pools
                             │
                    Oracle Net / TCPS
                             │
                             ▼
                     ORACLE LISTENER
                             │
                             ▼
                      ORACLE DATABASE
                     ┌─────────────────┐
                     │ BANKING_PDB     │
                     │ Customers       │
                     │ Accounts        │
                     │ Transactions    │
                     └─────────────────┘
                             │
                             ▼
                     Persistent Storage
                             │
                             ▼
                    Backup and Recovery
```

Supporting infrastructure:

| Technology | Responsibility |
|---|---|
| Terraform | Provision AWS infrastructure |
| Ansible | Configure servers and deploy software |
| Shell scripting | Operational automation |
| Docker | Package applications |
| Kubernetes | Manage application workloads |
| Oracle Database | Store and process transactional data |
| Prometheus | Collect operational metrics |
| Grafana | Visualize infrastructure and application health |
| Loki | Store sanitized operational logs |
| Secret manager | Manage application credentials |
| GitHub Actions | Build, test and deploy applications |

---

# 41. Recommended learning sequence

| Level | Topics | Practical exercise |
|---|---|---|
| 1 — Fundamentals | SQL vs DBMS, client-server architecture | Understand database communication |
| 2 — Architecture | Instance, SGA, PGA, background processes | Inspect Oracle processes |
| 3 — Storage | Tablespaces, data files, redo and undo | Inspect database storage |
| 4 — Multitenant | CDB, PDB, services | Switch between containers |
| 5 — Networking | Listener, port, SID, service name | Test database connectivity |
| 6 — Administration | Users, schemas and quotas | Create database users |
| 7 — Security | System privileges, object privileges and roles | Implement least privilege |
| 8 — Application integration | Drivers, cursors, bind variables | Connect Python to Oracle |
| 9 — Application architecture | REST APIs and connection pooling | Deploy FastAPI application |
| 10 — Transactions | Commit, rollback, locks and ACID | Simulate a fund transfer |
| 11 — Troubleshooting | Listener errors, permissions and sessions | Diagnose database failures |
| 12 — SRE operations | Monitoring, logging and recovery | Monitor Oracle Database |

---

# 42. Important Oracle commands — Cheat sheet

| Command | Responsibility |
|---|---|
| `lsnrctl status` | Check Oracle Listener status |
| `lsnrctl services` | View registered database services |
| `sqlplus / as sysdba` | Connect using local administrative authentication |
| `SHOW USER` | Display current database user |
| `SHOW CON_NAME` | Display current database container |
| `SHOW PDBS` | List pluggable databases |
| `ALTER SESSION SET CONTAINER = FREEPDB1;` | Switch to application PDB |
| `CREATE USER` | Create a database identity |
| `CREATE ROLE` | Create a collection of privileges |
| `GRANT` | Provide privileges or roles |
| `REVOKE` | Remove privileges or roles |
| `COMMIT` | Commit a transaction |
| `ROLLBACK` | Undo uncommitted changes |
| `SELECT * FROM user_tables;` | View tables owned by the current user |
| `SELECT * FROM v$session;` | Inspect database sessions |
| `SELECT * FROM v$instance;` | Inspect instance information |
| `SELECT * FROM v$database;` | Inspect database information |
| `SELECT * FROM v$diag_info;` | Find diagnostic locations |
| `adrci` | Access Oracle diagnostic information |
| `rman target /` | Connect to Oracle Recovery Manager |

---

## Official learning resources

| Resource | Purpose |
|---|---|
| [Oracle Database Documentation](https://docs.oracle.com/en/database/?utm_source=chatgpt.com) | Database architecture and administration |
| [Oracle Database Free](https://www.oracle.com/database/free/?utm_source=chatgpt.com) | Free database edition |
| [Oracle Container Registry](https://container-registry.oracle.com/?utm_source=chatgpt.com) | Official Oracle container images |
| [Oracle Free Community Docker Images](https://github.com/gvenzl/oci-oracle-free?utm_source=chatgpt.com) | Convenient training container images |
| [Python OracleDB Documentation](https://python-oracledb.readthedocs.io/en/latest/?utm_source=chatgpt.com) | Python connectivity and connection pooling |
| [Oracle Live SQL](https://livesql.oracle.com/?utm_source=chatgpt.com) | Browser-based SQL practice |
| [FastAPI Documentation](https://fastapi.tiangolo.com/?utm_source=chatgpt.com) | Python REST API development |
| [Amazon RDS for Oracle Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Oracle.html?utm_source=chatgpt.com) | Managed Oracle databases on AWS |

---
