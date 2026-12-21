# Grafana — Complete Guide from Fundamentals to Production for DevOps and SRE

Grafana is an open-source **visualization, monitoring, analytics and alerting platform** that allows us to understand what is happening inside our infrastructure and applications.

In a production environment, we may have hundreds of servers, Kubernetes nodes, containers, databases and microservices. Manually connecting to each server to check its health is not practical.

Grafana provides a centralized interface through which we can monitor these systems.

For this explanation, we will primarily use:

- Ubuntu 24.04
- AWS EC2
- Docker and Docker Compose
- Prometheus
- Node Exporter
- Grafana
- Loki and Grafana Alloy
- Kubernetes
- A banking application as our production use case

---

# Part 1: Understanding Grafana

## 1. Why do we need Grafana?

Suppose a banking application has the following infrastructure:

```text
Banking Application
│
├── Frontend
├── Authentication Service
├── Account Service
├── Transaction Service
├── Payment Service
├── Oracle Database
└── Kubernetes Cluster
    ├── Control Plane
    ├── Worker Node 1
    └── Worker Node 2
```

At any given time, an SRE engineer may need to know:

- How many transactions are being processed?
- Are transactions failing?
- Is the database responding slowly?
- Which server is consuming excessive CPU?
- Are Kubernetes Pods restarting?
- What is the application's P99 latency?
- Are we meeting our availability SLO?
- Did the latest deployment introduce a problem?

Without Grafana, we might need to execute commands such as:

```bash
top
free -h
df -h
docker stats
kubectl top pods
kubectl get events
journalctl
```

These commands are useful for troubleshooting, but they primarily provide information about individual systems.

Grafana brings information from multiple systems into a centralized monitoring platform.

---

## 2. What exactly does Grafana do?

Grafana primarily performs five functions.

| Function | Purpose |
|---|---|
| Visualization | Converts raw data into graphs, charts and tables |
| Querying | Retrieves information from external data sources |
| Dashboards | Organizes related visualizations |
| Alerting | Evaluates conditions and sends notifications |
| Investigation | Helps engineers correlate metrics, logs and traces |

Grafana is generally **not responsible for collecting or permanently storing application metrics**.

That responsibility normally belongs to other components.

---

## 3. Grafana vs Prometheus

This is one of the most important distinctions.

| Feature | Prometheus | Grafana |
|---|---|---|
| Collects metrics | Yes | Generally no |
| Scrapes endpoints | Yes | No |
| Stores time-series metrics | Yes | Generally no |
| Query language | PromQL | Depends on data source |
| Visualization | Basic | Advanced |
| Dashboards | Limited | Extensive |
| Alert rule evaluation | Yes | Yes |
| Notification management | Alertmanager | Grafana Alerting |
| Multiple data sources | Primarily metrics ecosystem | Yes |
| Logs visualization | No native log storage | Yes, through log data sources |
| Distributed tracing | No native trace storage | Yes, through trace data sources |

### Simple analogy

Consider a banking reporting system.

| Component | Responsibility |
|---|---|
| Application | Generates information |
| Prometheus | Collects and stores measurements |
| Grafana | Presents measurements to engineers |
| Alertmanager | Routes and manages notifications |

Prometheus can operate without Grafana.

Grafana can operate without Prometheus.

However, they are commonly used together.

---

## 4. Does Prometheus send data to Grafana?

**Normally, no. Grafana queries Prometheus whenever it needs data.**

The communication looks like this:

```text
Application
    │
    │ Exposes /metrics
    ▼
Prometheus
    │
    │ Scrapes metrics periodically
    ▼
Prometheus Time-Series Database


Grafana
    │
    │ HTTP API request containing PromQL
    ▼
Prometheus
    │
    │ JSON query response
    ▼
Grafana
    │
    ▼
Dashboard displayed in browser
```

For example, Grafana may send this query:

```promql
up
```

To the Prometheus API:

```text
GET /api/v1/query?query=up
```

Prometheus returns the result, and Grafana converts it into a visualization.

For historical graphs, Grafana generally uses Prometheus's range query API.

```text
/api/v1/query_range
```

This is why Grafana does not need to maintain its own copy of all Prometheus metrics.

---

# Part 2: Grafana Architecture

## 5. High-level architecture

```text
                       Users
                         │
                         │ HTTP / HTTPS
                         ▼
                 Grafana Server
                         │
           ┌─────────────┼─────────────┐
           │             │             │
           ▼             ▼             ▼
      Prometheus        Loki          Tempo
       Metrics          Logs          Traces
           │             │             │
           ▼             ▼             ▼
      Metric Storage   Log Storage   Trace Storage
```

Grafana also maintains its own configuration database.

```text
Grafana Server
      │
      ├── Configuration Database
      │   ├── Users
      │   ├── Dashboards
      │   ├── Data source configurations
      │   ├── Organizations
      │   ├── Alert rules
      │   └── Preferences
      │
      └── External Data Sources
          ├── Prometheus
          ├── Loki
          ├── Tempo
          ├── PostgreSQL
          └── CloudWatch
```

---

## 6. Main components of Grafana

| Component | Responsibility |
|---|---|
| Grafana Server | Handles requests and application logic |
| Web UI | Interface accessed through a browser |
| Data source plugins | Communicate with external systems |
| Panel plugins | Render visualizations |
| Query engine integration | Executes queries against data sources |
| Configuration database | Stores Grafana configuration |
| Authentication system | Identifies users |
| Authorization system | Controls user access |
| Alerting engine | Evaluates alert rules |
| Notification system | Delivers alert notifications |
| Provisioning system | Loads configuration from files |

---

## 7. Grafana's internal database

By default, a standalone Grafana installation commonly uses SQLite.

In a Docker installation, its database is typically located at:

```text
/var/lib/grafana/grafana.db
```

This database stores Grafana configuration, not all the metrics collected by Prometheus.

Grafana also supports external databases such as:

| Database | Suitable scenario |
|---|---|
| SQLite | Local development, training, small standalone installations |
| PostgreSQL | Production and highly available Grafana |
| MySQL | Production and highly available Grafana |

For multiple Grafana replicas, a shared external database is normally required.

```text
                 Load Balancer
                       │
              ┌────────┴────────┐
              ▼                 ▼
         Grafana 1          Grafana 2
              │                 │
              └────────┬────────┘
                       ▼
                   PostgreSQL
```

---

## 8. Important Grafana ports and directories

| Port | Service |
|---|---|
| 3000 | Grafana |
| 9090 | Prometheus |
| 9100 | Node Exporter |
| 9093 | Alertmanager |
| 3100 | Loki |
| 3200 | Tempo HTTP API, commonly |
| 4317 | OpenTelemetry OTLP gRPC |
| 4318 | OpenTelemetry OTLP HTTP |
| 12345 | Grafana Alloy HTTP interface, commonly |

Important directories for the official Grafana Docker image:

| Directory | Purpose |
|---|---|
| `/etc/grafana/grafana.ini` | Main configuration |
| `/etc/grafana/provisioning/` | Provisioning configurations |
| `/var/lib/grafana/` | Persistent Grafana data |
| `/var/lib/grafana/plugins/` | Installed plugins |
| `/var/log/grafana/` | File logs when configured |

Docker installations commonly send logs to standard output.

---

# Part 3: Grafana Data Sources

## 9. What is a data source?

A data source is an external system from which Grafana retrieves information.

Grafana provides a common visualization interface, but the actual information may reside in completely different systems.

| Data source | Type of data | Query language or interface |
|---|---|---|
| Prometheus | Metrics | PromQL |
| Loki | Logs | LogQL |
| Tempo | Distributed traces | TraceQL |
| PostgreSQL | Relational data | SQL |
| MySQL | Relational data | SQL |
| InfluxDB | Time-series data | Flux, InfluxQL or SQL, depending on version |
| Elasticsearch | Logs and documents | Elasticsearch queries |
| AWS CloudWatch | AWS metrics and logs | CloudWatch APIs |
| Azure Monitor | Azure monitoring data | KQL and APIs |
| Google Cloud Monitoring | GCP monitoring data | Cloud Monitoring APIs |
| Graphite | Time-series metrics | Graphite functions |
| Jaeger | Distributed traces | Jaeger APIs |
| OpenSearch | Logs and search | OpenSearch queries |

Oracle connectivity generally requires an appropriate plugin or intermediary integration rather than assuming a built-in Oracle data source.

---

## 10. How Grafana communicates with different data sources

```text
Grafana
   │
   ├── HTTP API + PromQL ──────────► Prometheus
   │
   ├── HTTP API + LogQL ───────────► Loki
   │
   ├── HTTP API + TraceQL ─────────► Tempo
   │
   ├── SQL Protocol ───────────────► PostgreSQL
   │
   ├── SQL Protocol ───────────────► MySQL
   │
   └── AWS APIs + IAM ─────────────► CloudWatch
```

Grafana translates dashboard queries into requests understood by the configured data source.

This means learning Grafana alone is not enough.

An SRE engineer should also understand the query language of the underlying monitoring system.

---

# Part 4: Installing Grafana

## 11. Different ways to install Grafana

| Method | Suitable for |
|---|---|
| Linux package installation | Traditional Linux servers |
| Docker | Development and standalone monitoring |
| Docker Compose | Multi-component monitoring labs |
| Kubernetes | Cloud-native environments |
| Helm | Kubernetes deployment management |
| Grafana Cloud | Managed observability |
| Amazon Managed Grafana | AWS-managed Grafana |

For our training, Docker Compose is a suitable option because we can deploy the complete monitoring stack together.

---

## 12. Running Grafana using Docker

Assuming Docker is already installed:

```bash
docker volume create grafana-data
```

Run Grafana:

```bash
docker run -d \
  --name grafana \
  --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  -v grafana-data:/var/lib/grafana \
  grafana/grafana:latest
```

### Explanation

| Option | Purpose |
|---|---|
| `-d` | Runs the container in the background |
| `--name grafana` | Assigns a container name |
| `--restart unless-stopped` | Restarts the container automatically |
| `-p 127.0.0.1:3000:3000` | Publishes Grafana only on the host's loopback interface |
| `-v` | Mounts persistent storage |
| `grafana/grafana:latest` | Grafana container image |

For reproducible production deployments, use a verified version tag or image digest instead of `latest`.

Check the container:

```bash
docker ps
```

View logs:

```bash
docker logs grafana
```

Follow logs continuously:

```bash
docker logs -f grafana
```

---

## 13. Accessing Grafana on AWS EC2

Since we have published Grafana only on localhost, we can use SSH port forwarding from our laptop.

```bash
ssh -i key.pem \
  -L 3000:localhost:3000 \
  ubuntu@EC2_PUBLIC_IP
```

Open the browser on your laptop:

```text
http://localhost:3000
```

This avoids exposing Grafana directly to the public internet.

Alternatively, for a temporary classroom lab, publish:

```bash
-p 3000:3000
```

Then allow TCP port 3000 in the EC2 security group only from your trusted public IP address.

---

## 14. Default Grafana login credentials

For a fresh Grafana installation using default configuration:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin` |

Grafana normally asks you to change the password during the first login.

If a persistent volume already contains a Grafana database, the previously configured password remains in effect.

---

## 15. Why do we need a Docker volume?

Without persistent storage:

```text
Grafana Container
      │
      ├── Dashboards
      ├── Users
      └── Data source configuration
```

If the container is removed, its writable layer is also removed.

With persistent storage:

```text
Grafana Container
      │
      ▼
grafana-data Volume
      │
      ├── Grafana Database
      ├── Dashboards
      └── Configuration Data
```

The data remains even if the container is recreated.

Inspect the volume:

```bash
docker volume inspect grafana-data
```

---

# Part 5: Complete Monitoring Stack Using Docker Compose

## 16. Architecture of our lab

```text
Ubuntu 24.04 EC2
│
└── Docker
    │
    ├── Grafana
    │   └── Port 3000
    │
    ├── Prometheus
    │   └── Port 9090
    │
    ├── Node Exporter
    │   └── Port 9100
    │
    └── Monitoring Network
```

The data flow will be:

```text
Linux Host
    │
    ▼
Node Exporter
    │
    │ /metrics
    ▼
Prometheus
    │
    │ PromQL Queries
    ▼
Grafana
```

---

## 17. Create the project directory

```bash
mkdir -p ~/grafana-lab
cd ~/grafana-lab
```

Create the required files:

```bash
touch compose.yaml
touch prometheus.yml
```

Directory structure:

```text
grafana-lab/
├── compose.yaml
└── prometheus.yml
```

---

## 18. Configure Prometheus

Open:

```bash
nano prometheus.yml
```

Add:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:

  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090

  - job_name: node
    static_configs:
      - targets:
          - node-exporter:9100
```

### Configuration explanation

| Field | Purpose |
|---|---|
| `scrape_interval` | How frequently Prometheus collects metrics |
| `evaluation_interval` | How frequently Prometheus evaluates its rules |
| `scrape_configs` | Defines monitoring targets |
| `job_name` | Identifies a logical group of targets |
| `targets` | Addresses of metric endpoints |

Docker Compose provides internal DNS resolution using service names.

Therefore, Prometheus can access Node Exporter using:

```text
node-exporter:9100
```

---

## 19. Create the Docker Compose file

```bash
nano compose.yaml
```

Add:

```yaml
services:

  prometheus:
    image: prom/prometheus:latest
    restart: unless-stopped

    ports:
      - "127.0.0.1:9090:9090"

    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus

    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    restart: unless-stopped

    ports:
      - "127.0.0.1:3000:3000"

    volumes:
      - grafana-data:/var/lib/grafana

    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:latest
    restart: unless-stopped

    command:
      - "--path.rootfs=/host"

    pid: host

    volumes:
      - "/:/host:ro,rslave"

    networks:
      - monitoring

volumes:
  prometheus-data:
  grafana-data:

networks:
  monitoring:
    driver: bridge
```

This Node Exporter configuration provides access to host filesystem information through a read-only mount.

Some host network namespace metrics may still reflect the container's network namespace. For complete host monitoring, a native Node Exporter installation or an appropriately configured host-network deployment is preferable.

---

## 20. Start the monitoring stack

If you created the standalone Grafana container earlier, remove that container first to avoid a port conflict:

```bash
docker rm -f grafana
```

Then start Compose:

```bash
docker compose up -d
```

Check services:

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs
```

Check individual service logs:

```bash
docker compose logs prometheus
```

```bash
docker compose logs grafana
```

---

## 21. Verify Prometheus

Create SSH tunnels for both services:

```bash
ssh -i key.pem \
  -L 3000:localhost:3000 \
  -L 9090:localhost:9090 \
  ubuntu@EC2_PUBLIC_IP
```

Open Prometheus:

```text
http://localhost:9090
```

Execute:

```promql
up
```

Expected results:

```text
up{job="prometheus",instance="prometheus:9090"} 1

up{job="node",instance="node-exporter:9100"} 1
```

A value of `1` indicates that Prometheus successfully scraped the target.

A value of `0` indicates a scrape failure.

---

# Part 6: Connecting Grafana to Prometheus

## 22. Add a Prometheus data source

In Grafana, navigate to **Connections → Data sources → Add new data source**, or the equivalent menu in your installed version.

Search for Prometheus.

Configure:

| Field | Value |
|---|---|
| Name | Prometheus |
| Prometheus server URL | `http://prometheus:9090` |
| Authentication | None for this isolated lab |
| Scrape interval | `15s` |

Select **Save & test**.

Grafana should report successful communication with Prometheus.

---

## 23. Why do we use `prometheus:9090` instead of `localhost:9090`?

Each container has its own network namespace.

Inside the Grafana container:

```text
localhost
```

refers to the Grafana container itself.

It does not refer to the Prometheus container.

```text
Grafana Container
    │
    ├── localhost:3000 → Grafana
    │
    └── prometheus:9090 → Prometheus Container
```

Docker's internal DNS resolves the service name.

The browser uses:

```text
localhost:3000
```

Grafana's backend uses:

```text
prometheus:9090
```

These are two different network communication paths.

---

# Part 7: Understanding the Grafana Interface

## 24. Main sections of Grafana

| Section | Purpose |
|---|---|
| Home | Starting page |
| Dashboards | Create and manage dashboards |
| Explore | Execute queries and investigate data |
| Alerting | Manage alerts and notifications |
| Connections | Configure data sources |
| Administration | Manage users, organizations and settings |

The exact navigation labels can vary across Grafana versions.

---

## 25. What is Explore?

Explore is an interactive query environment.

It allows us to investigate data without creating a permanent dashboard.

For example, select Prometheus and execute:

```promql
node_memory_MemAvailable_bytes
```

Or:

```promql
up
```

Explore is particularly useful during production incidents.

```text
Alert received
      │
      ▼
Open Dashboard
      │
      ▼
Identify affected component
      │
      ▼
Open Explore
      │
      ▼
Execute detailed queries
      │
      ▼
Identify root cause
```

---

## 26. Query Builder vs Code Mode

Grafana's Prometheus query editor commonly provides two modes.

| Mode | Purpose |
|---|---|
| Builder | Visually construct queries |
| Code | Write PromQL directly |

Builder is useful for beginners.

Code mode is preferable for complex PromQL expressions, recording rules, SLO calculations and advanced troubleshooting.

---

# Part 8: Dashboards and Panels

## 27. What is a dashboard?

A dashboard is a collection of visualizations related to a system or application.

```text
Infrastructure Dashboard
│
├── CPU Utilization
├── Memory Utilization
├── Disk Utilization
├── Network Traffic
├── System Load
└── Server Availability
```

A banking application dashboard may contain:

```text
Banking Application Dashboard
│
├── Transactions per Second
├── Successful Transactions
├── Failed Transactions
├── Error Rate
├── P95 Latency
├── P99 Latency
├── Database Connections
└── Service Availability
```

---

## 28. What is a panel?

A panel is an individual visualization inside a dashboard.

```text
Dashboard
│
├── Panel 1: CPU Usage
├── Panel 2: Memory Usage
├── Panel 3: Disk Usage
└── Panel 4: Network Traffic
```

A panel typically contains:

| Component | Purpose |
|---|---|
| Data source | Where information comes from |
| Query | What information to retrieve |
| Visualization | How to display information |
| Unit | How values should be interpreted |
| Thresholds | How values should be highlighted |
| Legend | How series should be identified |
| Transformations | How query results should be processed |
| Overrides | Field-specific display configuration |

---

## 29. Types of visualizations

| Visualization | Best use case |
|---|---|
| Time series | CPU, memory, latency over time |
| Stat | Current availability or transaction count |
| Gauge | CPU or disk utilization |
| Bar gauge | Compare resource utilization across servers |
| Table | Pod status, database sessions |
| Bar chart | Compare categorical values |
| Pie chart | Distribution across categories |
| Heatmap | Latency distribution |
| Histogram | Distribution of measurements |
| State timeline | Service up/down history |
| Status history | Historical status changes |
| Logs | Application and infrastructure logs |
| Geomap | Geographical information |
| Node graph | Relationships between components |
| Canvas | Customized infrastructure diagrams |

### Choosing the right visualization

A CPU trend should normally use a time-series panel.

Current disk utilization may use a gauge.

The state of a service over the last 24 hours may use a state timeline.

A list of failed Kubernetes Pods may use a table.

The visualization should make operational decisions easier, not simply make the dashboard look attractive.

---

# Part 9: Creating a Linux Monitoring Dashboard

## 30. Create a dashboard

Navigate to:

```text
Dashboards → New → New dashboard
```

Select **Add visualization** and choose Prometheus.

Save the dashboard as:

```text
Linux Infrastructure Monitoring
```

We will now create individual panels.

---

## 31. Panel 1 — Server availability

Query:

```promql
up{job="node"}
```

Recommended configuration:

| Setting | Value |
|---|---|
| Title | Server Availability |
| Visualization | Stat |
| Query type | Instant |
| Value mapping | 1 → UP |
| Value mapping | 0 → DOWN |
| Threshold | 0 red |
| Threshold | 1 green |

Important: `up` represents Prometheus scrape availability, not necessarily complete application availability.

---

## 32. Panel 2 — CPU utilization

Query:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

### Understanding the query

```promql
node_cpu_seconds_total
```

A counter representing CPU time spent in different modes.

```promql
{mode="idle"}
```

Selects idle CPU time.

```promql
rate(...[5m])
```

Calculates the per-second average increase over five minutes.

```promql
avg by (instance)
```

Calculates the average across CPU cores for each monitored server.

```promql
1 - idle
```

Calculates non-idle CPU utilization.

```promql
100 *
```

Converts the fraction into a percentage.

Recommended settings:

| Setting | Value |
|---|---|
| Visualization | Time series |
| Unit | Percent (0–100) |
| Minimum | 0 |
| Maximum | 100 |
| Warning threshold | 70 |
| Critical threshold | 90 |

---

## 33. Panel 3 — Memory utilization

Query:

```promql
100 * (
  1 -
  (
    node_memory_MemAvailable_bytes
    /
    node_memory_MemTotal_bytes
  )
)
```

Why use `MemAvailable` instead of `MemFree`?

Linux uses available RAM for caching.

Memory used for reclaimable cache is not necessarily unavailable to applications.

`MemAvailable` provides a better estimate of memory that can be allocated without significant swapping.

Recommended visualization:

```text
Gauge or Time series
```

Unit:

```text
Percent (0–100)
```

---

## 34. Panel 4 — Available memory

```promql
node_memory_MemAvailable_bytes
```

Set the unit to:

```text
Bytes (IEC)
```

Grafana automatically converts values into KiB, MiB or GiB.

For example:

```text
2147483648 bytes → 2 GiB
```

There is no need to manually divide by 1024 multiple times when Grafana can format the value correctly.

---

## 35. Panel 5 — Disk utilization

```promql
100 * (
  1 -
  (
    node_filesystem_avail_bytes{
      mountpoint="/",
      fstype!~"tmpfs|overlay"
    }
    /
    node_filesystem_size_bytes{
      mountpoint="/",
      fstype!~"tmpfs|overlay"
    }
  )
)
```

Recommended thresholds:

| Disk usage | Status |
|---|---|
| Below 70% | Normal |
| 70–84% | Observe |
| 85–94% | Warning |
| 95% or above | Critical |

These thresholds are illustrative. Production thresholds should consider disk growth rate and recovery time.

---

## 36. Panel 6 — Inode utilization

```promql
100 * (
  1 -
  (
    node_filesystem_files_free{mountpoint="/"}
    /
    node_filesystem_files{mountpoint="/"}
  )
)
```

A filesystem may have available disk space but no available inodes.

This can happen when an application creates millions of small files.

Equivalent Linux command:

```bash
df -i
```

This is why monitoring only disk capacity is insufficient.

---

## 37. Panel 7 — Network receive throughput

```promql
sum by (instance) (
  rate(
    node_network_receive_bytes_total{
      device!~"lo|veth.*|docker.*"
    }[5m]
  )
)
```

Recommended unit:

```text
Bytes/sec
```

For bits per second:

```promql
8 * sum by (instance) (
  rate(
    node_network_receive_bytes_total{
      device!~"lo|veth.*|docker.*"
    }[5m]
  )
)
```

The distinction is important because network link speeds are usually expressed in bits per second.

---

## 38. Panel 8 — Network transmit throughput

```promql
sum by (instance) (
  rate(
    node_network_transmit_bytes_total{
      device!~"lo|veth.*|docker.*"
    }[5m]
  )
)
```

Network interface filters should be adjusted to the actual interfaces on your servers.

---

## 39. Panel 9 — System uptime

```promql
time() - node_boot_time_seconds
```

Explanation:

```promql
time()
```

Returns the evaluation timestamp in seconds.

```promql
node_boot_time_seconds
```

Returns the system boot timestamp.

The difference is the server's uptime.

Set the Grafana unit to a duration in seconds.

---

## 40. Panel 10 — System load

```promql
node_load1
```

```promql
node_load5
```

```promql
node_load15
```

These represent load averages over one, five and fifteen minutes.

To normalize the one-minute load by CPU count:

```promql
node_load1
/
count by (instance) (
  node_cpu_seconds_total{mode="idle"}
)
```

A normalized load above `1` may indicate contention, although Linux load average also includes tasks waiting in uninterruptible sleep.

---

## 41. Panel 11 — Disk read throughput

```promql
rate(
  node_disk_read_bytes_total{
    device!~"loop.*|ram.*"
  }[5m]
)
```

Unit:

```text
Bytes/sec
```

---

## 42. Panel 12 — Disk write throughput

```promql
rate(
  node_disk_written_bytes_total{
    device!~"loop.*|ram.*"
  }[5m]
)
```

These panels are useful when troubleshooting database performance and storage bottlenecks.

---

## 43. Recommended infrastructure dashboard layout

```text
┌─────────────────┬─────────────────┬─────────────────┐
│ Server Status   │ System Uptime   │ CPU Usage       │
├─────────────────┼─────────────────┼─────────────────┤
│ Memory Usage    │ Disk Usage      │ Inode Usage     │
├─────────────────┴─────────────────┴─────────────────┤
│ CPU Utilization Over Time                           │
├─────────────────────────────────────────────────────┤
│ Memory Utilization Over Time                        │
├──────────────────────────┬──────────────────────────┤
│ Network Receive          │ Network Transmit         │
├──────────────────────────┼──────────────────────────┤
│ Disk Read                │ Disk Write               │
├──────────────────────────┴──────────────────────────┤
│ System Load                                         │
└─────────────────────────────────────────────────────┘
```

---

# Part 10: Importing Existing Dashboards

## 44. Grafana dashboard community

Grafana has a public dashboard catalog containing dashboards created by the community and vendors.

[Grafana Dashboard Catalog](https://grafana.com/grafana/dashboards/?utm_source=chatgpt.com)

Commonly used dashboard IDs include:

| Dashboard | ID |
|---|---:|
| Node Exporter Full | 1860 |
| Kubernetes Cluster Monitoring | 315 |
| Docker and system monitoring | 893 |

Dashboard compatibility depends on the exporters, metric names, labels and dashboard revisions.

---

## 45. Import Node Exporter Full

Navigate to:

```text
Dashboards → New → Import
```

Enter:

```text
1860
```

Load the dashboard.

Select the Prometheus data source.

Import it.

This provides an extensive Linux infrastructure monitoring dashboard.

For training, I recommend creating a few panels manually before importing a complete dashboard. Otherwise, participants may learn to use dashboards without understanding the underlying PromQL.

---

# Part 11: Time Ranges and Query Resolution

## 46. Grafana time picker

Grafana allows users to select time ranges such as:

| Time range | Typical use |
|---|---|
| Last 5 minutes | Immediate incident |
| Last 15 minutes | Recent alert investigation |
| Last 1 hour | Deployment verification |
| Last 6 hours | Operational monitoring |
| Last 24 hours | Daily analysis |
| Last 7 days | Weekly trends |
| Last 30 days | Capacity planning |

You can also specify absolute start and end times.

This is useful when investigating a known incident.

---

## 47. Dashboard refresh interval

Grafana can refresh dashboards periodically.

Examples:

```text
5s
10s
30s
1m
5m
```

However, if Prometheus scrapes every 15 seconds, refreshing Grafana every second will not produce new underlying samples every second.

It will mostly generate additional queries.

```text
Prometheus scrape interval: 15 seconds
Grafana refresh interval:    1 second
```

This creates unnecessary query load.

A reasonable starting point for our lab is:

```text
Scrape interval: 15 seconds
Dashboard refresh: 30 seconds
```

---

## 48. Scrape interval vs refresh interval vs evaluation interval

| Interval | Component | Responsibility |
|---|---|---|
| Scrape interval | Prometheus | Collect metrics |
| Evaluation interval | Prometheus | Evaluate Prometheus rules |
| Refresh interval | Grafana dashboard | Refresh visualizations |
| Alert evaluation interval | Grafana Alerting | Evaluate Grafana alert rules |
| Query step | Grafana/Prometheus | Resolution of returned time-series points |

These intervals are independent.

---

## 49. Instant query vs range query

### Instant query

Returns the value at a particular evaluation time.

```promql
up
```

Suitable for:

```text
Current status
Current memory utilization
Current number of running Pods
```

### Range query

Evaluates the expression at multiple timestamps.

Suitable for:

```text
CPU over the last hour
Latency over the last day
Transaction rate over the last week
```

| Feature | Instant query | Range query |
|---|---|---|
| Evaluation timestamps | One | Multiple |
| Typical visualization | Stat, table | Time series |
| Data returned | Current evaluated values | Historical evaluated values |

An instant query can still use historical samples internally through functions such as `rate()`.

---

## 50. Understanding `$__interval`

Grafana provides built-in variables that dynamically adjust to dashboard time ranges and panel resolution.

```promql
rate(http_requests_total[$__interval])
```

However, for Prometheus counter rates, `$__rate_interval` is generally a better choice.

---

## 51. Understanding `$__rate_interval`

```promql
rate(http_requests_total[$__rate_interval])
```

Grafana calculates a suitable rate window based on the query resolution and configured scrape interval.

It is designed to avoid windows that are too short to contain enough Prometheus samples.

For dashboard queries:

```promql
rate(node_cpu_seconds_total[$__rate_interval])
```

For alert rules, use an explicit and appropriate evaluation window, such as:

```promql
rate(node_cpu_seconds_total[5m])
```

This makes the alert independent of dashboard display settings.

---

## 52. Important built-in Grafana variables

| Variable | Purpose |
|---|---|
| `$__interval` | Automatically calculated query interval |
| `$__rate_interval` | Suitable Prometheus rate window |
| `$__range` | Selected dashboard time range |
| `$__range_s` | Dashboard time range in seconds |
| `$__from` | Start timestamp, normally milliseconds |
| `$__to` | End timestamp, normally milliseconds |
| `$__timezone` | Selected timezone |

Example:

```promql
increase(http_requests_total[$__range])
```

This estimates the number of requests during the currently selected dashboard time range.

---

# Part 12: Dashboard Variables

## 53. Why do we need variables?

Suppose we have 100 servers.

Without variables, we might create 100 dashboards.

```text
Server 1 Dashboard
Server 2 Dashboard
Server 3 Dashboard
...
Server 100 Dashboard
```

This is difficult to maintain.

Instead, create one dashboard with a server selection variable.

```text
Infrastructure Dashboard

Server: [server-01 ▼]
```

Changing the variable updates all related panels.

---

## 54. Types of variables

| Variable type | Purpose |
|---|---|
| Query | Retrieve values from a data source |
| Custom | Define a fixed list of values |
| Text box | Accept user input |
| Constant | Store a fixed value |
| Data source | Select a data source |
| Interval | Select an aggregation interval |
| Ad hoc filters | Apply dynamic label filters |

---

## 55. Create an instance variable

Open dashboard settings and navigate to **Variables**.

Create a variable:

| Field | Value |
|---|---|
| Name | `instance` |
| Type | Query |
| Data source | Prometheus |
| Query type | Label values |
| Metric | `up` |
| Label | `instance` |
| Label filter | `job="node"` |

The equivalent classic variable query is:

```text
label_values(up{job="node"}, instance)
```

Note that `label_values()` is a Grafana variable-query helper, not a standard PromQL function.

---

## 56. Use the variable in a panel

Before:

```promql
node_memory_MemAvailable_bytes
```

After:

```promql
node_memory_MemAvailable_bytes{
  instance="$instance"
}
```

For a multi-value variable, use a regex matcher:

```promql
node_memory_MemAvailable_bytes{
  instance=~"$instance"
}
```

A more explicit formatting option is:

```promql
node_memory_MemAvailable_bytes{
  instance=~"${instance:regex}"
}
```

---

## 57. Enable multi-value and All options

Enable:

```text
Multi-value
Include All option
```

This allows users to select:

```text
server-01
server-02
server-03
All
```

All relevant panels update automatically.

Be careful with the All option in very large environments because it can generate expensive queries.

---

## 58. Chained variables

Variables can depend on one another.

```text
Environment
     │
     ▼
Cluster
     │
     ▼
Namespace
     │
     ▼
Application
     │
     ▼
Pod
```

Example Kubernetes dashboard:

```text
Environment: Production
Cluster: Banking-EKS
Namespace: payments
Application: payment-service
Pod: All
```

This makes one dashboard reusable across multiple environments.

---

## 59. Repeating panels

Grafana can repeat a panel for each selected variable value.

For example:

```text
CPU Usage - Server 1
CPU Usage - Server 2
CPU Usage - Server 3
```

Instead of manually creating each panel, configure panel repetition using the `instance` variable.

This is useful for small groups of servers, but hundreds of repeated panels can overload the dashboard.

---

# Part 13: Panel Configuration

## 60. Units

Grafana supports many units.

| Metric | Appropriate unit |
|---|---|
| CPU utilization | Percent |
| Memory capacity | Bytes |
| Network throughput | Bytes/sec or bits/sec |
| Request latency | Seconds or milliseconds |
| Request rate | Requests/sec |
| Uptime | Duration |
| Temperature | Celsius |
| Transaction amount | Currency, where authorized |

Correct units are important because incorrectly formatted data can lead to incorrect operational decisions.

---

## 61. Thresholds

Thresholds change the visual appearance of a panel when values cross defined limits.

Example:

```text
CPU below 70%  → Green
CPU above 70%  → Yellow
CPU above 90%  → Red
```

Thresholds are primarily visual indicators.

**A Grafana panel threshold does not automatically create an alert rule.**

Alerting must be configured separately.

---

## 62. Value mappings

Value mappings convert raw values into readable information.

| Raw value | Display value |
|---|---|
| 0 | DOWN |
| 1 | UP |
| 2 | DEGRADED |
| Null | NO DATA |

For Prometheus `up`, only `0` and `1` are normally expected.

Value mappings are particularly useful for Stat, Table and State timeline panels.

---

## 63. Legend configuration

A Prometheus query might return:

```text
node_memory_MemAvailable_bytes{
  instance="server-01:9100",
  job="node"
}
```

Instead of displaying the complete label set, configure the legend as:

```text
{{instance}}
```

For application monitoring:

```text
{{service}} - {{status}}
```

This makes graphs easier to interpret.

---

## 64. Field overrides

Overrides allow different fields within the same panel to have different display settings.

For example:

| Field | Display configuration |
|---|---|
| P50 latency | Blue line |
| P95 latency | Orange line |
| P99 latency | Red line |
| SLO threshold | Dashed line |

Overrides affect how information is displayed, not how the underlying metric is collected.

---

## 65. Tooltip modes

Grafana can display information when users hover over a graph.

Common modes include:

| Mode | Purpose |
|---|---|
| Single | Show one series |
| All | Show all series at a timestamp |
| Hidden | Disable tooltip |

The All mode is useful when comparing CPU, latency or error rates across multiple services.

---

# Part 14: Transformations and Expressions

## 66. What are transformations?

Transformations process query results before displaying them in a panel.

```text
Data Source
    │
    ▼
Query Result
    │
    ▼
Grafana Transformation
    │
    ▼
Visualization
```

They do not modify the original Prometheus metrics or database records.

---

## 67. Common transformations

| Transformation | Purpose |
|---|---|
| Reduce | Convert a series into a single value |
| Organize fields | Rename, hide or reorder columns |
| Join by field | Combine results using a common field |
| Merge series/tables | Combine compatible results |
| Filter data | Remove unwanted rows or fields |
| Group by | Group and calculate values |
| Add field from calculation | Create a calculated field |
| Labels to fields | Convert labels into table columns |
| Sort by | Sort returned information |
| Limit | Restrict the number of rows |

---

## 68. Reduce transformation

Suppose Prometheus returns:

```text
CPU utilization over the last hour
```

Grafana can reduce this series to:

| Calculation | Meaning |
|---|---|
| Last | Last value |
| Last not null | Most recent non-null value |
| Mean | Average of returned samples |
| Max | Maximum returned value |
| Min | Minimum returned value |
| Total | Sum of returned values |

Be careful with Total.

Summing sampled values of a cumulative Prometheus counter is generally incorrect for calculating the number of events.

Use:

```promql
increase(http_requests_total[1h])
```

instead.

---

## 69. Joining multiple queries

Suppose Query A returns:

```text
Instance     CPU
server-01    45
server-02    70
```

Query B returns:

```text
Instance     Memory
server-01    60
server-02    85
```

A join transformation can produce:

| Instance | CPU | Memory |
|---|---:|---:|
| server-01 | 45% | 60% |
| server-02 | 70% | 85% |

This is useful for creating infrastructure summary tables.

---

## 70. Grafana transformations vs PromQL

| Requirement | Preferred approach |
|---|---|
| Calculate counter rate | PromQL |
| Calculate P99 latency | PromQL |
| Aggregate metrics across services | PromQL |
| Rename table columns | Grafana transformation |
| Hide unwanted display fields | Grafana transformation |
| Join results from different data sources | Grafana transformation, where supported |
| Create reusable metric calculations | Prometheus recording rules |

Where possible, perform metric calculations at the data source.

This reduces the amount of data transferred and processed by Grafana.

---

## 71. Grafana expressions

Grafana also supports server-side expressions, particularly for alerting and certain multi-query calculations.

Examples:

```text
Query A = Failed requests
Query B = Total requests
Expression C = $A / $B * 100
```

Common expression types include:

| Expression | Purpose |
|---|---|
| Math | Mathematical calculations |
| Reduce | Reduce time series to numeric values |
| Resample | Align timestamps |
| Threshold | Evaluate a condition |

Expressions are especially important when creating Grafana-managed alerts.

---

# Part 15: Monitoring a Banking Application

## 72. Application monitoring architecture

```text
Banking Application
      │
      ├── /health
      │
      └── /metrics
             │
             ▼
        Prometheus
             │
             ▼
          Grafana
```

Assume our banking application exposes the following metrics:

| Metric | Type |
|---|---|
| `bank_http_requests_total` | Counter |
| `bank_transactions_total` | Counter |
| `bank_request_duration_seconds` | Histogram |
| `bank_active_requests` | Gauge |
| `bank_database_connections` | Gauge |
| `bank_database_connection_errors_total` | Counter |

These are example application metric names. Your application must expose them before the queries will return data.

---

## 73. Total requests per second

```promql
sum(
  rate(bank_http_requests_total[$__rate_interval])
)
```

Recommended visualization:

```text
Time series
```

This tells us the application traffic rate.

---

## 74. Requests per service

```promql
sum by (service) (
  rate(bank_http_requests_total[$__rate_interval])
)
```

Example:

```text
authentication-service: 150 requests/sec
payment-service:         80 requests/sec
account-service:        200 requests/sec
```

---

## 75. Transactions processed during the selected time range

```promql
sum(
  increase(bank_transactions_total[$__range])
)
```

Recommended visualization:

```text
Stat
```

This represents an estimated increase in the transaction counter over the selected range.

Prometheus counters are suitable for operational monitoring, not authoritative financial accounting.

---

## 76. Successful transactions

```promql
sum(
  rate(
    bank_transactions_total{
      status="success"
    }[$__rate_interval]
  )
)
```

---

## 77. Failed transactions

```promql
sum(
  rate(
    bank_transactions_total{
      status="failed"
    }[$__rate_interval]
  )
)
```

---

## 78. Transaction failure percentage

```promql
100 *
sum(
  rate(
    bank_transactions_total{
      status="failed"
    }[5m]
  )
)
/
sum(
  rate(bank_transactions_total[5m])
)
```

Example:

```text
Total transactions/sec: 1000
Failed transactions/sec: 20

Failure percentage = 2%
```

If there is no traffic, the division can produce `NaN`. A production dashboard should distinguish no traffic from a genuine zero error rate.

---

## 79. HTTP server error percentage

```promql
100 *
sum(
  rate(
    bank_http_requests_total{
      status=~"5.."
    }[5m]
  )
)
/
sum(
  rate(bank_http_requests_total[5m])
)
```

HTTP 5xx errors are generally useful indicators of server-side failures.

Business transaction failures and HTTP failures are different measurements.

For example, an application may return HTTP 200 while reporting a declined transaction in the response body.

Both should be monitored appropriately.

---

## 80. P50 latency

```promql
histogram_quantile(
  0.50,
  sum by (le) (
    rate(
      bank_request_duration_seconds_bucket[
        $__rate_interval
      ]
    )
  )
)
```

P50 represents the median estimated request latency.

---

## 81. P95 latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(
      bank_request_duration_seconds_bucket[
        $__rate_interval
      ]
    )
  )
)
```

Approximately 95% of requests complete within the returned duration.

---

## 82. P99 latency

For the banking application metric used in our monitoring lab:

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(
      day5_request_duration_seconds_bucket[5m]
    )
  )
)
```

For the generic banking application:

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(
      bank_request_duration_seconds_bucket[
        $__rate_interval
      ]
    )
  )
)
```

If the result is:

```text
0.850
```

The estimated P99 latency is:

```text
850 milliseconds
```

This means approximately 99% of requests complete within that duration.

The remaining 1% take longer.

Grafana can display the metric using a seconds unit and automatically format subsecond values as milliseconds.

---

## 83. P99 latency per service

```promql
histogram_quantile(
  0.99,
  sum by (service, le) (
    rate(
      bank_request_duration_seconds_bucket[5m]
    )
  )
)
```

This is more useful than only calculating a global P99.

A single service experiencing poor latency can be hidden by a global aggregate.

---

## 84. Average request latency

```promql
sum(
  rate(bank_request_duration_seconds_sum[5m])
)
/
sum(
  rate(bank_request_duration_seconds_count[5m])
)
```

Average latency and P99 latency answer different questions.

| Metric | Meaning |
|---|---|
| Average | Overall mean request duration |
| P50 | Typical request duration |
| P95 | Slower requests |
| P99 | Tail latency |
| P99.9 | Extreme tail latency |

A banking application may have an average latency of 100 ms while its P99 latency is 3 seconds.

Looking only at the average would hide the experience of slower users.

---

## 85. Active database connections

```promql
sum by (service) (
  bank_database_connections
)
```

Recommended visualization:

```text
Time series
```

If database connections increase continuously while traffic remains constant, possible causes include connection leaks, slow queries or connection pool misconfiguration.

---

## 86. Database connection errors

```promql
sum by (service) (
  rate(
    bank_database_connection_errors_total[5m]
  )
)
```

This panel helps identify database connectivity failures.

---

## 87. Recommended banking application dashboard

```text
┌────────────────┬────────────────┬────────────────┐
│ Requests/sec   │ Success Rate   │ Failure Rate   │
├────────────────┼────────────────┼────────────────┤
│ Transactions   │ P95 Latency    │ P99 Latency    │
├────────────────┴────────────────┴────────────────┤
│ Requests per Service                             │
├──────────────────────────────────────────────────┤
│ P50 / P95 / P99 Latency                          │
├──────────────────────────────────────────────────┤
│ Error Rate by Service                            │
├─────────────────────────┬────────────────────────┤
│ Database Connections    │ DB Connection Errors   │
├─────────────────────────┴────────────────────────┤
│ Service Availability                             │
└──────────────────────────────────────────────────┘
```

---

# Part 16: RED, USE and Golden Signals

## 88. RED Method

The RED method is particularly useful for monitoring request-driven services.

| Signal | Meaning |
|---|---|
| Rate | Requests per second |
| Errors | Failed requests |
| Duration | Request latency |

Example banking service:

```text
Payment Service
│
├── Rate: 500 requests/sec
├── Errors: 2%
└── Duration: P99 = 850 ms
```

RED helps us understand the service from the consumer's perspective.

---

## 89. USE Method

The USE method is useful for infrastructure resources.

| Signal | Meaning |
|---|---|
| Utilization | How busy the resource is |
| Saturation | How much work is waiting |
| Errors | Resource failures |

Example CPU monitoring:

```text
Utilization: 95%
Saturation: High run queue
Errors: Hardware or execution errors, where applicable
```

Example disk monitoring:

```text
Utilization: Device busy time
Saturation: I/O queue and latency
Errors: Storage errors
```

---

## 90. Four Golden Signals

Google's SRE methodology describes four important monitoring signals.

| Signal | Banking example |
|---|---|
| Latency | Payment processing time |
| Traffic | Transactions per second |
| Errors | Failed transactions |
| Saturation | Database connection pool exhaustion |

A good application dashboard should generally cover these four areas.

---

# Part 17: Grafana Alerting

## 91. Why do we need alerting?

Dashboards require someone to look at them.

An SRE engineer cannot continuously watch every dashboard.

Alerting automatically evaluates conditions and notifies the appropriate team when something requires attention.

```text
Metric
   │
   ▼
Alert Rule Evaluation
   │
   ▼
Condition Breached
   │
   ▼
Alert Instance
   │
   ▼
Notification Policy
   │
   ▼
Contact Point
   │
   ▼
SRE Engineer
```

---

## 92. Main components of Grafana Alerting

| Component | Responsibility |
|---|---|
| Alert rule | Defines what to monitor |
| Evaluation group | Controls evaluation scheduling |
| Query | Retrieves monitoring data |
| Expression | Processes query results |
| Condition | Determines whether an alert should fire |
| Alert instance | Individual alert generated for a label set |
| Contact point | Notification destination |
| Notification policy | Routes notifications |
| Silence | Temporarily suppresses notifications |
| Mute timing | Defines recurring notification suppression periods |
| Labels | Identify and route alerts |
| Annotations | Provide descriptive information |

---

## 93. Grafana-managed vs data source-managed alerts

| Feature | Grafana-managed | Prometheus/data source-managed |
|---|---|---|
| Rule evaluation | Grafana | Prometheus or compatible backend |
| Multiple data sources | Supported for compatible sources | Generally backend-specific |
| Rule storage | Grafana configuration | Backend rule configuration |
| Notification routing | Grafana Alerting | Alertmanager or backend equivalent |
| Git-based configuration | Provisioning/API | YAML and GitOps |
| Best use | Centralized multi-source alerting | Metrics-native infrastructure alerting |

Both approaches are valid.

Avoid defining the same alert independently in both systems unless duplicate notifications are intentional.

---

## 94. Create a CPU alert

Navigate to:

```text
Alerting → Alert rules → New alert rule
```

Configure Query A:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

Create a Reduce expression if using a range query:

```text
Input: A
Function: Last
```

Create a threshold condition:

```text
CPU utilization is above 80
```

Configure:

| Setting | Value |
|---|---|
| Alert name | HighCPUUtilization |
| Evaluation interval | 1 minute |
| Pending period | 5 minutes |
| Severity | warning |
| Team | infrastructure |

Example annotations:

```text
Summary:
High CPU utilization on {{ $labels.instance }}

Description:
CPU utilization has exceeded 80% for five minutes.
```

---

## 95. Understanding the pending period

Suppose CPU usage crosses 80%.

```text
10:00 → CPU 85% → Pending
10:01 → CPU 87% → Pending
10:02 → CPU 90% → Pending
10:03 → CPU 88% → Pending
10:04 → CPU 91% → Pending
10:05 → CPU 92% → Alerting
```

If CPU drops below the threshold before the pending period completes, the alert normally returns to its normal state.

This helps prevent alerts caused by short-lived spikes.

---

## 96. Alert states

| State | Meaning |
|---|---|
| Normal | Condition is not breached |
| Pending | Condition breached but pending period not completed |
| Alerting | Alert condition is active |
| Recovering | Condition cleared but configured recovery period remains |
| No Data | Query returned no usable data |
| Error | Rule evaluation failed |

The available states and behavior depend on alert rule configuration and Grafana version.

---

## 97. No Data vs zero

This is an important monitoring concept.

```text
CPU usage = 0%
```

means a measurement exists with a value of zero.

```text
No Data
```

means the monitoring system does not have a usable measurement.

Possible reasons include:

```text
Exporter stopped
Prometheus unavailable
Network connectivity failure
Incorrect metric name
Incorrect label selector
Target removed
```

Do not automatically treat all missing data as healthy.

---

## 98. Create a server-down alert

```promql
up{job="node"} == bool 0
```

Set the threshold condition:

```text
Above 0
```

Pending period:

```text
2 minutes
```

The `bool` modifier returns `1` for failed targets and `0` for healthy targets, making the numeric threshold straightforward.

If the target disappears completely from Prometheus configuration, the series may become absent instead of returning zero.

A separate missing-target alert can use:

```promql
absent(up{job="node"})
```

---

## 99. Create a disk utilization alert

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{mountpoint="/"}
  /
  node_filesystem_size_bytes{mountpoint="/"}
)
```

Condition:

```text
Above 85%
```

Pending period:

```text
10 minutes
```

Labels:

```text
severity=warning
team=infrastructure
```

A second critical alert may use a higher threshold, with notification policies configured to avoid unnecessary duplication.

---

## 100. Predictive disk capacity alert

Instead of waiting for the disk to become full:

```promql
predict_linear(
  node_filesystem_avail_bytes{mountpoint="/"}[6h],
  24 * 3600
)
```

Condition:

```text
Below 0
```

This predicts whether the available disk space could become negative within the next 24 hours based on a linear trend over the previous six hours.

It is useful for detecting steadily growing application logs or database storage.

However, linear predictions can be inaccurate for workloads with irregular growth or periodic cleanup.

---

## 101. Create a high application error-rate alert

```promql
100 *
sum(
  rate(
    bank_http_requests_total{
      status=~"5.."
    }[5m]
  )
)
/
sum(
  rate(bank_http_requests_total[5m])
)
```

Condition:

```text
Above 5%
```

Pending period:

```text
5 minutes
```

For production, also consider a minimum traffic condition to prevent a single failed request during very low traffic from generating unnecessary alerts.

---

## 102. Create a P99 latency alert

```promql
histogram_quantile(
  0.99,
  sum by (service, le) (
    rate(bank_request_duration_seconds_bucket[5m])
  )
)
```

Condition:

```text
Above 0.5
```

Because the metric uses seconds:

```text
0.5 seconds = 500 milliseconds
```

Configure a pending period appropriate to the application's latency objectives.

---

# Part 18: Contact Points and Notification Policies

## 103. What is a contact point?

A contact point defines where notifications should be sent.

Common integrations include:

| Contact point | Use case |
|---|---|
| Email | General notifications |
| Slack | Engineering team channels |
| Microsoft Teams | Enterprise collaboration |
| PagerDuty | On-call incident management |
| Webhook | Custom integrations |
| Telegram | Team notifications |
| Alertmanager | External alert routing |

---

## 104. Configure email notifications

Grafana requires SMTP configuration for email delivery.

Example Compose configuration:

```yaml
environment:
  GF_SMTP_ENABLED: "true"
  GF_SMTP_HOST: "smtp.example.com:587"
  GF_SMTP_USER: "${SMTP_USER}"
  GF_SMTP_PASSWORD: "${SMTP_PASSWORD}"
  GF_SMTP_FROM_ADDRESS: "monitoring@example.com"
  GF_SMTP_FROM_NAME: "Banking Monitoring"
  GF_SMTP_STARTTLS_POLICY: "MandatoryStartTLS"
```

Use valid SMTP server settings and credentials.

For production, use an appropriate secret-management mechanism instead of committing credentials to Git.

After configuring SMTP, create an Email contact point under Grafana Alerting.

---

## 105. Notification policies

Notification policies determine which alerts go to which teams.

```text
Grafana Alerting
       │
       ├── severity=critical
       │       └── On-call SRE
       │
       ├── team=database
       │       └── Database Team
       │
       ├── team=security
       │       └── Security Operations
       │
       └── severity=warning
               └── Engineering Channel
```

Example routing:

| Alert | Labels | Destination |
|---|---|---|
| Database unavailable | team=database, severity=critical | Database on-call |
| High CPU | team=infrastructure, severity=warning | Infrastructure team |
| Authentication failures | team=security | Security team |
| Payment service unavailable | team=payments, severity=critical | Payment on-call |

---

## 106. Grouping notifications

Suppose 50 Kubernetes Pods become unavailable because a worker node fails.

Without grouping:

```text
50 Pods → 50 separate notifications
```

With grouping:

```text
50 related alerts → Grouped notification
```

Grouping reduces alert fatigue.

Common grouping labels include:

```text
alertname
cluster
namespace
service
```

---

## 107. Group wait, group interval and repeat interval

| Setting | Meaning |
|---|---|
| Group wait | Initial wait before sending a grouped notification |
| Group interval | Wait before sending updates about new alerts in an existing group |
| Repeat interval | Time before repeating an unresolved notification |

Illustrative configuration:

```text
Group wait:      30 seconds
Group interval:  5 minutes
Repeat interval: 4 hours
```

---

## 108. Silences

A silence temporarily suppresses notifications for matching alerts.

Example:

```text
Maintenance:
Sunday 02:00–03:00
```

Silence matching:

```text
instance=database-server-01
```

Alert evaluation can continue while notifications are suppressed.

---

## 109. Mute timings

Mute timings are useful for recurring schedules.

For example:

```text
Every Sunday
02:00–03:00
```

This differs from a one-time silence.

---

## 110. Alert fatigue

Alert fatigue occurs when engineers receive too many notifications that do not require meaningful action.

Bad alert:

```text
CPU crossed 50% for 10 seconds.
```

Better alert:

```text
CPU remains above 90%, request latency is increasing,
and the service is experiencing sustained resource saturation.
```

A good alert should be actionable, meaningful, routed to the correct owner, and accompanied by sufficient troubleshooting information.

---

# Part 19: Grafana and SRE — SLI, SLO and Error Budgets

## 111. Service Level Indicator (SLI)

An SLI is a measurement of service reliability.

Examples:

| SLI | Measurement |
|---|---|
| Availability | Successful requests / total requests |
| Latency | Requests completed within 500 ms |
| Correctness | Correctly processed transactions |
| Freshness | Data updated within expected time |

---

## 112. Service Level Objective (SLO)

An SLO defines the target for an SLI.

Example:

```text
99.9% of eligible payment requests must succeed
over a rolling 30-day period.
```

---

## 113. Service Level Agreement (SLA)

An SLA is a formal agreement, potentially including contractual consequences.

| Term | Meaning |
|---|---|
| SLI | Actual measurement |
| SLO | Internal reliability objective |
| SLA | Formal service commitment |

---

## 114. Availability SLI using PromQL

```promql
1 -
(
  sum(
    increase(
      bank_http_requests_total{
        status=~"5.."
      }[30d]
    )
  )
  /
  sum(
    increase(bank_http_requests_total[30d])
  )
)
```

Multiply by 100 for percentage representation.

This example defines HTTP 5xx responses as bad events. Real SLO definitions must explicitly determine which requests and failure categories are eligible.

---

## 115. Latency SLI

Suppose our objective is:

```text
99% of requests should complete within 500 ms.
```

If the histogram contains a bucket with `le="0.5"`:

```promql
sum(
  increase(
    bank_request_duration_seconds_bucket{
      le="0.5"
    }[30d]
  )
)
/
sum(
  increase(
    bank_request_duration_seconds_count[30d]
  )
)
```

This directly measures the fraction of requests completing within the target duration.

It is often more appropriate for latency SLO calculations than simply monitoring P99.

---

## 116. Error budget

For a 99.9% availability SLO:

```text
Allowed error fraction = 1 - 0.999
                       = 0.001
                       = 0.1%
```

For 1,000,000 eligible requests:

```text
Allowed failed requests = 1,000
```

For a time-based 99.9% availability objective over 30 days:

```text
Allowed downtime = 43.2 minutes
```

Request-based and time-based error budgets are different models and should not be treated as interchangeable.

---

## 117. Error budget consumption

```promql
(
  sum(
    increase(
      bank_http_requests_total{
        status=~"5.."
      }[30d]
    )
  )
  /
  sum(
    increase(bank_http_requests_total[30d])
  )
)
/
0.001
```

Interpretation:

| Result | Meaning |
|---|---|
| 0.25 | 25% of error budget consumed |
| 0.50 | 50% consumed |
| 1.00 | 100% consumed |
| 2.00 | Twice the allowed error budget consumed |

---

## 118. Burn rate

Burn rate measures how quickly a service is consuming its error budget.

```promql
(
  sum(
    rate(
      bank_http_requests_total{
        status=~"5.."
      }[5m]
    )
  )
  /
  sum(
    rate(bank_http_requests_total[5m])
  )
)
/
0.001
```

For a 99.9% SLO:

| Actual error rate | Burn rate |
|---|---:|
| 0.1% | 1x |
| 0.5% | 5x |
| 1% | 10x |
| 5% | 50x |

Production SRE alerting often uses multi-window, multi-burn-rate alerts to detect both rapid and sustained error-budget consumption.

---

## 119. SLO dashboard

```text
┌─────────────────┬─────────────────┬─────────────────┐
│ Availability    │ SLO Target      │ Error Budget    │
│ 99.95%          │ 99.90%          │ 50% Remaining   │
├─────────────────┴─────────────────┴─────────────────┤
│ Availability Over Time                              │
├─────────────────────────────────────────────────────┤
│ Error Budget Consumption                            │
├─────────────────────────────────────────────────────┤
│ Short-window and Long-window Burn Rates             │
├─────────────────────────────────────────────────────┤
│ Latency SLO Compliance                              │
└─────────────────────────────────────────────────────┘
```

A 30-day SLO dashboard requires sufficient historical metric retention. A short-retention Prometheus installation cannot calculate a complete 30-day SLI.

---

# Part 20: Grafana and Logs Using Loki

## 120. Why do we need logs?

Metrics tell us that a problem exists.

Logs help explain what happened.

Example metric:

```text
Payment error rate = 15%
```

Example application log:

```json
{
  "level": "ERROR",
  "service": "payment-service",
  "error_code": "DB_CONNECTION_TIMEOUT",
  "trace_id": "abc123",
  "message": "Database connection timed out"
}
```

The metric identifies the symptom.

The log provides investigation details.

---

## 121. Grafana Loki architecture

```text
Application Containers
          │
          │ Logs
          ▼
Grafana Alloy / Fluent Bit / OTel Collector
          │
          ▼
         Loki
          │
          ├── Log Chunks
          └── Index
          │
          ▼
        Grafana
```

| Component | Responsibility |
|---|---|
| Application | Generates logs |
| Grafana Alloy | Collects, processes and forwards telemetry |
| Loki | Stores and queries logs |
| Grafana | Displays and investigates logs |

Grafana Alloy is the recommended successor for new Grafana-native log collection deployments rather than starting a new Promtail deployment.

---

## 122. Loki vs Prometheus

| Feature | Prometheus | Loki |
|---|---|---|
| Data | Metrics | Logs |
| Query language | PromQL | LogQL |
| Main data model | Time series | Log streams |
| Collection | Commonly pull-based | Commonly pushed by collectors |
| Primary purpose | Quantitative monitoring | Log investigation |
| Grafana integration | Yes | Yes |

---

## 123. Adding Loki as a Grafana data source

If Loki is running as a service in the same Docker network:

```text
http://loki:3100
```

Add a Loki data source under Connections.

The URL must be reachable from the Grafana server, not merely from the user's browser.

---

## 124. Basic LogQL queries

Retrieve payment service logs:

```logql
{service="payment-service"}
```

Filter logs containing ERROR:

```logql
{service="payment-service"} |= "ERROR"
```

Exclude debug messages:

```logql
{service="payment-service"} != "DEBUG"
```

Parse structured JSON logs:

```logql
{service="payment-service"} | json
```

Filter parsed fields:

```logql
{service="payment-service"}
| json
| level="ERROR"
```

Search for a specific error:

```logql
{service="payment-service"}
| json
| error_code="DB_CONNECTION_TIMEOUT"
```

---

## 125. Calculate error logs per second

```logql
sum(
  rate(
    {service="payment-service"} |= "ERROR" [5m]
  )
)
```

Count errors during the last hour:

```logql
sum(
  count_over_time(
    {service="payment-service"} |= "ERROR" [1h]
  )
)
```

Loki can derive metrics from logs, although directly instrumented Prometheus metrics are often more efficient for frequently evaluated operational indicators.

---

## 126. Banking application log security

A banking application may contain sensitive customer and financial information.

The recommended architecture is:

```text
Application
    │
    │ Generate sanitized structured logs
    ▼
Collector
    │
    │ Additional filtering and redaction
    ▼
Restricted Log Storage
    │
    ▼
Authorized Grafana Users
```

Sensitive information should be excluded or appropriately protected before it reaches centralized logging.

| Information | Recommended handling |
|---|---|
| Passwords | Never log |
| OTPs | Never log |
| PINs | Never log |
| CVV | Never log |
| Access tokens | Never log raw tokens |
| Database credentials | Never log |
| Full account numbers | Exclude or appropriately mask |
| Full card numbers | Exclude or appropriately mask |
| Customer email | Avoid unless specifically required and protected |
| Trace ID | Useful for correlation |
| Error code | Useful for troubleshooting |
| Transaction identifier | Controlled access and appropriate protection |

Grafana is not a substitute for data sanitization.

Hiding a sensitive field from a dashboard does not remove it from Loki.

---

## 127. Loki label cardinality

Good labels:

```text
service
environment
namespace
cluster
level
```

Poor choices for indexed stream labels:

```text
customer_id
transaction_id
request_id
trace_id
email
```

These values may be unique for every request.

Using them as indexed labels can create excessive numbers of log streams.

Store suitable identifiers as structured metadata or log fields instead, with appropriate security controls.

---

# Part 21: Grafana and Distributed Tracing

## 128. Why do we need tracing?

Suppose a banking transaction passes through five services.

```text
API Gateway
     │
     ▼
Authentication Service
     │
     ▼
Payment Service
     │
     ▼
Account Service
     │
     ▼
Oracle Database
```

The total request duration is three seconds.

Which component caused the delay?

Metrics may indicate high latency.

Logs may provide individual events.

Distributed tracing shows the complete request journey.

---

## 129. Trace and span

A trace represents the overall operation.

A span represents an individual operation within that trace.

```text
Trace: Payment Request - 3000 ms

├── API Gateway          3000 ms
├── Authentication        100 ms
├── Payment Service      2700 ms
│   ├── Account Lookup    150 ms
│   └── Database Query   2400 ms
└── Response Processing    50 ms
```

Spans can be nested and overlap, so their durations should not necessarily be added together.

---

## 130. Grafana Tempo architecture

```text
Application
    │
    │ OpenTelemetry Instrumentation
    ▼
OTel Collector / Grafana Alloy
    │
    ▼
Grafana Tempo
    │
    ▼
Grafana
```

Tempo stores and retrieves distributed traces.

Grafana visualizes them.

---

## 131. TraceQL

TraceQL is used to query traces in Tempo.

Illustrative examples:

```traceql
{ resource.service.name = "payment-service" }
```

Find slow spans:

```traceql
{
  resource.service.name = "payment-service"
  && duration > 500ms
}
```

Find spans marked with error status:

```traceql
{
  resource.service.name = "payment-service"
  && status = error
}
```

---

## 132. Correlating metrics, logs and traces

```text
Grafana Dashboard
      │
      │ High P99 latency
      ▼
Prometheus Metrics
      │
      │ Exemplar / data link
      ▼
Tempo Trace
      │
      │ Trace ID
      ▼
Loki Logs
      │
      ▼
Root Cause
```

This correlation is one of the main advantages of a complete observability platform.

It requires appropriate instrumentation, shared identifiers, and data source correlation configuration.

---

## 133. What are exemplars?

An exemplar associates a metric observation with additional information, commonly a trace ID.

Example:

```text
Request duration: 2.5 seconds
Trace ID: abc123
```

Grafana can use an exemplar to link a metric observation to its associated trace.

This is more scalable than adding every trace ID as a normal Prometheus metric label.

---

# Part 22: Grafana and Kubernetes

## 134. Kubernetes monitoring architecture

```text
Kubernetes Cluster
│
├── Node Exporter
│   └── Node Metrics
│
├── kube-state-metrics
│   └── Kubernetes Object State
│
├── Kubelet / cAdvisor
│   └── Container Resource Metrics
│
├── Application /metrics
│   └── Application Metrics
│
└── Prometheus
    │
    ▼
Grafana
```

---

## 135. Different Kubernetes metric sources

| Component | Responsibility |
|---|---|
| Node Exporter | Linux node metrics |
| kube-state-metrics | Kubernetes object state |
| Kubelet | Node and Pod-related metrics |
| cAdvisor | Container resource usage |
| Metrics Server | Resource metrics for `kubectl top` and autoscaling |
| Application exporter | Application-specific metrics |
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes and investigates metrics |

Metrics Server is not a replacement for Prometheus.

---

## 136. Install a Kubernetes monitoring stack using Helm

For our kubeadm cluster, a common approach is the `kube-prometheus-stack` Helm chart.

Add the repository:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
```

Update:

```bash
helm repo update
```

Inspect available versions:

```bash
helm search repo \
  prometheus-community/kube-prometheus-stack \
  --versions
```

Create namespace:

```bash
kubectl create namespace monitoring
```

Install:

```bash
helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

The chart commonly deploys:

```text
Prometheus Operator
Prometheus
Alertmanager
Grafana
Node Exporter
kube-state-metrics
Monitoring rules
Dashboards
```

For reproducible deployments, select a chart version compatible with the Kubernetes cluster.

---

## 137. Verify installation

```bash
kubectl get pods -n monitoring
```

```bash
kubectl get svc -n monitoring
```

```bash
kubectl get prometheus -n monitoring
```

```bash
kubectl get servicemonitor -n monitoring
```

---

## 138. Access Grafana

Find the Grafana service:

```bash
kubectl get svc -n monitoring
```

For the release name used above, the service is commonly named `monitoring-grafana`.

```bash
kubectl port-forward \
  -n monitoring \
  svc/monitoring-grafana \
  3000:80
```

Retrieve the generated administrator password, if the chart created the corresponding Secret:

```bash
kubectl get secret monitoring-grafana \
  -n monitoring \
  -o jsonpath='{.data.admin-password}' \
  | base64 --decode

echo
```

The actual Secret name and credentials depend on chart configuration.

---

## 139. ServiceMonitor

When using Prometheus Operator, a `ServiceMonitor` describes how Prometheus should discover and scrape services.

Example:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor

metadata:
  name: banking-app
  namespace: monitoring

  labels:
    release: monitoring

spec:
  namespaceSelector:
    matchNames:
      - banking

  selector:
    matchLabels:
      app: banking-app

  endpoints:
    - port: metrics
      path: /metrics
      interval: 15s
```

The Kubernetes Service must have a matching label and named port:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: banking-app
  namespace: banking

  labels:
    app: banking-app

spec:
  selector:
    app: banking-app

  ports:
    - name: metrics
      port: 8000
      targetPort: 8000
```

The `release` label must match the Prometheus instance's ServiceMonitor selector.

---

## 140. Kubernetes monitoring queries

### Running Pods

```promql
sum(
  kube_pod_status_phase{phase="Running"}
)
```

### Pending Pods

```promql
sum by (namespace) (
  kube_pod_status_phase{phase="Pending"}
)
```

### Pod restarts

```promql
sum by (namespace, pod) (
  increase(
    kube_pod_container_status_restarts_total[1h]
  )
)
```

### Unavailable Deployment replicas

```promql
kube_deployment_status_replicas_unavailable
```

### Desired replicas

```promql
kube_deployment_spec_replicas
```

### Node readiness

```promql
kube_node_status_condition{
  condition="Ready",
  status="true"
}
```

### Container CPU usage

```promql
sum by (namespace, pod) (
  rate(
    container_cpu_usage_seconds_total{
      container!="",
      container!="POD"
    }[5m]
  )
)
```

The result represents CPU cores consumed.

### Container memory usage

```promql
sum by (namespace, pod) (
  container_memory_working_set_bytes{
    container!="",
    container!="POD"
  }
)
```

---

## 141. Kubernetes dashboard layout

```text
┌────────────────┬────────────────┬────────────────┐
│ Ready Nodes    │ Running Pods   │ Pending Pods   │
├────────────────┼────────────────┼────────────────┤
│ CPU Usage      │ Memory Usage   │ Pod Restarts   │
├────────────────┴────────────────┴────────────────┤
│ CPU Usage by Namespace                           │
├──────────────────────────────────────────────────┤
│ Memory Usage by Namespace                        │
├──────────────────────────────────────────────────┤
│ Deployment Replica Availability                  │
├──────────────────────────────────────────────────┤
│ Pods in CrashLoopBackOff                         │
└──────────────────────────────────────────────────┘
```

**Training infrastructure consideration:** A complete `kube-prometheus-stack` can be resource-intensive for a small kubeadm cluster using t3.micro or t3.medium instances. Retention, resource requests, enabled components and dashboard scope should be adjusted accordingly.

---

# Part 23: Grafana and AWS

## 142. AWS monitoring architecture

```text
AWS Infrastructure
│
├── EC2
├── RDS
├── EBS
├── ALB
├── Lambda
└── EKS
     │
     ▼
AWS CloudWatch
     │
     │ AWS APIs
     ▼
Grafana
```

Grafana can use CloudWatch as a data source without requiring Prometheus for every AWS-native metric.

---

## 143. CloudWatch vs Node Exporter

| Metric | CloudWatch | Node Exporter |
|---|---|---|
| EC2 CPU utilization | Yes | Yes |
| EC2 memory usage | Requires additional collection | Yes |
| Filesystem usage | Requires additional collection | Yes |
| EBS volume metrics | Yes | Host-level disk metrics |
| EC2 CPU credits | Yes | Not directly |
| ALB request count | Yes | No |
| RDS managed service metrics | Yes | No |
| Linux kernel metrics | Limited by collection setup | Extensive |

For AWS production monitoring, using both CloudWatch and Prometheus can be beneficial.

For t3 instances, CloudWatch CPU credit metrics are particularly useful because these instances use burstable CPU performance.

---

## 144. CloudWatch authentication

Grafana can authenticate to AWS through mechanisms such as:

| Method | Recommendation |
|---|---|
| Access key and secret key | Avoid long-lived credentials where possible |
| EC2 IAM instance role | Recommended for Grafana running on EC2 |
| AssumeRole | Useful for cross-account monitoring |
| EKS workload identity | Recommended for appropriate Kubernetes deployments |
| AWS-managed workspace roles | Useful with Amazon Managed Grafana |

A Grafana EC2 instance role can be given narrowly scoped CloudWatch read permissions.

The IAM users restricted to EC2 operations in our training may require additional permissions to configure or access CloudWatch data sources.

---

# Part 24: Grafana Security and User Management

## 145. Authentication vs authorization

Authentication answers:

```text
Who are you?
```

Authorization answers:

```text
What are you allowed to do?
```

A user may successfully log in to Grafana but still not be authorized to view a particular dashboard.

---

## 146. Grafana roles

Common organization-level roles:

| Role | Typical permissions |
|---|---|
| Viewer | View dashboards and query permitted data |
| Editor | Create and modify dashboards |
| Admin | Manage organization configuration |
| Server administrator | Manage the Grafana instance |

Granular RBAC and data source permission capabilities vary between Grafana OSS, Enterprise and Cloud offerings.

---

## 147. Organizations, teams and folders

```text
Grafana Instance
│
├── Banking Organization
│   │
│   ├── Infrastructure Team
│   ├── Application Team
│   ├── Database Team
│   └── Security Team
│
└── Dashboard Folders
    ├── Infrastructure
    ├── Applications
    ├── Database
    └── Security
```

Folders organize dashboards and allow folder-level permissions.

Teams simplify assigning access to groups of users.

Organizations provide separate logical Grafana environments.

---

## 148. Example banking access model

| Team | Dashboard access |
|---|---|
| Infrastructure | EC2, Linux, Kubernetes |
| Application | Application metrics and authorized logs |
| Database | Oracle performance and database metrics |
| Security | Security events and authorized audit information |
| Management | Aggregated business and reliability indicators |
| SRE | Operational monitoring across relevant systems |

An important limitation is that dashboard permissions alone do not necessarily prevent users from querying the underlying data source through Explore or APIs.

For sensitive banking data, enforce access at the data source and tenant level, and use suitable Grafana data source permissions where supported.

---

## 149. Authentication methods

Grafana supports various authentication integrations, depending on deployment and edition.

| Method | Scenario |
|---|---|
| Local username/password | Small standalone environment |
| LDAP | Enterprise directory |
| Generic OAuth | External identity providers |
| GitHub OAuth | Engineering environments |
| Microsoft Entra ID | Microsoft-based organizations |
| SAML | Enterprise SSO, subject to edition |
| Auth proxy | Authentication through a trusted proxy |

For production, centralized identity management and MFA through an identity provider are preferable to independently managing many local Grafana accounts.

---

## 150. Service accounts

Service accounts provide machine-to-machine access.

Example use cases:

```text
Terraform manages Grafana dashboards
GitHub Actions deploys alert rules
Automation updates data source configuration
Backup system exports dashboards
```

Service account tokens should have minimal required permissions, controlled lifetimes and appropriate secret storage.

---

## 151. Secure Grafana configuration

Illustrative environment variables:

```yaml
environment:
  GF_USERS_ALLOW_SIGN_UP: "false"
  GF_AUTH_ANONYMOUS_ENABLED: "false"
  GF_SECURITY_COOKIE_SECURE: "true"
  GF_SECURITY_COOKIE_SAMESITE: "lax"
  GF_SERVER_ROOT_URL: "https://grafana.example.com"
```

`GF_SECURITY_COOKIE_SECURE=true` assumes Grafana is accessed through HTTPS. Do not blindly apply it to an HTTP-only localhost lab.

---

## 152. Production network architecture

```text
Authorized Users
        │
        │ HTTPS 443
        ▼
Reverse Proxy / Load Balancer
        │
        ▼
Grafana :3000
        │
        ├── Prometheus :9090
        ├── Loki :3100
        ├── Tempo :3200
        └── PostgreSQL :5432
```

Only the approved entry point should be accessible to users.

Prometheus, Loki, Tempo and Grafana's internal database should normally remain on private networks.

---

# Part 25: Grafana Provisioning

## 153. What is provisioning?

Provisioning allows Grafana configuration to be defined in files rather than manually configured through the UI.

Without provisioning:

```text
Install Grafana
Manually add Prometheus
Manually create dashboards
Manually configure settings
```

With provisioning:

```text
Configuration in Git
        │
        ▼
Deploy Grafana
        │
        ▼
Configuration loaded automatically
```

This supports reproducibility and Infrastructure as Code practices.

---

## 154. Provision a Prometheus data source

Create directories:

```bash
mkdir -p provisioning/datasources
mkdir -p provisioning/dashboards
mkdir -p dashboards
```

Create:

```bash
nano provisioning/datasources/prometheus.yaml
```

Add:

```yaml
apiVersion: 1

datasources:

  - name: Prometheus
    uid: prometheus-main

    type: prometheus
    access: proxy

    url: http://prometheus:9090

    isDefault: true
    editable: false

    jsonData:
      timeInterval: 15s
```

Mount it into Grafana:

```yaml
volumes:
  - grafana-data:/var/lib/grafana
  - ./provisioning:/etc/grafana/provisioning:ro
```

Grafana automatically loads the configured data source during startup.

---

## 155. Dashboard provisioning

Create:

```bash
nano provisioning/dashboards/default.yaml
```

Add:

```yaml
apiVersion: 1

providers:

  - name: infrastructure
    orgId: 1

    folder: Infrastructure

    type: file

    disableDeletion: true
    allowUiUpdates: false

    updateIntervalSeconds: 30

    options:
      path: /var/lib/grafana/dashboards
```

Add the dashboard mount:

```yaml
volumes:
  - grafana-data:/var/lib/grafana

  - ./provisioning:/etc/grafana/provisioning:ro

  - ./dashboards:/var/lib/grafana/dashboards:ro
```

Store exported dashboard JSON files in:

```text
dashboards/
```

Grafana loads them automatically.

---

## 156. Complete provisioning directory structure

```text
grafana-lab/
│
├── compose.yaml
├── prometheus.yml
│
├── provisioning/
│   │
│   ├── datasources/
│   │   └── prometheus.yaml
│   │
│   └── dashboards/
│       └── default.yaml
│
└── dashboards/
    ├── linux-infrastructure.json
    ├── banking-application.json
    └── kubernetes-cluster.json
```

This entire directory can be version-controlled in Git, excluding credentials and other sensitive configuration.

---

## 157. Dashboard JSON

Grafana dashboards can be represented as JSON.

A simplified conceptual structure:

```json
{
  "title": "Banking Application",
  "uid": "banking-app",
  "tags": ["banking", "production"],
  "panels": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-1h",
    "to": "now"
  }
}
```

Dashboard JSON can contain panel definitions, queries, variables, visualization settings and data source references.

Exporting dashboards from Grafana is generally easier than writing the entire JSON manually.

---

# Part 26: Grafana API and Automation

## 158. Grafana HTTP API

Grafana exposes APIs for programmatic administration.

Example health check:

```bash
curl http://localhost:3000/api/health
```

Example response:

```json
{
  "database": "ok",
  "version": "..."
}
```

---

## 159. Authenticate using a service account token

Read the token without displaying it:

```bash
read -rsp "Grafana token: " GRAFANA_TOKEN
echo
```

Query dashboards:

```bash
curl -fsS \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  "http://localhost:3000/api/search?type=dash-db"
```

Clear the variable when finished:

```bash
unset GRAFANA_TOKEN
```

The exact APIs available depend on Grafana version and edition. Grafana also has newer resource-oriented APIs for supported resources.

---

## 160. Export dashboards using API

With an authorized token:

```bash
curl -fsS \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  http://localhost:3000/api/dashboards/uid/banking-app \
  > banking-dashboard-response.json
```

The response contains dashboard data and metadata.

For file provisioning, extract the dashboard object:

```bash
jq '.dashboard' \
  banking-dashboard-response.json \
  > banking-application.json
```

Review the exported configuration for sensitive information before committing it to Git.

---

# Part 27: Grafana with Terraform

## 161. Why manage Grafana using Terraform?

Terraform can manage Grafana resources through the Grafana provider.

```text
Terraform Configuration
        │
        ▼
Grafana Provider
        │
        ▼
Grafana HTTP API
        │
        ├── Folders
        ├── Dashboards
        ├── Data Sources
        └── Alerting Resources
```

This is useful when managing many environments.

---

## 162. Example Terraform configuration

```hcl
terraform {
  required_providers {
    grafana = {
      source = "grafana/grafana"
    }
  }
}

provider "grafana" {}

resource "grafana_folder" "banking" {
  title = "Banking Applications"
}

resource "grafana_dashboard" "banking" {
  folder = grafana_folder.banking.uid

  config_json = file(
    "${path.module}/dashboards/banking-application.json"
  )
}
```

Configure authentication through environment variables:

```bash
export GRAFANA_URL="http://localhost:3000"

read -rsp "Grafana token: " GRAFANA_AUTH
echo

export GRAFANA_AUTH
```

Initialize:

```bash
terraform init
```

Preview:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

For production, add a tested provider version constraint and commit the Terraform dependency lock file.

Avoid managing the same dashboard simultaneously through Terraform and file provisioning.

---

# Part 28: Grafana with GitHub Actions and GitOps

## 163. Dashboard delivery workflow

```text
Developer / SRE
       │
       ▼
Update Dashboard JSON
       │
       ▼
GitHub Pull Request
       │
       ▼
GitHub Actions
       │
       ├── Validate JSON
       ├── Validate configuration
       └── Review changes
       │
       ▼
Approved Merge
       │
       ▼
Terraform / Provisioning / GitOps
       │
       ▼
Grafana
```

This allows dashboard and alerting changes to be reviewed like application code.

---

## 164. Example GitHub Actions validation workflow

Create:

```text
.github/workflows/validate-dashboards.yaml
```

```yaml
name: Validate Grafana Dashboards

on:
  pull_request:
    paths:
      - "dashboards/**"
      - ".github/workflows/validate-dashboards.yaml"

permissions:
  contents: read

jobs:

  validate:
    runs-on: ubuntu-latest

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Validate dashboard JSON
        shell: bash

        run: |
          set -euo pipefail

          find dashboards \
            -type f \
            -name '*.json' \
            -print0 |
          while IFS= read -r -d '' file; do

            echo "Validating $file"

            jq -e '
              type == "object" and
              (.title | type == "string") and
              (.panels | type == "array")
            ' "$file" > /dev/null

          done
```

This validates JSON syntax and a few expected fields.

It does not validate every Grafana dashboard schema rule or guarantee that PromQL queries return data.

For production, use a verified supported action release and preferably pin external actions to reviewed commit SHAs.

---

# Part 29: Annotations and Deployment Correlation

## 165. What are annotations?

Annotations mark important events on dashboard graphs.

Examples:

```text
Application deployment
Database maintenance
Configuration change
Infrastructure upgrade
Incident start
Incident resolution
```

Consider this timeline:

```text
10:00 → Application healthy
10:15 → Version 2.0 deployed
10:17 → P99 latency increases
10:20 → Error rate increases
10:25 → Rollback performed
10:27 → Application recovers
```

Deployment annotations make these relationships easier to identify.

---

## 166. Create a deployment annotation using API

```bash
curl -fsS \
  -X POST \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "tags": ["deployment", "banking", "production"],
    "text": "Banking application version 2.0 deployed"
  }' \
  http://localhost:3000/api/annotations
```

A GitHub Actions deployment workflow can create such annotations automatically after a successful deployment.

---

## 167. Why annotations are useful for SRE

Suppose CPU utilization increased from 40% to 90%.

Without annotations, we may not know why.

With annotations:

```text
14:00 — Deployment v2.5
14:02 — CPU starts increasing
14:05 — Latency increases
```

This does not prove the deployment caused the issue, but it provides an important investigation lead.

---

# Part 30: Grafana High Availability

## 168. Single-instance Grafana

```text
Users
  │
  ▼
Grafana
  │
  ▼
SQLite
```

Suitable for training, development and smaller environments.

Potential problems:

```text
Grafana failure → Dashboard unavailable
Local disk failure → Configuration loss
Single server → Limited availability
```

---

## 169. Highly available Grafana

```text
                     Users
                       │
                       ▼
                 Load Balancer
                       │
            ┌──────────┴──────────┐
            ▼                     ▼
        Grafana 1             Grafana 2
            │                     │
            └──────────┬──────────┘
                       ▼
              Shared PostgreSQL
```

Both Grafana instances use the same configuration database.

Plugins, encryption settings, provisioning files and application configuration must also be consistent.

Grafana Alerting requires additional high-availability configuration to coordinate notification delivery and minimize duplicate notifications.

---

## 170. Grafana HA vs Prometheus HA

Making Grafana highly available does not automatically make Prometheus highly available.

```text
Grafana 1 ─┐
           ├── Single Prometheus
Grafana 2 ─┘
```

If Prometheus fails, both Grafana instances lose access to that metric data.

Each layer must be designed for reliability.

---

## 171. Long-term metrics storage

A standalone Prometheus server may not be ideal for very large environments or long retention periods.

Alternatives and extensions include:

| Technology | Purpose |
|---|---|
| Thanos | Global querying and long-term Prometheus storage |
| Grafana Mimir | Horizontally scalable Prometheus-compatible metrics backend |
| VictoriaMetrics | Scalable time-series monitoring |
| Amazon Managed Service for Prometheus | AWS-managed Prometheus-compatible backend |

Example:

```text
Prometheus Cluster A ─┐
Prometheus Cluster B ─┼──► Mimir / Thanos ──► Grafana
Prometheus Cluster C ─┘
```

---

# Part 31: Backup and Disaster Recovery

## 172. What needs to be backed up?

| Component | Backup requirement |
|---|---|
| Grafana database | Users, dashboards and configuration |
| `grafana.ini` | Server settings |
| Provisioning files | Data source and dashboard definitions |
| Dashboard JSON | Version-controlled dashboard configuration |
| Plugins | Required plugin versions |
| Alert rules | Alert definitions |
| Notification configuration | Contact points and routing |
| Encryption configuration | Required to recover protected settings |
| Prometheus data | Separate metrics backup or long-term storage |
| Loki data | Separate log storage backup strategy |
| Tempo data | Separate trace storage strategy |

Exporting dashboards alone is not a complete Grafana backup.

---

## 173. Back up a standalone Grafana Docker volume

For the earlier standalone installation using `grafana-data`, stop Grafana to obtain a consistent filesystem-level backup of SQLite.

```bash
docker stop grafana
```

Create a backup directory:

```bash
mkdir -p backups
```

Back up the volume:

```bash
docker run --rm \
  -v grafana-data:/data:ro \
  -v "$PWD/backups:/backup" \
  alpine \
  tar -czf /backup/grafana-data.tar.gz \
  -C /data .
```

Restart Grafana:

```bash
docker start grafana
```

Docker Compose normally prefixes volume names with the project name. Inspect the actual volume before applying this procedure to a Compose deployment.

For PostgreSQL-backed Grafana, use an appropriate PostgreSQL backup and recovery strategy.

---

# Part 32: Monitoring Grafana Itself

## 174. Who monitors the monitoring system?

The monitoring platform can also fail.

```text
Application → Prometheus → Grafana
                              │
                              ▼
                     Monitoring failure?
```

Grafana exposes internal metrics that can be scraped by Prometheus.

Add a scrape job:

```yaml
- job_name: grafana
  static_configs:
    - targets:
        - grafana:3000
```

Restart or reload Prometheus using the configured mechanism.

Query:

```promql
up{job="grafana"}
```

Grafana's internal metric names vary by release and enabled features.

Monitor areas such as:

| Area | What to monitor |
|---|---|
| Availability | Grafana health and scrape status |
| HTTP requests | Request rates and failures |
| Performance | Request latency |
| Alerting | Rule evaluation errors and duration |
| Database | Configuration database connectivity |
| Resources | CPU, memory and disk usage |
| Data sources | Query failures and response times |

An independent external availability check is useful because a failed Grafana instance cannot reliably notify you through its own alerting engine.

---

# Part 33: Grafana Performance Optimization

## 175. Common causes of slow dashboards

| Cause | Example |
|---|---|
| Too many panels | 100 panels on one dashboard |
| Large time range | Querying several months of raw metrics |
| High cardinality | Request IDs used as metric labels |
| Frequent refresh | Refreshing every second |
| Expensive PromQL | Repeated large aggregations |
| Too many repeated panels | One panel per thousands of Pods |
| Slow data source | Overloaded Prometheus |
| Excessive transformations | Large datasets processed after querying |
| Insufficient resources | Grafana or backend memory pressure |

---

## 176. Recording rules

Suppose many dashboards repeatedly calculate:

```promql
sum by (service) (
  rate(bank_http_requests_total[5m])
)
```

Instead of calculating it independently for every dashboard query, Prometheus can precompute it.

Recording rule:

```yaml
groups:

  - name: banking-recording-rules

    rules:

      - record: service:bank_http_requests:rate5m

        expr: |
          sum by (service) (
            rate(bank_http_requests_total[5m])
          )
```

Grafana can then query:

```promql
service:bank_http_requests:rate5m
```

Benefits include faster dashboards, reduced repeated query computation and standardized calculations.

Recording rules also create additional time series, so they should be designed deliberately.

---

## 177. Performance best practices

| Practice | Benefit |
|---|---|
| Use appropriate refresh intervals | Reduces query load |
| Filter by cluster and namespace | Reduces selected series |
| Use recording rules | Avoids repeated expensive calculations |
| Limit dashboard panel count | Reduces simultaneous requests |
| Use appropriate query resolution | Reduces returned data points |
| Avoid high-cardinality labels | Reduces storage and query overhead |
| Use suitable retention | Controls storage |
| Monitor query performance | Identifies bottlenecks |

---

# Part 34: Grafana Troubleshooting

## 178. Grafana container is not running

```bash
docker ps -a
```

```bash
docker logs grafana
```

For Compose:

```bash
docker compose ps
```

```bash
docker compose logs grafana
```

Possible causes:

```text
Port conflict
Invalid configuration
Volume permission problem
Insufficient memory
Database connectivity failure
```

---

## 179. Grafana port is not accessible

Check listening sockets:

```bash
sudo ss -lntp | grep ':3000'
```

Check Docker port mapping:

```bash
docker compose ps
```

Check local connectivity:

```bash
curl -I http://localhost:3000
```

Check:

```text
EC2 security group
Network ACL
Linux firewall
Docker port mapping
SSH tunnel
Reverse proxy
```

Remember that a port published only on `127.0.0.1` cannot be accessed directly through the EC2 public IP.

---

## 180. Grafana cannot connect to Prometheus

Incorrect configuration:

```text
http://localhost:9090
```

Correct for our Compose network:

```text
http://prometheus:9090
```

Check Docker networks:

```bash
docker network ls
```

Inspect the Compose network:

```bash
docker network inspect grafana-lab_monitoring
```

Test Prometheus from the same Docker network:

```bash
docker run --rm \
  --network grafana-lab_monitoring \
  curlimages/curl \
  -fsS http://prometheus:9090/-/ready
```

The network name may differ if the Compose project name was customized.

---

## 181. Dashboard shows No Data

Investigate in this order:

```text
1. Is the data source reachable?
2. Is the Prometheus target UP?
3. Does the metric exist?
4. Are the label filters correct?
5. Is the selected time range correct?
6. Is the dashboard variable correct?
7. Is the query valid?
8. Is the expected exporter installed?
```

Start with:

```promql
up
```

Then query the metric without unnecessary filters:

```promql
node_memory_MemAvailable_bytes
```

Add filters gradually.

---

## 182. Imported dashboard has missing panels

Possible causes:

```text
Wrong exporter version
Missing exporter
Different metric names
Different job labels
Missing recording rules
Incorrect dashboard variables
Different Kubernetes configuration
```

For example, an imported dashboard may expect:

```promql
up{job="node-exporter"}
```

But our Prometheus configuration uses:

```promql
up{job="node"}
```

The underlying metrics exist, but the label filter prevents the query from returning results.

---

## 183. Query Inspector

Grafana provides query inspection functionality.

It can help examine:

```text
Actual request
Query parameters
Data source response
Returned data
Query execution duration
Errors
```

This is useful when a query works in Prometheus but not in a Grafana panel.

---

## 184. Incorrect administrator password

For a standalone Docker container, current Grafana releases provide an administrator CLI.

A typical reset command is:

```bash
docker exec -it grafana \
  grafana cli \
  --homepath /usr/share/grafana \
  admin reset-admin-password 'NEW_TEMPORARY_PASSWORD'
```

For Compose:

```bash
docker compose exec grafana \
  grafana cli \
  --homepath /usr/share/grafana \
  admin reset-admin-password 'NEW_TEMPORARY_PASSWORD'
```

Check CLI help and configuration paths for the installed release, especially when using an external database.

Avoid leaving real passwords in shell history or command logs.

---

## 185. Grafana dashboards disappear after container recreation

Possible reason:

```text
No persistent volume
```

Or:

```text
A different Compose project name created a different volume.
```

Check:

```bash
docker volume ls
```

Inspect the container mounts:

```bash
docker inspect grafana \
  --format '{{json .Mounts}}'
```

For Compose:

```bash
docker compose config
```

---

## 186. Alerts are firing but notifications are not received

Check:

```text
Alert rule state
Notification policy matchers
Contact point configuration
SMTP or webhook connectivity
Silences
Mute timings
Grouping delays
Notification errors
```

Use the contact point's test functionality before relying on it for production notifications.

---

## 187. Grafana displays different values from Prometheus

Possible reasons include:

| Cause | Explanation |
|---|---|
| Different evaluation timestamp | Queries evaluated at different times |
| Different query step | Historical resolution differs |
| Different rate interval | Different sample windows |
| Dashboard transformation | Results modified before display |
| Unit conversion | Seconds displayed as milliseconds |
| Reduce calculation | Last value vs mean |
| Different data source | Query executed against another backend |

Compare the exact PromQL expression, evaluation time and raw response.

---

# Part 35: Production Banking Incident Example

## 188. Scenario

Customers report that payments are taking longer than usual.

Grafana shows:

| Metric | Normal | Current |
|---|---:|---:|
| Requests/sec | 500 | 520 |
| Error rate | 0.1% | 8% |
| P99 latency | 200 ms | 3.5 sec |
| CPU utilization | 40% | 45% |
| Memory utilization | 60% | 62% |
| DB connections | 30 | 100 |
| DB connection limit | 100 | 100 |

CPU and memory are normal.

Traffic has not increased significantly.

Database connections have reached their maximum.

---

## 189. Investigation process

```text
High Error Rate Alert
        │
        ▼
Grafana Application Dashboard
        │
        ▼
High P99 Latency
        │
        ▼
Database Connection Pool Saturation
        │
        ▼
Loki Application Logs
        │
        ▼
DB_CONNECTION_TIMEOUT
        │
        ▼
Tempo Distributed Trace
        │
        ▼
Slow Database Operation
        │
        ▼
Oracle Database Investigation
```

At the database level, authorized engineers may investigate active sessions, blocking sessions, query performance and connection pool behavior.

---

## 190. Deployment correlation

Suppose Grafana annotations show:

```text
09:30 — Payment Service v2.4 deployed
09:32 — DB connections begin increasing
09:35 — P99 latency increases
09:38 — Error rate exceeds threshold
```

A possible cause is a connection leak introduced by the deployment.

The team can investigate the code change and, if appropriate, perform a controlled rollback.

After remediation:

```text
DB connections return to normal
P99 latency decreases
Error rate decreases
SLO burn rate decreases
```

Grafana helps identify and verify the incident lifecycle, but the root cause must still be confirmed through investigation.

---

# Part 36: Grafana Ecosystem

## 191. Complete observability ecosystem

```text
                  Applications
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       Metrics        Logs        Traces
          │            │            │
          └────────────┼────────────┘
                       ▼
             Grafana Alloy / OTel
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      Prometheus      Loki         Tempo
       / Mimir
          │            │            │
          └────────────┼────────────┘
                       ▼
                    Grafana
                       │
                       ▼
                SRE / DevOps Teams
```

Prometheus can also scrape application and exporter endpoints directly without Alloy.

---

## 192. Important technologies

| Technology | Responsibility |
|---|---|
| Grafana | Visualization and investigation |
| Prometheus | Metrics collection and local storage |
| Grafana Mimir | Scalable metrics storage |
| Grafana Loki | Log aggregation |
| Grafana Tempo | Distributed trace storage |
| Grafana Alloy | Telemetry collection and processing |
| Grafana Pyroscope | Continuous profiling |
| Alertmanager | Alert grouping and routing |
| OpenTelemetry | Vendor-neutral telemetry standards and instrumentation |
| Grafana k6 | Performance and load testing |
| Node Exporter | Linux infrastructure metrics |
| kube-state-metrics | Kubernetes object-state metrics |
| Blackbox Exporter | External endpoint probing |

---

# Part 37: Grafana Alternatives

## 193. Comparison with other monitoring platforms

| Platform | Strength | Suitable scenario |
|---|---|---|
| Grafana | Flexible visualization and multiple data sources | Open-source and cloud-native monitoring |
| Kibana | Elasticsearch log investigation | Search and log-centric environments |
| OpenSearch Dashboards | OpenSearch visualization | Open-source log analytics |
| Datadog | Integrated managed observability | Organizations wanting a SaaS platform |
| Dynatrace | Automated application discovery and analysis | Large enterprise environments |
| New Relic | Application performance monitoring | Application-centric observability |
| Splunk | Enterprise log and security analytics | Large-scale operational and security analysis |
| Zabbix | Infrastructure and network monitoring | Traditional IT infrastructure |
| AWS CloudWatch Dashboards | AWS-native monitoring | Primarily AWS environments |
| Azure Monitor Workbooks | Azure-native analysis | Primarily Azure environments |

---

## 194. Grafana OSS vs Grafana Cloud vs Amazon Managed Grafana

| Feature | Grafana OSS | Grafana Cloud | Amazon Managed Grafana |
|---|---|---|---|
| Hosting | Self-managed | Managed by Grafana Labs | Managed by AWS |
| Infrastructure management | Your responsibility | Managed service | Managed workspace |
| Metrics storage | Separate backend | Managed options available | Connects to supported backends |
| Logs storage | Separate backend | Managed options available | Connects to supported backends |
| Upgrades | Your responsibility | Managed | AWS-managed lifecycle |
| Customization | High | Plan-dependent | Service-dependent |
| Operational effort | Higher | Lower | Lower |
| Best use | Training and self-hosted environments | Managed observability | AWS enterprise environments |

For our SRE and DevOps training, self-hosted Grafana provides the greatest opportunity to understand the underlying architecture.

---

# Part 38: Recommended Hands-on Learning Sequence

## 195. Beginner labs

| Lab | Activity |
|---|---|
| 1 | Run Grafana using Docker |
| 2 | Understand persistent volumes |
| 3 | Deploy Prometheus and Node Exporter |
| 4 | Connect Grafana to Prometheus |
| 5 | Execute queries using Explore |
| 6 | Create a Stat panel |
| 7 | Create a CPU time-series panel |
| 8 | Create a memory gauge |
| 9 | Create a disk utilization panel |
| 10 | Import Node Exporter Full dashboard |

## 196. Intermediate labs

| Lab | Activity |
|---|---|
| 11 | Configure dashboard variables |
| 12 | Configure multi-value variables |
| 13 | Create repeating panels |
| 14 | Configure thresholds and value mappings |
| 15 | Apply transformations |
| 16 | Monitor application request rate |
| 17 | Monitor application error rate |
| 18 | Create P50, P95 and P99 panels |
| 19 | Configure CPU alert |
| 20 | Configure server-down alert |
| 21 | Configure notification contact point |
| 22 | Configure notification policies |

## 197. Advanced labs

| Lab | Activity |
|---|---|
| 23 | Integrate Loki |
| 24 | Investigate logs using LogQL |
| 25 | Integrate distributed tracing |
| 26 | Correlate metrics, logs and traces |
| 27 | Install Kubernetes monitoring stack |
| 28 | Monitor Kubernetes Deployments |
| 29 | Monitor Pod restarts |
| 30 | Configure SLI and SLO dashboards |
| 31 | Calculate error budget consumption |
| 32 | Configure predictive disk alerts |
| 33 | Provision data sources using YAML |
| 34 | Provision dashboards using JSON |
| 35 | Manage Grafana using Terraform |
| 36 | Validate dashboards using GitHub Actions |
| 37 | Create deployment annotations |
| 38 | Configure user and team permissions |
| 39 | Back up Grafana |
| 40 | Perform an end-to-end banking incident investigation |

---

# Part 39: Grafana Cheat Sheet

## 198. Docker commands

| Command | Purpose |
|---|---|
| `docker compose up -d` | Start monitoring stack |
| `docker compose ps` | Check running services |
| `docker compose logs grafana` | View Grafana logs |
| `docker compose logs prometheus` | View Prometheus logs |
| `docker compose restart grafana` | Restart Grafana |
| `docker compose config` | Inspect resolved Compose configuration |
| `docker compose down` | Stop and remove Compose containers |
| `docker volume ls` | List persistent volumes |
| `docker stats` | Monitor container resource usage |

Avoid `docker compose down -v` unless you intentionally want to remove the stack's persistent volumes.

---

## 199. Important PromQL queries for Grafana

| Purpose | Query |
|---|---|
| Target status | `up` |
| Available memory | `node_memory_MemAvailable_bytes` |
| Total memory | `node_memory_MemTotal_bytes` |
| System uptime | `time() - node_boot_time_seconds` |
| System load | `node_load1` |
| Request rate | `sum(rate(http_requests_total[5m]))` |
| Counter increase | `increase(http_requests_total[1h])` |
| Maximum value | `max_over_time(metric[1h])` |
| Average value | `avg_over_time(metric[1h])` |
| Missing metric | `absent(metric)` |
| Predict future value | `predict_linear(metric[6h], 86400)` |

---

## 200. Grafana concepts cheat sheet

| Concept | Meaning |
|---|---|
| Data source | External data system |
| Dashboard | Collection of visualizations |
| Panel | Individual visualization |
| Query | Request for data |
| Variable | Dynamic dashboard input |
| Transformation | Processing returned data |
| Expression | Server-side calculation |
| Threshold | Visual or evaluated numeric boundary |
| Annotation | Event marker |
| Alert rule | Monitoring condition |
| Contact point | Notification destination |
| Notification policy | Alert routing |
| Silence | Temporary notification suppression |
| Provisioning | Configuration through files |
| Service account | Programmatic identity |
| Explore | Interactive investigation interface |

---

# Part 40: Complete DevOps and SRE Architecture

## 201. Combining all the technologies from our training

```text
Developer
    │
    ▼
Git / GitHub
    │
    ▼
GitHub Actions
    │
    ├── Test Application
    ├── Build Docker Image
    ├── Scan Image
    └── Push Image to Registry
    │
    ▼
Terraform
    │
    └── Provision AWS Infrastructure
    │
    ▼
Ansible
    │
    └── Configure Linux Servers
    │
    ▼
Kubernetes
    │
    ├── Deploy Application
    ├── Manage Replicas
    ├── Expose Services
    └── Perform Rolling Updates
    │
    ▼
Banking Application
    │
    ├── Oracle Database
    │
    ├── Metrics ─────────► Prometheus
    │
    ├── Logs ────────────► Alloy ──► Loki
    │
    └── Traces ──────────► OTel ───► Tempo
                              │
                              ▼
                           Grafana
                              │
                              ▼
                       Grafana Alerting
                              │
                              ▼
                          SRE Team
```

| Technology | Responsibility |
|---|---|
| Linux | Operating system |
| Shell scripting | System automation |
| Oracle SQL | Application data management |
| Git | Version control |
| GitHub Actions | CI/CD automation |
| Docker | Application packaging |
| Kubernetes | Container orchestration |
| Terraform | Infrastructure provisioning |
| Ansible | System configuration |
| Prometheus | Metrics collection and querying |
| Grafana | Visualization and investigation |
| Loki | Log management |
| Tempo | Distributed tracing |
| Alloy | Telemetry collection |
| Alertmanager | Alert notification management |
| SRE practices | Reliability management |

---

# Official Learning Resources

| Resource | Documentation |
|---|---|
| Grafana | [Official Grafana Documentation](https://grafana.com/docs/grafana/latest/?utm_source=chatgpt.com) |
| Grafana dashboards | [Dashboard Documentation](https://grafana.com/docs/grafana/latest/dashboards/?utm_source=chatgpt.com) |
| Grafana Alerting | [Alerting Documentation](https://grafana.com/docs/grafana/latest/alerting/?utm_source=chatgpt.com) |
| Prometheus | [Prometheus Documentation](https://prometheus.io/docs/?utm_source=chatgpt.com) |
| Loki | [Loki Documentation](https://grafana.com/docs/loki/latest/?utm_source=chatgpt.com) |
| Tempo | [Tempo Documentation](https://grafana.com/docs/tempo/latest/?utm_source=chatgpt.com) |
| Alloy | [Alloy Documentation](https://grafana.com/docs/alloy/latest/?utm_source=chatgpt.com) |
| Mimir | [Mimir Documentation](https://grafana.com/docs/mimir/latest/?utm_source=chatgpt.com) |
| OpenTelemetry | [OpenTelemetry Documentation](https://opentelemetry.io/docs/?utm_source=chatgpt.com) |
| Terraform Grafana provider | [Grafana Provider Documentation](https://registry.terraform.io/providers/grafana/grafana/latest/docs?utm_source=chatgpt.com) |
| Kubernetes monitoring | [Prometheus Community Helm Charts](https://github.com/prometheus-community/helm-charts?utm_source=chatgpt.com) |
| SRE | [Google SRE Books](https://sre.google/books/?utm_source=chatgpt.com) |

---

## Final mental model

The easiest way to remember the responsibilities of the observability components is:

| Question | Technology |
|---|---|
| What is happening? | Prometheus metrics |
| When did it happen? | Grafana dashboards |
| What events occurred? | Loki logs |
| Which service caused the delay? | Tempo traces |
| Which code is consuming resources? | Continuous profiling |
| How do we collect telemetry? | Alloy / OpenTelemetry |
| When should an engineer be notified? | Grafana Alerting / Prometheus rules |
| Who should receive the notification? | Notification policies / Alertmanager |
| Are we meeting reliability objectives? | SLI, SLO and error-budget dashboards |

**Grafana is not simply a graphing tool. It is the investigation and visualization layer through which DevOps and SRE engineers can understand system behavior, correlate telemetry, manage incidents and measure service reliability.**

**Lab assumptions and limitations:** I have used Docker Compose as the primary installation method, Prometheus as the main data source, and the banking application as the continuing production example. The commands have not been executed against your infrastructure, and exact current image versions, Helm chart versions, dashboard revisions and UI navigation have not been live-verified. The `latest` image tags are intended for introductory labs; use verified, pinned versions for participant workbooks and production deployments.
