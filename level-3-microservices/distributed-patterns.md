# Distributed Systems Patterns

## The Reality of Distributed Systems

Distributed systems are fundamentally different from single-machine systems. What was a simple function call becomes a network request with failure modes that do not exist in local computation.

The fallacies of distributed computing:
1. The network is reliable
2. Latency is zero
3. Bandwidth is infinite
4. The network is secure
5. Topology doesn't change
6. There is one administrator
7. Transport cost is zero
8. The network is homogeneous

Every pattern in this document exists because these assumptions are false.

---

## CAP Theorem

### What It Actually Means

```
C - Consistency: Every read receives the most recent write
A - Availability: Every request receives a response (not necessarily the latest)
P - Partition Tolerance: System continues operating despite network partitions

You can't have all three. During a network partition, you must choose:
- CP: Refuse requests to maintain consistency (sacrificing availability)
- AP: Accept requests with potentially stale data (sacrificing consistency)

Note: P is not optional. Networks WILL partition. The real choice is C vs A.
```

### In Practice

```
CP Systems:
- Traditional RDBMS (PostgreSQL, MySQL)
- etcd, Consul (configuration stores)
- ZooKeeper (coordination)
When nodes can't communicate, some requests will fail.

AP Systems:
- Cassandra, DynamoDB (NoSQL databases)
- DNS
When nodes can't communicate, reads may return stale data.

Most real systems are configurable:
- Cassandra: QUORUM reads = more consistent, ONE reads = more available
- DynamoDB: strongly consistent reads available but higher latency
```

### PACELC Extension

```
During Partition: Choose between Availability and Consistency
Else (normal operation): Choose between Latency and Consistency

Example:
- PA/EL: Available during partition, low latency normally (Cassandra)
- PC/EC: Consistent always, higher latency (traditional RDBMS)

Most systems let you tune this per-operation.
```

---

## Distributed Transactions

### Why They're Hard

```
Local transaction:
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;  -- Atomic: both happen or neither

Distributed "transaction":
service_a.debit(account=1, amount=100)  -- Success
service_b.credit(account=2, amount=100) -- Fails!
-- Now account 1 is debited but account 2 never credited
-- Money disappeared!
```

### Two-Phase Commit (2PC)

```
Coordinator asks all participants to prepare.
If all say yes, coordinator tells all to commit.
If any says no, coordinator tells all to abort.

Phase 1 (Prepare):
Coordinator → Participant A: "Prepare to commit"
Coordinator → Participant B: "Prepare to commit"
Participant A → Coordinator: "Ready"
Participant B → Coordinator: "Ready"

Phase 2 (Commit):
Coordinator → Participant A: "Commit"
Coordinator → Participant B: "Commit"
```

**Problems with 2PC:**
```
1. Blocking: If coordinator fails after prepare, participants stuck waiting
2. Latency: Multiple round trips
3. Availability: Any participant failure blocks the transaction
4. Scalability: Doesn't work well across data centers

Use only when:
- Limited number of participants
- Same datacenter
- Transaction time is short
```

### Saga Pattern

```
Instead of distributed transaction, use sequence of local transactions.
Each step has a compensating action for rollback.

Forward flow:
1. Order Service: Create order (pending) ✓
2. Inventory Service: Reserve inventory ✓
3. Payment Service: Charge payment ✗ FAIL

Compensating transactions (reverse order):
3. Payment: Nothing to compensate (failed)
2. Inventory: Release reservation
1. Order: Cancel order

Result: System back to consistent state, no distributed lock.
```

**Saga Types:**

**Choreography (Event-Based):**
```
Order Service                 Inventory Service              Payment Service
     │                              │                              │
     │──OrderCreated──────────────▶│                              │
     │                              │──InventoryReserved─────────▶│
     │                              │                              │
     │                              │◀──PaymentFailed─────────────│
     │◀──InventoryReleased─────────│                              │
     │                              │                              │

Each service listens for events and reacts.
No central coordinator.
Harder to understand flow.
```

**Orchestration (Command-Based):**
```
                      Saga Orchestrator
                            │
                   ┌────────┴────────┐
                   │                 │
        ┌──────────▼─────┐   ┌───────▼───────┐   ┌───────────────┐
        │ Order Service  │   │Inventory Svc  │   │ Payment Svc   │
        └────────────────┘   └───────────────┘   └───────────────┘

Orchestrator:
1. Tell Order Service to create order
2. Tell Inventory Service to reserve
3. Tell Payment Service to charge
4. If any fails, send compensating commands
```

**Implementation Example:**
```python
class OrderSaga:
    def __init__(self, order_data):
        self.order_data = order_data
        self.steps_completed = []
    
    def execute(self):
        try:
            # Step 1: Create order
            order = order_service.create_order(self.order_data)
            self.steps_completed.append(('order', order.id))
            
            # Step 2: Reserve inventory
            reservation = inventory_service.reserve(
                order.items, 
                order.id
            )
            self.steps_completed.append(('inventory', reservation.id))
            
            # Step 3: Process payment
            payment = payment_service.charge(
                order.user_id, 
                order.total
            )
            self.steps_completed.append(('payment', payment.id))
            
            # Step 4: Confirm order
            order_service.confirm_order(order.id)
            
            return order
            
        except Exception as e:
            self.compensate()
            raise SagaFailedError(f"Order saga failed: {e}")
    
    def compensate(self):
        # Reverse order of completed steps
        for step_type, step_id in reversed(self.steps_completed):
            try:
                if step_type == 'payment':
                    payment_service.refund(step_id)
                elif step_type == 'inventory':
                    inventory_service.release(step_id)
                elif step_type == 'order':
                    order_service.cancel(step_id)
            except Exception as e:
                # Log but continue compensating
                logger.error(f"Compensation failed for {step_type}: {e}")
```

---

## Distributed Locks

### Why You Need Them

```
Without distributed lock:

Service Instance A:                    Service Instance B:
read value = 10                        read value = 10
calculate new = 10 + 5 = 15           calculate new = 10 + 3 = 13
write value = 15                       write value = 13

Expected: 10 + 5 + 3 = 18
Actual: 13 or 15 (lost update)
```

### Redis-Based Lock (Redlock Algorithm - Simplified)

```python
import redis
import time
import uuid

class DistributedLock:
    def __init__(self, redis_client, lock_name, ttl_seconds=10):
        self.redis = redis_client
        self.lock_name = f"lock:{lock_name}"
        self.ttl = ttl_seconds
        self.lock_value = None
    
    def acquire(self, timeout_seconds=30):
        self.lock_value = str(uuid.uuid4())
        deadline = time.time() + timeout_seconds
        
        while time.time() < deadline:
            # SET NX = only if not exists
            # EX = expiration in seconds
            acquired = self.redis.set(
                self.lock_name,
                self.lock_value,
                nx=True,
                ex=self.ttl
            )
            
            if acquired:
                return True
            
            time.sleep(0.1)  # Wait before retry
        
        return False
    
    def release(self):
        # Only release if we own the lock
        # Use Lua script for atomicity
        script = """
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
        """
        self.redis.eval(script, 1, self.lock_name, self.lock_value)
    
    def __enter__(self):
        if not self.acquire():
            raise LockAcquisitionError("Could not acquire lock")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.release()

# Usage
lock = DistributedLock(redis_client, "order-123-processing")
with lock:
    # Only one instance processes this order at a time
    process_order(order_id=123)
```

### Pitfalls of Distributed Locks

```
Problem 1: Clock Skew
Lock expires based on TTL, but clocks differ across nodes.
Service A thinks lock is valid, Redis thinks it expired.
Another service acquires "the same" lock.

Problem 2: Network Delays
Service A acquires lock
Service A starts work
Network hiccup - A can't reach Redis
Lock TTL expires
Service B acquires lock
Network recovers - A still thinks it has lock
Both A and B working in "critical section"

Problem 3: Long GC Pauses
Same as network delays - process paused, lock expires.

Mitigations:
- Use fencing tokens (increment counter on each lock acquisition)
- Design operations to be idempotent
- Keep TTL short, refresh while holding lock
- Accept that distributed locks are advisory, not guarantees
```

### When to Avoid Distributed Locks

```
Alternative 1: Idempotent operations
Instead of locking to prevent duplicate processing,
design operations so running twice is safe.

Alternative 2: Single-writer principle
Route all writes for an entity to a single service instance.
Use consistent hashing or partition key.

Alternative 3: Optimistic concurrency
Include version number, reject stale updates.

Alternative 4: Queue-based processing
Queue messages, single consumer per queue.
Queue broker handles ordering and deduplication.
```

---

## Event Sourcing

### What It Is

```
Traditional: Store current state
Event Sourcing: Store sequence of events that led to current state

Traditional database:
┌─────────────────────────────────┐
│ Account: 123                     │
│ Balance: $150                    │
│ Last Updated: 2024-01-15         │
└─────────────────────────────────┘

Event store:
┌─────────────────────────────────┐
│ 2024-01-01: AccountOpened($0)   │
│ 2024-01-05: Deposited($200)     │
│ 2024-01-10: Withdrawn($50)      │
│ 2024-01-15: Deposited($100)     │
│ 2024-01-15: Withdrawn($100)     │
│ Current state: $150             │
└─────────────────────────────────┘
```

### Benefits

```
1. Complete Audit Trail
   Every change is recorded with timestamp and actor.
   "How did we get to this state?"

2. Temporal Queries
   "What was the balance on January 10?"
   Replay events up to that point.

3. Debugging
   Reproduce issues by replaying events.
   "What events led to this bug?"

4. Event Replay
   Fix bugs, replay events with correct logic.
   Build new read models from existing events.

5. Decoupling
   Services react to events asynchronously.
   No direct service-to-service calls.
```

### Implementation Pattern

```python
# Event definitions
@dataclass
class AccountOpened:
    account_id: str
    initial_balance: Decimal
    timestamp: datetime

@dataclass
class MoneyDeposited:
    account_id: str
    amount: Decimal
    timestamp: datetime

@dataclass
class MoneyWithdrawn:
    account_id: str
    amount: Decimal
    timestamp: datetime

# Aggregate
class Account:
    def __init__(self, account_id):
        self.account_id = account_id
        self.balance = Decimal('0')
        self.version = 0
        self.pending_events = []
    
    # Commands (intent to change)
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        
        event = MoneyDeposited(
            account_id=self.account_id,
            amount=amount,
            timestamp=datetime.now()
        )
        self._apply(event)
        self.pending_events.append(event)
    
    def withdraw(self, amount):
        if amount > self.balance:
            raise InsufficientFundsError()
        
        event = MoneyWithdrawn(
            account_id=self.account_id,
            amount=amount,
            timestamp=datetime.now()
        )
        self._apply(event)
        self.pending_events.append(event)
    
    # Event handlers (apply state changes)
    def _apply(self, event):
        if isinstance(event, AccountOpened):
            self.balance = event.initial_balance
        elif isinstance(event, MoneyDeposited):
            self.balance += event.amount
        elif isinstance(event, MoneyWithdrawn):
            self.balance -= event.amount
        
        self.version += 1
    
    # Rebuild from events
    @classmethod
    def from_events(cls, account_id, events):
        account = cls(account_id)
        for event in events:
            account._apply(event)
        return account

# Repository
class AccountRepository:
    def __init__(self, event_store):
        self.event_store = event_store
    
    def get(self, account_id):
        events = self.event_store.get_events(account_id)
        return Account.from_events(account_id, events)
    
    def save(self, account):
        self.event_store.append_events(
            account.account_id,
            account.pending_events,
            expected_version=account.version - len(account.pending_events)
        )
        account.pending_events = []
```

### CQRS (Command Query Responsibility Segregation)

```
Often paired with Event Sourcing.
Separate write model (commands) from read model (queries).

Write Model:                Read Model:
Events →                    Materialized views
  - AccountOpened           - Account summary
  - MoneyDeposited          - Transaction history
  - MoneyWithdrawn          - Balance reports

┌──────────────────┐        ┌──────────────────┐
│   Command Side   │        │   Query Side     │
│                  │        │                  │
│  Domain Model    │        │  Read Models     │
│  Event Store     │        │  (Denormalized)  │
└────────┬─────────┘        └────────▲─────────┘
         │                           │
         │         Events            │
         └───────────────────────────┘
                   │
                   ▼
            Event Projector
         (Builds read models)
```

### When NOT to Use Event Sourcing

```
Overhead:
- More storage (events accumulate)
- Complexity in rebuilding state
- Eventual consistency challenges
- Learning curve

Avoid when:
- Simple CRUD application
- Don't need audit trail
- Team unfamiliar with pattern
- Short-lived data

Consider when:
- Compliance/audit requirements
- Complex domain with business rules
- Need temporal queries
- Multiple views of same data
```

---

## Exactly-Once Semantics (Why It's Impossible)

### The Two Generals Problem

```
Two armies need to attack at the same time.
They communicate via messengers who might be captured.

General A sends: "Attack at dawn"
  - Message could be lost
  - General A doesn't know if B received it

General B receives, sends acknowledgment
  - ACK could be lost
  - General B doesn't know if A knows B will attack

General A receives ACK, sends ACK of ACK
  - This ACK could also be lost
  - Infinite regress

No finite number of messages can guarantee both know
the other received the message.
```

### In Distributed Systems

```
Producer → Queue → Consumer

Exactly-once would mean:
- Every message processed exactly once
- Even with failures and retries

Reality:
At-least-once: Message may be delivered multiple times
At-most-once: Message may be lost

"Exactly-once" in practice means:
At-least-once delivery + Idempotent processing

Kafka "exactly-once" semantics:
- Producer: Idempotent writes (deduplicate by sequence number)
- Consumer: Transaction with offset commit
- Still requires idempotent consumer processing
```

### Practical "Exactly-Once"

```python
def process_message(message):
    message_id = message.id
    
    # Check if already processed
    if db.query("SELECT 1 FROM processed_messages WHERE id = ?", message_id):
        return  # Already processed, skip
    
    # Begin transaction
    with db.transaction():
        # Process the message
        result = do_business_logic(message.body)
        
        # Record that we processed it
        db.execute(
            "INSERT INTO processed_messages (id, processed_at) VALUES (?, ?)",
            message_id, datetime.now()
        )
    
    # Message was processed exactly once
    # (Or we'll retry and skip because it's in processed_messages)
```

---

## Consistency Patterns

### Strong Consistency

```
After a write completes, all subsequent reads see that write.
All nodes see the same data at the same time.

Implementation:
- Single-leader replication with synchronous replication
- Consensus protocols (Paxos, Raft)

Trade-offs:
- Higher latency (must wait for all nodes)
- Lower availability (can't write if nodes unavailable)
- Doesn't scale geographically

Use when:
- Financial transactions
- Inventory counts
- User authentication state
```

### Eventual Consistency

```
Given no new writes, all reads will eventually return the last written value.
Nodes may temporarily see different values.

Implementation:
- Asynchronous replication
- Gossip protocols

Trade-offs:
- Lower latency
- Higher availability
- May read stale data
- Complex conflict resolution

Use when:
- Social media feeds
- Product catalog (non-critical)
- Analytics/reporting
```

### Causal Consistency

```
Operations that are causally related are seen in the same order by all nodes.
Concurrent operations may be seen in different orders.

Example:
User A posts: "I got the job!"
User B comments: "Congratulations!"

Causal consistency ensures:
- Everyone sees the post before the comment
- But concurrent comments on different posts can be reordered

Implementation:
- Vector clocks
- Lamport timestamps
```

### Read Your Own Writes

```
After a user writes data, they always see their own write in subsequent reads.
Other users may see stale data.

Implementation:
- Read from leader after write
- Track user's latest write timestamp, ensure read is after that
- Sticky sessions (user always hits same replica)

Example:
User updates profile photo
User immediately sees new photo (read from leader or cached)
Other users may see old photo briefly (eventual consistency)
```

---

## Summary

**Distributed Transactions:**
- 2PC: Simple but blocking and slow
- Sagas: Eventual consistency with compensating transactions
- Design for eventual consistency when possible

**Distributed Locks:**
- Use Redis or ZooKeeper
- Understand limitations (clock skew, network partitions)
- Prefer alternatives when possible (idempotency, optimistic concurrency)

**Event Sourcing:**
- Store events, not just current state
- Great for audit, temporal queries, debugging
- Significant complexity overhead

**Consistency:**
- Strong: Correct but slow
- Eventual: Fast but complex
- Choose based on business requirements, not technical preference

**Key Principle:**
Design for failure. Assume the network will partition, services will crash, and messages will be lost or duplicated. Build systems that remain correct despite these failures.
