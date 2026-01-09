# Incident Response

## What Is an Incident?

An incident is an unplanned disruption or degradation of service that requires response. Not every alert is an incident.

```
Alert: CPU at 85%
→ Probably not an incident (no user impact)

Alert: Error rate 5x normal
→ Incident (users affected)

Customer report: "Can't checkout"
→ Definitely incident (direct user report)
```

---

## Incident Severity Levels

```
SEV-1 (Critical)
├── Complete service outage
├── Data loss or corruption
├── Security breach
├── All hands on deck
└── Example: Payment processing down

SEV-2 (Major)
├── Significant degradation
├── Major feature unavailable
├── Affects many users
└── Example: Search returns errors for 30% of users

SEV-3 (Minor)
├── Partial degradation
├── Workaround available
├── Limited user impact
└── Example: Export feature slow

SEV-4 (Low)
├── Minor issue
├── No immediate impact
├── Can wait for business hours
└── Example: Admin dashboard slow
```

---

## Incident Response Structure

### Roles

```
Incident Commander (IC)
├── Leads response
├── Makes decisions
├── Coordinates communication
├── Delegates tasks
└── Does NOT debug directly

Technical Lead
├── Drives technical investigation
├── Coordinates engineers
├── Makes technical decisions
└── Reports to IC

Communications Lead
├── Updates stakeholders
├── Posts status page updates
├── Handles customer communication
└── Shields team from interruptions

Scribe
├── Documents timeline
├── Records decisions
├── Captures action items
└── Prepares postmortem draft
```

### Why Separate Roles?

```
Without IC:
Engineer A: "I think it's the database"
Engineer B: "No, it's the network"
Engineer C: "Should we rollback?"
Manager: "What's happening? Customers are calling!"
Support: "What do I tell users?"

Everyone debugging, no one coordinating.
Communication chaos.

With IC:
IC: "A, check database. B, check network. C, prepare rollback."
IC: "Comms, update status page: investigating payment issues"
IC: "A, what did you find?"

Parallel investigation, coordinated updates.
```

---

## Incident Lifecycle

### 1. Detection

```
Sources:
├── Monitoring alerts (automated)
├── Customer reports
├── Internal user reports
├── Automated tests
└── Third-party monitoring

Goal: Minimize Mean Time To Detect (MTTD)
```

### 2. Triage

```
Questions:
├── What's the impact?
├── How many users affected?
├── What's the severity?
├── Who needs to be involved?

Quick assessment: < 5 minutes
```

### 3. Declaration

```
# Incident declared
- Severity assigned
- IC assigned
- Channel created (#incident-1234)
- Stakeholders notified
- Status page updated
```

### 4. Investigation

```
IC coordinates:
├── What changed recently?
├── What do metrics show?
├── What do logs say?
├── What are users reporting?

Work streams:
├── Collect data
├── Form hypotheses
├── Test hypotheses
└── Converge on cause
```

### 5. Mitigation

```
Priority: Stop the bleeding

Options:
├── Rollback deployment
├── Scale up resources
├── Enable feature flag (disable feature)
├── Redirect traffic
├── Apply quick fix
└── Restart services

Mitigation ≠ Root cause fix
Get users working first, fix properly later.
```

### 6. Resolution

```
Service restored:
├── Confirm metrics normal
├── Confirm user reports stopped
├── Monitor for recurrence
└── Declare incident resolved

Status page: Resolved
Team: Stand down
```

### 7. Postmortem

```
After incident:
├── Document timeline
├── Identify root cause
├── Determine contributing factors
├── Create action items
└── Share learnings
```

---

## Incident Communication

### Status Page Updates

```
Bad update:
"We are investigating issues."

What users wonder:
- What issues?
- Am I affected?
- How long?
- Is my data safe?

Good update:
"We are investigating failed checkout attempts.
Some users are unable to complete purchases.
Payments are safe—no charges for failed attempts.
Next update in 15 minutes."

Clear, specific, time-bounded.
```

### Update Frequency

```
SEV-1: Every 15 minutes minimum
SEV-2: Every 30 minutes
SEV-3: Every hour
SEV-4: As needed

Even if no progress:
"Still investigating. Database team reviewing slow queries.
No change to impact. Next update in 15 minutes."
```

### Internal Updates

```
Slack update pattern:

14:05 [IC] Incident declared: Checkout failures
14:05 [IC] Impact: ~30% of checkouts failing
14:07 [IC] @alice investigating app, @bob checking DB
14:12 [Alice] App logs show DB connection timeouts
14:15 [Bob] DB CPU at 100%, found long-running query
14:18 [IC] Mitigation: Killing query. @bob proceeding.
14:20 [Bob] Query killed, connections recovering
14:25 [IC] Metrics improving, checkout success rising
14:35 [IC] Incident resolved. Checkout success at 99.9%
14:36 [IC] Postmortem scheduled for tomorrow 2pm
```

---

## Postmortems

### Purpose

```
Goal: Learn and prevent, NOT blame

Bad postmortem:
"Bob deployed bad code that caused the outage."
→ Bob feels blamed
→ Others hide mistakes
→ No systemic improvement

Good postmortem:
"A configuration change caused increased DB load.
The change wasn't flagged by review process.
We lack load testing for config changes."
→ System improvements identified
→ Everyone learns
→ Culture of transparency
```

### Blameless Culture

```
Principle: People don't come to work to cause outages

If someone made a mistake:
├── Why was the mistake possible?
├── Why wasn't it caught?
├── Why was the impact so severe?
└── How do we prevent it?

Fix the system, not the person.
```

### Postmortem Structure

```
# Incident Postmortem: Checkout Outage 2024-01-15

## Summary
30-minute outage affecting checkout. 
~2,000 failed transactions. 
Revenue impact: ~$50,000.

## Timeline
14:00 - Deployment of payment-service v2.3.1
14:05 - Alerts fire: checkout error rate > 5%
14:07 - IC declared, team assembled
14:12 - Identified DB connection exhaustion
14:15 - Found cause: new feature missing connection pooling
14:20 - Rollback initiated
14:25 - Rollback complete, errors decreasing
14:35 - Incident resolved

## Root Cause
New payment verification feature opened new DB connection 
per request instead of using connection pool. Under normal 
load, this exhausted the 100-connection limit within 5 minutes.

## Contributing Factors
- Code review didn't catch missing pooling
- Load testing didn't run with new feature enabled
- No alert for connection pool exhaustion
- Connection limit was set low (100)

## Action Items
| Action | Owner | Priority | Due |
|--------|-------|----------|-----|
| Add connection pooling | Alice | P0 | 2024-01-17 |
| Add connection pool alert | Bob | P1 | 2024-01-20 |
| Add load test for payment flow | Carol | P1 | 2024-01-22 |
| Review/increase connection limit | DBA | P2 | 2024-01-25 |
| Add pooling to review checklist | Tech Lead | P2 | 2024-01-25 |

## Lessons Learned
- Connection pooling must be enforced at framework level
- Load testing should cover feature flag combinations
- DB connection limits need regular review

## What Went Well
- Quick detection (5 minutes)
- Clear incident communication
- Rollback was smooth
```

### Follow Through

```
Action items without follow-through = wasted postmortem

Track completion:
├── Assign clear owners
├── Set due dates
├── Review in team meetings
├── Close when verified complete

If action item can't be done:
├── Document why
├── Accept the risk explicitly
└── Don't leave it open forever
```

---

## On-Call

### On-Call Responsibilities

```
Primary on-call:
├── First responder to pages
├── Initial triage and diagnosis
├── Escalation if needed
├── Handoff at shift change

Secondary on-call:
├── Backup if primary unavailable
├── Assist on major incidents
├── Second pair of eyes
```

### On-Call Handoff

```
Good handoff:
"Quiet shift. One alert at 3am for high latency, 
self-resolved after 10 minutes—likely the backup job.
Deployment freeze still in effect until tomorrow.
Watch the payment-service, had issues last week."

Bad handoff:
"Nothing happened."
→ No context transferred
→ New person starts blind
```

### On-Call Health

```
Burnout indicators:
├── Too many pages (>2 per shift)
├── Pages during sleep hours
├── Same issues recurring
├── No time to fix issues

Healthy on-call:
├── Few pages (ideally <1 per shift average)
├── Actionable alerts only
├── Time to work on improvements
├── Shared rotation (not always same person)
```

### Reducing Toil

```
Toil: Manual, repetitive work with no lasting value

Examples:
├── Restarting service every day
├── Manually scaling for known load
├── Running reports by hand
├── Manually clearing disk space

Every recurring page should result in:
├── Automation to prevent/fix automatically
├── Code fix to eliminate cause
├── Alert tuning if not actionable
└── Documented runbook at minimum
```

---

## Runbooks

### What Is a Runbook?

```
Runbook: Step-by-step guide for handling specific issues

When alert fires → Look up runbook → Follow steps

Good for:
├── Common issues
├── Complex procedures
├── Knowledge preservation
├── Training new on-callers
```

### Runbook Structure

```markdown
# Runbook: High Database CPU

## Alert
DatabaseCPUHigh fires when CPU > 80% for 5 minutes

## Impact
- Slow queries
- Potential timeouts for users
- May lead to connection exhaustion

## Diagnosis Steps
1. Check for long-running queries:
   ```sql
   SELECT * FROM pg_stat_activity WHERE state != 'idle';
   ```

2. Check for recent deployments:
   - Check deploy channel for recent releases
   - New code may have introduced bad queries

3. Check for unusual traffic:
   - Grafana dashboard: Traffic Overview
   - Is traffic higher than normal?

## Mitigation
### Option A: Kill long query
If a single query is causing high CPU:
```sql
SELECT pg_terminate_backend(pid) FROM pg_stat_activity 
WHERE query LIKE '%slow_query%';
```

### Option B: Scale up
If load is legitimately high:
```bash
terraform apply -var="db_instance_type=db.r5.2xlarge"
```

### Option C: Enable read replica
Route read traffic to replica:
```bash
kubectl set env deployment/api READ_REPLICA_HOST=replica.db
```

## Escalation
If not resolved in 30 minutes, escalate to DBA on-call.

## Prevention
- Review query plans for new endpoints
- Set up slow query alerting
- Consider query result caching
```

---

## Game Days

### What Is a Game Day?

```
Planned exercise to test incident response

Inject controlled failures:
├── Kill a server
├── Increase latency
├── Trigger failover
├── Corrupt data (test environment)

Observe:
├── Does monitoring detect it?
├── Do alerts fire?
├── Does team respond correctly?
├── Do runbooks work?
```

### Game Day Example

```
Scenario: Primary database failover

Setup:
├── Team knows game day is happening
├── Doesn't know exact scenario
├── Production traffic on test cluster

Execution:
├── 10:00 - Kill primary database node
├── Watch monitoring and response
├── Team declares incident
├── Team follows failover runbook

Debrief:
├── Alert fired at 10:01 (good: 1 minute)
├── IC assigned at 10:05 (too slow: 5 minutes)
├── Failover complete at 10:15
├── Runbook step 3 was unclear

Action: Update runbook step 3
```

### Chaos Engineering

```
Game days evolved: Chaos Engineering

Tools:
├── Chaos Monkey: Random instance termination
├── Toxiproxy: Network failures
├── Gremlin: Controlled failure injection
├── LitmusChaos: Kubernetes chaos

Principle: Break things on purpose to build resilience

Start simple:
├── Kill one instance → Does traffic reroute?
├── Add latency → Does circuit breaker work?
├── Fill disk → Does alert fire?

Graduate to complex:
├── Zone failure → Does app survive?
├── Database failover → Is it seamless?
├── Dependency outage → Does degradation work?
```

---

## Metrics

### Incident Metrics

```
MTTD (Mean Time To Detect)
├── Time from incident start to detection
├── Measures monitoring effectiveness
├── Target: < 5 minutes

MTTA (Mean Time To Acknowledge)
├── Time from alert to human response
├── Measures on-call responsiveness
├── Target: < 15 minutes

MTTR (Mean Time To Resolve)
├── Time from incident start to resolution
├── Overall incident handling effectiveness
├── Varies by severity

MTT-M (Mean Time To Mitigate)
├── Time from start to user impact stopped
├── May be before full resolution
├── Target: < 30 minutes for SEV-1
```

### Tracking Improvement

```
Month      | MTTD  | MTTA  | MTTR   | Incidents
-----------+-------+-------+--------+----------
January    | 15min | 20min | 2hr    | 8
February   | 10min | 15min | 1.5hr  | 6
March      | 5min  | 10min | 45min  | 4

Improving: Detection and resolution faster
Also: Fewer incidents (prevention working)
```

---

## Summary

**Incident Structure:**
- Clear roles (IC, Tech Lead, Comms, Scribe)
- Defined severity levels
- Structured communication

**Response Priorities:**
1. Detect quickly
2. Triage correctly
3. Communicate clearly
4. Mitigate first, fix later
5. Learn from postmortems

**Postmortem Culture:**
- Blameless: Fix systems, not people
- Action items: Must be tracked and completed
- Sharing: Learnings benefit everyone

**On-Call Health:**
- Reduce toil through automation
- Maintain reasonable page volume
- Runbooks for common issues
- Game days to test preparedness
