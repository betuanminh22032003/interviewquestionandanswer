# Level 5: Site Reliability Engineering (SRE)

## Who This Level Is For

You've mastered DevOps tooling. Now you need to think about reliability at scale—not just deploying applications, but keeping them running, healthy, and trustworthy for users.

**Prerequisites:**
- Completed Level 4 (DevOps fundamentals)
- Experience operating production systems
- Understanding of distributed systems

---

## The SRE Mindset

SRE applies software engineering principles to operations problems. The core philosophy:

```
Reliability = Users can use the system when they need to

Not uptime for uptime's sake.
Not perfection.
Reliability that serves the business.
```

**Key principles:**

1. **Measure reliability scientifically**: SLIs, SLOs, error budgets
2. **Embrace risk**: 100% reliability is wrong target
3. **Automate everything**: Toil is the enemy
4. **Learn from failure**: Blameless postmortems
5. **Balance velocity and reliability**: Error budgets enable both

---

## What You'll Learn

### Reliability Thinking
- SLAs vs SLOs vs SLIs
- Error budgets and how they drive decisions
- Risk analysis for systems
- The cost of reliability

### Incident Response
- Structured incident management
- Effective communication during outages
- Postmortem culture
- Learning from failures

### Capacity Planning
- Forecasting demand
- Load testing strategies
- Scaling decisions
- Cost optimization vs reliability trade-offs

### Trade-off Decisions
- Making decisions with incomplete data
- Balancing competing concerns
- Long-term vs short-term thinking
- Technical debt management

---

## How SRE Differs from DevOps

```
DevOps                           SRE
├── Culture and practices        ├── Specific practices from Google
├── Breaking down silos          ├── Software engineering for ops
├── CI/CD automation             ├── Error budgets
├── Infrastructure as code       ├── SLI/SLO framework
└── Broad scope                  └── Reliability focused

SRE is one way to implement DevOps principles
```

---

## Error Budget Concept

```
If SLO = 99.9% availability (8.76 hours downtime/year)

Error Budget = 0.1% = 8.76 hours

Budget remaining this quarter: 2.19 hours

Spent: 1 hour on incident last week

Remaining: 1.19 hours

Decisions:
├── Budget > 0: Can deploy risky features
├── Budget ≈ 0: Slow down, focus on reliability
└── Budget < 0: Stop features, fix reliability
```

---

## The Files in This Level

| File | Focus |
|------|-------|
| [reliability-thinking.md](reliability-thinking.md) | SLIs, SLOs, SLAs, error budgets |
| [incident-response.md](incident-response.md) | Incident management, postmortems |
| [capacity-planning.md](capacity-planning.md) | Forecasting, load testing, scaling |
| [tradeoff-decisions.md](tradeoff-decisions.md) | Decision-making frameworks |
| [interview-qna.md](interview-qna.md) | SRE interview questions |

---

## Study Approach

**Week 1: Reliability Framework**
- Understand SLI/SLO/SLA distinctions
- Design SLOs for a sample service
- Calculate error budgets

**Week 2: Incident Response**
- Study incident management frameworks
- Practice structured communication
- Write a postmortem for a past incident

**Week 3: Capacity Planning**
- Forecast load for a service
- Design a load testing strategy
- Model scaling costs

**Week 4: Integration**
- Practice trade-off discussions
- Mock incident simulations
- SRE interview prep

---

## Core Reading

- Google SRE Book (free online)
- The Site Reliability Workbook
- Incident Management for Operations

---

## What Interviewers Look For at This Level

**Technical:**
- Can define meaningful SLOs
- Understands error budgets and their implications
- Has incident response experience
- Can reason about capacity and scaling

**Problem-solving:**
- Handles ambiguity well
- Makes decisions with incomplete data
- Balances competing concerns
- Thinks about long-term consequences

**Communication:**
- Clear during stressful situations
- Can explain technical issues to non-technical stakeholders
- Documents well
- Facilitates blameless discussions

---

## Next Steps

After completing this level, you should be able to:
- Design and defend SLOs for any service
- Lead incident response effectively
- Plan capacity for growing systems
- Make principled trade-off decisions

Continue to the first topic: [Reliability Thinking](reliability-thinking.md)
