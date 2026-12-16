# Managed SQL Database Services — AWS, Azure and Google Cloud
## Complete Beginner-to-DevOps and SRE Guide with Incident Troubleshooting Labs

Managed SQL database services allow organizations to run relational databases without manually managing every aspect of the underlying database infrastructure, operating system, installation, patching, backups and high availability.

We will build upon the Oracle SQL, Linux, networking, Terraform and Ansible concepts discussed earlier.

The objective is not simply to understand how to create a database using a cloud console, but to understand how databases operate in production, how applications communicate with them, how permissions are managed, how failures occur and how an SRE or DevOps engineer troubleshoots those failures.

For the hands-on exercises, we will use **PostgreSQL as the common database engine across all three cloud providers**. This allows us to use the same application, SQL queries and troubleshooting methodology while understanding the differences between cloud platforms.

---

# Part 1 — Database Fundamentals

## 1. What Is a Managed Database?

Previously, when we installed Oracle Database on an EC2 instance using Docker, we were responsible for managing the entire database environment.

```text
Application
     |
     v
Oracle Database
     |
Docker Container
     |
Linux Operating System
     |
EC2 Instance
     |
EBS Storage
```

We were responsible for:

- Installing the database engine.
- Configuring the operating system.
- Managing database processes.
- Configuring the database listener.
- Managing storage.
- Installing security patches.
- Configuring backups.
- Monitoring database availability.
- Configuring replication.
- Recovering from failures.
- Managing database users and permissions.

A managed database service transfers many infrastructure and database maintenance responsibilities to the cloud provider.

```text
Application
     |
     | Database Protocol
     v
Managed Database Endpoint
     |
     v
Database Engine
     |
Cloud-Managed Infrastructure
```

You continue to manage the application, database schema, users, permissions, queries and business data.

The cloud provider manages the underlying infrastructure and provides mechanisms for database maintenance, backups, monitoring and high availability.

---

## 2. Self-Managed vs Managed Database

| Responsibility | Self-managed database on VM | Managed database |
|---|---|---|
| Physical infrastructure | Cloud provider | Cloud provider |
| Virtual machine management | Customer | Cloud provider |
| Operating system management | Customer | Cloud provider |
| Database installation | Customer | Cloud provider |
| Database patching | Customer | Provider-managed mechanisms |
| Backup configuration | Customer | Built-in capabilities |
| Backup retention policy | Customer | Customer configuration |
| High availability | Customer implementation | Provider-managed options |
| Database users | Customer | Customer |
| Database permissions | Customer | Customer |
| SQL query optimization | Customer | Customer |
| Application connectivity | Customer | Customer |
| Database schema | Customer | Customer |
| Data classification | Customer | Customer |
| Disaster recovery strategy | Customer | Shared responsibility |
| Security configuration | Customer | Shared responsibility |

Managed does not mean that the database requires no administration.

It means that database administrators and SRE engineers can focus more on database reliability, performance, security and application requirements instead of managing the underlying servers.

---

## 3. Database Service Models

There are multiple ways to run a database in the cloud.

| Model | Example | Management responsibility |
|---|---|---|
| On-premises | Oracle installed in a physical data center | Organization |
| IaaS | PostgreSQL installed on EC2 | Customer manages database and OS |
| Containerized | PostgreSQL running in Docker | Customer manages database lifecycle |
| Kubernetes | PostgreSQL managed by a database operator | Shared between customer and operator |
| Managed DBaaS | Amazon RDS, Cloud SQL | Provider manages underlying database infrastructure |
| Cloud-native database | Amazon Aurora, Google AlloyDB | Provider-managed cloud-optimized architecture |
| Serverless database | Aurora Serverless v2, Azure SQL serverless | Provider manages infrastructure with configurable compute scaling |

DBaaS stands for **Database as a Service**.

A serverless database still runs on servers. The difference is that customers have less direct responsibility for provisioning and scaling those servers.

---

# Part 2 — Managed SQL Services Across Cloud Providers

## 4. Managed Relational Database Services

| Database engine | AWS | Azure | Google Cloud |
|---|---|---|---|
| PostgreSQL | Amazon RDS for PostgreSQL | Azure Database for PostgreSQL Flexible Server | Cloud SQL for PostgreSQL |
| MySQL | Amazon RDS for MySQL | Azure Database for MySQL Flexible Server | Cloud SQL for MySQL |
| SQL Server | Amazon RDS for SQL Server | Azure SQL Database / SQL Managed Instance | Cloud SQL for SQL Server |
| Oracle | Amazon RDS for Oracle | Oracle Database@Azure | Oracle Database@Google Cloud |
| MariaDB | Amazon RDS for MariaDB | Self-managed or partner solutions | Self-managed or partner solutions |
| Cloud-optimized PostgreSQL | Amazon Aurora PostgreSQL | Azure Database for PostgreSQL offerings | AlloyDB for PostgreSQL |
| Cloud-optimized MySQL | Amazon Aurora MySQL | Azure Database for MySQL | Cloud SQL for MySQL |
| Distributed relational database | Aurora DSQL | Azure SQL Hyperscale for certain scaling requirements | Spanner |

These services are not necessarily exact equivalents. For example, Spanner, Aurora DSQL and Azure SQL Hyperscale have substantially different architectures and compatibility models.

---

## 5. Which Database Engine Should We Choose?

| Engine | Typical use case |
|---|---|
| PostgreSQL | Modern enterprise applications, APIs, financial applications |
| MySQL | Web applications, e-commerce, content management |
| Oracle | Enterprise banking, ERP and existing Oracle workloads |
| SQL Server | Microsoft enterprise applications and .NET ecosystems |
| MariaDB | MySQL-compatible workloads |
| Spanner | Globally distributed relational workloads requiring horizontal scaling |

For our multi-cloud training, PostgreSQL is a good choice because:

- It is open source.
- It is available as a managed service on all three clouds.
- It supports transactions and ACID properties.
- It has strong SQL capabilities.
- It integrates with Python, Java, Node.js and .NET.
- It provides extensive monitoring and troubleshooting capabilities.
- The same application can communicate with all three cloud services.

---

# Part 3 — Managed Database Architecture

## 6. What Happens When We Create a Managed Database?

Suppose we create a PostgreSQL instance using Amazon RDS.

We configure:

```text
Database Engine: PostgreSQL
Engine Version: Supported PostgreSQL version
Compute: Selected instance class
Storage: 20 GB
Database Name: banking
Administrator: dbadmin
Network: VPC
Backup Retention: Configured period
```

Conceptually, the cloud provider performs the following operations:

```text
Cloud Console / CLI / Terraform
                |
                v
         Cloud Management API
                |
                v
      Database Provisioning System
                |
       -------------------------
       |           |           |
    Compute      Storage     Network
       |           |           |
       -------------------------
                |
                v
        PostgreSQL Engine
                |
                v
         Database Endpoint
```

The cloud provider returns an endpoint that applications can use to communicate with the database.

Unlike an EC2 instance, you generally do not receive SSH access to the underlying database server.

---

## 7. Control Plane vs Data Plane

This distinction is extremely important for cloud engineers.

### Control plane

The control plane manages the database service itself.

Examples include:

- Creating a database instance.
- Increasing storage.
- Changing compute capacity.
- Configuring backup retention.
- Creating read replicas.
- Enabling high availability.
- Deleting a database instance.

Communication normally occurs through cloud APIs over HTTPS.

```text
Terraform / AWS CLI / Azure CLI / gcloud
                   |
                   | HTTPS 443
                   v
             Cloud Management API
                   |
                   v
             Database Service
```

### Data plane

The data plane is used to interact with the database engine and its data.

```text
Application / psql / DBeaver
              |
              | PostgreSQL Protocol
              | TCP 5432
              v
         PostgreSQL Database
```

Examples:

```sql
SELECT * FROM accounts;

INSERT INTO transactions (...);

UPDATE accounts SET balance = 5000;

COMMIT;
```

| Operation | Plane |
|---|---|
| Create RDS instance | Control plane |
| Increase Cloud SQL storage | Control plane |
| Enable Azure database HA | Control plane |
| Execute SELECT | Data plane |
| Create PostgreSQL table | Data plane |
| Grant SQL permissions | Data plane |
| Insert banking transaction | Data plane |

An engineer may have permission to create a managed database but not have permission to read the data stored inside it.

---

## 8. Cloud IAM vs Database Authentication

Suppose a company has three employees.

| Employee | Responsibility |
|---|---|
| Cloud engineer | Creates database infrastructure |
| Database administrator | Manages database schema and users |
| Application developer | Connects application to database |

These responsibilities require different permissions.

```text
Cloud IAM
    |
    v
Manage Database Infrastructure

Database Authentication
    |
    v
Connect to Database Engine

Database Authorization
    |
    v
Execute Permitted SQL Operations
```

An AWS IAM administrator is not automatically a PostgreSQL superuser.

An Azure subscription Owner is not automatically authorized to read application tables.

A Google Cloud Project Owner does not automatically have unrestricted SQL permissions.

Some managed services support identity-based database authentication, but database roles and privileges still need to be configured appropriately.

---

## 9. Database Instance vs Database vs Schema vs Table

Consider this PostgreSQL architecture:

```text
Managed PostgreSQL Instance
 |
 |-- postgres
 |
 |-- banking
 |    |
 |    |-- public
 |    |
 |    |-- bank
 |         |
 |         |-- customers
 |         |-- accounts
 |         |-- transactions
 |
 |-- reporting
      |
      |-- reports
```

| Component | Meaning |
|---|---|
| Instance | Running database service or server |
| Database | Logical database within the instance |
| Schema | Namespace containing database objects |
| Table | Stores structured data |
| Role | Database identity or permission grouping |
| Session | Active connection to the database |
| Transaction | Logical unit of database work |

A single PostgreSQL instance can contain multiple databases.

A single database can contain multiple schemas.

A schema can contain multiple tables, views, functions and other objects.

---

## 10. Database Endpoint

A database endpoint identifies where clients should connect.

Example endpoints:

```text
AWS RDS:

banking-db.xxxxxxxxx.us-east-1.rds.amazonaws.com

Azure PostgreSQL:

banking-db.postgres.database.azure.com

Google Cloud SQL:

Private IP address or connector-based connection
```

A database connection typically requires:

```text
Host
Port
Database Name
Username
Password or authentication token
TLS Configuration
```

Example:

```text
Host: banking-db.example.com
Port: 5432
Database: banking
User: bank_app
```

Use the supported endpoint rather than hardcoding an IP address obtained from DNS.

During maintenance or failover, the underlying IP address may change.

---

# Part 4 — Database Networking and Communication

## 11. How Does an Application Communicate With a Managed Database?

Consider a banking application running on a Linux virtual machine.

```text
Customer
    |
    | HTTPS 443
    v
Application Load Balancer
    |
    v
Python Banking Application
    |
    v
PostgreSQL Driver
    |
    | TCP 5432 + TLS
    v
Managed PostgreSQL Database
    |
    v
Persistent Database Storage
```

The communication process is:

1. The customer sends an HTTPS request.
2. The application receives the request.
3. The application validates the customer's identity and authorization.
4. The application obtains a database connection.
5. The PostgreSQL driver communicates with the database.
6. The database authenticates the database user.
7. The database checks SQL permissions.
8. The database executes the SQL statement.
9. Results are returned to the application.
10. The application returns an HTTP response.

The customer does not directly communicate with the database.

---

## 12. Common Database Ports

| Database | Default port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| Oracle | 1521 |
| Microsoft SQL Server | 1433 |

These ports are defaults and can vary depending on configuration.

A PostgreSQL application does not normally use HTTP to communicate with the database engine.

It uses the PostgreSQL wire protocol.

---

## 13. Public vs Private Database Access

### Public database access

```text
Application
     |
Internet
     |
Public Database Endpoint
```

Advantages:

- Easier initial connectivity.
- Useful for temporary training environments.
- Can connect from approved external networks.

Disadvantages:

- Increased exposure.
- Requires strict source IP restrictions.
- More security considerations.

### Private database access

```text
Cloud Virtual Network
 |
 |-- Application VM
 |       |
 |       | Private Network
 |       v
 |-- Managed Database
```

Advantages:

- No direct public database access.
- Better network isolation.
- Suitable for enterprise applications.
- Easier to enforce internal network policies.

For banking production environments, private database connectivity is generally preferred.

---

## 14. Networking Comparison Across Clouds

| Concept | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual network | VPC | Virtual Network (VNet) | VPC |
| Network subdivision | Subnet | Subnet | Regional subnet |
| Network access control | Security Groups | NSGs and service-specific controls | VPC firewall policies and service-specific controls |
| Private managed DB connectivity | VPC database networking | Private access / Private Endpoint options | Private Services Access / Private Service Connect |
| Public database access restriction | Security Group | Database firewall rules | Authorized networks or connector-based access |
| Private DNS | Route 53 Resolver/private DNS | Azure Private DNS | Cloud DNS |
| Network diagnostics | VPC Flow Logs | Network Watcher | VPC Flow Logs / Connectivity Tests |

The exact networking options depend on the managed database service and its deployment mode.

---

## 15. TLS Encryption

Without TLS, database communication may be exposed to interception on an untrusted network.

```text
Application
     |
     | Encrypted Database Connection
     v
Managed Database
```

PostgreSQL supports several SSL modes.

| SSL mode | Meaning |
|---|---|
| `disable` | Do not use TLS |
| `allow` | Try non-TLS first, then TLS if needed |
| `prefer` | Prefer TLS but allow fallback |
| `require` | Require TLS |
| `verify-ca` | Require TLS and validate the certificate authority |
| `verify-full` | Validate certificate authority and server hostname |

For production applications, use certificate verification where supported and properly configured.

Example:

```bash
psql "host=DATABASE_ENDPOINT \
port=5432 \
dbname=banking \
user=bank_app \
sslmode=verify-full \
sslrootcert=/path/to/provider-ca.pem"
```

The appropriate certificate and connection hostname depend on the cloud provider.

---

## 16. Connection Strings

A connection string provides the information required by a database driver.

### PostgreSQL URI

```text
postgresql://bank_app:PASSWORD@DATABASE_HOST:5432/banking
```

### JDBC

```text
jdbc:postgresql://DATABASE_HOST:5432/banking
```

### Python

```python
import psycopg

connection = psycopg.connect(
    host="DATABASE_HOST",
    port=5432,
    dbname="banking",
    user="bank_app",
    password="PASSWORD",
    sslmode="require",
)
```

Avoid hardcoding real passwords in source code.

Use environment variables, workload identity or a secrets manager.

---

# Part 5 — Amazon RDS

## 17. What Is Amazon RDS?

Amazon Relational Database Service is AWS's managed relational database service.

Official reference: [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html?utm_source=chatgpt.com).

RDS supports multiple database engines, including PostgreSQL, MySQL, MariaDB, Oracle and SQL Server.

```text
AWS Region
 |
 VPC
 |
 |-- Application Subnet
 |     |
 |     EC2 Application Server
 |
 |-- Database Subnet Group
       |
       Amazon RDS
       |
       Managed Storage
```

---

## 18. Important Amazon RDS Components

| Component | Purpose |
|---|---|
| DB instance | Managed database compute |
| DB engine | PostgreSQL, MySQL, Oracle and others |
| DB instance class | CPU and memory capacity |
| DB subnet group | Subnets eligible to host database resources |
| Security Group | Controls network connectivity |
| Parameter group | Database engine configuration |
| Option group | Additional engine-specific features |
| Automated backup | Backup and transaction-log-based recovery |
| Manual snapshot | User-initiated database snapshot |
| Multi-AZ | High availability |
| Read replica | Read scaling and selected recovery scenarios |
| RDS Proxy | Managed database connection pooling for supported engines |
| CloudWatch | Infrastructure monitoring |
| Enhanced Monitoring | Additional operating system metrics |
| Database Insights | Database performance analysis |

Option groups are relevant to particular engines and are not required for every PostgreSQL deployment.

---

## 19. RDS Single-AZ Architecture

```text
Availability Zone A
 |
 |-- Application
 |
 |-- RDS Primary Database
       |
       Storage
```

Single-AZ is suitable for:

- Training.
- Development.
- Testing.
- Applications that can tolerate longer recovery times.

It does not provide the same availability guarantees as an appropriately configured Multi-AZ deployment.

---

## 20. RDS Multi-AZ Architecture

A traditional Multi-AZ DB instance deployment uses a primary database and a standby in another Availability Zone.

```text
Availability Zone A       Availability Zone B

Primary Database -------- Standby Database
        |                 Replication
        |
Application Endpoint
```

If the primary fails, RDS can initiate failover to the standby.

The application continues using the managed endpoint, but existing database connections may be interrupted.

Traditional Multi-AZ standby instances do not serve normal application read traffic.

RDS Multi-AZ DB clusters have a different architecture, with a writer and readable instances across Availability Zones.

---

## 21. RDS Read Replicas

Read replicas allow read-heavy workloads to be distributed.

```text
                     Application
                          |
              -----------------------
              |                     |
          Write Queries         Read Queries
              |                     |
          Primary DB            Read Replica
              |                     ^
              ------ Replication ----
```

Example banking use case:

| Primary database | Read replica |
|---|---|
| Money transfers | Account statement reporting |
| Balance updates | Historical transaction reports |
| Transaction creation | Analytics queries |
| Customer updates | Dashboard queries |

Read replicas may experience replication lag.

Do not send queries requiring immediate read-after-write consistency to an asynchronous replica without an appropriate consistency strategy.

---

## 22. Amazon RDS vs Aurora

Amazon Aurora is a cloud-optimized relational database engine compatible with PostgreSQL or MySQL.

```text
                 Aurora Writer
                       |
              Aurora Cluster Storage
                       |
         Distributed Storage Across AZs
                       |
                 Aurora Readers
```

| Feature | RDS PostgreSQL | Aurora PostgreSQL |
|---|---|---|
| Database engine | PostgreSQL | PostgreSQL-compatible Aurora |
| Storage architecture | Managed instance storage | Distributed cluster storage |
| Read scaling | Read replicas | Aurora readers |
| High availability | Multi-AZ options | Cluster-based architecture |
| Serverless option | Not standard RDS instance model | Aurora Serverless v2 |
| Compatibility | Managed PostgreSQL | PostgreSQL compatibility with differences |
| Typical use | General relational workloads | Demanding cloud-native workloads |

Aurora is not automatically the better choice for every application. Workload characteristics, compatibility and cost should determine the selection.

---

## 23. RDS Management Commands

Assuming AWS CLI is installed and authenticated:

```bash
aws sts get-caller-identity
```

List RDS instances:

```bash
aws rds describe-db-instances \
  --region us-east-1 \
  --query 'DBInstances[*].[DBInstanceIdentifier,Engine,DBInstanceStatus,Endpoint.Address]' \
  --output table
```

Inspect a specific database:

```bash
aws rds describe-db-instances \
  --db-instance-identifier banking-db \
  --region us-east-1
```

| Flag | Purpose |
|---|---|
| `--region` | Select AWS region |
| `--db-instance-identifier` | Select database instance |
| `--query` | Filter response using JMESPath |
| `--output table` | Format output as a table |

List snapshots:

```bash
aws rds describe-db-snapshots \
  --db-instance-identifier banking-db \
  --region us-east-1
```

These commands use the AWS management API, not the PostgreSQL data plane.

---

# Part 6 — Microsoft Azure Managed SQL Services

## 24. Understanding Azure Database Services

Azure offers several different managed relational database services.

| Service | Database engine or compatibility |
|---|---|
| Azure SQL Database | Microsoft SQL Server-based PaaS |
| Azure SQL Managed Instance | Broad SQL Server instance compatibility |
| SQL Server on Azure VM | Self-managed SQL Server |
| Azure Database for PostgreSQL Flexible Server | PostgreSQL |
| Azure Database for MySQL Flexible Server | MySQL |
| Oracle Database@Azure | Oracle database services integrated with Azure |

The term **Azure SQL** generally refers to Microsoft's SQL Server-based database offerings, not every SQL database available on Azure.

---

## 25. Azure SQL Database Architecture

```text
Azure Subscription
 |
 Resource Group
 |
 Azure SQL Logical Server
 |
 |-- Database 1
 |-- Database 2
 |-- Database 3
```

An Azure SQL logical server is an administrative and connectivity boundary.

It is not equivalent to a customer-managed virtual machine running SQL Server.

Azure SQL Database supports individual databases and elastic pools.

---

## 26. Azure SQL Database vs SQL Managed Instance

| Feature | Azure SQL Database | Azure SQL Managed Instance | SQL Server on Azure VM |
|---|---|---|---|
| Infrastructure management | Azure | Azure | Customer |
| OS access | No | No | Yes |
| Database-level PaaS | Yes | Instance-oriented PaaS | No |
| SQL Server compatibility | High, with differences | Broader instance compatibility | Full engine access subject to edition |
| SQL Server Agent | Not traditional SQL Server Agent | Supported | Supported |
| Cross-database functionality | More limited | Broader support | Supported |
| Typical scenario | New cloud applications | Existing SQL Server migrations | Maximum control |

For a new .NET application, Azure SQL Database may be suitable.

For an existing enterprise application that depends on SQL Server instance-level features, Managed Instance may be more appropriate.

---

## 27. Azure Database for PostgreSQL Flexible Server

Official reference: [Azure Database for PostgreSQL Documentation](https://learn.microsoft.com/en-us/azure/postgresql/?utm_source=chatgpt.com).

```text
Azure Virtual Network
 |
 |-- Linux Application VM
 |
 |-- PostgreSQL Flexible Server
       |
       Managed Storage
```

Important capabilities include:

| Component | Purpose |
|---|---|
| Flexible Server | Managed PostgreSQL server |
| Compute tier | CPU and memory selection |
| Storage | Persistent database storage |
| Server parameters | PostgreSQL configuration |
| Firewall rules | Public access restrictions |
| Private networking | Internal connectivity |
| High availability | Supported standby configurations |
| Read replicas | Read scaling |
| Automated backups | Recovery capabilities |
| Azure Monitor | Metrics and alerts |
| Microsoft Entra authentication | Supported identity-based access |

---

## 28. Azure PostgreSQL Compute Tiers

| Tier | Typical workload |
|---|---|
| Burstable | Development, training and low-traffic workloads |
| General Purpose | Business applications and balanced workloads |
| Memory Optimized | Memory-intensive databases |

Burstable compute can experience performance degradation when CPU credits are exhausted.

This is similar in principle to burstable EC2 and RDS instance families.

---

## 29. Azure SQL Elastic Pools

Suppose an organization has 50 customer databases.

Each database has different peak usage times.

Instead of allocating separate fixed compute capacity to each database, an elastic pool allows databases to share a resource pool.

```text
              Elastic Pool
                   |
       -------------------------
       |           |           |
      DB1         DB2         DB3
       |           |           |
       Shared Compute Resources
```

Elastic pools are an Azure SQL Database feature.

They should not be confused with PostgreSQL connection pooling.

---

## 30. Azure SQL Serverless and Hyperscale

| Offering | Purpose |
|---|---|
| Azure SQL serverless | Configurable compute autoscaling and supported auto-pause scenarios |
| Azure SQL Hyperscale | Large-scale database storage and compute architecture |
| Provisioned compute | Predictable allocated compute capacity |
| Elastic pool | Shared resources across multiple databases |

These are Azure SQL Database capabilities, not generic features of every Azure-managed database engine.

---

## 31. Azure PostgreSQL Management Commands

Authenticate:

```bash
az login
```

List subscriptions:

```bash
az account list --output table
```

Select subscription:

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

List PostgreSQL servers:

```bash
az postgres flexible-server list \
  --resource-group sre-sql-lab \
  --output table
```

Inspect server:

```bash
az postgres flexible-server show \
  --resource-group sre-sql-lab \
  --name YOUR_SERVER_NAME
```

List server parameters:

```bash
az postgres flexible-server parameter list \
  --resource-group sre-sql-lab \
  --server-name YOUR_SERVER_NAME \
  --output table
```

| Flag | Purpose |
|---|---|
| `--resource-group` | Azure resource grouping boundary |
| `--name` | Resource name |
| `--server-name` | PostgreSQL server name |
| `--output table` | Human-readable output |

---

# Part 7 — Google Cloud SQL

## 32. What Is Cloud SQL?

Cloud SQL is Google Cloud's managed relational database service.

It supports:

- PostgreSQL.
- MySQL.
- Microsoft SQL Server.

Official reference: [Google Cloud SQL Documentation](https://cloud.google.com/sql/docs?utm_source=chatgpt.com).

```text
Google Cloud Project
 |
 VPC
 |
 |-- Compute Engine VM
 |
 |-- Cloud SQL Instance
       |
       Managed Storage
```

---

## 33. Important Cloud SQL Components

| Component | Purpose |
|---|---|
| Cloud SQL instance | Managed database server |
| Database version | Database engine and version |
| Machine configuration | CPU and memory |
| Database flags | Engine configuration |
| Public IP | External connectivity option |
| Private IP | Internal connectivity option |
| Authorized networks | Approved direct public connection sources |
| Cloud SQL Auth Proxy | Authenticated, encrypted connection mechanism |
| Cloud SQL Connectors | Language-specific connection libraries |
| High availability | Regional standby architecture |
| Read replicas | Read scaling |
| Cloud Monitoring | Metrics and alerts |
| Query Insights | Database query analysis |
| Automated backups | Database recovery |
| Point-in-time recovery | Recovery to supported earlier timestamps |

---

## 34. Cloud SQL Auth Proxy

Cloud SQL Auth Proxy is particularly important for understanding Google Cloud database connectivity.

```text
Python Application
       |
       | localhost:5432
       v
Cloud SQL Auth Proxy
       |
       | Authenticated and encrypted connection
       v
Cloud SQL Instance
```

The application can connect to a local TCP port exposed by the proxy.

The proxy establishes an authenticated and encrypted connection to Cloud SQL.

Benefits include:

- Simplified certificate handling.
- Integration with Google Cloud IAM.
- Reduced need for authorized public IP networks when using supported proxy connectivity.
- Consistent connection mechanisms.

However:

- The proxy does not create network connectivity where none exists.
- Private IP connections still require a valid private network path.
- The proxy does not automatically grant SQL table permissions.
- The proxy is not a database connection pool.

---

## 35. Cloud SQL Instance Connection Name

Google Cloud SQL uses an instance connection name in this format:

```text
PROJECT_ID:REGION:INSTANCE_NAME
```

Example:

```text
sre-training:us-central1:banking-db
```

Retrieve it:

```bash
gcloud sql instances describe banking-db \
  --format="value(connectionName)"
```

Using the Auth Proxy:

```bash
cloud-sql-proxy \
  --address 127.0.0.1 \
  --port 5432 \
  PROJECT_ID:REGION:banking-db
```

The proxy binary must be installed separately using the official installation instructions.

Reference: [Cloud SQL Auth Proxy](https://cloud.google.com/sql/docs/postgres/sql-proxy?utm_source=chatgpt.com).

The application then connects to:

```text
Host: 127.0.0.1
Port: 5432
Database: banking
User: bank_app
```

The identity running the proxy requires appropriate Cloud SQL connection permissions.

---

## 36. Cloud SQL IAM Database Authentication

There are two separate concepts:

| Mechanism | Purpose |
|---|---|
| Cloud SQL IAM connectivity | Authorizes connecting through Google Cloud mechanisms |
| IAM database authentication | Authenticates a supported database user using IAM identity |
| SQL grants | Authorizes operations on database objects |

For supported engines and configurations, IAM database authentication can reduce reliance on long-lived database passwords.

The database identity still needs appropriate PostgreSQL or MySQL privileges.

---

## 37. Cloud SQL vs AlloyDB vs Spanner

| Feature | Cloud SQL | AlloyDB | Spanner |
|---|---|---|---|
| Architecture | Managed traditional database | Cloud-optimized PostgreSQL-compatible database | Distributed relational database |
| Engines | PostgreSQL, MySQL, SQL Server | PostgreSQL compatibility | GoogleSQL and PostgreSQL dialect support |
| Typical workload | General applications | Demanding PostgreSQL workloads | Large distributed applications |
| Read scaling | Read replicas | Read pools | Distributed architecture |
| Global distribution | Depends on replication configuration | Supported replication capabilities | Core architectural capability |
| Migration complexity | Generally lower | Compatibility assessment needed | Often requires application and schema assessment |

Spanner's PostgreSQL dialect does not make it a drop-in PostgreSQL server.

---

## 38. Google Cloud SQL Management Commands

Authenticate:

```bash
gcloud auth login
```

Select project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

List instances:

```bash
gcloud sql instances list
```

Inspect instance:

```bash
gcloud sql instances describe banking-db
```

List databases:

```bash
gcloud sql databases list \
  --instance=banking-db
```

List database users:

```bash
gcloud sql users list \
  --instance=banking-db
```

List backups:

```bash
gcloud sql backups list \
  --instance=banking-db
```

These operations use Google Cloud APIs.

They do not replace SQL queries for inspecting table-level database permissions.

---

# Part 8 — Database Users and Permissions

## 39. Understanding Database Roles

PostgreSQL uses roles to represent users and permission groups.

A role can have login capability.

```sql
CREATE ROLE bank_app LOGIN;
```

A role can also be used only as a permission group.

```sql
CREATE ROLE bank_readonly NOLOGIN;
```

Architecture:

```text
PostgreSQL Instance
 |
 |-- Database Administrator
 |
 |-- bank_owner
 |     Owns schema and tables
 |
 |-- bank_app
 |     Executes application operations
 |
 |-- bank_report
 |     Reads approved reporting data
 |
 |-- bank_monitor
       Reads approved monitoring information
```

Applications should not connect using the database administrator account.

---

## 40. Recommended Database Permission Model

| Role | Responsibility |
|---|---|
| Cloud administrator | Manages cloud database resources |
| Database administrator | Database maintenance and access administration |
| Schema owner | Owns database objects |
| Migration user | Performs approved schema changes |
| Application user | Executes business operations |
| Reporting user | Reads approved reporting data |
| Monitoring user | Collects approved database metrics |
| Backup operator | Manages approved recovery operations |

The exact administrative privileges available vary by cloud provider.

Managed PostgreSQL administrator accounts generally do not have unrestricted access equivalent to a self-managed PostgreSQL operating system superuser.

---

## 41. System-Level vs Database-Level vs Object-Level Permissions

| Permission level | Example |
|---|---|
| Cloud resource | Create an RDS instance |
| Database role | Create a database |
| Database | Connect to `banking` |
| Schema | Access objects in schema `bank` |
| Table | SELECT from accounts |
| Column | UPDATE only balance column |
| Function | Execute an approved transfer function |
| Row | Access rows permitted by row-level security |

Example:

```sql
GRANT CONNECT ON DATABASE banking TO bank_app;
```

```sql
GRANT USAGE ON SCHEMA bank TO bank_app;
```

```sql
GRANT SELECT ON bank.accounts TO bank_app;
```

```sql
GRANT UPDATE (balance) ON bank.accounts TO bank_app;
```

The application user can read the accounts table and update the permitted column.

It does not automatically receive permission to drop the table.

---

## 42. GRANT and REVOKE

Grant access:

```sql
GRANT SELECT ON bank.accounts TO bank_report;
```

Remove access:

```sql
REVOKE SELECT ON bank.accounts FROM bank_report;
```

Inspect permission:

```sql
SELECT has_table_privilege(
    'bank_report',
    'bank.accounts',
    'SELECT'
);
```

Example result:

```text
true
```

This is similar to assigning permissions through Linux groups or AWS IAM groups, but PostgreSQL authorization applies inside the database.

---

## 43. Database Authentication Options

| Authentication | AWS RDS | Azure PostgreSQL | Google Cloud SQL |
|---|---|---|---|
| Database username/password | Yes | Yes | Yes |
| IAM database authentication | Supported configurations | Microsoft Entra authentication | Supported IAM DB authentication |
| Managed secrets integration | AWS Secrets Manager | Azure Key Vault | Google Secret Manager |
| Short-lived identity credentials | Supported | Supported | Supported |

Identity-based authentication reduces some password management risks, but requires correct configuration and application support.

---

# Part 9 — Database Storage and Performance

## 44. Understanding Database Storage

A managed database still needs persistent storage.

```text
SQL Query
    |
PostgreSQL Engine
    |
Shared Buffers
    |
Operating System / Storage Layer
    |
Persistent Database Storage
```

Storage contains:

| Component | Purpose |
|---|---|
| Table data | Actual records |
| Indexes | Faster data access |
| WAL | Write-ahead log records |
| Temporary files | Sorting and intermediate operations |
| Database metadata | Object and system information |

A database with 10 GB of business data may require significantly more than 10 GB of allocated storage because of indexes, WAL, temporary operations and maintenance overhead.

---

## 45. Write-Ahead Logging

PostgreSQL uses WAL — Write-Ahead Logging.

Suppose an application transfers money between two accounts.

```sql
BEGIN;

UPDATE bank.accounts
SET balance = balance - 500
WHERE account_id = 101;

UPDATE bank.accounts
SET balance = balance + 500
WHERE account_id = 102;

COMMIT;
```

Conceptually:

```text
Application Transaction
          |
          v
Database Changes in Memory
          |
          v
WAL Records
          |
          v
Durable Commit
          |
          v
Data Pages Written to Storage
```

Under normal durable commit settings, WAL records are made durable before the database acknowledges a successful commit.

WAL supports crash recovery, replication and point-in-time recovery.

WAL is not the same as an application audit log.

---

## 46. CPU, Memory, IOPS and Throughput

| Resource | Database impact |
|---|---|
| CPU | SQL execution, sorting, joins, aggregation |
| Memory | Caching, query execution, connection overhead |
| Storage capacity | Tables, indexes, WAL and temporary files |
| IOPS | Number of storage operations |
| Throughput | Amount of data transferred per second |
| Network bandwidth | Application and replication communication |
| Storage latency | Time required for storage operations |

Example:

A database may have only 30% CPU utilization but still be slow because it is waiting for storage operations.

Increasing CPU would not necessarily solve that problem.

---

## 47. Vertical vs Horizontal Scaling

### Vertical scaling

```text
2 vCPU / 4 GB RAM
         |
         v
4 vCPU / 16 GB RAM
         |
         v
8 vCPU / 32 GB RAM
```

Increase resources available to a database instance.

### Horizontal read scaling

```text
                 Application
                      |
        ----------------------------
        |             |            |
      Writer       Reader 1     Reader 2
```

Add read replicas to distribute read operations.

Traditional read replicas do not automatically increase primary write capacity.

For horizontal write scaling, consider workload partitioning, sharding or a database architecture designed for distributed writes.

---

## 48. Database Indexes

Suppose the transactions table contains 10 million rows.

Query:

```sql
SELECT *
FROM bank.transactions
WHERE account_id = 101;
```

Without a suitable index, PostgreSQL may scan a large portion of the table.

Create an index:

```sql
CREATE INDEX idx_transactions_account_id
ON bank.transactions(account_id);
```

Conceptually:

```text
Without Index:

Search many table rows

With Index:

Locate relevant index entries
          |
          v
Retrieve matching table rows
```

Indexes improve many read operations but also consume storage and introduce additional work during inserts, updates and deletes.

Creating an index is not automatically beneficial for every query.

---

## 49. EXPLAIN and EXPLAIN ANALYZE

Inspect a query execution plan:

```sql
EXPLAIN
SELECT *
FROM bank.transactions
WHERE account_id = 101;
```

Execute the query and collect actual execution information:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM bank.transactions
WHERE account_id = 101;
```

| Operation | Meaning |
|---|---|
| Sequential Scan | Reads table rows sequentially |
| Index Scan | Uses an index to locate rows |
| Bitmap Heap Scan | Retrieves rows using bitmap index results |
| Nested Loop | Join strategy |
| Hash Join | Join strategy using hashing |
| Sort | Sort operation |
| Buffers | Information about buffer usage |
| Execution Time | Measured query execution time |

**EXPLAIN ANALYZE actually executes the statement.**

Do not casually use it with production UPDATE or DELETE statements.

---

## 50. Connection Pooling

Suppose our application has 20 Kubernetes pods.

Each pod opens 20 database connections.

```text
20 Pods × 20 Connections = 400 Database Connections
```

Each database connection consumes resources.

```text
Application Requests
        |
        v
Connection Pool
        |
        v
Reusable Database Connections
```

Connection pooling allows application requests to reuse existing connections.

| Solution | Platform |
|---|---|
| Application connection pool | All clouds |
| PgBouncer | PostgreSQL |
| RDS Proxy | Supported AWS RDS/Aurora engines |
| Managed PgBouncer | Supported Azure PostgreSQL configurations |
| Cloud SQL Managed Connection Pooling | Supported Cloud SQL configurations |
| HikariCP | Java |
| psycopg_pool | Python |
| SQLAlchemy Pool | Python |

A database proxy and a connection pool are not necessarily the same thing.

---

# Part 10 — High Availability and Disaster Recovery

## 51. High Availability vs Disaster Recovery

| High availability | Disaster recovery |
|---|---|
| Reduces downtime from component failures | Recovers from major disasters |
| Often uses multiple Availability Zones | May use multiple regions |
| Automated failover mechanisms | Recovery or failover procedures |
| Protects service availability | Protects business continuity |

A highly available database is not automatically protected against every form of data loss.

For example, an accidental DELETE statement can be replicated to the standby database.

---

## 52. RPO and RTO

### Recovery Point Objective — RPO

How much data loss can the business tolerate?

```text
RPO = 5 minutes
```

The business can tolerate losing at most five minutes of data under the defined disaster scenario.

### Recovery Time Objective — RTO

How long can the application remain unavailable?

```text
RTO = 30 minutes
```

The recovery process should restore the required service within 30 minutes.

| Scenario | Example RPO | Example RTO |
|---|---:|---:|
| Development database | 24 hours | 8 hours |
| Reporting application | 1 hour | 2 hours |
| E-commerce transactions | 5 minutes | 30 minutes |
| Critical banking workload | Very low | Very low |

These are illustrative business targets, not cloud-provider guarantees.

---

## 53. Backup vs Snapshot vs Replica

| Mechanism | Purpose |
|---|---|
| Automated backup | Scheduled recoverability |
| Manual snapshot | User-initiated recovery point |
| Read replica | Read scaling and selected recovery scenarios |
| Standby | High availability |
| Logical export | Portable schema and data backup |
| Point-in-time recovery | Restore database to a supported earlier time |

A replica is not a substitute for a backup.

If corrupted or accidentally deleted data is replicated, the replica may contain the same problem.

---

## 54. Point-in-Time Recovery

Suppose an administrator accidentally deletes transaction records at 14:05.

```text
13:00 ---- Backup
13:30 ---- Normal Transactions
14:00 ---- Normal Transactions
14:04 ---- Last Desired Recovery Point
14:05 ---- Accidental DELETE
14:10 ---- Incident Detected
```

Point-in-time recovery can restore a database to an eligible time before the incident.

Managed database services generally restore to a new instance or server rather than simply rewinding the existing production database.

```text
Original Database
       |
Backup + Transaction Logs
       |
       v
Restored Database
       |
Validate Recovered Data
       |
Recover Required Records or Switch Application
```

---

## 55. High Availability Comparison

| Feature | AWS RDS PostgreSQL | Azure PostgreSQL | Google Cloud SQL |
|---|---|---|---|
| Basic deployment | Single-AZ | Non-HA server | Zonal instance |
| HA deployment | Multi-AZ | Supported HA configurations | Regional HA |
| Read replicas | Yes | Yes | Yes |
| Automated failover | HA configurations | HA configurations | HA configurations |
| Automated backups | Yes | Yes | Yes |
| PITR | Supported | Supported | Supported |
| Cross-region recovery | Supported options | Supported options | Supported options |

Availability, replication, backup retention and failover behavior depend on engine version, region, service tier and configuration.

---

# Part 11 — Database Monitoring and Observability

## 56. Monitoring Architecture

```text
Application
     |
     v
Managed PostgreSQL
     |
     | Database Metrics
     v
Cloud Monitoring Platform
     |
     v
Dashboards and Alerts
     |
     v
SRE Team
```

We should monitor both the database and the application.

---

## 57. Important Database Metrics

| Metric | What it indicates |
|---|---|
| CPU utilization | Query processing load |
| Available memory | Memory pressure |
| Active connections | Connection utilization |
| Free storage | Remaining database capacity |
| Read/write IOPS | Storage operation volume |
| Read/write latency | Storage performance |
| Transaction rate | Database workload |
| Query duration | SQL performance |
| Lock waits | Transactions waiting for locks |
| Deadlocks | Conflicting transaction dependencies |
| Replication lag | Replica freshness |
| Cache hit ratio | Cache effectiveness |
| Temporary file usage | Query operations spilling to disk |
| Failed connections | Authentication or connectivity issues |
| Backup status | Recovery readiness |
| Application error rate | Customer-facing impact |

Do not monitor only CPU and memory.

A database can have normal CPU utilization while the application is unavailable because of locks, exhausted connections or permission failures.

---

## 58. Monitoring Tools Across Clouds

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Infrastructure metrics | CloudWatch | Azure Monitor | Cloud Monitoring |
| Database query analysis | CloudWatch Database Insights | PostgreSQL monitoring and Query Store capabilities | Query Insights |
| Database logs | CloudWatch Logs integrations | Azure Monitor Logs / Log Analytics | Cloud Logging |
| Alerts | CloudWatch Alarms | Azure Monitor Alerts | Cloud Monitoring Alerting |
| Audit of cloud API changes | CloudTrail | Azure Activity Log | Cloud Audit Logs |
| External dashboards | Grafana | Grafana | Grafana |

Database audit logs and cloud management audit logs are different.

CloudTrail, for example, can record management API operations but does not automatically record every SQL statement executed inside PostgreSQL.

---

## 59. Prometheus and Managed Databases

Prometheus cannot normally access the underlying operating system of a managed database.

Instead, we can use:

```text
Managed Database
       |
       | SQL Monitoring Queries
       v
PostgreSQL Exporter
       |
       v
Prometheus
       |
       v
Grafana
```

Alternatively:

```text
Cloud Database Metrics
          |
Cloud Monitoring API
          |
Grafana Cloud Data Source
```

A PostgreSQL exporter should use a dedicated monitoring identity with only the required permissions.

---

## 60. Important PostgreSQL Monitoring Queries

### Current connections

```sql
SELECT COUNT(*)
FROM pg_stat_activity;
```

### Connections by state

```sql
SELECT state, COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

### Maximum connections

```sql
SHOW max_connections;
```

### Active queries

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    now() - query_start AS duration
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
```

### Database size

```sql
SELECT pg_size_pretty(
    pg_database_size(current_database())
);
```

### Largest tables

```sql
SELECT
    schemaname,
    relname,
    pg_size_pretty(
        pg_total_relation_size(relid)
    ) AS total_size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;
```

### Blocked sessions

```sql
SELECT
    pid,
    usename,
    wait_event_type,
    wait_event,
    pg_blocking_pids(pid) AS blocking_pids
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

These queries may require appropriate monitoring privileges to see details of other users' sessions.

---

# Part 12 — Managed Database Security

## 61. Security Layers

A secure database architecture contains multiple independent controls.

```text
Network Security
       |
TLS Encryption
       |
Database Authentication
       |
Database Authorization
       |
Application Authorization
       |
Data Encryption
       |
Audit and Monitoring
```

A successful network connection does not imply successful database authentication.

Successful database authentication does not imply permission to access every table.

---

## 62. Encryption at Rest vs Encryption in Transit

| Encryption | Purpose |
|---|---|
| At rest | Protect stored database files and backups |
| In transit | Protect data moving across the network |
| Application-level encryption | Protect selected sensitive fields |
| Tokenization | Replace sensitive identifiers with controlled references |

Cloud providers provide key management services.

| AWS | Azure | Google Cloud |
|---|---|---|
| AWS KMS | Azure Key Vault / Managed HSM | Cloud KMS |

Encryption at rest does not prevent an authorized database user from executing an allowed SELECT query.

Database permissions remain essential.

---

## 63. Database Secrets Management

| Cloud | Recommended native service |
|---|---|
| AWS | AWS Secrets Manager |
| Azure | Azure Key Vault |
| Google Cloud | Secret Manager |

Architecture:

```text
Application Workload Identity
             |
             v
       Secrets Manager
             |
             v
      Database Credential
             |
             v
       Managed Database
```

Avoid storing credentials in:

```text
Git repositories
Docker images
Terraform variables committed to Git
Application source code
Plaintext configuration files
Application logs
```

Terraform state can also contain sensitive database configuration. Marking a variable as sensitive does not automatically encrypt the state file.

---

## 64. Banking Database Security Practices

| Area | Recommended practice |
|---|---|
| Database networking | Private access |
| Database identity | Dedicated application account |
| Administrator access | Restricted and audited |
| SQL queries | Parameterized queries |
| Customer data | Classification and controlled access |
| Database logs | Redaction and restricted access |
| Backups | Encryption and tested recovery |
| Credentials | Rotation or supported short-lived authentication |
| Reporting | Read-only views or restricted schemas |
| Production changes | Approved migrations |
| Monitoring | Dedicated monitoring role |
| Availability | HA based on business requirements |
| Disaster recovery | Tested recovery procedures |

For real banking systems, financial transactions should use carefully designed transactional procedures and application authorization controls.

The demonstration application below is not intended to implement a production banking transaction system.

---

# Part 13 — Common Database Incidents

## 65. Understanding Database Troubleshooting Layers

When an application cannot communicate with a database, troubleshoot in layers.

```text
Application
     |
Application Configuration
     |
Database Driver
     |
DNS Resolution
     |
Network Routing
     |
Firewall / Security Group
     |
TCP Connection
     |
TLS Negotiation
     |
Database Authentication
     |
Database Authorization
     |
SQL Execution
     |
Database Resources
     |
Storage / Replication
```

Changing the database password will not solve a network routing problem.

Increasing database compute capacity will not solve a missing table permission.

---

## 66. Common Database Errors

| Error or symptom | Likely cause |
|---|---|
| Connection timed out | Firewall, routing, network path |
| Connection refused | Incorrect port, unavailable listener or rejected connection |
| Could not translate host name | DNS or incorrect endpoint |
| Password authentication failed | Incorrect credentials |
| Database does not exist | Incorrect database name |
| Permission denied for schema | Missing schema USAGE privilege |
| Permission denied for table | Missing object privilege |
| Relation does not exist | Wrong schema, table or search path |
| Too many connections | Connection exhaustion |
| Canceling statement due to statement timeout | Slow or blocked query |
| Canceling statement due to lock timeout | Lock contention |
| Deadlock detected | Circular transaction dependency |
| Read-only transaction | Write operation against read-only connection |
| No space left on device | Storage exhaustion |
| Certificate verification failed | TLS trust or hostname problem |
| Server closed connection unexpectedly | Restart, failover or connection interruption |

---

## 67. PostgreSQL SQLSTATE Error Codes

Applications can use SQLSTATE codes to classify database failures.

| SQLSTATE | Meaning |
|---|---|
| `28P01` | Invalid password |
| `3D000` | Invalid database name |
| `42501` | Insufficient privilege |
| `42P01` | Undefined table |
| `23505` | Unique constraint violation |
| `23503` | Foreign key violation |
| `23514` | Check constraint violation |
| `53300` | Too many connections |
| `55P03` | Lock not available |
| `57014` | Query canceled |
| `40P01` | Deadlock detected |
| `40001` | Serialization failure |
| `25006` | Read-only SQL transaction |
| `53100` | Disk full |
| `57P01` | Administrative shutdown |

Network and TLS failures may occur before the database can return a SQLSTATE code.

---

# Part 14 — End-to-End Hands-on Project

# Multi-Cloud Banking Application with Managed PostgreSQL

## 68. Project Objective

We will deploy the same Python application against managed PostgreSQL services on AWS, Azure and Google Cloud.

After verifying normal application behavior, we will intentionally introduce controlled incidents and troubleshoot them.

The application will support:

- Application liveness checks.
- Database readiness checks.
- Reading fictional bank accounts.
- Recording fictional transactions.
- Database permission validation.
- Connection pooling.
- Parameterized SQL queries.
- Sanitized application logs.
- Database performance diagnostics.

---

## 69. Lab Architecture

```text
                         User
                          |
                          | HTTP 8000
                          v
                  Python FastAPI App
                          |
                    psycopg Pool
                          |
           ---------------------------------
           |               |               |
           v               v               v
      Amazon RDS      Azure PostgreSQL   Cloud SQL
      PostgreSQL      Flexible Server    PostgreSQL
```

We will connect to one database at a time by changing the application configuration.

This is a portability demonstration, not an active-active multi-cloud database replication architecture.

---

## 70. Recommended Lab Resources

| Resource | Configuration |
|---|---|
| Application VM | Ubuntu 24.04 |
| AWS VM | t3.micro or t3.medium |
| Azure VM | Small supported burstable VM |
| GCP VM | Small supported general-purpose VM |
| Database engine | PostgreSQL 16, where available |
| Database compute | Smallest suitable supported configuration |
| Database storage | Minimum supported practical storage |
| HA | Disabled initially |
| Read replicas | Disabled initially |
| Backup | Enabled |
| Python | Python 3.12 |
| Application | FastAPI |
| Database driver | Psycopg 3 |
| Connection pool | psycopg_pool |

For cost control, create and test one cloud database at a time.

The exact database instance classes, minimum storage, trial eligibility and pricing vary by provider and region.

**Important for your existing AWS training environment:** IAM users restricted to EC2 operations will require additional RDS permissions for these exercises. Azure and Google Cloud also require appropriate service permissions and billing-enabled environments.

---

# Lab 1 — Create Amazon RDS PostgreSQL

## 71. Provision the Database

Open:

[Amazon RDS Console](https://console.aws.amazon.com/rds/?utm_source=chatgpt.com)

Select the `us-east-1` region.

Navigate to **Databases → Create database**.

Use the following configuration where supported:

| Setting | Value |
|---|---|
| Creation method | Standard create |
| Engine | PostgreSQL |
| Version | PostgreSQL 16 |
| DB instance identifier | banking-db |
| Master username | dbadmin |
| Password | Secure generated lab password |
| Instance class | Smallest suitable available burstable class |
| Deployment | Single-AZ |
| Storage | General-purpose SSD |
| Storage capacity | 20 GiB, if supported |
| VPC | Application EC2 VPC |
| Public access | No |
| Security Group | banking-db-sg |
| Port | 5432 |
| Initial database name | banking |
| Automated backups | Enabled |

Configure the database security group:

| Type | Port | Source |
|---|---:|---|
| PostgreSQL | 5432 | Application EC2 Security Group |

Wait until the database becomes available.

Copy the RDS endpoint.

---

# Lab 2 — Create Azure PostgreSQL Flexible Server

## 72. Provision the Database

Open:

[Azure Portal](https://portal.azure.com/?utm_source=chatgpt.com)

Search for **Azure Database for PostgreSQL flexible servers**.

Create a server.

| Setting | Value |
|---|---|
| Resource group | sre-sql-lab |
| Server name | Globally unique banking database name |
| Region | Same or appropriate region as application VM |
| PostgreSQL version | 16 |
| Workload | Development |
| Compute tier | Burstable |
| Compute size | Smallest suitable available size |
| Storage | Minimum suitable supported storage |
| Administrator | dbadmin |
| Authentication | PostgreSQL authentication |
| High availability | Disabled for initial lab |
| Backup | Enabled |

For a private networking exercise, use a supported private connectivity configuration with an Azure application VM.

For a simplified public connectivity lab, restrict the database firewall to the exact approved public egress IP of the application machine.

Do not allow unrestricted internet access.

After provisioning, copy the PostgreSQL server hostname.

---

# Lab 3 — Create Google Cloud SQL PostgreSQL

## 73. Provision the Database

Open:

[Google Cloud Console](https://console.cloud.google.com/sql/instances?utm_source=chatgpt.com)

Enable the Cloud SQL Admin API if required.

Select **Create instance → PostgreSQL**.

| Setting | Value |
|---|---|
| Instance ID | banking-db |
| PostgreSQL version | 16 |
| Edition | Lowest suitable supported edition |
| Region | us-central1 or application region |
| Availability | Single zone |
| Compute | Smallest suitable supported configuration |
| Storage | Minimum suitable supported SSD storage |
| Default administrator | postgres |
| Password | Secure generated lab password |
| Backups | Enabled |
| PITR | Enable if supported and affordable |

Choose private IP connectivity if the application is running in an appropriately connected VPC.

Alternatively, configure the Cloud SQL Auth Proxy using supported public connectivity without adding an unrestricted authorized network.

Create a database named `banking`.

---

# Lab 4 — Prepare the Application VM

## 74. Install Required Linux Packages

Execute on Ubuntu 24.04:

```bash
sudo apt update

sudo apt install -y \
  postgresql-client \
  python3 \
  python3-venv \
  curl \
  dnsutils \
  netcat-openbsd \
  jq
```

### Command explanation

| Package | Purpose |
|---|---|
| `postgresql-client` | Provides psql and PostgreSQL client utilities |
| `python3` | Application runtime |
| `python3-venv` | Creates isolated Python environments |
| `curl` | Tests HTTP endpoints |
| `dnsutils` | Provides dig and DNS troubleshooting tools |
| `netcat-openbsd` | Tests TCP connectivity |
| `jq` | Processes JSON output |

Verify:

```bash
psql --version

python3 --version

curl --version
```

---

## 75. Configure Database Connection Variables

For AWS or Azure:

```bash
export DB_HOST="YOUR_DATABASE_ENDPOINT"
export DB_PORT="5432"
export DB_NAME="banking"
export DB_ADMIN="dbadmin"
```

For Google Cloud SQL using the Auth Proxy:

```bash
export DB_HOST="127.0.0.1"
export DB_PORT="5432"
export DB_NAME="banking"
export DB_ADMIN="postgres"
```

Test DNS:

```bash
getent hosts "$DB_HOST"
```

Test TCP connectivity:

```bash
nc -vz -w 5 "$DB_HOST" "$DB_PORT"
```

| Flag | Meaning |
|---|---|
| `-v` | Verbose output |
| `-z` | Test connection without normal data transfer |
| `-w 5` | Five-second timeout |

Connect as administrator:

```bash
psql "host=$DB_HOST \
port=$DB_PORT \
dbname=$DB_NAME \
user=$DB_ADMIN \
sslmode=require \
connect_timeout=5" -W
```

For a local Cloud SQL Auth Proxy connection, use the proxy's supported local connection settings, which may use `sslmode=disable` on the local hop while the proxy encrypts the remote connection.

The `-W` flag prompts for a database password.

For direct production connections, configure provider-supported certificate verification rather than relying only on `sslmode=require`.

---

# Lab 5 — Create Database Schema and Users

## 76. Create PostgreSQL Roles

Inside the administrator's `psql` session:

```sql
CREATE ROLE bank_owner NOLOGIN;

CREATE ROLE bank_app LOGIN;

CREATE ROLE bank_report LOGIN;
```

Set passwords interactively:

```sql
\password bank_app
```

```sql
\password bank_report
```

Using `\password` avoids placing plaintext passwords directly in SQL commands.

Grant the administrator membership in the owner role:

```sql
GRANT bank_owner TO CURRENT_USER;
```

Create the schema:

```sql
CREATE SCHEMA bank AUTHORIZATION bank_owner;
```

Configure database access:

```sql
GRANT CONNECT ON DATABASE banking TO bank_app;

GRANT CONNECT ON DATABASE banking TO bank_report;
```

Switch to the schema owner:

```sql
SET ROLE bank_owner;
```

---

## 77. Create Banking Tables

```sql
CREATE TABLE bank.accounts (
    account_id INTEGER PRIMARY KEY,
    account_type VARCHAR(20) NOT NULL,
    balance NUMERIC(12, 2) NOT NULL,
    CONSTRAINT positive_balance
        CHECK (balance >= 0)
);
```

```sql
CREATE TABLE bank.transactions (
    transaction_id BIGINT
        GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    account_id INTEGER NOT NULL,

    amount NUMERIC(12, 2) NOT NULL,

    transaction_type VARCHAR(20) NOT NULL,

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT valid_account
        FOREIGN KEY (account_id)
        REFERENCES bank.accounts(account_id),

    CONSTRAINT positive_amount
        CHECK (amount > 0),

    CONSTRAINT valid_transaction_type
        CHECK (
            transaction_type IN ('DEPOSIT', 'WITHDRAWAL')
        )
);
```

Insert fictional records:

```sql
INSERT INTO bank.accounts
VALUES
    (101, 'SAVINGS', 25000.00),
    (102, 'CURRENT', 50000.00),
    (103, 'SAVINGS', 15000.00);
```

Verify:

```sql
SELECT * FROM bank.accounts;
```

Expected output:

```text
 account_id | account_type | balance
------------+--------------+----------
        101 | SAVINGS      | 25000.00
        102 | CURRENT      | 50000.00
        103 | SAVINGS      | 15000.00
```

---

## 78. Grant Application Permissions

```sql
GRANT USAGE ON SCHEMA bank TO bank_app;

GRANT USAGE ON SCHEMA bank TO bank_report;
```

Application permissions:

```sql
GRANT SELECT ON bank.accounts TO bank_app;

GRANT SELECT, INSERT
ON bank.transactions TO bank_app;
```

Reporting permissions:

```sql
GRANT SELECT ON bank.accounts TO bank_report;

GRANT SELECT ON bank.transactions TO bank_report;
```

Return to the administrator:

```sql
RESET ROLE;
```

### Permission matrix

| Operation | bank_owner | bank_app | bank_report |
|---|---|---|---|
| SELECT accounts | Yes | Yes | Yes |
| INSERT transactions | Yes | Yes | No |
| UPDATE accounts | Yes | No | No |
| DELETE accounts | Yes | No | No |
| DROP tables | Yes | No | No |
| Create objects in bank schema | Yes | No | No |

This demonstration deliberately does not grant the application direct balance modification permissions.

---

## 79. Test Application User

Exit the administrator session:

```sql
\q
```

Connect as `bank_app`:

```bash
psql "host=$DB_HOST \
port=$DB_PORT \
dbname=$DB_NAME \
user=bank_app \
sslmode=require \
connect_timeout=5" -W
```

Adjust SSL mode if using the local Cloud SQL Auth Proxy.

Execute:

```sql
SELECT * FROM bank.accounts;
```

This should succeed.

Execute:

```sql
DELETE FROM bank.accounts
WHERE account_id = 101;
```

Expected:

```text
ERROR: permission denied for table accounts
```

We have successfully implemented least-privilege database access.

---

# Lab 6 — Deploy the Python Application

## 80. Create Project Directory

```bash
mkdir -p ~/managed-sql-lab

cd ~/managed-sql-lab
```

Create a Python virtual environment:

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip

python -m pip install \
  fastapi \
  uvicorn \
  'psycopg[binary,pool]'
```

Save the installed versions for reproducing the lab:

```bash
python -m pip freeze > requirements.txt
```

For production, review and test dependency versions before generating a controlled dependency lock.

---

## 81. Configure Application Environment

```bash
export DB_USER="bank_app"
export DB_SSLMODE="require"
export DB_POOL_MAX="5"
```

For a local Cloud SQL Auth Proxy connection, configure the supported local SSL mode.

Read the password without displaying it:

```bash
read -r -s -p "Database password: " DB_PASSWORD

echo

export DB_PASSWORD
```

| Command | Purpose |
|---|---|
| `read` | Accept user input |
| `-r` | Prevent backslash interpretation |
| `-s` | Hide input |
| `-p` | Display prompt |
| `export` | Make variable available to child processes |

---

## 82. Create the FastAPI Application

Create `app.py`:

```python
import logging
import os
from contextlib import asynccontextmanager
from decimal import Decimal
from typing import Literal

import psycopg
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
from psycopg.conninfo import make_conninfo
from psycopg_pool import ConnectionPool, PoolTimeout


logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)

logger = logging.getLogger("banking-app")


class TransactionRequest(BaseModel):
    account_id: int
    amount: Decimal = Field(gt=0, max_digits=12, decimal_places=2)
    transaction_type: Literal["DEPOSIT", "WITHDRAWAL"]


@asynccontextmanager
async def lifespan(app: FastAPI):
    connection_info = make_conninfo(
        host=os.environ["DB_HOST"],
        port=os.environ.get("DB_PORT", "5432"),
        dbname=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
        sslmode=os.environ.get("DB_SSLMODE", "require"),
        connect_timeout=5,
        application_name="banking-api",
        options="-c statement_timeout=5000 -c lock_timeout=3000",
    )

    app.state.pool = ConnectionPool(
        conninfo=connection_info,
        min_size=0,
        max_size=int(os.environ.get("DB_POOL_MAX", "5")),
        timeout=5,
        open=False,
    )

    app.state.pool.open()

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
        with app.state.pool.connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT 1")
                cursor.fetchone()

        return {
            "status": "ready",
            "database": "connected",
        }

    except (psycopg.Error, PoolTimeout) as error:
        logger.warning(
            "database_readiness_failed sqlstate=%s",
            getattr(error, "sqlstate", None),
        )

        raise HTTPException(
            status_code=503,
            detail="Database unavailable",
        ) from error


@app.get("/accounts/{account_id}")
def get_account(account_id: int):
    try:
        with app.state.pool.connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute(
                    """
                    SELECT account_id, account_type, balance
                    FROM bank.accounts
                    WHERE account_id = %s
                    """,
                    (account_id,),
                )

                account = cursor.fetchone()

        if account is None:
            raise HTTPException(
                status_code=404,
                detail="Account not found",
            )

        return {
            "account_id": account[0],
            "account_type": account[1],
            "balance": account[2],
        }

    except (psycopg.Error, PoolTimeout) as error:
        logger.error(
            "account_query_failed sqlstate=%s",
            getattr(error, "sqlstate", None),
        )

        raise HTTPException(
            status_code=503,
            detail="Account service unavailable",
        ) from error


@app.post("/transactions", status_code=201)
def create_transaction(transaction: TransactionRequest):
    try:
        with app.state.pool.connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute(
                    """
                    INSERT INTO bank.transactions (
                        account_id,
                        amount,
                        transaction_type
                    )
                    VALUES (%s, %s, %s)
                    RETURNING transaction_id
                    """,
                    (
                        transaction.account_id,
                        transaction.amount,
                        transaction.transaction_type,
                    ),
                )

                transaction_id = cursor.fetchone()[0]

        return {
            "status": "recorded",
            "transaction_id": transaction_id,
        }

    except psycopg.errors.ForeignKeyViolation as error:
        raise HTTPException(
            status_code=404,
            detail="Account not found",
        ) from error

    except (psycopg.Error, PoolTimeout) as error:
        logger.error(
            "transaction_record_failed sqlstate=%s",
            getattr(error, "sqlstate", None),
        )

        raise HTTPException(
            status_code=503,
            detail="Transaction service unavailable",
        ) from error
```

### Application components explained

| Component | Purpose |
|---|---|
| FastAPI | Provides REST API endpoints |
| Psycopg | PostgreSQL database driver |
| ConnectionPool | Reuses database connections |
| `make_conninfo` | Constructs connection configuration safely |
| `lifespan` | Manages application startup and shutdown |
| `/health` | Application process health |
| `/ready` | Database connectivity health |
| `/accounts/{account_id}` | Reads an account |
| `/transactions` | Records a fictional transaction |
| Parameterized queries | Prevent SQL injection through query values |
| `statement_timeout` | Limits query execution time |
| `lock_timeout` | Limits time waiting for database locks |
| Logging | Records sanitized failure information |

This application records transaction events but does not modify account balances. It also does not implement customer authentication or authorization, so it must remain a local training application.

---

## 83. Start and Test the Application

Start the application:

```bash
uvicorn app:app \
  --host 127.0.0.1 \
  --port 8000
```

Open another terminal.

### Test application health

```bash
curl -sS http://127.0.0.1:8000/health | jq
```

Expected:

```json
{
  "status": "running"
}
```

### Test database readiness

```bash
curl -sS http://127.0.0.1:8000/ready | jq
```

Expected:

```json
{
  "status": "ready",
  "database": "connected"
}
```

### Read account

```bash
curl -sS \
  http://127.0.0.1:8000/accounts/101 | jq
```

### Record transaction

```bash
curl -sS \
  -X POST \
  http://127.0.0.1:8000/transactions \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": 101,
    "amount": "500.00",
    "transaction_type": "DEPOSIT"
  }' | jq
```

Verify from PostgreSQL:

```sql
SELECT * FROM bank.transactions;
```

At this stage, the application is communicating successfully with a managed cloud database.

---

# Part 15 — Incident Simulation and Troubleshooting Exercises

The following incidents should be performed only against disposable training databases containing fictional data.

Each exercise follows the same SRE methodology:

```text
Introduce Incident
       |
Observe Application Symptoms
       |
Collect Evidence
       |
Identify Root Cause
       |
Apply Remediation
       |
Verify Recovery
       |
Document Prevention
```

---

# Incident 1 — Database Network Connectivity Failure

## 84. Scenario

The banking application is running, but customers cannot retrieve account information.

### Introduce the failure

Temporarily remove the application-specific database network access rule.

| Cloud | Failure simulation |
|---|---|
| AWS | Remove PostgreSQL inbound rule from database Security Group |
| Azure | Remove the application source firewall rule in a public-access lab |
| Google Cloud | Remove the relevant authorized network for direct public connectivity, or stop the local Auth Proxy |

For private networking, only modify dedicated lab-specific access controls. Do not change shared network routes.

### Observe symptoms

```bash
curl -i http://127.0.0.1:8000/health
```

Expected:

```text
HTTP/1.1 200 OK
```

```bash
curl -i http://127.0.0.1:8000/ready
```

Expected after the affected connections fail:

```text
HTTP/1.1 503 Service Unavailable
```

### Troubleshoot

```bash
getent hosts "$DB_HOST"
```

```bash
nc -vz -w 5 "$DB_HOST" "$DB_PORT"
```

```bash
ip route get DATABASE_PRIVATE_IP
```

If using the Cloud SQL Auth Proxy:

```bash
ss -lntp | grep ':5432'
```

### Root cause

Application-to-database network connectivity has been interrupted.

### Remediation

Restore the approved network rule or restart the Auth Proxy.

### Verification

```bash
curl -i http://127.0.0.1:8000/ready
```

Existing pooled connections may behave differently until they are closed or fail, depending on the network change.

### SRE learning

A healthy application process does not guarantee a healthy application dependency.

---

# Incident 2 — Incorrect Database Password

## 85. Scenario

The application deployment completes successfully, but database authentication fails.

### Introduce the failure

Stop the application using `Ctrl+C`.

Set an incorrect lab password:

```bash
export DB_PASSWORD="incorrect-lab-password"
```

Restart:

```bash
uvicorn app:app --host 127.0.0.1 --port 8000
```

### Observe

```bash
curl -i http://127.0.0.1:8000/ready
```

### Troubleshoot

Network connectivity:

```bash
nc -vz -w 5 "$DB_HOST" "$DB_PORT"
```

Direct database authentication:

```bash
psql "host=$DB_HOST \
port=$DB_PORT \
dbname=$DB_NAME \
user=$DB_USER \
connect_timeout=5 \
sslmode=$DB_SSLMODE" -W
```

Enter the incorrect password to reproduce the error.

Expected:

```text
password authentication failed for user "bank_app"
```

### Root cause

Incorrect application database credentials.

### Remediation

Restore the correct password:

```bash
read -r -s -p "Correct database password: " DB_PASSWORD

echo

export DB_PASSWORD
```

Restart the application.

### Prevention

Use centralized secret management, controlled credential rotation and post-deployment readiness checks.

---

# Incident 3 — Database Permission Failure

## 86. Scenario

The database is reachable and authentication succeeds, but the account API fails.

### Introduce the failure

Connect as administrator and execute:

```sql
SET ROLE bank_owner;

REVOKE SELECT ON bank.accounts FROM bank_app;

RESET ROLE;
```

### Observe

```bash
curl -i http://127.0.0.1:8000/ready
```

Expected:

```text
200 OK
```

```bash
curl -i http://127.0.0.1:8000/accounts/101
```

Expected:

```text
503 Service Unavailable
```

### Troubleshoot

```sql
SELECT has_table_privilege(
    'bank_app',
    'bank.accounts',
    'SELECT'
);
```

Expected:

```text
false
```

Connect as the application user:

```sql
SELECT * FROM bank.accounts;
```

Expected:

```text
ERROR: permission denied for table accounts
```

SQLSTATE:

```text
42501
```

### Remediation

```sql
SET ROLE bank_owner;

GRANT SELECT ON bank.accounts TO bank_app;

RESET ROLE;
```

### SRE learning

A `SELECT 1` readiness check validates database connectivity, but it does not validate every business-critical database permission.

Synthetic business transaction checks can provide additional coverage.

---

# Incident 4 — Wrong Database Name

## 87. Scenario

A configuration change introduces an incorrect database name.

Stop the application and change:

```bash
export DB_NAME="banking_wrong"
```

Restart the application.

### Troubleshoot

```bash
nc -vz -w 5 "$DB_HOST" "$DB_PORT"
```

The network connection should succeed.

Connect using the incorrect database name:

```bash
psql "host=$DB_HOST \
port=$DB_PORT \
dbname=banking_wrong \
user=bank_app \
sslmode=$DB_SSLMODE" -W
```

Expected:

```text
FATAL: database "banking_wrong" does not exist
```

SQLSTATE:

```text
3D000
```

### Remediation

```bash
export DB_NAME="banking"
```

Restart the application.

### Prevention

Validate environment-specific configuration in CI/CD before deployment.

---

# Incident 5 — Missing Database Table

## 88. Scenario

A database migration renames a table without updating the application.

### Introduce the failure

```sql
SET ROLE bank_owner;

ALTER TABLE bank.accounts
RENAME TO accounts_old;

RESET ROLE;
```

### Observe

```bash
curl -i http://127.0.0.1:8000/accounts/101
```

Expected application failure.

### Troubleshoot

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'bank';
```

Direct query:

```sql
SELECT * FROM bank.accounts;
```

Expected:

```text
ERROR: relation "bank.accounts" does not exist
```

SQLSTATE:

```text
42P01
```

### Remediation

```sql
SET ROLE bank_owner;

ALTER TABLE bank.accounts_old
RENAME TO accounts;

RESET ROLE;
```

### Prevention

Use backward-compatible database migrations, staging tests and coordinated application releases.

---

# Incident 6 — Database Lock Contention

## 89. Scenario

A database transaction holds a lock for too long, causing another transaction to wait.

Open two administrator PostgreSQL sessions.

### Session 1

```sql
SET ROLE bank_owner;

BEGIN;

UPDATE bank.accounts
SET balance = balance + 100
WHERE account_id = 101;
```

Do not commit yet.

### Session 2

```sql
SET ROLE bank_owner;

SET lock_timeout = '5s';

UPDATE bank.accounts
SET balance = balance + 200
WHERE account_id = 101;
```

Session 2 waits for Session 1.

Expected:

```text
ERROR: canceling statement due to lock timeout
```

### Diagnose from a third session while Session 2 is waiting

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    pg_blocking_pids(pid) AS blocking_pids
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

### Root cause

Session 1 has an uncommitted transaction holding a row-level lock.

### Remediation

In Session 1:

```sql
ROLLBACK;
```

In Session 2, reset the timeout if needed:

```sql
RESET lock_timeout;
```

### Prevention

Keep transactions short, avoid leaving sessions idle in transactions, use appropriate lock timeouts and monitor blocking sessions.

A normal PostgreSQL SELECT may still succeed during this row-level update lock because PostgreSQL uses MVCC.

---

# Incident 7 — Database Deadlock

## 90. Scenario

Two transactions acquire locks in different orders.

### Session 1

```sql
SET ROLE bank_owner;

BEGIN;

UPDATE bank.accounts
SET balance = balance + 10
WHERE account_id = 101;
```

### Session 2

```sql
SET ROLE bank_owner;

BEGIN;

UPDATE bank.accounts
SET balance = balance + 20
WHERE account_id = 102;
```

### Session 1

```sql
UPDATE bank.accounts
SET balance = balance + 10
WHERE account_id = 102;
```

This session waits.

### Session 2

```sql
UPDATE bank.accounts
SET balance = balance + 20
WHERE account_id = 101;
```

PostgreSQL detects a circular dependency.

```text
Session 1 holds Account 101
Session 1 waits for Account 102

Session 2 holds Account 102
Session 2 waits for Account 101
```

One transaction is aborted.

Expected:

```text
ERROR: deadlock detected
```

SQLSTATE:

```text
40P01
```

Execute in both sessions:

```sql
ROLLBACK;
```

### Prevention

Acquire locks in a consistent order and implement carefully bounded transaction retries.

For financial operations, retries must also account for business idempotency so that the same payment is not processed twice.

---

# Incident 8 — Connection Exhaustion

## 91. Scenario

An application opens more database connections than its allocated connection capacity.

Rather than exhausting the entire managed database, we will apply a temporary limit to the lab application user.

### Introduce the failure

Connect as administrator:

```sql
ALTER ROLE bank_app CONNECTION LIMIT 2;
```

Stop the application to release its existing pool connections.

Open two separate terminal sessions and connect as `bank_app`:

```bash
psql "host=$DB_HOST \
port=$DB_PORT \
dbname=banking \
user=bank_app \
sslmode=$DB_SSLMODE" -W
```

Keep both sessions open.

Try opening a third connection.

Expected:

```text
FATAL: too many connections for role "bank_app"
```

Start the application again and test:

```bash
curl -i http://127.0.0.1:8000/ready
```

### Troubleshoot

From the administrator session:

```sql
SELECT usename, state, COUNT(*)
FROM pg_stat_activity
GROUP BY usename, state
ORDER BY COUNT(*) DESC;
```

```sql
SELECT rolname, rolconnlimit
FROM pg_roles
WHERE rolname = 'bank_app';
```

### Remediation

Close the two temporary sessions using:

```sql
\q
```

Restore the original lab role limit:

```sql
ALTER ROLE bank_app CONNECTION LIMIT -1;
```

### Prevention

Use connection pools, calculate connection budgets across application replicas, and monitor active and idle connections.

---

# Incident 9 — Slow SQL Query and Missing Index

## 92. Scenario

A reporting query becomes slow as transaction volume increases.

Create a separate performance test table.

```sql
SET ROLE bank_owner;

CREATE TABLE bank.performance_lab (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_id INTEGER NOT NULL,
    amount NUMERIC(12,2) NOT NULL
);
```

Insert 100,000 fictional records:

```sql
INSERT INTO bank.performance_lab (
    account_id,
    amount
)
SELECT
    (g % 10000) + 1,
    100.00
FROM generate_series(1, 100000) AS g;
```

Refresh statistics:

```sql
ANALYZE bank.performance_lab;
```

### Before index creation

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM bank.performance_lab
WHERE account_id = 500;
```

Record:

| Metric | Before index | After index |
|---|---|---|
| Scan type | Record result | Record result |
| Execution time | Record result | Record result |
| Buffers accessed | Record result | Record result |
| Rows returned | Record result | Record result |

### Remediation

```sql
CREATE INDEX idx_performance_account
ON bank.performance_lab(account_id);
```

```sql
ANALYZE bank.performance_lab;
```

Repeat:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM bank.performance_lab
WHERE account_id = 500;
```

The query planner may now select an index-based execution plan.

Actual performance depends on data distribution, caching, statistics and database configuration.

### Cleanup

```sql
DROP TABLE bank.performance_lab;

RESET ROLE;
```

---

# Incident 10 — Query Timeout

## 93. Scenario

An application query exceeds its permitted execution time.

Connect as the application user.

```sql
SET statement_timeout = '2s';
```

Execute:

```sql
SELECT pg_sleep(5);
```

Expected:

```text
ERROR: canceling statement due to statement timeout
```

SQLSTATE:

```text
57014
```

Restore:

```sql
RESET statement_timeout;
```

### Real-world causes

| Cause | Example |
|---|---|
| Missing index | Large table scan |
| Lock contention | Query waiting for transaction |
| Expensive joins | Large intermediate results |
| Resource pressure | CPU or storage bottleneck |
| Excessive data retrieval | Application requesting too many rows |

Increasing the timeout is not necessarily the correct solution.

Identify why the query is taking longer than expected.

---

# Incident 11 — Read-Only Database Connection

## 94. Scenario

An application accidentally sends a write operation to a read-only database connection.

We can simulate this without paying for a read replica.

Connect as `bank_app`:

```sql
BEGIN READ ONLY;
```

Attempt:

```sql
INSERT INTO bank.transactions (
    account_id,
    amount,
    transaction_type
)
VALUES (
    101,
    100,
    'DEPOSIT'
);
```

Expected:

```text
ERROR: cannot execute INSERT in a read-only transaction
```

SQLSTATE:

```text
25006
```

Recover:

```sql
ROLLBACK;
```

### Real-world equivalent

```text
Application Write Request
          |
          v
Read Replica Endpoint
          |
          v
Write Rejected
```

### Prevention

Maintain separate read and write connection configurations and test endpoint selection during deployment.

---

# Incident 12 — Accidental Data Deletion and Recovery

## 95. Scenario

An administrator accidentally deletes transaction records.

We will use a logical backup to demonstrate recovery without requiring an additional managed database instance.

### Create a backup

From the application VM:

```bash
pg_dump \
  --host="$DB_HOST" \
  --port="$DB_PORT" \
  --username="$DB_ADMIN" \
  --dbname=banking \
  --table=bank.transactions \
  --format=custom \
  --file=transactions.backup \
  --no-owner \
  --no-privileges \
  --password
```

Configure `PGSSLMODE` appropriately for your connection before running the backup.

Protect the backup:

```bash
chmod 600 transactions.backup
```

Inspect its contents:

```bash
pg_restore --list transactions.backup
```

| Flag | Purpose |
|---|---|
| `--table` | Restricts backup to selected table |
| `--format=custom` | Creates PostgreSQL custom-format archive |
| `--file` | Backup destination |
| `--no-owner` | Omits original ownership restoration |
| `--no-privileges` | Omits original permission restoration |
| `--password` | Prompts for password |

Verify that the transactions table contains records before continuing.

### Introduce the incident

```sql
SET ROLE bank_owner;

DELETE FROM bank.transactions;

RESET ROLE;
```

Verify:

```sql
SELECT COUNT(*)
FROM bank.transactions;
```

Expected:

```text
0
```

### Recover data

Stop the application to avoid concurrent writes during the demonstration.

```bash
pg_restore \
  --host="$DB_HOST" \
  --port="$DB_PORT" \
  --username="$DB_ADMIN" \
  --dbname=banking \
  --data-only \
  --no-owner \
  --no-privileges \
  --exit-on-error \
  --single-transaction \
  --password \
  transactions.backup
```

Verify:

```sql
SELECT * FROM bank.transactions;
```

### Production recovery alternative

| AWS | Azure | Google Cloud |
|---|---|---|
| RDS snapshot restore or PITR | PostgreSQL server restore | Cloud SQL backup restore or PITR |

In a real incident, avoid blindly restoring an entire database over current production data.

Restore to an isolated recovery environment, identify the missing records, validate consistency and perform an approved recovery.

---

# Incident 13 — Database Constraint Violation

## 96. Scenario

An application attempts to create a transaction referencing a nonexistent account.

```bash
curl -i \
  -X POST \
  http://127.0.0.1:8000/transactions \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": 99999,
    "amount": "100.00",
    "transaction_type": "DEPOSIT"
  }'
```

Expected:

```text
HTTP/1.1 404 Not Found
```

PostgreSQL rejects the operation because the referenced account does not exist.

SQLSTATE:

```text
23503
```

### SRE learning

Not every database error represents infrastructure failure.

Some errors represent expected business validation or data integrity enforcement.

These should be classified separately from database availability failures.

---

# Incident 14 — Application Connection Pool Saturation

## 97. Scenario

All available application pool connections are occupied.

Create `pool-test.py`:

```python
import os
from concurrent.futures import ThreadPoolExecutor

from psycopg.conninfo import make_conninfo
from psycopg_pool import ConnectionPool, PoolTimeout


conninfo = make_conninfo(
    host=os.environ["DB_HOST"],
    port=os.environ["DB_PORT"],
    dbname=os.environ["DB_NAME"],
    user=os.environ["DB_USER"],
    password=os.environ["DB_PASSWORD"],
    sslmode=os.environ["DB_SSLMODE"],
    connect_timeout=5,
)

pool = ConnectionPool(
    conninfo=conninfo,
    min_size=0,
    max_size=2,
    timeout=2,
    open=False,
)

pool.open()


def execute_request(request_id):
    try:
        with pool.connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT pg_sleep(4)")

        print(f"Request {request_id}: completed")

    except PoolTimeout:
        print(f"Request {request_id}: pool timeout")


try:
    with ThreadPoolExecutor(max_workers=6) as executor:
        list(executor.map(execute_request, range(1, 7)))

    print(pool.get_stats())

finally:
    pool.close()
```

Execute:

```bash
python pool-test.py
```

Expected behavior:

```text
Request 1: completed
Request 2: completed
Request 3: pool timeout
Request 4: pool timeout
Request 5: pool timeout
Request 6: pool timeout
```

Request ordering may vary.

### Root cause

The pool supports only two concurrent database connections, while six requests are competing for them.

### Remediation options

| Option | Benefit |
|---|---|
| Optimize queries | Releases connections sooner |
| Reduce unnecessary database calls | Reduces pool demand |
| Increase pool capacity carefully | Allows more concurrency |
| Add application backpressure | Prevents uncontrolled demand |
| Use managed connection pooling | Improves connection management |
| Cache suitable read operations | Reduces database load |

Do not increase the application pool size without considering the database's overall connection budget.

---

# Incident 15 — Database Failover and Recovery

## 98. Optional Advanced Lab

This exercise requires an HA-enabled database and may increase cloud costs.

| Cloud | HA mechanism |
|---|---|
| AWS | RDS Multi-AZ |
| Azure | PostgreSQL Flexible Server HA |
| Google Cloud | Cloud SQL regional HA |

Continuously monitor application readiness:

```bash
while true; do

  date -u

  curl -sS \
    --max-time 10 \
    -o /dev/null \
    -w "HTTP=%{http_code} TIME=%{time_total}s\n" \
    http://127.0.0.1:8000/ready

  sleep 2

done
```

### Command explanation

| Component | Purpose |
|---|---|
| `while true` | Repeats indefinitely |
| `date -u` | Records UTC timestamp |
| `--max-time 10` | Limits request duration |
| `-o /dev/null` | Discards response body |
| `-w` | Prints selected response metrics |
| `%{http_code}` | HTTP response code |
| `%{time_total}` | Request duration |
| `sleep 2` | Waits between checks |

Use the provider's supported planned failover operation for the disposable HA database.

Observe:

```text
HTTP=200
HTTP=200
HTTP=503
HTTP=503
HTTP=200
HTTP=200
```

Actual results and interruption duration will vary.

Record:

| Observation | Result |
|---|---|
| Failover start | |
| First failed application request | |
| First successful request after recovery | |
| Total observed interruption | |
| Database endpoint changed? | |
| Application restarted? | |
| Existing connections interrupted? | |

### SRE learning

High availability does not guarantee that individual database connections survive a failover.

Applications need reconnection handling, appropriate timeouts and safe retry behavior.

---

# Part 16 — Incident Troubleshooting Matrix

## 99. Identify the Failure From Application Symptoms

| Incident | `/health` | `/ready` | Account API | Diagnostic |
|---|---|---|---|---|
| Network failure | 200 | 503 | 503 | DNS, nc, firewall |
| Incorrect password | 200 | 503 | 503 | Direct psql login |
| Wrong database name | 200 | 503 | 503 | Connection configuration |
| Missing SELECT permission | 200 | 200 | 503 | SQL grants |
| Missing accounts table | 200 | 200 | 503 | Schema inspection |
| Row lock contention | 200 | Usually 200 | Reads may succeed | pg_stat_activity |
| Deadlock | 200 | Usually 200 | Depends on operation | SQLSTATE 40P01 |
| Connection exhaustion | 200 | May return 503 | May return 503 | Connection counts |
| Slow query | 200 | Often 200 | Slow or 503 | EXPLAIN ANALYZE |
| Read-only connection | 200 | 200 | Reads succeed | Transaction mode |
| Invalid foreign key | 200 | 200 | Reads succeed | SQLSTATE 23503 |
| Database failover | 200 | Temporary failure possible | Temporary failure possible | Cloud database events |

This matrix demonstrates why monitoring only `/health` is insufficient.

---

# Part 17 — SRE Incident Runbook

## 100. Database Unavailable Runbook

When an alert reports database unavailability, follow this sequence.

### Step 1: Identify application impact

```bash
curl -i http://127.0.0.1:8000/health

curl -i http://127.0.0.1:8000/ready

curl -i http://127.0.0.1:8000/accounts/101
```

### Step 2: Verify application configuration

```bash
printf 'Host: %s\n' "$DB_HOST"

printf 'Port: %s\n' "$DB_PORT"

printf 'Database: %s\n' "$DB_NAME"

printf 'User: %s\n' "$DB_USER"
```

Do not print the password.

### Step 3: Verify DNS

```bash
getent hosts "$DB_HOST"
```

```bash
dig +short "$DB_HOST"
```

### Step 4: Verify TCP connectivity

```bash
nc -vz -w 5 "$DB_HOST" "$DB_PORT"
```

### Step 5: Verify database authentication

```bash
psql "host=$DB_HOST \
port=$DB_PORT \
dbname=$DB_NAME \
user=$DB_USER \
sslmode=$DB_SSLMODE \
connect_timeout=5" -W
```

### Step 6: Verify SQL execution

```sql
SELECT 1;
```

```sql
SELECT * FROM bank.accounts
LIMIT 1;
```

### Step 7: Check database resources

```sql
SELECT state, COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

```sql
SHOW max_connections;
```

### Step 8: Check blocking transactions

```sql
SELECT
    pid,
    wait_event_type,
    wait_event,
    pg_blocking_pids(pid)
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

### Step 9: Check cloud monitoring

Inspect:

- Database availability.
- CPU and memory.
- Storage capacity.
- Connection count.
- Storage latency.
- Replication lag.
- Maintenance events.
- Recent configuration changes.
- Database error logs.

### Step 10: Verify recovery

After applying remediation, verify the application endpoint, database query, business operation and monitoring status.

---

## 101. Incident Report Template

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Incident title | Database connection failure |
| Cloud provider | AWS / Azure / Google Cloud |
| Affected service | Banking application |
| Detection method | Application readiness alert |
| Customer impact | Account retrieval unavailable |
| Start time | |
| Detection time | |
| Recovery time | |
| Symptoms | |
| Diagnostic commands | |
| Evidence collected | |
| Root cause | |
| Immediate remediation | |
| Permanent corrective action | |
| Preventive monitoring | |
| Lessons learned | |

Participants should complete one incident report for each major troubleshooting exercise.

---

# Part 18 — Integration With DevOps and SRE Tools

## 102. Terraform Integration

Terraform can provision managed database infrastructure.

```text
Terraform
    |
    | Cloud Provider API
    v
Managed Database
    |
    v
Endpoint / Connection Configuration
```

| AWS Terraform resource | Azure Terraform resource | Google Terraform resource |
|---|---|---|
| `aws_db_instance` | `azurerm_postgresql_flexible_server` | `google_sql_database_instance` |
| `aws_db_subnet_group` | Azure network resources | Google VPC resources |
| `aws_db_parameter_group` | PostgreSQL server configuration | Database flags |
| AWS Secrets Manager resources | Azure Key Vault resources | Secret Manager resources |

Terraform should manage infrastructure lifecycle.

Database schema changes are generally better handled through dedicated database migration tools.

---

## 103. Ansible Integration

Ansible can configure the application servers that communicate with managed databases.

```text
Terraform
    |
    v
Create Managed Database and VM
    |
    v
Ansible
    |
    |-- Install Python
    |-- Install PostgreSQL Client
    |-- Configure Application
    |-- Configure Service
    |-- Validate Database Connectivity
    |
    v
Application Ready
```

Example Ansible task:

```yaml
- name: Verify PostgreSQL connectivity
  ansible.builtin.wait_for:
    host: "{{ database_host }}"
    port: 5432
    timeout: 10
```

This verifies TCP connectivity, not SQL authentication or database permissions.

---

## 104. GitHub Actions and Database Migrations

A database migration pipeline can look like this:

```text
Developer Changes Application
              |
              v
          Git Commit
              |
              v
         Pull Request
              |
              v
       GitHub Actions
              |
       -------------------
       |                 |
 Application Tests   Migration Tests
       |                 |
       -------------------
              |
              v
       Staging Deployment
              |
              v
      Database Migration
              |
              v
       Integration Tests
              |
              v
      Production Approval
              |
              v
       Production Release
```

Common migration tools:

| Tool | Suitable environment |
|---|---|
| Flyway | SQL migrations, Java and enterprise applications |
| Liquibase | Enterprise database change management |
| Alembic | Python and SQLAlchemy |
| Django migrations | Django applications |
| Prisma Migrate | Node.js applications |
| EF Core migrations | .NET applications |

Avoid automatically executing destructive database migrations against production without review and recovery planning.

---

## 105. Kubernetes and Managed Databases

A production Kubernetes application can use an external managed database.

```text
Kubernetes Cluster
 |
 |-- Banking Deployment
 |      |
 |      |-- Pod 1
 |      |-- Pod 2
 |      |-- Pod 3
 |             |
 |             | Database Protocol
 |             v
 |      Managed PostgreSQL
```

Benefits:

| Kubernetes responsibility | Managed database responsibility |
|---|---|
| Application replicas | Database engine |
| Application scheduling | Database storage |
| Application health checks | Database backups |
| Application rolling updates | Database maintenance |
| Application autoscaling | Database HA configuration |

This is often simpler operationally than running a production database directly inside Kubernetes.

However, application autoscaling must account for database connection capacity.

---

# Part 19 — Cost Management and Cleanup

## 106. What Generates Managed Database Charges?

| Resource | Potential charges |
|---|---|
| Database compute | Running instance capacity |
| Database storage | Allocated or consumed storage |
| Backup storage | Retention beyond included allowances |
| Manual snapshots | Retained snapshot storage |
| Read replicas | Additional compute and storage |
| High availability | Additional infrastructure |
| Cross-region replication | Data transfer and resources |
| Monitoring | Log ingestion and advanced features |
| Database proxy | Additional service charges |
| Public IPv4 | Applicable networking charges |
| Customer-managed keys | Key management charges |

Stopping a database does not necessarily eliminate all charges.

Storage, backups and other associated resources may continue to incur costs.

---

## 107. Cleanup After Training

### AWS

Delete the training RDS database after verifying that it contains no required data.

Inspect:

```bash
aws rds describe-db-instances \
  --region us-east-1
```

```bash
aws rds describe-db-snapshots \
  --region us-east-1
```

Review remaining manual snapshots, retained backups, proxies and monitoring resources.

### Azure

If the resource group contains only disposable training resources:

```bash
az group show \
  --name sre-sql-lab
```

After verifying its contents:

```bash
az group delete \
  --name sre-sql-lab
```

This deletes resources within the selected resource group. Do not use it for a shared resource group.

### Google Cloud

Inspect:

```bash
gcloud sql instances list
```

Delete the confirmed disposable instance:

```bash
gcloud sql instances delete banking-db
```

Review remaining backups, networking resources, monitoring configurations and other associated resources.

Also remove the application VMs and local training credentials when no longer required.

---

# Part 20 — Final Multi-Cloud Comparison

## 108. AWS vs Azure vs Google Cloud Managed PostgreSQL

| Feature | AWS RDS PostgreSQL | Azure PostgreSQL Flexible Server | Google Cloud SQL PostgreSQL |
|---|---|---|---|
| Management CLI | AWS CLI | Azure CLI | gcloud |
| Default database port | 5432 | 5432 | 5432 |
| Database driver | PostgreSQL | PostgreSQL | PostgreSQL |
| SQL compatibility | PostgreSQL with managed-service restrictions | PostgreSQL with managed-service restrictions | PostgreSQL with managed-service restrictions |
| Network | VPC | VNet | VPC |
| Network controls | Security Groups | Firewall/private networking | Authorized networks/private networking |
| Identity integration | AWS IAM | Microsoft Entra | Google Cloud IAM |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |
| Query analysis | Database Insights | PostgreSQL monitoring capabilities | Query Insights |
| Configuration | Parameter groups | Server parameters | Database flags |
| High availability | Multi-AZ | HA configurations | Regional HA |
| Read replicas | Supported | Supported | Supported |
| Automated backup | Supported | Supported | Supported |
| PITR | Supported | Supported | Supported |
| Cloud-native alternative | Aurora PostgreSQL | Azure PostgreSQL offerings | AlloyDB |
| Infrastructure as code | Terraform / CloudFormation | Terraform / Bicep | Terraform |

The fundamental SQL troubleshooting methodology remains largely the same across all three clouds.

The major differences are in provisioning, identity management, networking, monitoring, availability architecture and service-specific limitations.

---

# Part 21 — Recommended Learning Sequence

## 109. Beginner-to-Advanced Training Roadmap

| Level | Topic | Practical exercise |
|---|---|---|
| 1 | Managed database fundamentals | Compare self-managed and managed databases |
| 2 | Architecture | Understand control and data planes |
| 3 | Networking | Configure private/public database access |
| 4 | AWS RDS | Create PostgreSQL database |
| 5 | Azure PostgreSQL | Create Flexible Server |
| 6 | Google Cloud SQL | Create PostgreSQL instance |
| 7 | Linux database clients | Connect using psql |
| 8 | Database permissions | Create application and reporting users |
| 9 | Application integration | Deploy FastAPI |
| 10 | Connection pooling | Configure psycopg pool |
| 11 | Observability | Monitor database and application |
| 12 | Network incident | Simulate connectivity failure |
| 13 | Authentication incident | Simulate invalid credentials |
| 14 | Authorization incident | Revoke application permission |
| 15 | Deployment incident | Rename required database table |
| 16 | Lock contention | Block a concurrent transaction |
| 17 | Deadlock | Reproduce circular locking |
| 18 | Connection exhaustion | Restrict application connections |
| 19 | Query performance | Compare execution plans |
| 20 | Query timeout | Reproduce statement cancellation |
| 21 | Read-only connection | Simulate incorrect endpoint selection |
| 22 | Backup and recovery | Recover deleted fictional records |
| 23 | Pool saturation | Simulate concurrent application demand |
| 24 | High availability | Observe managed database failover |
| 25 | Incident management | Prepare root cause analysis |
| 26 | Infrastructure automation | Integrate Terraform and Ansible |
| 27 | CI/CD | Implement controlled database migrations |
| 28 | Production readiness | Design secure database architecture |

---

# Part 22 — Official Learning Resources

| Topic | Official reference |
|---|---|
| Amazon RDS | [RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html?utm_source=chatgpt.com) |
| Amazon Aurora | [Aurora Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Welcome.html?utm_source=chatgpt.com) |
| RDS Proxy | [RDS Proxy Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html?utm_source=chatgpt.com) |
| Azure SQL | [Azure SQL Documentation](https://learn.microsoft.com/en-us/azure/azure-sql/?utm_source=chatgpt.com) |
| Azure PostgreSQL | [Azure PostgreSQL Documentation](https://learn.microsoft.com/en-us/azure/postgresql/?utm_source=chatgpt.com) |
| Azure MySQL | [Azure MySQL Documentation](https://learn.microsoft.com/en-us/azure/mysql/?utm_source=chatgpt.com) |
| Google Cloud SQL | [Cloud SQL Documentation](https://cloud.google.com/sql/docs?utm_source=chatgpt.com) |
| Cloud SQL Auth Proxy | [Auth Proxy Documentation](https://cloud.google.com/sql/docs/postgres/sql-proxy?utm_source=chatgpt.com) |
| AlloyDB | [AlloyDB Documentation](https://cloud.google.com/alloydb/docs?utm_source=chatgpt.com) |
| Spanner | [Spanner Documentation](https://cloud.google.com/spanner/docs?utm_source=chatgpt.com) |
| PostgreSQL | [PostgreSQL Documentation](https://www.postgresql.org/docs/current/?utm_source=chatgpt.com) |
| PostgreSQL monitoring | [Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring-stats.html?utm_source=chatgpt.com) |
| PostgreSQL query plans | [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html?utm_source=chatgpt.com) |
| PostgreSQL error codes | [SQLSTATE Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html?utm_source=chatgpt.com) |
| Python PostgreSQL driver | [Psycopg 3 Documentation](https://www.psycopg.org/psycopg3/docs/?utm_source=chatgpt.com) |
| FastAPI | [FastAPI Documentation](https://fastapi.tiangolo.com/?utm_source=chatgpt.com) |
| Database migrations | [Alembic Documentation](https://alembic.sqlalchemy.org/?utm_source=chatgpt.com) |
| PostgreSQL monitoring exporter | [Prometheus PostgreSQL Exporter](https://github.com/prometheus-community/postgres_exporter?utm_source=chatgpt.com) |

---

# Part 23 — Final End-to-End DevOps and SRE Architecture

```text
                         Developer
                             |
                            Git
                             |
                          GitHub
                             |
                       GitHub Actions
                             |
           -------------------------------------
           |                  |                |
       Terraform          Build Image      DB Migration
           |                  |                |
           v                  v                |
     Cloud Resources    Container Registry     |
           |                  |                |
        Ansible               |                |
           |                  |                |
           v                  v                |
       Linux / Kubernetes Application          |
                    |                          |
                    |--------------------------|
                    |
              Database Driver
                    |
              Connection Pool
                    |
          Private Network + TLS
                    |
       ------------------------------
       |             |              |
    AWS RDS      Azure PostgreSQL  Cloud SQL
       |             |              |
       ------------------------------
                    |
           Database Monitoring
                    |
       Prometheus / Cloud Metrics
                    |
                 Grafana
                    |
              Alertmanager
                    |
                 SRE Team
                    |
       Incident Diagnosis and Recovery
```

## The most important understanding

A managed database removes much of the operational burden of managing database infrastructure, but it does not remove the need to understand databases.

An SRE engineer working with managed databases should understand:

| Knowledge area | Why it matters |
|---|---|
| Linux | Application host troubleshooting |
| Networking | Database connectivity |
| SQL | Database operations and diagnostics |
| Authentication | Database login failures |
| Permissions | Authorization failures |
| Transactions | Data consistency |
| Locks | Application delays |
| Indexes | Query performance |
| Connection pools | Application scalability |
| Storage | Database capacity and latency |
| Backups | Data recovery |
| Replication | Availability and read scaling |
| Cloud IAM | Infrastructure administration |
| Terraform | Infrastructure provisioning |
| Ansible | Application configuration |
| GitHub Actions | Controlled application delivery |
| Prometheus and Grafana | Monitoring and alerting |
| Incident management | Root cause analysis and recovery |

**Training assumptions and limitations:** I have selected PostgreSQL 16 as the common database engine, Ubuntu 24.04 for application hosts, Python with FastAPI for the demonstration application, and single-zone databases for the initial cost-conscious exercises. The HA exercise is optional because it requires additional resources. The examples have not been executed against live AWS, Azure or Google Cloud accounts, and current regional availability, exact pricing, dependency releases and console layouts have not been independently verified. All incident simulations are designed for disposable training environments, not production databases.
