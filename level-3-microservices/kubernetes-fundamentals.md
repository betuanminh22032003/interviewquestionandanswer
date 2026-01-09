# Kubernetes Fundamentals

## What Kubernetes Actually Does

Kubernetes is a container orchestrator. It takes your container images and runs them across a cluster of machines while handling:

1. **Scheduling**: Deciding which node runs which container
2. **Networking**: Making containers discoverable and reachable
3. **Scaling**: Running more or fewer instances based on demand
4. **Self-healing**: Restarting failed containers, replacing unhealthy nodes
5. **Configuration**: Managing secrets, config maps, environment variables
6. **Rolling updates**: Deploying new versions without downtime

If you cannot explain what problem Kubernetes solves for your specific use case, you should not use it.

---

## Core Concepts

### Pods

The smallest deployable unit. Usually contains one container, but can contain multiple that need to share network/storage.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web
spec:
  containers:
  - name: web
    image: nginx:1.25
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

**Multi-Container Pods (Sidecar Pattern):**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
spec:
  containers:
  - name: web
    image: nginx:1.25
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  - name: log-shipper
    image: fluent/fluent-bit
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
      readOnly: true
  volumes:
  - name: logs
    emptyDir: {}
```

### Pod Lifecycle

```
Pending → Running → Succeeded/Failed

Pending:
- Waiting for scheduling
- Waiting for image pull
- Waiting for volume mount

Running:
- At least one container running
- Containers may be restarting

Succeeded:
- All containers terminated successfully (exit 0)
- For Jobs, not long-running pods

Failed:
- At least one container terminated with error
```

### Deployments

Manages ReplicaSets, which manage Pods. Use Deployments, not bare Pods.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: myapp:v1.2.3
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

**Deployment Strategies:**
```yaml
# Rolling Update (default)
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1    # Max pods that can be unavailable
    maxSurge: 1          # Max pods over desired count

# Recreate (all down, then all up)
strategy:
  type: Recreate
```

### Services

Provide stable networking for ephemeral pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web           # Matches pods with this label
  ports:
  - port: 80           # Service port
    targetPort: 8080   # Pod port
  type: ClusterIP      # Internal only
```

**Service Types:**
```
ClusterIP (default):
- Internal cluster IP only
- Other pods can reach via web-service:80
- Not accessible from outside cluster

NodePort:
- Exposes on each node's IP at a static port (30000-32767)
- Accessible via <NodeIP>:<NodePort>
- Used for simple external access

LoadBalancer:
- Provisions cloud load balancer
- Gets external IP
- Use for production external access

ExternalName:
- Maps to external DNS name
- CNAME record, not proxying
```

### ConfigMaps and Secrets

```yaml
# ConfigMap for non-sensitive configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_HOST: "postgres"
  LOG_LEVEL: "info"
  config.json: |
    {
      "feature_flags": {
        "new_ui": true
      }
    }
```

```yaml
# Secret for sensitive data
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  DATABASE_PASSWORD: cGFzc3dvcmQxMjM=  # base64 encoded
  API_KEY: c2VjcmV0a2V5MTIz
```

**Using in Pods:**
```yaml
spec:
  containers:
  - name: app
    image: myapp:v1
    envFrom:
    - configMapRef:
        name: app-config
    - secretRef:
        name: app-secrets
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
      items:
      - key: config.json
        path: config.json
```

---

## Networking Model

### How Pod Networking Works

```
Every pod gets its own IP address.
Pods can communicate with any other pod without NAT.
Nodes can communicate with any pod without NAT.

Example cluster:
Node 1: 10.0.1.0/24
  - Pod A: 10.0.1.10
  - Pod B: 10.0.1.11
  
Node 2: 10.0.2.0/24  
  - Pod C: 10.0.2.10
  - Pod D: 10.0.2.11

Pod A can reach Pod C at 10.0.2.10:8080
No port mapping, no NAT translation.
```

### Service Discovery

```
Services create DNS entries:

web-service.default.svc.cluster.local
  │           │      │      │
  │           │      │      └── Cluster domain
  │           │      └────────── Service
  │           └───────────────── Namespace
  └───────────────────────────── Service name

Within same namespace:
  curl http://web-service:80

Cross-namespace:
  curl http://web-service.other-namespace:80
```

### Endpoints

```
Service doesn't directly route to pods.
Service → Endpoints → Pod IPs

kubectl get endpoints web-service
NAME          ENDPOINTS                                AGE
web-service   10.0.1.10:8080,10.0.1.11:8080,10.0.2.10:8080   5m

When pod becomes unready:
- Removed from endpoints
- Traffic stops going there
- This is why readinessProbe matters
```

---

## Scheduling and Resources

### How Scheduling Works

```
1. You create a Pod/Deployment
2. Scheduler looks at:
   - Resource requests (do nodes have capacity?)
   - Node selectors (does pod require specific nodes?)
   - Affinity/anti-affinity rules
   - Taints/tolerations
3. Scheduler picks a node
4. Kubelet on that node runs the containers
```

### Resource Requests and Limits

```yaml
resources:
  requests:
    memory: "256Mi"   # Pod guaranteed this amount
    cpu: "500m"       # 0.5 CPU cores
  limits:
    memory: "512Mi"   # Killed if exceeds
    cpu: "1000m"      # Throttled if exceeds
```

**Memory:**
```
Request: Used for scheduling
Limit: Hard enforcement

Pod requests 256Mi, limit 512Mi
- Only scheduled on node with 256Mi available
- Can burst to 512Mi if available
- Killed (OOMKilled) if exceeds 512Mi
```

**CPU:**
```
Request: Guaranteed CPU time
Limit: Throttling threshold

Pod requests 500m, limit 1000m
- Guaranteed 50% of one core
- Can burst to 100% if available
- Throttled (slowed) if at limit while other pods need CPU
```

### Quality of Service Classes

```
Guaranteed:
- requests == limits for all containers
- Highest priority, last to be evicted

Burstable:
- At least one container has request or limit
- Medium priority

BestEffort:
- No requests or limits set
- First to be evicted under memory pressure
- Don't use in production
```

### Node Selectors and Affinity

```yaml
# Simple node selector
spec:
  nodeSelector:
    disk: ssd
    zone: us-east-1a

# Node affinity (more expressive)
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/arch
            operator: In
            values:
            - amd64
            - arm64

# Pod anti-affinity (spread pods across nodes)
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: web
          topologyKey: kubernetes.io/hostname
```

---

## Health Checks

### Liveness vs Readiness vs Startup

```
Liveness Probe:
- "Is the container alive?"
- Failed → Container restarted
- Use for detecting deadlocks

Readiness Probe:
- "Can the container handle traffic?"
- Failed → Removed from service endpoints
- Use for startup and temporary unavailability

Startup Probe:
- "Has the container started successfully?"
- Failed repeatedly → Container killed
- Use for slow-starting containers
```

### Probe Types

```yaml
# HTTP probe
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3

# TCP probe
livenessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10

# Exec probe
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
  initialDelaySeconds: 10
  periodSeconds: 10
```

### Common Mistake: Liveness Checking Dependencies

```yaml
# BAD: Liveness checks database connection
livenessProbe:
  httpGet:
    path: /health  # Returns 500 if DB is down
    port: 8080

# If DB is down:
# 1. Liveness fails
# 2. All pods restart
# 3. Pods come up, DB still down
# 4. Liveness fails again
# 5. CrashLoopBackOff
# 6. No pods available to serve traffic

# GOOD: Liveness checks only local health
# /health → always 200 if process is running
# /ready → checks dependencies

livenessProbe:
  httpGet:
    path: /alive   # Just checks process is responsive
    port: 8080

readinessProbe:
  httpGet:
    path: /ready   # Checks DB, cache, etc.
    port: 8080
```

---

## StatefulSets

For applications that need stable identities and persistent storage.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

**StatefulSet Properties:**
```
Stable Network Identity:
- Pods named: postgres-0, postgres-1, postgres-2
- DNS: postgres-0.postgres.namespace.svc.cluster.local

Stable Storage:
- Each pod gets its own PersistentVolumeClaim
- PVC survives pod restart/reschedule

Ordered Operations:
- Pods created in order: 0, then 1, then 2
- Pods terminated in reverse order
- Useful for leader election, cluster bootstrap
```

**When to Use StatefulSet:**
```
Use for:
- Databases (PostgreSQL, MySQL, MongoDB)
- Distributed systems needing stable IDs (Kafka, Elasticsearch)
- Applications that can't tolerate data loss

Don't use for:
- Stateless web applications (use Deployment)
- Applications that can share storage
- Single-instance databases (can use Deployment with PVC)
```

---

## Persistent Storage

### PersistentVolume and PersistentVolumeClaim

```yaml
# PersistentVolume (provisioned by admin or dynamically)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-data
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath:
    path: /data/pv-data  # For testing only

# PersistentVolumeClaim (requested by developer)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard

# Use in Pod
spec:
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-claim
  containers:
  - name: app
    volumeMounts:
    - name: data
      mountPath: /data
```

### Access Modes

```
ReadWriteOnce (RWO):
- Mounted read-write by single node
- Most common for databases

ReadOnlyMany (ROX):
- Mounted read-only by many nodes
- Good for shared config/assets

ReadWriteMany (RWX):
- Mounted read-write by many nodes
- Requires special storage (NFS, CephFS)
- Not supported by most cloud block storage
```

### StorageClass

```yaml
# Dynamic provisioning
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  iopsPerGB: "10"
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

---

## Namespaces

Logical isolation within a cluster.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

**Common Namespace Pattern:**
```
default      - Default namespace (avoid using)
kube-system  - Kubernetes system components
production   - Production workloads
staging      - Staging workloads
development  - Developer environments
monitoring   - Prometheus, Grafana, etc.
```

**Resource Quotas:**
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: development
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "50"
```

---

## Debugging Kubernetes

### Common Commands

```bash
# Get resources
kubectl get pods -n namespace
kubectl get pods -o wide  # More details, including node
kubectl get all           # All resource types

# Describe (detailed info + events)
kubectl describe pod pod-name

# Logs
kubectl logs pod-name
kubectl logs pod-name -c container-name  # Multi-container pod
kubectl logs pod-name --previous         # Previous instance
kubectl logs -f pod-name                 # Follow

# Execute into pod
kubectl exec -it pod-name -- /bin/sh
kubectl exec -it pod-name -c container -- /bin/sh

# Port forward for local access
kubectl port-forward pod-name 8080:80
kubectl port-forward svc/service-name 8080:80

# Events (cluster-wide troubleshooting)
kubectl get events --sort-by='.lastTimestamp'
```

### Common Issues

**ImagePullBackOff:**
```
Causes:
- Image doesn't exist
- Private registry, missing imagePullSecrets
- Rate limiting (Docker Hub)

kubectl describe pod pod-name
# Look at Events section for specific error

Fix:
- Verify image name/tag
- Add imagePullSecrets
- Use image from your own registry
```

**CrashLoopBackOff:**
```
Pod keeps crashing and restarting.

kubectl logs pod-name --previous
# See why previous instance crashed

Common causes:
- Application error at startup
- Missing environment variable
- Config file missing
- Liveness probe too aggressive
```

**Pending:**
```
Pod not scheduled.

kubectl describe pod pod-name
# Look for scheduling errors

Common causes:
- Insufficient resources on nodes
- Node selector doesn't match any node
- PVC not bound
- Taints without tolerations
```

**Not Ready:**
```
Pod running but not receiving traffic.

kubectl describe pod pod-name
# Check readiness probe status

Common causes:
- Readiness probe failing
- Dependency not available
- Slow startup (need longer initialDelaySeconds)
```

---

## When NOT to Use Kubernetes

### Signs You Don't Need It

```
1. Small team (< 5 engineers)
   - Kubernetes operational overhead may exceed benefits
   
2. Few services (< 3)
   - Docker Compose or single VM may suffice
   
3. No scaling requirements
   - Fixed load, predictable traffic
   
4. Simple deployment model
   - Deploy once a week, can tolerate brief downtime
   
5. Limited budget
   - Managed Kubernetes is expensive
   - Self-managed requires expertise
```

### Alternatives

```
Single VM + Docker Compose:
- Simple to manage
- Good for small applications
- Limited scaling

Platform-as-a-Service (Heroku, Render, Railway):
- No infrastructure management
- Higher per-unit cost, lower operational cost
- Good for startups

Serverless (Lambda, Cloud Functions):
- No servers to manage
- Auto-scaling to zero
- Different programming model

Managed Container Services (ECS, Cloud Run):
- Simpler than Kubernetes
- Less flexibility
- Good middle ground
```

---

## Summary

**Core Objects:**
- Pod: Smallest deployable unit
- Deployment: Manages ReplicaSets and Pods
- Service: Stable networking for Pods
- ConfigMap/Secret: Configuration management

**Key Concepts:**
- Every Pod gets an IP
- Services provide DNS-based discovery
- Resource requests affect scheduling
- Resource limits enforce boundaries
- Health probes determine traffic routing

**Debugging Process:**
1. `kubectl get pods` - What's the status?
2. `kubectl describe pod` - Why is it in that status?
3. `kubectl logs` - What's the application saying?
4. `kubectl exec` - Get inside and investigate
