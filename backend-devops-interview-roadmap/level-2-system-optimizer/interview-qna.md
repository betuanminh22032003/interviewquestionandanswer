# Level 2: Interview Questions and Answers

## Database Optimization Questions

### Q1: You have a query that uses an index but is still slow. What could be wrong?

**Short Answer:**
Even with an index, queries can be slow due to: returning too many rows (low selectivity), index not covering all needed columns (table lookups), stale statistics causing poor plan choices, row locks from concurrent transactions, or I/O bottlenecks.

**Deep Answer:**

**1. Low Selectivity**
```sql
-- Index exists on status, but query returns 80% of table
SELECT * FROM orders WHERE status = 'completed';
-- Index helps find rows, but you're fetching most of the table anyway
-- Sequential scan might actually be faster
```

**2. Index Doesn't Cover Query**
```sql
-- Index on user_id, but selecting *
SELECT * FROM orders WHERE user_id = 123;

-- Flow:
-- 1. Index scan: Find row pointers (fast)
-- 2. Table lookup: Fetch full row for each pointer (slow - random I/O)

-- If returning many rows, these random reads add up
-- Solution: Covering index or select only needed columns
```

**3. Index Scan vs Index-Only Scan**
```sql
-- Index on (user_id, created_at)

-- This requires table lookup:
SELECT * FROM orders WHERE user_id = 123;

-- This can be index-only (faster):
SELECT user_id, created_at FROM orders WHERE user_id = 123;

-- Check EXPLAIN for "Index Only Scan" vs "Index Scan"
```

**4. Stale Statistics**
```sql
-- PostgreSQL example
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123;

-- If "actual rows" differs significantly from "estimated rows":
-- Estimated: 100 rows
-- Actual: 50,000 rows
-- Statistics are stale, planner made bad decisions

-- Fix:
ANALYZE orders;
```

**5. Lock Contention**
```sql
-- Query uses index but waits on locks
-- Check pg_stat_activity for wait_event_type = 'Lock'
SELECT pid, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE state = 'active';
```

**6. Buffer Cache Misses**
```sql
-- EXPLAIN (ANALYZE, BUFFERS)
Buffers: shared hit=10 read=10000  -- Many disk reads
-- Data not in memory, I/O bound
-- Consider: more memory, SSD, or reducing result set
```

**Common Wrong Answers:**
- "Add more indexes" (index already exists)
- "Index should make it instant" (doesn't understand trade-offs)
- Not mentioning the need to check EXPLAIN output

**Follow-up Questions:**
- "How would you decide between adding a covering index vs. restructuring the query?"
- "The query was fast last week. What changed?"

**Red Flags:**
- Can't explain what EXPLAIN output shows
- Assumes indexes solve all performance problems
- Doesn't consider selectivity

---

### Q2: Explain index design for this query: `SELECT * FROM orders WHERE customer_id = ? AND status = ? ORDER BY created_at DESC LIMIT 10`

**Short Answer:**
Create a composite index on `(customer_id, status, created_at DESC)`. This allows the database to find matching rows and return them already sorted, enabling an efficient index scan that stops after 10 rows.

**Deep Answer:**

**Query Analysis:**
```sql
SELECT * FROM orders 
WHERE customer_id = ?     -- Equality filter
AND status = ?            -- Equality filter
ORDER BY created_at DESC  -- Sort
LIMIT 10                  -- Only need first 10
```

**Index Design Principles:**
1. Equality columns first
2. Range/sort columns last
3. Column order matches query usage

**Optimal Index:**
```sql
CREATE INDEX idx_orders_customer_status_created 
ON orders(customer_id, status, created_at DESC);
```

**Why This Works:**
```
Index structure (B-tree):
customer_id=123, status='pending', created_at DESC
    ├── 2024-01-15 (row pointer)
    ├── 2024-01-14 (row pointer)
    ├── 2024-01-13 (row pointer)
    └── ...

Query execution:
1. Navigate to customer_id=123
2. Within that, navigate to status='pending'
3. Rows are already sorted by created_at DESC
4. Read first 10 row pointers
5. Stop (don't need to read more)
```

**What If We Got The Order Wrong?**
```sql
-- Bad: created_at first
CREATE INDEX ON orders(created_at DESC, customer_id, status);

-- Query can't efficiently use this:
-- Would need to scan all dates, filtering for customer_id/status
-- No early termination possible
```

**Covering Index Option:**
```sql
-- If query commonly needs specific columns:
CREATE INDEX idx_orders_covering 
ON orders(customer_id, status, created_at DESC)
INCLUDE (order_total, shipping_address);

-- Now query can be satisfied from index alone
-- No table lookup needed
```

**Trade-off Consideration:**
```
-- If there are many different queries on this table:
-- SELECT * FROM orders WHERE status = ? ORDER BY created_at
-- SELECT * FROM orders WHERE customer_id = ? ORDER BY created_at
-- SELECT * FROM orders WHERE created_at > ? AND status = ?

-- Multiple indexes might be needed
-- Each index adds write overhead
-- Balance read optimization with write performance
```

**Common Wrong Answers:**
- "Create separate indexes on each column" (won't work well together)
- Wrong column order without explaining why order matters
- Not considering the LIMIT optimization

**Follow-up Questions:**
- "What if we also frequently query by date range without customer_id?"
- "How would you handle if status has only 3 possible values?"

**Red Flags:**
- Can't explain why column order matters
- Doesn't consider the LIMIT clause behavior
- Creates overly broad indexes without considering trade-offs

---

## Resilience Questions

### Q3: Why can adding retry logic make a system outage worse?

**Short Answer:**
Retries multiply load on already-struggling systems. If a service handles 100 req/s and each retries 3 times during degradation, the service now receives 300 req/s—triple the load. This can push partial failures into complete failures and delay recovery.

**Deep Answer:**

**The Retry Amplification Problem:**
```
Normal operation:
Client ──100 req/s──▶ Service ✓

Service becomes slow (1s response instead of 50ms):
Client ──100 req/s──▶ Service (struggling)
       └──retry──────▶
       └──retry──────▶
       └──retry──────▶
Service now receives 300+ req/s, making it worse
```

**Cascading Effects:**
```
1. Service A calls Service B
2. Service B becomes slow
3. Service A retries, increasing B's load
4. Service A's request queue grows (waiting for B)
5. Service A becomes slow
6. Clients retry calls to Service A
7. System-wide failure
```

**Retry Storm Timeline:**
```
T+0:    Service degrades, 50% requests timeout
T+1s:   Clients retry, load doubles
T+2s:   Service overwhelmed, 90% timeout
T+3s:   All clients retrying, triple load
T+10s:  Service crashes completely
T+11s:  Service restarts
T+11s:  Queued retries immediately hit restarted service
T+12s:  Service crashes again
```

**When Retries ARE Appropriate:**
```python
# Transient failures that resolve quickly:
# - Connection reset (network blip)
# - 503 with Retry-After header
# - Database connection pool momentarily exhausted

# With proper safeguards:
def retry_with_backoff(func, max_retries=3, base_delay=1):
    for attempt in range(max_retries):
        try:
            return func()
        except TransientError as e:
            if attempt == max_retries - 1:
                raise
            
            delay = base_delay * (2 ** attempt)  # Exponential backoff
            delay *= (0.5 + random.random())     # Jitter
            time.sleep(delay)
```

**Better Patterns:**
```python
# Circuit breaker stops retrying when service is clearly down
if circuit_breaker.is_open:
    return fallback_response()

# Deadline propagation ensures total time is bounded
remaining_time = deadline - time.now()
if remaining_time <= 0:
    raise TimeoutError("Request deadline exceeded")

# Queue instead of retry for non-urgent work
if not urgent:
    queue.enqueue(request)
    return {"status": "queued"}
```

**Common Wrong Answers:**
- "Retries ensure reliability" without acknowledging downsides
- "Just set a retry limit" without exponential backoff and jitter
- Not mentioning circuit breakers

**Follow-up Questions:**
- "How do you choose retry count and delay values?"
- "What's the difference between client-side and server-side retries?"

**Red Flags:**
- Thinks retries are always good
- No mention of backoff or jitter
- Doesn't understand cascading failures

---

### Q4: Explain the circuit breaker pattern and when NOT to use it.

**Short Answer:**
Circuit breaker stops calls to a failing service, allowing it to recover. It has three states: closed (normal), open (failing fast), half-open (testing recovery). Don't use it when: failures are always transient and self-correct, the fallback is worse than waiting, or you need at-least-once delivery guarantees.

**Deep Answer:**

**How It Works:**
```
CLOSED → Requests flow through normally
         Track failures
         If failure_count > threshold → OPEN

OPEN →   Requests fail immediately (no call made)
         Start recovery timer
         After timeout → HALF-OPEN

HALF-OPEN → Allow limited test requests
            If test succeeds → CLOSED
            If test fails → OPEN (restart timer)
```

**Configuration Decisions:**
```python
circuit_breaker = CircuitBreaker(
    failure_threshold=5,    # Failures before opening
    recovery_timeout=30,    # Seconds in open state
    half_open_requests=3,   # Test requests in half-open
    failure_window=60       # Window for counting failures
)
```

**When NOT to Use Circuit Breaker:**

**1. Critical Path Without Fallback:**
```python
# Bad: Circuit open means complete failure
def process_payment(order):
    try:
        return circuit.call(payment_service.charge, order)
    except CircuitOpenError:
        raise PaymentUnavailableError()  # Order fails completely
```

**2. Already-Queued Work:**
```python
# Message consumer shouldn't circuit-break
# Messages would pile up and be lost when circuit opens
def consume_messages():
    while True:
        message = queue.get()
        circuit.call(process, message)  # Bad: loses messages when open
```

**3. Idempotent Retryable Operations:**
```
If the operation will succeed on retry and failure is brief,
circuit breaker may add unnecessary delay by staying open
for its recovery timeout.
```

**4. When Fallback Is Expensive:**
```python
# Fallback to legacy system is slower and more expensive
def get_user(id):
    try:
        return circuit.call(new_service.get, id)
    except CircuitOpenError:
        return legacy_database.get_user(id)  # Expensive!
        
# Better: Retry the new service instead of circuit breaking
```

**When TO Use Circuit Breaker:**

```python
# Non-critical features with fallback
def get_recommendations(user_id):
    try:
        return recommendations_circuit.call(rec_service.get, user_id)
    except CircuitOpenError:
        return default_recommendations()  # Acceptable degradation

# Expensive resources worth protecting
def get_analytics():
    try:
        return analytics_circuit.call(fetch_from_warehouse)
    except CircuitOpenError:
        return cached_analytics()  # Use slightly stale data
```

**Common Wrong Answers:**
- "Always use circuit breakers for resilience"
- Can't explain the states and transitions
- Doesn't mention fallback strategies

**Follow-up Questions:**
- "How do you choose the threshold values?"
- "How do you monitor circuit breaker state?"

**Red Flags:**
- Treats circuit breaker as universal solution
- Can't explain why it might not be appropriate
- No understanding of the trade-offs

---

## Monitoring Questions

### Q5: What's wrong with alerting on average response time?

**Short Answer:**
Averages hide outliers. If 99% of requests take 50ms but 1% take 10 seconds, the average is ~150ms—looks fine while 1% of users have terrible experience. Use percentiles (p95, p99) to see what the slowest users experience.

**Deep Answer:**

**The Problem with Averages:**
```
Request times: [50, 50, 50, 50, 50, 50, 50, 50, 50, 10000] (ms)
Average: 1045ms
Median (p50): 50ms
p99: 10000ms

Average says "about 1 second" but:
- 90% of users see 50ms (great!)
- 10% of users see 10 seconds (terrible!)

If you alert on average > 500ms, you might not alert
even though some users are having a very bad time.
```

**Percentiles Are Better:**
```
p50 (median): 50% of requests are faster than this
p90: 90% of requests are faster than this
p95: 95% of requests are faster than this
p99: 99% of requests are faster than this
p99.9: 99.9% of requests are faster than this

At 1000 req/s:
- p99 = 500ms means 10 requests per second take >500ms
- p99.9 = 2s means 1 request per second takes >2 seconds
```

**Real-World Impact:**
```
1 million daily users, 10 page loads each = 10M requests/day

If p99 = 5 seconds:
10M × 0.01 = 100,000 slow requests per day
That's potentially 100,000 frustrated user moments

Average might show 200ms and look perfectly fine.
```

**What to Alert On:**
```yaml
# Good: Alert on percentiles
- alert: HighP99Latency
  expr: histogram_quantile(0.99, rate(http_duration_seconds_bucket[5m])) > 1
  for: 5m
  
# Better: Alert on different thresholds per percentile
- alert: P50LatencyHigh
  expr: histogram_quantile(0.50, rate(http_duration_seconds_bucket[5m])) > 0.1
  # Median over 100ms - broad issue
  
- alert: P99LatencyHigh
  expr: histogram_quantile(0.99, rate(http_duration_seconds_bucket[5m])) > 1
  # Tail latency over 1s - affecting some users
```

**When Averages Are Okay:**
- Resource utilization (CPU average)
- Throughput (average requests per second)
- Rates where distribution doesn't matter as much

**Common Wrong Answers:**
- "Average is fine, it gives the typical experience"
- Not understanding what percentiles represent
- Only looking at p50

**Follow-up Questions:**
- "What percentile would you alert on for a checkout flow vs. a search?"
- "How do you implement percentiles in your monitoring system?"

**Red Flags:**
- Defends averages for latency
- Can't explain the impact of tail latency
- No understanding of percentile calculation

---

### Q6: How do you debug an intermittent production issue that you can't reproduce locally?

**Short Answer:**
Use observability data: correlate logs, traces, and metrics to identify patterns. Add targeted instrumentation if needed. Look for commonalities: time of day, user segments, specific endpoints, infrastructure components. Use feature flags to isolate suspected components.

**Deep Answer:**

**Step 1: Define the Problem**
```
What exactly is happening?
- "Some requests are slow" → Which endpoints? What's "slow"?
- "Users report errors" → What error? What were they doing?
- "System becomes unresponsive" → All endpoints? Specific services?

Gather concrete examples with request IDs, timestamps, user IDs.
```

**Step 2: Check Metrics for Patterns**
```
Questions to answer:
- When did it start? (deployment? traffic spike?)
- Is it periodic? (every hour? during batch jobs?)
- Does it correlate with load? (only at peak traffic?)
- Is it specific to one instance/pod?

Dashboard investigation:
- Error rate over time (look for patterns)
- Latency percentiles (p99 spike?)
- Resource metrics during incidents
- Concurrent connections, queue depth
```

**Step 3: Trace Analysis**
```python
# Find slow/failed requests
traces = trace_storage.query(
    service="checkout",
    status="error",
    min_duration_ms=5000,
    time_range="last_hour"
)

# Look for patterns
for trace in traces:
    print(f"Endpoint: {trace.endpoint}")
    print(f"User: {trace.user_id}")
    print(f"Slowest span: {trace.slowest_span}")
    print(f"Error: {trace.error}")
```

**Step 4: Log Correlation**
```
Using request ID from problematic requests:

1. Find request in logs
2. Follow entire request lifecycle
3. Look for:
   - Retries (indicating failures)
   - Unexpected branches
   - Missing log entries (crash?)
   - Timing anomalies
```

**Step 5: Narrow Down with Feature Flags**
```python
# If you suspect a specific component:
if feature_flag.is_enabled('bypass_recommendation_service'):
    return default_recommendations()
else:
    return recommendation_service.get(user_id)

# Enable flag, monitor if problem persists
# This isolates the problematic component
```

**Step 6: Add Targeted Instrumentation**
```python
# If existing data isn't enough:
@timed("payment_provider_latency", tags=["provider", "amount_bucket"])
def charge_payment(provider, amount):
    # Now you'll have data next time it happens
```

**Step 7: Reproduce with Production Data**
```
If you have:
- Request payload that failed
- Database state at that time
- Exact code version

You can sometimes reproduce by:
- Replaying request against staging
- Using production database snapshot
- Shadow traffic testing
```

**Common Wrong Answers:**
- "Add more logging and wait" (passive, not targeted)
- "It works on my machine, must be infrastructure" (dismissive)
- Immediately blaming external factors

**Follow-up Questions:**
- "The issue only happens at 3 AM and by the time you investigate, it's resolved. What do you do?"
- "You find the issue is in a third-party library. Now what?"

**Red Flags:**
- No systematic debugging approach
- Doesn't think about observability data
- Expects to reproduce all issues locally

---

## Security Questions

### Q7: A user reports they can see another user's data. Walk through your incident response.

**Short Answer:**
Immediately: Verify and reproduce the issue, assess scope (how many affected), block the vulnerability if possible. Then: preserve evidence, notify stakeholders, fix root cause, conduct post-mortem, potentially notify affected users depending on regulations and severity.

**Deep Answer:**

**Phase 1: Verify and Contain (0-30 minutes)**
```
1. VERIFY THE REPORT
   - Can you reproduce it?
   - Get exact steps from reporter
   - Document the reproduction case

2. ASSESS SCOPE
   - Is it one user or many?
   - What data is exposed?
   - How long has this been possible?
   - Is it actively being exploited?
   
   SELECT COUNT(DISTINCT user_id) 
   FROM access_logs 
   WHERE accessed_resource NOT IN (owned_resources);

3. CONTAIN IF POSSIBLE
   - Feature flag to disable affected feature
   - Rate limit the endpoint
   - Take affected endpoint offline
   - Don't fix properly yet - contain first
```

**Phase 2: Preserve Evidence (30-60 minutes)**
```
Before making changes:
- Screenshot/export evidence of the bug
- Export relevant logs
- Note affected users and time ranges
- Document the vulnerable code path

This is important for:
- Root cause analysis
- Legal/compliance requirements
- Potential law enforcement
```

**Phase 3: Communicate (Ongoing)**
```
Internal notification:
- Security team
- Engineering leadership
- Legal (for regulatory assessment)
- Customer support (prepare for inquiries)

Template:
"Security incident in progress.
Type: Unauthorized data access
Impact: User A could access User B data
Scope: Under investigation
Status: Contained, investigating root cause"
```

**Phase 4: Root Cause Analysis**
```python
# Common causes of data leakage:

# 1. Missing authorization check
def get_order(order_id):
    return Order.query.get(order_id)  # Missing: AND user_id = current_user.id

# 2. IDOR (Insecure Direct Object Reference)
@app.route('/api/users/<user_id>/profile')
def get_profile(user_id):
    # user_id from URL, not from session
    return User.query.get(user_id)

# 3. Cached response served to wrong user
@cached(key="user_data")  # Same cache key for all users!
def get_user_data():
    return current_user.data

# 4. Race condition in access control
if user.can_access(document):  # Check
    # ... other user deletes access here
    return document.content      # Use - TOCTOU vulnerability
```

**Phase 5: Fix and Verify**
```python
# Fix example: Add proper authorization
def get_order(order_id):
    order = Order.query.filter_by(
        id=order_id,
        user_id=current_user.id  # Authorization check
    ).first_or_404()
    return order

# Add test to prevent regression
def test_cannot_access_other_users_order():
    user1 = create_user()
    user2 = create_user()
    order = create_order(user=user1)
    
    login_as(user2)
    response = client.get(f'/orders/{order.id}')
    assert response.status_code == 404
```

**Phase 6: Post-Incident**
```
1. User notification (if required)
   - What happened
   - What data was potentially exposed
   - What we're doing about it
   - Regulatory requirements (GDPR: 72 hours)

2. Post-mortem document
   - Timeline of events
   - Root cause
   - Why it wasn't caught earlier
   - Preventive measures

3. Systemic fixes
   - Automated authorization testing
   - Security review process changes
   - Additional monitoring for similar issues
```

**Common Wrong Answers:**
- Immediately trying to fix without containing
- Not preserving evidence
- Not considering notification requirements

**Follow-up Questions:**
- "How would you determine if the vulnerability was exploited?"
- "What monitoring would you add to detect similar issues?"

**Red Flags:**
- No sense of urgency
- Doesn't think about legal/compliance
- Wants to investigate for days before containing

---

### Q8: Explain OAuth 2.0 Authorization Code flow and what could go wrong if implemented incorrectly.

**Short Answer:**
Auth Code flow: User is redirected to auth server, logs in, redirected back with a code, server exchanges code for token using client secret. Can go wrong with: missing state parameter (CSRF), token leakage through logs/referer, open redirect vulnerabilities, or code interception without PKCE.

**Deep Answer:**

**The Flow:**
```
┌────────┐                                         ┌─────────────┐
│  User  │                                         │ Auth Server │
│Browser │                                         │  (Google)   │
└───┬────┘                                         └──────┬──────┘
    │                                                     │
    │ 1. Click "Login with Google"                       │
    │                                                     │
    │ 2. Redirect to:                                     │
    │    https://accounts.google.com/oauth/authorize?     │
    │      client_id=YOUR_ID&                             │
    │      redirect_uri=https://yourapp.com/callback&     │
    │      scope=email profile&                           │
    │      state=random_csrf_token&                       │
    │      response_type=code                             │
    │ ─────────────────────────────────────────────────▶ │
    │                                                     │
    │ 3. User logs in and approves permissions           │
    │                                                     │
    │ 4. Redirect back with code:                        │
    │    https://yourapp.com/callback?                   │
    │      code=AUTHORIZATION_CODE&                       │
    │      state=random_csrf_token                        │
    │ ◀───────────────────────────────────────────────── │
    │                                                     │
┌───┴────┐                                               │
│  Your  │ 5. Exchange code for token (server-to-server)│
│ Server │ ─────────────────────────────────────────────▶│
│        │    POST /oauth/token                          │
│        │    code=AUTHORIZATION_CODE                    │
│        │    client_id=YOUR_ID                          │
│        │    client_secret=YOUR_SECRET                  │
│        │                                               │
│        │ 6. Receive access_token                       │
│        │ ◀─────────────────────────────────────────────│
└────────┘                                               │
```

**What Can Go Wrong:**

**1. Missing State Parameter (CSRF)**
```python
# Vulnerable: No state validation
@app.route('/callback')
def oauth_callback():
    code = request.args.get('code')
    token = exchange_code(code)  # Processes any code!
    # Attacker can link victim's account to attacker's Google

# Secure:
@app.route('/login/google')
def google_login():
    state = secrets.token_urlsafe(32)
    session['oauth_state'] = state
    return redirect(f"https://accounts.google.com/...&state={state}")

@app.route('/callback')
def oauth_callback():
    if request.args.get('state') != session.get('oauth_state'):
        abort(400, "Invalid state")
    # Continue...
```

**2. Authorization Code Interception**
```
Attack on mobile/SPA apps:
1. Attacker app registers same custom URL scheme
2. User authenticates
3. Redirect with code goes to attacker app (or both apps)
4. Attacker exchanges code for token

Prevention: Use PKCE (Proof Key for Code Exchange)
- Generate code_verifier (random string)
- Send code_challenge = SHA256(code_verifier) with auth request
- Send code_verifier when exchanging code
- Server verifies: SHA256(verifier) == challenge
- Attacker can't use intercepted code without verifier
```

**3. Token Leakage**
```
Implicit flow (deprecated) returns token in URL fragment:
https://yourapp.com/callback#access_token=xyz

Token can leak via:
- Browser history
- Referer header to external resources
- Server logs if fragment ends up in URL

Always use Authorization Code flow with server-side exchange.
```

**4. Open Redirect**
```
Vulnerable:
redirect_uri=https://attacker.com/steal

If auth server doesn't strictly validate redirect_uri,
code/token goes to attacker.

Prevention:
- Auth server must exact-match registered redirect URIs
- No wildcard or partial matching
```

**5. Insufficient Scope**
```python
# Requesting too many scopes
scope=email profile contacts drive admin

# User approves without reading
# Your app now has excessive access

Best practice:
- Request minimum necessary scopes
- Explain why each scope is needed
- Use incremental authorization
```

**Common Wrong Answers:**
- Confusing Authorization Code flow with Implicit flow
- Not knowing about PKCE
- Missing the state parameter importance

**Follow-up Questions:**
- "When would you use PKCE vs client secret?"
- "How do you handle token refresh?"

**Red Flags:**
- Recommends Implicit flow (deprecated)
- Doesn't mention state parameter
- Stores tokens insecurely

---

## Architecture Questions

### Q9: When would you denormalize a database schema, and what are the risks?

**Short Answer:**
Denormalize when: read performance is critical and joins are bottleneck, data is read-heavy with infrequent writes, or you need to scale reads horizontally. Risks: data inconsistency (updates must change multiple places), increased storage, complex update logic, and potential for bugs when data gets out of sync.

**Deep Answer:**

**When to Denormalize:**

**1. Read Performance Critical Path**
```sql
-- Normalized: Order display requires 4 joins
SELECT o.*, c.name, a.street, p.name as product_name
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN addresses a ON o.shipping_address_id = a.id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON oi.product_id = p.id
WHERE o.id = ?;

-- Denormalized: Single read
SELECT * FROM orders_denormalized WHERE id = ?;
-- Contains: customer_name, shipping_address, items array
```

**2. Data That Shouldn't Change**
```sql
-- Order should reflect state AT TIME OF ORDER
-- Customer might change name/address later
-- But order should show original values

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,           -- For reference
    customer_name_snapshot VARCHAR(255),  -- Denormalized
    shipping_address_snapshot JSONB,      -- Denormalized
    created_at TIMESTAMP
);
```

**3. Scaling Reads Across Regions**
```
Normalized data requires consistent reads across tables.
With denormalized data, you can:
- Replicate the "orders_view" table to read replicas
- No joins needed = simpler replication
- Each region reads locally
```

**Risks and Mitigation:**

**1. Data Inconsistency**
```python
# Risk: Update customer name but forget to update orders
def update_customer_name(customer_id, new_name):
    # Update source of truth
    db.execute("UPDATE customers SET name = ? WHERE id = ?", 
               new_name, customer_id)
    
    # Must also update denormalized copies!
    db.execute("UPDATE orders SET customer_name_snapshot = ? WHERE customer_id = ?",
               new_name, customer_id)
    
    # What if this fails? Inconsistent data.
```

**Mitigation options:**
```python
# Option 1: Transaction (if same database)
with db.transaction():
    update_customer(customer_id, new_name)
    update_customer_snapshots(customer_id, new_name)

# Option 2: Eventually consistent via events
def update_customer_name(customer_id, new_name):
    update_customer(customer_id, new_name)
    publish_event('customer_updated', {'id': customer_id, 'name': new_name})
    # Consumers update denormalized views

# Option 3: Materialized views (database handles it)
CREATE MATERIALIZED VIEW orders_view AS
SELECT o.*, c.name as customer_name
FROM orders o
JOIN customers c ON o.customer_id = c.id;
-- Periodically: REFRESH MATERIALIZED VIEW orders_view;
```

**2. Storage Increase**
```
Customer name stored in:
- customers table (1 copy)
- orders table (N copies, one per order)

If customer has 1000 orders and name is 100 bytes:
Normalized: 100 bytes
Denormalized: 100,000 bytes

Usually acceptable trade-off for read performance.
```

**3. Complex Write Logic**
```python
# Every write that changes source must update copies
# Easy to miss an update path

# Mitigation: Audit/monitoring
def check_denormalized_consistency():
    inconsistent = db.execute("""
        SELECT o.id 
        FROM orders o
        JOIN customers c ON o.customer_id = c.id
        WHERE o.customer_name_snapshot != c.name
    """)
    if inconsistent:
        alert("Denormalized data out of sync!")
```

**Decision Framework:**
```
Consider denormalization when:
- Read/write ratio > 100:1
- Join query is in critical path and slow
- Data changes infrequently
- Eventual consistency is acceptable

Keep normalized when:
- Data changes frequently
- Consistency is critical
- Storage is expensive
- Query patterns are unpredictable
```

**Common Wrong Answers:**
- "Always normalize" or "Always denormalize"
- Not mentioning update complexity
- Denormalizing without measuring need

**Follow-up Questions:**
- "How do you handle denormalized data becoming stale?"
- "Would you denormalize for analytics queries?"

**Red Flags:**
- Doesn't understand the consistency trade-off
- Can't explain when NOT to denormalize
- Thinks denormalization is free

---

### Q10: How would you design rate limiting for an API?

**Short Answer:**
Choose algorithm (token bucket for burst tolerance, sliding window for smoothness), identify the key (user ID, API key, IP), store counts (Redis for distributed), define limits per tier, return informative headers, and have fallback behavior when rate limit storage fails.

**Deep Answer:**

**Algorithm Selection:**

**Token Bucket (allows bursts):**
```python
class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity      # Max tokens
        self.tokens = capacity        # Current tokens
        self.refill_rate = refill_rate  # Tokens per second
        self.last_refill = time.time()
    
    def allow_request(self):
        self._refill()
        
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False
    
    def _refill(self):
        now = time.time()
        elapsed = now - self.last_refill
        self.tokens = min(
            self.capacity,
            self.tokens + elapsed * self.refill_rate
        )
        self.last_refill = now

# 100 requests/minute, burst up to 20
bucket = TokenBucket(capacity=20, refill_rate=100/60)
```

**Sliding Window (precise):**
```python
def sliding_window_rate_limit(key, limit, window_seconds):
    now = time.time()
    window_start = now - window_seconds
    
    pipe = redis.pipeline()
    
    # Remove old entries
    pipe.zremrangebyscore(key, '-inf', window_start)
    
    # Count current window
    pipe.zcard(key)
    
    # Add current request
    pipe.zadd(key, {str(uuid4()): now})
    
    # Set expiry
    pipe.expire(key, window_seconds)
    
    _, count, _, _ = pipe.execute()
    
    return count <= limit
```

**Distributed Rate Limiting with Redis:**
```python
import redis
import time

def rate_limit_check(user_id, limit=100, window=60):
    """
    Returns (allowed, remaining, reset_time)
    """
    key = f"ratelimit:{user_id}"
    now = int(time.time())
    window_start = now - (now % window)  # Align to window
    
    pipe = redis.pipeline()
    pipe.incr(key)
    pipe.expire(key, window)
    current_count, _ = pipe.execute()
    
    remaining = max(0, limit - current_count)
    reset_time = window_start + window
    
    return current_count <= limit, remaining, reset_time
```

**API Response Headers:**
```python
@app.before_request
def check_rate_limit():
    allowed, remaining, reset_time = rate_limit_check(
        get_api_key(),
        limit=current_tier.requests_per_minute
    )
    
    g.rate_limit_remaining = remaining
    g.rate_limit_reset = reset_time
    
    if not allowed:
        response = jsonify({
            "error": "Rate limit exceeded",
            "retry_after": reset_time - time.time()
        })
        response.status_code = 429
        response.headers['Retry-After'] = str(int(reset_time - time.time()))
        return response

@app.after_request
def add_rate_limit_headers(response):
    response.headers['X-RateLimit-Limit'] = str(current_tier.requests_per_minute)
    response.headers['X-RateLimit-Remaining'] = str(g.rate_limit_remaining)
    response.headers['X-RateLimit-Reset'] = str(g.rate_limit_reset)
    return response
```

**Tiered Rate Limiting:**
```python
RATE_LIMITS = {
    'free': {'requests_per_minute': 60, 'requests_per_day': 1000},
    'basic': {'requests_per_minute': 300, 'requests_per_day': 10000},
    'premium': {'requests_per_minute': 1000, 'requests_per_day': 100000},
}

def get_rate_limit_for_user(user):
    return RATE_LIMITS.get(user.tier, RATE_LIMITS['free'])
```

**Failure Handling:**
```python
def rate_limit_with_fallback(user_id, limit, window):
    try:
        return rate_limit_check(user_id, limit, window)
    except redis.ConnectionError:
        # Redis down - fail open or fail closed?
        
        # Option 1: Fail open (allow request)
        logger.error("Rate limit check failed, allowing request")
        return True, limit, time.time() + window
        
        # Option 2: Fail closed (deny request)
        # return False, 0, time.time() + 60
```

**Common Wrong Answers:**
- In-memory rate limiting (doesn't work with multiple servers)
- Not returning rate limit headers
- No consideration of Redis failure

**Follow-up Questions:**
- "How do you handle rate limiting across multiple data centers?"
- "A customer is being rate limited but shouldn't be. How do you debug?"

**Red Flags:**
- Doesn't consider distributed systems
- No burst handling consideration
- Forgets about informing clients of limits

---

## Rapid-Fire Questions

**Q: What's the difference between p95 and p99 latency?**
A: p95 = 95% of requests faster than this value; p99 = 99% faster. At 1000 req/s, p95 affects 50 requests, p99 affects 10 requests per second.

**Q: What's a circuit breaker?**
A: Pattern that stops calling a failing service, allowing it to recover. States: closed (normal), open (failing fast), half-open (testing).

**Q: Why use message queues?**
A: Decouple producers/consumers, handle traffic spikes, enable async processing, improve resilience (queue buffers during downstream outages).

**Q: What's the N+1 query problem?**
A: Fetching a list (1 query) then fetching related data per item (N queries). Fix with JOINs or eager loading.

**Q: What's CORS?**
A: Cross-Origin Resource Sharing. Browser security that blocks requests from different origins unless server explicitly allows via headers.

**Q: Horizontal vs vertical scaling?**
A: Vertical = bigger machine (more CPU/RAM). Horizontal = more machines. Vertical is simpler but has limits; horizontal requires architecture support.

**Q: What's eventual consistency?**
A: System will become consistent given enough time without new updates. Common in distributed systems where immediate consistency is too expensive.

**Q: What's a deadlock?**
A: Two or more processes waiting for each other, none can proceed. Example: Transaction A locks row 1, waits for row 2; Transaction B locks row 2, waits for row 1.

---

## How to Use This Document

1. **Practice out loud:** Don't just read—verbalize your answers
2. **Time yourself:** Senior answers should be 2-3 minutes, not 10 minutes
3. **Know when to stop:** Answer the question asked, then pause for follow-ups
4. **Prepare stories:** Each concept should have a "in my experience..." example
5. **Admit limits:** "I haven't implemented this, but my understanding is..." is better than making things up
