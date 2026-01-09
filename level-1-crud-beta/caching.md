# Caching Fundamentals

## The Problem This Solves

Databases are slow. Network calls are slow. Computation is slow. Caching stores the result of expensive operations so you don't repeat them. A well-designed cache can reduce latency from seconds to milliseconds and reduce load on backend systems.

## Why Beginners Misunderstand This

Beginners think caching is simple: "Store results, return them faster." They underestimate:

1. **Cache invalidation** - "There are only two hard things in Computer Science: cache invalidation and naming things."
2. **Cache stampedes** - What happens when the cache expires and 1000 requests hit the database simultaneously?
3. **Stale data** - Users seeing outdated information and making decisions based on it
4. **Memory limits** - Caches are finite; what gets evicted and why?

Adding cache without understanding these problems often makes systems worse, not better.

---

## When NOT to Cache

Caching isn't free. Don't cache when:

1. **Data changes frequently and staleness is unacceptable**
   - Account balances in financial systems
   - Real-time inventory counts during flash sales
   - Security-sensitive data (permissions, auth tokens)

2. **Cache hit rate would be low**
   - User-specific data with millions of users
   - Search results with unique queries
   - Data accessed once and never again

3. **Source is fast enough**
   - Simple primary key lookups in properly indexed databases
   - Local configuration files
   - Adding cache overhead (serialization, network) may be slower

4. **Consistency is critical**
   - Distributed transactions
   - Data that multiple systems must agree on immediately

**Production example**: A team added Redis caching to "speed up" user authentication. The database query was 2ms. Redis round-trip was 1ms + serialization overhead. Net result: more complexity, same performance, new failure mode.

---

## Cache Patterns

### Cache-Aside (Lazy Loading)

Application manages cache explicitly.

```
Read:
┌──────────┐    1. Check cache    ┌──────────┐
│   App    │────────────────────▶│  Cache   │
│          │◀────────────────────│          │
└──────────┘    2. Cache miss     └──────────┘
     │
     │ 3. Query database
     ▼
┌──────────┐
│    DB    │
└──────────┘
     │
     │ 4. Return data
     ▼
┌──────────┐    5. Store in cache ┌──────────┐
│   App    │────────────────────▶│  Cache   │
└──────────┘                      └──────────┘
```

```python
def get_user(user_id):
    # Check cache first
    cached = redis.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)
    
    # Cache miss - query database
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    
    # Store in cache for next time
    redis.setex(f"user:{user_id}", 3600, json.dumps(user))
    
    return user
```

**Pros:**
- Only requested data is cached
- Cache failure doesn't break the system (falls back to DB)

**Cons:**
- First request is always slow (cache miss)
- Data can become stale

### Write-Through

Write to cache and database synchronously.

```
Write:
┌──────────┐    1. Write to cache  ┌──────────┐
│   App    │──────────────────────▶│  Cache   │
└──────────┘                       └──────────┘
                                        │
                                        │ 2. Write to DB
                                        ▼
                                   ┌──────────┐
                                   │    DB    │
                                   └──────────┘
```

**Pros:**
- Cache is always consistent with database
- Reads always hit cache

**Cons:**
- Write latency increases (two writes)
- Cache fills with data that may never be read

### Write-Behind (Write-Back)

Write to cache immediately, sync to database asynchronously.

```
Write:
┌──────────┐    1. Write to cache  ┌──────────┐
│   App    │──────────────────────▶│  Cache   │
└──────────┘                       └──────────┘
                                        │
                                        │ 2. Async write to DB
                                        │    (batched, delayed)
                                        ▼
                                   ┌──────────┐
                                   │    DB    │
                                   └──────────┘
```

**Pros:**
- Fast writes (cache only)
- Database load reduced through batching

**Cons:**
- Data loss risk if cache fails before sync
- Complex failure handling
- Reads might see data not yet in database

---

## Cache Invalidation Strategies

### Time-Based (TTL)

Data expires after a set duration.

```python
redis.setex("product:123", 300, product_data)  # Expires in 5 minutes
```

**When to use:** Data where some staleness is acceptable
**Risk:** Data can be stale for up to TTL duration

### Event-Based (Explicit Invalidation)

Invalidate cache when underlying data changes.

```python
def update_product(product_id, new_data):
    db.update("products", product_id, new_data)
    redis.delete(f"product:{product_id}")  # Invalidate cache
```

**When to use:** Data that must be consistent
**Risk:** Missing an invalidation path (updated via different code path, direct DB update)

### Version-Based

Include version in cache key; changing version invalidates implicitly.

```python
CACHE_VERSION = "v2"

def get_product(product_id):
    key = f"product:{CACHE_VERSION}:{product_id}"
    return redis.get(key)

# Deploying new version? Change CACHE_VERSION
# All old cache keys become orphaned (eventually evicted)
```

**When to use:** Schema changes, bulk invalidation needed
**Risk:** Cache becomes cold on every deployment

---

## The Cache Stampede Problem

### What Happens

1. Popular cached item expires
2. Hundreds of concurrent requests find cache empty
3. All requests hit database simultaneously
4. Database overwhelmed, responds slowly or fails
5. More requests pile up waiting
6. System cascades into failure

```
Time 0:    Cache expires
Time 0.1s: Request 1 checks cache → miss → queries DB
Time 0.1s: Request 2 checks cache → miss → queries DB
Time 0.1s: Request 3 checks cache → miss → queries DB
...
Time 0.1s: Request 100 checks cache → miss → queries DB
Database: 100 identical queries simultaneously
```

### Solutions

**Locking (Mutex)**

Only one request fetches from database; others wait.

```python
def get_product_with_lock(product_id):
    key = f"product:{product_id}"
    lock_key = f"lock:{key}"
    
    cached = redis.get(key)
    if cached:
        return json.loads(cached)
    
    # Try to acquire lock
    if redis.setnx(lock_key, "1"):
        redis.expire(lock_key, 10)  # Lock timeout
        try:
            # Fetch from DB
            product = db.get_product(product_id)
            redis.setex(key, 3600, json.dumps(product))
            return product
        finally:
            redis.delete(lock_key)
    else:
        # Another request is fetching; wait and retry
        time.sleep(0.1)
        return get_product_with_lock(product_id)
```

**Probabilistic Early Expiration**

Randomly refresh cache before it expires.

```python
def get_with_early_refresh(key, ttl=3600, beta=1):
    cached = redis.get(key)
    if cached:
        data, expiry = json.loads(cached)
        
        # Calculate if we should refresh early
        now = time.time()
        time_to_expiry = expiry - now
        
        # Random early refresh: more likely as expiry approaches
        if random.random() < math.exp(-time_to_expiry / (ttl * beta)):
            # Trigger async refresh
            async_refresh(key)
        
        return data
    
    # Cache miss - normal fetch
    return fetch_and_cache(key, ttl)
```

**Stale-While-Revalidate**

Return stale data immediately while refreshing in background.

```python
def get_with_stale_refresh(key):
    cached = redis.get(key)
    if cached:
        data, expiry, stale_expiry = json.loads(cached)
        now = time.time()
        
        if now < expiry:
            # Fresh data
            return data
        elif now < stale_expiry:
            # Stale but usable - trigger background refresh
            trigger_background_refresh(key)
            return data
    
    # No data or too stale - must fetch
    return fetch_and_cache(key)
```

---

## Cache Eviction Policies

When cache is full, what gets removed?

### LRU (Least Recently Used)

Remove items not accessed for the longest time.

**Good for:** General-purpose caching, web sessions
**Bad for:** Scan-resistant workloads (batch job reads everything once, evicts hot data)

### LFU (Least Frequently Used)

Remove items accessed least often.

**Good for:** Stable hot data sets
**Bad for:** New items struggle to stay cached (no history)

### TTL-Based

Remove expired items first.

**Good for:** Time-sensitive data
**Bad for:** Workloads where recency doesn't correlate with value

### Redis Eviction Policies

```
maxmemory-policy options:
- noeviction: Return errors when memory full
- allkeys-lru: LRU across all keys
- volatile-lru: LRU only among keys with TTL
- allkeys-random: Random eviction
- volatile-random: Random among keys with TTL
- volatile-ttl: Evict keys with shortest TTL
```

**Production recommendation:** `allkeys-lru` for most cache workloads.

---

## Redis Fundamentals

### Data Types and Use Cases

**String:** Basic key-value, counters, serialized objects
```redis
SET user:123 "{\"name\":\"John\"}"
GET user:123
INCR page:views
```

**Hash:** Object with fields, partial updates
```redis
HSET user:123 name "John" email "john@example.com"
HGET user:123 name
HINCRBY user:123 login_count 1
```

**List:** Queues, recent items
```redis
LPUSH recent:products 456
LTRIM recent:products 0 99  # Keep only 100 items
```

**Set:** Unique collections, tags, relationships
```redis
SADD user:123:tags "premium" "verified"
SISMEMBER user:123:tags "premium"
```

**Sorted Set:** Leaderboards, time-series, rate limiting
```redis
ZADD leaderboard 1500 "player1" 1200 "player2"
ZRANGE leaderboard 0 9 WITHSCORES  # Top 10
```

### Redis is Single-Threaded

Redis processes commands sequentially on a single thread. This means:

**Pros:**
- No locking needed
- Operations are atomic
- Simple mental model

**Cons:**
- One slow command blocks everything
- Can't utilize multiple CPU cores for processing
- Large key operations (KEYS *, DEL with millions of members) are dangerous

**Production rule:** Never run `KEYS *` in production. Use `SCAN` instead.

---

## Distributed Caching Considerations

### Cache Consistency in Multi-Server Environments

```
┌─────────┐      ┌─────────┐
│ Server1 │      │ Server2 │
│ Cache A │      │ Cache A │
└────┬────┘      └────┬────┘
     │                │
     │  Different     │
     │  cache state!  │
     ▼                ▼
┌─────────────────────────┐
│       Database          │
└─────────────────────────┘
```

**Problem:** Each server has its own cache; invalidation doesn't propagate.

**Solutions:**

1. **Centralized cache** (Redis): All servers share one cache
2. **Pub/sub invalidation**: Broadcast invalidations to all servers
3. **Short TTLs**: Accept temporary inconsistency

### Redis Cluster vs Sentinel

**Sentinel:** High availability for single master
```
┌─────────────┐    Failover    ┌─────────────┐
│   Master    │───────────────▶│   Replica   │
└─────────────┘                └─────────────┘
       ▲
       │ Monitors
┌─────────────┐
│  Sentinel   │
└─────────────┘
```

**Cluster:** Horizontal scaling with sharding
```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Shard 1    │  │  Shard 2    │  │  Shard 3    │
│ keys 0-5460 │  │ 5461-10922  │  │ 10923-16383 │
└─────────────┘  └─────────────┘  └─────────────┘
```

---

## Failure Modes and Debugging

### Cache Returns Stale Data

**Symptoms:** Users see outdated information
**Causes:**
1. Invalidation logic missing a code path
2. Race condition: read before write completes
3. TTL too long for data volatility

**Debug steps:**
1. Check if invalidation is being called (add logging)
2. Check for multiple code paths that modify data
3. Verify cache key matches between read and invalidate

### Cache Slows Down System

**Symptoms:** Adding cache made things slower
**Causes:**
1. Cache hit rate too low (mostly misses)
2. Serialization overhead larger than DB query time
3. Network latency to cache server

**Debug steps:**
1. Measure hit rate: `hits / (hits + misses)`
2. Compare cache round-trip vs direct DB query
3. Check if caching data that's cheap to compute

### Redis Memory Full

**Symptoms:** Errors or unexpected evictions
**Causes:**
1. No TTL on keys (data accumulates forever)
2. Eviction policy not appropriate
3. Underprovisioned memory

**Debug steps:**
1. `INFO memory` - check memory usage
2. `DEBUG OBJECT key` - check key size
3. Find large keys: `redis-cli --bigkeys`

---

## Production Notes

### Cache Warming

Cold cache after deployment causes stampede. Solutions:

1. **Pre-warm cache:** Script that populates cache before traffic
2. **Gradual rollout:** Shift traffic slowly to new servers
3. **Persistent cache:** Redis RDB/AOF persistence survives restarts

### Monitoring

Essential metrics:
- **Hit rate:** Should be >90% for effective cache
- **Memory usage:** Alert before full
- **Evictions:** High evictions indicate undersized cache
- **Latency:** Redis p99 should be <1ms locally

### Security

Redis has no authentication by default. In production:
- Enable `requirepass`
- Bind to private network only
- Consider TLS for sensitive data
- Rename dangerous commands (`FLUSHALL`, `KEYS`, `CONFIG`)

---

## Quick Reference

### When to Choose What

| Caching Layer | Use Case |
|--------------|----------|
| In-memory (application) | Configuration, compiled templates |
| Local Redis/Memcached | Session data, frequent reads |
| Distributed Redis | Shared state across servers |
| CDN | Static assets, public API responses |
| Database query cache | Repeated identical queries |

### TTL Guidelines

| Data Type | Suggested TTL |
|-----------|---------------|
| User session | 24-48 hours |
| Product catalog | 5-15 minutes |
| Search results | 1-5 minutes |
| User preferences | 1 hour |
| Configuration | Until invalidated |

---

## Interview Signals

**Strong answer to "How do you handle cache invalidation?":**
"It depends on consistency requirements. For our product catalog, we use event-based invalidation triggered by Kafka events when products are updated, combined with a 5-minute TTL as a safety net. For user sessions, we only invalidate on explicit logout or password change. We monitor hit rates and staleness through custom metrics."

**Weak answer:**
"We set TTL to 1 hour" or "We just delete the cache key when data changes."

**Follow-up to expect:** "What happens if your invalidation message is lost?"
