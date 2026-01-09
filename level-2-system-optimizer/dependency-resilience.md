# Dependency Resilience

## The Problem This Solves

Your application depends on databases, caches, APIs, and other services. These dependencies fail. Networks partition. Services become slow. Without resilience patterns, one failing dependency can bring down your entire system.

## Why Beginners Misunderstand This

Beginners add retry logic everywhere thinking it helps. In reality, naive retries during outages can:
- Amplify load on struggling services
- Exhaust connection pools
- Turn partial failures into complete failures
- Create retry storms that make recovery impossible

Resilience requires understanding failure modes and choosing appropriate strategies.

---

## The Retry Trap

### Why Retries Can Make Things Worse

```
Scenario: Database becomes slow (1000ms per query instead of 10ms)

Without retries:
- 100 requests/second
- Each takes 1000ms
- 100 concurrent connections
- Service is slow but functional

With naive retries (3 attempts):
- 100 requests/second × 3 retries = 300 queries/second
- Database load triples
- Database becomes slower
- More requests retry
- Cascading failure
```

```
┌─────────────────────────────────────────────────────────────────┐
│                    THE RETRY STORM                               │
│                                                                  │
│  Normal:     [App] ──100 req/s──▶ [DB] ✓                       │
│                                                                  │
│  DB slow:    [App] ──100 req/s──▶ [DB] (1s response)           │
│                                                                  │
│  Retries:    [App] ──300 req/s──▶ [DB] (even slower!)          │
│                     ──────────────▶                              │
│                     ──────────────▶                              │
│                                                                  │
│  Result: DB collapses under 3x load                             │
└─────────────────────────────────────────────────────────────────┘
```

### When to Retry

**Retry IS appropriate:**
- Transient network errors (connection reset, timeout)
- 503 Service Unavailable (server saying "try again later")
- Database connection failures (connection pool exhausted)
- Rate limit responses (with backoff)

**Retry is NOT appropriate:**
- 400 Bad Request (your fault, won't change)
- 401/403 (auth problem, retry won't help)
- 404 Not Found (resource doesn't exist)
- 500 with error body (likely a bug)
- Slow responses (service is already struggling)

### Proper Retry Implementation

```python
import random
import time

def retry_with_exponential_backoff(
    func,
    max_retries=3,
    base_delay=1.0,
    max_delay=30.0,
    exponential_base=2,
    jitter=True,
    retryable_exceptions=(ConnectionError, TimeoutError)
):
    """
    Retry with exponential backoff and jitter.
    
    Delay sequence (base=1, exponential=2):
    Attempt 1: immediate
    Attempt 2: ~1 second
    Attempt 3: ~2 seconds
    Attempt 4: ~4 seconds
    """
    last_exception = None
    
    for attempt in range(max_retries + 1):
        try:
            return func()
        except retryable_exceptions as e:
            last_exception = e
            
            if attempt == max_retries:
                raise
            
            # Calculate delay with exponential backoff
            delay = min(base_delay * (exponential_base ** attempt), max_delay)
            
            # Add jitter to prevent thundering herd
            if jitter:
                delay = delay * (0.5 + random.random())
            
            time.sleep(delay)
    
    raise last_exception
```

### Jitter: Why Randomness Matters

```
Without jitter:
Time 0: 1000 requests fail
Time 1: 1000 requests retry simultaneously
Time 2: 1000 requests retry simultaneously
Result: Synchronized waves hammer the server

With jitter:
Time 0: 1000 requests fail
Time 0.5-1.5: Requests retry gradually spread out
Time 1.0-3.0: Requests retry spread out
Result: Load distributed over time, server can recover
```

---

## Circuit Breaker Pattern

### The Concept

A circuit breaker prevents repeated calls to a failing service, giving it time to recover.

```
┌─────────────────────────────────────────────────────────────────┐
│                    CIRCUIT BREAKER STATES                        │
│                                                                  │
│  ┌──────────┐    Failures exceed    ┌──────────┐                │
│  │  CLOSED  │───────threshold──────▶│   OPEN   │                │
│  │ (normal) │                       │ (failing)│                │
│  └──────────┘                       └──────────┘                │
│       ▲                                   │                      │
│       │                            Timeout expires               │
│       │                                   │                      │
│       │         ┌──────────┐              │                      │
│       │         │HALF-OPEN │◀─────────────┘                      │
│       └─────────│ (testing)│                                     │
│    Success      └──────────┘                                     │
│                       │                                          │
│                  Failure → back to OPEN                          │
└─────────────────────────────────────────────────────────────────┘
```

**CLOSED:** Normal operation, requests flow through
**OPEN:** Requests fail immediately without calling downstream
**HALF-OPEN:** Allow limited requests to test if service recovered

### Implementation

```python
import time
from enum import Enum
from threading import Lock

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(
        self,
        failure_threshold=5,
        recovery_timeout=30,
        half_open_requests=3
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.half_open_requests = half_open_requests
        
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = None
        self.half_open_successes = 0
        self.lock = Lock()
    
    def call(self, func, *args, **kwargs):
        with self.lock:
            if self.state == CircuitState.OPEN:
                if self._should_attempt_reset():
                    self.state = CircuitState.HALF_OPEN
                    self.half_open_successes = 0
                else:
                    raise CircuitOpenError("Circuit is open")
        
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _should_attempt_reset(self):
        return (
            self.last_failure_time and
            time.time() - self.last_failure_time >= self.recovery_timeout
        )
    
    def _on_success(self):
        with self.lock:
            if self.state == CircuitState.HALF_OPEN:
                self.half_open_successes += 1
                if self.half_open_successes >= self.half_open_requests:
                    self.state = CircuitState.CLOSED
                    self.failure_count = 0
            elif self.state == CircuitState.CLOSED:
                self.failure_count = 0
    
    def _on_failure(self):
        with self.lock:
            self.last_failure_time = time.time()
            
            if self.state == CircuitState.HALF_OPEN:
                self.state = CircuitState.OPEN
            elif self.state == CircuitState.CLOSED:
                self.failure_count += 1
                if self.failure_count >= self.failure_threshold:
                    self.state = CircuitState.OPEN

# Usage
payment_circuit = CircuitBreaker(failure_threshold=5, recovery_timeout=60)

def process_payment(order):
    try:
        return payment_circuit.call(payment_gateway.charge, order)
    except CircuitOpenError:
        # Fallback: queue for later processing
        return queue_payment_for_retry(order)
```

### Circuit Breaker vs Retry

| Pattern | Use When | Protects |
|---------|----------|----------|
| Retry | Transient failures, network glitches | Individual request |
| Circuit Breaker | Sustained failures, service down | Downstream service |

**Use them together:**
```python
def call_service():
    return circuit_breaker.call(
        lambda: retry_with_backoff(actual_service_call)
    )
```

---

## Timeout Strategy

### Why Timeouts Matter

Without timeouts:
1. Request to slow service hangs
2. Thread/connection held indefinitely
3. Connection pool exhausted
4. All requests start failing
5. Cascading failure

### Timeout Types

```
┌─────────────────────────────────────────────────────────────────┐
│                      TIMEOUT LAYERS                              │
│                                                                  │
│  Connection Timeout: Time to establish TCP connection           │
│  └── Should be short (1-5 seconds)                              │
│                                                                  │
│  Read/Response Timeout: Time to receive response                │
│  └── Depends on operation (5-60 seconds)                        │
│                                                                  │
│  Total Request Timeout: End-to-end including retries            │
│  └── User experience bound (10-120 seconds)                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

```python
import requests

# Connection timeout: 3 seconds
# Read timeout: 10 seconds
response = requests.get(url, timeout=(3, 10))

# Combined timeout
response = requests.get(url, timeout=10)  # Both connect + read
```

### Timeout Budget

```python
class TimeoutBudget:
    """Track remaining time for multi-step operations."""
    
    def __init__(self, total_timeout):
        self.deadline = time.time() + total_timeout
    
    @property
    def remaining(self):
        return max(0, self.deadline - time.time())
    
    @property
    def expired(self):
        return self.remaining <= 0

def process_order(order, timeout=30):
    budget = TimeoutBudget(timeout)
    
    # Step 1: Validate inventory (budget some time)
    inventory = call_service(
        inventory_service.check,
        timeout=min(5, budget.remaining)
    )
    
    if budget.expired:
        raise TimeoutError("Order processing timeout")
    
    # Step 2: Process payment (budget remaining time)
    payment = call_service(
        payment_service.charge,
        timeout=min(10, budget.remaining)
    )
    
    if budget.expired:
        raise TimeoutError("Order processing timeout")
    
    # Step 3: Create order
    order = call_service(
        order_service.create,
        timeout=budget.remaining
    )
    
    return order
```

---

## Bulkhead Pattern

### The Concept

Isolate failures by partitioning resources. Like bulkheads in a ship—if one compartment floods, others stay dry.

```
Without bulkhead:
┌─────────────────────────────────────────────────────────────────┐
│                    SHARED CONNECTION POOL                        │
│                         (100 connections)                        │
│                                                                  │
│   Service A (slow) uses 95 connections                          │
│   Service B uses 5 connections                                   │
│   Service C: No connections available! FAILS                    │
└─────────────────────────────────────────────────────────────────┘

With bulkhead:
┌─────────────────────────────────────────────────────────────────┐
│   Service A Pool    │   Service B Pool    │   Service C Pool    │
│   (40 connections)  │   (30 connections)  │   (30 connections)  │
│                     │                     │                     │
│   A slow → A fails  │   B normal          │   C normal          │
│   Other services unaffected                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation

```python
from concurrent.futures import ThreadPoolExecutor, TimeoutError
from threading import Semaphore

class Bulkhead:
    """Limit concurrent calls to a resource."""
    
    def __init__(self, name, max_concurrent, max_wait_time=5):
        self.name = name
        self.semaphore = Semaphore(max_concurrent)
        self.max_wait_time = max_wait_time
    
    def call(self, func, *args, **kwargs):
        acquired = self.semaphore.acquire(timeout=self.max_wait_time)
        
        if not acquired:
            raise BulkheadFullError(
                f"Bulkhead {self.name} full, cannot acquire permit"
            )
        
        try:
            return func(*args, **kwargs)
        finally:
            self.semaphore.release()

# Usage: Separate bulkheads per dependency
payment_bulkhead = Bulkhead("payment", max_concurrent=20)
inventory_bulkhead = Bulkhead("inventory", max_concurrent=30)
email_bulkhead = Bulkhead("email", max_concurrent=10)

def process_order(order):
    # Each call limited independently
    inventory = inventory_bulkhead.call(check_inventory, order)
    payment = payment_bulkhead.call(process_payment, order)
    email_bulkhead.call(send_confirmation, order)  # Can fail without affecting order
```

---

## Fallback Strategies

### Types of Fallbacks

```python
class ProductService:
    def __init__(self, primary_api, cache, fallback_data):
        self.primary = primary_api
        self.cache = cache
        self.fallback = fallback_data
    
    def get_product(self, product_id):
        # Strategy 1: Try primary
        try:
            product = self.primary.get(product_id)
            self.cache.set(f"product:{product_id}", product)
            return product
        except ServiceError:
            pass
        
        # Strategy 2: Fall back to cache
        cached = self.cache.get(f"product:{product_id}")
        if cached:
            return cached
        
        # Strategy 3: Fall back to static/default data
        if product_id in self.fallback:
            return self.fallback[product_id]
        
        # Strategy 4: Return degraded response
        return {
            "id": product_id,
            "name": "Product Temporarily Unavailable",
            "price": None,
            "available": False
        }
```

### Graceful Degradation

```python
class SearchService:
    def search(self, query, user_context):
        results = {
            "products": [],
            "suggestions": [],
            "personalized": [],
            "ads": []
        }
        
        # Core functionality: must succeed or fail visibly
        try:
            results["products"] = self.product_search.search(query)
        except Exception as e:
            # Core feature failed - propagate error
            raise SearchError("Search unavailable") from e
        
        # Enhanced features: fail silently
        try:
            results["suggestions"] = self.suggestion_service.get(query)
        except Exception:
            # Log but don't fail the request
            logger.warning("Suggestion service unavailable")
        
        try:
            results["personalized"] = self.personalization.recommend(user_context)
        except Exception:
            logger.warning("Personalization unavailable")
        
        try:
            results["ads"] = self.ad_service.get_ads(query)
        except Exception:
            logger.warning("Ad service unavailable")
        
        return results
```

---

## Queue-Based Load Leveling

### The Pattern

Instead of synchronous calls that can overwhelm downstream services, queue work for asynchronous processing.

```
Without queue:
┌─────────┐   1000 req/s   ┌─────────┐
│   App   │───────────────▶│ Service │ ← Can handle 100 req/s
└─────────┘                └─────────┘   OVERLOADED!

With queue:
┌─────────┐  1000 req/s  ┌───────┐  100 req/s  ┌─────────┐
│   App   │─────────────▶│ Queue │────────────▶│ Service │
└─────────┘              └───────┘             └─────────┘
                              ↑
                    Queue absorbs burst
                    Service processes at own pace
```

### Implementation

```python
# Producer: Accept requests immediately
@app.route('/orders', methods=['POST'])
def create_order():
    order_data = request.json
    
    # Validate synchronously
    validate_order(order_data)
    
    # Queue for async processing
    order_id = generate_id()
    queue.publish('orders', {
        'id': order_id,
        'data': order_data,
        'timestamp': datetime.utcnow().isoformat()
    })
    
    # Return immediately
    return jsonify({
        'order_id': order_id,
        'status': 'processing'
    }), 202  # Accepted

# Consumer: Process at sustainable rate
def process_orders():
    while True:
        message = queue.consume('orders', timeout=5)
        if message:
            try:
                process_order(message['data'])
                queue.ack(message)
            except ProcessingError as e:
                # Retry later
                queue.nack(message, requeue=True)
```

### When to Use Queues

**Good for:**
- Work that can be processed asynchronously
- Absorbing traffic spikes
- Decoupling services
- Work that's okay to delay

**Not good for:**
- Requests that need immediate response
- When queue failure is worse than direct failure
- Simple request-response patterns

---

## Health Checks and Circuit Integration

### Multi-Level Health Checks

```python
@app.route('/health/live')
def liveness():
    """Is the process running? For Kubernetes liveness probe."""
    return jsonify({"status": "alive"})

@app.route('/health/ready')
def readiness():
    """Can we serve traffic? For Kubernetes readiness probe."""
    
    checks = {}
    
    # Check critical dependencies
    checks['database'] = check_database()
    checks['cache'] = check_cache()
    
    # Check circuit breakers
    checks['payment_circuit'] = payment_circuit.state.value
    checks['inventory_circuit'] = inventory_circuit.state.value
    
    # Decide readiness
    critical_healthy = checks['database'] and checks['cache']
    circuits_healthy = all(
        state == 'closed' 
        for key, state in checks.items() 
        if 'circuit' in key
    )
    
    ready = critical_healthy  # Circuits can be open, we just degrade
    
    return jsonify({
        "status": "ready" if ready else "not_ready",
        "checks": checks
    }), 200 if ready else 503

@app.route('/health/deep')
def deep_health():
    """Detailed health for dashboards, not for load balancers."""
    return jsonify({
        "database": {
            "status": check_database(),
            "latency_ms": measure_db_latency()
        },
        "cache": {
            "status": check_cache(),
            "hit_rate": get_cache_hit_rate()
        },
        "circuits": {
            "payment": {
                "state": payment_circuit.state.value,
                "failure_count": payment_circuit.failure_count
            }
        },
        "queues": {
            "orders": {
                "depth": get_queue_depth('orders'),
                "oldest_message_age_seconds": get_oldest_message_age('orders')
            }
        }
    })
```

---

## Handling Partial Failures

### Saga Pattern for Distributed Transactions

```
Order Processing Saga:
1. Reserve Inventory ✓
2. Process Payment ✓
3. Update Order Status ✓
4. Send Notification ✗ ← Failure

Options:
A. Compensating transactions (rollback)
   - Refund payment
   - Release inventory
   
B. Forward recovery (retry/skip)
   - Retry notification
   - Mark for manual follow-up
   - Continue (notification is not critical)
```

```python
class OrderSaga:
    def __init__(self):
        self.compensations = []
    
    def execute(self, order):
        try:
            # Step 1: Reserve inventory
            self.reserve_inventory(order)
            self.compensations.append(lambda: self.release_inventory(order))
            
            # Step 2: Process payment
            self.process_payment(order)
            self.compensations.append(lambda: self.refund_payment(order))
            
            # Step 3: Update order status
            self.update_order_status(order)
            
            # Step 4: Send notification (non-critical)
            try:
                self.send_notification(order)
            except Exception:
                logger.warning("Notification failed, continuing")
            
            return {"status": "completed"}
            
        except Exception as e:
            # Execute compensations in reverse order
            self.rollback()
            raise OrderProcessingError(f"Saga failed: {e}")
    
    def rollback(self):
        for compensation in reversed(self.compensations):
            try:
                compensation()
            except Exception as e:
                logger.error(f"Compensation failed: {e}")
                # Log for manual intervention
```

---

## Production Notes

### Monitoring Resilience

```python
# Track circuit breaker state changes
def on_circuit_state_change(circuit_name, old_state, new_state):
    metrics.increment(
        'circuit_breaker_state_change',
        tags={'circuit': circuit_name, 'from': old_state, 'to': new_state}
    )
    
    if new_state == 'open':
        alerting.warn(f"Circuit {circuit_name} opened")

# Track retry attempts
def on_retry(operation, attempt, exception):
    metrics.increment(
        'retry_attempt',
        tags={'operation': operation, 'attempt': attempt, 'error': type(exception).__name__}
    )

# Track fallback usage
def on_fallback(operation, fallback_type):
    metrics.increment(
        'fallback_used',
        tags={'operation': operation, 'type': fallback_type}
    )
```

### Testing Resilience

```python
# Chaos testing: Inject failures
class ChaosMiddleware:
    def __init__(self, failure_rate=0.0, latency_ms=0):
        self.failure_rate = failure_rate
        self.latency_ms = latency_ms
    
    def __call__(self, func):
        def wrapper(*args, **kwargs):
            # Inject latency
            if self.latency_ms > 0:
                time.sleep(self.latency_ms / 1000)
            
            # Inject failures
            if random.random() < self.failure_rate:
                raise ChaosError("Injected failure")
            
            return func(*args, **kwargs)
        return wrapper

# Enable in staging/testing
if os.environ.get('CHAOS_ENABLED'):
    payment_service = ChaosMiddleware(failure_rate=0.1)(payment_service)
```

---

## Interview Signals

**Strong answer to "Why can retries make outages worse?":**

"When a service becomes slow or partially failing, retries multiply the load. If I have 100 requests per second and each retries 3 times, the failing service now sees 300 requests per second. This can push a struggling service into complete failure.

The key is to combine retries with other patterns. I'd use exponential backoff to spread retry timing, jitter to avoid synchronized retry waves, and circuit breakers to stop retrying entirely when the service is clearly down. I'd also set limits—maybe only retry for transient errors like connection resets, not for 500 errors that indicate a bug.

In a recent system, we had an outage extended by aggressive retries. We implemented circuit breakers with a 10-second open duration and saw recovery time drop from 20 minutes to under a minute because we stopped hammering the failing service."

**Weak answer:**
"Retries help ensure requests succeed" without acknowledging the downsides.

**Follow-up to expect:** "How do you decide the circuit breaker threshold and timeout values?"
