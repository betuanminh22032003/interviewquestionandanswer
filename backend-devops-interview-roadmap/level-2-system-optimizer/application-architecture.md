# Application Architecture

## The Problem This Solves

As applications grow, unstructured code becomes unmaintainable. Changes break unexpected things. Testing becomes impossible. New team members can't understand the codebase. Architecture provides structure that manages complexity.

## Why Beginners Misunderstand This

Beginners either ignore architecture (everything in one file) or over-engineer it (enterprise patterns for a TODO app). Good architecture is contextual—it matches the complexity of the problem, the team size, and the expected growth.

---

## Layered Architecture

### The Basic Pattern

```
┌─────────────────────────────────────────────────────────┐
│                   Presentation Layer                     │
│          (Controllers, API endpoints, Views)             │
├─────────────────────────────────────────────────────────┤
│                   Business Layer                         │
│         (Services, Domain logic, Use cases)              │
├─────────────────────────────────────────────────────────┤
│                   Data Access Layer                      │
│         (Repositories, ORM, Database queries)            │
├─────────────────────────────────────────────────────────┤
│                   Infrastructure Layer                   │
│         (Database, External APIs, File system)           │
└─────────────────────────────────────────────────────────┘

Rule: Dependencies flow downward only
Presentation → Business → Data Access → Infrastructure
Never the reverse
```

### Why This Works

```python
# Without layers: Everything coupled together
@app.route('/users/<id>')
def get_user(id):
    # HTTP handling
    if not request.headers.get('Authorization'):
        return jsonify(error='Unauthorized'), 401
    
    # Database query
    conn = psycopg2.connect(DATABASE_URL)
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = %s", (id,))
    user = cursor.fetchone()
    
    # Business logic
    if user['status'] == 'deleted':
        return jsonify(error='User not found'), 404
    
    # Send notification (side effect)
    requests.post(ANALYTICS_URL, json={'event': 'user_viewed'})
    
    return jsonify(user)
```

Problems:
- Can't test business logic without HTTP context
- Database change requires modifying endpoint code
- Analytics failure could break user retrieval
- New developer doesn't know where to make changes

```python
# With layers: Clear separation

# Presentation Layer
@app.route('/users/<id>')
def get_user_endpoint(id):
    token = request.headers.get('Authorization')
    user = user_service.get_user(id, token)
    return jsonify(user_presenter.to_json(user))

# Business Layer
class UserService:
    def __init__(self, user_repo, auth_service, analytics):
        self.user_repo = user_repo
        self.auth_service = auth_service
        self.analytics = analytics
    
    def get_user(self, user_id, token):
        self.auth_service.verify_token(token)
        user = self.user_repo.find_by_id(user_id)
        if not user or user.is_deleted:
            raise UserNotFoundError(user_id)
        self.analytics.track('user_viewed', user_id)
        return user

# Data Access Layer
class UserRepository:
    def find_by_id(self, user_id):
        return db.session.query(User).filter_by(id=user_id).first()
```

Benefits:
- Test UserService with mock repository
- Change database without touching business logic
- Analytics is injected, easily mocked or disabled
- Clear boundaries for new developers

---

## Dependency Injection

### The Problem with Hard Dependencies

```python
class OrderService:
    def __init__(self):
        self.db = PostgresDatabase()  # Hard dependency
        self.payment = StripePayment()  # Hard dependency
        self.email = SendGridEmail()  # Hard dependency
    
    def create_order(self, order_data):
        # Uses all the hard-coded dependencies
        pass
```

Problems:
- Can't test without real Postgres, Stripe, SendGrid
- Can't switch payment provider without code change
- All classes tightly coupled

### Dependency Injection Solution

```python
class OrderService:
    def __init__(self, db, payment_gateway, email_service):
        self.db = db  # Injected
        self.payment = payment_gateway  # Injected
        self.email = email_service  # Injected
    
    def create_order(self, order_data):
        # Uses injected dependencies
        pass

# Production
order_service = OrderService(
    db=PostgresDatabase(),
    payment_gateway=StripePayment(),
    email_service=SendGridEmail()
)

# Testing
order_service = OrderService(
    db=InMemoryDatabase(),
    payment_gateway=MockPayment(),
    email_service=MockEmail()
)
```

### DI Container Example

```python
# Simple DI container
class Container:
    def __init__(self):
        self._services = {}
    
    def register(self, interface, implementation):
        self._services[interface] = implementation
    
    def get(self, interface):
        return self._services[interface]

# Registration
container = Container()
container.register('database', PostgresDatabase())
container.register('payment', StripePayment())
container.register('email', SendGridEmail())
container.register('order_service', OrderService(
    db=container.get('database'),
    payment_gateway=container.get('payment'),
    email_service=container.get('email')
))

# Usage
order_service = container.get('order_service')
```

---

## Domain-Driven Design Basics

### Entities vs Value Objects

**Entities:** Have identity, equality by ID
```python
class User:
    def __init__(self, id, name, email):
        self.id = id  # Identity
        self.name = name
        self.email = email
    
    def __eq__(self, other):
        return self.id == other.id  # Same ID = same user

# Two users with same name are NOT equal if different ID
user1 = User(1, "John", "john@example.com")
user2 = User(2, "John", "john@example.com")
user1 == user2  # False
```

**Value Objects:** No identity, equality by value
```python
class Money:
    def __init__(self, amount, currency):
        self.amount = amount
        self.currency = currency
    
    def __eq__(self, other):
        return self.amount == other.amount and self.currency == other.currency

# Two Money objects with same values ARE equal
price1 = Money(100, "USD")
price2 = Money(100, "USD")
price1 == price2  # True
```

### Aggregates

Group of entities treated as a single unit for data changes.

```
┌────────────────────────────────────────────┐
│               Order (Aggregate Root)        │
│  ┌──────────────────────────────────────┐  │
│  │            OrderLines                 │  │
│  │  - Line 1: Product A, qty 2          │  │
│  │  - Line 2: Product B, qty 1          │  │
│  └──────────────────────────────────────┘  │
│  ┌──────────────────────────────────────┐  │
│  │         ShippingAddress               │  │
│  │  - Street, City, Country             │  │
│  └──────────────────────────────────────┘  │
└────────────────────────────────────────────┘

Rules:
- External code can only reference aggregate root (Order)
- Changes to OrderLines go through Order methods
- Order ensures business invariants (e.g., can't ship empty order)
```

```python
class Order:
    def __init__(self, id, customer_id):
        self.id = id
        self.customer_id = customer_id
        self.lines = []
        self.status = 'draft'
    
    def add_line(self, product_id, quantity, price):
        if self.status != 'draft':
            raise InvalidOperationError("Cannot modify placed order")
        self.lines.append(OrderLine(product_id, quantity, price))
    
    def place(self):
        if len(self.lines) == 0:
            raise InvalidOperationError("Cannot place empty order")
        self.status = 'placed'
    
    @property
    def total(self):
        return sum(line.subtotal for line in self.lines)
```

### Repository Pattern

Abstracts data access, aggregate roots have repositories.

```python
# Interface (abstract base class)
class OrderRepository(ABC):
    @abstractmethod
    def save(self, order: Order) -> None:
        pass
    
    @abstractmethod
    def find_by_id(self, order_id: str) -> Optional[Order]:
        pass
    
    @abstractmethod
    def find_by_customer(self, customer_id: str) -> List[Order]:
        pass

# Implementation
class SqlOrderRepository(OrderRepository):
    def __init__(self, session):
        self.session = session
    
    def save(self, order):
        self.session.add(order)
        self.session.commit()
    
    def find_by_id(self, order_id):
        return self.session.query(Order).filter_by(id=order_id).first()
```

---

## CQRS: Command Query Responsibility Segregation

### The Pattern

```
Traditional:
┌───────────────────────────────────────┐
│              Single Model              │
│    (handles reads and writes)          │
└───────────────────────────────────────┘

CQRS:
┌───────────────────────────────────────┐
│            Write Model                 │
│  (commands: create, update, delete)    │
└───────────────────────────────────────┘
              │
              │ Events/Sync
              ▼
┌───────────────────────────────────────┐
│            Read Model                  │
│   (queries: optimized for reads)       │
└───────────────────────────────────────┘
```

### When CQRS Helps

```python
# Without CQRS: Same model for writes and reads
class Order:
    # Designed for writes
    customer_id: int
    line_items: List[OrderLine]  # Related entity
    shipping_address_id: int
    
# Read query requires JOINs:
SELECT o.*, c.name, a.street, li.product_name
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN addresses a ON o.shipping_address_id = a.id
JOIN line_items li ON li.order_id = o.id
WHERE o.id = ?
```

```python
# With CQRS: Separate read model
# Write model (normalized, for consistency)
class Order:
    customer_id: int
    shipping_address_id: int
    
class OrderLine:
    order_id: int
    product_id: int
    quantity: int

# Read model (denormalized, for queries)
class OrderView:
    order_id: int
    customer_name: str  # Denormalized
    items: List[Dict]   # Embedded
    shipping_address: Dict  # Embedded
    
# Read query: Single table lookup
SELECT * FROM order_views WHERE order_id = ?
```

### When NOT to Use CQRS

- Simple CRUD applications
- Strong consistency requirements (sync overhead)
- Small data sets (JOINs are fast enough)
- Small team (complexity overhead)

---

## Event-Driven Architecture

### Events vs Commands

**Commands:** Tell the system to do something (imperative)
```python
# Command
CreateOrderCommand(customer_id=123, items=[...])
# "Create this order"
```

**Events:** Report that something happened (past tense)
```python
# Event
OrderCreatedEvent(order_id=456, customer_id=123, total=99.99)
# "An order was created"
```

### Event Flow

```
┌─────────────┐    Command    ┌─────────────┐
│   Client    │──────────────▶│   Service   │
└─────────────┘               └─────────────┘
                                     │
                                     │ Event
                                     ▼
                              ┌─────────────┐
                              │   Message   │
                              │    Queue    │
                              └─────────────┘
                               │     │     │
                    ┌──────────┘     │     └──────────┐
                    ▼                ▼                ▼
              ┌──────────┐    ┌──────────┐    ┌──────────┐
              │ Inventory│    │  Email   │    │Analytics │
              │  Service │    │ Service  │    │ Service  │
              └──────────┘    └──────────┘    └──────────┘
```

### Benefits

1. **Loose coupling:** Services don't know about each other
2. **Scalability:** Add consumers without changing producer
3. **Resilience:** Queue buffers during downstream outages
4. **Audit trail:** Events form a log of what happened

### Challenges

1. **Eventual consistency:** Consumers process events asynchronously
2. **Debugging complexity:** Tracing across services harder
3. **Event ordering:** Consumers may receive events out of order
4. **Schema evolution:** Changing event formats affects all consumers

---

## Error Handling Patterns

### Fail Fast

```python
def process_order(order_data):
    # Validate early, fail fast
    if not order_data.get('customer_id'):
        raise ValidationError("customer_id is required")
    
    if not order_data.get('items'):
        raise ValidationError("items cannot be empty")
    
    customer = customer_repo.find(order_data['customer_id'])
    if not customer:
        raise NotFoundError(f"Customer {order_data['customer_id']} not found")
    
    # Proceed only if all validations pass
    # ...
```

### Result Type (Either Pattern)

```python
from dataclasses import dataclass
from typing import TypeVar, Generic, Union

T = TypeVar('T')
E = TypeVar('E')

@dataclass
class Success(Generic[T]):
    value: T

@dataclass
class Failure(Generic[E]):
    error: E

Result = Union[Success[T], Failure[E]]

def divide(a: int, b: int) -> Result[float, str]:
    if b == 0:
        return Failure("Division by zero")
    return Success(a / b)

# Usage
result = divide(10, 2)
if isinstance(result, Success):
    print(f"Result: {result.value}")
else:
    print(f"Error: {result.error}")
```

### Domain Exceptions

```python
# Base domain exception
class DomainError(Exception):
    pass

# Specific exceptions
class OrderNotFoundError(DomainError):
    def __init__(self, order_id):
        self.order_id = order_id
        super().__init__(f"Order {order_id} not found")

class InsufficientInventoryError(DomainError):
    def __init__(self, product_id, requested, available):
        self.product_id = product_id
        super().__init__(
            f"Product {product_id}: requested {requested}, available {available}"
        )

# Handler in presentation layer
@app.errorhandler(OrderNotFoundError)
def handle_order_not_found(error):
    return jsonify({"error": str(error)}), 404

@app.errorhandler(InsufficientInventoryError)
def handle_insufficient_inventory(error):
    return jsonify({"error": str(error)}), 400
```

---

## Testing Strategies

### Unit Tests: Test Business Logic

```python
class TestOrderService:
    def test_cannot_place_empty_order(self):
        order = Order(id="1", customer_id="123")
        
        with pytest.raises(InvalidOperationError):
            order.place()
    
    def test_order_total_calculation(self):
        order = Order(id="1", customer_id="123")
        order.add_line(product_id="A", quantity=2, price=10.00)
        order.add_line(product_id="B", quantity=1, price=25.00)
        
        assert order.total == 45.00
```

### Integration Tests: Test Component Interaction

```python
class TestOrderCreation:
    def setup_method(self):
        self.db = create_test_database()
        self.repo = SqlOrderRepository(self.db.session)
        self.service = OrderService(self.repo)
    
    def test_create_and_retrieve_order(self):
        order = self.service.create_order(customer_id="123", items=[...])
        
        retrieved = self.repo.find_by_id(order.id)
        
        assert retrieved is not None
        assert retrieved.customer_id == "123"
```

### Contract Tests: Test API Boundaries

```python
# Test that API contract is maintained
class TestUserApiContract:
    def test_get_user_response_format(self, client):
        response = client.get('/users/123')
        
        # Contract: Response must have these fields
        data = response.json()
        assert 'id' in data
        assert 'email' in data
        assert 'created_at' in data
        
        # Contract: created_at is ISO format
        datetime.fromisoformat(data['created_at'])  # Should not raise
```

---

## Configuration Management

### Environment-Based Configuration

```python
import os

class Config:
    """Base configuration."""
    APP_NAME = "MyApp"
    DEBUG = False
    
class DevelopmentConfig(Config):
    DEBUG = True
    DATABASE_URL = "postgresql://localhost/myapp_dev"
    REDIS_URL = "redis://localhost:6379/0"
    
class ProductionConfig(Config):
    DATABASE_URL = os.environ["DATABASE_URL"]
    REDIS_URL = os.environ["REDIS_URL"]
    SECRET_KEY = os.environ["SECRET_KEY"]

class TestingConfig(Config):
    TESTING = True
    DATABASE_URL = "sqlite:///:memory:"

# Usage
config_map = {
    "development": DevelopmentConfig,
    "production": ProductionConfig,
    "testing": TestingConfig,
}

config = config_map[os.environ.get("APP_ENV", "development")]()
```

### Feature Flags

```python
class FeatureFlags:
    def __init__(self, config_source):
        self.config = config_source
    
    def is_enabled(self, feature_name, user_id=None):
        flag = self.config.get(feature_name)
        
        if flag is None:
            return False
        
        if flag.get('enabled_for_all'):
            return True
        
        if user_id and user_id in flag.get('enabled_users', []):
            return True
        
        percentage = flag.get('rollout_percentage', 0)
        return hash(f"{feature_name}:{user_id}") % 100 < percentage
        
# Usage
features = FeatureFlags(redis_config)

if features.is_enabled('new_checkout', user_id=user.id):
    return new_checkout_flow()
else:
    return old_checkout_flow()
```

---

## Production Notes

### Graceful Shutdown

```python
import signal
import sys

class Application:
    def __init__(self):
        self.running = True
        signal.signal(signal.SIGTERM, self.handle_shutdown)
        signal.signal(signal.SIGINT, self.handle_shutdown)
    
    def handle_shutdown(self, signum, frame):
        print("Shutdown signal received, finishing current work...")
        self.running = False
        # Complete in-flight requests
        # Close database connections
        # Flush queued messages
        sys.exit(0)
    
    def run(self):
        while self.running:
            self.process_next_request()
```

### Health Checks

```python
@app.route('/health')
def health():
    """Liveness probe - is the process running?"""
    return jsonify({"status": "alive"})

@app.route('/ready')
def ready():
    """Readiness probe - can we handle requests?"""
    checks = {
        "database": check_database_connection(),
        "redis": check_redis_connection(),
        "external_api": check_external_api()
    }
    
    all_healthy = all(checks.values())
    status_code = 200 if all_healthy else 503
    
    return jsonify({
        "status": "ready" if all_healthy else "not_ready",
        "checks": checks
    }), status_code
```

---

## Interview Signals

**Strong answer to "How do you structure a large application?":**

"I use layered architecture with clear boundaries. The presentation layer handles HTTP concerns only—parsing requests, formatting responses. The business layer contains domain logic and use cases, with no knowledge of HTTP or databases. The data access layer handles persistence.

Dependencies flow inward—business logic doesn't depend on database implementation. I use dependency injection so components are testable in isolation. For a sufficiently complex domain, I'd use DDD patterns like aggregates to manage consistency boundaries.

The key is matching complexity to the problem. A simple CRUD app doesn't need event sourcing. But if we have complex domain logic or multiple consumers of the same events, event-driven patterns start to pay off."

**Weak answer:**
"I use MVC" without explaining what goes in each layer or why.

**Follow-up to expect:** "How do you decide when to introduce more architecture?"
