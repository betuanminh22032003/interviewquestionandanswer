# Trade-off Decisions

## The Reality of Engineering Decisions

Every decision involves trade-offs. There are no perfect solutions, only choices with different consequences.

```
"Should we use microservices or monolith?"
├── Wrong question

"Given our team size, growth expectations, and 
reliability requirements, which architecture 
lets us move fastest while staying reliable?"
├── Better question
```

---

## Framework for Decision Making

### 1. Define the Problem

```
Bad: "We need to improve performance"

Better: "Checkout takes 3 seconds. 
Users abandon at 2x rate compared to 1-second response.
Target: < 1 second for 95th percentile."

Clear problem = clear evaluation criteria
```

### 2. Identify Options

```
Don't jump to first solution. List options:

Option A: Optimize database queries
Option B: Add caching layer
Option C: Move to faster database
Option D: Rewrite checkout flow
Option E: Accept current performance

Each option has trade-offs.
```

### 3. Evaluate Trade-offs

```
For each option:
├── What does it cost? (time, money, complexity)
├── What does it gain? (performance, reliability, features)
├── What risks does it introduce?
├── What does it enable/prevent in future?
└── What's the reversibility?
```

### 4. Make a Decision

```
Document:
├── What we decided
├── Why we decided it
├── What alternatives we considered
├── What trade-offs we accepted
└── When to revisit

Future you will thank present you.
```

---

## Common Trade-offs

### Consistency vs Availability

```
CAP Theorem reality:

Strong consistency:
├── All reads see latest write
├── May be unavailable during partitions
├── Example: Financial transactions

Eventual consistency:
├── Reads may see stale data
├── Higher availability
├── Example: Social media likes

Decision factors:
├── What's the cost of stale data?
├── What's the cost of unavailability?
├── Can business logic handle inconsistency?
└── What do users expect?
```

### Speed vs Safety

```
Fast deployments:
├── Quick feedback
├── Higher risk of bugs in production
├── Smaller blast radius (if frequent)

Slow deployments (more gates):
├── More testing, review
├── Bugs caught before production
├── Slower feedback, longer cycles
├── Changes pile up (bigger blast radius)

Balance:
├── Fast deploys + feature flags + good monitoring
├── Quick rollback capability
├── Canary deployments
└── Progressive rollouts
```

### Build vs Buy

```
Build:
├── Exactly what you need
├── No vendor lock-in
├── Ongoing maintenance burden
├── Opportunity cost (could build features)

Buy:
├── Faster to deploy
├── Vendor expertise
├── Ongoing cost
├── May not fit exactly

Decision factors:
├── Is this your core competency?
├── How much customization needed?
├── What's total cost of ownership?
├── What's the vendor's reliability?
```

### Now vs Later

```
Fix now:
├── Clean code/system
├── Immediate cost (time/resources)
├── May be premature optimization

Fix later:
├── Ship faster today
├── Accumulates as technical debt
├── May become harder to fix

Technical debt is a loan:
├── Small debt = manageable, worth the speed
├── Large debt = interest payments slow everything
└── Some debt = never paid back (rewrite needed)
```

### Performance vs Cost

```
Optimize performance:
├── Better user experience
├── Higher infrastructure cost
├── Engineering time spent on optimization

Accept worse performance:
├── Lower cost
├── Faster development
├── May lose users

Find the knee of the curve:
├── Initial optimizations: High impact, low cost
├── Later optimizations: Low impact, high cost
└── Stop when marginal cost > marginal benefit
```

---

## Decision Patterns

### Two-Way vs One-Way Doors

```
Two-way door (reversible):
├── Can undo easily
├── Decide quickly
├── Learn from doing
├── Example: Feature flag, config change

One-way door (irreversible):
├── Hard/impossible to undo
├── Decide carefully
├── Gather more information first
├── Example: Database migration, public API

Amazon approach:
├── Most decisions are two-way doors
├── Treat them that way (decide fast)
├── Reserve careful analysis for one-way doors
```

### Reversibility Assessment

```
Questions:
├── Can we roll back?
├── How quickly?
├── What's the cost of rollback?
├── What data would we lose?

High reversibility:
├── Feature flag: Toggle off instantly
├── Config change: Revert in minutes
├── New service: Deprecate if not used

Low reversibility:
├── Data model change: Requires migration
├── API contract: Clients depend on it
├── Security incident: Damage done
```

### Time-Boxed Decisions

```
Problem: Analysis paralysis

Solution: Time-box the decision

"We will decide by Friday with available information"

After deadline:
├── Make best decision possible
├── Document uncertainties
├── Plan to revisit with more data
└── Don't let perfect prevent good
```

### Disagree and Commit

```
Team can't reach consensus?

Process:
1. Everyone states position and reasoning
2. Decision maker decides
3. Disagreers commit to decision
4. Set review point to reassess

"I disagree, but I'll commit to making this work.
Let's check in after Q1 to see how it's going."

Prevents: Endless debate
Enables: Moving forward with aligned execution
```

---

## Specific Trade-off Scenarios

### Scenario 1: Monolith vs Microservices

```
Startup, 5 engineers, product-market fit unclear:

Monolith:
├── Fast development
├── Simple deployment
├── Easy to change
├── Good for uncertain requirements

Microservices:
├── Overhead for small team
├── Distributed systems complexity
├── Over-engineering for current scale
└── Not recommended

Decision: Monolith
Revisit: When team > 15 or clear scaling needs
```

```
Scale-up, 50 engineers, clear domain boundaries:

Monolith:
├── Deployment conflicts
├── Hard to scale specific parts
├── Everyone touches everything
└── Slowing down

Microservices:
├── Team autonomy
├── Independent scaling
├── Complexity is worth it now
└── Recommended

Decision: Gradual extraction of services
Approach: Strangler fig pattern
```

### Scenario 2: SQL vs NoSQL

```
Scenario: E-commerce orders

SQL:
├── Strong consistency (order accuracy)
├── Transactions (payment + inventory)
├── Complex queries (reporting)
├── Schema enforces data integrity
└── Recommended for orders

NoSQL:
├── Better for high write throughput
├── Flexible schema (product catalog)
├── Easier horizontal scaling
└── Recommended for product catalog

Decision: SQL for orders, NoSQL for catalog
Each data type has different needs.
```

### Scenario 3: In-House vs SaaS

```
Scenario: Need monitoring solution

Build:
├── 3 months engineering time
├── Ongoing maintenance (0.5 FTE)
├── Exactly what we need
└── Total: ~$200k/year equivalent

Buy (Datadog):
├── Immediate availability
├── $50k/year at current scale
├── Feature improvements from vendor
├── Some features we don't need
└── Lock-in to vendor

Decision: Buy
Reasoning:
├── Monitoring is not our core business
├── Faster time to value
├── Engineering time better spent on product
└── Can migrate later if needed
```

### Scenario 4: Reliability vs Velocity

```
Scenario: Error budget exhausted, big feature ready

Option A: Ship feature anyway
├── Business pressure to deliver
├── Risk: More outages, user trust erosion
├── May spend next month firefighting

Option B: Hold feature, fix reliability
├── Miss deadline
├── Improve stability
├── Healthier system for future features

Option C: Ship with extra safeguards
├── Partial rollout (10% of users)
├── Heavy monitoring
├── Instant rollback ready
├── Compromise approach

Decision: Depends on context
├── If feature is revenue-critical: Option C with safeguards
├── If stability is critical (e.g., healthcare): Option B
├── Never Option A blindly
```

---

## Communicating Trade-offs

### To Engineering Team

```
"We're choosing Redis for caching over Memcached.

Trade-offs accepted:
├── More operational complexity (persistence, replication)
├── Higher memory overhead per key

Trade-offs gained:
├── Rich data structures (sorted sets for leaderboards)
├── Built-in replication (availability)
├── Single tool for multiple use cases

Alternative considered:
├── Memcached: Simpler, but would need separate solution
    for leaderboards

Reversibility: Medium
├── Would require code changes to switch
├── Can migrate gradually if needed"
```

### To Leadership

```
"We recommend investing 2 sprints in database migration.

Business impact:
├── Current: Query timeouts causing 5% checkout failures
├── After: Projected <0.1% failures
├── Revenue impact: $50k/month recovery

Trade-off:
├── 2 sprints = 4 weeks of feature work delayed
├── Risk: Migration issues (mitigation: blue-green)

Alternative considered:
├── Quick fix (add indices): Buys 3 months max
├── We'd face same decision in Q2 with less time

Recommendation: Do it now while we have runway"
```

### To Stakeholders

```
"Feature X will be delayed by 2 weeks.

Why:
├── Original estimate assumed existing auth system
├── Discovered auth can't support new requirements
├── Options: Quick hack (technical debt) or proper solution

Decision: Proper solution
├── Quick hack would cause security review failure
├── Proper solution enables features Y and Z next quarter
├── 2 weeks now saves 6 weeks later

What we need:
├── Approval for revised timeline
├── Stakeholder communication support"
```

---

## Decision Documentation

### Architecture Decision Record (ADR)

```markdown
# ADR-001: Use PostgreSQL for Primary Database

## Status
Accepted

## Context
We need a database for our new service. 
Expected load: 1000 writes/second, 10000 reads/second.
Data model: Relational with complex queries.
Team familiarity: Strong PostgreSQL, some MongoDB.

## Decision
We will use PostgreSQL as our primary database.

## Consequences

### Positive
- Strong consistency guarantees
- Complex query support (reporting needs)
- Team expertise reduces learning curve
- Mature ecosystem (tooling, hosting options)

### Negative
- Horizontal scaling more complex than NoSQL
- Schema migrations require coordination
- May need read replicas for read scaling

## Alternatives Considered

### MongoDB
- Rejected: Our data is relational, would require 
  denormalization leading to consistency issues.

### CockroachDB
- Rejected: Team has no experience, 
  operational complexity not justified at our scale.

## Review Date
Revisit in 12 months or if writes exceed 10k/second.
```

### Decision Log

```markdown
| Date | Decision | Rationale | Owner | Review |
|------|----------|-----------|-------|--------|
| 2024-01 | Redis for caching | Data structures, replication | Alice | 2024-07 |
| 2024-02 | Kubernetes | Team growth, multi-service | Bob | 2024-08 |
| 2024-03 | Datadog over self-hosted | Cost, features, maintenance | Carol | 2025-03 |
```

---

## Anti-Patterns

### Decision by Committee

```
Problem:
├── Everyone must agree
├── Lowest common denominator
├── Takes forever
├── No accountability

Better:
├── Designated decision maker
├── Input from stakeholders
├── Clear deadline
├── Decision maker owns outcome
```

### Resume-Driven Development

```
Problem:
├── Choose technology because it's cool
├── Not because it solves the problem
├── "Let's use Kubernetes" (for 2 services, 1 engineer)

Better:
├── What problem are we solving?
├── What's the simplest solution?
├── Is complexity justified by requirements?
```

### Infinite Analysis

```
Problem:
├── Need more data
├── Let's do another study
├── We'll decide next quarter
├── Meanwhile, opportunity passes

Better:
├── What's the cost of deciding wrong?
├── Can we decide with 70% certainty?
├── Is decision reversible?
├── Time-box analysis
```

### Sunk Cost Fallacy

```
Problem:
├── "We've invested 6 months in this approach"
├── "Can't abandon now"
├── Continuing to invest in failing approach

Better:
├── Evaluate current position, not past investment
├── Would we start this approach today?
├── Past cost is irrelevant to future decisions
```

---

## Summary

**Framework:**
1. Define problem clearly
2. List options (don't jump to first)
3. Evaluate trade-offs explicitly
4. Decide with available information
5. Document reasoning

**Key Concepts:**
- Two-way vs one-way doors
- Time-boxed decisions
- Disagree and commit
- Reversibility assessment

**Communication:**
- Explicit trade-offs
- Alternatives considered
- Business impact
- Review points

**Avoid:**
- Decision by committee
- Resume-driven choices
- Infinite analysis
- Sunk cost thinking
