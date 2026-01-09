# Database Optimization

## The Problem This Solves

Databases become bottlenecks as data grows and traffic increases. Understanding how databases execute queries, how indexes work, and where performance problems hide is essential for building systems that scale.

## Why Beginners Misunderstand This

Beginners think database optimization means "add indexes." They don't understand:

- Indexes have costs (write overhead, storage, maintenance)
- The query planner makes decisions that might surprise you
- Sometimes the best optimization is changing the query, not the schema
- Over-indexing can be worse than under-indexing

---

## Understanding Query Execution

### How a Query Runs

```
┌─────────────────────────────────────────────────────────┐
│                    Query: SELECT * FROM users           │
│                    WHERE email = 'john@example.com'     │
└─────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────┐
│                      PARSER                              │
│            Parse SQL into internal representation        │
└─────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────┐
│                      PLANNER                             │
│    Consider possible execution strategies                │
│    - Sequential scan: read all rows                      │
│    - Index scan: use index on email                      │
│    - Bitmap scan: combine multiple indexes               │
│    Choose lowest estimated cost                          │
└─────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────┐
│                      EXECUTOR                            │
│            Execute the chosen plan                       │
└─────────────────────────────────────────────────────────┘
```

### EXPLAIN: Your Most Important Tool

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'john@example.com';
```

**EXPLAIN:** Shows what the planner will do
**EXPLAIN ANALYZE:** Actually runs the query and shows real timings

```
                                                          QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------
 Index Scan using idx_users_email on users  (cost=0.43..8.45 rows=1 width=64) (actual time=0.042..0.044 rows=1 loops=1)
   Index Cond: (email = 'john@example.com'::text)
 Planning Time: 0.152 ms
 Execution Time: 0.071 ms
```

**Reading EXPLAIN Output:**

| Component | Meaning |
|-----------|---------|
| Index Scan | Used index (good) vs. Seq Scan (might be bad) |
| cost=0.43..8.45 | Estimated startup..total cost (arbitrary units) |
| rows=1 | Estimated rows returned |
| actual time=0.042..0.044 | Real time in milliseconds |
| loops=1 | How many times this node executed |

### Sequential Scan vs. Index Scan

**Sequential Scan (Seq Scan):**
```sql
EXPLAIN SELECT * FROM users WHERE status = 'active';

Seq Scan on users  (cost=0.00..1834.00 rows=90000 width=64)
  Filter: (status = 'active'::text)
```

Reads every row in the table. Not always bad:
- Small tables (scanning 100 rows is fast)
- Returning large percentage of table (index overhead not worth it)
- No suitable index exists

**Index Scan:**
```sql
EXPLAIN SELECT * FROM users WHERE id = 12345;

Index Scan using users_pkey on users  (cost=0.43..8.45 rows=1 width=64)
  Index Cond: (id = 12345)
```

Uses index to find rows directly. Usually better for selective queries.

**Bitmap Index Scan:**
```sql
EXPLAIN SELECT * FROM users WHERE city = 'NYC' AND age > 25;

Bitmap Heap Scan on users  (cost=12.45..456.78 rows=123 width=64)
  Recheck Cond: ((city = 'NYC'::text) AND (age > 25))
  ->  BitmapAnd  (cost=12.45..12.45 rows=123 width=0)
        ->  Bitmap Index Scan on idx_users_city  (cost=0.00..5.12 rows=500 width=0)
        ->  Bitmap Index Scan on idx_users_age  (cost=0.00..7.25 rows=1000 width=0)
```

Combines multiple indexes by building bitmaps of matching rows.

---

## Index Design Principles

### How B-tree Indexes Work

```
B-tree for column "email":

                    [M]
                   /   \
            [D-H]       [P-T]
           /  |  \     /  |  \
        [A-C][E-G][I-L][N-O][Q-S][U-Z]
             │
             ▼
        Leaf nodes contain pointers to actual rows
```

**Index lookup:** O(log n) - tree traversal
**Sequential scan:** O(n) - read everything

### When Indexes Help

```sql
-- Equality conditions
WHERE email = 'john@example.com'    -- Uses index on email

-- Range conditions
WHERE created_at > '2024-01-01'     -- Uses index on created_at

-- Prefix patterns
WHERE name LIKE 'John%'             -- Uses index on name

-- Sorting
ORDER BY created_at DESC            -- Uses index to avoid sort

-- Multiple conditions (composite index)
WHERE user_id = 123 AND status = 'active'  -- Uses index on (user_id, status)
```

### When Indexes DON'T Help

```sql
-- Functions on indexed column
WHERE LOWER(email) = 'john@example.com'  -- Index on email NOT used
-- Fix: Create expression index: CREATE INDEX ON users (LOWER(email))

-- Suffix patterns
WHERE name LIKE '%smith'             -- Cannot use index
-- Fix: Reverse string index or full-text search

-- NOT conditions
WHERE status != 'deleted'            -- Usually seq scan

-- OR conditions (sometimes)
WHERE email = 'a@b.com' OR phone = '123'  -- May not use indexes
-- Fix: UNION of two queries with different indexes

-- Low selectivity
WHERE is_active = true               -- If 90% are active, seq scan is faster
```

### Composite Index Column Order

```sql
-- Index on (user_id, created_at)

-- USES INDEX:
WHERE user_id = 123                              -- Uses leftmost column
WHERE user_id = 123 AND created_at > '2024-01-01' -- Uses both
WHERE user_id = 123 ORDER BY created_at           -- Scan + ordered

-- DOES NOT USE INDEX:
WHERE created_at > '2024-01-01'                   -- Skips leftmost column
ORDER BY created_at                               -- Not leftmost

-- Rule: Leftmost prefix principle
-- Index (A, B, C) supports queries on: A, (A,B), (A,B,C)
-- Does NOT support: B, C, (B,C)
```

### Covering Indexes

```sql
-- Query needs: user_id, email, name
SELECT email, name FROM users WHERE user_id = 123;

-- Regular index on user_id:
-- 1. Use index to find row pointer
-- 2. Go to table to fetch email, name (random I/O)

-- Covering index:
CREATE INDEX idx_users_covering ON users (user_id) INCLUDE (email, name);

-- Now:
-- 1. Use index to find row pointer
-- 2. email and name are IN the index, no table access needed
-- Called "Index Only Scan" in PostgreSQL
```

---

## Common Performance Problems

### Problem 1: N+1 Queries

```python
# Bad: N+1 queries
users = db.query("SELECT * FROM users LIMIT 100")
for user in users:
    orders = db.query(f"SELECT * FROM orders WHERE user_id = {user.id}")
    # 1 query for users + 100 queries for orders = 101 queries
```

```python
# Good: Single query with JOIN
results = db.query("""
    SELECT u.*, o.*
    FROM users u
    LEFT JOIN orders o ON o.user_id = u.id
    LIMIT 100
""")
# 1 query total
```

```python
# Alternative: Batch loading
users = db.query("SELECT * FROM users LIMIT 100")
user_ids = [u.id for u in users]
orders = db.query(f"SELECT * FROM orders WHERE user_id IN ({','.join(user_ids)})")
# 2 queries total
```

### Problem 2: Missing Index

```sql
-- Slow: Sequential scan on 10M rows
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_email = 'john@example.com';

Seq Scan on orders  (cost=0.00..234567.00 rows=10 width=128) (actual time=1523.456..1523.567 rows=5 loops=1)
  Filter: (customer_email = 'john@example.com'::text)
  Rows Removed by Filter: 9999995
Planning Time: 0.152 ms
Execution Time: 1523.892 ms  -- 1.5 seconds!
```

```sql
-- Fix: Add index
CREATE INDEX idx_orders_customer_email ON orders(customer_email);

-- Fast: Index scan
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_email = 'john@example.com';

Index Scan using idx_orders_customer_email on orders  (cost=0.43..24.53 rows=10 width=128) (actual time=0.034..0.045 rows=5 loops=1)
  Index Cond: (customer_email = 'john@example.com'::text)
Planning Time: 0.267 ms
Execution Time: 0.078 ms  -- 0.08 milliseconds!
```

### Problem 3: Index Exists But Not Used

**Scenario: Planner chooses wrong plan**

```sql
-- You have index on status, but planner uses seq scan
EXPLAIN SELECT * FROM users WHERE status = 'active';

Seq Scan on users  (cost=0.00..1834.00 rows=90000 width=64)
```

**Why this happens:**
1. Statistics are stale
2. Most rows match (low selectivity)
3. Table is small enough that seq scan is faster

**Fix 1: Update statistics**
```sql
ANALYZE users;
-- Now re-run query
```

**Fix 2: Accept that seq scan is correct**
If 90% of users are 'active', index overhead isn't worth it.

### Problem 4: Locking and Contention

```sql
-- Long-running transaction holds lock
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- ... goes to lunch, transaction still open ...

-- Other queries on same row are blocked:
UPDATE accounts SET balance = balance + 50 WHERE id = 1;  -- WAITS
```

**Detecting lock issues:**
```sql
-- PostgreSQL: View blocked queries
SELECT blocked_locks.pid AS blocked_pid,
       blocking_locks.pid AS blocking_pid,
       blocked_activity.query AS blocked_query
FROM pg_locks blocked_locks
JOIN pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype
JOIN pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
WHERE blocked_locks.granted = false;
```

### Problem 5: Large Offset Pagination

```sql
-- Slow: Database skips 10000 rows
SELECT * FROM products ORDER BY id LIMIT 20 OFFSET 10000;
-- Scans 10020 rows, returns 20

-- Fix 1: Cursor-based pagination
SELECT * FROM products WHERE id > 10000 ORDER BY id LIMIT 20;
-- Uses index, fast regardless of offset

-- Fix 2: Deferred join
SELECT p.* FROM products p
JOIN (SELECT id FROM products ORDER BY id LIMIT 20 OFFSET 10000) AS sub
ON p.id = sub.id;
-- Offset on small index-only query, then join for full data
```

---

## Query Optimization Techniques

### Technique 1: Avoid SELECT *

```sql
-- Bad: Fetches all columns, more data transfer
SELECT * FROM users WHERE id = 123;

-- Good: Only what you need
SELECT id, name, email FROM users WHERE id = 123;

-- Even better with covering index:
-- Index on (id) INCLUDE (name, email) -> Index Only Scan
```

### Technique 2: Limit Early

```sql
-- Bad: Sorts all matching rows, then limits
SELECT * FROM orders WHERE status = 'pending' ORDER BY created_at LIMIT 10;
-- If 1M pending orders, sorts all 1M first

-- Better: Index supports the ORDER BY
CREATE INDEX idx_orders_status_created ON orders(status, created_at);
-- Now: Uses index scan, stops after 10 rows
```

### Technique 3: Use EXISTS Instead of COUNT

```sql
-- Bad: Counts all matching rows
SELECT CASE WHEN COUNT(*) > 0 THEN true ELSE false END
FROM orders WHERE user_id = 123;

-- Good: Stops at first match
SELECT EXISTS(SELECT 1 FROM orders WHERE user_id = 123);
```

### Technique 4: Batch Operations

```sql
-- Bad: 1000 separate inserts
INSERT INTO logs (message) VALUES ('msg1');
INSERT INTO logs (message) VALUES ('msg2');
-- ...

-- Good: Single multi-row insert
INSERT INTO logs (message) VALUES ('msg1'), ('msg2'), ('msg3'), ...;

-- Even better: COPY for bulk loading
COPY logs (message) FROM '/path/to/data.csv' CSV;
```

### Technique 5: Denormalization (When Appropriate)

```
Normalized: Query requires 4 JOINs
users → orders → order_items → products

If this query runs 1000x/second and JOINs are slow:

Denormalized: Store frequently-accessed data together
orders table includes: user_name, user_email (copied at order time)

Trade-off:
- Faster reads (no JOIN)
- More storage
- Must update copies when source changes (or accept stale)
- Works well for: historical data that shouldn't change (order as placed)
```

---

## Database Connection Management

### Connection Pool Sizing

```
Too few connections: Requests queue, latency increases
Too many connections: Database overwhelmed, context switching overhead

Rule of thumb: connections = (core_count * 2) + effective_spindle_count
For SSDs: connections = (CPU cores * 2)

Example: 4 core database server
Optimal pool size ≈ 8-10 connections

But 10 app servers × 10 connections each = 100 connections
Solution: Connection pooler (PgBouncer) between apps and database
```

### Connection Pool Configuration

```python
# SQLAlchemy example
engine = create_engine(
    "postgresql://user:pass@localhost/db",
    pool_size=5,           # Maintained connections
    max_overflow=10,       # Additional connections under load
    pool_timeout=30,       # Seconds to wait for available connection
    pool_recycle=1800,     # Recycle connections after 30 minutes
    pool_pre_ping=True,    # Verify connection is alive before using
)
```

### Connection Leak Detection

```python
# Symptom: "QueuePool limit reached" errors

# Common causes:
# 1. Not closing connections
conn = engine.connect()
# ... use conn ...
# forgot conn.close()!

# 2. Exceptions before close
conn = engine.connect()
result = conn.execute(query)  # Throws exception
conn.close()  # Never reached!

# Fix: Use context managers
with engine.connect() as conn:
    result = conn.execute(query)
# Connection automatically returned to pool
```

---

## Replication and Read Scaling

### Primary-Replica Architecture

```
                    Writes
                      │
                      ▼
              ┌──────────────┐
              │   Primary    │
              │   (writes)   │
              └──────────────┘
                      │
            Replication (async)
           ┌──────────┴──────────┐
           ▼                     ▼
    ┌──────────────┐      ┌──────────────┐
    │   Replica 1  │      │   Replica 2  │
    │   (reads)    │      │   (reads)    │
    └──────────────┘      └──────────────┘
```

**Replication Lag:**
```
Writes go to primary → replicated to replicas
This takes time (milliseconds to seconds)

Problem: Write to primary, immediately read from replica
Read might return stale data (data not yet replicated)

Solutions:
1. Read from primary for critical reads after writes
2. Wait for replication confirmation
3. Accept eventual consistency for non-critical reads
4. Use synchronous replication (slower writes)
```

### Query Routing

```python
def get_user(user_id, read_preference='replica'):
    if read_preference == 'primary':
        return primary_db.query(f"SELECT * FROM users WHERE id = {user_id}")
    else:
        return replica_db.query(f"SELECT * FROM users WHERE id = {user_id}")

def update_user(user_id, data):
    primary_db.execute(f"UPDATE users SET ... WHERE id = {user_id}")
    # After write, read from primary for a few seconds
    cache.set(f"read_primary:{user_id}", "1", ttl=5)

def get_user_smart(user_id):
    if cache.get(f"read_primary:{user_id}"):
        return get_user(user_id, read_preference='primary')
    return get_user(user_id, read_preference='replica')
```

---

## Monitoring Database Performance

### Key Metrics to Track

```
Query Performance:
- Query duration (p50, p95, p99)
- Slow query count
- Query throughput (queries/second)

Connection Health:
- Active connections
- Idle connections
- Connection wait time

Resource Utilization:
- CPU usage
- Memory usage (shared_buffers, effective_cache_size)
- Disk I/O (reads, writes, IOPS)
- Disk space

Replication:
- Replication lag
- Replication slot size
```

### PostgreSQL System Views

```sql
-- Currently running queries
SELECT pid, now() - query_start AS duration, query, state
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;

-- Index usage statistics
SELECT relname, indexrelname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Table statistics
SELECT relname, seq_scan, idx_scan, n_tup_ins, n_tup_upd, n_tup_del
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;

-- Cache hit ratio (should be > 99%)
SELECT 
    sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) AS cache_hit_ratio
FROM pg_statio_user_tables;
```

---

## Production Notes

### Index Maintenance

```sql
-- Bloated indexes (frequent updates/deletes)
-- Check index bloat
SELECT 
    schemaname || '.' || tablename AS table,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;

-- Rebuild bloated index (blocking)
REINDEX INDEX idx_name;

-- Rebuild without blocking (PostgreSQL 12+)
REINDEX INDEX CONCURRENTLY idx_name;
```

### Vacuum and Autovacuum

```
PostgreSQL uses MVCC: Old row versions kept for transactions
VACUUM cleans up dead rows

Autovacuum runs automatically, but:
- May not keep up with high-write tables
- May run at inconvenient times

Monitor:
- Dead tuple count
- Last vacuum time
- Table bloat
```

```sql
-- Check autovacuum status
SELECT relname, n_dead_tup, last_vacuum, last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Manual vacuum if needed
VACUUM (VERBOSE) tablename;
```

### Schema Changes on Large Tables

```sql
-- Adding column with default: SLOW on old PostgreSQL (rewrites table)
ALTER TABLE users ADD COLUMN active boolean DEFAULT true;
-- PostgreSQL 11+: Fast (default stored in catalog)

-- Adding NOT NULL column: Requires default or must be nullable first
ALTER TABLE users ADD COLUMN nickname varchar(50);  -- nullable
UPDATE users SET nickname = name;  -- in batches
ALTER TABLE users ALTER COLUMN nickname SET NOT NULL;

-- Creating index on large table: Use CONCURRENTLY
CREATE INDEX CONCURRENTLY idx_name ON table(column);
```

---

## Interview Signals

**Strong answer to "This query is slow, how would you optimize it?":**

"First, I'd look at the EXPLAIN ANALYZE output to understand what the query planner is doing. I'm looking for sequential scans on large tables, high row estimates vs. actual rows (suggests stale statistics), and nested loops with large row counts.

If I see a seq scan where I expect an index scan, I'd check if an appropriate index exists, if statistics are up to date (run ANALYZE), or if the query is written in a way that prevents index usage (like functions on indexed columns).

I'd also consider whether the query itself can be rewritten—sometimes a query restructure or adding a LIMIT early can help more than adding indexes.

After any change, I'd measure again to confirm improvement and watch for regressions on other queries that might use the same tables."

**Weak answer:**
"I would add an index" without explaining which index, why, or how to verify it helps.

**Follow-up to expect:** "You added an index but the query is still slow. What next?"
