# Level 5: SRE Interview Q&A

## Question 1: Explain SLI, SLO, and SLA with an example

**Short Answer:**
SLI is what you measure (99.97% requests succeeded). SLO is your target (99.9%). SLA is a contract with consequences (99% or refund). SLOs are internal targets set tighter than SLAs.

**Deep Answer:**

Let's use a payment processing service as an example.

**SLI (Service Level Indicator):**
The actual measurement of service behavior.

```
SLIs for payment service:
├── Availability: Proportion of successful requests
│   = successful_requests / total_requests
│   = 999,700 / 1,000,000 = 99.97%
│
├── Latency: Proportion of requests under threshold
│   = requests_under_500ms / total_requests
│   = 980,000 / 1,000,000 = 98%
│
└── Correctness: Proportion of payments processed correctly
    = correct_amount_charged / total_charges
    = 999,990 / 1,000,000 = 99.999%
```

Good SLIs are user-centric. "CPU utilization" is not a good SLI—users don't care about CPU. They care about "can I complete my payment?"

**SLO (Service Level Objective):**
Your internal target for the SLI.

```
SLOs for payment service:
├── Availability: 99.95% of requests succeed
├── Latency: 99% of requests complete in <500ms
└── Correctness: 99.99% of payments charged correctly
```

SLOs answer: "How reliable do we need to be?" Not 100%—that's impossibly expensive. But enough that users are satisfied and business succeeds.

**SLA (Service Level Agreement):**
A contract with customers that includes consequences.

```
SLA for payment service:
├── "99% availability per month"
├── "If we miss SLA, credit 10% of monthly bill"
└── Usually looser than SLO (buffer)
```

SLA = 99%, SLO = 99.95%, actual SLI = 99.97%

```
┌─────────────────────────────────────────────────────┐
│                  99% SLA                            │
│      ┌───────────────────────────────────────┐      │
│      │          99.95% SLO                   │      │
│      │    ┌───────────────────────────┐      │      │
│      │    │      99.97% Actual SLI    │      │      │
│      │    └───────────────────────────┘      │      │
│      └───────────────────────────────────────┘      │
└─────────────────────────────────────────────────────┘
```

The gap between SLO and SLA is your buffer. If you hit 99.5%, you've missed SLO but not breached SLA.

**Error Budget:**
Error budget = 100% - SLO

```
SLO = 99.95%
Error budget = 0.05%

Per month (30 days = 43,200 minutes):
Error budget = 43,200 × 0.0005 = 21.6 minutes of downtime

This month: 15-minute incident
Budget remaining: 6.6 minutes
```

Error budget enables trade-offs between velocity and reliability.

**Common Wrong Answers:**
- "SLO is the same as SLA" — SLO is internal, SLA is contractual
- "You should always aim for 100%" — Impossible and not cost-effective
- "SLI is an agreement" — SLI is a measurement, not a promise

**Follow-up Questions:**
1. How do you choose what SLIs to measure?
2. What happens when you exhaust your error budget?
3. How do you handle SLOs for services with dependencies?

---

## Question 2: Your error budget is exhausted. What do you do?

**Short Answer:**
Stop risky deployments, focus on reliability work. Feature development pauses until budget recovers. Analyze what consumed the budget and fix it.

**Deep Answer:**

When error budget hits zero, you've spent your allowance for unreliability. Users have experienced more failures than acceptable.

**Immediate actions:**

1. **Feature freeze**
```
Stop:
├── New feature deployments
├── Risky infrastructure changes
├── Experiments and A/B tests

Continue:
├── Bug fixes
├── Security patches
├── Reliability improvements
```

2. **Analyze budget consumption**
```
What consumed the budget?
├── Single large incident? → Fix root cause
├── Many small incidents? → Systemic issue
├── Gradual degradation? → Find the trend

Example analysis:
Incident 1: Database failover (15 min) - 35%
Incident 2: Bad deploy, slow rollback (20 min) - 46%
Incident 3: Cloud provider issue (8 min) - 19%

Focus: Incident 2 - Why was rollback slow?
```

3. **Prioritize reliability work**
```
Action items from postmortems:
├── P0: Fix the specific causes
├── P1: Improve detection (faster MTTD)
├── P1: Improve recovery (faster MTTR)
└── P2: Prevent similar issues
```

4. **Communicate**
```
To stakeholders:
"We've exhausted error budget. Feature X delayed 
while we stabilize. Expected recovery: 2 weeks.
After that, we'll have buffer for safe deployments."

To team:
"Reliability sprint. Focus on the three action items 
from last postmortem. Features resume when budget > 20%."
```

**When to make exceptions:**

```
Revenue-critical feature?
├── Ship with extra safeguards:
│   ├── 1% canary for 24 hours
│   ├── Instant rollback ready
│   ├── Extra monitoring
│   └── Team on standby
├── Document the risk accepted
└── Leadership sign-off required

Security patch?
├── Ship immediately
├── Security > error budget
└── But follow safe deployment practices
```

**Recovery:**

```
Error budget recovers over time:
├── 30-day rolling window
├── Bad days roll out
├── Good days add to budget

If budget was 0 on day 1:
├── Day 7: Maybe 20% recovered
├── Day 14: Maybe 40% recovered
├── Day 21: Maybe 60% recovered (can resume carefully)
├── Day 30: Fully recovered (bad day rolled out)
```

**Common Wrong Answers:**
- "Push through and ship anyway" — Defeats purpose of error budget
- "Wait for budget to fully recover" — May take too long
- "Blame the team that caused the incident" — Blameless culture

**Follow-up Questions:**
1. How do you balance business pressure with error budget discipline?
2. What if the budget is always exhausted?
3. How do you handle error budgets for newly launched services?

---

## Question 3: Describe your incident response process

**Short Answer:**
Structured process: Detect → Triage → Declare → Investigate → Mitigate → Resolve → Postmortem. Clear roles (IC, Tech Lead, Comms), regular updates, blameless review.

**Deep Answer:**

**Detection:**
```
Sources:
├── Automated alerts (primary)
├── Customer reports
├── Internal reports
├── Synthetic monitoring

Target: < 5 minutes MTTD
```

**Triage (< 5 minutes):**
```
Questions:
├── Is this real? (Not false positive)
├── What's the impact?
├── What severity?
├── Who needs to know?
```

**Declaration:**
```
If SEV-1 or SEV-2:
├── Create incident channel: #incident-20240115-checkout
├── Assign IC (Incident Commander)
├── Page relevant teams
├── Update status page: "Investigating"
└── Start timeline documentation
```

**Roles:**
```
Incident Commander (IC):
├── Coordinates response
├── Makes decisions
├── Manages communication
├── Does NOT debug directly

Tech Lead:
├── Leads technical investigation
├── Assigns debugging tasks
├── Makes technical decisions

Communications Lead:
├── External updates (status page)
├── Internal updates (stakeholders)
├── Shields team from interruptions

Scribe:
├── Documents timeline
├── Records actions taken
├── Captures decisions
```

**Investigation:**
```
IC coordinates parallel work streams:
"Alice, check application logs"
"Bob, check database metrics"
"Carol, review recent deploys"

Every 5 minutes: "What did you find?"
Share findings in channel.
```

**Mitigation:**
```
Priority: Stop user impact

IC: "Bob found slow query consuming all DB connections.
Carol, can you rollback? Bob, can you kill the query?"

Mitigation options:
├── Rollback deployment
├── Kill problematic query
├── Scale up resources
├── Enable circuit breaker
├── Feature flag disable

Don't wait for root cause. Mitigate first.
```

**Communication during incident:**
```
Status page:
14:00 - Investigating issues with checkout
14:15 - Identified: Database performance issue
14:30 - Mitigation in progress, some checkouts recovering
14:45 - Resolved: Checkout fully functional

Internal:
├── Regular updates to stakeholders
├── ETA when known
├── Impact assessment
```

**Resolution:**
```
IC confirms:
├── Metrics back to normal
├── No customer complaints
├── Team agrees resolved

IC declares: "Incident resolved at 14:45"
Status page updated: "Resolved"
```

**Postmortem (within 48 hours):**
```
Timeline: What happened, when
Root cause: Why did it happen
Contributing factors: What made it worse
Action items: What we'll fix
Lessons learned: What we learned

Blameless: Focus on systems, not people
"Why was it possible to deploy code that caused this?"
Not "Who deployed bad code?"
```

**Common Wrong Answers:**
- "Everyone just debugs until it's fixed" — Chaos without coordination
- "The person who caused it fixes it" — Blame culture, delays resolution
- "We skip postmortems for small incidents" — Miss learning opportunities

**Follow-up Questions:**
1. How do you handle incidents that span multiple teams?
2. What makes a good incident commander?
3. How do you ensure postmortem action items get done?

---

## Question 4: How would you design SLOs for a new service?

**Short Answer:**
Start with user journeys, identify what "working" means from user perspective, measure those things, set achievable targets based on dependencies and business needs, iterate based on data.

**Deep Answer:**

**Step 1: Understand the service**
```
What does the service do?
├── API for mobile app
├── Processing user requests
├── Storing user data

Who are the users?
├── End users (via mobile app)
├── Internal services (API calls)

What's critical for users?
├── Can they complete their task?
├── Is it fast enough?
├── Is data correct?
```

**Step 2: Define SLIs based on user journeys**
```
User journey: User views their dashboard

SLI candidates:
├── Availability: Did the request succeed?
│   = successful_requests / total_requests
│
├── Latency: Was it fast enough?
│   = requests_under_threshold / total_requests
│
├── Freshness: Is data recent?
│   = requests_with_fresh_data / total_requests
```

**Step 3: Choose measurement approach**
```
Options:
├── Server-side metrics (Prometheus)
├── Load balancer logs (ALB access logs)
├── Synthetic monitoring (Pingdom)
├── Real User Monitoring (browser data)

Recommendation: Start with server-side
├── Easiest to implement
├── Good coverage
├── Add synthetic for critical paths
```

**Step 4: Set initial targets**
```
Consider:
├── User expectations (how reliable do they expect?)
├── Business requirements (what's acceptable?)
├── Technical constraints (what can we achieve?)
├── Dependencies (if DB is 99.9%, can't exceed that)

Initial SLOs:
├── Availability: 99.5% (conservative start)
├── Latency (p95 < 500ms): 95% of requests
```

**Step 5: Implement measurement**
```python
# Prometheus metrics
from prometheus_client import Counter, Histogram

request_total = Counter(
    'api_requests_total',
    'Total requests',
    ['endpoint', 'status']
)

request_latency = Histogram(
    'api_request_duration_seconds',
    'Request latency',
    ['endpoint'],
    buckets=[.05, .1, .25, .5, 1, 2.5, 5, 10]
)
```

```yaml
# SLO recording rules
groups:
  - name: slo
    rules:
      - record: api:availability:rate5m
        expr: |
          sum(rate(api_requests_total{status="200"}[5m]))
          / sum(rate(api_requests_total[5m]))

      - record: api:latency:rate5m
        expr: |
          sum(rate(api_request_duration_seconds_bucket{le="0.5"}[5m]))
          / sum(rate(api_request_duration_seconds_count[5m]))
```

**Step 6: Build dashboard**
```
Dashboard shows:
├── Current SLI values
├── SLO target lines
├── Error budget remaining
├── Burn rate
├── Trend over time
```

**Step 7: Set up alerting**
```yaml
# Alert on fast burn
- alert: SLO_HighBurnRate
  expr: api:burn_rate:5m > 10
  labels:
    severity: page
  annotations:
    summary: "High error burn rate"
```

**Step 8: Iterate**
```
After 2-4 weeks:
├── Are we hitting SLOs? (Too easy? Too hard?)
├── Are alerts actionable?
├── Do SLOs reflect user experience?
├── Adjust targets based on data
```

**Common Wrong Answers:**
- "Start with 99.99%" — Too ambitious without data
- "Copy SLOs from another service" — Different services have different needs
- "Just measure uptime" — Doesn't capture user experience

**Follow-up Questions:**
1. How do you handle SLOs for services with multiple client types?
2. How do you set latency SLOs (which percentile)?
3. What do you do if SLO is consistently missed?

---

## Question 5: Your service has gradually degraded over the past month. How do you investigate?

**Short Answer:**
Compare metrics month-over-month, identify what changed (deployments, traffic, dependencies), narrow down to specific components, correlate changes with degradation timeline.

**Deep Answer:**

**Step 1: Quantify the degradation**
```
What degraded?
├── Latency up 50ms → 200ms (p50)
├── Error rate up 0.1% → 1%
├── Or both?

When did it start?
├── Gradual increase starting ~March 1
├── Or step changes on specific dates?

Who's affected?
├── All users or specific segments?
├── All endpoints or specific ones?
```

**Step 2: Correlate with changes**
```
What changed around March 1?

Deployments:
├── Check deploy history
├── Any releases around that time?
├── Any dependency updates?

Infrastructure:
├── Scaling changes?
├── Configuration changes?
├── Cloud provider changes?

Traffic:
├── Volume increase?
├── Traffic pattern change?
├── New clients?
```

**Step 3: Narrow down**
```
If latency increased:

By endpoint:
├── /api/users → 50ms (unchanged)
├── /api/orders → 200ms (was 60ms) ← This one
├── /api/products → 55ms (unchanged)

By dependency:
├── Database queries → 30ms → 120ms ← Degraded
├── Cache hits → 2ms (unchanged)
├── External API → 100ms (unchanged)
```

**Step 4: Deep dive on database**
```
Database investigation:
├── Query performance (slow query log)
├── Table sizes (growth over month)
├── Index effectiveness
├── Connection pool usage

Findings:
├── orders table: 10M → 50M rows in month
├── Query on orders table: Full scan (missing index)
├── As table grew, query time increased
```

**Step 5: Root cause**
```
Root cause: Missing index on orders.created_at

What happened:
├── March 1: New report feature deployed
├── Report queries orders by date range
├── No index on created_at column
├── As orders table grows, query slows
├── Gradual degradation as table grows
```

**Step 6: Fix and verify**
```sql
CREATE INDEX CONCURRENTLY idx_orders_created_at 
ON orders (created_at);
```

```
After fix:
├── p50 latency: 200ms → 60ms
├── Degradation resolved
├── Continue monitoring
```

**Step 7: Prevent recurrence**
```
Action items:
├── Query review in deploy process
├── Index recommendations in PR checks
├── Alert on slow queries
├── Regular performance review
```

**Investigation tools:**
```
Metrics: Grafana dashboards, historical comparison
Logs: Search for errors, slow queries
Traces: Distributed tracing for request flow
Profiling: CPU/memory profiling if needed
APM: Application performance monitoring
```

**Common Wrong Answers:**
- "Just add more resources" — Treats symptom, not cause
- "Wait for it to become urgent" — Gradual issues become big issues
- "Blame recent deployment" — Gradual degradation often not recent change

**Follow-up Questions:**
1. How would you set up monitoring to catch this earlier?
2. What if there's no obvious correlation with changes?
3. How do you prioritize investigating gradual vs sudden degradation?

---

## Question 6: Describe a trade-off decision you made and how you made it

**Short Answer:**
(Use the framework: Define problem → List options → Evaluate trade-offs → Decide → Document)

**Deep Answer:**

**Example: Choosing between PostgreSQL and DynamoDB for a new service**

**Context:**
```
New service: User preferences storage
├── Requirements: Key-value storage, low latency
├── Scale: 10M users, 1000 reads/sec, 100 writes/sec
├── Team: Strong PostgreSQL experience, no DynamoDB
```

**Options:**
```
Option A: PostgreSQL
Option B: DynamoDB
Option C: Redis
```

**Trade-off analysis:**

```
PostgreSQL:
├── Pros:
│   ├── Team expertise (no learning curve)
│   ├── Strong consistency
│   ├── Complex queries if needed later
│   ├── Existing infrastructure
│
├── Cons:
│   ├── Need to manage (backups, failover)
│   ├── Scaling requires more work
│   └── Over-engineered for key-value?

DynamoDB:
├── Pros:
│   ├── Managed (less ops burden)
│   ├── Designed for key-value at scale
│   ├── Automatic scaling
│
├── Cons:
│   ├── Learning curve for team
│   ├── Eventual consistency by default
│   ├── Query flexibility limited
│   ├── Cost at high scale

Redis:
├── Pros:
│   ├── Extremely fast
│   ├── Simple key-value
│
├── Cons:
│   ├── Persistence complexity
│   ├── Memory cost at 10M keys
│   └── Need to manage
```

**Decision matrix:**
```
Criteria          | Weight | PG  | Dynamo | Redis
------------------|--------|-----|--------|------
Team expertise    | 3      | 5   | 2      | 3
Operational burden| 2      | 3   | 5      | 3
Query flexibility | 1      | 5   | 2      | 2
Scalability       | 2      | 3   | 5      | 4
Cost              | 2      | 4   | 3      | 3
------------------|--------|-----|--------|------
Weighted total    |        | 39  | 35     | 31
```

**Decision: PostgreSQL**

**Reasoning:**
```
1. Team can ship faster with familiar technology
2. Scale (1000 rps) is well within PostgreSQL capability
3. Existing infrastructure reduces operational complexity
4. If we outgrow it, we can migrate later
5. Query flexibility valuable if requirements evolve
```

**Documented trade-offs accepted:**
```
We accept:
├── More operational work than DynamoDB
├── Manual scaling if we grow significantly
├── May need to migrate in 2+ years

We gain:
├── Faster initial development
├── Flexibility for changing requirements
├── Lower learning curve risk
```

**Revisit trigger:**
```
Reconsider if:
├── Scale exceeds 10,000 rps
├── Team gains DynamoDB experience
├── Operational burden becomes significant
```

**Common Wrong Answers:**
- Just picking without analysis — "We always use X"
- Over-analyzing without deciding — Analysis paralysis
- Not documenting — Future team won't know why

**Follow-up Questions:**
1. How do you handle disagreements in these decisions?
2. When would you revisit this decision?
3. What if you later realize you made the wrong choice?

---

## Question 7: How do you balance reliability with development velocity?

**Short Answer:**
Error budgets make this explicit: When budget is healthy, move fast. When budget is low, slow down and focus on reliability. SLOs create a shared language between product and engineering.

**Deep Answer:**

**The traditional conflict:**
```
Product: "We need to ship features faster!"
Engineering: "We need to slow down for reliability!"

Result: Arguments, finger-pointing, neither side happy
```

**SRE approach: Error budgets as shared currency:**
```
SLO: 99.9% availability
Error budget: 0.1% = 43.2 minutes/month

Budget is full:
├── Ship fast
├── Take calculated risks
├── Experiment
├── Velocity maximized

Budget is low:
├── Slow down
├── More testing
├── Safer deployments
├── Reliability focused

Budget exhausted:
├── Feature freeze
├── Fix reliability issues
├── Earn back budget
```

**Making it work:**
```
1. Shared visibility
   ├── Dashboard showing budget status
   ├── Everyone sees same numbers
   ├── No debates about "is it reliable enough?"

2. Explicit policy
   ├── Budget > 50%: Normal velocity
   ├── Budget 25-50%: Extra caution
   ├── Budget < 25%: Reliability sprint
   └── Budget = 0: Feature freeze

3. Stakeholder buy-in
   ├── Product understands the trade-off
   ├── Accepts slowdowns when needed
   └── Celebrates velocity when budget healthy

4. Engineering discipline
   ├── Actually slow down when budget low
   ├── Don't game the system
   └── Invest in reliability during good times
```

**Specific mechanisms:**
```
Safe velocity enablers:
├── Feature flags (deploy != release)
├── Canary deployments (progressive rollout)
├── Automated rollback (instant recovery)
├── Comprehensive monitoring (fast detection)
├── Good test coverage (catch bugs early)

These allow fast deployment with low risk.
```

**Example:**
```
Month 1: Budget healthy (80% remaining)
├── Ship 4 features
├── One incident (consumed 15% budget)
├── Still have 65% budget
└── Continue shipping

Month 2: Budget strained (30% remaining)
├── Ship 2 features with extra review
├── Invest in automated testing
├── One small incident (10%)
└── 20% budget, slowing down

Month 3: Budget low (10% remaining)
├── Feature freeze
├── Fix flaky tests
├── Improve monitoring gaps
├── Add missing alerts
└── Budget recovers to 60%

Month 4: Budget healthy (60% remaining)
├── Resume feature development
├── More confidence due to improvements
└── Sustainable velocity established
```

**When it doesn't work:**
```
Failure modes:
├── Leadership overrides policy during crunch
├── Error budget not actually enforced
├── Budget constantly exhausted (wrong SLO?)
├── Team games metrics

Solutions:
├── Executive sponsorship for policy
├── Visible budget in planning
├── Adjust SLO if consistently missed
├── Trust but verify metrics
```

**Common Wrong Answers:**
- "Ship fast and fix later" — Accumulates debt, eventually collapses
- "Always prioritize reliability" — Business starves
- "It's about balance" — Too vague, needs mechanism

**Follow-up Questions:**
1. How do you get product buy-in for error budget policies?
2. What if leadership always overrides during crunch?
3. How do you handle error budgets across multiple teams?

---

## Question 8: Describe how you would handle a major production incident

**Short Answer:**
Take incident commander role, establish communication channel, coordinate investigation, prioritize mitigation over root cause, communicate clearly externally, run blameless postmortem after.

**Deep Answer:**

**Scenario: E-commerce checkout is failing at 50% rate**

**First 5 minutes:**
```
1. Acknowledge alert
   "I'm taking this"

2. Assess severity
   └── 50% checkouts failing = SEV-1 (revenue impact)

3. Declare incident
   └── "Declaring SEV-1 incident: Checkout failures"

4. Create channel
   └── #incident-20240115-checkout

5. Assign IC (myself)
   └── "I'm IC. Setting up roles now."
```

**Minutes 5-10:**
```
6. Page relevant teams
   └── Payment team, Platform team, Database team

7. Update status page
   └── "Investigating: Some users experiencing checkout issues"

8. Assign roles
   └── "Alice: Tech Lead. Bob: Comms. Carol: Scribe."

9. Start timeline
   └── "14:00: Alerts fired. 14:02: IC assigned. 14:05: Teams paged."
```

**Investigation (10-30 minutes):**
```
IC: "What do we know?"
Alice: "Error logs show payment service timeouts"
IC: "Dan, check payment service. Eve, check upstream."

IC: "Update in 5 minutes"

Dan: "Payment service is healthy, but calls to Stripe failing"
IC: "Is Stripe having issues?"
Dan: "Checking their status... No reported issues"

Eve: "Our egress IPs changed after deploy 30 min ago"
IC: "Could Stripe be blocking new IPs?"
Dan: "Checking... Yes! New IPs not in Stripe whitelist"

Root cause identified: Deploy included infrastructure change that rotated egress IPs, Stripe blocks unknown IPs.
```

**Mitigation (30-45 minutes):**
```
IC: "Options for mitigation?"

Option A: Rollback infrastructure (30 min)
Option B: Add new IPs to Stripe whitelist (10 min)
Option C: Route traffic through old IPs (15 min)

IC: "Option B is fastest. Dan, contact Stripe. Eve, prepare Option C as backup."

14:35: Stripe whitelist updated
14:40: Checkout success rate recovering
14:50: Back to 99% success rate

IC: "Metrics look good. Monitoring for 15 more minutes."
```

**Resolution:**
```
15:05: IC confirms resolution
└── "Incident resolved. Checkout operating normally."

Status page: "Resolved: Checkout issues resolved. No action needed."

Channel: "Postmortem scheduled for tomorrow 2pm. All findings documented."
```

**Postmortem (next day):**
```
Timeline documented
Root cause: IP rotation without Stripe whitelist update
Contributing factors:
├── No checklist for infrastructure changes
├── Stripe dependency not documented
├── No alert for Stripe connection failures

Action items:
├── P0: Document all IP-dependent integrations
├── P1: Add runbook for IP changes
├── P1: Alert on third-party connection failures
├── P2: Consider dedicated egress IPs

Blameless discussion: How did the system allow this to happen?
```

**Common Wrong Answers:**
- "I would fix it myself" — IC coordinates, doesn't debug
- "Roll back immediately" — Understand problem first
- "Skip postmortem if we fixed it fast" — Still need to learn

**Follow-up Questions:**
1. How do you handle incidents when you're not the most technical person?
2. What if multiple incidents happen simultaneously?
3. How do you handle customer communication during extended outages?

---

## Red Flags in SRE Interviews

**Technical Red Flags:**
- Can't explain SLI/SLO/SLA distinction
- No experience with incident response structure
- Thinks 100% reliability is achievable/desirable
- Can't discuss trade-offs concretely

**Process Red Flags:**
- Blames individuals for outages
- No postmortem experience
- Doesn't value documentation
- "We don't have time for reliability work"

**Cultural Red Flags:**
- Heroic firefighting as normal
- No on-call rotation (same person always)
- No error budgets or equivalent
- Product always overrides reliability concerns

---

## What Senior SREs Demonstrate

**Technical:**
- Designs SLOs from scratch
- Leads incident response
- Understands distributed systems deeply
- Makes principled trade-offs

**Leadership:**
- Facilitates blameless postmortems
- Mentors on-call engineers
- Drives reliability culture
- Communicates to stakeholders

**Strategic:**
- Balances velocity and reliability
- Plans capacity proactively
- Reduces toil systematically
- Influences engineering practices

**Judgment:**
- Knows when to page vs not page
- Prioritizes effectively during incidents
- Makes decisions with incomplete information
- Accepts risk appropriately
