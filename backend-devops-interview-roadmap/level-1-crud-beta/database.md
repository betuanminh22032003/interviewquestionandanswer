# Database Fundamentals

## The Problem This Solves

Every application needs to persist data. The database you choose determines your data model flexibility, query capabilities, scaling options, and operational complexity. There is no universally "best" database—only trade-offs appropriate for specific contexts.

## Why Beginners Misunderstand This

Beginners often choose databases based on:
- What the tutorial used
- What's "modern" or "trending"
- What they already know

None of these are engineering reasons. The right question is: "What are my access patterns, consistency requirements, and scaling needs?"

---

## SQL vs NoSQL: The Real Trade-offs

### SQL Databases (PostgreSQL, MySQL)

**What they actually provide:**
- ACID transactions (Atomicity, Consistency, Isolation, Durability)
- Complex queries with JOINs
- Strong schema enforcement
- Mature tooling and operational knowledge

**When to choose SQL:**
- Your data has relationships that you'll query across
- You need transactions that span multiple tables
- Data integrity is critical (financial systems, inventory)
- You don't know all your query patterns yet

**When SQL hurts:**
- Schema changes on large tables are painful
- Horizontal scaling requires significant architecture work
- Document-style data requires awkward JSON columns

### NoSQL Databases (MongoDB, DynamoDB)

**What they actually provide:**
- Flexible schemas (or no schema)
- Horizontal scaling as a first-class feature
- Optimized for specific access patterns

**When to choose NoSQL:**
- Your data is document-shaped (user profiles, product catalogs)
- You know your access patterns upfront
- You need to scale writes horizontally
- Schema flexibility matters more than query flexibility

**When NoSQL hurts:**
- Ad-hoc queries across relationships
- Transactions spanning multiple documents (MongoDB added this, but it's not the strength)
- You're using it just to avoid schema design

---

## The Access Pattern Question

Before choosing a database, answer these questions:

1. **Read/Write ratio**: Are you read-heavy or write-heavy?
2. **Query patterns**: Do you query by primary key, or do you need complex filters?
3. **Relationships**: Do you need to join data from multiple entities?
4. **Consistency**: Can you tolerate eventual consistency, or do you need strong consistency?
5. **Scale**: What's your expected data volume and request rate?

### Example: E-commerce Product Catalog

```
Access patterns:
- Get product by ID (very frequent)
- Search products by category + filters (frequent)
- Get product reviews (frequent)
- Update product price (infrequent)
- Add new product (rare)

Analysis:
- Read-heavy workload
- Need flexible filtering
- Reviews are one-to-many relationship
- Products have varying attributes (shirts vs electronics)

Decision factors:
- SQL: Better for complex search queries, relationships
- NoSQL: Better for varying product attributes, read scaling

Reality: Many e-commerce systems use BOTH
- PostgreSQL for orders, inventory (transactions matter)
- Elasticsearch for product search (optimized for this)
- Redis for session data and caching
```

---

## Understanding Indexes

### What Indexes Actually Do

An index is a data structure that trades write performance and storage for read performance. Without an index, the database scans every row (full table scan). With an index, it jumps to relevant rows.

```
Without index: O(n) - scan all rows
With B-tree index: O(log n) - tree traversal
```

### Index Trade-offs

```
┌─────────────────┬───────────────────┬──────────────────┐
│                 │  Without Index    │   With Index     │
├─────────────────┼───────────────────┼──────────────────┤
│ SELECT by column│  Slow (full scan) │  Fast (lookup)   │
│ INSERT          │  Fast             │  Slower (update) │
│ UPDATE column   │  N/A              │  Slower (reindex)│
│ Storage         │  None             │  Additional      │
└─────────────────┴───────────────────┴──────────────────┘
```

### When NOT to Index

- Columns with low cardinality (boolean flags, status enums with few values)
- Tables with more writes than reads
- Columns rarely used in WHERE clauses
- Small tables where full scan is fast enough

### Index Types

**B-tree (default)**: Good for equality and range queries
```sql
-- B-tree works well for:
WHERE email = 'user@example.com'
WHERE created_at > '2024-01-01'
WHERE price BETWEEN 10 AND 50
```

**Hash**: Only equality, but faster
```sql
-- Hash index (PostgreSQL):
CREATE INDEX idx_email_hash ON users USING hash (email);
-- Only works for: WHERE email = 'value'
-- Does NOT work for: WHERE email LIKE 'value%'
```

**GIN (Generalized Inverted Index)**: For array/JSON/full-text
```sql
-- GIN for array contains:
CREATE INDEX idx_tags ON products USING gin (tags);
WHERE tags @> ARRAY['electronics']
```

---

## ACID Explained Practically

### Atomicity
All operations in a transaction succeed or all fail. No partial state.

```sql
-- Transfer money: both must succeed or neither
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- If either fails, both are rolled back
```

**Failure scenario**: Without atomicity, a crash between the two UPDATEs leaves money deducted but not credited.

### Consistency
Database moves from one valid state to another. Constraints are enforced.

```sql
-- Constraint prevents invalid state
ALTER TABLE accounts ADD CONSTRAINT positive_balance CHECK (balance >= 0);
-- Now the transfer fails if it would make balance negative
```

### Isolation
Concurrent transactions don't interfere with each other.

**Isolation levels** (from least to most strict):

| Level | Dirty Reads | Non-repeatable Reads | Phantom Reads |
|-------|-------------|---------------------|---------------|
| Read Uncommitted | Yes | Yes | Yes |
| Read Committed | No | Yes | Yes |
| Repeatable Read | No | No | Yes |
| Serializable | No | No | No |

**Production reality**: Most applications use Read Committed (PostgreSQL default). Serializable is safest but slowest.

### Durability
Committed transactions survive crashes.

**How it works**: Write-ahead logging (WAL). Changes are written to a log before being applied to data files. On crash recovery, the log is replayed.

---

## Connection Pooling

### The Problem

Database connections are expensive:
- TCP handshake
- Authentication
- Memory allocation on database server

Creating a new connection per request doesn't scale.

### The Solution

Connection pool maintains pre-established connections:

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   App       │────▶│  Pool        │────▶│  Database    │
│  (requests) │     │  (10 conns)  │     │  (10 conns)  │
└─────────────┘     └──────────────┘     └──────────────┘

Request 1 ──▶ Gets conn from pool ──▶ Returns conn to pool
Request 2 ──▶ Gets conn from pool ──▶ Returns conn to pool
```

### Pool Sizing

**Too small**: Requests wait for connections, increased latency
**Too large**: Database overwhelmed with connections, OOM

**Rule of thumb**: `connections = (core_count * 2) + effective_spindle_count`

For most applications with SSDs: Start with `(CPU cores * 2) + 1`

### Common Pooling Tools

- **PgBouncer**: External pooler for PostgreSQL
- **HikariCP**: Java connection pool library
- **SQLAlchemy pool**: Python built-in pooling

---

## Practical Schema Design

### Normalization: When and When Not

**Normalization** reduces data redundancy through table decomposition.

**When to normalize:**
- Data integrity is critical
- Storage is expensive
- Write operations are frequent
- Reporting/analytics queries need flexibility

**When to denormalize:**
- Read performance is critical
- Query patterns are known and fixed
- Data doesn't change often
- You're willing to manage consistency manually

### Example: User Orders

**Normalized:**
```sql
users (id, email, name)
addresses (id, user_id, street, city, country)
orders (id, user_id, shipping_address_id, total)
order_items (id, order_id, product_id, quantity, price)
products (id, name, description)
```

Pros: No data duplication, easy to update user address
Cons: Fetching an order requires multiple JOINs

**Denormalized for read performance:**
```sql
orders (
  id, 
  user_id, 
  user_email,           -- duplicated
  shipping_address,     -- JSON snapshot
  items,                -- JSON array with product details
  total
)
```

Pros: Single read gets everything
Cons: If user changes email, old orders still show old email (might be desired!)

---

## Transactions in Practice

### When You Need Transactions

1. **Multiple related writes**: Order creation (order + items + inventory update)
2. **Read-then-write**: Check balance, then deduct
3. **Consistent reads**: Report generation across multiple tables

### Transaction Pitfalls

**Long transactions:**
```sql
BEGIN;
SELECT * FROM products WHERE id = 1 FOR UPDATE;
-- User goes to lunch...
-- This row is locked for hours
COMMIT;
```

**Deadlocks:**
```
Transaction A: Lock row 1, then try to lock row 2
Transaction B: Lock row 2, then try to lock row 1
-- Both wait forever
```

Prevention: Always lock rows in consistent order.

---

## Production Notes

### Backup Strategy

- **Logical backups** (pg_dump): Human-readable, slower, good for small DBs
- **Physical backups** (pg_basebackup): Binary copy, faster, good for large DBs
- **Point-in-time recovery**: WAL archiving allows recovery to any moment

Test your backups. Untested backups don't exist.

### Monitoring Essentials

Must-watch metrics:
- Connection count (approaching max_connections?)
- Query duration (p99 latency)
- Replication lag (for read replicas)
- Disk space (databases fill up)
- Lock waits (transactions blocking each other)

### When Things Go Wrong

**Slow queries appearing suddenly:**
1. Check if statistics are stale: `ANALYZE table_name`
2. Check if indexes were dropped
3. Check if data volume changed significantly
4. Check if query plan changed

**Connection exhaustion:**
1. Application not returning connections to pool
2. Pool size too small for load
3. Long-running queries holding connections
4. Connection leaks (connections never closed)

---

## Quick Reference

### PostgreSQL vs MySQL

| Aspect | PostgreSQL | MySQL |
|--------|-----------|-------|
| JSON support | Excellent (JSONB) | Good (JSON) |
| Full-text search | Built-in | Requires setup |
| Replication | Streaming, logical | Binary log |
| Extensions | Very extensible | Limited |
| Default isolation | Read Committed | Repeatable Read |

### MongoDB vs DynamoDB

| Aspect | MongoDB | DynamoDB |
|--------|---------|----------|
| Query flexibility | High (ad-hoc queries) | Low (primary key focused) |
| Scaling | Sharding (manual) | Automatic |
| Transactions | Supported (v4+) | Supported |
| Operations | Self-managed or Atlas | Fully managed |
| Pricing | Infrastructure cost | Request-based |

---

## Interview Signals

**Strong answer to "Why PostgreSQL over MongoDB?":**
"For this project, we had complex queries joining user data with orders and inventory. PostgreSQL's strong relational model and ACID transactions across tables made sense. MongoDB would have required denormalization and manual consistency management that wasn't worth the trade-off for our read/write pattern."

**Weak answer:**
"PostgreSQL is more reliable" or "MongoDB is for unstructured data."

**Follow-up to expect:** "What would change your decision?"
