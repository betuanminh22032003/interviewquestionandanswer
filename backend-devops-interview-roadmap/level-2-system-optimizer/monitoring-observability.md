# Monitoring and Observability

## The Problem This Solves

Production systems fail in ways you didn't anticipate. Without observability, you're debugging blind. Monitoring tells you WHAT is happening. Observability tells you WHY it's happening.

## Why Beginners Misunderstand This

Beginners either:
- Don't monitor at all ("we'll add it later")
- Monitor everything (dashboard with 500 metrics no one looks at)
- Monitor the wrong things (CPU is 20%! But requests are timing out)

Good observability is intentional. You instrument what helps you understand system behavior and debug problems.

---

## The Three Pillars of Observability

```
┌─────────────────────────────────────────────────────────────────┐
│                    OBSERVABILITY                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   METRICS          LOGS              TRACES                     │
│   ────────         ────              ──────                     │
│   Aggregated       Discrete          Request                    │
│   numbers          events            flow                       │
│                                                                  │
│   "5000 requests   "User 123        "Request spent             │
│    per second"      login failed"    200ms in DB,              │
│                                      50ms in cache"             │
│                                                                  │
│   Good for:        Good for:        Good for:                   │
│   - Alerting       - Debugging      - Understanding             │
│   - Dashboards     - Audit          - request path              │
│   - Trends         - Forensics      - Finding bottlenecks       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### When to Use Each

| Question | Use |
|----------|-----|
| "How many requests are we handling?" | Metrics |
| "Why did this specific request fail?" | Logs + Traces |
| "Where is the latency coming from?" | Traces |
| "Is the system healthy right now?" | Metrics |
| "What happened at 3:42 AM?" | Logs |
| "Which service is the bottleneck?" | Traces |

---

## Metrics: What to Measure

### The Four Golden Signals (Google SRE)

```
┌─────────────────────────────────────────────────────────────────┐
│                   FOUR GOLDEN SIGNALS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  LATENCY         How long requests take                         │
│                  - Histogram of response times                  │
│                  - Track p50, p95, p99                          │
│                  - Separate success vs error latency            │
│                                                                  │
│  TRAFFIC         How much demand                                │
│                  - Requests per second                          │
│                  - Concurrent connections                       │
│                  - Messages processed                           │
│                                                                  │
│  ERRORS          How often requests fail                        │
│                  - Error rate (errors / total)                  │
│                  - Error types                                  │
│                  - HTTP 5xx vs 4xx                              │
│                                                                  │
│  SATURATION      How full the system is                         │
│                  - CPU utilization                              │
│                  - Memory usage                                 │
│                  - Queue depth                                  │
│                  - Connection pool usage                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### RED Method (For Services)

```
Rate:   Requests per second
Errors: Failed requests per second  
Duration: Distribution of request times
```

### USE Method (For Resources)

```
Utilization: Percentage of resource busy
Saturation: Work queued because resource is busy
Errors: Error events
```

---

## Prometheus Metrics in Practice

### Metric Types

**Counter:** Only goes up (requests, errors, bytes sent)
```python
from prometheus_client import Counter

http_requests_total = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

@app.route('/users/<id>')
def get_user(id):
    user = fetch_user(id)
    http_requests_total.labels(
        method='GET',
        endpoint='/users/{id}',
        status='200'
    ).inc()
    return user
```

**Gauge:** Goes up and down (current connections, queue size, temperature)
```python
from prometheus_client import Gauge

active_connections = Gauge(
    'active_connections',
    'Current number of active connections'
)

queue_depth = Gauge(
    'queue_depth',
    'Current items in queue',
    ['queue_name']
)

# Update gauges
active_connections.inc()  # +1
active_connections.dec()  # -1
queue_depth.labels(queue_name='orders').set(42)
```

**Histogram:** Distribution of values (request duration, response size)
```python
from prometheus_client import Histogram

request_duration = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration in seconds',
    ['method', 'endpoint'],
    buckets=[.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10]
)

@app.route('/api/search')
def search():
    with request_duration.labels(method='GET', endpoint='/api/search').time():
        return perform_search()
```

**Summary:** Similar to histogram but calculates quantiles client-side
```python
from prometheus_client import Summary

request_summary = Summary(
    'request_processing_seconds',
    'Time spent processing request'
)

@request_summary.time()
def process_request():
    # ...
```

### Metrics That Actually Matter

```python
# Request metrics
http_requests_total (counter)
http_request_duration_seconds (histogram)
http_request_size_bytes (histogram)
http_response_size_bytes (histogram)

# Application-specific
orders_created_total (counter)
payment_processing_duration_seconds (histogram)
active_users (gauge)
queue_depth (gauge)

# Resource metrics
process_cpu_seconds_total (counter)
process_resident_memory_bytes (gauge)
go_goroutines (gauge)  # Go-specific

# Dependency metrics
db_query_duration_seconds (histogram)
db_connection_pool_size (gauge)
db_connection_pool_used (gauge)
redis_command_duration_seconds (histogram)
external_api_request_duration_seconds (histogram)
external_api_errors_total (counter)
```

### Label Best Practices

**Good labels:**
```python
# Bounded cardinality
http_requests_total{method="GET", endpoint="/api/users", status="200"}
```

**Bad labels:**
```python
# Unbounded cardinality - DON'T DO THIS
http_requests_total{user_id="12345", request_id="abc123"}
# Creates unique time series for every user/request
```

Rule: Labels should have low, bounded cardinality.

---

## Logging That Helps

### Structured Logging

**Bad (unstructured):**
```
[2024-01-15 10:30:45] ERROR: Payment failed for user john@example.com, order #12345, amount $99.99
```

**Good (structured):**
```json
{
  "timestamp": "2024-01-15T10:30:45.123Z",
  "level": "error",
  "message": "Payment failed",
  "user_email": "john@example.com",
  "order_id": "12345",
  "amount": 99.99,
  "currency": "USD",
  "error_code": "insufficient_funds",
  "request_id": "req_abc123",
  "trace_id": "trace_xyz789"
}
```

### What to Log

```python
# Log at boundaries
logger.info("Incoming request", extra={
    "request_id": request_id,
    "method": request.method,
    "path": request.path,
    "user_id": current_user.id
})

# Log decisions
logger.info("Using cached response", extra={
    "request_id": request_id,
    "cache_key": cache_key,
    "cache_age_seconds": age
})

# Log outcomes
logger.info("Request completed", extra={
    "request_id": request_id,
    "status": 200,
    "duration_ms": duration_ms
})

# Log errors with context
logger.error("Payment failed", extra={
    "request_id": request_id,
    "order_id": order_id,
    "error": str(e),
    "payment_provider": "stripe",
    "idempotency_key": idempotency_key
}, exc_info=True)
```

### What NOT to Log

```python
# DON'T log sensitive data
logger.info(f"User password: {password}")  # Never!
logger.info(f"Credit card: {card_number}")  # Never!
logger.info(f"API key: {api_key}")  # Never!

# DON'T log at high frequency without sampling
for item in million_items:
    logger.debug(f"Processing {item}")  # Log explosion!

# DON'T log without context
logger.error("Failed")  # Useless!
```

### Log Levels

```
DEBUG:  Development debugging, not for production
INFO:   Normal operations worth recording
WARN:   Unexpected but handled situations
ERROR:  Failures requiring attention
FATAL:  System cannot continue
```

---

## Distributed Tracing

### The Concept

```
User Request
    │
    ▼
┌─────────┐  trace_id: abc123   ┌─────────┐
│ Gateway │────────────────────▶│  API    │
│ span:1  │                     │ span:2  │
└─────────┘                     └─────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    ▼                ▼                ▼
              ┌─────────┐      ┌─────────┐      ┌─────────┐
              │   DB    │      │  Cache  │      │ Payment │
              │ span:3  │      │ span:4  │      │ span:5  │
              └─────────┘      └─────────┘      └─────────┘

Trace: All spans with same trace_id
Span: One operation within a trace
```

### Implementation

```python
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer(__name__)

def process_order(order_id):
    with tracer.start_as_current_span("process_order") as span:
        span.set_attribute("order_id", order_id)
        
        # Child span for DB operation
        with tracer.start_as_current_span("fetch_order"):
            order = db.get_order(order_id)
        
        # Child span for external call
        with tracer.start_as_current_span("charge_payment") as payment_span:
            payment_span.set_attribute("amount", order.total)
            try:
                payment_service.charge(order)
            except PaymentError as e:
                payment_span.set_status(Status(StatusCode.ERROR))
                payment_span.record_exception(e)
                raise
        
        # Child span for async operation
        with tracer.start_as_current_span("send_notification"):
            notification_service.send(order)
        
        return order
```

### Trace Context Propagation

```python
# HTTP headers carry trace context
# W3C Trace Context standard:
traceparent: 00-{trace_id}-{span_id}-{flags}
tracestate: vendor=value

# When making outbound calls, propagate context:
from opentelemetry.propagate import inject

headers = {}
inject(headers)
response = requests.get(url, headers=headers)

# When receiving calls, extract context:
from opentelemetry.propagate import extract

context = extract(request.headers)
with tracer.start_as_current_span("handle_request", context=context):
    # ...
```

---

## Alerting Strategy

### Alert on Symptoms, Not Causes

**Bad alerts (causes):**
```yaml
- alert: HighCPU
  expr: cpu_usage > 80%
  # CPU could be high but system working fine
  
- alert: HighMemory
  expr: memory_usage > 90%
  # Memory high but service still responsive
```

**Good alerts (symptoms):**
```yaml
- alert: HighErrorRate
  expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01
  # 1% error rate - users are affected

- alert: HighLatency
  expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 0.5
  # p95 latency > 500ms - users experiencing slowness
  
- alert: LowSuccessRate
  expr: rate(http_requests_total{status="200"}[5m]) / rate(http_requests_total[5m]) < 0.99
  # Less than 99% success rate
```

### Alert Severity Levels

```yaml
# Page: Wake someone up
- alert: ServiceDown
  expr: up == 0
  for: 5m
  labels:
    severity: page
  annotations:
    summary: "Service {{ $labels.job }} is down"
    
# Ticket: Address during business hours
- alert: DiskSpaceLow
  expr: disk_free_percent < 20
  for: 15m
  labels:
    severity: ticket
  annotations:
    summary: "Disk space below 20% on {{ $labels.instance }}"
    
# Info: Log but don't alert
- alert: ElevatedLatency
  expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 0.2
  labels:
    severity: info
```

### Reducing Alert Fatigue

```yaml
# Use 'for' to avoid flapping
- alert: HighLatency
  expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 0.5
  for: 10m  # Must be true for 10 minutes before alerting
  
# Alert on trends, not instant values
- alert: ErrorRateIncreasing
  expr: |
    rate(http_requests_total{status=~"5.."}[5m]) > 
    rate(http_requests_total{status=~"5.."}[5m] offset 1h) * 2
  # Error rate doubled compared to 1 hour ago
```

---

## Dashboards That Work

### Dashboard Hierarchy

```
Level 1: Overview Dashboard (NOC/On-call)
├── Is the system healthy? (RED metrics)
├── Any alerts firing?
└── Quick links to drill down

Level 2: Service Dashboard (Per service)
├── Request rate, errors, latency
├── Resource usage
├── Dependency health
└── Recent deployments

Level 3: Debug Dashboard (Investigation)
├── Detailed breakdowns
├── Percentile distributions
├── Per-endpoint metrics
└── Trace links
```

### Dashboard Anti-Patterns

**Too many metrics:**
```
Dashboard with 50 panels
- No one knows what to look at
- Information overload
```

**Wrong aggregations:**
```
Average latency: 50ms
- Hides that 1% of requests take 5 seconds
- Use percentiles instead
```

**No context:**
```
Current: 150 requests/second
- Is that good or bad?
- Add comparison to baseline/yesterday/last week
```

### Effective Dashboard Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                     SERVICE HEALTH OVERVIEW                      │
├───────────────────┬───────────────────┬─────────────────────────┤
│  Current Traffic  │   Error Rate      │   p99 Latency           │
│  ████████ 1.2k/s  │   ▓░░░░ 0.1%     │   ████░░ 250ms          │
├───────────────────┴───────────────────┴─────────────────────────┤
│                      REQUEST RATE (24h)                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │    ╱╲    ╱╲                                              │   │
│  │   ╱  ╲  ╱  ╲   ╱╲                                       │   │
│  │  ╱    ╲╱    ╲ ╱  ╲                                      │   │
│  │ ╱            ╲    ╲                                     │   │
│  └──────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                    LATENCY DISTRIBUTION                          │
│  p50: 45ms │ p90: 120ms │ p95: 200ms │ p99: 450ms              │
├─────────────────────────────────────────────────────────────────┤
│                    TOP ERRORS (last hour)                        │
│  ConnectionTimeout (payment-service)     │ 45                    │
│  ValidationError                         │ 23                    │
│  RateLimitExceeded                       │ 12                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Observability in Practice

### Request ID / Correlation ID

```python
import uuid

class RequestIdMiddleware:
    def __init__(self, app):
        self.app = app
    
    def __call__(self, environ, start_response):
        # Get or generate request ID
        request_id = environ.get('HTTP_X_REQUEST_ID') or str(uuid.uuid4())
        
        # Store in context for this request
        g.request_id = request_id
        
        # Add to response headers
        def custom_start_response(status, headers, exc_info=None):
            headers.append(('X-Request-ID', request_id))
            return start_response(status, headers, exc_info)
        
        return self.app(environ, custom_start_response)

# All logging includes request_id
logger = logging.getLogger()
logger.addFilter(RequestIdFilter())

class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = getattr(g, 'request_id', 'no-request')
        return True
```

### Debug Information in Errors

```python
@app.errorhandler(Exception)
def handle_error(error):
    error_id = str(uuid.uuid4())
    
    # Log full details internally
    logger.error(
        "Unhandled exception",
        extra={
            "error_id": error_id,
            "request_id": g.request_id,
            "error_type": type(error).__name__,
            "error_message": str(error),
            "stack_trace": traceback.format_exc(),
            "request_path": request.path,
            "request_method": request.method,
            "user_id": getattr(g, 'user_id', None)
        }
    )
    
    # Return safe information to client
    return jsonify({
        "error": "Internal server error",
        "error_id": error_id,  # For support tickets
        "request_id": g.request_id
    }), 500
```

---

## Production Notes

### Cardinality Explosion

```
Problem: Metrics with high-cardinality labels

http_requests_total{user_id="..."}  # Millions of users = millions of time series
http_requests_total{url="/users/12345"}  # Unique URLs = explosion

Solution: Use bounded labels only
http_requests_total{endpoint="/users/{id}"}  # Template, not value
http_requests_total{status_code="200"}  # Bounded set
```

### Log Aggregation at Scale

```
Local logs:
- Hard to search across servers
- Lost on container restart
- No correlation

Centralized logging:
┌─────────┐  ┌─────────┐  ┌─────────┐
│ App 1   │  │ App 2   │  │ App 3   │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  │
                  ▼
           ┌───────────┐
           │  Shipper  │  (Fluentd, Filebeat)
           └─────┬─────┘
                 │
                 ▼
           ┌───────────┐
           │  Storage  │  (Elasticsearch, Loki)
           └─────┬─────┘
                 │
                 ▼
           ┌───────────┐
           │    UI     │  (Kibana, Grafana)
           └───────────┘
```

### Cost Management

```
Metrics: Reduce cardinality, increase scrape interval for non-critical
Logs: Use log levels, sample verbose paths, set retention policies
Traces: Sample traces (1% of traffic), keep 100% of errors
```

---

## Interview Signals

**Strong answer to "How would you debug a production issue where some requests are slow?":**

"First, I'd look at the metrics dashboard to understand the scope—is it all requests or a subset? Are there patterns in the endpoints, users, or regions affected? I'd check if error rates correlate with latency spikes.

Next, I'd look at distributed traces for slow requests. This shows where time is spent—database, external APIs, computation. If traces show database time spiking, I'd check slow query logs and database metrics.

For recent changes, I'd correlate with deployment timestamps. Did latency increase after a deploy?

I'd also check infrastructure metrics—is there resource contention, garbage collection pauses, or network issues?

Once I have a hypothesis, I'd verify with specific log searches filtered by request IDs from the slow traces. Good logging with correlation IDs is essential here—without them, you're guessing.

In a recent incident, tracing showed 90% of latency was in a single database query. EXPLAIN revealed a missing index on a column added in a recent migration. Five-minute fix once identified, but tracing made identification fast."

**Weak answer:**
"I would look at the logs" without explaining what to look for or how to narrow down.

**Follow-up to expect:** "How do you decide which metrics to alert on?"
