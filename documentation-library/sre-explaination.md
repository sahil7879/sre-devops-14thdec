# Site Reliability Engineering (SRE) — Complete Guide from Fundamentals to Production

Site Reliability Engineering (SRE) is an engineering discipline that applies software engineering principles, automation, monitoring, incident management and reliability practices to the operation of production systems.

The primary objective of SRE is not simply to keep servers running. It is to ensure that applications deliver a **reliable, measurable and predictable experience to users while allowing development teams to continuously release new features.**

SRE originated at Google as an approach to managing large-scale production systems through engineering rather than relying entirely on manual operational work.

Throughout this explanation, we will use the technologies covered in our DevOps training:

| Technology | Purpose |
|---|---|
| Linux | Operating system and infrastructure |
| Shell scripting | Operational automation |
| Oracle SQL | Database management |
| Git and GitHub | Version control |
| GitHub Actions | CI/CD |
| Docker | Application packaging |
| Kubernetes | Container orchestration |
| Terraform | Infrastructure provisioning |
| Ansible | Configuration management |
| Prometheus | Metrics collection |
| Grafana | Visualization and alerting |
| Loki | Log aggregation |
| Tempo | Distributed tracing |
| AWS | Cloud infrastructure |

We will continue using a banking application as our primary real-world example.

---

# Part 1: Understanding SRE

## 1. Why do we need SRE?

Consider a banking application used by one million customers.

The application provides services such as:

- Customer authentication
- Account balance checking
- Money transfers
- Payment processing
- Transaction history
- Loan applications
- Card management

Its infrastructure may look like this:

```text
Customers
    │
    ▼
Load Balancer
    │
    ▼
API Gateway
    │
    ├── Authentication Service
    ├── Account Service
    ├── Payment Service
    ├── Transaction Service
    └── Notification Service
              │
              ▼
         Oracle Database
```

Now consider the following situations.

| Situation | Impact |
|---|---|
| Authentication service fails | Customers cannot log in |
| Payment service becomes slow | Transactions take longer |
| Database connections are exhausted | Application requests fail |
| Kubernetes worker fails | Application capacity decreases |
| Disk becomes full | Database or application may stop |
| Deployment introduces a bug | Customers experience errors |
| Traffic suddenly increases | Infrastructure becomes overloaded |
| Network connectivity fails | Services cannot communicate |

Traditional operations teams may respond manually to each incident.

SRE attempts to build systems that can detect, prevent, tolerate and recover from these failures with minimal manual intervention.

---

## 2. What exactly is reliability?

Reliability is the ability of a system to perform its intended function correctly and consistently under specified conditions.

For a banking application, reliability means more than the application returning HTTP 200.

A reliable banking system should:

- Process transactions correctly.
- Prevent duplicate transactions.
- Respond within acceptable latency.
- Remain available during infrastructure failures.
- Protect customer information.
- Recover from failures without unacceptable data loss.
- Maintain accurate account balances.

For example:

```text
Application available: Yes
HTTP response: 200
Transaction processed: Incorrectly
```

Although the application is technically available, it is not reliable.

**Reliability must be measured from the user's perspective, not just the infrastructure's perspective.**

---

## 3. What does an SRE engineer do?

| Responsibility | Real-world example |
|---|---|
| Monitoring | Monitor payment latency using Prometheus |
| Observability | Correlate metrics, logs and traces |
| Incident management | Coordinate recovery during an outage |
| Automation | Automate repetitive operational tasks |
| Capacity planning | Ensure infrastructure handles expected traffic |
| Performance engineering | Identify slow database operations |
| Reliability engineering | Eliminate single points of failure |
| Release engineering | Implement safe deployment strategies |
| Disaster recovery | Restore services after major failures |
| SLO management | Measure and manage service reliability |
| Root cause analysis | Investigate why incidents occurred |
| Chaos engineering | Test system behavior during controlled failures |

An SRE engineer typically works across application development, infrastructure, networking, databases, security and operations.

---

# Part 2: SRE vs DevOps vs Traditional Operations

## 4. Traditional IT operations

Traditional operations often follow a reactive model.

```text
Application fails
      │
      ▼
Customer reports issue
      │
      ▼
Operations engineer investigates
      │
      ▼
Manual intervention
      │
      ▼
Application restored
```

Common activities include manually restarting services, checking logs, increasing disk space and applying configuration changes.

The problem is that repetitive manual work becomes increasingly difficult as infrastructure grows.

---

## 5. DevOps

DevOps is a culture and collection of practices that improve collaboration between development and operations teams.

Its objectives include faster delivery, automation, continuous integration, continuous deployment and shared ownership.

```text
Plan
  │
  ▼
Develop
  │
  ▼
Build
  │
  ▼
Test
  │
  ▼
Release
  │
  ▼
Deploy
  │
  ▼
Operate
  │
  ▼
Monitor
  │
  └──── Feedback to development
```

---

## 6. Site Reliability Engineering

SRE provides concrete engineering practices for managing reliability.

```text
Define reliability objectives
          │
          ▼
Measure system behavior
          │
          ▼
Identify reliability gaps
          │
          ▼
Engineer improvements
          │
          ▼
Automate operations
          │
          ▼
Continuously measure reliability
```

---

## 7. Comparison

| Feature | Traditional Operations | DevOps | SRE |
|---|---|---|---|
| Primary objective | Maintain systems | Improve software delivery | Maintain measurable reliability |
| Approach | Often reactive | Collaborative and automated | Engineering-driven |
| Automation | Variable | Extensive | Extensive |
| Reliability measurement | Often uptime-based | Depends on organization | SLI, SLO and error budgets |
| Incident management | Manual or process-driven | Shared responsibility | Structured and measurable |
| Deployment | Often manual | CI/CD | CI/CD with reliability safeguards |
| Risk management | Change restrictions | Automated delivery | Error-budget-based decisions |
| Failure testing | Limited | Depends on maturity | Controlled resilience testing |
| Operational work | Frequently repetitive | Increasingly automated | Toil reduction |
| Performance engineering | Reactive | Integrated | Continuous |

DevOps and SRE are complementary rather than competing approaches.

DevOps helps organizations deliver software efficiently. SRE helps organizations determine whether that software is operating reliably and whether the pace of change is sustainable.

---

# Part 3: Fundamental Principles of SRE

## 8. Core SRE principles

| Principle | Meaning |
|---|---|
| Embrace risk | Accept that absolute reliability is generally impractical |
| Define reliability objectives | Establish measurable SLOs |
| Eliminate toil | Reduce repetitive manual work |
| Monitor meaningful signals | Focus on user experience |
| Automate operations | Replace repetitive procedures with engineering |
| Manage incidents | Restore services systematically |
| Learn from failures | Conduct blameless postmortems |
| Engineer resilience | Design systems that tolerate failures |
| Manage capacity | Prepare for future demand |
| Balance reliability and innovation | Use error budgets to guide decisions |

---

## 9. Why not target 100% reliability?

Suppose a banking application has the following availability targets.

| Availability target | Equivalent downtime over 30 days |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.5% | 3 hours 36 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |
| 99.999% | 25.92 seconds |
| 100% | Zero downtime |

These calculations assume a time-based availability model over exactly 30 days.

Achieving progressively higher availability generally requires more redundancy, operational effort, testing and infrastructure investment.

```text
Higher Reliability
       │
       ├── More infrastructure
       ├── More redundancy
       ├── More testing
       ├── More engineering effort
       └── Higher operational cost
```

The appropriate reliability target depends on business requirements.

A payment processing service may require a significantly higher reliability objective than an internal reporting application.

---

# Part 4: Availability, Reliability and Resilience

## 10. Availability

Availability measures whether a system is accessible and able to provide its expected service.

For time-based availability:

```text
Availability =
Available Time / Total Time × 100
```

Example:

```text
Total time:    43,200 minutes
Downtime:          30 minutes
Available time: 43,170 minutes

Availability = 99.9306%
```

Request-based availability can instead be calculated using successful eligible requests divided by total eligible requests.

---

## 11. Reliability

Reliability measures consistent and correct operation.

Consider two services.

| Service | Availability | Behavior |
|---|---:|---|
| Service A | 99.99% | Frequently returns incorrect transaction results |
| Service B | 99.95% | Processes transactions correctly |

Service A has higher availability, but its correctness failures make it unsuitable for banking.

---

## 12. Resilience

Resilience is the ability to withstand failures and recover while maintaining an acceptable level of service.

```text
Worker Node 1 fails
        │
        ▼
Kubernetes detects failure
        │
        ▼
Application replicas remain available
        │
        ▼
Replacement Pods are scheduled
        │
        ▼
Normal capacity restored
```

Resilience does not mean failures never happen. It means failures do not necessarily become major customer-facing outages.

---

## 13. Fault tolerance

Fault tolerance is the ability to continue operating despite the failure of one or more components.

Example:

```text
                 Load Balancer
                       │
             ┌─────────┼─────────┐
             ▼         ▼         ▼
           Pod 1     Pod 2     Pod 3
                       X
                    Failed
```

If Pods 1 and 3 have sufficient capacity, the application can continue serving traffic.

Fault tolerance requires more than replicas. It also requires independent failure domains, sufficient spare capacity and reliable dependencies.

---

## 14. High availability vs disaster recovery

| Concept | Purpose |
|---|---|
| High availability | Minimize interruptions during component failures |
| Fault tolerance | Continue operating despite failures |
| Resilience | Withstand and recover from disruptions |
| Disaster recovery | Restore service following major disruptions |
| Backup | Preserve recoverable copies of data |

A multi-AZ database may provide high availability, but it does not replace backups or disaster recovery planning.

---

# Part 5: SLI, SLO and SLA

These are among the most important concepts in SRE.

## 15. Service Level Indicator (SLI)

An SLI is a quantitative measurement of a particular aspect of service reliability.

Examples:

| SLI | Measurement |
|---|---|
| Availability | Percentage of successful eligible requests |
| Latency | Percentage of requests completed within a threshold |
| Correctness | Percentage of correctly processed transactions |
| Freshness | Percentage of data updates completed on time |
| Durability | Ability to retain committed data |
| Throughput | Successfully processed work per unit of time |

An SLI should reflect something meaningful to the user.

CPU utilization is an important operational metric, but it is not usually a customer-facing reliability SLI.

---

## 16. Service Level Objective (SLO)

An SLO is the target value for an SLI over a specified measurement window.

Example:

```text
99.9% of eligible payment requests must succeed
over a rolling 30-day period.
```

This SLO defines:

| Component | Value |
|---|---|
| Service | Payment service |
| Indicator | Successful eligible requests |
| Target | 99.9% |
| Measurement window | Rolling 30 days |

A latency SLO might be:

```text
99% of eligible payment requests must complete
within 500 milliseconds over 30 days.
```

---

## 17. Service Level Agreement (SLA)

An SLA is a formal agreement between a service provider and a customer.

It may include contractual commitments, service credits, financial penalties, exclusions and reporting requirements.

An internal SLO is often stricter than the external SLA.

Example:

| Measurement | Value |
|---|---:|
| Actual availability SLI | 99.97% |
| Internal SLO | 99.95% |
| Customer SLA | 99.9% |

The stricter internal objective provides a margin before the external commitment is violated.

---

## 18. SLI vs SLO vs SLA

| Concept | Question answered |
|---|---|
| SLI | How reliable is the service currently? |
| SLO | How reliable should the service be? |
| SLA | What reliability have we formally committed to? |

```text
SLI = Actual performance
SLO = Reliability target
SLA = Formal commitment
```

---

## 19. Banking application SLO examples

| Service | SLI | Illustrative SLO |
|---|---|---|
| Authentication | Successful eligible login requests | 99.95% |
| Payment | Successful eligible payment requests | 99.99% |
| Account balance | Requests completed within 300 ms | 99% |
| Transaction history | Requests completed within 1 second | 99% |
| Notifications | Messages delivered within 60 seconds | 99.5% |
| Reporting | Reports generated within 10 minutes | 99% |

These are illustrative objectives. Actual banking SLOs require business, security, compliance and engineering approval.

---

## 20. What makes a good SLI?

A good SLI should be measurable, understandable, user-focused and actionable.

Bad SLI:

```text
Kubernetes cluster CPU usage must remain below 60%.
```

Better SLI:

```text
99% of eligible customer requests must complete
within 500 milliseconds.
```

The Kubernetes cluster might operate at 85% CPU while delivering an excellent customer experience.

Alternatively, CPU might be only 20% while a database connectivity issue prevents transactions.

Infrastructure metrics help diagnose problems. User-facing SLIs measure their impact.

---

# Part 6: Error Budgets

## 21. What is an error budget?

An error budget defines the amount of unreliability permitted by an SLO.

```text
Error Budget = 1 - SLO
```

For a 99.9% SLO:

```text
Error Budget = 1 - 0.999
             = 0.001
             = 0.1%
```

This means up to 0.1% of eligible events can be unsuccessful within the measurement window before the objective is violated.

---

## 22. Request-based error budget

Suppose a payment service receives:

```text
Total eligible requests: 1,000,000
Availability SLO:        99.9%
```

Allowed failures:

```text
1,000,000 × 0.001 = 1,000
```

| Actual failed requests | Budget consumed | Budget remaining |
|---:|---:|---:|
| 100 | 10% | 90% |
| 250 | 25% | 75% |
| 500 | 50% | 50% |
| 750 | 75% | 25% |
| 1,000 | 100% | 0% |
| 1,500 | 150% | Exceeded |

---

## 23. Time-based error budget

For a 99.9% time-based availability SLO over 30 days:

```text
30 × 24 × 60 = 43,200 minutes

43,200 × 0.001 = 43.2 minutes
```

If an outage lasts 20 minutes:

```text
Error budget consumed =
20 / 43.2 × 100

= 46.30%
```

Time-based and request-based error budgets are different models.

A five-minute outage during peak banking hours could consume significantly more request-based error budget than a five-minute outage during a low-traffic period.

---

## 24. Why do we need error budgets?

Development teams want to release new features.

Operations teams want stable systems.

Without a measurable framework, these goals can conflict.

```text
Development Team
    │
    └── Release more frequently

Operations Team
    │
    └── Avoid production failures
```

An error budget provides a shared decision-making mechanism.

| Error budget status | Possible engineering decision |
|---|---|
| Healthy | Continue normal releases |
| Rapidly consuming | Investigate reliability risks |
| Nearly exhausted | Restrict high-risk changes |
| Exhausted | Prioritize reliability improvements |
| Recovering | Gradually resume normal releases |

The actual policy should be agreed upon before incidents occur.

---

## 25. Example error budget policy

Suppose a banking payment service has a 99.9% SLO.

An illustrative policy could be:

| Condition | Action |
|---|---|
| More than 50% budget remaining | Normal releases |
| 25–50% remaining | Review high-risk releases |
| Less than 25% remaining | Prioritize reliability work |
| Budget exhausted | Pause nonessential risky releases |
| Critical security issue | Allow controlled emergency remediation |

An error budget is not permission to deliberately cause outages. It is a mechanism for balancing reliability and the risk associated with change.

---

# Part 7: Error Budget Burn Rate

## 26. What is burn rate?

Burn rate measures how quickly a service is consuming its error budget relative to its permitted rate.

```text
Burn Rate =
Observed Error Rate / Allowed Error Rate
```

For a 99.9% SLO:

```text
Allowed error rate = 0.1%
```

| Observed error rate | Burn rate |
|---:|---:|
| 0.01% | 0.1x |
| 0.1% | 1x |
| 0.5% | 5x |
| 1% | 10x |
| 5% | 50x |
| 10% | 100x |
| 100% | 1000x |

A burn rate of 1x means that if the current rate continues throughout the measurement period, the service will consume its entire permitted error budget.

---

## 27. Burn rate and time to exhaustion

For a 30-day error-budget window, assuming a fresh budget and constant traffic and error rates:

| Burn rate | Approximate time to consume budget |
|---:|---|
| 1x | 30 days |
| 2x | 15 days |
| 6x | 5 days |
| 10x | 3 days |
| 14.4x | 50 hours |
| 100x | 7.2 hours |
| 1000x | 43.2 minutes |

For request-based SLOs with changing traffic, the actual time can differ.

---

## 28. Burn rate using PromQL

Assume the application exposes:

```text
bank_http_requests_total
```

Calculate error rate:

```promql
sum(
  rate(bank_http_requests_total{status=~"5.."}[5m])
)
/
sum(
  rate(bank_http_requests_total[5m])
)
```

Calculate burn rate for a 99.9% SLO:

```promql
(
  sum(
    rate(bank_http_requests_total{status=~"5.."}[5m])
  )
  /
  sum(
    rate(bank_http_requests_total[5m])
  )
)
/
0.001
```

Display the result in Grafana.

A result of `20` represents a burn rate of 20x.

---

## 29. Multi-window, multi-burn-rate alerting

A short measurement window detects problems quickly but may generate alerts for temporary spikes.

A long measurement window is more stable but detects problems more slowly.

SRE combines both.

| Long window | Short window | Burn rate | Typical action |
|---|---|---:|---|
| 1 hour | 5 minutes | 14.4x | Page on-call |
| 6 hours | 30 minutes | 6x | Page on-call |
| 24 hours | 2 hours | 3x | Create urgent ticket |
| 3 days | 6 hours | 1x | Create reliability ticket |

These are common illustrative starting points for a 30-day SLO.

For example, an alert fires when both the one-hour and five-minute burn rates exceed 14.4x.

```promql
(
  (
    sum(rate(bank_http_requests_total{status=~"5.."}[1h]))
    /
    sum(rate(bank_http_requests_total[1h]))
  ) > (14.4 * 0.001)
)
and
(
  (
    sum(rate(bank_http_requests_total{status=~"5.."}[5m]))
    /
    sum(rate(bank_http_requests_total[5m]))
  ) > (14.4 * 0.001)
)
```

Production implementations should also handle low traffic, missing data and the exact definition of eligible requests.

---

# Part 8: Monitoring and Observability

## 30. What is monitoring?

Monitoring is the process of collecting and evaluating predefined measurements to understand system health.

Examples:

```text
CPU utilization
Memory utilization
Disk usage
HTTP error rate
Database connections
Kubernetes Pod restarts
```

Monitoring answers questions we already know to ask.

For example:

```text
Is CPU utilization above 90%?
```

---

## 31. What is observability?

Observability is the ability to understand a system's internal behavior from its external outputs.

It helps engineers investigate unexpected problems without necessarily having predefined every possible failure scenario.

For example:

```text
Why are payments failing only for requests
that pass through a particular application replica?
```

Observability requires sufficient instrumentation, context and correlation.

---

## 32. Monitoring vs observability

| Feature | Monitoring | Observability |
|---|---|---|
| Focus | Known conditions | Understanding system behavior |
| Questions | Predefined | Exploratory |
| Example | Is the service down? | Why is the service failing? |
| Typical tools | Metrics and alerts | Metrics, logs, traces and profiling |
| Primary benefit | Detection | Investigation and understanding |

---

## 33. The three pillars of observability

```text
                  Observability
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       Metrics        Logs        Traces
```

| Pillar | Example | Technology |
|---|---|---|
| Metrics | Payment error rate is 10% | Prometheus |
| Logs | Database connection timeout | Loki |
| Traces | Database operation took 3 seconds | Tempo |

Continuous profiling adds another useful dimension by identifying which code paths consume CPU, memory or other resources.

---

## 34. White-box vs black-box monitoring

### White-box monitoring

Monitors the internal behavior of a system.

Examples:

```text
JVM memory
Database connection pool
Application request queue
Container CPU
Database locks
```

### Black-box monitoring

Monitors a system from an external consumer's perspective.

Examples:

```text
Can a customer access the login page?
Does the payment endpoint respond?
Is the TLS certificate valid?
Does DNS resolve correctly?
```

| Feature | White-box | Black-box |
|---|---|---|
| Perspective | Internal | External |
| Purpose | Diagnose internal behavior | Measure externally visible behavior |
| Example tool | Prometheus Node Exporter | Prometheus Blackbox Exporter |
| Example | CPU utilization | HTTP endpoint availability |

Both are necessary.

A Kubernetes cluster can appear healthy internally while an external DNS problem prevents customers from accessing the application.

---

# Part 9: Four Golden Signals

## 35. The four golden signals

Google SRE identifies four particularly important monitoring signals.

| Signal | Question |
|---|---|
| Latency | How long does work take? |
| Traffic | How much work is arriving? |
| Errors | How much work is failing? |
| Saturation | How close are resources to their limits? |

---

## 36. Latency

Latency measures how long a request or operation takes.

```text
Customer submits payment
        │
        ▼
Payment processed
        │
        ▼
Response returned

Total duration: 350 ms
```

Important latency measurements:

| Metric | Meaning |
|---|---|
| P50 | Median request latency |
| P95 | Approximately 95% of requests complete within this duration |
| P99 | Approximately 99% complete within this duration |
| Average | Arithmetic mean |

P99 latency using Prometheus:

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(bank_request_duration_seconds_bucket[5m])
  )
)
```

Successful and failed request latencies should sometimes be measured separately because failed requests can return quickly and distort aggregate latency.

---

## 37. Traffic

Traffic represents demand placed on the system.

Examples:

```text
HTTP requests per second
Transactions per second
Database queries per second
Messages received per second
Network bytes per second
```

PromQL:

```promql
sum(
  rate(bank_http_requests_total[5m])
)
```

Traffic helps explain whether increased latency is associated with increased demand.

---

## 38. Errors

Errors represent unsuccessful operations.

Examples:

```text
HTTP 500
HTTP 503
Database timeout
Failed transaction
Incorrect response
Request deadline exceeded
```

PromQL:

```promql
100 *
sum(
  rate(bank_http_requests_total{status=~"5.."}[5m])
)
/
sum(
  rate(bank_http_requests_total[5m])
)
```

Business errors must be measured separately where HTTP status codes do not accurately represent transaction success.

---

## 39. Saturation

Saturation measures how close a resource is to being unable to handle additional work.

Examples:

| Resource | Saturation indicator |
|---|---|
| CPU | Runnable tasks waiting for CPU |
| Memory | Memory pressure and swapping |
| Disk | I/O queue and latency |
| Database | Connection pool exhaustion |
| Application | Request queue depth |
| Message broker | Consumer lag |
| Network | Link congestion and packet drops |
| Kubernetes | Pending workloads due to insufficient resources |

Utilization and saturation are related but different.

A database may use only 40% CPU while its connection pool is completely exhausted.

---

# Part 10: RED and USE Methods

## 40. RED method

RED is commonly used for request-driven applications and microservices.

| Signal | Meaning |
|---|---|
| Rate | Requests per second |
| Errors | Failed requests |
| Duration | Request latency |

Example:

```text
Payment Service

Rate:      1,000 requests/sec
Errors:    2%
Duration:  P99 = 800 ms
```

Use RED for APIs, web applications, microservices and request-driven database services.

---

## 41. USE method

USE focuses on infrastructure resources.

| Signal | Meaning |
|---|---|
| Utilization | How busy the resource is |
| Saturation | How much work is waiting |
| Errors | Resource-related failures |

Example:

```text
Database Disk

Utilization: 95%
Saturation:  High I/O queue
Errors:      Storage I/O errors
```

---

## 42. Choosing a monitoring methodology

| System | Recommended starting point |
|---|---|
| REST API | RED |
| Payment service | RED and golden signals |
| Linux server | USE |
| Database | RED and USE |
| Kubernetes cluster | USE and golden signals |
| Customer-facing application | Golden signals and SLIs |
| Message queue | Throughput, lag, errors and saturation |

These methodologies complement one another.

---

# Part 11: Toil and Automation

## 43. What is toil?

Toil is operational work that tends to be manual, repetitive, automatable, tactical, without enduring value, and that grows as the service grows.

Examples:

```text
Restarting the same failed service every day
Manually checking disk utilization
Manually creating identical servers
Manually rotating application logs
Manually deploying every application version
Manually checking Kubernetes Pod health
```

Not all operational work is toil.

Investigating a new incident or designing a permanent reliability improvement can provide significant engineering value.

---

## 44. Toil vs engineering work

| Activity | Classification |
|---|---|
| Restarting a service every morning | Toil |
| Fixing the defect causing service crashes | Engineering |
| Manually provisioning 100 servers | Toil |
| Creating a reusable Terraform module | Engineering |
| Manually checking every application's health | Toil |
| Building centralized monitoring | Engineering |
| Repeatedly performing manual deployments | Toil |
| Creating an automated deployment pipeline | Engineering |
| Investigating a previously unknown failure | Engineering/operational investigation |

---

## 45. The 50% operational work principle

Google SRE describes a model in which operational work should not consume more than approximately half of an SRE team's time.

```text
SRE Engineering Time

Engineering and automation:  At least 50%
Operational responsibilities: At most 50%
```

This is a useful organizational guideline, not a universal requirement.

The objective is to ensure engineers have sufficient time to permanently improve systems rather than repeatedly addressing the same symptoms.

---

## 46. Measuring toil

Suppose a team performs the following activities.

| Activity | Frequency | Time per activity | Weekly effort |
|---|---:|---:|---:|
| Manual deployment | 10 | 20 min | 200 min |
| Service restart | 15 | 5 min | 75 min |
| Server health checks | 5 | 30 min | 150 min |
| Manual report generation | 5 | 15 min | 75 min |
| Total | | | 500 min |

Total toil:

```text
500 minutes = 8 hours 20 minutes per week
```

Automation opportunities can be prioritized based on frequency, effort, risk and business impact.

---

## 47. Automation tools in SRE

| Manual activity | Automation technology |
|---|---|
| Linux health checks | Bash or Python |
| Infrastructure creation | Terraform |
| Server configuration | Ansible |
| Application deployment | GitHub Actions |
| Container restart | Kubernetes |
| Resource scaling | HPA, KEDA or cloud autoscaling |
| Monitoring | Prometheus |
| Alert notifications | Alertmanager or Grafana Alerting |
| Database backups | Database-native backup automation |
| Configuration drift detection | Terraform or GitOps |
| Incident remediation | Controlled automation and runbooks |

---

## 48. Automation maturity levels

```text
Level 0: Entirely manual

Level 1: Documented manual procedure

Level 2: Scripted procedure

Level 3: Scheduled automation

Level 4: Event-driven automation

Level 5: Controlled self-healing system
```

For example:

```text
Service fails
     │
     ▼
Monitoring detects failure
     │
     ▼
Approved remediation condition evaluated
     │
     ▼
Service restarted automatically
     │
     ▼
Health verified
     │
     ├── Healthy → Incident recorded
     └── Unhealthy → Engineer notified
```

Automatic remediation should have safeguards such as retry limits, cooldown periods, audit logs and escalation.

Otherwise, automation can repeatedly restart an unhealthy service and make an incident worse.

---

# Part 12: Incident Management

## 49. What is an incident?

An incident is an unplanned event that causes or threatens an unacceptable degradation of a service.

Examples:

```text
Payment service unavailable
Database connection exhaustion
High application error rate
Kubernetes cluster failure
Data corruption
Expired TLS certificate
Failed production deployment
```

An incident may affect availability, latency, correctness, security or data durability.

---

## 50. Event vs alert vs incident vs problem

| Concept | Meaning | Example |
|---|---|---|
| Event | Something occurred | Pod restarted |
| Alert | Monitoring detected a condition | Pod restarting repeatedly |
| Incident | Service is degraded or threatened | Payment requests failing |
| Problem | Underlying cause of incidents | Application memory leak |

Not every event is an incident.

Not every alert requires waking an engineer.

---

## 51. Incident lifecycle

```text
Detection
    │
    ▼
Acknowledgement
    │
    ▼
Classification
    │
    ▼
Investigation
    │
    ▼
Mitigation
    │
    ▼
Recovery
    │
    ▼
Verification
    │
    ▼
Resolution
    │
    ▼
Postmortem
    │
    ▼
Preventive Engineering
```

---

## 52. Incident severity levels

Severity definitions vary by organization.

An illustrative banking incident classification:

| Severity | Meaning | Example |
|---|---|---|
| SEV-1 | Critical business impact | Payment platform unavailable |
| SEV-2 | Major degradation | Significant percentage of payments failing |
| SEV-3 | Limited impact | One reporting feature unavailable |
| SEV-4 | Minor issue | Noncritical monitoring panel unavailable |

Severity should be determined by customer impact, affected functionality, data risk, duration and business consequences.

High CPU utilization alone does not automatically make an incident SEV-1.

---

## 53. Incident roles

During major incidents, responsibilities should be clearly assigned.

| Role | Responsibility |
|---|---|
| Incident Commander | Coordinates the incident |
| Operations Lead | Leads technical mitigation |
| Communications Lead | Updates stakeholders |
| Subject Matter Expert | Investigates a particular technology |
| Scribe | Records timeline and decisions |
| Service Owner | Provides application-specific expertise |

```text
                  Incident Commander
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
     Operations       Communication      Scribe
          │
          ├── Application Engineer
          ├── Database Engineer
          └── Infrastructure Engineer
```

Clear roles prevent multiple engineers from making conflicting production changes.

---

## 54. Mitigation vs resolution

Suppose a deployment introduces a database connection leak.

Mitigation:

```text
Rollback to the previous application version.
```

Resolution:

```text
Identify and correct the connection leak,
test the fix and deploy a corrected version.
```

Mitigation reduces immediate customer impact.

Resolution addresses the underlying issue.

During a major incident, restoring service is often more urgent than completing a detailed root cause investigation.

---

## 55. Incident communication

An effective incident update should communicate:

| Field | Example |
|---|---|
| Incident | Payment processing degradation |
| Severity | SEV-2 |
| Customer impact | Some payment requests failing |
| Current status | Investigating database connection exhaustion |
| Mitigation | Rolling back latest deployment |
| Owner | Payment service incident team |
| Next update | In 15 minutes |

Communication should avoid unsupported claims about root cause or recovery time.

---

# Part 13: Incident Management Metrics

## 56. MTTD — Mean Time to Detect

Measures the average time between incident occurrence and detection.

```text
MTTD = Total Detection Time / Number of Incidents
```

Example:

| Incident | Detection time |
|---|---:|
| Incident 1 | 2 minutes |
| Incident 2 | 5 minutes |
| Incident 3 | 8 minutes |

```text
MTTD = (2 + 5 + 8) / 3
     = 5 minutes
```

Lower MTTD generally indicates better detection capability.

---

## 57. MTTA — Mean Time to Acknowledge

Measures the average time between an alert being generated and an engineer acknowledging it.

```text
Alert generated: 10:00
Alert acknowledged: 10:03

Acknowledgement time: 3 minutes
```

---

## 58. MTTR — Mean Time to Restore

Measures the average time required to restore service following an incident, using a consistently defined starting point.

```text
Incident begins: 10:00
Service restored: 10:25

Time to restore: 25 minutes
```

MTTR can also mean mean time to repair, recover or resolve in different organizations.

Always define which interpretation is being used.

---

## 59. MTBF — Mean Time Between Failures

For repairable systems, MTBF represents average operating time between failures.

```text
Total operating time: 1,000 hours
Failures: 5

MTBF = 200 hours
```

MTBF can be useful for infrastructure reliability but may be less meaningful for complex distributed services with partial failures.

---

## 60. MTTF — Mean Time to Failure

MTTF is commonly used for nonrepairable components.

For example, the expected operating duration of a hardware component before failure.

---

## 61. Incident timeline example

```text
10:00  Incident begins
10:02  Monitoring detects issue
10:04  Engineer acknowledges alert
10:08  Investigation identifies affected component
10:12  Mitigation starts
10:18  Customer-facing service restored
10:25  Recovery verified
11:30  Root cause investigation completed
```

| Measurement | Duration |
|---|---:|
| Time to detect | 2 minutes |
| Time to acknowledge | 2 minutes after detection |
| Time to restore | 18 minutes from incident start |
| Time to verify recovery | 25 minutes from incident start |

For incident analysis, percentiles and distributions can be more useful than averages alone.

---

# Part 14: On-call Engineering

## 62. What is on-call?

On-call is an operational responsibility in which designated engineers respond to production incidents during assigned periods.

```text
Monitoring
    │
    ▼
Alert
    │
    ▼
Notification Routing
    │
    ▼
Primary On-call Engineer
    │
    ├── Acknowledged → Investigation
    │
    └── Not acknowledged → Secondary Engineer
```

---

## 63. Paging vs ticketing

| Condition | Appropriate response |
|---|---|
| Payment platform unavailable | Page immediately |
| Rapid error-budget consumption | Page immediately |
| Disk predicted to fill in several days | Create ticket |
| Noncritical dashboard missing data | Create ticket |
| Brief CPU spike without customer impact | Observe |
| Persistent infrastructure inefficiency | Engineering backlog |

Pages should generally represent conditions requiring immediate human action.

---

## 64. Alert fatigue

Alert fatigue occurs when engineers receive excessive notifications, particularly notifications that do not require action.

Common causes include:

```text
Duplicate alerts
Incorrect thresholds
No pending periods
Alerts without ownership
Alerts for temporary spikes
Alerts for symptoms with no customer impact
```

An effective alert should contain the affected service, severity, customer impact, dashboard link, runbook link and relevant diagnostic information.

---

# Part 15: Root Cause Analysis and Postmortems

## 65. What is Root Cause Analysis?

Root Cause Analysis (RCA) is the systematic investigation of the underlying conditions that contributed to an incident.

Example:

```text
Payment requests failed
        │
        ▼
Database connections exhausted
        │
        ▼
Application did not release connections
        │
        ▼
New code path introduced a connection leak
        │
        ▼
Integration testing did not cover this behavior
```

Complex incidents often have multiple contributing factors rather than a single root cause.

---

## 66. Symptoms vs causes

| Symptom | Possible underlying cause |
|---|---|
| High CPU | Inefficient algorithm |
| High latency | Database lock contention |
| Memory exhaustion | Application memory leak |
| Pod restarting | Invalid configuration |
| HTTP 503 | No ready backend endpoints |
| Disk full | Uncontrolled log growth |
| Connection timeout | Network issue or pool exhaustion |

Restarting a service may remove the symptom temporarily without correcting its cause.

---

## 67. The Five Whys technique

Example incident: Payment service unavailable.

| Question | Answer |
|---|---|
| Why were payments failing? | Database connections were unavailable |
| Why were connections unavailable? | Connection pool was exhausted |
| Why was the pool exhausted? | Application did not release connections |
| Why did the application not release connections? | Error-handling path omitted cleanup |
| Why was this defect not detected? | Failure-path integration tests were missing |

Possible preventive actions:

- Correct connection management.
- Add integration tests for failure paths.
- Monitor connection pool saturation.
- Introduce canary deployments.
- Alert before pool exhaustion.

The Five Whys technique is a starting point, not a requirement to force every incident into one linear chain.

---

## 68. Blameless postmortem

A blameless postmortem focuses on understanding the system, processes and conditions that allowed a failure to occur.

Poor conclusion:

```text
The developer deployed incorrect code.
```

Better conclusion:

```text
The deployment process allowed a connection-management
defect to reach production because failure-path testing,
canary verification and pool saturation alerts were absent.
```

The objective is learning and prevention, while maintaining clear accountability for corrective actions.

---

## 69. Postmortem structure

| Section | Information |
|---|---|
| Incident summary | What happened |
| Severity | Incident classification |
| Customer impact | Affected users and functionality |
| Timeline | Sequence of events |
| Detection | How the incident was discovered |
| Mitigation | Actions taken to restore service |
| Contributing factors | Technical and organizational causes |
| What went well | Effective practices |
| What went poorly | Gaps and delays |
| Corrective actions | Specific improvements |
| Owners and deadlines | Accountability |

---

## 70. Corrective action example

| Action | Owner | Priority | Verification |
|---|---|---|---|
| Fix connection leak | Application team | High | Integration test passes |
| Add pool saturation alert | SRE team | High | Controlled alert test |
| Implement canary rollout | DevOps team | High | Automated rollback test |
| Improve database dashboard | Database team | Medium | Dashboard review |
| Update incident runbook | Service owner | Medium | Incident simulation |

A postmortem is only valuable if its corrective actions are tracked and completed.

---

# Part 16: Runbooks and Playbooks

## 71. What is a runbook?

A runbook contains a documented operational procedure for a specific task or incident.

Example:

```text
Runbook: Payment Service High Error Rate
```

Typical procedure:

```bash
kubectl get pods -n banking
```

```bash
kubectl get deployments -n banking
```

```bash
kubectl get events -n banking \
  --sort-by=.metadata.creationTimestamp
```

```bash
kubectl logs deployment/payment-service \
  -n banking \
  --since=15m
```

Check Grafana dashboards for error rate, latency, traffic and database connections.

Review recent deployment history:

```bash
kubectl rollout history \
  deployment/payment-service \
  -n banking
```

If a rollback is approved and compatible with database and application changes:

```bash
kubectl rollout undo \
  deployment/payment-service \
  -n banking
```

Verify recovery:

```bash
kubectl rollout status \
  deployment/payment-service \
  -n banking
```

A runbook should include prerequisites, permissions, decision criteria, verification and escalation conditions.

---

## 72. Runbook vs playbook

| Feature | Runbook | Incident playbook |
|---|---|---|
| Scope | Specific operational procedure | Broader incident response |
| Example | Restart a failed service safely | Respond to payment platform outage |
| Focus | Technical execution | Coordination and decision-making |
| Audience | Engineer | Multiple incident participants |

An incident playbook is different from an Ansible playbook, although an Ansible playbook may automate procedures documented in a runbook.

---

# Part 17: Capacity Planning

## 73. What is capacity planning?

Capacity planning ensures that a system has sufficient resources to handle current and expected future workloads.

Resources include:

```text
CPU
Memory
Disk capacity
Disk IOPS
Network bandwidth
Database connections
Application workers
Kubernetes nodes
Message queue capacity
```

---

## 74. Capacity planning example

Suppose one payment service replica can sustainably handle:

```text
200 requests/sec
```

Expected peak traffic:

```text
1,000 requests/sec
```

Minimum theoretical replicas:

```text
1,000 / 200 = 5 replicas
```

However, operating at maximum tested capacity leaves no safety margin.

If the desired operating utilization is 70%:

```text
Effective capacity per replica = 200 × 0.7
                               = 140 requests/sec

Required replicas = ceil(1,000 / 140)
                  = 8 replicas
```

Additional capacity may be required to tolerate a node or availability-zone failure.

---

## 75. Headroom

Headroom is unused capacity available to absorb additional demand or component failures.

```text
Total capacity: 1,500 requests/sec
Current demand: 1,000 requests/sec

Available headroom: 500 requests/sec
```

Headroom relative to total capacity:

```text
500 / 1,500 × 100 = 33.33%
```

---

## 76. Vertical vs horizontal scaling

| Scaling type | Meaning | Example |
|---|---|---|
| Vertical scaling | Increase resources of an existing machine | t3.micro to t3.medium |
| Horizontal scaling | Increase number of instances or replicas | 3 Pods to 6 Pods |

Horizontal scaling is common for stateless applications.

Databases may require more complex strategies such as read replicas, partitioning or sharding.

---

## 77. Reactive vs predictive scaling

| Type | Behavior |
|---|---|
| Reactive | Scale after demand increases |
| Scheduled | Scale before known traffic periods |
| Predictive | Scale based on forecasted demand |
| Event-driven | Scale based on queue length or external events |

Example:

A banking application experiences increased traffic during salary processing days.

Scheduled scaling can increase capacity before the expected traffic arrives.

---

## 78. Kubernetes Horizontal Pod Autoscaler

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: payment-service

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-service

  minReplicas: 2
  maxReplicas: 10

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

This requires an appropriate resource metrics API, commonly provided by Metrics Server, and CPU requests on the relevant containers.

CPU-based scaling is not always appropriate.

For a message-processing service, queue depth or consumer lag may be a better scaling signal.

KEDA and custom metrics adapters provide alternatives.

---

## 79. Little's Law

Little's Law is useful for understanding concurrency and capacity in stable systems.

```text
L = λ × W
```

Where:

| Symbol | Meaning |
|---|---|
| L | Average number of requests in the system |
| λ | Average arrival rate |
| W | Average time spent in the system |

Example:

```text
Traffic: 500 requests/sec
Average request duration: 0.2 seconds

Average concurrent requests = 500 × 0.2
                            = 100
```

If latency increases to two seconds while traffic remains constant:

```text
500 × 2 = 1,000 concurrent requests
```

This explains why a slow database can cause application threads, queues and connection pools to become saturated even without an increase in traffic.

---

# Part 18: Performance and Load Testing

## 80. Types of performance testing

| Test | Purpose |
|---|---|
| Load testing | Verify expected workload |
| Stress testing | Identify behavior beyond expected capacity |
| Spike testing | Test sudden traffic increases |
| Soak testing | Detect long-duration issues |
| Scalability testing | Measure behavior as capacity changes |
| Recovery testing | Verify recovery after overload or failure |
| Benchmark testing | Compare performance under controlled conditions |

---

## 81. Common tools

| Tool | Suitable scenario |
|---|---|
| Grafana k6 | Scripted API performance testing |
| Apache JMeter | Protocol and enterprise testing |
| Locust | Python-based load testing |
| Gatling | High-performance load testing |
| Vegeta | HTTP load testing |
| hey | Simple HTTP benchmarks |

For our monitoring stack, k6 integrates naturally with Grafana-oriented performance testing workflows.

---

## 82. Example k6 test

Create `load-test.js`:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 10,
  duration: '30s',

  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<500'],
  },
};

export default function () {
  const response = http.get(
    'http://application:8000/health'
  );

  check(response, {
    'status is 200': (r) => r.status === 200,
  });

  sleep(1);
}
```

| Setting | Meaning |
|---|---|
| `vus` | Virtual users |
| `duration` | Test duration |
| `thresholds` | Performance pass/fail criteria |
| `check()` | Validate response behavior |
| `sleep()` | Pause between iterations |

A health endpoint test validates basic responsiveness. It does not replace testing realistic application operations.

Only load-test systems for which you have authorization.

---

# Part 19: Reliability Design Patterns

## 83. Single point of failure

A single point of failure is a component whose failure can cause the entire service to become unavailable.

```text
Application
     │
     ▼
Single Database
     X
```

Potential single points of failure include:

```text
Single Kubernetes control plane
Single database server
Single load balancer implementation
Single network path
Single DNS dependency
Single availability zone
Single authentication service
```

---

## 84. Redundancy

Redundancy provides alternative components that can continue operating when another component fails.

```text
                  Load Balancer
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
       Application A         Application B
```

Redundant components should ideally not share the same failure domain.

Two replicas on the same Kubernetes worker do not protect against failure of that worker.

---

## 85. Failure domains

A failure domain is a group of components that can fail together.

| Failure domain | Example |
|---|---|
| Process | Application crash |
| Container | Container failure |
| Node | EC2 instance failure |
| Rack | Physical hardware failure |
| Availability Zone | Datacenter-level disruption |
| Region | Regional disruption |
| Cloud provider | Provider-wide dependency issue |

Reliability architecture should distribute critical components across appropriate failure domains.

---

## 86. Active-active vs active-passive

### Active-active

Multiple instances actively serve requests.

```text
Traffic
   │
   ├── Active Instance A
   └── Active Instance B
```

### Active-passive

One instance actively serves requests while another is available for failover.

```text
Traffic
   │
   ▼
Active Instance
   │
   └── Standby Instance
```

| Feature | Active-active | Active-passive |
|---|---|---|
| Resource usage | Both active | Standby capacity |
| Failover | Potentially faster | Requires promotion or traffic switch |
| Complexity | Often higher | Often simpler |
| Data consistency | Can be complex | Depends on replication design |

---

## 87. N+1 redundancy

Suppose an application requires four servers to handle normal peak traffic.

```text
N = 4

N+1 = 5 servers
```

One additional server allows the system to tolerate a single server failure, assuming traffic can be redistributed and the remaining servers retain sufficient capacity.

---

## 88. Bulkhead pattern

The bulkhead pattern isolates resources so that one failing component does not exhaust resources needed by another.

Without bulkheads:

```text
Authentication ─┐
Payment ────────┼── Shared Thread Pool
Reporting ──────┘
```

If reporting consumes every thread, payment processing may fail.

With bulkheads:

```text
Authentication ── Dedicated Pool A
Payment ───────── Dedicated Pool B
Reporting ─────── Dedicated Pool C
```

The failure is contained.

---

## 89. Circuit breaker pattern

A circuit breaker prevents repeated calls to a dependency that is experiencing failures.

```text
Closed
  │
  │ Repeated failures
  ▼
Open
  │
  │ Recovery interval
  ▼
Half-open
  │
  ├── Successful test → Closed
  └── Failed test → Open
```

| State | Behavior |
|---|---|
| Closed | Requests allowed |
| Open | Requests fail quickly or use an approved fallback |
| Half-open | Limited requests test recovery |

Circuit breakers can prevent cascading failures.

Libraries such as Resilience4j and Polly, as well as service-mesh traffic policies, can implement related resilience mechanisms.

---

## 90. Timeouts

Every network request should have an appropriate timeout.

Without a timeout:

```text
Application waits indefinitely
        │
        ▼
Threads remain occupied
        │
        ▼
Connection pool exhausted
        │
        ▼
Other requests fail
```

Different timeouts include:

| Timeout | Purpose |
|---|---|
| Connection timeout | Limit connection establishment time |
| Read timeout | Limit waiting for response data |
| Request timeout | Limit complete request duration |
| Database query timeout | Limit database operation duration |
| Overall deadline | Limit the entire distributed operation |

Timeouts should be coordinated across service boundaries.

---

## 91. Retries

Retries can recover from temporary failures.

```text
Request fails
     │
     ▼
Wait
     │
     ▼
Retry
```

However, uncontrolled retries can overload an already unhealthy dependency.

Example:

```text
1,000 original requests
3 retries per request

Potential total attempts = 4,000
```

This is called retry amplification.

---

## 92. Exponential backoff and jitter

Instead of retrying immediately:

```text
Retry 1: Wait 1 second
Retry 2: Wait 2 seconds
Retry 3: Wait 4 seconds
Retry 4: Wait 8 seconds
```

Jitter introduces randomness so that thousands of clients do not retry at exactly the same time.

```text
Client A: 1.2 seconds
Client B: 0.8 seconds
Client C: 1.5 seconds
```

Production retry policies should use bounded attempts, deadlines and retry budgets.

---

## 93. Idempotency

An idempotent operation can be repeated without producing unintended additional effects.

This is particularly important in banking.

Suppose a customer submits a ₹5,000 payment.

```text
Payment successfully processed
        │
        ▼
Network response lost
        │
        ▼
Client retries payment
```

Without idempotency, the customer could be charged twice.

A payment API may accept:

```http
POST /payments
Idempotency-Key: payment-request-abc123
```

The server associates the key with the original operation and returns the appropriate existing result for a valid retry.

Correct implementation generally requires atomic persistence, request validation and uniqueness guarantees.

Retries alone do not guarantee exactly-once transaction processing.

---

## 94. Rate limiting

Rate limiting controls how many requests a client or service can submit.

Example:

```text
Client A: Maximum 100 requests/minute
```

If the limit is exceeded:

```http
HTTP/1.1 429 Too Many Requests
```

Rate limiting protects systems against accidental overload, abusive traffic and excessive resource consumption.

Common algorithms include token bucket, leaky bucket, fixed window and sliding window.

---

## 95. Load shedding

Load shedding intentionally rejects or delays some work to protect the system from complete overload.

```text
Incoming requests: 10,000/sec
Safe capacity:      6,000/sec
```

The system prioritizes critical work and rejects or defers lower-priority work.

In banking, transaction acceptance and rejection must follow well-defined correctness and customer communication requirements.

---

## 96. Graceful degradation

Graceful degradation allows essential functionality to remain available while less important features are temporarily disabled.

Example:

| Feature | During overload |
|---|---|
| Login | Available |
| Payment processing | Available |
| Account balance | Available |
| Personalized recommendations | Temporarily disabled |
| Historical report generation | Deferred |

Graceful degradation should not return misleading financial information or silently lose accepted transactions.

---

## 97. Backpressure

Backpressure prevents producers from overwhelming consumers.

```text
Producer
    │
    ▼
Message Queue
    │
    ▼
Consumer
```

If consumers cannot process messages fast enough, the system may slow producers, limit intake, increase consumers or defer work.

An unbounded queue is not a permanent solution. It can convert an immediate overload into growing latency and eventual resource exhaustion.

---

## 98. Cascading failures

A cascading failure occurs when one component's failure causes other components to fail.

```text
Database becomes slow
        │
        ▼
Application requests wait
        │
        ▼
Connection pool exhausted
        │
        ▼
Application threads exhausted
        │
        ▼
API Gateway requests time out
        │
        ▼
Clients retry
        │
        ▼
Traffic increases further
```

Timeouts, circuit breakers, bulkheads, load shedding, bounded retries and capacity headroom help prevent this behavior.

---

# Part 20: SRE and Kubernetes Reliability

## 99. Kubernetes as a reliability platform

Kubernetes provides several capabilities that support SRE.

| Kubernetes feature | Reliability benefit |
|---|---|
| Deployments | Declarative application management |
| ReplicaSets | Maintain desired replica count |
| Liveness probes | Detect unhealthy containers |
| Readiness probes | Remove unready endpoints from normal Service routing |
| Startup probes | Protect slow-starting applications |
| HPA | Scale application replicas |
| Resource requests | Improve scheduling decisions |
| Resource limits | Bound resource consumption |
| PodDisruptionBudget | Limit supported voluntary disruptions |
| Topology spread | Distribute workloads |
| Rolling updates | Reduce deployment interruptions |
| Rollback | Restore previous Deployment configuration |

Kubernetes provides mechanisms for reliability, but it does not automatically make an application reliable.

---

## 100. Self-healing

```text
Desired replicas: 3
Actual replicas: 2
        │
        ▼
ReplicaSet controller detects difference
        │
        ▼
Creates replacement Pod
        │
        ▼
Desired state restored
```

Self-healing works well for transient infrastructure and process failures.

It cannot permanently correct defective application code.

---

## 101. Liveness vs readiness vs startup probes

| Probe | Question |
|---|---|
| Liveness | Should this container be restarted? |
| Readiness | Should this Pod receive normal service traffic? |
| Startup | Has the application completed startup? |

Example:

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8000
  periodSeconds: 5
  failureThreshold: 30

livenessProbe:
  httpGet:
    path: /health
    port: 8000
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /ready
    port: 8000
  periodSeconds: 5
  failureThreshold: 2
```

Avoid making liveness depend directly on every external dependency.

If the database fails, restarting every application container may create a restart storm without restoring database connectivity.

---

## 102. PodDisruptionBudget

A PDB helps preserve application availability during supported voluntary disruptions.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget

metadata:
  name: payment-pdb

spec:
  minAvailable: 2

  selector:
    matchLabels:
      app: payment-service
```

If three replicas are running, the PDB attempts to preserve at least two available replicas during operations that respect the Kubernetes Eviction API.

It does not guarantee protection from sudden node failures or every type of Pod deletion.

---

## 103. Topology spread constraints

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule

    labelSelector:
      matchLabels:
        app: payment-service
```

This helps distribute replicas across nodes.

For multi-AZ clusters, zone topology can also be used.

---

## 104. Resource requests and limits

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"

  limits:
    cpu: "1000m"
    memory: "512Mi"
```

Requests help Kubernetes decide where workloads can be scheduled.

CPU limits can cause throttling.

Memory limits can result in OOM termination if exceeded.

Poorly configured resource limits can themselves cause reliability problems.

---

# Part 21: Reliable Software Releases

## 105. Why deployments are important to SRE

Production changes are a common source of incidents.

Changes include:

```text
Application deployments
Database schema migrations
Infrastructure updates
Firewall modifications
Configuration changes
Certificate rotation
Dependency upgrades
```

The objective is not to stop changes. It is to make changes safer, smaller, observable and recoverable.

---

## 106. Deployment strategies

| Strategy | Description |
|---|---|
| Recreate | Stop old version and start new version |
| Rolling update | Gradually replace old replicas |
| Blue-green | Maintain old and new environments |
| Canary | Expose a small portion of traffic to new version |
| Progressive delivery | Increase exposure based on verification |
| Feature flags | Control feature activation independently of deployment |
| Shadow traffic | Send copies of traffic for safe comparison |

Shadow testing must prevent duplicate side effects, especially for payment operations.

---

## 107. Rolling deployment

```text
Initial state:

V1 V1 V1

During deployment:

V1 V1 V2
V1 V2 V2

Final state:

V2 V2 V2
```

Example:

```yaml
strategy:
  type: RollingUpdate

  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

This configuration aims to preserve desired available capacity during rollout, provided sufficient resources and healthy readiness behavior.

---

## 108. Blue-green deployment

```text
                 Load Balancer
                       │
              ┌────────┴────────┐
              ▼                 ▼
          Blue: V1          Green: V2
           Active             Testing
```

After validation:

```text
Load Balancer → Green: V2
```

Rollback may involve switching traffic back to Blue.

Database changes must remain compatible with the rollback strategy.

---

## 109. Canary deployment

```text
                     Traffic
                        │
                ┌───────┴───────┐
                ▼               ▼
              V1: 95%         V2: 5%
```

Monitor the canary using:

```text
Error rate
P95/P99 latency
Transaction correctness
Resource utilization
Database connection behavior
SLO burn rate
```

If the canary remains healthy:

```text
5% → 10% → 25% → 50% → 100%
```

If it fails:

```text
Canary traffic → 0%
Stable version → 100%
```

Kubernetes replica counts alone do not guarantee exact traffic percentages.

Istio, Gateway API implementations, Argo Rollouts and other progressive delivery tools can provide more controlled traffic management.

---

## 110. Istio and reliability

Istio provides traffic management and resilience capabilities.

| Capability | SRE benefit |
|---|---|
| Weighted routing | Canary deployments |
| Request timeouts | Limit dependency waiting |
| Retry policies | Recover from selected transient failures |
| Outlier detection | Temporarily eject unhealthy endpoints |
| Connection pool policies | Control resource consumption |
| mTLS | Secure service communication |
| Telemetry | Observe service-to-service traffic |
| Fault injection | Controlled resilience testing |

A service mesh introduces additional operational complexity. It should be adopted when its capabilities justify that complexity.

---

## 111. Feature flags

Feature flags separate deployment from feature activation.

```text
Application V2 deployed
        │
        ▼
New feature disabled
        │
        ▼
Enable for selected users
        │
        ▼
Observe reliability
        │
        ├── Healthy → Expand rollout
        └── Unhealthy → Disable feature
```

Examples of feature management technologies include OpenFeature-compatible implementations, Unleash and LaunchDarkly.

Feature flags should have owners and removal plans to avoid long-term configuration complexity.

---

# Part 22: CI/CD and Reliability Engineering

## 112. Reliability gates in CI/CD

```text
Developer Commit
       │
       ▼
GitHub Actions
       │
       ├── Unit Tests
       ├── Integration Tests
       ├── Security Scanning
       ├── Build Container Image
       ├── Performance Tests
       └── Configuration Validation
                 │
                 ▼
           Canary Deployment
                 │
                 ▼
          Reliability Verification
                 │
          ┌──────┴──────┐
          ▼             ▼
       Healthy        Unhealthy
          │             │
          ▼             ▼
      Full Rollout    Rollback
```

---

## 113. Automated deployment verification

A deployment pipeline should verify more than successful execution of:

```bash
kubectl apply -f deployment.yaml
```

It should also verify:

```bash
kubectl rollout status \
  deployment/payment-service \
  -n banking \
  --timeout=180s
```

Then evaluate application health, synthetic requests, error rate and latency.

A Kubernetes rollout can complete successfully while the application still contains a business logic defect.

---

## 114. DORA delivery performance metrics

DORA metrics help organizations understand software delivery performance.

| Metric | Meaning |
|---|---|
| Deployment frequency | How often changes are deployed |
| Change lead time | Time from committed change to production |
| Change fail rate | Percentage of deployments requiring intervention |
| Failed deployment recovery time | Time to recover from a failed deployment |
| Deployment rework rate | Percentage of unplanned deployments associated with addressing production issues |

These complement SRE reliability measurements.

| DORA | SRE |
|---|---|
| How effectively are we delivering changes? | How reliably is the service operating? |

A high deployment frequency is beneficial only when accompanied by acceptable reliability and recovery performance.

---

# Part 23: Disaster Recovery

## 115. What is disaster recovery?

Disaster recovery is the process of restoring applications, infrastructure and data after a major disruption.

Examples:

```text
Availability Zone failure
Regional outage
Database corruption
Accidental infrastructure deletion
Storage failure
Ransomware incident
Critical configuration loss
```

---

## 116. Recovery Time Objective (RTO)

RTO defines the target maximum acceptable time to restore a service after a disruption.

Example:

```text
Payment service RTO = 30 minutes
```

The recovery architecture and procedures should support restoration within this objective.

---

## 117. Recovery Point Objective (RPO)

RPO defines the maximum acceptable data loss measured in time.

Example:

```text
Database RPO = 5 minutes
```

The recovery solution should limit data loss to no more than the defined recovery window under the covered failure scenarios.

---

## 118. RTO vs RPO

```text
Last Recoverable Data      Disaster         Service Restored
          │                   │                    │
          ├────── RPO ────────┤─────── RTO ────────┤
```

| Objective | Question |
|---|---|
| RTO | How quickly must the service be restored? |
| RPO | How much recent data loss can be tolerated? |

---

## 119. Banking disaster recovery example

| Service | Illustrative RTO | Illustrative RPO |
|---|---:|---:|
| Payment ledger | 15 minutes | Near-zero or stricter requirement |
| Authentication | 30 minutes | 5 minutes |
| Transaction reporting | 4 hours | 1 hour |
| Internal analytics | 24 hours | 24 hours |

Actual requirements must be established through business impact analysis, regulatory obligations and data correctness requirements.

---

## 120. Disaster recovery strategies

| Strategy | Description | Relative cost |
|---|---|---|
| Backup and restore | Rebuild infrastructure and restore data | Lower |
| Pilot light | Maintain essential recovery components | Low to medium |
| Warm standby | Maintain reduced-capacity recovery environment | Medium to high |
| Multi-site active-active | Multiple environments actively serve traffic | High |

RTO and RPO depend on the actual implementation and tested recovery procedures, not simply the name of the strategy.

---

## 121. AWS disaster recovery architecture

```text
Primary AWS Region
│
├── Application Load Balancer
├── Kubernetes / EC2
├── Database
└── Backup Storage
          │
          │ Replication / Backup
          ▼
Secondary AWS Region
│
├── Recovery Infrastructure
├── Recoverable Database
└── Recovery Storage
```

Terraform can recreate infrastructure.

Ansible can configure servers.

GitHub Actions can deploy application artifacts.

Database-native recovery tools restore data.

DNS or traffic-management mechanisms redirect customers.

---

## 122. Backup vs replication

| Feature | Backup | Replication |
|---|---|---|
| Purpose | Recover historical data | Maintain another copy |
| Protects against accidental deletion | Yes, if retained and protected | Not necessarily |
| Protects against corruption | Historical versions may help | Corruption may replicate |
| Recovery speed | Depends on restore process | Often faster |
| Replaces disaster recovery testing | No | No |

A replicated database is not a replacement for backups.

---

## 123. Kubernetes disaster recovery

Important components include:

| Component | Recovery method |
|---|---|
| Kubernetes manifests | Git or GitOps repository |
| etcd state | Verified etcd snapshots |
| Persistent application data | Storage or database-native backups |
| Container images | Registry |
| Secrets | Approved secret-management system |
| Infrastructure | Terraform |
| Node configuration | Ansible |
| Monitoring dashboards | Grafana provisioning or backups |

An etcd snapshot does not automatically contain application database files stored in PersistentVolumes.

---

# Part 24: Chaos Engineering

## 124. What is chaos engineering?

Chaos engineering is the practice of conducting controlled experiments to understand how a system behaves during failures.

The objective is to discover reliability weaknesses before uncontrolled failures expose them.

```text
Define expected healthy behavior
            │
            ▼
Form a hypothesis
            │
            ▼
Introduce controlled failure
            │
            ▼
Observe system behavior
            │
            ▼
Compare against hypothesis
            │
            ▼
Improve system design
```

---

## 125. Chaos engineering vs random destruction

| Chaos engineering | Random destruction |
|---|---|
| Defined hypothesis | No hypothesis |
| Controlled scope | Uncontrolled impact |
| Monitoring enabled | Limited visibility |
| Abort conditions | No stop conditions |
| Authorized experiment | Unapproved changes |
| Learning objective | Failure without clear purpose |

Chaos experiments should start in disposable environments and expand only with appropriate authorization and safeguards.

---

## 126. Steady state

A steady state describes expected normal behavior.

Example:

```text
Payment success rate: >99.9%
P99 latency:          <500 ms
Available replicas:   At least 2
```

---

## 127. Chaos experiment hypothesis

```text
If one payment application Pod is terminated,
the remaining replicas should continue serving
requests without unacceptable customer-facing errors.
```

The experiment verifies whether the architecture meets this expectation.

---

## 128. Common chaos experiments

| Experiment | Expected reliability mechanism |
|---|---|
| Terminate one Pod | ReplicaSet recovery |
| Drain worker node | Rescheduling and disruption controls |
| Introduce CPU pressure | Resource management and scaling |
| Introduce network latency | Timeouts and circuit breakers |
| Stop a test database | Dependency failure handling |
| Increase request traffic | Autoscaling and load shedding |
| Interrupt a monitoring exporter | Monitoring failure detection |

---

## 129. Chaos engineering tools

| Tool | Suitable scenario |
|---|---|
| Chaos Mesh | Kubernetes failure experiments |
| LitmusChaos | Kubernetes chaos workflows |
| AWS Fault Injection Service | Controlled AWS experiments |
| Gremlin | Managed resilience testing |
| Istio fault injection | Service-level delay and abort experiments |
| Linux stress-ng | Controlled resource pressure |
| Toxiproxy | Dependency network failure simulation |

---

## 130. Blast radius

Blast radius is the scope of impact caused by a failure or experiment.

```text
Single container
      ↓
Single Pod
      ↓
Single node
      ↓
Single service
      ↓
Availability Zone
      ↓
Region
```

Start with the smallest meaningful blast radius.

Define experiment duration, expected behavior, monitoring signals, abort conditions and recovery procedures before introducing a failure.

---

# Part 25: Security and Reliability

## 131. Why security matters to SRE

Security incidents can directly affect reliability.

Examples:

```text
Compromised credentials
Unauthorized infrastructure deletion
Expired certificates
Denial-of-service attacks
Data corruption
Malicious configuration changes
```

Reliability and security should be designed together.

---

## 132. Important security practices

| Practice | Reliability benefit |
|---|---|
| Least privilege | Limits damage from mistakes and compromised identities |
| Secret rotation | Reduces credential exposure |
| Network segmentation | Limits failure and compromise propagation |
| Immutable backups | Protects recovery data |
| Infrastructure as Code | Provides reproducible configuration |
| Audit logging | Supports investigation |
| Image scanning | Reduces vulnerable deployments |
| Certificate monitoring | Prevents expiry-related outages |
| MFA | Protects privileged access |

---

## 133. Sensitive data in observability

For banking systems:

| Data | Handling |
|---|---|
| Passwords, OTPs and PINs | Never log |
| Access tokens | Never log raw values |
| CVV | Never log |
| Database credentials | Never log |
| Full account or card numbers | Exclude or appropriately protect |
| Customer identifiers | Minimize and restrict |
| Error codes | Useful for investigation |
| Trace IDs | Useful for correlation |

Monitoring and logging systems must enforce appropriate access controls, retention and encryption.

Customer IDs and transaction IDs should not be used as ordinary high-cardinality Prometheus labels.

---

# Part 26: Complete End-to-End SRE Hands-on Lab

We will now create a small banking application and intentionally introduce controlled failures.

Unlike the conceptual examples above, this lab defines the application metrics required for the PromQL queries.

## 134. Lab objectives

Participants will learn how to:

- Deploy an instrumented banking application.
- Collect application and infrastructure metrics.
- Create Grafana dashboards.
- Measure availability and latency SLIs.
- Calculate error-budget consumption.
- Configure alerts.
- Simulate controlled incidents.
- Investigate metrics and logs.
- Restore the application.
- Prepare an incident postmortem.

---

## 135. Infrastructure requirements

| Component | Requirement |
|---|---|
| Cloud | AWS EC2 |
| Region | us-east-1 |
| Operating system | Ubuntu 24.04 |
| Instance | t3.medium recommended |
| Memory | 4 GiB |
| Storage | 25–30 GiB recommended |
| Runtime | Docker |
| Orchestration | Docker Compose |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Exporter | Node Exporter |

We will use one EC2 instance to minimize infrastructure requirements and classroom complexity.

This is not a highly available production architecture.

---

## 136. Lab architecture

```text
                  Trainer / Participant
                          │
                          ▼
                    SSH Port Tunnel
                          │
                          ▼
                     AWS EC2
                          │
                     Docker Compose
                          │
      ┌───────────┬───────┴──────┬──────────────┐
      ▼           ▼              ▼              ▼
 Banking App   Prometheus      Grafana     Node Exporter
   :8000         :9090          :3000          :9100
      │           │
      └──metrics──┘
      │
      ▼
 Synthetic Payment Requests
```

The application does not connect to a real bank or database and does not process real financial transactions.

---

## 137. Create the project

```bash
mkdir -p ~/sre-lab
cd ~/sre-lab
```

Directory structure:

```text
sre-lab/
├── app.py
├── requirements.txt
├── Dockerfile
├── compose.yaml
├── prometheus.yml
└── generate-traffic.sh
```

---

## 138. Create the banking application

Create `app.py`:

```python
import logging
import random
import threading
import time

from flask import Flask, jsonify, request
from prometheus_client import (
    Counter,
    Gauge,
    Histogram,
    generate_latest,
    CONTENT_TYPE_LATEST,
)

app = Flask(__name__)

logging.basicConfig(level=logging.INFO)

REQUESTS = Counter(
    "bank_http_requests_total",
    "Total simulated banking requests",
    ["service", "status"],
)

TRANSACTIONS = Counter(
    "bank_transactions_total",
    "Total simulated transactions",
    ["status"],
)

LATENCY = Histogram(
    "bank_request_duration_seconds",
    "Simulated banking request duration",
    ["service"],
    buckets=(
        0.05, 0.1, 0.25, 0.5,
        1, 2, 3, 5, 10
    ),
)

ACTIVE_REQUESTS = Gauge(
    "bank_active_requests",
    "Currently active banking requests",
)

DB_CONNECTIONS = Gauge(
    "bank_database_connections",
    "Simulated database connections in use",
)

DB_CONNECTION_LIMIT = Gauge(
    "bank_database_connection_limit",
    "Simulated database connection limit",
)

DB_ERRORS = Counter(
    "bank_database_connection_errors_total",
    "Simulated database connection errors",
)

DB_CONNECTION_LIMIT.set(5)

database_pool = threading.BoundedSemaphore(5)

mode_lock = threading.Lock()

current_mode = "normal"

VALID_MODES = {
    "normal",
    "slow",
    "errors",
    "database",
    "pool",
}


@app.get("/health")
def health():
    return jsonify(status="healthy")


@app.get("/metrics")
def metrics():
    return generate_latest(), 200, {
        "Content-Type": CONTENT_TYPE_LATEST
    }


@app.get("/mode")
def get_mode():
    with mode_lock:
        return jsonify(mode=current_mode)


@app.post("/mode/<mode>")
def set_mode(mode):
    global current_mode

    if mode not in VALID_MODES:
        return jsonify(error="Invalid mode"), 400

    with mode_lock:
        current_mode = mode

    app.logger.warning(
        "simulation_mode_changed mode=%s",
        mode,
    )

    return jsonify(mode=mode)


@app.get("/payment")
def payment():
    started = time.perf_counter()

    status = 200
    acquired = False

    ACTIVE_REQUESTS.inc()

    try:
        with mode_lock:
            mode = current_mode

        if mode == "database":
            status = 503
            DB_ERRORS.inc()

            app.logger.error(
                "service=payment error=DB_UNAVAILABLE"
            )

            return jsonify(
                error="Database unavailable"
            ), status

        if mode == "errors" and random.random() < 0.3:
            status = 500

            app.logger.error(
                "service=payment error=INTERNAL_ERROR"
            )

            return jsonify(
                error="Simulated internal error"
            ), status

        acquired = database_pool.acquire(
            timeout=0.2
        )

        if not acquired:
            status = 503
            DB_ERRORS.inc()

            app.logger.error(
                "service=payment error=POOL_EXHAUSTED"
            )

            return jsonify(
                error="Connection pool exhausted"
            ), status

        DB_CONNECTIONS.inc()

        if mode == "slow":
            time.sleep(1.5)

        elif mode == "pool":
            time.sleep(3)

        else:
            time.sleep(
                random.uniform(0.02, 0.08)
            )

        return jsonify(
            status="success",
            message="Simulated payment processed",
        )

    except Exception:
        status = 500
        app.logger.exception(
            "service=payment error=UNEXPECTED_ERROR"
        )
        return jsonify(error="Unexpected error"), status

    finally:
        if acquired:
            DB_CONNECTIONS.dec()
            database_pool.release()

        ACTIVE_REQUESTS.dec()

        REQUESTS.labels(
            service="payment",
            status=str(status),
        ).inc()

        TRANSACTIONS.labels(
            status="success" if status == 200 else "failed"
        ).inc()

        LATENCY.labels(
            service="payment"
        ).observe(
            time.perf_counter() - started
        )


for code in ("200", "500", "503"):
    REQUESTS.labels(
        service="payment",
        status=code,
    )

for status in ("success", "failed"):
    TRANSACTIONS.labels(status=status)
```

### Understanding the application

| Component | Responsibility |
|---|---|
| Flask | Provides HTTP endpoints |
| Counter | Counts requests, errors and transactions |
| Histogram | Measures request latency |
| Gauge | Tracks active requests and connection usage |
| Semaphore | Simulates a limited database connection pool |
| `/payment` | Simulates a payment request |
| `/health` | Returns process-level health |
| `/metrics` | Exposes Prometheus metrics |
| `/mode` | Displays current simulation mode |
| `/mode/<mode>` | Changes the simulated failure condition |

The failure-control endpoints are deliberately unauthenticated for this isolated localhost lab. They must not be exposed publicly or included in a real banking application.

---

## 139. Create requirements.txt

```text
Flask>=3.1,<4
prometheus-client>=0.21,<1
gunicorn>=23,<24
```

These are illustrative compatible dependency ranges rather than a live-verified dependency lock.

---

## 140. Create the Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install \
    --no-cache-dir \
    -r requirements.txt

RUN useradd \
    --uid 10001 \
    --create-home \
    appuser

COPY app.py .

USER appuser

EXPOSE 8000

CMD [
  "gunicorn",
  "--bind", "0.0.0.0:8000",
  "--workers", "1",
  "--threads", "20",
  "app:app"
]
```

For compatibility with Dockerfile parsing, write the final `CMD` instruction on a single line:

```dockerfile
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--threads", "20", "app:app"]
```

We deliberately use one worker with multiple threads so that the simulation mode, semaphore and in-memory Prometheus metrics are shared within one process.

A multi-process production deployment requires appropriate metrics aggregation and externalized application state.

---

## 141. Create prometheus.yml

```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 15s

scrape_configs:

  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090

  - job_name: banking
    static_configs:
      - targets:
          - application:8000

  - job_name: node
    static_configs:
      - targets:
          - node-exporter:9100
```

We use a five-second scrape interval to make classroom incidents visible quickly.

Production scrape intervals should be selected based on operational requirements and collection cost.

---

## 142. Create compose.yaml

```yaml
services:

  application:
    build: .
    restart: unless-stopped

    ports:
      - "127.0.0.1:8000:8000"

    networks:
      - monitoring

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

    pid: host

    command:
      - "--path.rootfs=/host"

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

---

## 143. Start the environment

```bash
docker compose config
```

```bash
docker compose up -d --build
```

Verify:

```bash
docker compose ps
```

Check application logs:

```bash
docker compose logs application
```

Test application:

```bash
curl http://localhost:8000/health
```

Expected response:

```json
{"status":"healthy"}
```

Test a simulated payment:

```bash
curl http://localhost:8000/payment
```

Expected response:

```json
{
  "message": "Simulated payment processed",
  "status": "success"
}
```

Check metrics:

```bash
curl -s http://localhost:8000/metrics \
  | grep '^bank_'
```

---

## 144. Access Grafana and Prometheus

From your laptop:

```bash
ssh -i key.pem \
  -L 3000:localhost:3000 \
  -L 9090:localhost:9090 \
  ubuntu@EC2_PUBLIC_IP
```

Open Grafana:

```text
http://localhost:3000
```

Open Prometheus:

```text
http://localhost:9090
```

Fresh Grafana default credentials:

```text
Username: admin
Password: admin
```

Add the Prometheus data source:

```text
http://prometheus:9090
```

Verify in Prometheus:

```promql
up
```

All three configured targets should return `1`.

---

## 145. Generate continuous application traffic

Create `generate-traffic.sh`:

```bash
#!/usr/bin/env bash

while true
do
    curl \
        --silent \
        --output /dev/null \
        --max-time 5 \
        http://localhost:8000/payment

    sleep 0.2
done
```

Make executable:

```bash
chmod +x generate-traffic.sh
```

Start traffic in a separate terminal:

```bash
./generate-traffic.sh
```

This generates sequential synthetic requests.

Press `Ctrl+C` to stop the generator.

Allow Prometheus to collect sufficient samples before creating and evaluating rate-based panels.

---

# Part 27: Build the SRE Dashboard

## 146. Panel 1 — Traffic

```promql
sum(
  rate(bank_http_requests_total[1m])
)
```

Visualization:

```text
Time series
```

Unit:

```text
Requests/sec
```

---

## 147. Panel 2 — Error percentage

```promql
100 *
sum(
  rate(bank_http_requests_total{status=~"5.."}[1m])
)
/
sum(
  rate(bank_http_requests_total[1m])
)
```

Visualization:

```text
Time series
```

Unit:

```text
Percent (0–100)
```

---

## 148. Panel 3 — P95 latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(bank_request_duration_seconds_bucket[1m])
  )
)
```

Unit:

```text
Seconds
```

---

## 149. Panel 4 — P99 latency

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(bank_request_duration_seconds_bucket[1m])
  )
)
```

---

## 150. Panel 5 — Availability SLI

For our shortened classroom measurement window:

```promql
100 *
sum(
  increase(bank_http_requests_total{status="200"}[10m])
)
/
sum(
  increase(bank_http_requests_total[10m])
)
```

We use ten minutes rather than 30 days so that participants can observe the effect of incidents during the training session.

---

## 151. Panel 6 — Latency SLI

Percentage of requests completed within 500 milliseconds:

```promql
100 *
sum(
  increase(
    bank_request_duration_seconds_bucket{
      le="0.5"
    }[10m]
  )
)
/
sum(
  increase(
    bank_request_duration_seconds_count[10m]
  )
)
```

---

## 152. Panel 7 — Database pool saturation

```promql
100 *
bank_database_connections
/
bank_database_connection_limit
```

Visualization:

```text
Gauge
```

---

## 153. Panel 8 — Active requests

```promql
bank_active_requests
```

---

## 154. Panel 9 — Database connection errors

```promql
sum(
  rate(bank_database_connection_errors_total[1m])
)
```

---

## 155. Panel 10 — Error budget consumption

Assume a classroom SLO of 99%.

```promql
100 *
(
  sum(
    increase(bank_http_requests_total{status=~"5.."}[10m])
  )
  /
  sum(
    increase(bank_http_requests_total[10m])
  )
)
/
0.01
```

Interpretation:

| Result | Meaning |
|---:|---|
| 0% | No budget consumed |
| 50% | Half the budget consumed |
| 100% | Entire budget consumed |
| 300% | Three times the permitted failures |

---

## 156. Panel 11 — Burn rate

```promql
(
  sum(
    rate(bank_http_requests_total{status=~"5.."}[1m])
  )
  /
  sum(
    rate(bank_http_requests_total[1m])
  )
)
/
0.01
```

For the lab's 99% SLO, a 30% observed error rate represents a 30x burn rate.

---

## 157. Panel 12 — Application scrape availability

```promql
up{job="banking"}
```

Value mapping:

```text
1 → UP
0 → DOWN
```

Remember that `up=1` only means Prometheus can scrape the application. It does not prove that payment requests are successful.

---

## 158. Recommended dashboard layout

```text
┌────────────────┬────────────────┬────────────────┐
│ Availability   │ Error Budget   │ Burn Rate      │
├────────────────┼────────────────┼────────────────┤
│ Requests/sec   │ Error Rate     │ P99 Latency    │
├────────────────┴────────────────┴────────────────┤
│ Request Traffic Over Time                         │
├──────────────────────────────────────────────────┤
│ P95 and P99 Latency                               │
├──────────────────────────────────────────────────┤
│ Error Rate                                        │
├─────────────────────────┬────────────────────────┤
│ DB Pool Saturation      │ Active Requests        │
├─────────────────────────┼────────────────────────┤
│ DB Connection Errors    │ Application Status     │
└─────────────────────────┴────────────────────────┘
```

---

# Part 28: Configure SRE Alerts

## 159. Alert rules

Create the following Grafana-managed alert rules.

| Alert | Condition | Pending period |
|---|---|---|
| ApplicationDown | `up{job="banking"}` below 1 | 15 seconds |
| HighErrorRate | Error percentage above 5% | 30 seconds |
| HighLatency | P99 above 0.5 seconds | 30 seconds |
| DatabasePoolSaturated | Pool utilization above 80% | 15 seconds |
| HighBurnRate | Burn rate above 5x | 30 seconds |

Use an evaluation interval of approximately 10–15 seconds where supported by the installed configuration.

These intentionally short durations are for demonstrations. Production alerting should use suitable SLO windows and carefully designed notification policies.

---

# Part 29: Incident 1 — Application Latency Degradation

## 160. Introduce the incident

Keep the traffic generator running.

Execute:

```bash
curl -X POST \
  http://localhost:8000/mode/slow
```

The application now delays successful requests by approximately 1.5 seconds.

---

## 161. Observe Grafana

| Metric | Expected behavior |
|---|---|
| P95 latency | Increases |
| P99 latency | Increases |
| Latency SLI | Decreases |
| Error rate | May remain zero |
| Application scrape status | Remains UP |
| Traffic | Sequential generator may complete fewer requests |

This demonstrates that an available application can still violate its latency SLO.

---

## 162. Troubleshoot

Check the endpoint:

```bash
curl -s \
  -o /dev/null \
  -w 'Total time: %{time_total}s\n' \
  http://localhost:8000/payment
```

Check the simulation mode:

```bash
curl http://localhost:8000/mode
```

Check logs:

```bash
docker compose logs \
  --since=5m \
  application
```

Check resource utilization:

```bash
docker stats --no-stream
```

CPU may remain relatively low because the application is waiting rather than performing CPU-intensive work.

---

## 163. Restore the application

```bash
curl -X POST \
  http://localhost:8000/mode/normal
```

Verify that latency gradually returns to normal as the Prometheus query window moves forward.

---

# Part 30: Incident 2 — Increased Application Error Rate

## 164. Introduce the incident

```bash
curl -X POST \
  http://localhost:8000/mode/errors
```

Approximately 30% of payment requests now return HTTP 500.

---

## 165. Expected monitoring behavior

| Metric | Expected behavior |
|---|---|
| HTTP error rate | Approximately 30% with enough requests |
| Availability SLI | Decreases |
| Error budget | Consumed rapidly |
| Burn rate | Approaches 30x for the lab SLO |
| Application status | Remains UP |

---

## 166. Troubleshoot

```bash
docker compose logs \
  --since=5m \
  application
```

Expected log entries include:

```text
service=payment error=INTERNAL_ERROR
```

PromQL:

```promql
sum by (status) (
  rate(bank_http_requests_total[1m])
)
```

This identifies the distribution of response codes.

---

## 167. Restore

```bash
curl -X POST \
  http://localhost:8000/mode/normal
```

Verify error rate decreases.

Notice that the rolling error budget does not immediately recover. Failed requests remain part of the ten-minute measurement window until they age out.

---

# Part 31: Incident 3 — Database Dependency Failure

## 168. Introduce the incident

```bash
curl -X POST \
  http://localhost:8000/mode/database
```

All simulated payment requests now return HTTP 503.

---

## 169. Expected behavior

| Metric | Expected behavior |
|---|---|
| Payment error rate | Approaches 100% |
| Database connection errors | Increases |
| Availability SLI | Decreases |
| Application health endpoint | Remains healthy |
| Prometheus scrape status | Remains UP |
| Request latency | May decrease because requests fail quickly |

This is an important SRE lesson.

Low latency is not necessarily evidence of a healthy application.

A system that rejects every request immediately may have excellent latency and terrible reliability.

---

## 170. Troubleshoot

```bash
curl -i http://localhost:8000/payment
```

Expected response:

```text
HTTP/1.1 503 SERVICE UNAVAILABLE
```

Check application health:

```bash
curl http://localhost:8000/health
```

Check logs:

```bash
docker compose logs \
  --since=5m \
  application
```

Expected log:

```text
service=payment error=DB_UNAVAILABLE
```

The application process is healthy, but its simulated dependency is unavailable.

---

## 171. Restore

```bash
curl -X POST \
  http://localhost:8000/mode/normal
```

In a real Oracle database incident, engineers would investigate listener connectivity, DNS, network rules, database state, active sessions and connection pool behavior.

---

# Part 32: Incident 4 — Connection Pool Exhaustion

## 172. Introduce the incident

Stop the sequential traffic generator temporarily.

Change the mode:

```bash
curl -X POST \
  http://localhost:8000/mode/pool
```

Generate concurrent requests:

```bash
seq 1 100 | xargs -P 15 -I {} \
  curl \
    -s \
    -o /dev/null \
    --max-time 10 \
    -w '%{http_code}\n' \
    http://localhost:8000/payment
```

### Command explanation

| Component | Meaning |
|---|---|
| `seq 1 100` | Generates 100 input values |
| `xargs -P 15` | Runs up to 15 commands concurrently |
| `-I {}` | Executes a command for each input |
| `curl` | Sends an HTTP request |
| `-w` | Displays the response status |

The simulated database pool allows only five concurrent connections.

Successful requests hold their connection for approximately three seconds.

Other requests may fail when they cannot acquire a connection within the configured timeout.

---

## 173. Observe the incident

| Metric | Expected behavior |
|---|---|
| Active requests | Increases |
| Database pool saturation | Approaches 100% |
| Database connection errors | Increases |
| HTTP 503 responses | Increase |
| P99 latency | Increases |
| CPU | May remain relatively low |

---

## 174. Investigate

```promql
bank_database_connections
```

```promql
bank_database_connection_limit
```

```promql
bank_active_requests
```

```promql
rate(bank_database_connection_errors_total[1m])
```

Check logs:

```bash
docker compose logs \
  --since=5m \
  application
```

Expected error:

```text
service=payment error=POOL_EXHAUSTED
```

---

## 175. Possible production solutions

| Cause | Potential solution |
|---|---|
| Slow database queries | Query optimization |
| Connection leak | Correct connection cleanup |
| Excessive concurrency | Admission control |
| Incorrect pool configuration | Tune pool limits |
| Database capacity limit | Scale or optimize database |
| Long request deadlines | Configure appropriate timeouts |

Increasing the pool size is not always the correct solution. It may transfer the overload to the database.

---

## 176. Restore

```bash
curl -X POST \
  http://localhost:8000/mode/normal
```

Restart the sequential traffic generator.

---

# Part 33: Incident 5 — Application Unavailability

## 177. Stop the application

```bash
docker compose stop application
```

Check:

```bash
docker compose ps
```

Prometheus should eventually report:

```promql
up{job="banking"}
```

```text
0
```

---

## 178. Observe monitoring limitations

When the application stops, it can no longer expose its request counters.

The application error-rate panel may show missing or stale data instead of 100% errors.

This demonstrates why application instrumentation alone is insufficient for measuring complete outages.

A production availability SLI should also use an external observation point such as:

```text
Load balancer metrics
API Gateway metrics
Blackbox Exporter
Synthetic monitoring
Service mesh telemetry
```

---

## 179. Troubleshoot

```bash
docker compose ps -a
```

```bash
docker compose logs application
```

```bash
curl --max-time 3 \
  http://localhost:8000/health
```

The request should fail while the application is stopped.

---

## 180. Restore the application

```bash
docker compose start application
```

Verify:

```bash
curl http://localhost:8000/health
```

```promql
up{job="banking"}
```

The target should return to `1`.

Prometheus counter functions such as `rate()` and `increase()` are designed to account for counter resets, although missing samples and outages still limit measurement accuracy.

---

# Part 34: Incident 6 — Monitoring Failure

## 181. Stop Prometheus

```bash
docker compose stop prometheus
```

The banking application may remain functional.

Grafana, however, cannot retrieve new Prometheus query results.

```text
Application: Healthy
Prometheus: Unavailable
Grafana: Data source failure
```

---

## 182. SRE lesson

The monitoring platform itself must be monitored.

Possible production solutions include:

```text
Highly available Prometheus
Independent external health checks
Monitoring heartbeat alerts
Dead-man's-switch notifications
Redundant alert routing
Long-term metrics storage
```

An alerting system that has completely failed cannot reliably notify engineers about its own failure.

---

## 183. Restore Prometheus

```bash
docker compose start prometheus
```

Check:

```bash
curl http://localhost:9090/-/ready
```

Verify Grafana can query metrics again.

---

# Part 35: Incident 7 — CPU Resource Pressure

## 184. Introduce controlled CPU pressure

Use a disposable training EC2 instance.

Install:

```bash
sudo apt update
sudo apt install -y stress-ng
```

Generate bounded CPU load:

```bash
stress-ng \
  --cpu 2 \
  --cpu-load 80 \
  --timeout 30s \
  --metrics-brief
```

The process automatically stops after 30 seconds.

---

## 185. Observe infrastructure metrics

CPU utilization:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(
      node_cpu_seconds_total{
        mode="idle"
      }[1m]
    )
  )
)
```

System load:

```promql
node_load1
```

Linux commands:

```bash
top
```

```bash
uptime
```

```bash
ps -eo pid,comm,%cpu,%mem \
  --sort=-%cpu | head
```

---

## 186. SRE lesson

High CPU utilization is an infrastructure symptom.

Whether it represents a customer-facing incident depends on its effect on latency, errors, throughput and reliability objectives.

On AWS t3 instances, CPU credit behavior can also affect sustained performance.

---

# Part 36: Complete Incident Management Exercise

## 187. Assign participant roles

Divide participants into groups.

| Participant | Role |
|---|---|
| Participant 1 | Incident Commander |
| Participant 2 | Application Engineer |
| Participant 3 | Infrastructure Engineer |
| Participant 4 | Communications Lead |
| Participant 5 | Scribe |

The trainer introduces one failure mode without revealing which one.

The participants must identify it using Grafana, Prometheus, Linux commands and application logs.

---

## 188. Incident investigation workflow

```text
Alert received
      │
      ▼
Identify affected SLI
      │
      ▼
Determine customer impact
      │
      ▼
Classify severity
      │
      ▼
Check golden signals
      │
      ▼
Identify affected component
      │
      ▼
Investigate metrics and logs
      │
      ▼
Form and verify hypothesis
      │
      ▼
Apply approved mitigation
      │
      ▼
Verify service recovery
      │
      ▼
Prepare postmortem
```

---

## 189. Incident evidence collection

Participants should record:

| Evidence | Example |
|---|---|
| Incident start | Timestamp |
| Detection time | Alert timestamp |
| Acknowledgement | Engineer response time |
| Error rate | Grafana screenshot |
| Latency | P95/P99 graph |
| Availability | SLI measurement |
| Error budget | Consumption percentage |
| Application logs | Relevant sanitized errors |
| Mitigation | Action performed |
| Recovery time | Verified restoration timestamp |
| Contributing factors | Investigation findings |

---

## 190. Incident assessment

| Scenario | Expected diagnosis |
|---|---|
| High latency, no errors | Slow application or dependency |
| High 500 errors | Application failure |
| High 503 errors and DB errors | Dependency failure |
| High pool utilization | Connection pool exhaustion |
| Application target down | Application unavailable |
| Grafana data source failure | Monitoring infrastructure issue |
| High CPU with normal SLIs | Infrastructure pressure without demonstrated customer impact |

The objective is to teach participants to correlate evidence rather than guess the cause based on a single metric.

---

## 191. Lab cleanup

Stop the traffic generator with `Ctrl+C`.

Stop the Compose environment:

```bash
docker compose down
```

This preserves named volumes.

To intentionally remove all lab metrics and Grafana configuration:

```bash
docker compose down -v
```

Only use the second command when the stored lab data is no longer required.

Terminate the EC2 instance when the training environment is no longer needed to avoid unnecessary AWS charges.

---

# Part 37: Production SRE Architecture

## 192. Complete banking architecture

```text
                        Customers
                            │
                            ▼
                       DNS / CDN
                            │
                            ▼
                       WAF / ALB
                            │
                            ▼
                    Kubernetes Ingress
                            │
                            ▼
                       API Gateway
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
 Authentication          Payment            Account
    Service              Service            Service
         │                  │                  │
         └──────────────────┼──────────────────┘
                            ▼
                    Database Layer
                            │
                   Backup / Replication


Observability:

Applications ── Metrics ──► Prometheus / Mimir
Applications ── Logs ─────► Alloy ──► Loki
Applications ── Traces ───► OTel ───► Tempo
                                  │
                                  ▼
                               Grafana
                                  │
                                  ▼
                           Alert Management
                                  │
                                  ▼
                              SRE Team
```

---

## 193. Infrastructure and release automation

```text
Terraform
    │
    ▼
AWS Infrastructure
    │
    ▼
Ansible
    │
    ▼
Configured Linux Servers
    │
    ▼
Kubernetes Cluster


GitHub
    │
    ▼
GitHub Actions
    │
    ▼
Test / Build / Scan
    │
    ▼
Container Registry
    │
    ▼
Progressive Deployment
    │
    ▼
Reliability Verification
```

SRE connects these technologies through reliability objectives, operational feedback and engineering improvements.

---

# Part 38: SRE Maturity Model

## 194. Levels of SRE maturity

| Level | Characteristics |
|---|---|
| Level 1 — Reactive | Customer reports, manual recovery |
| Level 2 — Monitored | Basic dashboards and alerts |
| Level 3 — Automated | CI/CD, IaC and automated configuration |
| Level 4 — Reliability-driven | SLOs, error budgets and incident management |
| Level 5 — Resilient | Failure isolation, progressive delivery and tested recovery |
| Level 6 — Continuously improving | Advanced observability, controlled chaos experiments and ongoing reliability engineering |

This is an illustrative maturity model rather than a formal industry certification standard.

---

## 195. Common SRE anti-patterns

| Anti-pattern | Better approach |
|---|---|
| Alert on every CPU spike | Alert on sustained risk and customer impact |
| Target 100% availability without justification | Define business-appropriate SLOs |
| Restart services repeatedly | Investigate underlying causes |
| Treat every HTTP 200 as success | Measure business correctness |
| Store sensitive customer data in logs | Sanitize telemetry at source |
| Depend on one monitoring server | Monitor the monitoring platform |
| Retry every failed operation | Bounded, safe and idempotent retries |
| Deploy directly to all customers | Progressive delivery |
| Maintain backups without testing restores | Conduct recovery exercises |
| Blame individuals after incidents | Investigate systemic contributing factors |
| Increase infrastructure without analysis | Identify the actual bottleneck |
| Automate unsafe remediation | Use controlled, verified automation |

---

# Part 39: SRE Tools and Alternatives

## 196. Technology comparison

| Category | Primary technology | Alternatives |
|---|---|---|
| Metrics | Prometheus | VictoriaMetrics, Mimir, CloudWatch |
| Visualization | Grafana | Datadog, New Relic, Dynatrace |
| Logging | Loki | Elasticsearch, OpenSearch, Splunk |
| Tracing | Tempo | Jaeger, Zipkin, AWS X-Ray |
| Telemetry collection | OpenTelemetry, Alloy | Fluent Bit, Vector |
| Alerting | Grafana Alerting, Alertmanager | Managed monitoring alerting |
| Incident management | Structured on-call platform | PagerDuty, incident.io, Rootly |
| Load testing | k6 | Locust, JMeter, Gatling |
| Chaos engineering | Chaos Mesh | LitmusChaos, AWS FIS, Gremlin |
| Infrastructure | Terraform | OpenTofu, Pulumi, CloudFormation |
| Configuration | Ansible | Salt, Puppet, Chef |
| CI/CD | GitHub Actions | GitLab CI, Jenkins, Azure Pipelines |
| GitOps | Argo CD | Flux |
| Progressive delivery | Argo Rollouts | Flagger |
| Service mesh | Istio | Linkerd, Consul |
| Secrets | AWS Secrets Manager | Vault, Azure Key Vault |

There is no single tool that implements all of SRE.

SRE is the discipline that determines how these technologies should be used to achieve reliability.

---

# Part 40: SRE Cheat Sheet

## 197. Important formulas

| Concept | Formula |
|---|---|
| Request availability | Successful eligible requests / Total eligible requests |
| Time availability | Available time / Total time |
| Error rate | Failed eligible requests / Total eligible requests |
| Error budget fraction | `1 - SLO` |
| Error budget consumption | Observed error fraction / Allowed error fraction |
| Burn rate | Observed short-window error rate / Allowed error rate |
| MTTD | Total detection time / Number of incidents |
| MTTA | Total acknowledgement time / Number of incidents |
| MTTR | Total restoration time / Number of incidents |
| MTBF | Operating time / Number of failures |
| Headroom | Total capacity - Current demand |
| Little's Law | `L = λ × W` |

Multiply fractions by 100 when representing percentages.

---

## 198. Important SRE concepts

| Concept | Meaning |
|---|---|
| SLI | Actual reliability measurement |
| SLO | Reliability objective |
| SLA | Formal service commitment |
| Error budget | Permitted unreliability |
| Burn rate | Speed of error-budget consumption |
| Toil | Repetitive automatable operational work |
| Observability | Understanding system behavior |
| Incident | Unacceptable service disruption or threat |
| Mitigation | Reduce immediate incident impact |
| RCA | Investigate contributing causes |
| Postmortem | Document and learn from incidents |
| Runbook | Specific operational procedure |
| RTO | Target recovery duration |
| RPO | Maximum acceptable data-loss window |
| Fault tolerance | Continue operating despite failures |
| Resilience | Withstand and recover from failures |
| Chaos engineering | Controlled failure experimentation |
| Circuit breaker | Limit calls to failing dependencies |
| Idempotency | Safe repeated operation |
| Backpressure | Prevent producer overload |
| Load shedding | Reject or defer work to protect capacity |
| Bulkhead | Isolate resources and failures |
| Canary | Gradually expose new versions |
| Blast radius | Scope of failure impact |

---

# Part 41: Recommended SRE Learning Sequence

## 199. Foundation to advanced hands-on roadmap

| Lab | Activity |
|---:|---|
| 1 | Understand availability and reliability |
| 2 | Define application SLIs |
| 3 | Define availability and latency SLOs |
| 4 | Calculate error budgets |
| 5 | Calculate burn rates |
| 6 | Deploy Prometheus and Grafana |
| 7 | Monitor the four golden signals |
| 8 | Create RED dashboards |
| 9 | Create USE dashboards |
| 10 | Configure application alerts |
| 11 | Configure notification policies |
| 12 | Create an incident runbook |
| 13 | Automate Linux health checks |
| 14 | Identify and measure toil |
| 15 | Simulate application latency |
| 16 | Simulate HTTP errors |
| 17 | Simulate database failure |
| 18 | Simulate connection pool exhaustion |
| 19 | Simulate application unavailability |
| 20 | Simulate monitoring failure |
| 21 | Perform controlled CPU pressure testing |
| 22 | Perform application load testing |
| 23 | Calculate required application capacity |
| 24 | Configure Kubernetes probes |
| 25 | Configure Kubernetes autoscaling |
| 26 | Configure PodDisruptionBudgets |
| 27 | Test worker node failure |
| 28 | Implement rolling deployment |
| 29 | Implement canary deployment |
| 30 | Configure Istio traffic policies |
| 31 | Implement deployment verification |
| 32 | Perform controlled rollback |
| 33 | Configure backup procedures |
| 34 | Test database recovery |
| 35 | Define RTO and RPO |
| 36 | Perform disaster recovery exercise |
| 37 | Conduct a chaos experiment |
| 38 | Conduct a simulated major incident |
| 39 | Prepare a blameless postmortem |
| 40 | Implement and verify corrective actions |

---

# Official SRE Learning Resources

| Resource | Documentation |
|---|---|
| Google SRE Book | [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/?utm_source=chatgpt.com) |
| Google SRE Workbook | [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/?utm_source=chatgpt.com) |
| Google SLO Alerting | [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/?utm_source=chatgpt.com) |
| Google Monitoring | [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/?utm_source=chatgpt.com) |
| Google Toil | [Eliminating Toil](https://sre.google/sre-book/eliminating-toil/?utm_source=chatgpt.com) |
| DORA | [DORA Research and Practices](https://dora.dev/?utm_source=chatgpt.com) |
| AWS Reliability | [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html?utm_source=chatgpt.com) |
| Prometheus | [Prometheus Documentation](https://prometheus.io/docs/?utm_source=chatgpt.com) |
| Grafana | [Grafana Documentation](https://grafana.com/docs/grafana/latest/?utm_source=chatgpt.com) |
| OpenTelemetry | [OpenTelemetry Documentation](https://opentelemetry.io/docs/?utm_source=chatgpt.com) |
| Kubernetes | [Kubernetes Documentation](https://kubernetes.io/docs/?utm_source=chatgpt.com) |
| Istio | [Istio Documentation](https://istio.io/latest/docs/?utm_source=chatgpt.com) |
| Chaos Engineering | [Principles of Chaos Engineering](https://principlesofchaos.org/?utm_source=chatgpt.com) |
| Chaos Mesh | [Chaos Mesh Documentation](https://chaos-mesh.org/docs/?utm_source=chatgpt.com) |
| k6 | [Grafana k6 Documentation](https://grafana.com/docs/k6/latest/?utm_source=chatgpt.com) |

---

# Final Mental Model

## How all the technologies in our training fit together

| Question | Technology or SRE practice |
|---|---|
| Where does the application run? | Linux and AWS |
| How is infrastructure created? | Terraform |
| How are servers configured? | Ansible |
| How is operational work automated? | Bash and Python |
| Where is application data stored? | Oracle SQL |
| How is source code managed? | Git |
| How is software delivered? | GitHub Actions |
| How is the application packaged? | Docker |
| How are containers orchestrated? | Kubernetes |
| How is service traffic managed? | Ingress and Istio |
| How are metrics collected? | Prometheus |
| How are metrics queried? | PromQL |
| How are metrics visualized? | Grafana |
| How are logs investigated? | Loki and LogQL |
| How are distributed requests investigated? | Tempo and TraceQL |
| How is reliability measured? | SLI |
| What reliability is expected? | SLO |
| What reliability is formally promised? | SLA |
| How much failure is acceptable? | Error budget |
| How quickly is reliability degrading? | Burn rate |
| How are outages handled? | Incident management |
| How are repeated incidents prevented? | RCA and postmortems |
| How are manual tasks reduced? | Toil elimination |
| How are failures tolerated? | Resilience engineering |
| How are failures tested? | Chaos engineering |
| How is future demand handled? | Capacity planning |
| How are major failures recovered from? | Disaster recovery |

The complete SRE lifecycle can be summarized as:

```text
Design for Reliability
          │
          ▼
Automate Infrastructure
          │
          ▼
Deploy Safely
          │
          ▼
Measure User Experience
          │
          ▼
Monitor SLIs and SLOs
          │
          ▼
Detect Reliability Problems
          │
          ▼
Manage Incidents
          │
          ▼
Restore Service
          │
          ▼
Learn from Failures
          │
          ▼
Engineer Permanent Improvements
          │
          └──── Continuous Reliability Improvement
```

**DevOps provides the practices and automation required to deliver software efficiently. SRE provides the engineering discipline required to operate that software reliably, measure its behavior, manage risk and continuously improve the customer experience.**

### Lab assumptions and limitations

I have selected a single Ubuntu EC2 instance with Docker Compose for the end-to-end incident exercise so that participants can focus on SRE concepts without first configuring another Kubernetes cluster. The database and payment operations are simulated, and the shortened SLO windows and alert intervals are intended specifically for classroom demonstrations.

The application code, Compose configuration and commands have not been executed in your environment. Exact current dependency versions and container image releases have not been live-verified. For a production implementation or finalized participant workbook, dependencies should be locked, images pinned, alert rules tested, and availability measurement extended to an independent external observation point.
