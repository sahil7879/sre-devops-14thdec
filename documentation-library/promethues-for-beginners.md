# Prometheus and PromQL
## Complete Beginner-to-Advanced Guide for DevOps and SRE Engineers

Prometheus is not simply a tool for checking CPU and memory utilization. It is a monitoring system that allows engineers to understand infrastructure health, application performance, service reliability and customer-facing problems using numerical measurements.

PromQL is the query language used to extract meaningful information from those measurements.

We will start from the fundamentals, understand how Prometheus works internally, learn PromQL in detail, instrument a banking application and finally simulate production incidents.

Grafana will be covered separately. All the queries and monitoring exercises in this guide can be performed directly using the Prometheus web interface.

## Learning progression

```text
Monitoring Fundamentals
         |
Metrics, Logs and Traces
         |
Time-Series Data
         |
Prometheus Architecture
         |
Pull-Based Monitoring
         |
Exporters and Instrumentation
         |
Prometheus Configuration
         |
Metric Types
         |
PromQL Fundamentals
         |
Advanced PromQL
         |
Recording Rules
         |
Alerting Rules
         |
Alertmanager
         |
Docker Monitoring
         |
Kubernetes Monitoring
         |
Application and Database Monitoring
         |
SLI, SLO and Error Budgets
         |
End-to-End Incident Troubleshooting
```

---

# Part 1 — Monitoring and Observability Fundamentals

## 1. Why Do We Need Monitoring?

Consider a banking application running on AWS.

```text
Customer
    |
Load Balancer
    |
Frontend
    |
Payment Microservice
    |
Oracle Database
```

At 10:00 AM, the application is working normally.

At 10:15 AM, customers start experiencing slow payments.

At 10:30 AM, some transactions start failing.

At 10:45 AM, the support team receives customer complaints.

Without monitoring, the engineering team may not know about the incident until customers report it.

With monitoring, the team could potentially detect the following:

| Time | Observation |
|---|---|
| 10:05 AM | Database connections increasing |
| 10:10 AM | Database connection pool nearing capacity |
| 10:15 AM | Payment API latency increasing |
| 10:20 AM | HTTP 5xx errors increasing |
| 10:21 AM | Automated alert generated |
| 10:25 AM | Engineering team investigates the issue |

Monitoring allows engineers to detect abnormal behavior, measure customer impact and investigate incidents using evidence.

---

## 2. Monitoring vs Observability

These terms are related but not identical.

### Monitoring

Monitoring involves collecting and evaluating information about known system behaviors.

Examples:

- CPU utilization is above 80%.
- Available memory is below 500 MB.
- An application is returning HTTP 500 errors.
- Database connections are approaching their limit.
- A Kubernetes Pod is repeatedly restarting.

Monitoring answers:

> Is something wrong?

### Observability

Observability is the ability to understand a system's internal behavior using the signals it produces.

Observability helps answer:

> What is happening, where is it happening, and why?

For example:

```text
Payment API latency increased
          |
Database query latency increased
          |
Database connection pool exhausted
          |
A recent deployment introduced a connection leak
```

Monitoring detects the symptom. Observability helps investigate the underlying cause.

---

## 3. The Three Pillars of Observability

| Signal | Description | Example | Tools |
|---|---|---|---|
| Metrics | Numerical measurements over time | CPU usage, request count | Prometheus |
| Logs | Records of individual events | Database connection failed | Loki, Elasticsearch |
| Traces | Request journey across components | Frontend → Payment → Database | Tempo, Jaeger |

### Metrics example

```text
payment_requests_total = 15000

payment_failed_requests_total = 250

payment_active_connections = 85
```

### Logs example

```json
{
  "timestamp": "2026-12-21T10:15:00Z",
  "service": "payment",
  "level": "ERROR",
  "error_category": "database_timeout"
}
```

### Trace example

```text
Frontend Request:       20 ms
Payment Service:        80 ms
Fraud Detection:      1200 ms
Database Query:         50 ms
```

The trace shows that the fraud detection dependency is responsible for most of the request latency.

Prometheus primarily focuses on **metrics**, not general-purpose log storage or distributed tracing.

---

## 4. Infrastructure Monitoring vs Application Monitoring

| Infrastructure monitoring | Application monitoring |
|---|---|
| CPU utilization | Requests per second |
| Memory utilization | Transaction success rate |
| Disk usage | API response time |
| Network traffic | HTTP error rate |
| Filesystem inodes | Database query latency |
| System load | Active users |
| Network interface errors | Business operation failures |

A server can be completely healthy while the application is failing.

For example:

```text
CPU utilization:       15%
Memory utilization:    35%
Disk utilization:      20%

Payment failure rate:  80%
```

Infrastructure monitoring alone would not explain the customer-facing incident.

---

## 5. Black-Box vs White-Box Monitoring

### Black-box monitoring

Monitor the application from the perspective of an external client.

```text
Monitoring System
       |
HTTP Request
       |
Application
       |
HTTP Response
```

Examples include checking whether a website responds, whether an HTTPS certificate is valid and whether a TCP port is reachable.

### White-box monitoring

Monitor the internal behavior of an application.

```text
Application
    |
    |-- Request count
    |-- Error count
    |-- Database connections
    |-- Internal processing time
    |
Metrics Endpoint
```

| Feature | Black-box | White-box |
|---|---|---|
| Application internals required | No | Usually |
| Customer-facing availability | Excellent | Indirect |
| Root cause investigation | Limited | Detailed |
| Example tool | Blackbox Exporter | Application instrumentation |

Production systems should generally use both.

---

# Part 2 — Understanding Time-Series Data

## 6. What Is Time-Series Data?

A time series is a sequence of measurements associated with timestamps.

Example:

| Timestamp | CPU utilization |
|---|---:|
| 10:00:00 | 20% |
| 10:00:15 | 25% |
| 10:00:30 | 45% |
| 10:00:45 | 70% |
| 10:01:00 | 85% |
| 10:01:15 | 95% |

Instead of storing only the current CPU utilization, Prometheus stores historical measurements.

This allows us to answer questions such as:

- What is the CPU utilization now?
- What was the CPU utilization five minutes ago?
- What was the maximum utilization during the last hour?
- Is CPU utilization increasing?
- What is the average utilization over the last day?

---

## 7. What Is a Time-Series Database?

Traditional relational databases store data in tables.

```text
Oracle / PostgreSQL / MySQL

CUSTOMERS
ACCOUNTS
TRANSACTIONS
```

A time-series database is optimized for measurements collected over time.

```text
Metric + Labels + Timestamp + Value
```

Example:

```text
Metric:     bank_http_requests_total
Service:    payment
Method:     GET
Status:     200
Timestamp:  10:00:15
Value:      1500
```

Prometheus contains its own time-series database, commonly referred to as the Prometheus TSDB.

| Feature | Relational database | Prometheus TSDB |
|---|---|---|
| Primary purpose | Business records | Monitoring measurements |
| Query language | SQL | PromQL |
| Data model | Tables and rows | Labeled time series |
| Relationships | Joins and foreign keys | Label-based matching |
| Transactions | ACID transactions | Not a business transaction database |
| Historical numerical analysis | Possible | Primary design goal |

Prometheus should not be used as the primary database for customer accounts or financial transactions.

---

## 8. Anatomy of a Prometheus Metric

Consider:

```promql
bank_http_requests_total{
  service="payment",
  method="GET",
  status="200"
}
```

| Component | Meaning |
|---|---|
| `bank_http_requests_total` | Metric name |
| `service` | Label name |
| `payment` | Label value |
| `method` | Label name |
| `GET` | Label value |
| `status` | Label name |
| `200` | Label value |

A sample contains a timestamp and a numerical value.

```text
bank_http_requests_total{
  service="payment",
  method="GET",
  status="200"
} 1500
```

This means that the counter currently has a value of 1500 for that particular label combination.

---

## 9. What Is a Time Series in Prometheus?

Each unique combination of metric name and labels creates a separate time series.

```text
bank_http_requests_total{service="payment",status="200"}

bank_http_requests_total{service="payment",status="500"}

bank_http_requests_total{service="accounts",status="200"}

bank_http_requests_total{service="accounts",status="500"}
```

These are four different time series.

If a label changes, Prometheus treats the new label combination as a different series.

---

## 10. Metric Cardinality

Cardinality refers to the number of unique time series.

Consider a metric with:

```text
10 services
5 HTTP methods
20 endpoints
10 status codes
5 application instances
```

The potential number of label combinations is:

```text
10 × 5 × 20 × 10 × 5

= 50,000 time series
```

Now suppose we add a customer ID label containing one million possible values.

The theoretical cardinality becomes extremely large.

### Bad metric design

```text
bank_transactions_total{
  customer_id="CUST-123456",
  transaction_id="TXN-987654",
  account_number="123456789012"
}
```

### Better metric design

```text
bank_transactions_total{
  service="payment",
  transaction_type="transfer",
  status="failed",
  reason="database_timeout"
}
```

| Suitable labels | Unsuitable labels |
|---|---|
| Service name | Customer ID |
| HTTP method | Transaction ID |
| HTTP status code | Request ID |
| Normalized endpoint | Full URL with dynamic identifiers |
| Environment | Email address |
| Region | Account number |
| Application version | Access token |

High cardinality can increase Prometheus memory consumption, storage usage, CPU utilization and query latency.

For banking applications, avoiding sensitive labels also reduces the risk of exposing customer information.

---

# Part 3 — Introduction to Prometheus

## 11. What Is Prometheus?

Prometheus is an open-source monitoring and alerting system originally developed at SoundCloud and subsequently established as a Cloud Native Computing Foundation project.

Its major capabilities include:

- Collection of metrics.
- Multidimensional data using labels.
- Time-series storage.
- PromQL queries.
- Service discovery.
- Recording rules.
- Alerting rules.
- Integration with Alertmanager.
- Monitoring of dynamic infrastructure such as Kubernetes.

Prometheus is widely used for infrastructure monitoring, microservices monitoring and SRE reliability engineering.

---

## 12. What Prometheus Does and Does Not Do

| Prometheus does | Prometheus does not primarily do |
|---|---|
| Collect metrics | Store arbitrary application logs |
| Store historical measurements | Store customer transaction records |
| Execute PromQL queries | Execute SQL queries |
| Evaluate alerting rules | Provide full incident management |
| Discover monitoring targets | Deploy applications |
| Evaluate service reliability | Automatically fix every incident |

Prometheus has a built-in interface for exploring queries and graphs, but Grafana provides more advanced dashboard capabilities.

---

## 13. Prometheus Architecture

```text
                    Monitoring Targets

       Linux Server    Application    Database
            |               |             |
       Node Exporter    /metrics      DB Exporter
            |               |             |
            --------------------------------
                           |
                     HTTP Scraping
                           |
                           v
                  Prometheus Server
                  -----------------
                  | Service Discovery |
                  | Scrape Manager    |
                  | Time-Series DB    |
                  | PromQL Engine     |
                  | Rule Manager      |
                  -----------------
                     |             |
                     |             v
                     |        Alertmanager
                     |             |
                     |       Notifications
                     |
                     v
                Prometheus UI
                   Grafana
                   API Clients
```

### Main components

| Component | Responsibility |
|---|---|
| Prometheus server | Collect, store and query metrics |
| Scrape manager | Periodically collect target metrics |
| Service discovery | Identify monitoring targets |
| Exporter | Convert system measurements into Prometheus metrics |
| TSDB | Store time-series samples |
| PromQL engine | Execute monitoring queries |
| Rule manager | Evaluate recording and alerting rules |
| Alertmanager | Group, deduplicate, silence and route alerts |
| Grafana | Query and visualize monitoring data |
| Pushgateway | Accept metrics for appropriate short-lived batch jobs |

---

## 14. How Prometheus Collects Metrics

Prometheus primarily uses a pull-based monitoring model.

Suppose an application exposes:

```text
http://payment-service:8000/metrics
```

Prometheus sends an HTTP request to that endpoint periodically.

```text
10:00:00 → GET /metrics
10:00:15 → GET /metrics
10:00:30 → GET /metrics
10:00:45 → GET /metrics
```

The application returns measurements.

```text
bank_http_requests_total 1500

bank_http_errors_total 25

bank_active_requests 8
```

Prometheus associates the measurements with timestamps and stores them in its TSDB.

The process of collecting metrics from a target is called **scraping**.

---

## 15. Pull-Based vs Push-Based Monitoring

### Pull model

```text
Prometheus
    |
    | GET /metrics
    v
Application
```

Prometheus initiates the connection.

### Push model

```text
Application
    |
    | Send metrics
    v
Monitoring Server
```

The application or an agent initiates the connection.

| Feature | Pull model | Push model |
|---|---|---|
| Connection initiated by | Monitoring server | Application or agent |
| Target discovery | Centralized discovery | Sender configuration |
| Target availability detection | Built-in scrape health | Requires heartbeat or equivalent |
| Short-lived workloads | May be missed | Can be more suitable |
| Network requirements | Server must reach target | Sender must reach receiver |
| Examples | Prometheus scraping | OTLP exporters, remote-write agents |

Prometheus can participate in push-oriented architectures using additional components and supported protocols.

---

## 16. What Is an Exporter?

Many systems do not natively expose metrics in Prometheus format.

For example, Linux provides information through:

```text
/proc/stat

/proc/meminfo

/proc/diskstats

/proc/net/dev
```

An exporter reads system information and exposes it in a format that Prometheus understands.

```text
Linux Kernel
     |
/proc and /sys
     |
Node Exporter
     |
HTTP /metrics
     |
Prometheus
```

An exporter does not necessarily store historical data. Its primary responsibility is to expose measurements.

---

## 17. Common Prometheus Exporters

| Exporter | Monitoring purpose | Common port |
|---|---|---:|
| Node Exporter | Linux infrastructure | 9100 |
| Windows Exporter | Windows infrastructure | 9182 |
| Blackbox Exporter | HTTP, HTTPS, TCP, DNS and other probes | 9115 |
| MySQL Exporter | MySQL databases | 9104 |
| PostgreSQL Exporter | PostgreSQL databases | 9187 |
| Redis Exporter | Redis | 9121 |
| SNMP Exporter | Network devices | 9116 |
| JMX Exporter | Java applications | Configurable |
| cAdvisor | Container resource utilization | 8080 |
| kube-state-metrics | Kubernetes API object state | 8080 |
| Oracle database exporter | Oracle database measurements | Implementation-dependent |

The ports are defaults or common conventions, not mandatory values.

---

## 18. Exporter vs Application Instrumentation

### Exporter

```text
Oracle Database
      |
Database Exporter
      |
Prometheus
```

### Application instrumentation

```text
Python Application
      |
Prometheus Client Library
      |
/metrics
      |
Prometheus
```

Application instrumentation involves adding monitoring code directly to an application.

For example, a developer can create a counter that increases whenever a payment request is received.

| Feature | Exporter | Instrumentation |
|---|---|---|
| Application code changes | Often unnecessary | Usually required |
| Infrastructure metrics | Suitable | Not the primary purpose |
| Business metrics | Limited to exposed information | Highly suitable |
| Custom request latency | Depends on exporter | Yes |
| Transaction failure categories | Depends on system | Yes |

---

# Part 4 — Prometheus Jobs, Instances and Targets

## 19. What Is a Target?

A target is an endpoint that Prometheus scrapes.

```text
172.31.10.11:9100

172.31.10.12:9100

payment-service:8000
```

Each of these can be a monitoring target.

---

## 20. What Is a Job?

A job is a logical group of related monitoring targets.

Example:

```yaml
scrape_configs:
  - job_name: linux-servers
    static_configs:
      - targets:
          - 172.31.10.11:9100
          - 172.31.10.12:9100
```

```text
Job: linux-servers
       |
       |-- Instance: 172.31.10.11:9100
       |
       |-- Instance: 172.31.10.12:9100
```

Prometheus commonly attaches `job` and `instance` labels to collected metrics.

```promql
node_memory_MemAvailable_bytes{
  job="linux-servers",
  instance="172.31.10.11:9100"
}
```

---

## 21. Scrape Interval

The scrape interval determines how frequently Prometheus collects metrics.

```yaml
global:
  scrape_interval: 15s
```

Prometheus attempts to collect measurements every 15 seconds.

| Interval | Samples per series per hour |
|---|---:|
| 5 seconds | 720 |
| 15 seconds | 240 |
| 30 seconds | 120 |
| 60 seconds | 60 |

A smaller interval provides higher-resolution measurements but increases storage, network and processing requirements.

A 15-second or 30-second interval is a reasonable starting point for many monitoring environments.

---

## 22. Scrape Timeout

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
```

| Setting | Meaning |
|---|---|
| `scrape_interval` | Frequency of collection |
| `scrape_timeout` | Maximum duration of a scrape request |

The scrape timeout cannot exceed the scrape interval.

If the exporter does not respond before the timeout, the scrape fails.

---

## 23. Evaluation Interval

```yaml
global:
  evaluation_interval: 15s
```

The evaluation interval determines how frequently Prometheus evaluates recording and alerting rules.

It is independent of the scrape interval.

```text
Scrape Interval:
Collect new measurements

Evaluation Interval:
Evaluate expressions and alert conditions
```

---

## 24. The `up` Metric

Prometheus automatically generates a metric called `up` for each scrape target.

```promql
up
```

Example:

```text
up{job="linux-servers",instance="172.31.10.11:9100"} 1

up{job="linux-servers",instance="172.31.10.12:9100"} 0
```

| Value | Meaning |
|---:|---|
| 1 | Last scrape succeeded |
| 0 | Last scrape failed |

Find failed targets:

```promql
up == 0
```

An important distinction:

```text
up = 1
```

does not necessarily mean that the entire application is healthy.

It only indicates that Prometheus successfully scraped the configured endpoint.

An application's `/metrics` endpoint could be healthy while its payment API is failing.

---

# Part 5 — Prometheus Metric Types

Prometheus client libraries provide four fundamental metric types.

| Metric type | Behavior | Example |
|---|---|---|
| Counter | Cumulative value that normally increases | Total requests |
| Gauge | Can increase or decrease | Active connections |
| Histogram | Distribution of observations | Request latency |
| Summary | Observations with optional client-side quantiles | Request latency |

---

## 25. Counter

A counter represents a cumulative quantity.

```text
bank_http_requests_total
```

Example:

| Time | Value |
|---|---:|
| 10:00 | 100 |
| 10:01 | 150 |
| 10:02 | 210 |
| 10:03 | 300 |

A counter normally increases or remains unchanged.

It can reset when the process restarts.

Common counters:

```text
http_requests_total

http_errors_total

node_network_receive_bytes_total

node_cpu_seconds_total

container_cpu_usage_seconds_total
```

Counters are typically analyzed using:

```promql
rate()

increase()

irate()

resets()
```

### Why not simply query the counter?

```promql
bank_http_requests_total
```

This returns the cumulative number of requests since the counter was initialized.

It does not tell us the current request rate.

For that, we use:

```promql
rate(bank_http_requests_total[5m])
```

---

## 26. Counter Reset

Suppose the application restarts.

| Time | Counter |
|---|---:|
| 10:00 | 1000 |
| 10:01 | 1100 |
| 10:02 | 1200 |
| 10:03 | 20 |
| 10:04 | 80 |

The counter decreased because the process restarted.

A simple subtraction would produce misleading results.

Prometheus counter functions such as `rate()` and `increase()` account for detected counter resets.

Detect resets:

```promql
resets(bank_http_requests_total[1h])
```

This is useful for investigating process restarts, although a counter reset alone does not prove why the process restarted.

---

## 27. Gauge

A gauge represents a value that can increase or decrease.

```text
bank_active_requests
```

Example:

| Time | Active requests |
|---|---:|
| 10:00 | 5 |
| 10:01 | 12 |
| 10:02 | 25 |
| 10:03 | 10 |
| 10:04 | 2 |

Common gauges:

```text
node_memory_MemAvailable_bytes

node_filesystem_avail_bytes

node_load1

bank_database_connections_active

bank_queue_depth
```

Typical functions:

```promql
avg_over_time()

max_over_time()

min_over_time()

delta()

deriv()

predict_linear()
```

Do not use counter-oriented `rate()` for ordinary gauge measurements.

---

## 28. Histogram

A histogram measures the distribution of observations.

Suppose we record the response time of 100 payment requests.

```text
Requests below 100 ms:  20

Requests below 250 ms:  60

Requests below 500 ms:  90

Requests below 1 sec:   98

All requests:         100
```

A classic Prometheus histogram exposes three related metric families.

```text
bank_http_request_duration_seconds_bucket

bank_http_request_duration_seconds_sum

bank_http_request_duration_seconds_count
```

| Suffix | Meaning |
|---|---|
| `_bucket` | Cumulative observations within bucket boundaries |
| `_sum` | Sum of observed values |
| `_count` | Number of observations |

---

## 29. Understanding Histogram Buckets

Example:

```text
bank_http_request_duration_seconds_bucket{le="0.1"} 20

bank_http_request_duration_seconds_bucket{le="0.25"} 60

bank_http_request_duration_seconds_bucket{le="0.5"} 90

bank_http_request_duration_seconds_bucket{le="1.0"} 98

bank_http_request_duration_seconds_bucket{le="+Inf"} 100
```

`le` means less than or equal to.

The buckets are cumulative.

| Bucket | Cumulative requests | Requests within individual interval |
|---|---:|---:|
| ≤ 0.1 seconds | 20 | 20 |
| ≤ 0.25 seconds | 60 | 40 |
| ≤ 0.5 seconds | 90 | 30 |
| ≤ 1 second | 98 | 8 |
| +Inf | 100 | 2 |

This distribution allows Prometheus to estimate percentiles.

---

## 30. What Are P50, P95 and P99?

Suppose we have 100 requests sorted by response time.

```text
Fastest Request -------------------- Slowest Request
```

| Percentile | Meaning |
|---|---|
| P50 | Approximately 50% of observations are at or below this value |
| P90 | Approximately 90% are at or below this value |
| P95 | Approximately 95% are at or below this value |
| P99 | Approximately 99% are at or below this value |

Example:

```text
Average latency:  150 ms

P50 latency:       90 ms

P95 latency:      400 ms

P99 latency:     2500 ms
```

The average appears acceptable, but the P99 shows that some customers are experiencing significantly slower responses.

This is particularly important in banking, payment processing and other latency-sensitive applications.

---

## 31. Summary

A summary also records observed values.

Depending on the client library and configuration, it can expose:

```text
request_duration_seconds{quantile="0.5"}

request_duration_seconds{quantile="0.95"}

request_duration_seconds{quantile="0.99"}

request_duration_seconds_sum

request_duration_seconds_count
```

The quantiles, when supported and configured, are calculated on the application side.

### Histogram vs Summary

| Feature | Histogram | Summary |
|---|---|---|
| Quantile calculation | Prometheus query engine | Client library |
| Aggregation across replicas | Supported with compatible buckets | Client-side quantiles cannot be meaningfully aggregated |
| Percentile selection | At query time | Usually configured beforehand |
| Accuracy | Depends on bucket design | Depends on client implementation |
| Microservices monitoring | Generally preferred | Selected use cases |

For distributed applications running multiple Kubernetes replicas, histograms are usually a better choice.

---

## 32. Native Histograms

Modern Prometheus versions also support native histograms.

Unlike classic histograms, which represent buckets using multiple time series, native histograms represent a distribution in a histogram sample.

Potential benefits include:

- Higher-resolution distributions.
- More flexible bucket handling.
- Reduced need to manually select classic bucket boundaries.
- Improved aggregation capabilities.

Classic histogram query:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

Native histogram query, assuming native histogram samples are available:

```promql
histogram_quantile(
  0.95,
  sum(
    rate(bank_http_request_duration_seconds[5m])
  )
)
```

Native histogram availability and ingestion behavior depend on the Prometheus version, client library and scrape configuration.

We will use classic histograms in the main labs because they are widely supported and easier to understand initially.

---

# Part 6 — Prometheus Storage Architecture

## 33. How Prometheus Stores Data

```text
Monitoring Targets
        |
Scrape Manager
        |
In-Memory Head Block
        |
Write-Ahead Log
        |
Persistent TSDB Blocks
        |
Compaction
        |
Historical Queries
```

| Component | Responsibility |
|---|---|
| Head block | Holds recent time-series data |
| WAL | Write-ahead log used for recovery |
| Chunks | Compressed time-series samples |
| Index | Helps locate series using labels |
| Blocks | Persisted historical data |
| Compaction | Combines and optimizes storage blocks |
| Retention | Removes sufficiently old data according to configured limits |

---

## 34. Write-Ahead Log — WAL

The WAL records recent incoming data to support recovery after a restart or crash.

```text
New Samples
     |
WAL
     |
In-Memory Data
     |
Persistent Blocks
```

When Prometheus restarts, it can replay the WAL to recover recent samples that have not yet been compacted into persistent blocks.

The WAL is not a replacement for backups or redundant monitoring infrastructure.

---

## 35. Data Retention

Prometheus does not need to retain all monitoring data forever.

Example configuration:

```bash
--storage.tsdb.retention.time=15d
```

Retain approximately 15 days of local data.

A size-based retention limit can also be configured:

```bash
--storage.tsdb.retention.size=10GB
```

If both limits are configured, retention is governed by whichever applicable limit is reached first.

Actual disk usage also includes the WAL, head chunks and other overhead.

### Retention examples

| Environment | Illustrative retention |
|---|---|
| Training | 3–7 days |
| Development | 7–15 days |
| Staging | 15–30 days |
| Production local storage | 15–30 days |
| Long-term centralized monitoring | Months or years |

Retention requirements should be determined by operational, cost and compliance needs.

---

## 36. Estimating Prometheus Storage

Suppose:

```text
Active time series: 10,000

Scrape interval: 15 seconds
```

Samples per second:

```text
10,000 / 15

≈ 667 samples per second
```

Samples per day:

```text
667 × 86,400

≈ 57.6 million samples
```

Using an illustrative compressed storage estimate of 1–2 bytes per sample:

```text
Approximately 57.6–115.2 MB per day
```

This excludes additional index, WAL, head block and other overhead.

Real storage requirements depend heavily on cardinality, churn, sample types and workload behavior.

---

## 37. Prometheus High Availability

A single Prometheus instance is not automatically a highly available monitoring system.

```text
                  Monitoring Targets
                     /         \
                    /           \
             Prometheus A    Prometheus B
                    \           /
                     \         /
                  Central Query Layer
```

Two Prometheus instances can independently scrape the same targets.

A compatible query layer or long-term backend can deduplicate replica data.

Common alternatives include:

| Tool | Purpose |
|---|---|
| Thanos | Global querying, HA deduplication and object storage |
| Grafana Mimir | Distributed Prometheus-compatible metrics backend |
| VictoriaMetrics | Scalable time-series storage and querying |
| Amazon Managed Service for Prometheus | Managed Prometheus-compatible monitoring |
| Azure Monitor managed service for Prometheus | Managed metrics collection and storage |
| Google Cloud Managed Service for Prometheus | Managed Prometheus-compatible monitoring |

---

# Part 7 — Hands-on: Install Prometheus and Node Exporter

## 38. Training Infrastructure

We will use your SRE training environment.

| Component | Configuration |
|---|---|
| Cloud provider | AWS |
| Region | us-east-1 |
| Operating system | Ubuntu 24.04 |
| EC2 instance | t3.medium |
| CPU | 2 vCPUs |
| Memory | 4 GiB |
| Storage | 25–30 GiB gp3 recommended |
| Deployment method | Docker Compose |
| Monitoring server | Prometheus |
| Linux monitoring | Node Exporter |
| Application | Python banking API |

A t3.micro may be sufficient for a very small Prometheus-only demonstration, but t3.medium is preferable for the complete exercises.

---

## 39. Install Docker and Required Utilities

If Docker is already installed, verify it rather than reinstalling it.

```bash
docker version

docker compose version
```

Install diagnostic utilities:

```bash
sudo apt update

sudo apt install -y \
  curl \
  jq \
  stress-ng \
  sysstat \
  netcat-openbsd
```

| Package | Purpose |
|---|---|
| curl | HTTP requests and API testing |
| jq | JSON processing |
| stress-ng | Controlled CPU and memory load generation |
| sysstat | CPU and storage diagnostic tools |
| netcat-openbsd | TCP connectivity testing |

Docker installation reference: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com).

---

## 40. Create the Lab Directory

```bash
mkdir -p ~/prometheus-lab

cd ~/prometheus-lab

mkdir -p prometheus/rules

mkdir -p alertmanager

mkdir -p banking-app

mkdir -p blackbox
```

Final directory structure:

```text
prometheus-lab/
│
├── compose.yaml
│
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│       ├── recording.yml
│       └── alerts.yml
│
├── alertmanager/
│   └── alertmanager.yml
│
├── blackbox/
│   └── blackbox.yml
│
└── banking-app/
    ├── app.py
    ├── requirements.txt
    └── Dockerfile
```

We will create the files progressively.

---

## 41. Create Prometheus Configuration

```bash
nano prometheus/prometheus.yml
```

Add:

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - localhost:9090

  - job_name: linux
    static_configs:
      - targets:
          - node-exporter:9100
```

### Configuration explanation

| Field | Purpose |
|---|---|
| `global` | Default configuration |
| `scrape_interval` | Collection frequency |
| `scrape_timeout` | Maximum scrape duration |
| `evaluation_interval` | Rule evaluation frequency |
| `scrape_configs` | Monitoring job definitions |
| `job_name` | Logical target group |
| `static_configs` | Manually configured targets |
| `targets` | Addresses of monitoring endpoints |

The default metrics path is:

```text
/metrics
```

---

## 42. Create Docker Compose Configuration

```bash
nano compose.yaml
```

Add:

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.5.0
    container_name: prometheus
    restart: unless-stopped

    ports:
      - "127.0.0.1:9090:9090"

    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prometheus-data:/prometheus

    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--storage.tsdb.retention.time=7d"
      - "--storage.tsdb.retention.size=5GB"

    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:v1.9.1
    container_name: node-exporter
    restart: unless-stopped

    pid: host

    volumes:
      - /:/host:ro,rslave

    command:
      - "--path.rootfs=/host"

    networks:
      - monitoring

volumes:
  prometheus-data:

networks:
  monitoring:
    driver: bridge
```

These are fixed example image versions, not a claim that they are the latest available releases. Review supported versions before training or production deployment.

### Important configuration explanation

| Configuration | Purpose |
|---|---|
| `127.0.0.1:9090:9090` | Restrict direct Prometheus access to the host |
| `/etc/prometheus` | Configuration directory |
| `/prometheus` | Persistent TSDB directory |
| `prometheus-data` | Named Docker volume |
| `:ro` | Read-only mount |
| `pid: host` | Allow Node Exporter to observe the host PID namespace |
| `--path.rootfs=/host` | Read host filesystem information |
| `rslave` | Propagate applicable host mount changes into the container |
| `monitoring` | Shared Docker network |

This configuration is suitable for demonstrating host CPU, memory and filesystem monitoring. For complete host network monitoring, a native Node Exporter installation or its recommended host-network container configuration is preferable, because network namespace isolation can affect interface statistics.

---

## 43. Start the Monitoring Stack

```bash
docker compose config
```

Validate Prometheus configuration:

```bash
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  check config /etc/prometheus/prometheus.yml
```

Start:

```bash
docker compose up -d
```

Verify:

```bash
docker compose ps
```

Inspect logs:

```bash
docker compose logs --tail=100 prometheus
```

Check readiness:

```bash
curl http://127.0.0.1:9090/-/ready
```

Expected:

```text
Prometheus Server is Ready.
```

---

## 44. Access Prometheus from Your Laptop

Since Prometheus is bound to the EC2 loopback interface, use SSH port forwarding.

From your laptop:

```bash
ssh -i your-key.pem \
  -L 9090:127.0.0.1:9090 \
  ubuntu@EC2_PUBLIC_IP
```

Keep the SSH session running.

Open your browser at:

```text
http://localhost:9090
```

### Command explanation

| Flag | Purpose |
|---|---|
| `-i` | Select SSH private key |
| `-L` | Configure local port forwarding |
| First `9090` | Laptop listening port |
| `127.0.0.1:9090` | Destination on the EC2 instance |

This avoids exposing the Prometheus interface publicly.

Prometheus metrics can reveal infrastructure details and sensitive operational information.

---

## 45. Important Prometheus Interface Sections

| Section | Purpose |
|---|---|
| Query | Execute PromQL |
| Targets | Inspect scrape target health |
| Configuration | View active configuration |
| Rules | Inspect recording and alerting rules |
| Alerts | Inspect alert states |
| Service Discovery | Inspect discovered targets and labels |
| TSDB Status | Inspect time-series statistics |

Menu names and layout may vary by Prometheus version.

Execute your first query:

```promql
up
```

Expected:

```text
up{job="prometheus",instance="localhost:9090"} 1

up{job="linux",instance="node-exporter:9100"} 1
```

---

## 46. Prometheus HTTP API

Prometheus provides an HTTP API for programmatic querying.

```bash
curl -sG http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=up' | jq
```

| Flag | Meaning |
|---|---|
| `-s` | Silent mode |
| `-G` | Send parameters using an HTTP GET request |
| `--data-urlencode` | URL-encode the query |
| `jq` | Format the JSON response |

This is also how external tools can retrieve Prometheus query results.

---

# Part 8 — Introduction to PromQL

## 47. What Is PromQL?

PromQL stands for **Prometheus Query Language**.

It allows us to retrieve, filter, aggregate and calculate information from time-series metrics.

Example:

```promql
node_memory_MemAvailable_bytes
```

This retrieves available memory measurements.

```promql
node_memory_MemAvailable_bytes / 1024 / 1024
```

This converts bytes to MiB.

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

This calculates memory utilization as a percentage.

PromQL is a functional expression language rather than a SQL-style query language.

---

## 48. SQL vs PromQL

| Requirement | SQL | PromQL |
|---|---|---|
| Select data | SELECT | Metric selector |
| Filter data | WHERE | Label matchers |
| Group data | GROUP BY | `by()` |
| Sum values | SUM() | `sum()` |
| Average values | AVG() | `avg()` |
| Historical time range | Timestamp conditions | Range selectors |
| Join data | JOIN | Vector matching |
| Calculate request rate | Custom calculation | `rate()` |
| Calculate percentiles | Database-dependent functions | `histogram_quantile()` |

SQL example:

```sql
SELECT service, SUM(request_count)
FROM metrics
GROUP BY service;
```

Conceptually similar PromQL aggregation:

```promql
sum by (service) (
  bank_http_requests_total
)
```

---

# Part 9 — PromQL Data Types

## 49. The Four PromQL Data Types

| Data type | Description |
|---|---|
| Scalar | A single numerical value |
| Instant vector | One sample per matching time series at an evaluation time |
| Range vector | Multiple samples per matching time series over a time window |
| String | String value used in supported expressions and function arguments |

---

## 50. Scalar

```promql
100
```

```promql
10 * 5
```

Result:

```text
50
```

A scalar is a single numerical value.

---

## 51. Instant Vector

```promql
up
```

Example result:

```text
up{instance="server1"} 1

up{instance="server2"} 0

up{instance="server3"} 1
```

An instant vector contains one value for each matching series at the evaluation time.

Prometheus normally uses the latest suitable sample within its lookback period.

---

## 52. Range Vector

```promql
bank_http_requests_total[5m]
```

This selects samples collected during the previous five minutes.

```text
10:00:00 → 100

10:00:15 → 120

10:00:30 → 150

10:00:45 → 170
```

Range vectors are commonly passed into functions.

```promql
rate(bank_http_requests_total[5m])
```

```promql
avg_over_time(node_load1[5m])
```

---

## 53. Time Duration Syntax

| Expression | Duration |
|---|---|
| `[15s]` | 15 seconds |
| `[1m]` | 1 minute |
| `[5m]` | 5 minutes |
| `[1h]` | 1 hour |
| `[1d]` | 1 day |
| `[1w]` | 1 week |
| `[1h30m]` | 1 hour and 30 minutes |

A range selector is relative to the expression's evaluation time.

---

## 54. Instant Query vs Range Query

These are query execution modes, not the same thing as instant and range vectors.

### Instant query

Evaluate an expression at one point in time.

```text
Evaluation time: 10:30 AM
```

### Range query

Evaluate an expression repeatedly across a selected time period.

```text
10:00 → 10:05 → 10:10 → 10:15 → 10:20
```

For example:

```promql
rate(bank_http_requests_total[5m])
```

When displayed over one hour, Prometheus repeatedly calculates the five-minute rate at each graph evaluation step.

---

# Part 10 — PromQL Metric Selectors and Label Filtering

## 55. Select All Series for a Metric

```promql
node_cpu_seconds_total
```

This returns matching CPU time series across CPU cores, modes and monitored instances.

---

## 56. Exact Label Matching

```promql
up{job="linux"}
```

```promql
node_cpu_seconds_total{mode="idle"}
```

```promql
bank_http_requests_total{status="500"}
```

The `=` operator selects an exact label value.

---

## 57. Not Equal Matching

```promql
node_cpu_seconds_total{mode!="idle"}
```

Selects matching series where the mode is not `idle`.

---

## 58. Regular Expression Matching

```promql
bank_http_requests_total{status=~"5.."}
```

Matches HTTP 5xx status codes.

```promql
bank_http_requests_total{status=~"200|201|204"}
```

Matches selected successful status codes.

Prometheus label regex matchers are fully anchored.

---

## 59. Negative Regular Expression

```promql
bank_http_requests_total{status!~"4..|5.."}
```

Excludes matching client and server error status codes.

---

## 60. Multiple Label Conditions

```promql
bank_http_requests_total{
  service="payment",
  method="GET",
  status=~"5.."
}
```

All label conditions must match.

| Operator | Meaning |
|---|---|
| `=` | Exact match |
| `!=` | Not equal |
| `=~` | Regular expression match |
| `!~` | Negative regular expression match |

---

# Part 11 — PromQL Arithmetic and Comparison Operators

## 61. Arithmetic Operators

| Operator | Purpose |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulo |
| `^` | Exponentiation |

Example:

```promql
node_memory_MemTotal_bytes
-
node_memory_MemAvailable_bytes
```

Convert to GiB:

```promql
(
  node_memory_MemTotal_bytes
  -
  node_memory_MemAvailable_bytes
) / 1024^3
```

---

## 62. Comparison Operators

```promql
up == 0
```

```promql
node_load1 > 2
```

```promql
node_memory_MemAvailable_bytes < 500 * 1024 * 1024
```

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

By default, comparisons between vectors and scalars filter the results.

---

## 63. The `bool` Modifier

Suppose:

```text
server1: CPU 90%

server2: CPU 30%
```

Query:

```promql
cpu_usage > 80
```

Result:

```text
server1 90
```

Query:

```promql
cpu_usage > bool 80
```

Result:

```text
server1 1

server2 0
```

The `bool` modifier returns boolean-style numerical values instead of filtering matching samples.

---

# Part 12 — PromQL Aggregation Operators

## 64. Why Do We Need Aggregation?

Suppose three payment application replicas expose request counters.

```text
payment-pod-1: 1000

payment-pod-2: 2000

payment-pod-3: 1500
```

We want to know the combined value.

```promql
sum(bank_http_requests_total)
```

Result:

```text
4500
```

For current request throughput, we would normally aggregate counter rates instead of raw counter values.

---

## 65. Common Aggregation Operators

| Operator | Purpose |
|---|---|
| `sum()` | Add values |
| `avg()` | Calculate average |
| `min()` | Minimum value |
| `max()` | Maximum value |
| `count()` | Count matching series |
| `group()` | Return 1 for each resulting group |
| `stddev()` | Population standard deviation |
| `stdvar()` | Population variance |
| `topk()` | Highest K values |
| `bottomk()` | Lowest K values |
| `quantile()` | Quantile across matching sample values |
| `count_values()` | Count occurrences of sample values |

---

## 66. `sum()`

```promql
sum(
  rate(bank_http_requests_total[5m])
)
```

Total application requests per second.

---

## 67. `avg()`

```promql
avg(node_load1)
```

Average one-minute load across matching monitored instances.

---

## 68. `count()`

```promql
count(up)
```

Number of currently represented scrape target series.

```promql
count(up == 0)
```

Number of failed scrape targets.

Note that if no series matches, the result may be empty rather than zero.

---

## 69. `by()` Grouping

```promql
sum by (service) (
  rate(bank_http_requests_total[5m])
)
```

Example result:

```text
{service="payment"}       150

{service="accounts"}       80

{service="reporting"}      20
```

The result is grouped by the `service` label.

Multiple labels:

```promql
sum by (service, status) (
  rate(bank_http_requests_total[5m])
)
```

---

## 70. `without()` Grouping

```promql
sum without (instance) (
  rate(bank_http_requests_total[5m])
)
```

This aggregates across the `instance` label while preserving other applicable labels.

| `by()` | `without()` |
|---|---|
| Specifies labels to retain | Specifies labels to remove |
| Explicit result dimensions | Retains remaining dimensions |
| Often easier to reason about | Useful when most labels should remain |

---

## 71. `topk()` and `bottomk()`

Top five endpoints by request rate:

```promql
topk(
  5,
  sum by (endpoint) (
    rate(bank_http_requests_total[5m])
  )
)
```

Five instances with the lowest available memory:

```promql
bottomk(
  5,
  node_memory_MemAvailable_bytes
)
```

These are useful when monitoring hundreds of workloads.

---

# Part 13 — PromQL Counter Functions

## 72. Understanding `rate()` in Detail

Consider a request counter.

| Time | Counter |
|---|---:|
| 10:00:00 | 1000 |
| 10:01:00 | 1600 |
| 10:02:00 | 2200 |
| 10:03:00 | 2800 |
| 10:04:00 | 3400 |
| 10:05:00 | 4000 |

Counter increase:

```text
4000 - 1000 = 3000 requests
```

Time elapsed:

```text
5 minutes = 300 seconds
```

Average request rate:

```text
3000 / 300 = 10 requests per second
```

PromQL:

```promql
rate(bank_http_requests_total[5m])
```

Result would be approximately:

```text
10
```

`rate()` calculates the average per-second increase over the selected window, accounts for detected counter resets and extrapolates toward the window boundaries.

---

## 73. Understanding the Rate Window

```promql
rate(bank_http_requests_total[1m])
```

More responsive to recent changes, but potentially noisier.

```promql
rate(bank_http_requests_total[5m])
```

A common balance between responsiveness and stability.

```promql
rate(bank_http_requests_total[1h])
```

Provides a smoother long-term view.

| Window | Typical use |
|---|---|
| 1 minute | Rapid investigation |
| 5 minutes | Dashboards and operational alerts |
| 15 minutes | Stable trend analysis |
| 1 hour | Capacity and historical trends |

A common rule of thumb is to use a rate window at least four times the scrape interval.

For a 15-second scrape interval:

```text
Minimum practical starting window:

15 × 4 = 60 seconds
```

A larger window may be needed for missed scrapes or sparse data.

---

## 74. `increase()`

`increase()` calculates the estimated total counter increase over a time window.

```promql
increase(bank_http_requests_total[5m])
```

Example result:

```text
3000
```

Conceptually:

```text
increase(counter[5m])

≈ rate(counter[5m]) × 300
```

Use cases:

```promql
increase(bank_transactions_total[1h])
```

Transactions during the last hour.

```promql
increase(bank_http_requests_total{status=~"5.."}[24h])
```

Server errors during the last 24 hours.

Because Prometheus extrapolates, `increase()` can return fractional values even for counters that increment by integers.

---

## 75. `irate()`

`irate()` calculates a per-second rate using the last two samples in the selected range.

```promql
irate(bank_http_requests_total[5m])
```

It reacts more quickly to sudden changes.

| Function | Behavior |
|---|---|
| `rate()` | Average rate across the window |
| `irate()` | Rate based on the latest two samples |
| `increase()` | Estimated total increase across the window |

For alerting, `rate()` is generally preferable because it is less sensitive to brief fluctuations.

---

## 76. `resets()`

```promql
resets(bank_http_requests_total[1h])
```

Counts detected counter resets during the selected time range.

Useful for investigating application restarts or counter initialization behavior.

---

## 77. Always Apply `rate()` Before Aggregation

Recommended:

```promql
sum by (service) (
  rate(bank_http_requests_total[5m])
)
```

Avoid aggregating independent counters before calculating their rate.

```promql
rate(
  (
    sum by (service) (
      bank_http_requests_total
    )
  )[5m:15s]
)
```

The second expression can hide individual counter resets when replicas restart.

Correct sequence:

```text
Individual Counter
       |
Handle Counter Resets
       |
Calculate Rate
       |
Aggregate Across Replicas
```

---

# Part 14 — PromQL Gauge and Time-Window Functions

## 78. `avg_over_time()`

```promql
avg_over_time(node_load1[15m])
```

Calculates the average value of samples during the previous 15 minutes.

---

## 79. `max_over_time()`

```promql
max_over_time(bank_active_requests[1h])
```

Highest observed number of active requests during the last hour.

---

## 80. `min_over_time()`

```promql
min_over_time(node_memory_MemAvailable_bytes[1h])
```

Lowest observed available memory during the last hour.

---

## 81. `sum_over_time()`

```promql
sum_over_time(bank_queue_depth[5m])
```

Adds the observed sample values within the range.

Be careful: this is not automatically the number of queued requests processed or the integral of queue depth over time.

---

## 82. `count_over_time()`

```promql
count_over_time(up{job="linux"}[5m])
```

Counts the number of samples within the selected range.

With a 15-second scrape interval, a healthy series normally has approximately 20 samples over five minutes.

---

## 83. `last_over_time()`

```promql
last_over_time(bank_active_requests[10m])
```

Returns the most recent sample in the selected range.

---

## 84. `present_over_time()`

```promql
present_over_time(bank_active_requests[5m])
```

Returns 1 for each series with at least one sample during the range.

Useful for detecting whether a series has recently existed.

---

## 85. `changes()`

```promql
changes(up[1h])
```

Counts changes in the metric value.

For an `up` metric:

```text
1 → 0 → 1 → 0 → 1
```

This contains four value changes.

Useful for investigating unstable or flapping targets.

---

## 86. `delta()`

```promql
delta(node_memory_MemAvailable_bytes[1h])
```

Estimates the difference between the first and last gauge values over the selected range.

Suitable for gauge changes.

---

## 87. `deriv()`

```promql
deriv(bank_queue_depth[15m])
```

Calculates the per-second trend of a gauge using linear regression.

A positive value indicates an increasing trend.

A negative value indicates a decreasing trend.

---

## 88. `predict_linear()`

Predict available filesystem space after four hours:

```promql
predict_linear(
  node_filesystem_avail_bytes{mountpoint="/"}[1h],
  4 * 3600
)
```

Alert condition:

```promql
predict_linear(
  node_filesystem_avail_bytes{mountpoint="/"}[1h],
  4 * 3600
) < 0
```

This indicates that, if the observed linear trend continues, available space may reach zero within four hours.

It is a forecast, not a guarantee.

---

# Part 15 — Histogram Queries and Percentiles

## 89. Calculate Average Request Duration

Suppose the histogram exposes:

```text
bank_http_request_duration_seconds_sum

bank_http_request_duration_seconds_count
```

Average duration:

```promql
sum(
  rate(bank_http_request_duration_seconds_sum[5m])
)
/
sum(
  rate(bank_http_request_duration_seconds_count[5m])
)
```

If the result is:

```text
0.25
```

Average request duration is 0.25 seconds, or 250 milliseconds.

Convert to milliseconds:

```promql
1000 *
sum(
  rate(bank_http_request_duration_seconds_sum[5m])
)
/
sum(
  rate(bank_http_request_duration_seconds_count[5m])
)
```

---

## 90. Understanding `histogram_quantile()`

Consider:

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(
      bank_http_request_duration_seconds_bucket[5m]
    )
  )
)
```

Let us understand the expression from the inside out.

### Step 1 — Select histogram buckets

```promql
bank_http_request_duration_seconds_bucket
```

Retrieve cumulative request duration buckets.

### Step 2 — Select the previous five minutes

```promql
bank_http_request_duration_seconds_bucket[5m]
```

Retrieve historical samples for each bucket.

### Step 3 — Calculate the per-second rate

```promql
rate(
  bank_http_request_duration_seconds_bucket[5m]
)
```

Calculate how quickly observations are entering each cumulative bucket.

### Step 4 — Aggregate across application replicas

```promql
sum by (le) (
  rate(
    bank_http_request_duration_seconds_bucket[5m]
  )
)
```

Combine observations while preserving bucket boundaries.

### Step 5 — Calculate P99

```promql
histogram_quantile(
  0.99,
  ...
)
```

Estimate the 99th percentile of the aggregated distribution.

```text
Raw Histogram Counters
          |
Five-Minute Range
          |
Counter Rate
          |
Aggregate Buckets
          |
Estimate Percentile
```

This is the same pattern used for the `day5_request_duration_seconds_bucket` metric in your earlier monitoring exercises.

---

## 91. Why Is `le` Important?

Incorrect:

```promql
histogram_quantile(
  0.99,
  sum(
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

The aggregation removes the bucket boundary labels.

Prometheus can no longer reconstruct the classic histogram distribution correctly.

Correct:

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

For classic histograms, preserve the `le` label when aggregating buckets for percentile calculations.

---

## 92. P50, P95 and P99 Queries

### P50

```promql
histogram_quantile(
  0.50,
  sum by (le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

### P95

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

### P99

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

---

## 93. Calculate P99 Per Service

```promql
histogram_quantile(
  0.99,
  sum by (service, le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

Example:

```text
payment:    2.5 seconds

accounts:   0.2 seconds

reporting:  0.8 seconds
```

This immediately identifies which service has the highest tail latency.

---

## 94. Calculate P95 Per Endpoint

```promql
histogram_quantile(
  0.95,
  sum by (endpoint, le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

This is useful when one API endpoint is slow but other endpoints remain healthy.

---

## 95. Percentage of Requests Completed Within 500 ms

Assuming a histogram bucket with boundary `0.5` exists:

```promql
100 *
sum(
  rate(
    bank_http_request_duration_seconds_bucket{
      le="0.5"
    }[5m]
  )
)
/
sum(
  rate(
    bank_http_request_duration_seconds_count[5m]
  )
)
```

Example:

```text
97.5%
```

This is especially useful for latency SLOs.

Unlike estimated quantiles, a classic histogram bucket can directly measure the proportion of observations within its configured boundary.

---

## 96. `quantile()` vs `histogram_quantile()`

```promql
quantile(0.95, node_load1)
```

Calculates a quantile across current sample values from different matching series.

```promql
quantile_over_time(0.95, node_load1[1h])
```

Calculates a quantile across historical samples of each series.

```promql
histogram_quantile(0.95, ...)
```

Estimates a quantile from a histogram distribution.

| Function | Purpose |
|---|---|
| `quantile()` | Quantile across series values |
| `quantile_over_time()` | Quantile across historical samples |
| `histogram_quantile()` | Quantile from histogram observations |

Do not calculate the average of P99 values from different application replicas and treat it as the overall P99.

Aggregate compatible histogram distributions first.

---

# Part 16 — PromQL Vector Matching

## 97. Why Vector Matching Is Required

Suppose we have:

```text
Total requests:

{service="payment"} 1000

{service="accounts"} 500
```

Failed requests:

```text
{service="payment"} 100

{service="accounts"} 5
```

We want to calculate the error percentage.

```text
Payment: 100 / 1000 × 100 = 10%

Accounts: 5 / 500 × 100 = 1%
```

Prometheus matches the series using their labels.

---

## 98. Calculate HTTP Error Percentage

```promql
100 *
sum by (service) (
  rate(bank_http_requests_total{status=~"5.."}[5m])
)
/
sum by (service) (
  rate(bank_http_requests_total[5m])
)
```

Both sides produce a vector grouped by `service`.

Prometheus can therefore match corresponding services.

A service with no existing error series may produce no result rather than zero. We will address that shortly.

---

## 99. `on()` Matching

Suppose two metrics have different labels.

```promql
metric_a / on(instance) metric_b
```

This tells Prometheus to match series using only the `instance` label.

Example:

```promql
node_memory_MemAvailable_bytes
/
on(instance)
node_memory_MemTotal_bytes
```

Use explicit matching when the two sides contain different label sets.

---

## 100. `ignoring()` Matching

```promql
metric_a / ignoring(status) metric_b
```

This excludes the `status` label from matching.

---

## 101. Many-to-One Matching — `group_left`

Suppose request rates contain a status label.

```text
{service="payment",status="200"}

{service="payment",status="500"}
```

Total request rate contains only:

```text
{service="payment"}
```

We can calculate the percentage of each status:

```promql
100 *
sum by (service, status) (
  rate(bank_http_requests_total[5m])
)
/
on(service)
group_left
sum by (service) (
  rate(bank_http_requests_total[5m])
)
```

`group_left` permits multiple matching series on the left to match one series on the right.

---

## 102. `group_right`

`group_right` supports the opposite matching relationship, where the right side has higher cardinality.

It is less frequently needed in ordinary infrastructure dashboards but useful for advanced metric relationships.

Arithmetic vector matching must remain unambiguous. Arbitrary many-to-many arithmetic matching is not supported.

---

## 103. Logical Set Operators

| Operator | Purpose |
|---|---|
| `and` | Intersection of matching series |
| `or` | Union of matching series |
| `unless` | Series present on the left but not matching the right |

Example:

```promql
(up == 0)
and on(instance)
(node_load1 > 2)
```

This returns matching failed-target series for which the corresponding load condition is also present.

In practice, if the exporter itself is down, its resource metrics may become stale, so this particular combination may not remain available.

---

## 104. Handling Missing Error Metrics

Suppose an application has not yet returned any HTTP 500 responses.

The error counter series might not exist.

A robust service-level error rate expression is:

```promql
100 *
(
  sum by (service) (
    rate(bank_http_requests_total{status=~"5.."}[5m])
  )
  or on(service)
  (
    0 *
    sum by (service) (
      rate(bank_http_requests_total[5m])
    )
  )
)
/
sum by (service) (
  rate(bank_http_requests_total[5m])
)
```

This provides a zero-valued numerator for services with request metrics but no matching error series.

If total request rate is zero, the division may still produce `NaN`.

That is often appropriate because there were no requests from which to calculate an error percentage.

---

# Part 17 — Advanced PromQL Functions

## 105. `absent()`

```promql
absent(up{job="banking-app"})
```

Returns a value of 1 when no matching series exists.

This is different from:

```promql
up{job="banking-app"} == 0
```

| Expression | Detects |
|---|---|
| `up == 0` | Existing target whose scrape failed |
| `absent(up{...})` | No matching target series |

Both are important for monitoring dynamic environments.

---

## 106. `absent_over_time()`

```promql
absent_over_time(
  up{job="banking-app"}[10m]
)
```

Detects the absence of matching samples throughout the selected period.

Useful for identifying monitoring targets that disappeared from service discovery.

---

## 107. `clamp_min()` and `clamp_max()`

```promql
clamp_min(node_load1, 0)
```

Ensures matching float sample values are not below zero.

```promql
clamp_max(node_load1, 10)
```

Limits matching values to a maximum of 10.

Avoid using clamping merely to hide genuine monitoring errors.

---

## 108. `round()`, `ceil()` and `floor()`

```promql
round(node_load1, 0.1)
```

Round to the nearest 0.1.

```promql
ceil(node_load1)
```

Round upward.

```promql
floor(node_load1)
```

Round downward.

---

## 109. `label_replace()`

Create or modify a label using another label.

```promql
label_replace(
  up,
  "host",
  "$1",
  "instance",
  "([^:]+):.*"
)
```

Example:

```text
instance="172.31.10.11:9100"

host="172.31.10.11"
```

This illustrative regex is suitable for ordinary hostname or IPv4 targets, not every IPv6 address format.

---

## 110. `label_join()`

Combine label values into another label.

```promql
label_join(
  up,
  "target",
  "/",
  "job",
  "instance"
)
```

Example:

```text
target="linux/node-exporter:9100"
```

---

## 111. `time()`

```promql
time()
```

Returns the expression evaluation time as Unix seconds.

Calculate process uptime:

```promql
time() - process_start_time_seconds
```

Convert to hours:

```promql
(
  time() - process_start_time_seconds
) / 3600
```

---

## 112. `timestamp()`

```promql
timestamp(up)
```

Returns the timestamp associated with each selected sample.

Calculate sample age:

```promql
time() - timestamp(up)
```

Useful when investigating unexpectedly old samples.

---

## 113. The `offset` Modifier

Current request rate:

```promql
rate(bank_http_requests_total[5m])
```

Request rate one hour ago:

```promql
rate(bank_http_requests_total[5m] offset 1h)
```

Request rate yesterday:

```promql
rate(bank_http_requests_total[5m] offset 1d)
```

Useful for comparing application performance before and after a deployment.

---

## 114. The `@` Modifier

Evaluate a selector relative to a fixed timestamp.

```promql
up @ 1760000000
```

This is useful for reproducible historical investigations.

Supported expressions can also use:

```promql
up @ start()
```

```promql
up @ end()
```

These refer to the range query's start or end evaluation time.

---

## 115. Subqueries

Consider:

```promql
rate(bank_http_requests_total[5m])
```

This produces an instant vector.

Suppose we want the maximum five-minute request rate during the last hour.

```promql
max_over_time(
  (
    sum(
      rate(bank_http_requests_total[5m])
    )
  )[1h:1m]
)
```

The subquery evaluates the inner expression over the previous hour at one-minute resolution.

| Component | Meaning |
|---|---|
| `5m` | Rate calculation window |
| `1h` | Subquery history |
| `1m` | Subquery resolution |
| `max_over_time` | Maximum result within that history |

Subqueries are powerful but can become computationally expensive.

Recording rules are often preferable for frequently repeated complex calculations.

---

# Part 18 — Linux Infrastructure Monitoring Using PromQL

## 116. Understand `node_cpu_seconds_total`

Node Exporter exposes cumulative CPU time.

```promql
node_cpu_seconds_total
```

Example labels:

```text
cpu="0"

mode="idle"

instance="node-exporter:9100"
```

CPU modes include:

| Mode | Meaning |
|---|---|
| user | Time executing user-space processes |
| system | Time executing kernel code |
| idle | Time with no active CPU work |
| iowait | CPU time accounted as waiting for I/O |
| irq | Hardware interrupt processing |
| softirq | Software interrupt processing |
| steal | Time taken by the hypervisor for other workloads |
| nice | Time executing adjusted-priority user processes |

---

## 117. CPU Utilization Percentage

```promql
100 * (
  1 -
  avg by (instance) (
    rate(
      node_cpu_seconds_total{
        mode="idle"
      }[5m]
    )
  )
)
```

### Explanation

```text
Idle CPU time counter
         |
Calculate per-second rate
         |
Average across CPU cores
         |
Subtract from 1
         |
Multiply by 100
```

Example:

```text
CPU idle fraction: 0.25

Non-idle fraction: 1 - 0.25 = 0.75

CPU utilization: 75%
```

This non-idle definition includes modes such as iowait and steal. For active execution analysis, inspect individual modes separately.

---

## 118. CPU Utilization Per Core

```promql
100 * (
  1 -
  rate(
    node_cpu_seconds_total{mode="idle"}[5m]
  )
)
```

This helps identify a single saturated CPU core.

An application may have poor performance even when overall CPU utilization appears low because it primarily uses one thread.

---

## 119. CPU Utilization Per Mode

```promql
100 *
avg by (instance, mode) (
  rate(node_cpu_seconds_total[5m])
)
```

Useful for identifying whether CPU time is spent in user space, kernel processing, I/O wait or virtualization-related steal time.

---

## 120. CPU Steal Time

```promql
100 *
avg by (instance) (
  rate(node_cpu_seconds_total{mode="steal"}[5m])
)
```

High steal time can indicate that a virtual machine is not receiving all the CPU execution time it expects.

For AWS burstable T-series instances, also inspect CPU credit metrics through CloudWatch. Node Exporter does not directly provide the EC2 CPU credit balance.

---

## 121. CPU Core Count

```promql
count by (instance) (
  node_cpu_seconds_total{mode="idle"}
)
```

Example:

```text
2
```

Indicates two logical CPUs represented by the metric.

---

## 122. System Load

```promql
node_load1
```

```promql
node_load5
```

```promql
node_load15
```

Linux load average represents runnable tasks and tasks in certain uninterruptible states.

It is not the same as CPU utilization.

Normalized one-minute load:

```promql
node_load1
/
on(instance)
count by (instance) (
  node_cpu_seconds_total{mode="idle"}
)
```

A normalized load above 1 can indicate more work than the logical CPU count, but I/O-blocked tasks can also contribute.

---

## 123. Total Memory

```promql
node_memory_MemTotal_bytes / 1024^3
```

Returns total memory in GiB.

---

## 124. Available Memory

```promql
node_memory_MemAvailable_bytes / 1024^2
```

Returns estimated available memory in MiB.

`MemAvailable` is generally more useful than `MemFree` for understanding memory pressure on Linux.

Linux uses available RAM for filesystem caches, which can often be reclaimed when applications need memory.

---

## 125. Memory Utilization Percentage

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

This is a common estimate of memory utilization based on available memory.

---

## 126. Swap Utilization

```promql
100 * (
  1 -
  node_memory_SwapFree_bytes
  /
  node_memory_SwapTotal_bytes
)
```

On a machine without configured swap, the denominator is zero.

Filter to hosts with swap:

```promql
(
  100 * (
    1 -
    node_memory_SwapFree_bytes
    /
    node_memory_SwapTotal_bytes
  )
)
and on(instance)
(
  node_memory_SwapTotal_bytes > 0
)
```

---

## 127. Filesystem Utilization

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{
    fstype!~"tmpfs|devtmpfs|overlay|squashfs"
  }
  /
  node_filesystem_size_bytes{
    fstype!~"tmpfs|devtmpfs|overlay|squashfs"
  }
)
```

This measures filesystem capacity unavailable to ordinary users.

For the root filesystem:

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{mountpoint="/"}
  /
  node_filesystem_size_bytes{mountpoint="/"}
)
```

---

## 128. Inode Utilization

A filesystem can run out of inodes even when free disk capacity remains.

```promql
100 * (
  1 -
  node_filesystem_files_free{mountpoint="/"}
  /
  node_filesystem_files{mountpoint="/"}
)
```

Compare with:

```bash
df -h

df -i
```

---

## 129. Disk Read Throughput

```promql
rate(
  node_disk_read_bytes_total[5m]
) / 1024^2
```

Returns MiB per second.

---

## 130. Disk Write Throughput

```promql
rate(
  node_disk_written_bytes_total[5m]
) / 1024^2
```

---

## 131. Disk IOPS

Read operations per second:

```promql
rate(node_disk_reads_completed_total[5m])
```

Write operations per second:

```promql
rate(node_disk_writes_completed_total[5m])
```

Combined IOPS:

```promql
rate(node_disk_reads_completed_total[5m])
+
rate(node_disk_writes_completed_total[5m])
```

---

## 132. Average Disk Read Latency

```promql
1000 *
rate(node_disk_read_time_seconds_total[5m])
/
rate(node_disk_reads_completed_total[5m])
```

Result is approximately milliseconds per completed read operation.

---

## 133. Disk Busy Time

```promql
100 *
rate(node_disk_io_time_seconds_total[5m])
```

This estimates the proportion of time a device is busy handling I/O.

It should not be interpreted as an exact saturation percentage for every modern storage device, particularly devices supporting parallel I/O.

Correlate it with latency, throughput and queue measurements.

---

## 134. Network Receive Throughput

```promql
rate(
  node_network_receive_bytes_total{
    device!="lo"
  }[5m]
) * 8 / 1000000
```

Returns megabits per second.

---

## 135. Network Transmit Throughput

```promql
rate(
  node_network_transmit_bytes_total{
    device!="lo"
  }[5m]
) * 8 / 1000000
```

---

## 136. Network Errors and Dropped Packets

Receive errors:

```promql
rate(node_network_receive_errs_total[5m])
```

Transmit errors:

```promql
rate(node_network_transmit_errs_total[5m])
```

Receive drops:

```promql
rate(node_network_receive_drop_total[5m])
```

For host-level network metrics, ensure Node Exporter is observing the host network namespace.

---

## 137. Server Uptime

```promql
(
  time() - node_boot_time_seconds
) / 3600
```

Returns uptime in hours.

Convert to days:

```promql
(
  time() - node_boot_time_seconds
) / 86400
```

---

# Part 19 — Application Instrumentation Hands-on

## 138. Banking Application Architecture

We will create a simulated banking application with Prometheus instrumentation.

```text
Client / Load Generator
          |
          v
Python Flask Application
          |
          |-- /health
          |-- /ready
          |-- /accounts
          |-- /payment
          |-- /metrics
          |
          v
Prometheus
```

The application will expose:

| Metric | Type | Purpose |
|---|---|---|
| `bank_http_requests_total` | Counter | Total HTTP requests |
| `bank_http_request_duration_seconds` | Histogram | HTTP latency |
| `bank_active_requests` | Gauge | Concurrent requests |
| `bank_transactions_total` | Counter | Transaction outcomes |
| `bank_database_connections_active` | Gauge | Simulated active database connections |
| `bank_database_connections_max` | Gauge | Simulated database capacity |
| `bank_database_query_duration_seconds` | Histogram | Simulated database latency |
| `bank_queue_depth` | Gauge | Simulated pending work |

No real customer data or financial transactions will be involved.

---

## 139. Create Python Dependencies

```bash
cd ~/prometheus-lab/banking-app

nano requirements.txt
```

Add:

```text
Flask>=3.1,<4
prometheus-client>=0.21,<1
gunicorn>=23,<24
```

These are example compatibility ranges. Resolve and lock tested dependency versions before using the application for repeatable training or production.

---

## 140. Create the Banking Application

```bash
nano app.py
```

Add:

```python
import os
import random
import time

from flask import Flask, Response, g, jsonify, request
from prometheus_client import (
    CONTENT_TYPE_LATEST,
    Counter,
    Gauge,
    Histogram,
    generate_latest,
)

app = Flask(__name__)

SERVICE = "banking-api"

ERROR_RATE = float(os.getenv("ERROR_RATE", "0"))
APP_DELAY = float(os.getenv("APP_DELAY", "0"))
DB_DELAY = float(os.getenv("DB_DELAY", "0.05"))
DB_ACTIVE = int(os.getenv("DB_ACTIVE", "2"))
DB_MAX = int(os.getenv("DB_MAX", "20"))
QUEUE_DEPTH = int(os.getenv("QUEUE_DEPTH", "0"))

BUCKETS = (
    0.01,
    0.025,
    0.05,
    0.1,
    0.25,
    0.5,
    1,
    2,
    5,
    10,
)

HTTP_REQUESTS = Counter(
    "bank_http_requests_total",
    "Total HTTP requests",
    ["service", "method", "endpoint", "status"],
)

HTTP_DURATION = Histogram(
    "bank_http_request_duration_seconds",
    "HTTP request duration in seconds",
    ["service", "endpoint"],
    buckets=BUCKETS,
)

ACTIVE_REQUESTS = Gauge(
    "bank_active_requests",
    "Current active application requests",
    ["service"],
)

TRANSACTIONS = Counter(
    "bank_transactions_total",
    "Total simulated banking transactions",
    ["service", "status", "reason"],
)

DB_CONNECTIONS_ACTIVE = Gauge(
    "bank_database_connections_active",
    "Simulated active database connections",
    ["service"],
)

DB_CONNECTIONS_MAX = Gauge(
    "bank_database_connections_max",
    "Simulated database connection limit",
    ["service"],
)

DB_QUERY_DURATION = Histogram(
    "bank_database_query_duration_seconds",
    "Simulated database query duration",
    ["service"],
    buckets=BUCKETS,
)

QUEUE = Gauge(
    "bank_queue_depth",
    "Simulated pending work",
    ["service"],
)

ACTIVE_REQUESTS.labels(service=SERVICE).set(0)

DB_CONNECTIONS_ACTIVE.labels(
    service=SERVICE
).set(DB_ACTIVE)

DB_CONNECTIONS_MAX.labels(
    service=SERVICE
).set(DB_MAX)

QUEUE.labels(service=SERVICE).set(QUEUE_DEPTH)


@app.before_request
def before_request():
    if request.path == "/metrics":
        return

    g.started_at = time.perf_counter()
    g.instrumented = True

    ACTIVE_REQUESTS.labels(service=SERVICE).inc()


@app.after_request
def after_request(response):
    if not getattr(g, "instrumented", False):
        return response

    duration = time.perf_counter() - g.started_at

    endpoint = (
        request.url_rule.rule
        if request.url_rule
        else "unmatched"
    )

    HTTP_REQUESTS.labels(
        service=SERVICE,
        method=request.method,
        endpoint=endpoint,
        status=str(response.status_code),
    ).inc()

    HTTP_DURATION.labels(
        service=SERVICE,
        endpoint=endpoint,
    ).observe(duration)

    return response


@app.teardown_request
def teardown_request(error):
    if getattr(g, "instrumented", False):
        ACTIVE_REQUESTS.labels(service=SERVICE).dec()
        g.instrumented = False


@app.get("/health")
def health():
    return jsonify(status="healthy")


@app.get("/ready")
def ready():
    if DB_ACTIVE >= DB_MAX:
        return jsonify(status="not_ready"), 503

    return jsonify(status="ready")


@app.get("/accounts")
def accounts():
    time.sleep(APP_DELAY)

    return jsonify(
        service=SERVICE,
        status="success",
        account_type="demo",
    )


@app.post("/payment")
def payment():
    time.sleep(APP_DELAY)

    if DB_ACTIVE >= DB_MAX:
        TRANSACTIONS.labels(
            service=SERVICE,
            status="failed",
            reason="database_pool_exhausted",
        ).inc()

        return jsonify(
            status="failed",
            reason="database_pool_exhausted",
        ), 503

    with DB_QUERY_DURATION.labels(
        service=SERVICE
    ).time():
        time.sleep(DB_DELAY)

    if random.random() < ERROR_RATE:
        TRANSACTIONS.labels(
            service=SERVICE,
            status="failed",
            reason="database_timeout",
        ).inc()

        return jsonify(
            status="failed",
            reason="database_timeout",
        ), 503

    TRANSACTIONS.labels(
        service=SERVICE,
        status="success",
        reason="none",
    ).inc()

    return jsonify(
        status="success",
        message="Simulated payment completed",
    )


@app.get("/metrics")
def metrics():
    return Response(
        generate_latest(),
        content_type=CONTENT_TYPE_LATEST,
    )
```

---

## 141. Understand the Instrumentation Code

### Counter

```python
HTTP_REQUESTS.labels(
    service=SERVICE,
    method=request.method,
    endpoint=endpoint,
    status=str(response.status_code),
).inc()
```

Every completed HTTP request increases the appropriate counter.

### Gauge

```python
ACTIVE_REQUESTS.labels(service=SERVICE).inc()
```

Increase active requests when processing begins.

```python
ACTIVE_REQUESTS.labels(service=SERVICE).dec()
```

Decrease when processing ends.

### Histogram

```python
HTTP_DURATION.labels(
    service=SERVICE,
    endpoint=endpoint,
).observe(duration)
```

Record the duration in the appropriate histogram distribution.

### Automatic timing

```python
with DB_QUERY_DURATION.labels(
    service=SERVICE
).time():
    time.sleep(DB_DELAY)
```

The client library measures the elapsed time inside the context manager.

---

## 142. Why Normalize Endpoint Labels?

The application uses:

```python
request.url_rule.rule
```

Instead of:

```python
request.path
```

Suppose an application has:

```text
/accounts/1001

/accounts/1002

/accounts/1003
```

Using the raw request path could create a separate series for every account.

A normalized route would use:

```text
/accounts/<account_id>
```

This prevents unnecessary cardinality and avoids putting customer identifiers into monitoring labels.

---

## 143. Create Dockerfile

```bash
nano Dockerfile
```

Add:

```dockerfile
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir \
    -r requirements.txt

RUN useradd \
    --uid 10001 \
    --create-home \
    appuser

COPY --chown=10001:10001 app.py .

USER 10001:10001

EXPOSE 8000

CMD ["gunicorn", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "1", \
     "--threads", "8", \
     "--access-logfile", "-", \
     "app:app"]
```

### Why use one worker?

The Python Prometheus client normally maintains metric state within each process.

Multiple Gunicorn workers require appropriate multiprocess metric configuration.

For this lab, one worker with multiple threads keeps metric collection consistent and allows concurrent requests.

---

## 144. Add the Application to Docker Compose

Return to the main directory:

```bash
cd ~/prometheus-lab

nano compose.yaml
```

Add the following service under `services`:

```yaml
  banking-app:
    build: ./banking-app
    container_name: banking-app
    restart: unless-stopped

    environment:
      ERROR_RATE: "${ERROR_RATE:-0}"
      APP_DELAY: "${APP_DELAY:-0}"
      DB_DELAY: "${DB_DELAY:-0.05}"
      DB_ACTIVE: "${DB_ACTIVE:-2}"
      DB_MAX: "${DB_MAX:-20}"
      QUEUE_DEPTH: "${QUEUE_DEPTH:-0}"

    ports:
      - "127.0.0.1:8000:8000"

    networks:
      - monitoring
```

Start:

```bash
docker compose up -d --build banking-app
```

Test:

```bash
curl http://127.0.0.1:8000/health
```

```bash
curl http://127.0.0.1:8000/accounts
```

```bash
curl -X POST http://127.0.0.1:8000/payment
```

---

## 145. Inspect Application Metrics

```bash
curl -s http://127.0.0.1:8000/metrics
```

Filter custom metrics:

```bash
curl -s http://127.0.0.1:8000/metrics \
  | grep '^bank_'
```

Example:

```text
bank_http_requests_total{
  endpoint="/payment",
  method="POST",
  service="banking-api",
  status="200"
} 1
```

The endpoint also exposes metric metadata.

```text
# HELP bank_http_requests_total Total HTTP requests

# TYPE bank_http_requests_total counter
```

| Field | Meaning |
|---|---|
| `HELP` | Metric description |
| `TYPE` | Metric type |
| Sample line | Labels and current value |

---

## 146. Configure Prometheus to Scrape the Application

Edit:

```bash
nano prometheus/prometheus.yml
```

Add under `scrape_configs`:

```yaml
  - job_name: banking-app
    metrics_path: /metrics

    static_configs:
      - targets:
          - banking-app:8000
```

Validate:

```bash
docker compose exec prometheus \
  promtool check config \
  /etc/prometheus/prometheus.yml
```

Reload using the supported SIGHUP signal:

```bash
docker kill --signal=SIGHUP prometheus
```

Verify:

```promql
up{job="banking-app"}
```

Expected:

```text
1
```

---

## 147. Generate Application Traffic

Create a background load generator using a shell loop.

```bash
while true; do
  curl -s -o /dev/null \
    http://127.0.0.1:8000/accounts

  curl -s -o /dev/null \
    -X POST \
    http://127.0.0.1:8000/payment

  sleep 0.2
done
```

Run it in a separate SSH terminal.

Press `Ctrl+C` to stop.

Allow Prometheus to collect several scrapes before querying rates.

---

# Part 20 — Application Monitoring Using PromQL

## 148. Requests Per Second

```promql
sum(
  rate(bank_http_requests_total[5m])
)
```

---

## 149. Requests Per Second Per Endpoint

```promql
sum by (endpoint) (
  rate(bank_http_requests_total[5m])
)
```

---

## 150. Requests Per Minute

```promql
60 *
sum(
  rate(bank_http_requests_total[5m])
)
```

This converts the average per-second rate into an equivalent per-minute rate.

---

## 151. Total Requests During the Last Hour

```promql
sum(
  increase(bank_http_requests_total[1h])
)
```

---

## 152. HTTP Status Code Distribution

```promql
sum by (status) (
  rate(bank_http_requests_total[5m])
)
```

---

## 153. Payment Failure Rate

```promql
100 *
(
  sum(
    rate(bank_transactions_total{status="failed"}[5m])
  )
  or vector(0)
)
/
sum(
  rate(bank_transactions_total[5m])
)
```

This calculates the proportion of simulated transactions that failed.

---

## 154. Transaction Failure Categories

```promql
sum by (reason) (
  rate(
    bank_transactions_total{
      status="failed"
    }[5m]
  )
)
```

Example:

```text
database_timeout:          2.5 failures/sec

database_pool_exhausted:   1.0 failures/sec
```

This helps distinguish failure causes.

---

## 155. Payment Success Rate

```promql
100 *
(
  sum(
    rate(bank_transactions_total{status="success"}[5m])
  )
  or vector(0)
)
/
sum(
  rate(bank_transactions_total[5m])
)
```

This is a business-level metric, not simply an infrastructure metric.

---

## 156. Payment P99 Latency

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(
      bank_http_request_duration_seconds_bucket{
        endpoint="/payment"
      }[5m]
    )
  )
)
```

---

## 157. Active Requests

```promql
bank_active_requests
```

Peak active requests during the last hour:

```promql
max_over_time(bank_active_requests[1h])
```

---

## 158. Database Connection Pool Utilization

```promql
100 *
bank_database_connections_active
/
bank_database_connections_max
```

Example:

```text
Active connections: 18

Maximum connections: 20

Utilization: 90%
```

---

## 159. Database Query P95 Latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(
      bank_database_query_duration_seconds_bucket[5m]
    )
  )
)
```

Compare this with application latency to determine whether the simulated database dependency is contributing to slow responses.

---

## 160. Queue Depth

```promql
bank_queue_depth
```

Average queue depth:

```promql
avg_over_time(bank_queue_depth[5m])
```

Queue growth trend:

```promql
deriv(bank_queue_depth[10m])
```

A growing queue can indicate that incoming work exceeds processing capacity.

---

# Part 21 — Blackbox Exporter and Availability Monitoring

## 161. Why Do We Need Blackbox Exporter?

Consider:

```promql
up{job="banking-app"} == 1
```

Prometheus can successfully scrape the application.

However:

```text
/payment → HTTP 503

/metrics → HTTP 200
```

The scrape target is healthy, but the business functionality is failing.

Blackbox Exporter allows Prometheus to actively test endpoints.

```text
Prometheus
     |
Blackbox Exporter
     |
HTTP / TCP / DNS Probe
     |
Application
```

---

## 162. Configure Blackbox Exporter

Create:

```bash
cd ~/prometheus-lab

nano blackbox/blackbox.yml
```

Add:

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s

    http:
      method: GET
      preferred_ip_protocol: ip4

  tcp_connect:
    prober: tcp
    timeout: 5s
```

Add to Compose under `services`:

```yaml
  blackbox-exporter:
    image: prom/blackbox-exporter:v0.27.0
    container_name: blackbox-exporter
    restart: unless-stopped

    volumes:
      - ./blackbox/blackbox.yml:/etc/blackbox_exporter/config.yml:ro

    command:
      - "--config.file=/etc/blackbox_exporter/config.yml"

    networks:
      - monitoring
```

Start:

```bash
docker compose up -d blackbox-exporter
```

---

## 163. Configure Blackbox Scraping

Add to `prometheus/prometheus.yml` under `scrape_configs`:

```yaml
  - job_name: banking-probe
    metrics_path: /probe

    params:
      module:
        - http_2xx

    static_configs:
      - targets:
          - http://banking-app:8000/health
          - http://banking-app:8000/ready

    relabel_configs:
      - source_labels:
          - __address__
        target_label: __param_target

      - source_labels:
          - __param_target
        target_label: instance

      - target_label: __address__
        replacement: blackbox-exporter:9115
```

Validate and reload:

```bash
docker compose exec prometheus \
  promtool check config \
  /etc/prometheus/prometheus.yml

docker kill --signal=SIGHUP prometheus
```

---

## 164. Understanding Blackbox Relabeling

Initially:

```text
__address__ = http://banking-app:8000/ready
```

The first relabeling rule copies this into:

```text
__param_target
```

Prometheus then passes it as a query parameter.

The final rule changes the actual scrape destination to:

```text
blackbox-exporter:9115
```

The resulting request is conceptually:

```text
Blackbox Exporter /probe

module=http_2xx

target=http://banking-app:8000/ready
```

Blackbox Exporter performs the HTTP request and returns probe measurements.

---

## 165. Blackbox PromQL Queries

| Query | Purpose |
|---|---|
| `probe_success` | Probe success or failure |
| `probe_duration_seconds` | Total probe duration |
| `probe_http_status_code` | HTTP response status |
| `probe_dns_lookup_time_seconds` | DNS lookup duration |
| `probe_http_duration_seconds` | HTTP request phase duration |
| `probe_ssl_earliest_cert_expiry` | Earliest observed certificate expiry |

Failed probes:

```promql
probe_success == 0
```

Certificate expiration in days for HTTPS targets exposing the metric:

```promql
(
  probe_ssl_earliest_cert_expiry - time()
) / 86400
```

---

## 166. `up` vs `probe_success`

| Metric | Meaning |
|---|---|
| `up` | Prometheus successfully collected the scrape response |
| `probe_success` | The actual configured external probe succeeded |

It is possible to have:

```text
up{job="banking-probe"} = 1

probe_success = 0
```

This means Prometheus successfully contacted Blackbox Exporter, but the exporter reported that the target probe failed.

---

# Part 22 — Recording Rules

## 167. What Is a Recording Rule?

Suppose a dashboard repeatedly executes:

```promql
sum by (service) (
  rate(bank_http_requests_total[5m])
)
```

Instead of recalculating the expression every time a dashboard loads, Prometheus can evaluate it periodically and store the result as another metric.

```text
Raw Metrics
     |
Recording Rule
     |
Precomputed Metric
     |
Dashboard / Alert / Query
```

---

## 168. Create Recording Rules

```bash
nano prometheus/rules/recording.yml
```

Add:

```yaml
groups:
  - name: banking-recording-rules

    interval: 15s

    rules:
      - record: service:bank_http_requests:rate5m
        expr: |
          sum by (service) (
            rate(bank_http_requests_total[5m])
          )

      - record: service:bank_http_errors:rate5m
        expr: |
          sum by (service) (
            rate(
              bank_http_requests_total{
                status=~"5.."
              }[5m]
            )
          )

      - record: service:bank_http_request_duration:p99_5m
        expr: |
          histogram_quantile(
            0.99,
            sum by (service, le) (
              rate(
                bank_http_request_duration_seconds_bucket[5m]
              )
            )
          )
```

Add to the top level of `prometheus.yml`:

```yaml
rule_files:
  - /etc/prometheus/rules/*.yml
```

Validate:

```bash
docker compose exec prometheus \
  promtool check rules \
  /etc/prometheus/rules/recording.yml
```

Reload:

```bash
docker kill --signal=SIGHUP prometheus
```

Query:

```promql
service:bank_http_requests:rate5m
```

Recording rules are not retroactively calculated for historical periods before the rule was created.

---

## 169. Recording Rule Naming Convention

A common convention is:

```text
level:metric:operations
```

Example:

```text
service:bank_http_requests:rate5m
```

| Component | Meaning |
|---|---|
| `service` | Aggregation level |
| `bank_http_requests` | Original measurement |
| `rate5m` | Applied operation |

Recording rules improve query performance and consistency but also create additional stored time series.

---

# Part 23 — Alerting Rules

## 170. What Is an Alerting Rule?

An alerting rule evaluates a PromQL expression and generates an alert when matching conditions are satisfied.

Example:

```promql
up == 0
```

Instead of continuously checking this expression manually, Prometheus evaluates it automatically.

---

## 171. Alert Lifecycle

```text
Inactive
    |
Condition Becomes True
    |
Pending
    |
Condition Remains True
    |
Firing
    |
Condition Becomes False
    |
Resolved / Inactive
```

| State | Meaning |
|---|---|
| Inactive | Alert condition is not currently satisfied |
| Pending | Condition is satisfied but required duration has not elapsed |
| Firing | Alert condition has satisfied the required duration |
| Resolved | Previously firing alert is no longer active |

---

## 172. Create Alerting Rules

```bash
nano prometheus/rules/alerts.yml
```

Add:

```yaml
groups:
  - name: infrastructure-alerts

    rules:
      - alert: TargetDown

        expr: up == 0

        for: 1m

        labels:
          severity: critical

        annotations:
          summary: "Monitoring target is down"

          description: >
            Target {{ $labels.instance }}
            in job {{ $labels.job }}
            has failed scraping for one minute.

      - alert: HighCPUUsage

        expr: |
          100 * (
            1 -
            avg by (instance) (
              rate(
                node_cpu_seconds_total{
                  mode="idle"
                }[1m]
              )
            )
          ) > 80

        for: 1m

        labels:
          severity: warning

        annotations:
          summary: "High CPU utilization"

          description: >
            Instance {{ $labels.instance }}
            has CPU utilization of
            {{ printf "%.2f" $value }} percent.

      - alert: HighMemoryUsage

        expr: |
          100 * (
            1 -
            node_memory_MemAvailable_bytes
            /
            node_memory_MemTotal_bytes
          ) > 85

        for: 2m

        labels:
          severity: warning

        annotations:
          summary: "High memory utilization"

  - name: banking-alerts

    rules:
      - alert: HighPaymentErrorRate

        expr: |
          (
            100 *
            (
              sum(
                rate(
                  bank_transactions_total{
                    status="failed"
                  }[1m]
                )
              )
              or vector(0)
            )
            /
            sum(
              rate(bank_transactions_total[1m])
            )
          ) > 10
          and
          sum(
            rate(bank_transactions_total[1m])
          ) > 0.5

        for: 1m

        labels:
          severity: critical

        annotations:
          summary: "High payment failure rate"

          description: >
            More than 10 percent of simulated
            payments are failing.

      - alert: HighPaymentLatency

        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (
              rate(
                bank_http_request_duration_seconds_bucket{
                  endpoint="/payment"
                }[1m]
              )
            )
          ) > 1

        for: 1m

        labels:
          severity: warning

        annotations:
          summary: "High payment API latency"

      - alert: DatabasePoolExhaustion

        expr: |
          bank_database_connections_active
          /
          bank_database_connections_max
          >= 0.9

        for: 1m

        labels:
          severity: critical

        annotations:
          summary: "Database connection pool near exhaustion"

      - alert: ApplicationProbeFailed

        expr: probe_success == 0

        for: 1m

        labels:
          severity: critical

        annotations:
          summary: "Application probe failed"

          description: >
            Probe target {{ $labels.instance }}
            is unavailable.
```

Validate:

```bash
docker compose exec prometheus \
  promtool check rules \
  /etc/prometheus/rules/alerts.yml
```

Reload:

```bash
docker kill --signal=SIGHUP prometheus
```

Open the Prometheus Alerts section.

---

## 173. Alert Rule Configuration Explanation

| Field | Purpose |
|---|---|
| `alert` | Alert name |
| `expr` | PromQL expression |
| `for` | Required continuous duration |
| `labels` | Classification and routing metadata |
| `annotations` | Human-readable incident information |
| `$labels` | Labels associated with the alert |
| `$value` | Evaluated expression value |

The short windows and alert durations in this lab are intentionally selected for classroom demonstrations. Production alert durations should be designed around reliability objectives and acceptable alert noise.

---

## 174. Why Use `for`?

Suppose CPU briefly reaches 90% for five seconds.

Without an appropriate alert duration, an alert might fire for a harmless spike.

```yaml
for: 5m
```

Requires the condition to remain active for five minutes across rule evaluations.

This reduces unnecessary alerts.

However, critical customer-facing failures may require faster detection than ordinary resource warnings.

---

## 175. `keep_firing_for`

An alert can optionally remain firing for a configured period after its expression stops matching.

```yaml
keep_firing_for: 5m
```

This can help reduce alert flapping and false resolutions during brief data gaps.

It should be configured carefully because it also delays resolution.

---

## 176. Query Alerts Using PromQL

```promql
ALERTS
```

Firing alerts:

```promql
ALERTS{alertstate="firing"}
```

Pending alerts:

```promql
ALERTS{alertstate="pending"}
```

Critical alerts:

```promql
ALERTS{
  alertstate="firing",
  severity="critical"
}
```

---

# Part 24 — Alertmanager

## 177. Prometheus vs Alertmanager

Prometheus evaluates alert conditions.

Alertmanager handles alert notification processing.

```text
Prometheus
     |
Alert Firing
     |
Alertmanager
     |
Grouping / Routing / Deduplication
     |
Email / Slack / Webhook / Pager
```

| Prometheus | Alertmanager |
|---|---|
| Collects metrics | Receives alerts |
| Executes PromQL | Routes notifications |
| Evaluates alert rules | Groups related alerts |
| Determines firing state | Manages silences |
| Stores monitoring samples | Applies inhibition rules |

---

## 178. Install Alertmanager

Create:

```bash
nano alertmanager/alertmanager.yml
```

Add:

```yaml
route:
  receiver: training-receiver

  group_by:
    - alertname
    - job

  group_wait: 10s

  group_interval: 30s

  repeat_interval: 1h

receivers:
  - name: training-receiver
```

This receiver intentionally has no external notification integration. It allows us to demonstrate alert processing and the Alertmanager interface without configuring email or Slack credentials.

Add under Compose `services`:

```yaml
  alertmanager:
    image: prom/alertmanager:v0.28.1
    container_name: alertmanager
    restart: unless-stopped

    ports:
      - "127.0.0.1:9093:9093"

    volumes:
      - ./alertmanager:/etc/alertmanager:ro
      - alertmanager-data:/alertmanager

    command:
      - "--config.file=/etc/alertmanager/alertmanager.yml"
      - "--storage.path=/alertmanager"

    networks:
      - monitoring
```

Add under the existing top-level `volumes` section:

```yaml
  alertmanager-data:
```

Start:

```bash
docker compose up -d alertmanager
```

---

## 179. Connect Prometheus to Alertmanager

Add to the top level of `prometheus.yml`:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093
```

Validate and reload:

```bash
docker compose exec prometheus \
  promtool check config \
  /etc/prometheus/prometheus.yml

docker kill --signal=SIGHUP prometheus
```

Access Alertmanager using SSH forwarding:

```bash
ssh -i your-key.pem \
  -L 9090:127.0.0.1:9090 \
  -L 9093:127.0.0.1:9093 \
  ubuntu@EC2_PUBLIC_IP
```

Open:

```text
http://localhost:9093
```

---

## 180. Alertmanager Grouping

Suppose 50 application instances become unavailable.

Without grouping:

```text
50 separate notifications
```

With grouping:

```text
One grouped notification
containing multiple affected instances
```

Configuration:

```yaml
group_by:
  - alertname
  - job
```

---

## 181. Alertmanager Timing Parameters

| Parameter | Purpose |
|---|---|
| `group_wait` | Wait before sending the first grouped notification |
| `group_interval` | Minimum interval before notifying about changes to a group |
| `repeat_interval` | Frequency of repeated notifications for ongoing alerts |

These settings are independent of the Prometheus alert rule's `for` duration.

---

## 182. Silences

Suppose planned maintenance requires restarting an application.

A silence temporarily suppresses notifications matching selected alert labels.

```text
Maintenance Window
        |
Matching Alerts
        |
Notifications Silenced
```

Silences do not stop Prometheus from collecting metrics or evaluating alert rules.

---

## 183. Inhibition Rules

Suppose a Kubernetes node becomes unavailable.

It could generate:

```text
NodeDown

ApplicationDown

PodUnavailable

DatabaseExporterDown
```

A higher-level incident may make some lower-level notifications redundant.

An inhibition rule can suppress selected notifications while a related higher-priority alert is firing.

This reduces alert fatigue.

---

# Part 25 — SRE Monitoring Principles

## 184. The Four Golden Signals

| Signal | Question answered | Example |
|---|---|---|
| Latency | How long do requests take? | P95 response time |
| Traffic | How much work is arriving? | Requests per second |
| Errors | How often does work fail? | HTTP 5xx rate |
| Saturation | How close are resources to their limits? | Database pool utilization |

These signals provide a strong starting point for monitoring customer-facing services.

---

## 185. RED Method

RED stands for:

```text
Rate

Errors

Duration
```

Suitable for request-driven microservices.

### Rate

```promql
sum(rate(bank_http_requests_total[5m]))
```

### Errors

```promql
sum(
  rate(bank_http_requests_total{status=~"5.."}[5m])
)
```

### Duration

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(bank_http_request_duration_seconds_bucket[5m])
  )
)
```

---

## 186. USE Method

USE stands for:

```text
Utilization

Saturation

Errors
```

Suitable for infrastructure resources.

| Resource | Utilization | Saturation | Errors |
|---|---|---|---|
| CPU | CPU usage | Runnable work/load | Hardware or execution-related errors |
| Memory | Used memory | Memory pressure, swap activity | OOM events |
| Disk | Busy time | Queue and latency | I/O errors |
| Network | Throughput relative to capacity | Queue and drops | Interface errors |
| Database | Active connections | Waiting requests | Connection failures |

RED is useful for services, while USE is useful for underlying resources.

---

# Part 26 — SLI, SLO, SLA and Error Budgets

## 187. Service Level Indicator — SLI

An SLI is a quantitative measurement of service behavior.

Examples:

```text
Successful payment percentage

HTTP request availability

Percentage of requests completed within 500 ms
```

Payment success SLI:

```promql
100 *
(
  sum(
    increase(
      bank_transactions_total{status="success"}[30d]
    )
  )
  or vector(0)
)
/
sum(
  increase(bank_transactions_total[30d])
)
```

---

## 188. Service Level Objective — SLO

An SLO defines the desired reliability target.

Example:

```text
99.9% of payment requests should succeed
over a rolling 30-day period.
```

Another example:

```text
95% of payment requests should complete
within 500 milliseconds.
```

---

## 189. Service Level Agreement — SLA

An SLA is an agreement defining service commitments, potentially including consequences when commitments are not met.

| Concept | Example |
|---|---|
| SLI | Measured availability: 99.95% |
| SLO | Internal target: 99.9% |
| SLA | Contractual commitment: 99.5% |

---

## 190. Error Budget

For a 99.9% success SLO:

```text
Allowed failure percentage:

100% - 99.9% = 0.1%
```

Suppose the application receives one million requests.

```text
1,000,000 × 0.001

= 1,000 allowed failed requests
```

This is a request-based error budget.

For a time-based availability objective over 30 days:

| Availability objective | Allowed downtime |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19.2 seconds |
| 99.999% | 25.92 seconds |

Request-based and time-based error budgets should not be treated as interchangeable.

---

## 191. Error Budget Burn Rate

Suppose:

```text
Allowed error ratio: 0.001

Current error ratio: 0.01
```

Burn rate:

```text
0.01 / 0.001 = 10
```

The application is consuming its error budget at ten times the sustainable rate.

PromQL:

```promql
(
  (
    sum(
      rate(bank_transactions_total{status="failed"}[5m])
    )
    or vector(0)
  )
  /
  sum(
    rate(bank_transactions_total[5m])
  )
)
/
0.001
```

| Burn rate | Interpretation |
|---|---|
| 0 | No observed budget consumption |
| 1 | Sustainable average consumption |
| 2 | Twice the sustainable rate |
| 10 | Rapid error budget consumption |
| 100 | Severe reliability degradation |

---

## 192. Multi-Window Burn Rate Alerting

A short window detects incidents quickly.

A longer window helps confirm sustained impact.

For a 30-day SLO, an illustrative fast-burn alert can require:

```text
1-hour burn rate > 14.4

AND

5-minute burn rate > 14.4
```

This is more reliability-focused than alerting whenever CPU utilization exceeds a fixed threshold.

Production SRE alerting should prioritize actual customer impact and error budget consumption.

---

# Part 27 — Prometheus Service Discovery

## 193. Static Configuration

```yaml
static_configs:
  - targets:
      - 172.31.10.11:9100
      - 172.31.10.12:9100
```

Suitable for small, stable environments.

The problem arises when instances are dynamically created and terminated.

---

## 194. File-Based Service Discovery

```yaml
scrape_configs:
  - job_name: dynamic-linux

    file_sd_configs:
      - files:
          - /etc/prometheus/targets/*.json
```

Example target file:

```json
[
  {
    "targets": [
      "172.31.10.11:9100",
      "172.31.10.12:9100"
    ],
    "labels": {
      "environment": "training"
    }
  }
]
```

Terraform or Ansible can generate target files when infrastructure changes.

Prometheus watches supported file-based discovery configurations for updates.

---

## 195. AWS EC2 Service Discovery

```yaml
scrape_configs:
  - job_name: aws-ec2

    ec2_sd_configs:
      - region: us-east-1
        port: 9100

    relabel_configs:
      - source_labels:
          - __meta_ec2_tag_Monitoring
        regex: enabled
        action: keep

      - source_labels:
          - __meta_ec2_tag_Name
        target_label: server_name
```

Prometheus can discover EC2 instances using AWS APIs.

It requires appropriate AWS credentials or an IAM role, network access and EC2 discovery permissions.

A suitable instance tag could be:

```text
Monitoring = enabled
```

For your restricted participant IAM environment, a trainer-provided least-privilege role may be necessary.

---

## 196. Relabeling

Relabeling allows Prometheus to modify or filter target labels.

| Action | Purpose |
|---|---|
| `keep` | Retain matching targets or samples |
| `drop` | Remove matching targets or samples |
| `replace` | Create or modify labels |
| `labeldrop` | Remove selected labels |
| `labelkeep` | Retain selected labels |
| `hashmod` | Calculate hash-based grouping or sharding |

There are different relabeling stages.

| Configuration | Stage |
|---|---|
| `relabel_configs` | Before scraping a target |
| `metric_relabel_configs` | Before ingesting scraped samples |
| `write_relabel_configs` | Before remote writing |
| `alert_relabel_configs` | Before sending alerts |

Metric relabeling can reduce unnecessary ingestion, but removing labels carelessly can create conflicting time series.

---

# Part 28 — Docker Monitoring

## 197. Node Exporter vs cAdvisor

| Node Exporter | cAdvisor |
|---|---|
| Host CPU utilization | Container CPU utilization |
| Host memory utilization | Container memory utilization |
| Host filesystem usage | Container filesystem metrics |
| Host network statistics | Container network statistics |
| Linux infrastructure | Container resource consumption |

```text
EC2 Instance
     |
Node Exporter
     |
Host Metrics

Docker Containers
     |
cAdvisor
     |
Container Metrics
```

---

## 198. Common Container Metrics

```text
container_cpu_usage_seconds_total

container_memory_working_set_bytes

container_memory_usage_bytes

container_fs_usage_bytes

container_network_receive_bytes_total

container_network_transmit_bytes_total

container_cpu_cfs_throttled_seconds_total
```

Availability and labels depend on the cAdvisor version, container runtime and cgroup configuration.

---

## 199. Container CPU Usage

```promql
sum by (name) (
  rate(
    container_cpu_usage_seconds_total{
      name!=""
    }[5m]
  )
)
```

Result represents CPU cores consumed.

```text
0.5 = half of one CPU core

1.0 = one CPU core

2.0 = two CPU cores
```

Multiplying by 100 expresses usage as a percentage of one CPU core, not necessarily the entire host capacity.

---

## 200. Container Memory Usage

```promql
container_memory_working_set_bytes / 1024^2
```

Returns working-set memory in MiB.

Working-set memory is a useful approximation but does not perfectly represent all unreclaimable memory.

---

## 201. Container CPU Throttling

```promql
100 *
sum by (name) (
  rate(container_cpu_cfs_throttled_periods_total[5m])
)
/
sum by (name) (
  rate(container_cpu_cfs_periods_total[5m])
)
```

This calculates the percentage of observed CPU enforcement periods in which throttling occurred.

It is not the percentage of CPU execution time lost.

High throttling can explain application latency even when the host has available CPU capacity.

---

# Part 29 — Kubernetes Monitoring

## 202. Kubernetes Monitoring Architecture

```text
Kubernetes Cluster
       |
       |-- Node Exporter
       |      Linux infrastructure
       |
       |-- Kubelet / cAdvisor
       |      Container resources
       |
       |-- kube-state-metrics
       |      Kubernetes object state
       |
       |-- API Server Metrics
       |      Control-plane behavior
       |
       |-- etcd Metrics
       |      Database and cluster state
       |
       |-- Application /metrics
       |      Business and API metrics
       |
       v
Prometheus
```

---

## 203. Metrics Server vs Prometheus

| Metrics Server | Prometheus |
|---|---|
| Provides resource metrics API | General monitoring system |
| Used by `kubectl top` | Used by PromQL |
| Used by resource-based HPA | Supports monitoring and alerting |
| Limited short-term resource data | Historical time-series storage |
| Primarily CPU and memory | Infrastructure and application metrics |

Metrics Server is not a replacement for Prometheus.

Prometheus is also not automatically a replacement for the Kubernetes resource metrics API.

---

## 204. kube-state-metrics

kube-state-metrics observes Kubernetes API objects and exposes their state.

Example:

```text
Desired Deployment replicas: 3

Available replicas: 2
```

Metrics:

```text
kube_deployment_spec_replicas

kube_deployment_status_replicas_available
```

Find unavailable Deployment replicas:

```promql
kube_deployment_spec_replicas
-
kube_deployment_status_replicas_available
```

---

## 205. Kubernetes Pod Restarts

```promql
sum by (namespace, pod) (
  increase(
    kube_pod_container_status_restarts_total[15m]
  )
)
```

Find frequently restarting Pods:

```promql
sum by (namespace, pod) (
  increase(
    kube_pod_container_status_restarts_total[15m]
  )
) > 3
```

---

## 206. CrashLoopBackOff

```promql
kube_pod_container_status_waiting_reason{
  reason="CrashLoopBackOff"
} == 1
```

Troubleshoot using:

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

```bash
kubectl logs POD_NAME \
  -n NAMESPACE \
  --previous
```

---

## 207. OOMKilled Containers

```promql
kube_pod_container_status_last_terminated_reason{
  reason="OOMKilled"
} == 1
```

This metric describes the last termination reason. It does not by itself prove that a new OOM incident just occurred.

Correlate with restart counters, termination timestamps and Kubernetes events.

---

## 208. Kubernetes Node Readiness

```promql
kube_node_status_condition{
  condition="Ready",
  status="true"
} == 0
```

---

## 209. Pod CPU Usage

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

---

## 210. Pod Memory Usage

```promql
sum by (namespace, pod) (
  container_memory_working_set_bytes{
    container!="",
    container!="POD"
  }
) / 1024^2
```

---

## 211. Kubernetes Persistent Volume Usage

```promql
100 * (
  1 -
  kubelet_volume_stats_available_bytes
  /
  kubelet_volume_stats_capacity_bytes
)
```

This metric depends on the volume type and storage driver exposing supported volume statistics.

---

## 212. Prometheus Operator

Managing all Kubernetes monitoring targets manually becomes difficult.

Prometheus Operator introduces Kubernetes-native resources for configuring Prometheus.

| Resource | Purpose |
|---|---|
| Prometheus | Define managed Prometheus instances |
| Alertmanager | Define managed Alertmanager instances |
| ServiceMonitor | Discover monitoring targets through Services |
| PodMonitor | Discover Pods directly |
| PrometheusRule | Define recording and alerting rules |
| Probe | Configure black-box probing |
| ScrapeConfig | Define additional scrape configurations where supported |

---

## 213. ServiceMonitor Example

Assuming the Prometheus Operator CRDs and a compatible Prometheus instance already exist:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor

metadata:
  name: banking-monitor
  namespace: banking

spec:
  selector:
    matchLabels:
      app: banking-api

  endpoints:
    - port: metrics
      path: /metrics
      interval: 15s
```

Corresponding Service:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: banking-api
  namespace: banking

  labels:
    app: banking-api

spec:
  selector:
    app: banking-api

  ports:
    - name: metrics
      port: 8000
      targetPort: 8000
```

The ServiceMonitor selects the Service labels, and `port: metrics` references the named Service port.

The Prometheus instance must also be configured to select this ServiceMonitor and its namespace.

---

## 214. kube-prometheus-stack

A commonly used Helm chart bundles Kubernetes monitoring components.

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update
```

Inspect versions:

```bash
helm search repo \
  prometheus-community/kube-prometheus-stack \
  --versions | head
```

Example installation without Grafana:

```bash
helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.enabled=false \
  --set prometheus.prometheusSpec.retention=7d \
  --wait \
  --timeout=10m
```

For repeatable training, select a reviewed compatible chart version with `--version`.

On a small kubeadm cluster, inspect and reduce resource requirements before installing the complete stack.

```bash
kubectl get pods -n monitoring
```

```bash
kubectl get svc -n monitoring
```

Locate the Prometheus Service and use port forwarding:

```bash
kubectl port-forward \
  -n monitoring \
  svc/ACTUAL_PROMETHEUS_SERVICE_NAME \
  9090:9090
```

---

# Part 30 — Istio Monitoring Using Prometheus

## 215. Istio Metrics Architecture

```text
Application A
     |
Envoy Proxy A
     |
Network
     |
Envoy Proxy B
     |
Application B

Envoy Telemetry
     |
Prometheus
```

Istio provides service-to-service telemetry without requiring every application to independently implement the same HTTP monitoring logic.

---

## 216. Istio Request Rate

```promql
sum by (destination_workload) (
  rate(
    istio_requests_total{
      reporter="destination"
    }[5m]
  )
)
```

---

## 217. Istio HTTP Error Rate

```promql
100 *
sum by (destination_workload) (
  rate(
    istio_requests_total{
      reporter="destination",
      response_code=~"5.."
    }[5m]
  )
)
/
sum by (destination_workload) (
  rate(
    istio_requests_total{
      reporter="destination"
    }[5m]
  )
)
```

---

## 218. Istio P99 Latency

```promql
histogram_quantile(
  0.99,
  sum by (destination_workload, le) (
    rate(
      istio_request_duration_milliseconds_bucket{
        reporter="destination"
      }[5m]
    )
  )
)
```

The result is in milliseconds.

Use a consistent reporter perspective to avoid counting the same communication from both source and destination perspectives.

Some failures generated before a request reaches the destination may only be visible in source-side telemetry.

---

# Part 31 — Database Monitoring

## 219. Database Exporter Architecture

```text
Oracle / PostgreSQL / MySQL
            |
      Read-Only Monitoring
            |
       Database Exporter
            |
         /metrics
            |
        Prometheus
```

A database exporter generally connects using a restricted database identity and executes approved monitoring queries.

It should not require access to customer tables merely to monitor database health.

---

## 220. Important Database Measurements

| Metric category | What it helps diagnose |
|---|---|
| Active sessions | Concurrent database activity |
| Maximum connections | Connection capacity |
| Waiting sessions | Resource contention |
| Query latency | Slow database operations |
| Lock waits | Transaction blocking |
| Deadlocks | Conflicting transactions |
| Buffer cache | Memory and read behavior |
| Disk I/O | Storage performance |
| Tablespace utilization | Storage exhaustion |
| Replication lag | Replica freshness |
| Transaction rate | Database workload |
| Database availability | Connection or service failure |

---

## 221. Oracle Database Monitoring

Oracle exposes operational information through views such as:

```sql
SELECT resource_name,
       current_utilization,
       max_utilization,
       limit_value
FROM v$resource_limit
WHERE resource_name IN ('sessions', 'processes');
```

An Oracle exporter can expose selected results as Prometheus metrics.

```text
Oracle Dynamic Performance Views
              |
Approved SQL Monitoring Queries
              |
Oracle Exporter
              |
Prometheus
```

Actual metric names depend on the exporter and configured SQL collectors.

Use least-privilege access to approved views rather than granting unrestricted database administrator permissions.

---

## 222. Managed SQL Monitoring

| Cloud | Native monitoring | Prometheus integration options |
|---|---|---|
| AWS RDS/Aurora | CloudWatch and database monitoring features | CloudWatch exporters and database exporters |
| Azure SQL/PostgreSQL | Azure Monitor | Azure monitoring integrations and database exporters |
| Google Cloud SQL | Cloud Monitoring | Google Cloud integrations and database exporters |

Cloud-native monitoring can expose provider-level measurements that are unavailable from the database process itself.

For example, storage limits, burst credits, failover events and managed backup status.

---

# Part 32 — End-to-End Incident Simulation Labs

The following incidents use the Docker Compose banking application and Prometheus stack created earlier.

Perform one incident at a time and restore the baseline before continuing.

Keep the application load generator running in a separate terminal when testing application incidents.

---

## Incident 1 — Monitoring Target Down

### Scenario

Node Exporter becomes unavailable.

### Introduce the failure

```bash
docker compose stop node-exporter
```

### Detect

```promql
up{job="linux"}
```

Expected:

```text
0
```

Find failed targets:

```promql
up == 0
```

### Troubleshoot

```bash
docker compose ps -a
```

```bash
docker compose logs --tail=100 node-exporter
```

Inspect Prometheus Targets.

### Expected alert

```text
TargetDown
```

### Remediation

```bash
docker compose start node-exporter
```

Verify:

```promql
up{job="linux"} == 1
```

### Learning outcome

Understand the difference between a monitoring target failure and a complete infrastructure failure.

---

## Incident 2 — Incorrect Scrape Target Port

### Scenario

Prometheus is configured with the wrong Node Exporter port.

Edit:

```yaml
- job_name: linux
  static_configs:
    - targets:
        - node-exporter:9999
```

Reload:

```bash
docker kill --signal=SIGHUP prometheus
```

### Detect

```promql
up{job="linux"} == 0
```

### Troubleshoot

Inspect Prometheus Targets and the active configuration.

```bash
docker compose ps
```

```bash
docker compose logs --tail=100 prometheus
```

### Root cause

The monitoring target is running, but Prometheus is contacting the wrong port.

### Remediation

Restore:

```yaml
- node-exporter:9100
```

Reload and verify.

---

## Incident 3 — High CPU Utilization

### Scenario

An unexpected process consumes most CPU capacity.

### Introduce

```bash
stress-ng \
  --cpu 2 \
  --cpu-load 100 \
  --timeout 180s \
  --metrics-brief
```

| Flag | Purpose |
|---|---|
| `--cpu 2` | Start two CPU stress workers |
| `--cpu-load 100` | Request full CPU load |
| `--timeout 180s` | Stop automatically after three minutes |
| `--metrics-brief` | Display summary measurements |

### Detect

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[1m])
  )
)
```

### Troubleshoot

```bash
top
```

```bash
ps -eo pid,comm,%cpu,%mem \
  --sort=-%cpu | head
```

```bash
mpstat -P ALL 1 5
```

### Expected alert

```text
HighCPUUsage
```

### Recovery

The stress process stops automatically.

Observe CPU utilization returning to baseline.

---

## Incident 4 — High Memory Consumption

### Scenario

A process allocates a large amount of memory.

First check available memory:

```bash
free -h
```

For a t3.medium with sufficient available memory:

```bash
stress-ng \
  --vm 1 \
  --vm-bytes 512M \
  --vm-keep \
  --timeout 120s \
  --metrics-brief
```

### Detect

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

### Troubleshoot

```bash
free -h
```

```bash
vmstat 1 5
```

```bash
ps -eo pid,comm,%mem,rss \
  --sort=-rss | head
```

This controlled allocation may not reach the configured 85% alert threshold. It is intended to demonstrate memory changes without deliberately exhausting the EC2 instance.

Do not increase allocation until the host runs out of memory.

---

## Incident 5 — Increasing Disk Utilization

### Scenario

An application starts generating large temporary files.

Check available space:

```bash
df -h /
```

Create a bounded training file:

```bash
fallocate -l 512M /tmp/prometheus-disk-lab.img
```

### Detect

```promql
node_filesystem_avail_bytes{mountpoint="/"}
```

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{mountpoint="/"}
  /
  node_filesystem_size_bytes{mountpoint="/"}
)
```

### Troubleshoot

```bash
df -h /
```

```bash
du -h /tmp/prometheus-disk-lab.img
```

### Remediation

```bash
rm /tmp/prometheus-disk-lab.img
```

Do not deliberately fill the root filesystem on a shared training server.

---

## Incident 6 — Disk Inode Consumption

### Scenario

An application creates thousands of small temporary files.

```bash
mkdir -p /tmp/prometheus-inode-lab
```

```bash
for i in $(seq 1 5000); do
  touch "/tmp/prometheus-inode-lab/file-$i"
done
```

### Detect

```promql
node_filesystem_files_free{mountpoint="/"}
```

### Troubleshoot

```bash
df -i /
```

```bash
du --inodes -s /tmp/prometheus-inode-lab
```

### Remediation

```bash
rm -rf /tmp/prometheus-inode-lab
```

The bounded exercise demonstrates inode consumption without exhausting the filesystem.

---

## Incident 7 — Payment API Error Spike

### Scenario

A new application deployment introduces a 30% simulated payment failure rate.

### Introduce

```bash
ERROR_RATE=0.30 \
docker compose up -d \
  --force-recreate banking-app
```

### Detect

```promql
sum by (status) (
  rate(bank_http_requests_total[1m])
)
```

```promql
100 *
(
  sum(
    rate(bank_transactions_total{status="failed"}[1m])
  )
  or vector(0)
)
/
sum(
  rate(bank_transactions_total[1m])
)
```

### Investigate failure categories

```promql
sum by (reason) (
  rate(
    bank_transactions_total{
      status="failed"
    }[1m]
  )
)
```

### Expected alert

```text
HighPaymentErrorRate
```

### Remediation

```bash
docker compose up -d \
  --force-recreate banking-app
```

This restores the default environment settings, assuming no corresponding variables have been exported or configured in a `.env` file.

Observe the error rate decreasing as the evaluation window advances.

---

## Incident 8 — High Application Latency

### Scenario

Application processing becomes slow.

### Introduce

```bash
APP_DELAY=2 \
docker compose up -d \
  --force-recreate banking-app
```

### Detect

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(
      bank_http_request_duration_seconds_bucket{
        endpoint="/payment"
      }[1m]
    )
  )
)
```

### Compare database latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(
      bank_database_query_duration_seconds_bucket[1m]
    )
  )
)
```

### Observation

```text
Application latency: High

Database latency: Normal
```

### Root cause

The application processing layer is slow, rather than the simulated database dependency.

### Remediation

```bash
docker compose up -d \
  --force-recreate banking-app
```

---

## Incident 9 — Slow Database Queries

### Scenario

The database dependency becomes slow.

### Introduce

```bash
DB_DELAY=2 \
docker compose up -d \
  --force-recreate banking-app
```

### Detect application latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(
      bank_http_request_duration_seconds_bucket{
        endpoint="/payment"
      }[1m]
    )
  )
)
```

### Detect database latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(
      bank_database_query_duration_seconds_bucket[1m]
    )
  )
)
```

### Observation

```text
Payment latency: High

Database latency: High
```

### Production investigation

In a real Oracle environment, investigate database waits, locks, slow SQL, storage latency and connection pool behavior.

### Remediation

```bash
docker compose up -d \
  --force-recreate banking-app
```

---

## Incident 10 — Database Connection Pool Exhaustion

### Scenario

All database connections are occupied.

### Introduce

```bash
DB_ACTIVE=20 DB_MAX=20 \
docker compose up -d \
  --force-recreate banking-app
```

### Detect

```promql
100 *
bank_database_connections_active
/
bank_database_connections_max
```

Expected:

```text
100%
```

Test payment:

```bash
curl -i -X POST \
  http://127.0.0.1:8000/payment
```

Expected:

```text
HTTP/1.1 503 Service Unavailable
```

### Inspect transaction failures

```promql
sum by (reason) (
  rate(
    bank_transactions_total{
      status="failed"
    }[1m]
  )
)
```

### Expected alerts

```text
DatabasePoolExhaustion

HighPaymentErrorRate

ApplicationProbeFailed
```

The error-rate alert additionally requires sufficient generated transaction traffic.

### Remediation

```bash
docker compose up -d \
  --force-recreate banking-app
```

### SRE learning

Increasing database connection limits is not always the correct solution. The underlying cause could be connection leaks, slow queries, excessive concurrency or improperly sized connection pools.

---

## Incident 11 — Healthy Metrics Endpoint but Unhealthy Application

Repeat the database pool exhaustion scenario.

```bash
DB_ACTIVE=20 DB_MAX=20 \
docker compose up -d \
  --force-recreate banking-app
```

Compare:

```promql
up{job="banking-app"}
```

```promql
probe_success{job="banking-probe"}
```

Expected behavior:

| Endpoint | Result |
|---|---|
| `/metrics` | Successful scrape |
| `/health` | HTTP 200 |
| `/ready` | HTTP 503 |
| `/payment` | HTTP 503 |

This demonstrates why target health, liveness, readiness and business success are different monitoring concepts.

Restore:

```bash
docker compose up -d \
  --force-recreate banking-app
```

---

## Incident 12 — Queue Saturation

### Scenario

Pending work increases beyond acceptable limits.

```bash
QUEUE_DEPTH=500 \
docker compose up -d \
  --force-recreate banking-app
```

### Detect

```promql
bank_queue_depth
```

```promql
max_over_time(bank_queue_depth[5m])
```

This lab changes a simulated queue measurement. It does not implement a real message broker or queue-processing system.

In production, correlate queue depth with message age, arrival rate, processing rate and consumer capacity.

Restore:

```bash
docker compose up -d \
  --force-recreate banking-app
```

---

## Incident 13 — Counter Reset After Deployment

### Scenario

The application is restarted.

Inspect:

```promql
bank_http_requests_total
```

Restart:

```bash
docker compose restart banking-app
```

Continue generating traffic.

Compare:

```promql
bank_http_requests_total
```

```promql
rate(bank_http_requests_total[5m])
```

```promql
resets(bank_http_requests_total[5m])
```

### Learning outcome

Raw counters can reset during deployments, while counter-aware functions handle detected resets.

A reset may only be detected if suitable samples exist before and after the restart.

---

## Incident 14 — Missing Monitoring Target

### Scenario

The application is accidentally removed from Prometheus configuration.

Remove the `banking-app` scrape job from `prometheus.yml`.

Reload.

After stale-series handling takes effect:

```promql
up{job="banking-app"} == 0
```

May return no data.

Now query:

```promql
absent(up{job="banking-app"})
```

Expected:

```text
1
```

### Root cause

The target is no longer configured rather than being configured and failing.

Restore the scrape job and reload.

---

## Incident 15 — Invalid Prometheus Configuration

### Scenario

An engineer introduces a YAML syntax error.

Before experimenting, back up the configuration:

```bash
cp prometheus/prometheus.yml \
   prometheus/prometheus.yml.backup
```

Introduce an invalid YAML change.

Validate:

```bash
docker compose exec prometheus \
  promtool check config \
  /etc/prometheus/prometheus.yml
```

### Learning outcome

The configuration validation fails before deployment.

If an invalid configuration reload is attempted, Prometheus normally retains the previous valid configuration.

Inspect:

```promql
prometheus_config_last_reload_successful
```

Restore:

```bash
cp prometheus/prometheus.yml.backup \
   prometheus/prometheus.yml
```

Validate and reload.

---

## Incident 16 — Prometheus Restart and Data Persistence

### Scenario

The monitoring server is restarted.

Inspect historical metrics.

```bash
docker compose restart prometheus
```

Verify:

```bash
docker compose logs --tail=100 prometheus
```

Query historical data again.

### Expected result

Previously persisted data should remain available because the TSDB is stored in the named Docker volume.

There may be a gap during the restart.

### Learning outcome

Persistent storage preserves historical data, but it does not eliminate monitoring downtime.

---

# Part 33 — Monitoring Prometheus Itself

## 223. Why Monitor the Monitoring System?

Prometheus can itself experience:

- High memory utilization.
- Storage exhaustion.
- Slow queries.
- Excessive cardinality.
- Failed scrapes.
- Failed rule evaluations.
- Remote-write backlog.
- Configuration reload failures.

If the monitoring system fails, engineers may lose visibility during an application incident.

---

## 224. Important Prometheus Internal Metrics

| Metric | Purpose |
|---|---|
| `prometheus_tsdb_head_series` | Active series in the TSDB head |
| `prometheus_tsdb_head_samples_appended_total` | Samples appended |
| `process_resident_memory_bytes` | Process resident memory |
| `process_cpu_seconds_total` | Process CPU consumption |
| `prometheus_config_last_reload_successful` | Last configuration reload result |
| `prometheus_rule_evaluation_failures_total` | Failed rule evaluations |
| `scrape_duration_seconds` | Target scrape duration |
| `scrape_samples_scraped` | Samples collected per scrape |
| `scrape_samples_post_metric_relabeling` | Samples remaining after metric relabeling |
| `scrape_series_added` | Newly observed series during a scrape |

---

## 225. Samples Ingested Per Second

```promql
rate(
  prometheus_tsdb_head_samples_appended_total[5m]
)
```

---

## 226. Prometheus Memory Usage

```promql
process_resident_memory_bytes{
  job="prometheus"
} / 1024^2
```

---

## 227. Prometheus CPU Consumption

```promql
rate(
  process_cpu_seconds_total{
    job="prometheus"
  }[5m]
)
```

Result is approximately CPU cores consumed.

---

## 228. Largest Metrics by Series Count

```promql
topk(
  10,
  count by (__name__) (
    {__name__=~".+"}
  )
)
```

This query can be expensive on large Prometheus instances.

Prefer TSDB Status and targeted analysis when investigating production cardinality.

---

## 229. Slow Scrape Targets

```promql
topk(
  5,
  scrape_duration_seconds
)
```

A slow exporter can cause scrape timeouts or missed observations.

---

## 230. Rule Evaluation Failures

```promql
increase(
  prometheus_rule_evaluation_failures_total[15m]
)
```

Any sustained increase should be investigated.

---

# Part 34 — Remote Write, Federation and Long-Term Storage

## 231. Remote Write

Prometheus can forward collected metrics to a compatible remote storage system.

```text
Applications
     |
Local Prometheus
     |
Remote Write
     |
Central Metrics Backend
     |
Long-Term Storage
```

Example:

```yaml
remote_write:
  - url: https://metrics.example.com/api/v1/write
```

Authentication, TLS configuration and receiver compatibility must be configured appropriately.

---

## 232. Prometheus Federation

Federation allows one Prometheus server to scrape selected time series from another Prometheus server.

```text
Prometheus Cluster A
         |
         |
Central Prometheus
         |
         |
Prometheus Cluster B
```

A common use case is collecting aggregated service-level metrics from multiple environments.

Example:

```yaml
scrape_configs:
  - job_name: federation

    honor_labels: true

    metrics_path: /federate

    params:
      'match[]':
        - '{job="banking-app"}'

    static_configs:
      - targets:
          - regional-prometheus:9090
```

Federation is not identical to remote write.

| Federation | Remote write |
|---|---|
| Pull selected metrics from another Prometheus | Send ingested samples to a receiver |
| Useful for hierarchical aggregation | Useful for centralized storage |
| Selected series and scrape intervals | Sample forwarding with queueing |
| Can lose detail between federation scrapes | Designed for sample transport |

---

## 233. Prometheus Agent Mode

Prometheus Agent mode is intended for environments that primarily need scraping and forwarding to remote storage.

```text
Monitoring Targets
       |
Prometheus Agent
       |
Remote Write
       |
Central Monitoring Backend
```

Agent mode does not provide the normal local PromQL querying and rule evaluation capabilities of a full Prometheus server.

It is useful for distributed metric collection architectures.

---

# Part 35 — Security Best Practices

## 234. Prometheus Security

Prometheus can expose information about internal infrastructure.

Examples include:

```text
Private IP addresses

Service names

Application versions

Database connection capacity

Internal endpoint names

Infrastructure resource usage
```

Recommended controls include private networking, authentication, TLS, least-privilege service discovery permissions, controlled exporter access and restricted configuration management.

Prometheus supports web TLS and basic authentication configuration, but a single Prometheus server is not a complete multi-tenant authorization platform.

For stronger access separation, use an appropriate authenticated proxy or multi-tenant monitoring backend.

---

## 235. Banking Application Metrics Security

| Safe operational metric labels | Avoid |
|---|---|
| Service | Account number |
| Endpoint template | Customer name |
| Status code | PAN or Aadhaar number |
| Error category | OTP |
| Region | Card number |
| Application version | Authentication token |
| Transaction category | Transaction ID |

Example of an appropriate metric:

```text
bank_transactions_total{
  service="payment",
  status="failed",
  reason="database_timeout"
}
```

Prometheus is not a financial audit logging system.

Financial records, security audit logs and application metrics require separate storage and access controls.

---

# Part 36 — Prometheus Troubleshooting Runbook

## 236. Target Is Down

```text
Target Down
    |
Check Prometheus Targets
    |
Check Target Address
    |
Check DNS Resolution
    |
Check TCP Connectivity
    |
Check Exporter Process
    |
Check /metrics Endpoint
    |
Check Authentication and TLS
    |
Check Scrape Timeout
    |
Check Prometheus Configuration
```

Useful commands:

```bash
docker compose ps -a
```

```bash
docker compose logs --tail=100 prometheus
```

```bash
ss -lntp
```

```bash
nc -vz HOST PORT
```

```bash
curl -v http://HOST:PORT/metrics
```

Run connectivity tests from the same network perspective as Prometheus whenever possible.

---

## 237. PromQL Returns No Data

| Possible cause | Diagnostic |
|---|---|
| Incorrect metric name | Inspect `/metrics` |
| Wrong label filter | Query metric without filters |
| Target down | Query `up` |
| Target removed | Query `absent()` |
| Insufficient samples | Increase rate window |
| No application traffic | Generate requests |
| Stale time series | Inspect target and timestamps |
| Wrong query time range | Adjust evaluation time |
| Label mismatch | Inspect both operands |
| Metric dropped by relabeling | Inspect scrape configuration |

---

## 238. PromQL Returns `NaN` or Infinity

Common example:

```promql
0 / 0
```

Possible causes include no request traffic, division by zero, missing histogram observations and invalid calculations.

Inspect numerator and denominator separately.

Do not automatically replace every missing or undefined value with zero. Zero, missing data and undefined results represent different monitoring conditions.

---

## 239. Prometheus Uses Too Much Memory

Investigate:

```promql
prometheus_tsdb_head_series
```

```promql
rate(
  prometheus_tsdb_head_samples_appended_total[5m]
)
```

Possible causes:

| Cause | Remediation |
|---|---|
| High cardinality | Remove unbounded labels at instrumentation source |
| Excessive targets | Review discovery and architecture |
| Very short scrape interval | Increase where appropriate |
| Large queries | Reduce time range and aggregation scope |
| Too many histogram buckets | Review bucket design |
| Frequent series churn | Review dynamic labels |
| Insufficient capacity | Scale monitoring resources |

---

## 240. Prometheus Disk Usage Increasing

Inspect:

```bash
df -h

df -i

docker system df -v
```

```bash
docker volume inspect \
  prometheus-lab_prometheus-data
```

The actual volume name depends on the Compose project name.

Review retention settings, active series count and ingestion rate.

Do not manually delete TSDB blocks or WAL files from a running Prometheus server as a routine cleanup method.

---

# Part 37 — Prometheus Alternatives

## 241. Monitoring Platform Comparison

| Tool | Best suited for |
|---|---|
| Prometheus | Cloud-native infrastructure and application metrics |
| Zabbix | Traditional server, network and infrastructure monitoring |
| Nagios | Host and service availability checks |
| InfluxDB | General-purpose time-series workloads |
| VictoriaMetrics | Scalable metrics storage and querying |
| Grafana Mimir | Distributed Prometheus-compatible metrics |
| Datadog | Managed full-stack observability |
| Dynatrace | Enterprise observability and APM |
| New Relic | Application performance and observability |
| AWS CloudWatch | AWS-native infrastructure monitoring |
| Azure Monitor | Azure-native monitoring |
| Google Cloud Monitoring | Google Cloud-native monitoring |
| OpenTelemetry | Vendor-neutral telemetry instrumentation and collection |

OpenTelemetry is not itself a complete replacement for the Prometheus time-series database and query engine.

It can collect and transport metrics, logs and traces to compatible backends.

---

## 242. When Should You Use Prometheus?

Prometheus is especially suitable when you have Kubernetes, Docker, Linux infrastructure, microservices, custom application metrics, dynamic service discovery or SRE reliability objectives.

A managed Prometheus-compatible backend may be preferable when the organization wants to reduce the operational burden of high availability, long-term storage, upgrades and scaling.

---

# Part 38 — PromQL Quick Reference

## 243. Core PromQL Functions

| Expression | Purpose |
|---|---|
| `metric` | Select current samples |
| `metric[5m]` | Select historical samples |
| `rate(counter[5m])` | Average per-second counter increase |
| `irate(counter[5m])` | Latest two-sample counter rate |
| `increase(counter[1h])` | Estimated total increase |
| `resets(counter[1h])` | Detect counter resets |
| `sum(metric)` | Aggregate total |
| `avg(metric)` | Average across series |
| `count(metric)` | Count series |
| `sum by (label)(metric)` | Grouped aggregation |
| `avg_over_time(metric[5m])` | Historical sample average |
| `max_over_time(metric[5m])` | Historical maximum |
| `min_over_time(metric[5m])` | Historical minimum |
| `delta(gauge[5m])` | Estimated gauge change |
| `deriv(gauge[5m])` | Gauge trend |
| `predict_linear(gauge[1h],3600)` | Forecast one hour ahead |
| `histogram_quantile()` | Estimate histogram percentile |
| `absent(metric)` | Detect missing series |
| `changes(metric[1h])` | Count value changes |
| `topk(5,metric)` | Highest five values |
| `bottomk(5,metric)` | Lowest five values |
| `metric offset 1h` | Historical comparison |
| `on(label)` | Explicit vector matching |
| `ignoring(label)` | Exclude label from matching |
| `group_left` | Many-to-one vector matching |

---

# Part 39 — Prometheus Command Cheat Sheet

| Command | Purpose |
|---|---|
| `docker compose up -d` | Start monitoring stack |
| `docker compose ps` | Inspect running services |
| `docker compose logs prometheus` | Inspect Prometheus logs |
| `docker compose restart prometheus` | Restart Prometheus |
| `docker kill --signal=SIGHUP prometheus` | Reload configuration |
| `promtool check config FILE` | Validate configuration |
| `promtool check rules FILE` | Validate recording and alerting rules |
| `promtool test rules FILE` | Test rules using defined input series |
| `curl localhost:9090/-/healthy` | Check Prometheus health endpoint |
| `curl localhost:9090/-/ready` | Check Prometheus readiness |
| `curl localhost:8000/metrics` | Inspect application metrics |
| `docker compose down` | Remove containers and networks |
| `docker compose down -v` | Also remove Compose-managed volumes and stored monitoring data |

---

# Part 40 — Recommended Practical Learning Sequence

| Lab | Topic | Learning outcome |
|---:|---|---|
| 1 | Prometheus installation | Start monitoring server |
| 2 | Node Exporter | Collect Linux metrics |
| 3 | Targets | Understand jobs and instances |
| 4 | Metrics endpoint | Inspect raw metric format |
| 5 | Metric selectors | Retrieve measurements |
| 6 | Label filtering | Select relevant series |
| 7 | Counters | Understand cumulative values |
| 8 | Gauges | Understand changing resource values |
| 9 | Histograms | Understand distributions |
| 10 | `rate()` | Calculate throughput |
| 11 | `increase()` | Calculate total events |
| 12 | Aggregation | Combine multiple series |
| 13 | Vector matching | Calculate ratios |
| 14 | Percentiles | Calculate P95 and P99 |
| 15 | CPU monitoring | Diagnose CPU pressure |
| 16 | Memory monitoring | Diagnose memory pressure |
| 17 | Storage monitoring | Diagnose filesystem problems |
| 18 | Application instrumentation | Create custom metrics |
| 19 | Banking application | Monitor business operations |
| 20 | Blackbox Exporter | Monitor endpoint availability |
| 21 | Recording rules | Precompute monitoring queries |
| 22 | Alerting rules | Detect incidents |
| 23 | Alertmanager | Process alerts |
| 24 | Service discovery | Monitor dynamic infrastructure |
| 25 | Kubernetes monitoring | Observe cluster workloads |
| 26 | Istio monitoring | Observe microservice communication |
| 27 | Database monitoring | Investigate dependencies |
| 28 | SLI and SLO | Measure reliability |
| 29 | Error budgets | Understand reliability consumption |
| 30 | Incident simulation | Practice end-to-end troubleshooting |

---

# Part 41 — Production Architecture

## 244. Enterprise Banking Monitoring Architecture

```text
                        Banking Customers
                                |
                           Load Balancer
                                |
                       Kubernetes Gateway
                                |
                    -------------------------
                    |           |           |
                 Accounts    Payments    Reporting
                    |           |           |
                    -------------------------
                                |
                         Oracle Database
```

Monitoring architecture:

```text
Linux Nodes -------- Node Exporter -----------|
                                              |
Containers --------- Kubelet / cAdvisor ------|
                                              |
Kubernetes --------- kube-state-metrics ------|
                                              |
Applications ------- Prometheus Client -------|
                                              |
Istio -------------- Envoy Metrics -----------|
                                              |
Database ----------- Database Exporter -------|
                                              |
Availability ------- Blackbox Exporter -------|
                                              |
                                              v
                                      Prometheus Servers
                                              |
                        ----------------------------------
                        |                |               |
                   PromQL Engine    Alertmanager    Remote Write
                        |                |               |
                     Grafana        Notifications    Long-Term
                                                     Metrics Store
```

---

# Part 42 — Cleanup

Stop the application load generator using `Ctrl+C`.

Stop the monitoring stack while preserving historical data:

```bash
cd ~/prometheus-lab

docker compose down
```

If the environment is disposable and you no longer require the stored monitoring data:

```bash
docker compose down -v
```

Verify:

```bash
docker ps -a

docker volume ls

docker system df
```

Stopping Docker containers does not stop EC2 infrastructure billing. Stop or terminate the training instances when they are no longer required, and review remaining EBS volumes and other billable resources.

---

# Part 43 — Official Learning Resources

| Topic | Documentation |
|---|---|
| Prometheus fundamentals | [Prometheus Overview](https://prometheus.io/docs/introduction/overview/?utm_source=chatgpt.com) |
| Metric data model | [Prometheus Data Model](https://prometheus.io/docs/concepts/data_model/?utm_source=chatgpt.com) |
| Metric types | [Prometheus Metric Types](https://prometheus.io/docs/concepts/metric_types/?utm_source=chatgpt.com) |
| Configuration | [Prometheus Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/?utm_source=chatgpt.com) |
| PromQL basics | [Querying Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/?utm_source=chatgpt.com) |
| PromQL functions | [PromQL Functions](https://prometheus.io/docs/prometheus/latest/querying/functions/?utm_source=chatgpt.com) |
| PromQL operators | [PromQL Operators](https://prometheus.io/docs/prometheus/latest/querying/operators/?utm_source=chatgpt.com) |
| Histograms | [Histograms and Summaries](https://prometheus.io/docs/practices/histograms/?utm_source=chatgpt.com) |
| Recording rules | [Recording Rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/?utm_source=chatgpt.com) |
| Alerting rules | [Alerting Rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/?utm_source=chatgpt.com) |
| Alertmanager | [Alertmanager Documentation](https://prometheus.io/docs/alerting/latest/alertmanager/?utm_source=chatgpt.com) |
| Node Exporter | [Node Exporter Repository](https://github.com/prometheus/node_exporter?utm_source=chatgpt.com) |
| Blackbox Exporter | [Blackbox Exporter Repository](https://github.com/prometheus/blackbox_exporter?utm_source=chatgpt.com) |
| Python instrumentation | [Prometheus Python Client](https://prometheus.github.io/client_python/?utm_source=chatgpt.com) |
| Kubernetes monitoring | [Prometheus Operator](https://prometheus-operator.dev/?utm_source=chatgpt.com) |
| Kubernetes Helm charts | [Prometheus Community Helm Charts](https://github.com/prometheus-community/helm-charts?utm_source=chatgpt.com) |
| SRE monitoring | [Google SRE — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/?utm_source=chatgpt.com) |
| SLO alerting | [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/?utm_source=chatgpt.com) |

---

# Final Understanding — How Everything Fits Together

```text
Linux / Docker / Kubernetes / Application / Database
                         |
              Exporters and Instrumentation
                         |
                    /metrics
                         |
                 Prometheus Scraping
                         |
                  Time-Series Database
                         |
                       PromQL
                         |
              -------------------------
              |                       |
        Recording Rules         Alerting Rules
              |                       |
       Precomputed Metrics       Alertmanager
              |                       |
              |                 Notifications
              |
        Grafana Dashboards
```

| Component | Question it answers |
|---|---|
| Exporter | How do we obtain measurements from a system? |
| Instrumentation | How do we measure application behavior? |
| Scraping | How does Prometheus collect measurements? |
| Counter | How many events have occurred? |
| Gauge | What is the current resource or application state? |
| Histogram | How are observations distributed? |
| TSDB | How are historical measurements stored? |
| PromQL | How do we extract meaningful information? |
| Recording rule | How do we precompute frequently used queries? |
| Alerting rule | How do we detect abnormal conditions? |
| Alertmanager | How do we process and deliver notifications? |
| SLI | How reliable is the service? |
| SLO | How reliable should the service be? |
| Error budget | How much failure can the service tolerate? |
| Grafana | How do we visualize all this information? |

**The most important concept to remember is that Prometheus collects and stores measurements, while PromQL transforms those measurements into operational knowledge.** A DevOps engineer should be able to collect metrics; an SRE engineer should also be able to interpret them, correlate symptoms, identify customer impact and design actionable alerts.

**Training assumptions and limitations:** This guide uses your Ubuntu 24.04, AWS EC2 t3.medium and Docker Compose training environment. I selected Python, Flask, classic histograms, Node Exporter and Blackbox Exporter for the practical demonstrations. The database behavior is simulated rather than connected to a real Oracle instance. Alertmanager demonstrates alert processing without an external notification receiver. The Kubernetes, Istio and managed database sections extend the core lab conceptually and provide relevant queries, but are not complete standalone installation labs. The commands, image versions, dependencies and configurations have not been executed or live-verified in this response. Review supported versions and test the complete stack before distributing it to participants.

Grafana can subsequently be taught using this same running monitoring stack, without recreating the banking application or Prometheus configuration.
