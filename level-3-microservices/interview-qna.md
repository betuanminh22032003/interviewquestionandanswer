# Level 3: Interview Questions and Answers

## Container Questions

### Q1: Why does Docker use layers, and what problems can arise from poor layer design?

**Short Answer:**
Layers enable caching and sharing. Each Dockerfile instruction creates a layer. Problems: changing early layers invalidates all subsequent cache, copying unnecessary files bloats images, and secrets in layers persist even if "deleted" later.

**Deep Answer:**

**How Layers Work:**
```
Dockerfile:
FROM python:3.11-slim     # Layer 1: Base image (~120MB)
WORKDIR /app              # Layer 2: Metadata change (~0KB)
COPY requirements.txt .   # Layer 3: File added (~1KB)
RUN pip install -r req... # Layer 4: Packages (~50MB)
COPY . .                  # Layer 5: Application (~5MB)
CMD ["python", "app.py"]  # Layer 6: Metadata (~0KB)

Total: ~176MB

Build 1: All layers created
Build 2: Change app.py only
  - Layers 1-4: FROM CACHE (instant)
  - Layer 5-6: Rebuilt (seconds)
```

**Layer Caching Benefits:**
```
Shared base layers:
Image A: python:3.11-slim (120MB) + app A (20MB)
Image B: python:3.11-slim (120MB) + app B (15MB)

On same host:
Base layer stored once = 120MB
Total storage: 120 + 20 + 15 = 155MB
Not: 140 + 135 = 275MB
```

**Problem 1: Cache Invalidation Cascade**
```dockerfile
# Bad order: Code change invalidates dependency install
FROM python:3.11-slim
COPY . .                           # Code changes here
RUN pip install -r requirements.txt # Reinstall every build
CMD ["python", "app.py"]

# Good order: Dependencies cached until requirements change
FROM python:3.11-slim
COPY requirements.txt .            # Only this file
RUN pip install -r requirements.txt # Cached if requirements same
COPY . .                           # Code changes don't affect above
CMD ["python", "app.py"]
```

**Problem 2: Secrets in Layers**
```dockerfile
# WRONG: Secret persists in layer
FROM alpine
COPY ./private-key.pem /app/
RUN do-something-with-key
RUN rm /app/private-key.pem  # File "deleted" but layer still has it!

# Anyone with image access can:
docker history image-name
docker save image-name | tar -xf -
# Find the layer with the secret

# Solutions:
# 1. Multi-stage build (don't copy secret to final image)
# 2. BuildKit secrets: RUN --mount=type=secret,id=mysecret
# 3. Runtime secrets (mount at container start)
```

**Problem 3: Bloated Images**
```dockerfile
# Bad: Build tools in final image
FROM python:3.11
RUN apt-get update && apt-get install -y gcc build-essential
COPY . .
RUN pip install -r requirements.txt
# Image: 900MB (includes gcc, build tools)

# Good: Multi-stage
FROM python:3.11 AS builder
RUN apt-get update && apt-get install -y gcc
COPY requirements.txt .
RUN pip wheel --no-cache-dir -r requirements.txt -w /wheels

FROM python:3.11-slim
COPY --from=builder /wheels /wheels
RUN pip install --no-cache /wheels/*
COPY . .
# Image: 200MB (no build tools)
```

**Common Wrong Answers:**
- "Layers are just for organization"
- Not understanding cache invalidation
- Thinks `RUN rm` actually removes data from image

**Follow-up Questions:**
- "How would you debug a layer that's unexpectedly large?"
- "What's the difference between COPY and ADD?"

**Red Flags:**
- Doesn't mention caching
- Can't explain cache invalidation order
- Unaware of secret exposure risk

---

### Q2: A Kubernetes pod keeps restarting. Walk through your debugging process.

**Short Answer:**
Check pod status and events (`kubectl describe pod`), look at logs from previous instance (`kubectl logs --previous`), verify resource limits aren't too restrictive, check liveness probe configuration, and examine if dependencies are available.

**Deep Answer:**

**Step 1: Get Status Overview**
```bash
kubectl get pod problematic-pod -o wide
# NAME             READY   STATUS           RESTARTS   AGE
# problematic-pod  0/1     CrashLoopBackOff 5          10m

# CrashLoopBackOff: Container keeps crashing
# ImagePullBackOff: Can't pull image
# Pending: Not scheduled yet
# OOMKilled: Out of memory
```

**Step 2: Describe Pod for Events**
```bash
kubectl describe pod problematic-pod

# Look at:
# - Events section (scheduling, pulling, starting)
# - State section (reason for current state)
# - Last State (why previous instance terminated)

# Example output:
# State:          Waiting
#   Reason:       CrashLoopBackOff
# Last State:     Terminated
#   Reason:       OOMKilled  # <-- Found it!
#   Exit Code:    137
```

**Step 3: Check Logs**
```bash
# Current instance logs (may be empty if crashed immediately)
kubectl logs problematic-pod

# Previous instance logs (what failed last time)
kubectl logs problematic-pod --previous

# Multi-container pod
kubectl logs problematic-pod -c container-name --previous
```

**Step 4: Common Causes and Fixes**

**OOMKilled (Exit Code 137):**
```yaml
# Problem: Memory limit too low
resources:
  limits:
    memory: "64Mi"  # App needs more than this

# Fix: Increase limit or optimize app memory
resources:
  limits:
    memory: "256Mi"
```

**Liveness Probe Failure:**
```yaml
# Problem: Probe too aggressive
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5   # App takes 30s to start
  periodSeconds: 5
  failureThreshold: 1      # One failure = restart

# Fix: Give more time
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 60  # Wait for startup
  periodSeconds: 10
  failureThreshold: 3      # Allow transient failures
```

**Dependency Not Available:**
```bash
# Logs show:
# "Connection refused to database:5432"

# Check if dependency is running
kubectl get pods -l app=database
kubectl get svc database

# Fix: Add init container to wait for dependency
initContainers:
- name: wait-for-db
  image: busybox
  command: ['sh', '-c', 'until nc -z database 5432; do sleep 2; done']
```

**Config/Secret Missing:**
```bash
# Describe shows:
# Warning  Failed  create container: configmap "app-config" not found

# Fix: Create the configmap
kubectl create configmap app-config --from-file=config.yaml
```

**Step 5: Interactive Debugging**
```bash
# If container runs briefly, exec in
kubectl exec -it problematic-pod -- /bin/sh

# If it crashes immediately, override entrypoint
kubectl run debug --image=myapp:v1 --command -- sleep 3600
kubectl exec -it debug -- /bin/sh
# Now investigate filesystem, try running app manually
```

**Common Wrong Answers:**
- "Just delete and recreate the pod"
- Not checking `--previous` logs
- Ignoring events in describe output

**Follow-up Questions:**
- "The pod is in Pending state. What do you check?"
- "Logs show the app starts successfully but pod keeps restarting. Why?"

**Red Flags:**
- No systematic approach
- Doesn't know about `--previous` flag
- Skips `describe` and goes straight to logs

---

## Service Communication Questions

### Q3: When would you choose gRPC over REST for service communication?

**Short Answer:**
Choose gRPC when: high throughput/low latency is critical, you need streaming, strong typing is important, and all clients are internal services you control. Stick with REST for public APIs, browser clients, and when simplicity matters more than performance.

**Deep Answer:**

**gRPC Advantages:**

**1. Performance:**
```
REST/JSON:
- Text serialization (verbose)
- HTTP/1.1 (one request per connection or connection pooling)
- Typical payload: {"userId": 123, "name": "John"}

gRPC/Protobuf:
- Binary serialization (compact, fast)
- HTTP/2 (multiplexing, header compression)
- Same data: ~10 bytes

Benchmark (typical):
REST: 5000 req/s, 50ms latency
gRPC: 50000 req/s, 5ms latency
```

**2. Streaming:**
```protobuf
service OrderService {
  // Server streaming: Real-time updates
  rpc WatchOrderStatus (OrderId) returns (stream OrderStatus);
  
  // Client streaming: Upload chunks
  rpc UploadFile (stream Chunk) returns (UploadResult);
  
  // Bidirectional: Chat-like
  rpc Chat (stream Message) returns (stream Message);
}
```

**3. Strong Typing:**
```protobuf
// Contract defined in .proto, shared by all services
message Order {
  string id = 1;
  string status = 2;
  double total = 3;
  google.protobuf.Timestamp created_at = 4;
}

// Code generation:
// - Python, Go, Java, etc.
// - Type checking at compile time
// - Auto-generated docs
```

**REST Advantages:**

**1. Browser Support:**
```
gRPC requires HTTP/2, specific client libraries.
REST works with fetch(), any HTTP client.

Browser → API: REST (or gRPC-Web with proxy)
Service → Service: Either is fine
```

**2. Debuggability:**
```bash
# REST: Easy to debug
curl http://service/orders/123
{"id": "123", "status": "pending"}

# gRPC: Need special tools
grpcurl -d '{"id": "123"}' service:50051 OrderService/GetOrder
# Or use Postman with gRPC support
```

**3. Caching:**
```
REST: HTTP caching works (CDNs, proxies, browsers)
gRPC: No standard caching, all requests hit origin
```

**Decision Matrix:**
```
┌─────────────────────┬──────────┬──────────┐
│ Consideration       │ REST     │ gRPC     │
├─────────────────────┼──────────┼──────────┤
│ Browser client      │ ✓        │          │
│ Public API          │ ✓        │          │
│ Low latency critical│          │ ✓        │
│ High throughput     │          │ ✓        │
│ Streaming data      │          │ ✓        │
│ Simple debugging    │ ✓        │          │
│ HTTP caching        │ ✓        │          │
│ Contract evolution  │          │ ✓        │
│ Polyglot codegen    │          │ ✓        │
└─────────────────────┴──────────┴──────────┘
```

**Common Wrong Answers:**
- "gRPC is always faster so always use it"
- "REST is legacy, gRPC is modern"
- Not mentioning browser support limitations

**Follow-up Questions:**
- "How do you handle gRPC when you need to expose to browsers?"
- "How does gRPC handle versioning compared to REST?"

**Red Flags:**
- Can't explain when REST is better
- Doesn't mention binary protocol advantage
- Unaware of streaming capabilities

---

### Q4: Explain idempotency. Why does it matter in distributed systems?

**Short Answer:**
Idempotency means running an operation multiple times produces the same result as running it once. It matters because networks fail—requests can be retried without knowing if the original succeeded. Without idempotency, retries cause duplicates (double charges, duplicate orders).

**Deep Answer:**

**The Problem:**
```
Timeline:
1. Client sends: Create order for $100
2. Server processes, creates order #123
3. Response is lost (network issue)
4. Client doesn't know if it worked
5. Client retries: Create order for $100
6. Server creates ANOTHER order #124
7. Customer charged $200, two orders exist
```

**Idempotent vs Non-Idempotent:**
```
Naturally Idempotent:
- GET /orders/123 (reading doesn't change state)
- PUT /orders/123 {full order data} (replace, not add)
- DELETE /orders/123 (already deleted? still deleted)

NOT Idempotent:
- POST /orders (creates new resource each time)
- PATCH /orders/123 {increment: 1} (increments each call)
- POST /payments {charge: $100} (charges each call)
```

**Implementing Idempotency:**

**1. Idempotency Key:**
```python
@app.route('/orders', methods=['POST'])
def create_order():
    idempotency_key = request.headers.get('Idempotency-Key')
    if not idempotency_key:
        return {'error': 'Idempotency-Key required'}, 400
    
    # Check if already processed
    cached_response = redis.get(f'idempotency:{idempotency_key}')
    if cached_response:
        return json.loads(cached_response)  # Return same response
    
    # Process new request
    order = create_order_in_db(request.json)
    response = {'order_id': order.id, 'status': 'created'}
    
    # Cache for future retries
    redis.setex(
        f'idempotency:{idempotency_key}',
        86400,  # 24 hours
        json.dumps(response)
    )
    
    return response
```

**2. Client-Generated ID:**
```python
# Client generates order ID
order_id = str(uuid.uuid4())

# Server uses client ID
@app.route('/orders/<order_id>', methods=['PUT'])
def create_or_update_order(order_id):
    existing = Order.query.get(order_id)
    if existing:
        return {'order_id': order_id, 'status': 'already_exists'}
    
    order = Order(id=order_id, **request.json)
    db.session.add(order)
    db.session.commit()
    return {'order_id': order_id, 'status': 'created'}
```

**3. Database Constraints:**
```sql
-- Unique constraint prevents duplicates
CREATE TABLE payments (
    id SERIAL PRIMARY KEY,
    idempotency_key VARCHAR(255) UNIQUE,
    user_id INT,
    amount DECIMAL,
    created_at TIMESTAMP
);

-- Insert will fail if key exists
INSERT INTO payments (idempotency_key, user_id, amount)
VALUES ('pay-uuid-123', 1, 100.00);
-- Second attempt with same key: constraint violation
```

**Where Idempotency Matters:**
```
Critical:
- Payment processing (double charge is bad)
- Order creation
- Account balance modifications
- Email sending (duplicates annoying)

Less Critical (but still good practice):
- Updating user profile (PUT is idempotent)
- Deleting resources
- Cache operations
```

**Common Wrong Answers:**
- "Just use database transactions"
- Confuses idempotency with atomicity
- Doesn't understand client's role in generating keys

**Follow-up Questions:**
- "How long should you cache idempotency keys?"
- "What if the processing fails midway—should you cache the failure?"

**Red Flags:**
- Doesn't explain why networks cause the problem
- No concrete implementation ideas
- Thinks retries are always safe

---

## Distributed Systems Questions

### Q5: Explain the Saga pattern. When would you NOT use it?

**Short Answer:**
Saga breaks distributed transaction into local transactions with compensating actions for rollback. Use it when you need cross-service consistency without distributed locks. Don't use it when: you need immediate consistency, compensating actions are complex or impossible, or the number of steps makes reasoning difficult.

**Deep Answer:**

**The Problem:**
```
Checkout flow across services:
1. Inventory Service: Reserve items
2. Payment Service: Charge card
3. Order Service: Create order
4. Shipping Service: Schedule delivery

Can't wrap in single transaction (different databases).
What if Payment fails after Inventory succeeded?
```

**Saga Solution:**
```
Forward flow (happy path):
┌────────────────────────────────────────────────────────┐
│ Reserve    →   Charge    →   Create    →   Schedule   │
│ Inventory      Payment       Order         Shipping   │
└────────────────────────────────────────────────────────┘

Compensation (on failure):
┌────────────────────────────────────────────────────────┐
│ Release    ←   Refund    ←   Cancel    ←   (failed)   │
│ Inventory      Payment       Order         Shipping   │
└────────────────────────────────────────────────────────┘
```

**Implementation:**
```python
class CheckoutSaga:
    def execute(self, order_data):
        completed_steps = []
        
        try:
            # Step 1
            reservation = inventory.reserve(order_data.items)
            completed_steps.append(('inventory', reservation.id))
            
            # Step 2
            payment = payments.charge(order_data.user, order_data.total)
            completed_steps.append(('payment', payment.id))
            
            # Step 3
            order = orders.create(order_data)
            completed_steps.append(('order', order.id))
            
            # Step 4
            shipping = shipping.schedule(order.id)
            completed_steps.append(('shipping', shipping.id))
            
            return {'success': True, 'order_id': order.id}
            
        except Exception as e:
            self.compensate(completed_steps)
            raise SagaFailedError(str(e))
    
    def compensate(self, completed_steps):
        # Reverse order
        for step_type, step_id in reversed(completed_steps):
            try:
                if step_type == 'shipping':
                    shipping.cancel(step_id)
                elif step_type == 'order':
                    orders.cancel(step_id)
                elif step_type == 'payment':
                    payments.refund(step_id)
                elif step_type == 'inventory':
                    inventory.release(step_id)
            except Exception as comp_error:
                # Log and continue compensating
                logger.error(f"Compensation failed: {step_type} {step_id}")
```

**When NOT to Use Saga:**

**1. Need Immediate Consistency:**
```
Bank transfer between accounts at same bank:
- User sees inconsistent balance during saga
- Use local transaction instead (same database)

Rule: If data is in same database, use database transaction.
```

**2. Compensation Is Impossible:**
```
Saga step: Send email notification
If later step fails, how do you "unsend" email?

Options:
- Accept it (email already sent)
- Send correction email (poor UX)
- Reorder steps (send email last, after all else succeeds)
```

**3. Too Many Steps:**
```
10-step saga with 10 compensating transactions:
- Hard to reason about
- Testing exponentially complex
- Partial failure states hard to handle

Consider: Simplify workflow, combine services, accept eventual consistency.
```

**4. Compensation Can Fail:**
```
Step 3 fails.
Compensate step 2 (refund payment).
Payment gateway is down!

Now you have:
- Inventory reserved
- Payment charged
- Refund stuck

Need: Retry logic, dead letter queue, manual intervention.
```

**Choreography vs Orchestration:**
```
Choreography: Services react to events
- Decentralized
- Hard to understand overall flow
- Difficult to troubleshoot

Orchestration: Central coordinator
- Clear flow control
- Single point of failure
- Easier to debug

Choose orchestration for complex sagas.
```

**Common Wrong Answers:**
- "Saga is like distributed transaction"
- Doesn't mention compensation
- Doesn't know when to avoid it

**Follow-up Questions:**
- "How do you handle a compensation that fails?"
- "Choreography vs orchestration—which do you prefer?"

**Red Flags:**
- Can't explain compensating transactions
- Thinks saga provides immediate consistency
- No awareness of complexity trade-offs

---

### Q6: Why is "exactly-once delivery" impossible, and how do you achieve it in practice?

**Short Answer:**
Exactly-once is impossible because you can't distinguish "message processed but ack lost" from "message never processed." You achieve effective exactly-once through at-least-once delivery combined with idempotent consumers.

**Deep Answer:**

**Why It's Impossible:**

```
Producer → Queue → Consumer

Scenario:
1. Consumer receives message
2. Consumer processes message successfully
3. Consumer sends ACK to queue
4. Network fails, ACK is lost
5. Queue thinks message wasn't processed
6. Queue redelivers message
7. Consumer processes AGAIN (duplicate)

Alternative:
1. Consumer receives message
2. Consumer sends ACK to queue
3. Network fails before processing
4. Queue thinks message was processed
5. Message is lost
```

**The Two Generals Problem:**
```
You cannot have a protocol where both sender and receiver
KNOW the message was delivered exactly once.

Any acknowledgment can be lost.
ACK of ACK can be lost.
Infinite regress.
```

**Practical "Exactly-Once":**

**1. Idempotent Consumer:**
```python
def process_message(message):
    message_id = message.id
    
    # Check if already processed
    with db.transaction():
        if Processed.query.get(message_id):
            return  # Already handled
        
        # Process
        handle_business_logic(message.body)
        
        # Mark processed
        db.add(Processed(id=message_id))
    
    # Now safe to ACK
    message.acknowledge()
```

**2. Transactional Outbox:**
```python
# Producer side: Don't publish directly to queue
def create_order(order_data):
    with db.transaction():
        order = Order.create(order_data)
        
        # Write to outbox table in same transaction
        OutboxMessage.create(
            topic='order.created',
            payload=json.dumps({'order_id': order.id})
        )
    
    # Separate process reads outbox, publishes to queue
    # If publish fails, retry from outbox
    # Outbox guarantees message is sent if order committed
```

**3. Kafka "Exactly-Once" (What It Really Means):**
```
Kafka provides:
1. Idempotent producer (dedup by sequence number)
2. Transactional writes (atomic multi-partition writes)
3. Consumer offset in transaction

Consumer pattern:
1. Begin transaction
2. Process messages
3. Write results to Kafka (or external store)
4. Commit offsets in same transaction
5. If any fails, rollback all

This is "effectively exactly-once" within Kafka.
External systems still need idempotent handling.
```

**4. Deduplication at Consumer:**
```python
# Using natural keys
def process_order_created(event):
    order_id = event['order_id']
    
    # Check if already exists (natural dedup)
    if Order.query.get(order_id):
        return  # Already processed
    
    # Process...

# Using explicit dedup table
def process_generic_event(event):
    event_id = event['id']
    
    # Atomic check-and-insert
    try:
        ProcessedEvents.insert(event_id)  # Unique constraint
    except DuplicateKeyError:
        return  # Already processed
    
    # Process...
```

**Common Wrong Answers:**
- "Kafka/RabbitMQ provides exactly-once"
- "Just use transactions"
- Doesn't explain the fundamental impossibility

**Follow-up Questions:**
- "How does Kafka's exactly-once semantics work internally?"
- "What's the trade-off between at-most-once and at-least-once?"

**Red Flags:**
- Believes exact-once is achievable with the right tool
- Doesn't understand why acknowledgments are the problem
- No mention of idempotency

---

## Networking Questions

### Q7: What is a service mesh and when is it overkill?

**Short Answer:**
Service mesh is infrastructure layer handling service-to-service communication (mTLS, retries, load balancing, observability) via sidecar proxies. It's overkill when: you have few services (<10), simple communication patterns, can standardize on libraries, or can't afford the operational complexity and latency overhead.

**Deep Answer:**

**What Service Mesh Provides:**
```
Without mesh (each service implements):
┌─────────────────────────────────────────────────┐
│ Service A                                       │
│ ┌─────────────────────────────────────────┐    │
│ │ Business Logic                          │    │
│ ├─────────────────────────────────────────┤    │
│ │ Retry logic                             │    │
│ │ Circuit breaker                         │    │
│ │ TLS configuration                       │    │
│ │ Timeout handling                        │    │
│ │ Metrics collection                      │    │
│ │ Tracing propagation                     │    │
│ └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘

With mesh (sidecar handles):
┌─────────────────────────────────────────────────┐
│ Pod                                             │
│ ┌─────────────────┐  ┌─────────────────────┐  │
│ │ Service A       │  │ Sidecar Proxy       │  │
│ │ (business logic │◀▶│ - mTLS              │  │
│ │  only)          │  │ - Retries           │  │
│ │                 │  │ - Circuit breaker   │  │
│ │                 │  │ - Load balancing    │  │
│ │                 │  │ - Metrics           │  │
│ │                 │  │ - Tracing           │  │
│ └─────────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────┘
```

**Benefits:**
```
1. Consistent cross-cutting concerns
   - Same retry policy everywhere
   - mTLS without app changes
   - Unified observability

2. Traffic management
   - Canary deployments
   - A/B testing
   - Circuit breaking

3. Security
   - Automatic mTLS
   - Authorization policies
   - Audit logging

4. Observability
   - Distributed tracing (automatic)
   - Metrics (automatic)
   - Service topology visualization
```

**Costs:**
```
1. Latency
   - Extra network hop (through sidecar)
   - ~1-5ms added per call
   
2. Resources
   - Sidecar per pod (~50-100MB RAM each)
   - Control plane components
   
3. Complexity
   - New abstraction to learn
   - Debugging through proxies
   - Configuration management
   
4. Operational overhead
   - Control plane maintenance
   - Certificate management
   - Version upgrades
```

**When It's Overkill:**

**1. Few Services:**
```
5 services with simple call patterns:
- Library-based approach is simpler
- Standardize on one HTTP client with built-in retries
- Overhead of mesh not worth it
```

**2. Homogeneous Tech Stack:**
```
All services in Go:
- Use shared library for resilience patterns
- Consistent implementation without sidecar overhead
- Easier debugging (no proxy in the way)
```

**3. Simple Communication:**
```
Request/response only, no complex routing:
- Kubernetes Services + Ingress sufficient
- Don't need traffic splitting, mirroring
```

**4. Resource Constrained:**
```
Edge computing, IoT, tight budgets:
- Sidecar memory overhead significant
- Control plane resources not available
```

**When It's Worth It:**

```
- 50+ services across multiple teams
- Need mTLS everywhere (compliance)
- Complex traffic management (canary, mirroring)
- Multiple languages (can't standardize on libraries)
- Existing observability gaps
```

**Common Wrong Answers:**
- "Service mesh is always better for microservices"
- "It's just for mTLS"
- Doesn't mention latency/resource overhead

**Follow-up Questions:**
- "How would you implement similar functionality without a service mesh?"
- "What's the difference between Istio, Linkerd, and Consul Connect?"

**Red Flags:**
- Can't explain the trade-offs
- Thinks mesh is required for microservices
- Unaware of simpler alternatives

---

### Q8: Explain how timeout propagation prevents resource waste.

**Short Answer:**
Without propagation, each service uses its own timeout. User gives up at 5s, but services keep working for 30s total. With propagation, the deadline is passed through the chain—if time is up, services abort early rather than doing work nobody will use.

**Deep Answer:**

**The Problem:**
```
User request: 5 second timeout

API Gateway ──timeout:30s──▶ Service A ──timeout:30s──▶ Service B
                                                           │
                                                      Database
                                                      timeout:30s

Timeline:
T=0:   User sends request
T=5:   User timeout, gives up
T=5-30: Services STILL WORKING
       - API Gateway waiting for Service A
       - Service A waiting for Service B
       - Service B waiting for database
       - Holding connections, CPU, memory
T=30:  Everything finally times out
       - Resources wasted for 25 seconds
       - Response goes nowhere (user gone)
```

**With Timeout Propagation:**
```
User request: 5 second deadline

API Gateway receives deadline: T+5s
  └── Service A receives deadline: T+5s (4.5s remaining)
        └── Service B receives deadline: T+5s (4s remaining)
              └── Database query with 3.5s timeout

Timeline:
T=0:   User sends request
T=3.5: Database still working, checks deadline
T=4:   Service B checks deadline, 1s remaining
T=5:   Deadline reached
       - All services abort immediately
       - No wasted work
       - Resources freed
```

**Implementation:**

**HTTP Headers:**
```python
# At edge
from datetime import datetime, timedelta

@app.route('/checkout')
def checkout():
    deadline = datetime.now() + timedelta(seconds=5)
    headers = {'X-Request-Deadline': deadline.isoformat()}
    
    response = requests.post(
        'http://order-service/orders',
        headers=headers,
        timeout=5
    )
    return response.json()

# In downstream service
@app.route('/orders', methods=['POST'])
def create_order():
    deadline_str = request.headers.get('X-Request-Deadline')
    if deadline_str:
        deadline = datetime.fromisoformat(deadline_str)
        remaining = (deadline - datetime.now()).total_seconds()
        
        if remaining <= 0:
            return {'error': 'Deadline exceeded'}, 504
        
        # Use remaining time for downstream calls
        response = requests.post(
            'http://inventory-service/reserve',
            headers={'X-Request-Deadline': deadline_str},
            timeout=remaining - 0.5  # Leave buffer
        )
```

**gRPC (Built-in):**
```python
# Client sets deadline
deadline = time.time() + 5  # 5 seconds from now
stub.CreateOrder(request, timeout=5)

# Server checks remaining
def CreateOrder(self, request, context):
    remaining = context.time_remaining()
    
    if remaining <= 0:
        context.abort(
            grpc.StatusCode.DEADLINE_EXCEEDED,
            "Deadline exceeded"
        )
    
    # Propagate to downstream
    inventory_stub.Reserve(
        reserve_request,
        timeout=remaining - 0.1  # Buffer for processing
    )
```

**Why Services Check Deadline:**
```python
def process_order(order, deadline):
    # Early check
    if time.time() >= deadline:
        raise DeadlineExceededError()
    
    # Before each major operation
    items = order.items
    for item in items:
        if time.time() >= deadline:
            raise DeadlineExceededError()
        
        reserve_item(item)
    
    # Before database write
    if time.time() >= deadline:
        raise DeadlineExceededError()
    
    db.commit()
```

**Resource Impact:**
```
Without propagation (1000 req/s, 10% timeout):
- 100 req/s wasting resources for ~25s each
- At any moment: ~2500 requests doing useless work
- Database connections held
- CPU cycles wasted
- Memory consumed

With propagation:
- Timeouts abort within 1-2 seconds
- Resources freed immediately
- System can serve new requests
```

**Common Wrong Answers:**
- "Just set short timeouts everywhere"
- Doesn't explain the wasted work problem
- Confuses timeout with deadline

**Follow-up Questions:**
- "How do you handle clock skew between services?"
- "What if a service doesn't respect the deadline?"

**Red Flags:**
- Can't explain why propagation matters
- Thinks timeout = deadline
- No awareness of resource implications

---

## Rapid-Fire Questions

**Q: What's the difference between Deployment and StatefulSet?**
A: Deployment for stateless apps (pods are interchangeable). StatefulSet for stateful apps (stable network identity, ordered deployment, persistent storage per pod).

**Q: What happens when a pod exceeds its memory limit?**
A: OOMKilled by the kernel. Pod restarts (if restartPolicy allows). Repeated OOMs lead to CrashLoopBackOff.

**Q: What is a sidecar container?**
A: Container that runs alongside main container in same pod. Shares network/storage. Used for logging, proxies, service mesh.

**Q: What's the difference between liveness and readiness probes?**
A: Liveness: Is it alive? Fail = restart container. Readiness: Can it serve traffic? Fail = remove from service endpoints.

**Q: What is consistent hashing?**
A: Hash technique where adding/removing nodes only moves 1/n keys instead of reshuffling everything. Used for distributed caching, database sharding.

**Q: What is a circuit breaker?**
A: Pattern that stops calling a failing service, allowing recovery. States: closed (normal), open (failing fast), half-open (testing).

**Q: What is eventual consistency?**
A: Given no new updates, all reads will eventually return the last written value. Replicas may temporarily disagree.

**Q: Why would you use async messaging instead of HTTP?**
A: Decoupling (producer doesn't wait), resilience (survives consumer downtime), load leveling (absorbs spikes).

---

## How to Use This Document

1. **Understand the why:** Each pattern exists because of specific distributed systems challenges.

2. **Practice explaining trade-offs:** "It depends" is okay, but you must explain what it depends on.

3. **Draw diagrams:** Most distributed systems concepts are clearer with visual representation.

4. **Have examples ready:** "At my previous company, we faced this when..." makes answers concrete.

5. **Admit knowledge boundaries:** "I haven't implemented this directly, but my understanding is..." is better than guessing.
