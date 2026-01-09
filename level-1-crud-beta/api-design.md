# API Design

## The Problem This Solves

APIs are contracts between systems. A well-designed API is intuitive, consistent, and evolvable. A poorly designed API creates friction, bugs, and technical debt that compounds over years.

## Why Beginners Misunderstand This

Beginners focus on making APIs work. Seniors focus on making APIs maintainable, consistent, and clear about their guarantees. The difference shows up in:

- Error handling that actually helps debugging
- Pagination that works at scale
- Versioning strategies that don't break clients
- Documentation that reduces support burden

---

## REST: Beyond the Basics

### REST Is About Resources, Not Actions

<!--
RPC_Style là viết tắt của "Remote Procedure Call Style". Đây là một kiểu thiết kế API trong đó các endpoint được đặt tên theo hành động (thường là động từ) giống như gọi hàm từ xa, thay vì tuân theo các quy ước RESTful (dựa trên tài nguyên).
-->
**Wrong (RPC-style):**
```
POST /createUser
POST /getUserById
POST /updateUserEmail
POST /deleteUser
```

**Right (Resource-oriented):**
```
POST   /users          # Create user
GET    /users/{id}     # Get user
PATCH  /users/{id}     # Update user (partial)
PUT    /users/{id}     # Replace user (full)
DELETE /users/{id}     # Delete user
```

### HTTP Methods: Idempotency Matters

| Method | Idempotent | Safe | Use Case |
|--------|------------|------|----------|
| GET | Yes | Yes | Retrieve resource |
| POST | No | No | Create resource |
| PUT | Yes | No | Replace resource entirely |
| PATCH | No* | No | Partial update |
| DELETE | Yes | No | Remove resource |

**Why idempotency matters:** Network requests fail. Clients retry. If `DELETE /users/123` isn't idempotent, retrying could cause errors or unexpected behavior.

**PATCH idempotency note:** PATCH can be idempotent if designed correctly (e.g., `{"email": "new@example.com"}` is idempotent). But `{"increment_counter": 1}` is not.

### Resource Naming Conventions

**Use nouns, not verbs:**
```
/users          ✓
/getUsers       ✗

/orders         ✓
/createOrder    ✗
```

**Use plural for collections:**
```
/users          ✓
/user           ✗
```

**Nest for relationships, but not too deep:**
```
/users/{id}/orders          ✓  (user's orders)
/users/{id}/orders/{oid}    ✓  (specific order)
/users/{id}/orders/{oid}/items/{iid}/reviews/{rid}  ✗  (too deep)
```

**Better for deep nesting:**
```
/orders/{id}                # Order details
/order-items/{id}           # Order item details
/reviews/{id}               # Review details
```

---

## HTTP Status Codes: Use Them Correctly

### Success Codes

```
200 OK              - Request succeeded (GET, PUT, PATCH)
201 Created         - Resource created (POST)
202 Accepted        - Request accepted for async processing
204 No Content      - Success with no response body (DELETE)
```

### Client Error Codes

```
400 Bad Request     - Malformed request syntax
401 Unauthorized    - Authentication required (missing/invalid token)
403 Forbidden       - Authenticated but not authorized
404 Not Found       - Resource doesn't exist
409 Conflict        - State conflict (duplicate email, version mismatch)
422 Unprocessable   - Valid syntax but semantic error (validation failed)
429 Too Many Requests - Rate limit exceeded
```

### Server Error Codes

```
500 Internal Error  - Unexpected server error
502 Bad Gateway     - Upstream service failed
503 Unavailable     - Server temporarily overloaded
504 Gateway Timeout - Upstream service timeout
```

### Common Mistakes

**401 vs 403:**
- 401: "Who are you?" (no valid authentication)
- 403: "I know who you are, but you can't do this" (valid auth, no permission)

**400 vs 422:**
- 400: Request is malformed (invalid JSON, missing required header)
- 422: Request is valid but data is wrong (email format invalid, price negative)

**404 vs 403:**
Security consideration: Returning 404 for resources that exist but user can't access prevents information leakage about resource existence.

---

## Error Response Design

### Bad Error Response

```json
{
  "error": "Something went wrong"
}
```

### Good Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "code": "INVALID_FORMAT",
        "message": "Email must be a valid email address"
      },
      {
        "field": "age",
        "code": "OUT_OF_RANGE",
        "message": "Age must be between 0 and 150"
      }
    ],
    "request_id": "req_abc123",
    "documentation_url": "https://api.example.com/docs/errors#VALIDATION_ERROR"
  }
}
```

### Error Response Components

1. **Machine-readable code:** For programmatic handling
2. **Human-readable message:** For developers debugging
3. **Field-level details:** For form validation UIs
4. **Request ID:** For support tickets and log correlation
5. **Documentation link:** For self-service debugging

---

## Pagination

### Offset-Based Pagination

```
GET /users?offset=0&limit=20    # Page 1
GET /users?offset=20&limit=20   # Page 2
```

**Pros:**
- Simple to implement
- Jump to any page

**Cons:**
- Slow for large offsets (database skips rows)
- Inconsistent results if data changes between pages

```sql
-- Offset 10000 still scans 10000 rows
SELECT * FROM users LIMIT 20 OFFSET 10000;
```

### Cursor-Based Pagination

```
GET /users?limit=20
Response: { "data": [...], "next_cursor": "eyJpZCI6MTAwfQ==" }

GET /users?limit=20&cursor=eyJpZCI6MTAwfQ==
Response: { "data": [...], "next_cursor": "eyJpZCI6MTIwfQ==" }
```

**Pros:**
- Consistent performance regardless of page
- Stable results even if data changes
- Better for infinite scroll UIs

**Cons:**
- Can't jump to arbitrary page
- More complex to implement

```sql
-- Cursor decoded to id=100
SELECT * FROM users WHERE id > 100 ORDER BY id LIMIT 20;
-- Uses index, fast regardless of position
```

### Page-Based (Hybrid)

```
GET /users?page=1&per_page=20
Response: {
  "data": [...],
  "meta": {
    "current_page": 1,
    "total_pages": 50,
    "total_count": 1000,
    "per_page": 20
  }
}
```

**When to use which:**
- **Offset/Page:** Admin panels, known small datasets, need to jump to pages
- **Cursor:** Mobile apps, large datasets, real-time feeds

---

## Filtering and Sorting

### Simple Filtering

```
GET /products?category=electronics&in_stock=true
GET /users?status=active&role=admin
```

### Range Filtering

```
GET /products?price_min=10&price_max=100
GET /orders?created_after=2024-01-01&created_before=2024-12-31
```

### Complex Filtering (LHS Brackets)

```
GET /products?filter[category]=electronics&filter[price][gte]=10
```

### Sorting

```
GET /products?sort=price        # Ascending
GET /products?sort=-price       # Descending (- prefix)
GET /products?sort=-created_at,name  # Multiple fields
```

### Field Selection

```
GET /users?fields=id,name,email
```

Reduces payload size, especially for mobile clients.

---

## API Versioning

### URI Versioning

```
GET /v1/users
GET /v2/users
```

**Pros:** Clear, visible, easy to route
**Cons:** Not truly RESTful, URLs represent resources not versions

### Header Versioning

```
GET /users
Accept: application/vnd.api+json; version=2
```

**Pros:** Clean URLs, proper content negotiation
**Cons:** Less visible, harder to test in browser

### Query Parameter

```
GET /users?version=2
```

**Pros:** Easy to test
**Cons:** Mixes versioning with other parameters

### Practical Recommendation

Use URI versioning (`/v1/`) for major versions. It's not academically pure, but it's practical:
- Easy to route at load balancer
- Clear in documentation and logs
- Developers understand it immediately

### When to Version

**Breaking changes require new version:**
- Removing fields from response
- Changing field types
- Renaming fields
- Changing error response structure
- Removing endpoints

**Non-breaking (no new version needed):**
- Adding optional fields
- Adding new endpoints
- Adding optional parameters

---

## REST vs GraphQL vs gRPC

### When to Use REST

**Best for:**
- Public APIs (broad client compatibility)
- Simple CRUD operations
- Caching at HTTP level
- Browser clients without build tooling

**Limitations:**
- Over-fetching (get entire user when you need just name)
- Under-fetching (multiple requests to assemble related data)
- No built-in schema validation

### When to Use GraphQL

**Best for:**
- Mobile apps with varying data needs
- Multiple client types (web, mobile, TV) needing different fields
- Rapid frontend iteration without backend changes
- Complex nested relationships

**Limitations:**
- Caching is harder (POST requests, varying queries)
- N+1 query problem without DataLoader
- Complexity in authorization (field-level permissions)
- Error handling less standardized

```graphql
# Client asks for exactly what it needs
query {
  user(id: "123") {
    name
    email
    orders(first: 5) {
      id
      total
    }
  }
}
```

### When to Use gRPC

**Best for:**
- Internal service-to-service communication
- High-performance, low-latency requirements
- Streaming (client, server, or bidirectional)
- Strong typing with Protocol Buffers

**Limitations:**
- Browser support requires gRPC-Web proxy
- Less human-readable (binary protocol)
- Tooling complexity
- Less flexible than JSON for ad-hoc data

```protobuf
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (stream User);
}
```

### Decision Matrix

| Factor | REST | GraphQL | gRPC |
|--------|------|---------|------|
| Browser support | Excellent | Good | Limited |
| Mobile app | Good | Excellent | Good |
| Internal services | Good | Overkill | Excellent |
| Caching | HTTP cache | Complex | Complex |
| Real-time/streaming | WebSocket | Subscriptions | Built-in |
| Learning curve | Low | Medium | High |
| Tooling maturity | Excellent | Good | Good |

---

## WebSocket: When Real-Time Matters

### When to Use WebSocket

- Chat applications
- Live notifications
- Collaborative editing
- Real-time dashboards
- Gaming

### When NOT to Use WebSocket

- Occasional updates (polling or SSE simpler)
- Simple request-response (REST is fine)
- Stateless servers (WebSocket requires sticky sessions or pub/sub)

### WebSocket vs Server-Sent Events (SSE)

| Factor | WebSocket | SSE |
|--------|-----------|-----|
| Direction | Bidirectional | Server to client only |
| Protocol | Custom | HTTP |
| Reconnection | Manual | Automatic |
| Binary data | Yes | No (text only) |
| Browser support | Excellent | Good |

**Recommendation:** If you only need server-to-client updates (notifications, feeds), SSE is simpler.

---

## Rate Limiting

### Why Rate Limit

- Prevent abuse
- Ensure fair usage
- Protect backend systems
- Enable tiered pricing

### Rate Limit Headers

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

### Rate Limit Response (429)

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Try again in 60 seconds.",
    "retry_after": 60
  }
}
```

### Common Algorithms

**Fixed Window:**
```
[0-60s: 100 requests allowed]
[60-120s: 100 requests allowed]
Problem: 100 requests at 59s + 100 at 61s = 200 in 2 seconds
```

**Sliding Window:**
```
Tracks requests over rolling time window
More accurate but more memory
```

**Token Bucket:**
```
Bucket fills with tokens at fixed rate
Each request consumes a token
Allows bursts up to bucket size
```

---

## API Security Basics

### Authentication vs Authorization

**Authentication:** Who are you?
**Authorization:** What can you do?

### Common Patterns

**API Keys:**
```http
X-API-Key: sk_live_abc123
```
Simple, good for server-to-server. Not for browsers (key visible).

**Bearer Tokens (JWT/OAuth):**
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```
Standard for user authentication. More on this in auth-security.md.

### Input Validation

Always validate:
- Data types
- String lengths
- Number ranges
- Allowed values (enums)
- Format (email, URL, UUID)

Never trust client input, even from your own frontend.

---

## Documentation

### What Good API Docs Include

1. **Authentication:** How to get and use credentials
2. **Base URL:** And environment-specific URLs
3. **Endpoints:** Method, path, description
4. **Parameters:** Required/optional, types, defaults
5. **Request examples:** Real, copy-pasteable
6. **Response examples:** Success and error cases
7. **Error codes:** Complete list with meanings
8. **Rate limits:** Clear limits and headers
9. **Changelog:** What changed between versions

### OpenAPI (Swagger)

```yaml
openapi: 3.0.0
paths:
  /users/{id}:
    get:
      summary: Get user by ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: User found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          description: User not found
```

Benefits:
- Auto-generated documentation
- Client SDK generation
- Request validation
- Mock servers

---

## Production Notes

### Logging

Log every request:
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_abc123",
  "method": "POST",
  "path": "/users",
  "status": 201,
  "duration_ms": 45,
  "user_id": "usr_xyz789",
  "ip": "192.168.1.1"
}
```

### Request IDs

Generate a unique ID for every request. Pass it through all services. Include in error responses. Essential for debugging distributed systems.

### Timeouts

Set timeouts on API calls. Default is often infinite, which causes cascading failures.

```python
# Good
response = requests.get(url, timeout=(3, 10))  # connect=3s, read=10s

# Bad - waits forever
response = requests.get(url)
```

### Graceful Degradation

When dependencies fail:
- Return cached data if available
- Return partial response with warning
- Fail fast with clear error

Don't hang or return misleading success.

---

## Interview Signals

**Strong answer to "Design an API for a todo list app":**
"I'd start with the core resources: users, lists, and items. 

For endpoints:
- `GET /lists` - user's lists with pagination
- `POST /lists` - create list
- `GET /lists/{id}/items` - items in a list
- `POST /lists/{id}/items` - add item
- `PATCH /items/{id}` - update item (toggle completion)

For the toggle completion, I'd use `PATCH` with `{"completed": true}` rather than a separate `/items/{id}/complete` endpoint, keeping it RESTful.

Pagination would be cursor-based since items might be added frequently. I'd include `created_at` and `position` fields for sorting, with the position being a float to allow easy reordering.

The error responses would include field-level validation errors for a good mobile UX."

**Weak answer:**
Lists endpoints without discussing pagination, error handling, or data model considerations.

**Follow-up to expect:** "How would you handle reordering items in the list?"
