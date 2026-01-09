# Level 3: Microservices Architect

## Who This Level Is For

You understand single-service optimization. Now you need to understand what happens when your system becomes many services, each owned by different teams, deployed independently, and failing in ways that cascade across the entire system.

This level is about distributed systems thinking.

---

## The Microservices Reality Check

Microservices solve organizational problems, not technical ones. They allow teams to deploy independently, choose their own technology, and own their domain end-to-end.

But they introduce:
- Network boundaries where function calls used to be
- Consistency challenges across services
- Operational complexity that compounds with each new service
- Debugging difficulty when issues span multiple services

If you cannot articulate both the benefits and the costs, you do not understand microservices.

---

## What You Will Learn

### Containerization
- Docker image layering and optimization
- Container networking modes
- Resource limits and isolation
- Why containers are not VMs
- Multi-stage builds for production

### Kubernetes Fundamentals
- Pod lifecycle and scheduling
- Services and networking model
- ConfigMaps, Secrets management
- Deployments, ReplicaSets, StatefulSets
- When NOT to use Kubernetes

### Service Communication
- HTTP/REST vs gRPC vs async messaging
- Service discovery patterns
- API Gateway vs BFF pattern
- Retry and timeout propagation
- Idempotency in distributed systems

### Distributed Systems Patterns
- Distributed locks and their pitfalls
- Event sourcing introduction
- Saga pattern for distributed transactions
- Exactly-once semantics (or why it does not exist)
- CAP theorem and real-world implications

### Networking Deep Dive
- DNS in container orchestration
- Service mesh concepts
- Network latency and timeout cascades
- mTLS between services

---

## Key Concepts

### The Network is Not Reliable

Everything that worked within a single process now has failure modes:

```
Local function call:
result = process_order(order)  # Fails or succeeds. That's it.

Network call:
result = order_service.process(order)
# Could fail because:
# - Network timeout
# - Service crashed
# - Service overloaded, rejected request
# - Request succeeded but response lost
# - Request succeeded, response delayed, you retried, now processed twice
```

### Distributed Transactions Do Not Exist

You cannot have atomic transactions across services without significant trade-offs.

```
Monolith:
BEGIN TRANSACTION;
  deduct_inventory(product_id, quantity);
  charge_payment(user_id, amount);
  create_order(user_id, product_id, quantity);
COMMIT;
-- Either all happen or none. Simple.

Microservices:
inventory_service.reserve(product_id, quantity)  # Succeeds
payment_service.charge(user_id, amount)          # Fails!
# Now what? Inventory is reserved but payment failed.
# Need compensating transaction to release inventory.
# What if that fails too?
```

### Containers Are Not Small VMs

Containers share the host kernel. They are process isolation, not machine isolation.

```
VM:
+------------------+  +------------------+
|  App A           |  |  App B           |
|  Guest OS        |  |  Guest OS        |
|  (Full kernel)   |  |  (Full kernel)   |
+------------------+  +------------------+
|            Hypervisor                  |
+----------------------------------------+
|              Host OS                   |
+----------------------------------------+

Container:
+----------+  +----------+
|  App A   |  |  App B   |
+----------+  +----------+
|     Container Runtime  |
+------------------------+
|       Host OS          |
|   (Shared kernel)      |
+------------------------+

Implications:
- Containers start in seconds, VMs in minutes
- Container kernel exploits affect all containers
- Resource limits are enforced by kernel cgroups
- Filesystem is layered, not a complete disk image
```

---

## Level 3 Topics

| Document | Focus Areas |
|----------|-------------|
| [Containerization](containerization.md) | Docker internals, image optimization, security |
| [Kubernetes Fundamentals](kubernetes-fundamentals.md) | Core objects, scheduling, networking |
| [Service Communication](service-communication.md) | REST vs gRPC vs async, service discovery |
| [Distributed Patterns](distributed-patterns.md) | Sagas, event sourcing, distributed locks |
| [Networking](networking.md) | DNS, service mesh, mTLS, latency |
| [Interview Q&A](interview-qna.md) | Practice questions for this level |

---

## Before and After: Level 3 Transformation

**Before Level 3:**
- "We'll just use microservices, it'll scale better"
- Treats network calls like function calls
- Designs for happy path only
- Assumes Kubernetes solves all deployment problems

**After Level 3:**
- "Microservices add complexity; here's why it's worth it for us..."
- Designs for partial failure in every inter-service call
- Implements compensating transactions and idempotency
- Understands when Kubernetes is overkill

---

## Self-Assessment Questions

Before moving to Level 4, you should be able to answer:

1. What happens if a service call succeeds but the response is lost?
2. Why is exactly-once delivery impossible in distributed systems?
3. When would you choose gRPC over REST?
4. What is the Saga pattern and when would you use it?
5. Why do Docker images have layers?
6. What happens when a Kubernetes pod exceeds its memory limit?
7. How does service discovery work in Kubernetes?
8. What is the difference between service mesh and API gateway?

If any of these are unclear, spend more time with the materials before proceeding.

---

## Common Mistakes at This Level

### 1. Distributed Monolith
```
"We have microservices!"
But:
- All services deploy together
- One service change requires changes in 5 others
- Services share a database
- Synchronous calls form a long chain

You have a monolith with network latency tax.
```

### 2. Ignoring Partial Failure
```
// Naive implementation
async function checkout(cart) {
    await inventoryService.reserve(cart.items);
    await paymentService.charge(cart.total);
    await orderService.create(cart);
    await emailService.sendConfirmation(cart.user);
    return { success: true };
}
// What if paymentService fails after inventoryService succeeds?
// What if orderService fails after payment?
```

### 3. Over-Containerizing
```
Not everything needs to be a separate service:
- Shared library? Keep it as a library.
- Simple CRUD with one owner? Keep it in the main app.
- Rarely changed component? Doesn't need independent deployment.

Each service adds:
- Network latency
- Failure modes  
- Operational overhead
- Team coordination complexity
```

---

## Progression Path

```
Level 2: "I can optimize a single application"
    │
    ▼
Level 3: "I can design systems with multiple services that communicate reliably"
    │
    ▼
Level 4: "I can automate the infrastructure that runs these services"
```

Distributed systems thinking is foundational. Every subsequent level assumes you understand that the network is unreliable, partial failure is normal, and consistency is expensive.
