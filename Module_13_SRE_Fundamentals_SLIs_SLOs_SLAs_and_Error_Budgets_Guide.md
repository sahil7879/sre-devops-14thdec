# Module 13 — SRE Fundamentals, SLIs, SLOs, SLAs and Error Budgets

Define indicators for a synthetic inventory API, calculate an error budget and use it to decide whether to proceed with a release. This lab starts from scratch on any Ubuntu 24.04 course VM and makes no cloud changes.

## 1. SRE, operations and DevOps

Site Reliability Engineering applies engineering to service reliability. A traditional operations workflow may recover an outage by following a runbook. SRE also measures the effect and removes recurrent manual work. DevOps describes shared ownership and delivery practices across teams. An SRE practice makes decisions about acceptable risk measurable through a service objective.

**Try it.** An inventory API is healthy by CPU metrics but customers receive false stock data. Write down which team owns the user-visible reliability objective, who responds to the incident, and which automated check would catch the false output. A good answer names the service owner and adds an end-to-end correctness check.

## 2. Define the indicators, targets and agreement

| Concept | Inventory example and production use |
| --- | --- |
| Availability SLI | Correct successful results divided by eligible inventory requests. A 200 response with wrong data counts as bad when the check can identify it. |
| Latency SLI | Successful, correct results under 300 ms divided by correct successful results. A separate availability SLI captures total failures. |
| Throughput and capacity | Measure requests per second and compare with load-tested safe throughput while objectives hold. Higher throughput alone is not evidence of better reliability. |
| SLO | Internal rolling 30-day objectives of 99.9% availability and 95% of correct successful requests under 300 ms. |
| SLA | A user-facing commitment that might define a different calculation, target, exclusions and remedies, for example 99.5% monthly under a contract. |
| Error budget | The tolerable amount of bad events per window. It supports a release decision when the service has used too much of its allowance. |

Document which requests are eligible. For this exercise exclude internal health probes and count externally visible service errors or incorrect results. Production teams should document the data source, where the metric is measured, the missing-data policy, the SLO window and why customers care. [Implementing SLOs](https://sre.google/workbook/implementing-slos/) · [Embracing Risk](https://sre.google/sre-book/embracing-risk/)

## 3. Build a small SLO scorecard

Run on the Ubuntu lab host. Install Python from Ubuntu if missing. The script uses the standard library and needs no metrics stack.

~~~bash
sudo apt-get update
sudo apt-get install -y python3
python3 --version
mkdir -p "$HOME/sre-labs/module13"
cd "$HOME/sre-labs/module13"

cat > scorecard.csv <<'EOF'
snapshot,eligible,correct_success,correct_under_300ms,minutes,peak_rps
baseline,1000000,999400,959424,43200,56
after_release,1000000,998950,928000,43200,99
no_traffic,0,0,0,5,0
EOF

cat > scorecard.py <<'PY'
import argparse
import csv
from decimal import Decimal, ROUND_FLOOR

AVAILABILITY_TARGET = Decimal("0.999")
LATENCY_TARGET = Decimal("0.95")
SAFE_PEAK_RPS = Decimal("100")


def grade(row):
    requests, good, fast, minutes, peak = (
        int(row[key]) for key in
        ("eligible", "correct_success", "correct_under_300ms", "minutes", "peak_rps")
    )
    if not 0 <= fast <= good <= requests or minutes < 1 or peak < 0:
        raise ValueError(f"Invalid observation: {row['snapshot']}")
    if not requests:
        return "no traffic; insufficient evidence"
    availability = Decimal(good) / requests
    latency = Decimal(fast) / good if good else None
    budget = int((requests * (1 - AVAILABILITY_TARGET)).to_integral_value(
        rounding=ROUND_FLOOR
    ))
    bad = requests - good
    burn = (1 - availability) / (1 - AVAILABILITY_TARGET)
    latency_text = f"{latency:.2%}" if latency is not None else "n/a"
    decision = ("hold risky changes" if good == 0 or availability < AVAILABILITY_TARGET
                or latency < LATENCY_TARGET else "within objectives")
    return (
        f"availability={availability:.3%} latency={latency_text} "
        f"bad={bad}/{budget} remaining={budget - bad} burn={burn:.2f}x "
        f"mean_rps={Decimal(requests) / (minutes * 60):.2f} "
        f"peak_capacity={Decimal(peak) / SAFE_PEAK_RPS:.0%} decision={decision}"
    )


def main():
    cli = argparse.ArgumentParser()
    cli.add_argument("file")
    args = cli.parse_args()
    with open(args.file, newline="", encoding="utf-8") as stream:
        for row in csv.DictReader(stream):
            print(f"{row['snapshot']}: {grade(row)}")


if __name__ == "__main__":
    main()
PY

python3 scorecard.py scorecard.csv
~~~

`apt-get update` refreshes package metadata. `install -y` installs the requested package without an interactive confirmation. `python3 --version` records the runtime. `mkdir -p` creates missing parent folders. `cat > FILE <<'EOF'` writes exactly the intervening lines. `python3 scorecard.py scorecard.csv` runs the script using the CSV path argument. Treat each CSV row as an independent observation snapshot, not as a time series to add together.

| Check | Baseline | After release |
| --- | ---: | ---: |
| Availability | 99.940% | 99.895% |
| Successful and correct requests under 300 ms | 96.00% | 92.90% |
| Allowed bad requests | 1,000 | 1,000 |
| Observed bad requests | 600 | 1,050 |
| Availability budget remaining | 400 | −50 |
| Burn rate | 0.60× | 1.05× |

The availability budget is `1,000,000 × (1 − 0.999) = 1,000` bad requests. Burn rate is the observed bad-event ratio divided by `0.001`. A 5-minute snapshot with no traffic is insufficient evidence. In production combine a short and a longer burn window and apply a traffic floor where low volume could make an alert misleading. [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

## 4. Read a service dashboard and assess capacity

Read the scorecard output as your standalone service dashboard. If the Module 12 Prometheus lab is running, use the short teaching windows below in **Explore → Prometheus** after generating traffic. The fixture verifies HTTP success and latency. Correctness needs a separate validated business signal in production.

~~~promql
sum(increase(inventory_requests_total{status="200"}[5m]))
  / sum(increase(inventory_requests_total[5m]))
~~~

~~~promql
sum(increase(inventory_request_duration_seconds_bucket{le="0.3"}[5m]))
  / sum(increase(inventory_request_duration_seconds_count[5m]))
~~~

`increase` estimates counter growth over the range and handles resets. The second query includes **all** items requests because the fixture’s histogram has no status label. Compare it with the scorecard’s successful-only latency measure and explain the difference. An empty denominator produces no meaningful availability ratio. A five-minute view helps triage, while the 30-day window drives the SLO policy.

The scorecard compares peak traffic to a hypothetical tested capacity of 100 RPS. A peak of 99 RPS leaves little spare capacity. **Try it.** Assume two replicas each sustain 60 RPS within target. At 99 RPS, normal capacity is 120 RPS but a single failure leaves only 60 RPS. Calculate a small N+1 design and identify how to verify it in a load test. One answer is three evenly distributed 60 RPS replicas, leaving 120 RPS after one failure. Load-test the shared dependencies too. Redundancy helps when replicas fail independently. A cached read-only response can degrade gracefully when live updates are impaired. A short timeout and bounded retries prevent cascading load.

## 5. End-to-end demo — decide whether to promote a release

1. Run the baseline calculation and check the two objectives independently.
2. Compare the after-release row. The service exceeds its error budget by 50 requests and latency also misses its target.
3. Draft a decision to hold a risky rollout, allow an approved reliability fix, and reassess when error and latency signals recover. Use the actual evidence. An SLA breach requires the applicable contract’s calculation and window.
4. Identify a repetitive operation such as manually copying an hourly incident report. Estimate toil. For example, 10 minutes per shift across 3 shifts on 5 days is 150 minutes per workweek. Define a candidate automation, owner, tests, manual fallback and an observable success metric.
5. Write a readiness record in the file below.

~~~bash
cat > readiness.md <<'EOF'
# Inventory readiness
- Service owner and on-call:
- Availability/latency targets and 30-day data source:
- Dashboard, alerts and paging route:
- Planned change decision and evidence:
- Capacity under one replica failure:
- Known degradation mode and rollback owner:
- Toil candidate, baseline effort and success measure:
EOF
~~~

Fill in each entry. A production readiness review should leave an accountable owner, useful alerts, a recovery path and enough capacity for a failure. [Eliminating Toil](https://sre.google/sre-book/eliminating-toil/) · [Production Readiness](https://sre.google/sre-book/evolving-sre-engagement-model/)

## Cleanup

The exercise creates only files in `$HOME/sre-labs/module13`. Keep the scorecard and readiness record as evidence.

## Verification

The scorecard ran locally and matched the stated availability, latency, burn-rate and error-budget results. The optional Grafana queries require a running Module 12 stack. Official links were opened on 19 December 2026.
