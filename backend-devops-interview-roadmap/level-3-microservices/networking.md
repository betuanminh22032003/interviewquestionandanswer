# Networking in Microservices

## Why Networking Matters

In a monolith, components communicate via function calls—microseconds, always succeed. In microservices, every call crosses a network boundary with:

- Latency (milliseconds to seconds)
- Packet loss
- Timeouts
- DNS resolution delays
- Connection establishment overhead
- TLS handshake time

Understanding networking is not optional for microservices architects.

---

## DNS in Container Orchestration

### How Kubernetes DNS Works

```
Every Service gets a DNS entry:
<service-name>.<namespace>.svc.cluster.local

Example:
order-service.production.svc.cluster.local → 10.0.2.15

Resolution:
1. Pod makes request to "order-service"
2. /etc/resolv.conf points to CoreDNS
3. CoreDNS looks up Service in Kubernetes API
4. Returns ClusterIP of Service
5. Traffic routed to one of the Service's endpoints (pods)
```

### DNS Caching Issues

```
Problem: DNS is cached, but pod IPs change

Pod crashes, new pod gets new IP:
- Service endpoints updated immediately
- DNS cache still has old ClusterIP (usually fine)
- But application-level DNS cache may be stale

Java DNS caching (notoriously aggressive):
- Default: cache forever for successful lookups
- Fix: Set networkaddress.cache.ttl=30 in java.security

Application-level caching:
- HTTP client caches resolved IPs
- Need to respect TTL or periodically re-resolve
```

**Best Practices:**
```python
# Bad: Resolve once, use forever
import socket
ORDER_SERVICE_IP = socket.gethostbyname('order-service')

def call_order_service():
    return requests.get(f"http://{ORDER_SERVICE_IP}:8080/orders")

# Good: Let HTTP client handle DNS (respects TTL)
def call_order_service():
    return requests.get("http://order-service:8080/orders")

# Or: Use connection pooling with DNS refresh
from urllib3.util.retry import Retry
from requests.adapters import HTTPAdapter

session = requests.Session()
adapter = HTTPAdapter(
    pool_connections=10,
    pool_maxsize=10,
    max_retries=Retry(total=3, backoff_factor=0.1)
)
session.mount('http://', adapter)
```

### Headless Services

```yaml
# Normal service: Returns ClusterIP
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order-service
  ports:
  - port: 80
  # ClusterIP: 10.0.2.15
  # DNS returns: 10.0.2.15

---
# Headless service: Returns pod IPs
apiVersion: v1
kind: Service
metadata:
  name: order-service-headless
spec:
  clusterIP: None  # This makes it headless
  selector:
    app: order-service
  ports:
  - port: 80
  # DNS returns: 10.0.1.10, 10.0.1.11, 10.0.1.12 (all pod IPs)

# Use case: Client-side load balancing, StatefulSet discovery
# Example: Kafka, Cassandra clients need to know all broker IPs
```

---

## Service Mesh

### What It Is

```
Service mesh = infrastructure layer for service-to-service communication.
Handles: Load balancing, encryption, observability, retries, circuit breaking.

Without mesh:
┌─────────────┐        ┌─────────────┐
│  Service A  │──────▶│  Service B  │
│  (handles   │        │             │
│  retries,   │        │             │
│  TLS, etc)  │        │             │
└─────────────┘        └─────────────┘
Each service implements communication logic.

With mesh:
┌─────────────┐        ┌─────────────┐
│  Service A  │        │  Service B  │
│  (business  │        │  (business  │
│  logic only)│        │  logic only)│
└──────┬──────┘        └──────┬──────┘
       │                       │
┌──────▼──────┐        ┌──────▼──────┐
│   Sidecar   │──────▶│   Sidecar   │
│   Proxy     │  mTLS  │   Proxy     │
└─────────────┘        └─────────────┘
Sidecars handle communication concerns.
```

### Istio Example

```yaml
# Istio automatically injects sidecar proxy
# Original pod:
spec:
  containers:
  - name: order-service
    image: order-service:v1

# After Istio injection:
spec:
  containers:
  - name: order-service
    image: order-service:v1
  - name: istio-proxy        # Sidecar injected
    image: istio/proxyv2
```

**Traffic Management:**
```yaml
# Route 90% traffic to v1, 10% to v2
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: order-service
spec:
  hosts:
  - order-service
  http:
  - route:
    - destination:
        host: order-service
        subset: v1
      weight: 90
    - destination:
        host: order-service
        subset: v2
      weight: 10
```

**Automatic Retries:**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: order-service
spec:
  hosts:
  - order-service
  http:
  - route:
    - destination:
        host: order-service
    retries:
      attempts: 3
      perTryTimeout: 2s
      retryOn: 5xx,reset,connect-failure
```

### When to Use Service Mesh

```
Use when:
- Many services (>10) with complex communication
- Need mTLS everywhere
- Want traffic management (canary, A/B testing)
- Need consistent observability
- Different teams can't agree on libraries

Don't use when:
- Few services
- Simple communication patterns
- Team can standardize on libraries
- Can't afford operational complexity

Service mesh adds:
- Latency (extra hop through sidecar)
- Resource usage (sidecar per pod)
- Operational complexity
- Learning curve
```

---

## mTLS (Mutual TLS)

### Why Regular TLS Isn't Enough

```
Regular TLS (HTTPS):
- Client verifies server identity
- Traffic is encrypted
- BUT: Server doesn't verify client

In microservices:
- Any pod in cluster can call any service
- Compromised pod can access all services
- No authentication of callers

mTLS:
- Client verifies server identity (certificate)
- Server verifies client identity (certificate)
- Only authorized services can communicate
```

### How mTLS Works

```
1. Certificate Authority (CA) issues certificates to services

2. Connection establishment:
   Client                          Server
     │ ──ClientHello─────────────▶ │
     │ ◀─ServerHello+Certificate── │
     │    (Server proves identity) │
     │ ──Certificate─────────────▶ │
     │    (Client proves identity) │
     │ ◀─Verify+KeyExchange──────  │
     │ ──Finished─────────────────▶│
     │ ◀─Finished─────────────────  │
     │         Encrypted channel    │

3. Both sides verified, traffic encrypted
```

### Implementing mTLS

**Manual (without service mesh):**
```python
# Server
import ssl

context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
context.load_cert_chain('server.crt', 'server.key')
context.load_verify_locations('ca.crt')
context.verify_mode = ssl.CERT_REQUIRED  # Require client cert

server = http.server.HTTPServer(('', 443), Handler)
server.socket = context.wrap_socket(server.socket)

# Client
context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
context.load_cert_chain('client.crt', 'client.key')
context.load_verify_locations('ca.crt')

response = requests.get(
    'https://service-b:443/api',
    cert=('client.crt', 'client.key'),
    verify='ca.crt'
)
```

**With Istio (automatic):**
```yaml
# Enable mTLS for entire mesh
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT  # Require mTLS

# Certificates managed automatically:
# - Istio CA issues certs to sidecars
# - Certs rotated automatically
# - No application code changes
```

---

## Network Latency and Timeout Cascades

### Understanding Latency

```
Latency components:
┌────────────────────────────────────────────┐
│ DNS resolution          ~1-50ms            │
│ TCP handshake           ~1-100ms (3-way)   │
│ TLS handshake           ~10-200ms          │
│ Request transmission    Variable           │
│ Server processing       Variable           │
│ Response transmission   Variable           │
└────────────────────────────────────────────┘

Cross-datacenter (us-east to us-west): ~60-100ms RTT
Cross-continent: ~100-300ms RTT
```

### Connection Reuse

```python
# Bad: New connection per request
def get_order(order_id):
    return requests.get(f"http://order-service/orders/{order_id}")
# Each request: DNS + TCP + (TLS) + HTTP

# Good: Reuse connections
session = requests.Session()
adapter = HTTPAdapter(pool_connections=10, pool_maxsize=100)
session.mount('http://', adapter)

def get_order(order_id):
    return session.get(f"http://order-service/orders/{order_id}")
# First request: DNS + TCP + HTTP
# Subsequent: HTTP only (connection reused)
```

### Timeout Cascade Example

```
User request with 5s timeout

API Gateway (timeout: 5s)
  └── Order Service (timeout: 5s)
        └── Inventory Service (timeout: 5s)
              └── Database (timeout: 5s)

Worst case: 5 + 5 + 5 + 5 = 20 seconds!
User gave up at 5s, but work continues.

Resources wasted:
- API Gateway waiting
- Order Service waiting
- Inventory Service waiting
- Database connection held

Then all services timeout and return errors.
```

### Proper Timeout Configuration

```python
# Pass deadline through the call chain
import time

class RequestContext:
    def __init__(self, deadline):
        self.deadline = deadline
    
    @property
    def remaining_timeout(self):
        return max(0, self.deadline - time.time())
    
    @property
    def expired(self):
        return self.remaining_timeout <= 0

# At edge (API Gateway)
@app.route('/checkout')
def checkout():
    ctx = RequestContext(deadline=time.time() + 5)  # 5s total
    return order_service.create_order(cart, ctx)

# In Order Service
def create_order(cart, ctx):
    if ctx.expired:
        raise TimeoutError("Request deadline exceeded")
    
    # Use remaining time minus buffer
    inventory_timeout = ctx.remaining_timeout - 0.5
    if inventory_timeout <= 0:
        raise TimeoutError("Insufficient time remaining")
    
    inventory = inventory_service.reserve(
        cart.items, 
        timeout=inventory_timeout,
        ctx=ctx
    )
    ...
```

### gRPC Deadline Propagation

```python
# gRPC has built-in deadline support
import grpc

# Client sets deadline
deadline = time.time() + 5  # 5 seconds from now
metadata = [('grpc-timeout', '5S')]

response = stub.CreateOrder(
    request,
    timeout=5,
    metadata=metadata
)

# Server can check remaining time
def CreateOrder(self, request, context):
    remaining = context.time_remaining()
    if remaining <= 0:
        context.abort(grpc.StatusCode.DEADLINE_EXCEEDED, "Deadline exceeded")
    
    # Pass to downstream with remaining time
    downstream_timeout = remaining - 0.5
    inventory_stub.Reserve(request, timeout=downstream_timeout)
```

---

## Load Balancing Strategies

### Round Robin

```
Requests distributed equally across instances.

Request 1 → Instance A
Request 2 → Instance B
Request 3 → Instance C
Request 4 → Instance A
...

Pros: Simple, fair distribution
Cons: Doesn't consider instance health or load
```

### Least Connections

```
Route to instance with fewest active connections.

Instance A: 5 connections
Instance B: 3 connections
Instance C: 8 connections

New request → Instance B

Pros: Better for varying request durations
Cons: New instances get hammered initially
```

### Weighted

```
Route proportionally to configured weights.

Instance A: weight 3
Instance B: weight 1
Instance C: weight 1

Distribution: 60% A, 20% B, 20% C

Use case: Canary deployments, heterogeneous instances
```

### Consistent Hashing

```
Hash request attribute to determine instance.

hash(user_id) % num_instances → Instance

Same user always hits same instance (until scaling).

Use case:
- Session affinity
- Cache locality
- Distributed data partitioning

Problem: Adding/removing instances causes major reshuffling
Solution: Consistent hashing ring (only 1/n keys move)
```

### Health-Aware Load Balancing

```python
# Simple health-aware LB
class HealthAwareLB:
    def __init__(self, instances):
        self.instances = instances
        self.health = {i: True for i in instances}
        self.failures = {i: 0 for i in instances}
    
    def get_instance(self):
        healthy = [i for i in self.instances if self.health[i]]
        if not healthy:
            healthy = self.instances  # Fall back to all
        return random.choice(healthy)
    
    def record_success(self, instance):
        self.failures[instance] = 0
        self.health[instance] = True
    
    def record_failure(self, instance):
        self.failures[instance] += 1
        if self.failures[instance] >= 3:
            self.health[instance] = False
            # Schedule health check
            threading.Timer(30, self.health_check, [instance]).start()
    
    def health_check(self, instance):
        try:
            response = requests.get(f"http://{instance}/health", timeout=5)
            if response.ok:
                self.health[instance] = True
                self.failures[instance] = 0
        except:
            pass  # Stay unhealthy
```

---

## Network Policies (Kubernetes)

### Default: All Pods Can Talk

```
By default, every pod can reach every other pod.
This is dangerous in multi-tenant or sensitive environments.

Compromised pod can:
- Scan for other services
- Access databases directly
- Exfiltrate data
```

### Restricting Traffic

```yaml
# Only allow traffic from frontend to backend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

### Default Deny

```yaml
# Deny all ingress traffic by default
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: production
spec:
  podSelector: {}  # Applies to all pods
  policyTypes:
  - Ingress
  # No ingress rules = deny all ingress

# Then explicitly allow needed traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
```

### Namespace Isolation

```yaml
# Only allow traffic from same namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: namespace-isolation
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}  # Any pod in same namespace
```

---

## Debugging Network Issues

### Common Symptoms and Causes

```
Symptom: Connection refused
Causes:
- Service not running
- Wrong port
- Network policy blocking

Symptom: Connection timeout
Causes:
- Service overloaded
- Firewall blocking
- Routing issue
- Service in different network

Symptom: Intermittent failures
Causes:
- DNS caching issues
- Pod restarts during request
- Resource limits (CPU throttling)
- Network congestion
```

### Debugging Tools

```bash
# Check if service is reachable from another pod
kubectl exec -it debug-pod -- curl http://order-service:8080/health

# Check DNS resolution
kubectl exec -it debug-pod -- nslookup order-service

# Check endpoints (which pods back the service)
kubectl get endpoints order-service

# Check network policies
kubectl get networkpolicies -n production

# Trace packet path (requires privilege)
kubectl exec -it debug-pod -- traceroute order-service

# Check service logs for connection issues
kubectl logs -l app=order-service --tail=100 | grep -i "connection\|timeout\|error"
```

### Common Fixes

```
DNS not resolving:
- Check CoreDNS pods: kubectl get pods -n kube-system -l k8s-app=kube-dns
- Check search domains in pod: kubectl exec pod -- cat /etc/resolv.conf

Connection refused:
- Check pod is running: kubectl get pods -l app=service-name
- Check pod logs: kubectl logs pod-name
- Check service selector matches pod labels

Timeout:
- Check resource limits: kubectl describe pod pod-name
- Check if pod is ready: kubectl get pods -o wide
- Check network policies: kubectl describe networkpolicy
```

---

## Summary

**DNS:**
- Services create DNS entries automatically
- Watch out for DNS caching at application level
- Use headless services for direct pod access

**Service Mesh:**
- Handles cross-cutting concerns (mTLS, retries, observability)
- Significant operational overhead
- Consider simpler alternatives first

**mTLS:**
- Encrypts and authenticates service-to-service traffic
- Service mesh makes it transparent
- Manual implementation is complex

**Latency:**
- Understand latency components (DNS, TCP, TLS, processing)
- Reuse connections
- Propagate deadlines through call chain

**Load Balancing:**
- Round robin for uniform requests
- Least connections for varying durations
- Consistent hashing for affinity

**Network Policies:**
- Default allow is dangerous
- Use default deny + explicit allow
- Essential for multi-tenant clusters
