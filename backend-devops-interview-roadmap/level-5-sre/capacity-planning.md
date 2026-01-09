# Capacity Planning

## What Is Capacity Planning?

Capacity planning ensures you have enough resources to handle expected (and unexpected) demand without overspending.

```
Too little capacity:
├── Outages during traffic spikes
├── Slow performance
├── Angry users
└── Lost revenue

Too much capacity:
├── Wasted money
├── Unused resources
├── Harder to justify budget
└── Inefficient operations

Goal: Right amount at right time
```

---

## Forecasting Demand

### Historical Analysis

```
Look at patterns:

Daily pattern:
Traffic
│     ╱╲
│    ╱  ╲
│   ╱    ╲
│  ╱      ╲
│ ╱        ╲____
└─────────────────
  6am  12pm  6pm  12am

Weekly pattern:
Traffic
│ ▂▅█▅▂
│         weekday peak
│              ▂▂ weekend lower
└─────────────────
  Mon      Fri  Sun

Seasonal pattern:
├── Holiday shopping spike
├── Back-to-school surge
├── Tax season peak
└── Year-end close
```

### Growth Projection

```
Method 1: Linear extrapolation
Current: 1000 requests/second
Growth: 10% per month
6 months: 1000 × 1.1^6 = 1,771 rps

Method 2: Business forecast
"Marketing launching campaign, expect 3x traffic"
3 × 1000 = 3000 rps

Method 3: Organic + events
Organic: 1000 rps (10% monthly growth)
Black Friday: 5x multiplier
Peak estimate: 1,771 × 5 = 8,855 rps
```

### Demand Modeling

```
Service requirements:

API Gateway:
├── Current: 10,000 rps
├── Growth: 15% quarterly
├── 1 year: 10,000 × 1.15^4 = 17,490 rps

Database:
├── Current: 500 connections
├── Ratio: 1 API pod = 50 connections
├── Scale API 2x → Need 1000 connections

Storage:
├── Current: 10 TB
├── Growth: 500 GB/month
├── 1 year: 10 + (12 × 0.5) = 16 TB
```

---

## Load Testing

### Why Load Test?

```
Without load testing:
"It works in dev" → Production fails at scale

With load testing:
"It handled 2x expected load" → Confidence for launch
```

### Load Testing Types

```
Smoke Test
├── Light load
├── Verify system works
└── Quick, frequent

Load Test
├── Expected production load
├── Sustained period
├── Find breaking points

Stress Test
├── Beyond expected load
├── Find failure modes
├── Recovery testing

Spike Test
├── Sudden traffic surge
├── Auto-scaling verification
└── Flash sale scenarios

Soak Test
├── Normal load, long duration
├── Memory leaks
├── Resource exhaustion
└── Performance degradation over time
```

### Load Testing Process

```
1. Define scenarios
   ├── What endpoints?
   ├── What request mix?
   ├── What data?
   └── What user behavior?

2. Set targets
   ├── Expected RPS
   ├── Acceptable latency
   ├── Error rate threshold
   └── Resource limits

3. Run baseline
   ├── Current production metrics
   ├── Existing performance
   └── Comparison point

4. Execute tests
   ├── Ramp up gradually
   ├── Monitor all systems
   ├── Record metrics
   └── Note failures

5. Analyze results
   ├── Where did it break?
   ├── What was the limit?
   ├── What degraded first?
   └── What needs improvement?
```

### Load Testing Tools

```
k6:
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },   // Ramp up
    { duration: '5m', target: 100 },   // Stay at 100 users
    { duration: '2m', target: 200 },   // Ramp to 200
    { duration: '5m', target: 200 },   // Stay at 200
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% under 500ms
    http_req_failed: ['rate<0.01'],    // Error rate < 1%
  },
};

export default function () {
  const res = http.get('https://api.example.com/users');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

```
Locust (Python):
from locust import HttpUser, task, between

class WebUser(HttpUser):
    wait_time = between(1, 3)
    
    @task(3)
    def view_products(self):
        self.client.get("/products")
    
    @task(1)
    def checkout(self):
        self.client.post("/checkout", json={"items": [1, 2]})
```

### Test Environment

```
Option 1: Production (carefully!)
├── Real data, real traffic patterns
├── Risk of affecting users
├── Use feature flags, shadow traffic
└── Best for final validation

Option 2: Staging (matches production)
├── Safe from user impact
├── Must mirror production config
├── Data may not be realistic
└── Good for most testing

Option 3: Isolated load test environment
├── Dedicated resources
├── Can push to failure safely
├── May not reflect production quirks
└── Good for early testing
```

---

## Scaling Strategies

### Vertical Scaling (Scale Up)

```
Before: 4 CPU, 8 GB RAM
After:  16 CPU, 32 GB RAM

Pros:
├── Simple (just resize)
├── No code changes
├── No distribution complexity
└── Good for databases

Cons:
├── Has limits (can't scale forever)
├── More expensive per unit
├── Single point of failure
└── Downtime to resize (usually)
```

### Horizontal Scaling (Scale Out)

```
Before: 1 instance
After:  4 instances behind load balancer

Pros:
├── No upper limit (theoretically)
├── Cost-effective at scale
├── Redundancy built in
└── Can scale incrementally

Cons:
├── Application must support it
├── State management complexity
├── Coordination overhead
└── More operational complexity
```

### Auto-Scaling

```yaml
# Kubernetes HPA example
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Pods
      pods:
        metric:
          name: requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"
```

### Scaling Decisions

```
When to scale vertically:
├── Database (often easier than sharding)
├── Single-threaded workloads
├── Quick fix while redesigning
└── Stateful applications

When to scale horizontally:
├── Stateless services
├── Web servers, API servers
├── When vertical limits reached
└── For high availability

When to auto-scale:
├── Variable/unpredictable load
├── Cost optimization important
├── Traffic has clear patterns
└── Application handles scaling gracefully
```

---

## Resource Planning

### Compute

```
Sizing process:
1. Baseline: What does one pod/instance handle?
   1 pod = 100 rps at 70% CPU

2. Calculate: How many for expected load?
   Expected: 1000 rps
   Pods needed: 1000 / 100 = 10 pods

3. Add buffer: What about spikes?
   2x buffer: 20 pods max
   
4. Plan growth: 6 months ahead
   6-month load: 1500 rps
   Pods needed: 15 baseline, 30 max
```

### Database

```
Factors:
├── Connection limits (max concurrent)
├── Storage (current + growth)
├── IOPS (read/write operations)
├── CPU (query complexity)
└── Memory (working set)

Sizing example:
Current:
├── 500 connections (80% of 600 limit) ← Scale soon
├── 200 GB storage (10% growth/month)
├── 3000 IOPS (50% of capacity)
└── 70% CPU during peaks ← Monitor

6-month plan:
├── Upgrade to larger instance (connection limit)
├── Storage: 200 + (6 × 20) = 320 GB
├── IOPS may need upgrade if queries increase
└── Consider read replicas for CPU
```

### Storage

```
Categories:
├── Database storage (fast, expensive)
├── Object storage (cheap, scalable)
├── Cache (fast, limited)
└── Archive (cheapest, slow access)

Planning:
├── What data do you have?
├── What access patterns?
├── What retention requirements?
└── What performance needs?

Example:
├── Hot data (last 30 days): SSD, 500 GB
├── Warm data (1 year): Standard, 2 TB
├── Archive (compliance): Glacier, 10 TB
```

### Network

```
Bandwidth planning:
├── Inter-service traffic
├── External API calls
├── Data transfer costs
├── CDN egress

Example:
├── Current egress: 10 TB/month
├── Growth: 20% per month
├── 6 months: 30 TB/month
├── Cost at $0.09/GB: $2,700/month

Optimization:
├── Cache at edge (CDN)
├── Compress responses
├── Batch API calls
└── Regional deployments
```

---

## Cost Optimization

### Right-Sizing

```
Over-provisioned:
├── Instance: m5.xlarge (4 CPU, 16 GB)
├── Actual usage: 20% CPU, 3 GB RAM
├── Monthly cost: $140

Right-sized:
├── Instance: t3.medium (2 CPU, 4 GB)
├── Usage: 40% CPU, 3 GB RAM
├── Monthly cost: $30
├── Savings: 78%
```

### Reserved Capacity

```
On-demand: $0.10/hour = $876/year
1-year reserved: $0.06/hour = $525/year (40% savings)
3-year reserved: $0.04/hour = $350/year (60% savings)

When to reserve:
├── Predictable baseline load
├── Know you'll need for 1+ year
├── Can commit to instance type/region
└── Significant portion of spend

Don't reserve:
├── Variable workloads
├── Uncertain requirements
├── Testing/development
└── Short-term projects
```

### Spot/Preemptible Instances

```
Spot pricing: 60-90% discount
Caveat: Can be terminated with 2-minute warning

Good for:
├── Batch processing
├── Stateless workers
├── Fault-tolerant workloads
├── Development environments

Bad for:
├── Production web servers (unless handled)
├── Stateful applications
├── Long-running single tasks
└── Anything requiring stability
```

### Cost Monitoring

```
Monthly review:
├── What are we spending?
├── What changed from last month?
├── Are we over-provisioned?
├── What's growing fastest?

Alerts:
├── Daily spend > threshold
├── Resource created without tags
├── Unused resources (0 traffic for 7 days)
└── Forecast exceeds budget
```

---

## Capacity Planning Process

### Annual Planning

```
Q4: Next year planning
├── Business forecast: Expected growth
├── Product roadmap: New features, launches
├── Infrastructure audit: Current state
├── Budget request: Resources needed

Output: Capacity plan with quarterly milestones
```

### Quarterly Review

```
Each quarter:
├── Actual vs projected
├── Adjust forecasts
├── Plan next quarter purchases
├── Review costs

Questions:
├── Are we on track?
├── Any surprises?
├── What do we need to order?
└── Budget adjustments needed?
```

### Event Planning

```
Special events:
├── Product launch
├── Marketing campaign
├── Seasonal peak (Black Friday)
├── Major update release

Process:
├── Estimate traffic multiplier
├── Load test at that level
├── Pre-scale resources
├── Monitor closely during event
├── Scale back after
```

### Capacity Plan Document

```markdown
# API Service Capacity Plan 2024

## Current State (Q4 2023)
- Traffic: 10,000 rps average, 25,000 rps peak
- Compute: 50 pods (m5.large), 70% CPU average
- Database: db.r5.2xlarge, 80% connection limit
- Cost: $15,000/month

## Growth Assumptions
- Organic: 10% month-over-month
- Product launch Q2: +50% traffic
- Holiday Q4: 3x peak

## Quarterly Projections

### Q1 2024
- Traffic: 13,000 rps avg
- Compute: 65 pods (auto-scaled)
- Database: Current sufficient
- Cost: $19,500/month

### Q2 2024
- Traffic: 26,000 rps avg (launch)
- Compute: 130 pods needed
- Database: Upgrade to db.r5.4xlarge
- Cost: $42,000/month

### Q3 2024
- Traffic: 30,000 rps avg
- Compute: 150 pods
- Database: Add read replica
- Cost: $48,000/month

### Q4 2024
- Traffic: 35,000 rps avg, 100,000 peak
- Compute: 250 pods max
- Database: Consider sharding for 2025
- Cost: $60,000/month (holiday)

## Actions Required
| Action | When | Cost | Owner |
|--------|------|------|-------|
| Approve Q2 scaling | Feb | +$22k/mo | Finance |
| DB upgrade | April | +$3k/mo | DBA |
| Read replica | July | +$2k/mo | DBA |
| Load test for holiday | October | - | SRE |

## Risks
- Launch traffic higher than expected: Mitigation = over-provision 20%
- Database becomes bottleneck: Mitigation = sharding plan ready
- Cost exceeds budget: Mitigation = optimize before scaling
```

---

## Summary

**Forecasting:**
- Historical patterns (daily, weekly, seasonal)
- Business forecasts (launches, campaigns)
- Growth projections

**Load Testing:**
- Test before you scale
- Know your limits
- Verify auto-scaling works

**Scaling:**
- Vertical: Simpler but limited
- Horizontal: Scalable but complex
- Auto-scaling: Cost-efficient but requires setup

**Cost Optimization:**
- Right-size resources
- Reserve predictable capacity
- Use spot for appropriate workloads
- Monitor and review regularly

**Planning Process:**
- Annual: Big picture, budget
- Quarterly: Adjustments, purchases
- Event-based: Special preparations
