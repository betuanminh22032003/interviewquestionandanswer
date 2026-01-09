# Service Communication

## The Fundamental Challenge

In a monolith, function calls are free and reliable. In microservices, every call crosses a network boundary with failure modes:

```
Monolith:
result = orderService.create(order)  # Microseconds, always completes

Microservices:
result = await httpClient.post(ORDER_SERVICE_URL, order)
# Could take:
# - 1ms (success)
# - 5000ms (timeout)
# - Immediate failure (service down)
# - Success on server, failure on response
# - Success, but you already timed out and retried (duplicate)
```

Every inter-service call needs explicit handling for these scenarios.

---

## REST vs gRPC vs Async Messaging

### REST (HTTP/JSON)

**Characteristics:**
```
- Human-readable payloads
- Universal client support
- Stateless request/response
- Browser-friendly
- Larger payloads (JSON overhead)
- No built-in schema enforcement
```

**When to Use:**
```
- Public APIs
- Browser clients
- Simple CRUD operations
- Teams with varying tech stacks
- When debuggability matters more than efficiency
```

**Example:**
```python
# Server
@app.route('/orders/<order_id>', methods=['GET'])
def get_order(order_id):
    order = Order.query.get_or_404(order_id)
    return jsonify({
        'id': order.id,
        'status': order.status,
        'total': str(order.total),
        'created_at': order.created_at.isoformat()
    })

# Client
response = requests.get(f'{ORDER_SERVICE}/orders/{order_id}')
if response.status_code == 200:
    order = response.json()
```

### gRPC

**Characteristics:**
```
- Binary protocol (Protocol Buffers)
- Strongly typed schemas
- HTTP/2 (multiplexing, streaming)
- Code generation for multiple languages
- Smaller payloads, faster serialization
- Bi-directional streaming support
```

**When to Use:**
```
- Internal service-to-service communication
- High-throughput, low-latency requirements
- When type safety is critical
- Streaming data (real-time updates)
- Polyglot environments (shared .proto files)
```

**Example:**
```protobuf
// order.proto
syntax = "proto3";

service OrderService {
  rpc GetOrder (GetOrderRequest) returns (Order);
  rpc StreamOrderUpdates (GetOrderRequest) returns (stream OrderUpdate);
}

message GetOrderRequest {
  string order_id = 1;
}

message Order {
  string id = 1;
  string status = 2;
  double total = 3;
  google.protobuf.Timestamp created_at = 4;
}
```

```python
# Server
class OrderServicer(order_pb2_grpc.OrderServiceServicer):
    def GetOrder(self, request, context):
        order = get_order_from_db(request.order_id)
        return order_pb2.Order(
            id=order.id,
            status=order.status,
            total=order.total
        )

# Client
channel = grpc.insecure_channel('order-service:50051')
stub = order_pb2_grpc.OrderServiceStub(channel)
order = stub.GetOrder(order_pb2.GetOrderRequest(order_id='123'))
```

### Async Messaging (Queues/Events)

**Characteristics:**
```
- Decoupled producers and consumers
- Durability (messages persist)
- Built-in retry and dead-letter handling
- No immediate response
- Eventually consistent
- Better resilience to consumer failures
```

**When to Use:**
```
- Fire-and-forget operations
- Cross-service data propagation
- Workload leveling (handle bursts)
- When consumer availability shouldn't affect producer
- Long-running operations
- Event-driven architectures
```

**Example:**
```python
# Producer
def create_order(order_data):
    order = Order.create(order_data)
    db.session.commit()
    
    # Publish event, don't wait for consumers
    publish_event('order.created', {
        'order_id': order.id,
        'user_id': order.user_id,
        'total': str(order.total)
    })
    
    return order

# Consumer (Email Service)
@consumer('order.created')
def send_order_confirmation(event):
    order_id = event['order_id']
    user_id = event['user_id']
    # Send email...
    # If this fails, message will be redelivered
```

### Comparison Table

```
┌──────────────────┬─────────────┬─────────────┬────────────────┐
│                  │ REST        │ gRPC        │ Async Messaging│
├──────────────────┼─────────────┼─────────────┼────────────────┤
│ Latency          │ Medium      │ Low         │ Variable       │
│ Coupling         │ Medium      │ Medium      │ Low            │
│ Schema           │ Optional    │ Required    │ Optional       │
│ Browser Support  │ Yes         │ Limited     │ No             │
│ Streaming        │ Partial     │ Yes         │ Yes            │
│ Debugging        │ Easy        │ Harder      │ Harder         │
│ Resilience       │ Low         │ Low         │ High           │
└──────────────────┴─────────────┴─────────────┴────────────────┘
```

---

## Service Discovery

### The Problem

```
Container IP addresses are ephemeral.
Pod restarts get new IPs.
Scaling changes the number of instances.

How does Service A find Service B?

Bad: Hardcode IP addresses
Bad: Manually update config on every change
Good: Service discovery
```

### DNS-Based Discovery (Kubernetes)

```yaml
# Kubernetes Service creates DNS entry
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: production
spec:
  selector:
    app: order-service
  ports:
  - port: 80
    targetPort: 8080

# Other services can call:
# http://order-service                  (same namespace)
# http://order-service.production       (explicit namespace)
# http://order-service.production.svc.cluster.local  (FQDN)
```

### Client-Side Discovery

```
Client queries service registry directly.
Client chooses which instance to call.

┌────────────┐
│   Client   │───query───▶ ┌──────────────┐
└─────┬──────┘             │  Registry    │
      │                    │ (Consul/etcd)│
      │                    └──────────────┘
      │ direct call
      ▼
┌───────────┐  ┌───────────┐  ┌───────────┐
│ Instance1 │  │ Instance2 │  │ Instance3 │
└───────────┘  └───────────┘  └───────────┘

Pros: No single point of failure for routing
Cons: Client needs discovery logic
```

### Server-Side Discovery

```
Client calls a single endpoint.
Load balancer/gateway routes to instances.

┌────────────┐
│   Client   │───────▶ ┌────────────┐
└────────────┘         │    Load    │
                       │  Balancer  │
                       └──────┬─────┘
                              │ routes to
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        ┌───────────┐  ┌───────────┐  ┌───────────┐
        │ Instance1 │  │ Instance2 │  │ Instance3 │
        └───────────┘  └───────────┘  └───────────┘

Pros: Simple client, centralized routing logic
Cons: Load balancer is a potential bottleneck/SPOF
```

---

## API Gateway vs BFF Pattern

### API Gateway

Single entry point for all clients:

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│   Web   │  │ Mobile  │  │ Partner │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  ▼
           ┌──────────────┐
           │  API Gateway │
           │ - Auth       │
           │ - Rate limit │
           │ - Routing    │
           └──────┬───────┘
                  │
     ┌────────────┼────────────┐
     ▼            ▼            ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│ User    │ │ Order   │ │ Product │
│ Service │ │ Service │ │ Service │
└─────────┘ └─────────┘ └─────────┘
```

**Gateway Responsibilities:**
```
- Authentication/Authorization
- Rate limiting
- Request routing
- Protocol translation
- Response aggregation (sometimes)
- SSL termination
- Logging/monitoring
```

**Problems with Fat Gateways:**
```
If gateway does too much:
- Becomes bottleneck
- Single point of failure
- Deployment bottleneck (all changes go through gateway)
- Business logic in infrastructure layer
```

### Backend for Frontend (BFF)

Separate backend for each client type:

```
┌─────────┐      ┌─────────┐      ┌─────────┐
│   Web   │      │ Mobile  │      │ Partner │
└────┬────┘      └────┬────┘      └────┬────┘
     │                │                │
     ▼                ▼                ▼
┌─────────┐      ┌─────────┐      ┌─────────┐
│ Web BFF │      │Mobile BFF│     │Partner API│
└────┬────┘      └────┬────┘      └────┬────┘
     │                │                │
     └────────────────┼────────────────┘
                      │
     ┌────────────────┼────────────────┐
     ▼                ▼                ▼
┌─────────┐     ┌─────────┐     ┌─────────┐
│ User    │     │ Order   │     │ Product │
│ Service │     │ Service │     │ Service │
└─────────┘     └─────────┘     └─────────┘
```

**When to Use BFF:**
```
Different clients have different needs:
- Mobile needs minimal data, aggregated responses
- Web can make multiple calls, needs rich data
- Partner API needs stable, versioned contracts

BFF can:
- Aggregate data from multiple services
- Transform data for client needs
- Handle client-specific caching
- Own client-specific business logic
```

### Decision Framework

```
Use API Gateway when:
- Cross-cutting concerns (auth, rate limiting)
- Simple routing
- Homogeneous clients

Add BFF when:
- Clients have different data needs
- Need to optimize for specific platforms
- Want to isolate client changes from backend
```

---

## Timeouts and Deadline Propagation

### The Timeout Cascade Problem

```
Without timeout propagation:

User ──timeout: 30s──▶ API Gateway ──timeout: 30s──▶ Service A
                                                        │
                                                  timeout: 30s
                                                        │
                                                        ▼
                                                   Service B
                                                        │
                                                  timeout: 30s
                                                        │
                                                        ▼
                                                   Database

User timeout: 30s
But request path could take up to: 30 + 30 + 30 = 90s
User gave up at 30s, but services keep working!
```

### Deadline Propagation

```
User request arrives with deadline: now + 5s

API Gateway:
  remaining = deadline - now = 5s
  call Service A with timeout: 4.5s (leave margin)

Service A:
  remaining = deadline - now = 4.2s
  call Service B with timeout: 3.5s

Service B:
  remaining = deadline - now = 3.0s
  if remaining <= 0:
      return error immediately (no point proceeding)
  call database with timeout: 2.5s
```

**Implementation:**
```python
import time

class DeadlineContext:
    def __init__(self, timeout_seconds):
        self.deadline = time.time() + timeout_seconds
    
    def remaining(self):
        return max(0, self.deadline - time.time())
    
    def expired(self):
        return self.remaining() <= 0

# Pass through request chain
def handle_request(request, deadline_ctx):
    if deadline_ctx.expired():
        raise TimeoutError("Request deadline exceeded")
    
    # Call downstream with remaining time
    downstream_timeout = deadline_ctx.remaining() - 0.1  # Leave margin
    response = call_downstream(request, timeout=downstream_timeout)
    return response
```

### Timeout Guidelines

```
Rule of thumb:
- Timeouts should be shorter at each hop
- Leave margin for processing and response
- Hard deadline at edge (user-facing)
- Abort early if deadline exceeded

Example configuration:
Edge (API Gateway): 30s
Service A: 25s
Service B: 20s
Database: 15s

If database is slow, Service B times out at 15s.
Service A receives error and can respond to Gateway.
User gets response within 30s (error, but at least a response).
```

---

## Idempotency

### The Problem

```
Client sends request
Server processes request successfully
Response is lost (network issue)
Client retries (thinks it failed)
Server processes again (duplicate!)

Example:
- Payment charged twice
- Order created twice
- Email sent twice
```

### Idempotency Keys

```
Client generates unique key per logical operation.
Server checks if key was seen before.

Request 1:
POST /orders
Idempotency-Key: uuid-123
{order data}

Server: Key uuid-123 not seen, process order, store result

Request 2 (retry):
POST /orders
Idempotency-Key: uuid-123
{order data}

Server: Key uuid-123 seen, return stored result (no reprocessing)
```

**Implementation:**
```python
import hashlib
import json
from redis import Redis

redis = Redis()

def idempotent_create_order(idempotency_key, order_data):
    cache_key = f"idempotency:{idempotency_key}"
    
    # Check if already processed
    cached_result = redis.get(cache_key)
    if cached_result:
        return json.loads(cached_result)
    
    # Process order
    order = create_order(order_data)
    result = {'order_id': order.id, 'status': 'created'}
    
    # Store result with expiration
    redis.setex(
        cache_key,
        3600 * 24,  # 24 hour TTL
        json.dumps(result)
    )
    
    return result

# Client generates key
idempotency_key = f"{user_id}:{cart_id}:{timestamp}"
```

### Natural Idempotency

```
Some operations are naturally idempotent:
- GET, HEAD, OPTIONS (read-only)
- PUT (full replacement)
- DELETE (delete same resource twice = still deleted)

Some are NOT:
- POST (create resource)
- PATCH (increment counter)

For non-idempotent operations, use idempotency keys.
```

---

## Retry Patterns

### Exponential Backoff with Jitter

```python
import time
import random

def retry_with_backoff(func, max_retries=3, base_delay=1):
    for attempt in range(max_retries + 1):
        try:
            return func()
        except RetryableError as e:
            if attempt == max_retries:
                raise
            
            # Exponential backoff
            delay = base_delay * (2 ** attempt)
            
            # Add jitter (prevents thundering herd)
            delay *= (0.5 + random.random())
            
            print(f"Retry {attempt + 1} in {delay:.2f}s")
            time.sleep(delay)

# Without jitter: All retries happen at same time
# With jitter: Retries spread out, reducing load spikes
```

### Which Errors to Retry

```
Retry:
- 429 Too Many Requests (with backoff)
- 503 Service Unavailable
- 504 Gateway Timeout
- Connection timeout
- Connection refused (temporary)

Don't Retry:
- 400 Bad Request (won't succeed with same request)
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 409 Conflict
- 422 Unprocessable Entity

Maybe Retry (with idempotency key):
- 500 Internal Server Error
- Network errors (uncertain if request processed)
```

### Retry Budget

```python
class RetryBudget:
    def __init__(self, window_seconds=60, budget_percentage=0.2):
        self.window = window_seconds
        self.budget = budget_percentage
        self.requests = []
        self.retries = []
    
    def record_request(self):
        now = time.time()
        self.requests.append(now)
        self._cleanup()
    
    def can_retry(self):
        self._cleanup()
        total_requests = len(self.requests)
        total_retries = len(self.retries)
        
        if total_requests == 0:
            return True
        
        retry_rate = total_retries / total_requests
        return retry_rate < self.budget
    
    def record_retry(self):
        now = time.time()
        self.retries.append(now)
    
    def _cleanup(self):
        cutoff = time.time() - self.window
        self.requests = [t for t in self.requests if t > cutoff]
        self.retries = [t for t in self.retries if t > cutoff]

# Usage: Prevent retry storms when system is struggling
budget = RetryBudget()

def make_request():
    budget.record_request()
    try:
        return call_service()
    except RetryableError:
        if budget.can_retry():
            budget.record_retry()
            return retry_with_backoff(call_service)
        else:
            raise ServiceUnavailableError("Retry budget exhausted")
```

---

## Circuit Breaker with Service Communication

### Integration Example

```python
import circuitbreaker
from circuitbreaker import circuit

class OrderServiceClient:
    def __init__(self, base_url):
        self.base_url = base_url
        self.session = requests.Session()
    
    @circuit(failure_threshold=5, recovery_timeout=30)
    def get_order(self, order_id):
        response = self.session.get(
            f"{self.base_url}/orders/{order_id}",
            timeout=5
        )
        response.raise_for_status()
        return response.json()
    
    def get_order_with_fallback(self, order_id):
        try:
            return self.get_order(order_id)
        except circuitbreaker.CircuitBreakerError:
            # Circuit is open, return cached/default data
            return self.get_cached_order(order_id)
        except requests.Timeout:
            # Timeout, will contribute to circuit breaker count
            raise ServiceTimeoutError(f"Order service timeout")
    
    def get_cached_order(self, order_id):
        cached = cache.get(f"order:{order_id}")
        if cached:
            return {**cached, '_cached': True}
        return None
```

### Health Check Integration

```python
class ServiceHealth:
    def __init__(self):
        self.circuit_breakers = {}
    
    def register_breaker(self, name, breaker):
        self.circuit_breakers[name] = breaker
    
    def health_check(self):
        results = {}
        for name, breaker in self.circuit_breakers.items():
            results[name] = {
                'state': breaker.current_state,
                'failure_count': breaker.failure_count,
            }
        
        all_healthy = all(
            r['state'] != 'open' 
            for r in results.values()
        )
        
        return {
            'status': 'healthy' if all_healthy else 'degraded',
            'dependencies': results
        }

# Expose in /ready endpoint
@app.route('/ready')
def readiness():
    health = service_health.health_check()
    status_code = 200 if health['status'] == 'healthy' else 503
    return jsonify(health), status_code
```

---

## Message Queue Patterns

### At-Least-Once Delivery

```
Message is delivered at least once.
May be delivered multiple times.
Consumer must handle duplicates.

┌──────────────┐
│   Producer   │
└──────┬───────┘
       │ publish
       ▼
┌──────────────┐
│    Queue     │──persist──▶ [Message stored]
└──────┬───────┘
       │ deliver
       ▼
┌──────────────┐
│   Consumer   │
└──────┬───────┘
       │ acknowledge
       ▼
┌──────────────┐
│    Queue     │──delete──▶ [Message removed]
└──────────────┘

If consumer crashes before acknowledge:
- Message redelivered to another consumer
- Same message processed twice
```

**Consumer Implementation:**
```python
def process_message(message):
    # Check if already processed (idempotency)
    if is_processed(message.id):
        message.acknowledge()
        return
    
    # Process
    result = do_work(message.body)
    
    # Mark as processed
    mark_processed(message.id)
    
    # Acknowledge
    message.acknowledge()
```

### Dead Letter Queues

```
Messages that can't be processed go to DLQ.
Prevents one bad message from blocking the queue.

Main Queue ──▶ Consumer
    │              │
    │         fail (retry limit)
    │              │
    ▼              ▼
   retry ────▶ Dead Letter Queue

DLQ allows:
- Manual inspection
- Reprocessing after fix
- Monitoring/alerting
```

**Configuration Example (RabbitMQ):**
```python
# Declare dead letter exchange
channel.exchange_declare('dlx', 'direct')
channel.queue_declare('dead-letter-queue')
channel.queue_bind('dead-letter-queue', 'dlx', 'orders')

# Main queue with DLQ settings
channel.queue_declare(
    'orders-queue',
    arguments={
        'x-dead-letter-exchange': 'dlx',
        'x-dead-letter-routing-key': 'orders',
        'x-message-ttl': 60000,  # Retry after 60s
        'x-max-length': 10000,   # Queue length limit
    }
)
```

### Ordering Guarantees

```
FIFO (First In, First Out):
- Messages processed in order
- Requires single partition/consumer
- Lower throughput

Partition-Based Ordering:
- Order maintained within partition
- Different partitions processed in parallel
- Use partition key for related messages

Example (Kafka):
- User ID as partition key
- All messages for user123 go to same partition
- Processed in order by single consumer
- Different users can be processed in parallel
```

---

## Summary

**Choose Communication Style:**
- REST: Public APIs, browser clients, simple CRUD
- gRPC: Internal services, high throughput, streaming
- Async: Decoupled operations, resilience, eventual consistency

**Handle Failures:**
- Timeouts at every call
- Deadline propagation through the chain
- Idempotency keys for retries
- Circuit breakers for failing dependencies

**Service Discovery:**
- Use Kubernetes Services for simple discovery
- Consider service mesh for advanced routing

**Gateway Patterns:**
- API Gateway for cross-cutting concerns
- BFF for client-specific aggregation
- Keep gateways thin, avoid business logic
