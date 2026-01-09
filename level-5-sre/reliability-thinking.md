# Reliability Thinking

## SLI, SLO, SLA: The Hierarchy

```
SLA (Agreement)
└── Contractual commitment to customers
    └── "99.9% uptime or refund"

SLO (Objective)
└── Internal target for reliability
    └── "We aim for 99.95% success rate"

SLI (Indicator)
└── Actual measurement
    └── "99.97% of requests succeeded this month"
```

**SLI (Service Level Indicator):**
A quantitative measure of service behavior. What you measure.

**SLO (Service Level Objective):**
A target value for an SLI. What you aim for.

**SLA (Service Level Agreement):**
A contract that includes consequences for missing objectives. What you promise.

---

## Choosing SLIs

### The Four Golden Signals

```
1. Latency: How long requests take
2. Traffic: How much demand exists
3. Errors: How many requests fail
4. Saturation: How full your resources are

Good SLIs map to these signals.
```

### User-Centric SLIs

```
Bad SLI: CPU utilization
- Not directly user-relevant
- 90% CPU might be fine
- 10% CPU during outage is meaningless

Good SLI: Request success rate
- Directly impacts users
- Clear pass/fail
- Meaningful threshold
```

### SLI Specification

```
Request/Response SLI:
- Proportion of requests faster than X ms
- Proportion of requests returning non-error

Data Processing SLI:
- Proportion of records processed within X minutes
- Proportion of jobs completing successfully

Storage SLI:
- Proportion of reads returning correct data
- Time to durability for writes
```

### SLI Implementation

```
Measurement options:

1. Application metrics
   + Most accurate
   + Can include business context
   - Requires instrumentation

2. Load balancer metrics
   + Captures all traffic
   + No app changes needed
   - Misses app-level errors

3. Synthetic monitoring
   + Tests full user path
   + Catches configuration issues
   - Not real user traffic

4. Real User Monitoring (RUM)
   + Actual user experience
   + Includes client-side issues
   - Privacy concerns
   - Sampling complexity
```

---

## Setting SLOs

### SLO Trade-offs

```
Higher SLO (99.99%)          Lower SLO (99%)
├── More reliability work    ├── Less reliability work
├── Slower feature velocity  ├── Faster feature velocity
├── Higher cost              ├── Lower cost
├── Users expect perfection  ├── Users tolerate issues
└── Harder to achieve        └── More room for risk
```

### How Reliable Should You Be?

```
Question: Why not 100%?

Reliability beyond user perception is waste:
- User on mobile (3% packet loss) won't notice 0.01% backend errors
- User refreshes on failure—99.5% might feel like 100%
- Cost grows exponentially with each 9

From 99% to 99.9%: Maybe 10x cost
From 99.9% to 99.99%: Maybe 100x cost
From 99.99% to 99.999%: Maybe 1000x cost
```

### SLO Recommendations by Service Type

```
Service Type              Typical SLO
─────────────────────────────────────
Public API                99.9% availability
Internal service          99.5% availability
Batch processing          99% job success
User-facing website       99.9% requests <200ms
Database                  99.95% availability
Payment processing        99.99% success rate
```

### SLO Windows

```
Rolling window:
"99.9% over 30 days"
- Always current
- No "fresh start" each month
- Reflects recent reliability

Calendar window:
"99.9% per month"
- Fresh budget each period
- Aligns with business cycles
- Can game end of period
```

---

## Error Budgets

### What Is an Error Budget?

```
SLO = 99.9% availability over 30 days
Error Budget = 100% - 99.9% = 0.1%

30 days = 43,200 minutes
Error Budget = 43,200 × 0.001 = 43.2 minutes of downtime

Or:
1,000,000 requests/day × 30 days = 30,000,000 requests
Error Budget = 30,000,000 × 0.001 = 30,000 failed requests
```

### Error Budget as Release Currency

```
Budget Full (100%):
├── Deploy aggressively
├── Run experiments
├── Take calculated risks
└── Velocity maximized

Budget Low (25%):
├── More careful deployments
├── Extra testing
├── Avoid risky changes
└── Start reliability work

Budget Exhausted (0%):
├── Feature freeze
├── Focus on stability
├── No risky deployments
└── Reliability is priority
```

### Error Budget Policies

```yaml
# Example Error Budget Policy
when:
  budget_remaining > 50%:
    - Normal release cadence
    - Standard testing requirements
    - Experiments allowed

  budget_remaining 25-50%:
    - Extra review for risky changes
    - Additional monitoring during deploys
    - Reduce experiment scope

  budget_remaining 10-25%:
    - No experiments
    - Extended canary periods
    - Reliability review for all changes

  budget_remaining < 10%:
    - Feature freeze
    - Only reliability improvements
    - Postmortem for budget consumption
```

### Budget Consumption Tracking

```
Error Budget Burn Rate:

Burn rate = 1: Exactly on target
Burn rate = 2: Burning budget 2x faster than allowed
Burn rate = 0.5: Only using half of allowed errors

Alert thresholds:
- Burn rate > 10 for 5 minutes: Page (severe incident)
- Burn rate > 2 for 1 hour: Ticket (significant issue)
- Burn rate > 1 for 24 hours: Review (trending wrong)
```

---

## SLO-Based Alerting

### Why SLO-Based?

```
Traditional alerting:
if cpu > 90%: alert
if latency > 500ms: alert
if error_rate > 1%: alert

Problems:
- Too many alerts
- Alerts not user-relevant
- Missing actual problems
- Alert fatigue

SLO-based alerting:
if burning_error_budget_too_fast: alert

Benefits:
- Alerts when users affected
- Fewer, meaningful alerts
- Prioritized by impact
```

### Multi-Window Alerting

```
Fast burn, short window:
"Burning 10x budget over 5 minutes"
→ Page immediately
→ Major incident in progress

Slow burn, long window:
"Burning 2x budget over 6 hours"
→ Ticket for investigation
→ Something degraded but not urgent

Very slow burn:
"Burning 1.2x budget over 3 days"
→ Dashboard review
→ Slow degradation, plan fix
```

### Alert Configuration Example

```yaml
# Prometheus alerting rules
groups:
  - name: slo-alerts
    rules:
      # Fast burn (page)
      - alert: SLO_HighBurnRate
        expr: |
          (
            error_ratio:rate5m > 14.4 * 0.001  # 14.4x burn rate
          ) and (
            error_ratio:rate1h > 14.4 * 0.001
          )
        labels:
          severity: page
        annotations:
          summary: "High error burn rate - SLO at risk"

      # Slow burn (ticket)
      - alert: SLO_SlowBurnRate
        expr: |
          (
            error_ratio:rate1h > 6 * 0.001  # 6x burn rate
          ) and (
            error_ratio:rate6h > 6 * 0.001
          )
        labels:
          severity: ticket
```

---

## SLO Implementation

### Step 1: Define SLIs

```python
# Example: API service SLIs

# Availability SLI
availability_sli = (
    successful_requests / total_requests
)

# Latency SLI
latency_sli = (
    requests_under_200ms / total_requests
)

# Note: Define "successful" clearly
# - HTTP 5xx = failure
# - HTTP 4xx = success (client error, not service)
# - Timeout = failure
```

### Step 2: Set SLOs

```yaml
# SLO Document
service: payment-api

slos:
  - name: availability
    sli: successful_requests / total_requests
    target: 99.95%
    window: 30 days rolling
    rationale: "Payment failures directly impact revenue"

  - name: latency
    sli: requests_under_500ms / total_requests
    target: 99%
    window: 30 days rolling
    rationale: "Slow payments cause cart abandonment"
```

### Step 3: Measure and Display

```
Dashboard elements:
┌───────────────────────────────────────────────────────────┐
│ Payment API SLO Dashboard                                  │
├───────────────────────────────────────────────────────────┤
│ Availability                                               │
│ SLO: 99.95%  Current: 99.97%  Status: ✓                  │
│ Error Budget: 60% remaining (12 hours)                    │
│ ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░                                     │
├───────────────────────────────────────────────────────────┤
│ Latency (p99 < 500ms)                                     │
│ SLO: 99%  Current: 98.5%  Status: ⚠                      │
│ Error Budget: 15% remaining                               │
│ ▓▓▓░░░░░░░░░░░░░░░░░                                     │
└───────────────────────────────────────────────────────────┘
```

### Step 4: Alert and Act

```
Budget burn detected:
1. Alert fires based on burn rate
2. Incident responder investigates
3. Determine if action needed
4. Fix or accept budget consumption
5. Update SLO if consistently missing
```

---

## Advanced Topics

### Composite SLOs

```
Service depends on multiple components:
API → Database + Cache + External Service

Naive approach:
API_SLO = 99.9%
Requires DB at 99.99% + Cache at 99.99% + Ext at 99.99%

Reality:
- Can't control external service
- Dependencies multiply failure probability
- Need circuit breakers, fallbacks

Practical approach:
- Set SLO for user-visible behavior
- Design system to meet it despite dependencies
- Graceful degradation
```

### SLO for Dependent Services

```
If service A calls service B:

Service B SLO: 99.9%
Service A has 10 requests to B per user request

Naive: A inherits B's reliability
0.999^10 = 99.0% success if B dependency is hard

Better: A handles B failures gracefully
- Retry with backoff
- Circuit breaker
- Fallback response
- Cache previous good response

A can achieve 99.9% despite B at 99.9%
```

### Aspirational vs Achievable SLOs

```
Aspirational:
"We'd like to be at 99.99%"
- Guides improvement work
- Not used for budget decisions
- Stretch goal

Achievable:
"We commit to 99.9%"
- Based on historical data
- Used for error budgets
- Realistic target

Start achievable, move toward aspirational.
```

---

## Common Mistakes

### Mistake 1: Too Many SLOs

```
Bad:
- Availability SLO
- Latency SLO
- Throughput SLO
- CPU SLO
- Memory SLO
- Disk SLO
- 15 more SLOs...

Problem:
- Which matters?
- Conflicting signals
- Alert fatigue

Good:
- Availability SLO (user can use service)
- Latency SLO (user experience is good)
- Maybe one more critical to business

Keep it simple. Add more only if needed.
```

### Mistake 2: SLOs Not User-Relevant

```
Bad SLO: "Database query latency < 100ms"
- Not user-visible metric
- DB could be fast, API could be slow
- Doesn't reflect user experience

Good SLO: "API response time < 500ms"
- Measures what users experience
- End-to-end metric
- Meaningful target
```

### Mistake 3: Ignoring Error Budgets

```
"We have error budgets but..."
- Still deploy when budget exhausted
- Don't slow down when budget low
- Budget is just a metric, not actionable

Error budgets only work if you actually:
- Stop risky work when budget exhausted
- Have authority to slow deployments
- Track budget consumption causally
```

### Mistake 4: Gaming SLOs

```
Ways to game:
- Exclude errors during "maintenance"
- Synthetic checks inflate success rate
- Pick easy-to-hit targets

Result:
- SLO looks good
- Users still unhappy
- Lost trust in metrics

Prevention:
- Measure from user perspective
- Include all real traffic
- Set meaningful targets
```

---

## Summary

**SLI/SLO/SLA:**
- SLI: What you measure
- SLO: What you target
- SLA: What you promise (with consequences)

**Error Budgets:**
- Budget = 100% - SLO target
- Spent by incidents and failures
- Enables balancing velocity and reliability
- Policy determines actions at budget levels

**Good SLOs:**
- User-centric (not infrastructure metrics)
- Few in number (focus on what matters)
- Actionable (error budget policies)
- Achievable (based on reality)

**SLO-Based Alerting:**
- Alert on budget burn rate
- Multi-window for different severities
- Fewer, more meaningful alerts
