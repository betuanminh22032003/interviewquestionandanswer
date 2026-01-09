# Containerization Deep Dive

## The Real Problem Containers Solve

Containers solve the "works on my machine" problem by packaging code with its dependencies into a portable unit. But more importantly, they enable:

1. **Consistent environments** from development to production
2. **Resource isolation** without VM overhead
3. **Fast startup times** for scaling and deployment
4. **Immutable artifacts** that can be versioned and rolled back

If you think containers are just lightweight VMs, you will make fundamental architectural mistakes.

---

## Docker Image Layers: Why They Matter

### How Layers Work

```
Dockerfile:
FROM python:3.11-slim          # Layer 1: Base image
WORKDIR /app                   # Layer 2: Set working directory
COPY requirements.txt .        # Layer 3: Copy requirements file
RUN pip install -r requirements.txt  # Layer 4: Install dependencies
COPY . .                       # Layer 5: Copy application code
CMD ["python", "app.py"]       # Layer 6: Set command

Each instruction creates a new layer.
Layers are cached and shared between images.
```

### Layer Caching in Practice

```
Build 1: All layers built from scratch
Build 2: Only change app.py

If Dockerfile is ordered correctly:
- Layers 1-4: Cached (no rebuild)
- Layer 5-6: Rebuilt

If Dockerfile copies code before dependencies:
COPY . .                           # Any file change invalidates this
RUN pip install -r requirements.txt  # Must reinstall every build

Bad: Every code change reinstalls all dependencies
```

### Optimizing Layer Order

```dockerfile
# Bad: Code changes invalidate dependency layer
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]

# Good: Dependencies cached unless requirements.txt changes
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

---

## Multi-Stage Builds

### The Problem

```dockerfile
# Results in 1.2GB image
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["node", "dist/index.js"]

# Image contains:
# - Full Node.js with npm
# - All dev dependencies
# - Source code
# - Build tools
# But only needs: Node runtime + dist/ folder
```

### The Solution: Multi-Stage

```dockerfile
# Build stage
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:18-slim
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/index.js"]

# Result: ~150MB image
# Contains only what's needed to run
```

### Go Example (Even More Dramatic)

```dockerfile
# Build stage
FROM golang:1.21 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

# Production stage
FROM scratch
COPY --from=builder /app/main /main
CMD ["/main"]

# Result: ~10MB image (just the binary)
# No shell, no package manager, minimal attack surface
```

---

## Container Resource Limits

### Why Limits Matter

```
Without limits:
- Container can consume all host memory
- OOM killer may kill random processes
- One misbehaving container affects all others

With limits:
- Container is killed if it exceeds memory limit
- Predictable behavior
- Fair resource sharing
```

### Memory Limits

```yaml
# Docker Compose
services:
  app:
    image: myapp
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M
```

```yaml
# Kubernetes
resources:
  requests:
    memory: "256Mi"  # Scheduler uses this for placement
  limits:
    memory: "512Mi"  # Container killed if exceeded (OOMKilled)
```

**What Happens When Limit Is Exceeded:**
```
Container exceeds 512Mi memory limit

Kubernetes:
1. Container is killed (OOMKilled)
2. Pod restarts (based on restartPolicy)
3. If repeated: CrashLoopBackOff

Docker:
1. Container killed by OOM killer
2. Exit code 137 (128 + 9 = SIGKILL)
```

### CPU Limits

```yaml
resources:
  requests:
    cpu: "250m"      # 0.25 CPU cores
  limits:
    cpu: "500m"      # 0.5 CPU cores
```

**CPU Throttling vs Memory OOM:**
```
Memory: Hard limit. Exceed = killed.
CPU: Soft limit. Exceed = throttled (slowed down).

CPU throttling symptoms:
- Increased latency
- Request timeouts
- Application appears "stuck" periodically

Check with:
kubectl top pods
cat /sys/fs/cgroup/cpu/cpu.stat  # nr_throttled
```

### Request vs Limit

```
REQUEST: Guaranteed minimum resources
- Used for scheduling decisions
- Pod won't be placed on node without available request

LIMIT: Maximum allowed resources  
- Enforced by kernel
- Memory: OOMKilled if exceeded
- CPU: Throttled if exceeded

Setting them equal = Guaranteed QoS
Setting limits higher = Burstable QoS

Common mistake:
- No requests: Pod placed anywhere, may be evicted
- No limits: Pod can consume unlimited resources
```

---

## Container Networking

### Network Modes (Docker)

```
Bridge (default):
- Container gets IP on docker0 bridge network
- Isolated from host network
- Port mapping required to expose services

Host:
- Container shares host network namespace
- No port mapping needed
- No isolation (security concern)

None:
- No networking
- For containers that don't need network

Overlay:
- Multi-host networking
- Used in Docker Swarm / Kubernetes
```

### Port Mapping

```yaml
# docker-compose.yml
services:
  web:
    ports:
      - "8080:80"      # host:container
      # Host port 8080 → Container port 80
      
      - "80"           # Random host port → Container 80
      
      - "127.0.0.1:8080:80"  # Only localhost can access
```

### Container DNS

```yaml
# docker-compose.yml
services:
  web:
    depends_on:
      - db
  db:
    image: postgres

# 'web' can reach 'db' by hostname:
# postgresql://db:5432/mydb
# Docker's embedded DNS resolves 'db' to container IP
```

---

## Container Security

### Don't Run as Root

```dockerfile
# Bad: Runs as root by default
FROM python:3.11-slim
COPY app.py /app/
CMD ["python", "/app/app.py"]

# Good: Create non-root user
FROM python:3.11-slim
RUN useradd -r -s /bin/false appuser
WORKDIR /app
COPY --chown=appuser:appuser app.py .
USER appuser
CMD ["python", "app.py"]
```

### Read-Only Filesystem

```yaml
# docker-compose.yml
services:
  app:
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
```

```yaml
# Kubernetes
securityContext:
  readOnlyRootFilesystem: true
```

### Minimize Attack Surface

```dockerfile
# Bad: Full OS with package manager
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3
COPY app.py /app/
CMD ["python3", "/app/app.py"]

# Better: Minimal base image
FROM python:3.11-slim
COPY app.py /app/
CMD ["python", "/app/app.py"]

# Best: Distroless (no shell, no package manager)
FROM python:3.11-slim AS builder
COPY requirements.txt .
RUN pip install --target=/install -r requirements.txt
COPY app.py /app/

FROM gcr.io/distroless/python3
COPY --from=builder /install /usr/local/lib/python3.11/site-packages
COPY --from=builder /app /app
CMD ["/app/app.py"]
```

### Scan Images for Vulnerabilities

```bash
# Using Trivy
trivy image myapp:latest

# Output:
# myapp:latest (debian 11.6)
# Total: 45 (UNKNOWN: 0, LOW: 23, MEDIUM: 15, HIGH: 5, CRITICAL: 2)
# 
# Library Vulnerabilities:
# requests 2.28.0 - CVE-2023-32681 (HIGH)

# Integrate into CI:
trivy image --exit-code 1 --severity CRITICAL myapp:latest
```

---

## Docker Build Best Practices

### .dockerignore

```
# .dockerignore
.git
.gitignore
node_modules
*.log
.env
.env.*
__pycache__
*.pyc
.pytest_cache
.coverage
README.md
docker-compose*.yml
Dockerfile*
```

**Why It Matters:**
```
Without .dockerignore:
COPY . .  # Copies everything including node_modules

Problems:
- Huge build context (slow builds)
- Secrets in .env files copied to image
- Local node_modules overwrites installed ones
```

### Pin Versions

```dockerfile
# Bad: Tag can change
FROM python:latest
RUN pip install flask

# Better: Pinned version
FROM python:3.11-slim
RUN pip install flask==2.3.2

# Best: Pinned with hash
FROM python:3.11-slim@sha256:abc123...
COPY requirements.txt .
RUN pip install -r requirements.txt
# requirements.txt has pinned versions with hashes
```

### Single Responsibility

```dockerfile
# Bad: Multiple processes
FROM ubuntu:22.04
RUN apt-get install -y nginx supervisor python3
COPY supervisord.conf /etc/supervisor/conf.d/
COPY app.py /app/
CMD ["supervisord", "-n"]

# Good: One process per container
# web container
FROM nginx:alpine
COPY nginx.conf /etc/nginx/nginx.conf

# app container
FROM python:3.11-slim
COPY app.py /app/
CMD ["python", "/app/app.py"]

# Run together with docker-compose or Kubernetes pod
```

### Health Checks

```dockerfile
FROM python:3.11-slim
COPY app.py /app/
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
CMD ["python", "/app/app.py"]
```

```yaml
# Kubernetes
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## Common Container Mistakes

### 1. Storing State in Containers

```
Containers are ephemeral.
When container restarts, filesystem resets.

Bad:
- SQLite database file in container
- Upload files stored in container
- Application logs only in container

Good:
- Mount volumes for persistent data
- Use external databases
- Stream logs to stdout (collected by orchestrator)
```

### 2. Hardcoding Configuration

```dockerfile
# Bad: Environment-specific values in image
ENV DATABASE_URL=postgres://prod-db:5432/myapp
ENV API_KEY=secret123

# Good: Configuration at runtime
# No ENV in Dockerfile for secrets
# Pass at runtime:
docker run -e DATABASE_URL=... -e API_KEY=... myapp
```

### 3. Fat Images

```
Check your image size:
docker images myapp

If >500MB for a simple app, something's wrong:
- Build tools included in production image
- Dev dependencies installed
- Large base image
- Unnecessary files copied

Use multi-stage builds.
Use slim/alpine base images.
Review what's actually needed.
```

### 4. Ignoring Build Cache

```bash
# This invalidates cache unnecessarily:
COPY . .                           # Changed file? Rebuild everything below
RUN pip install -r requirements.txt

# Builds take 5 minutes instead of 30 seconds.

# Order by change frequency:
# 1. System dependencies (rarely change)
# 2. Language dependencies (occasionally change)
# 3. Application code (frequently changes)
```

---

## Docker vs Kubernetes Contexts

### When Docker Compose Is Enough

```
Use Docker Compose when:
- Single host deployment
- Development environments
- Small applications (< 5 services)
- No need for auto-scaling
- Simple networking requirements

docker-compose.yml:
version: '3.8'
services:
  web:
    build: .
    ports:
      - "8080:8080"
  db:
    image: postgres:15
    volumes:
      - db-data:/var/lib/postgresql/data
volumes:
  db-data:
```

### When You Need Kubernetes

```
Use Kubernetes when:
- Multi-host deployment
- Auto-scaling requirements
- Complex deployment strategies (canary, blue-green)
- Self-healing requirements
- Multi-environment (dev/staging/prod) with same tooling
- Team managing many services

The overhead is significant:
- Learning curve
- Cluster management
- YAML complexity
- Debugging difficulty

Don't use Kubernetes just because it's popular.
```

---

## Summary

**Image Optimization:**
- Order Dockerfile instructions by change frequency
- Use multi-stage builds
- Use minimal base images
- Create .dockerignore

**Resource Management:**
- Always set memory limits
- Set CPU requests for scheduling
- Monitor for throttling and OOM

**Security:**
- Don't run as root
- Use read-only filesystems where possible
- Scan images for vulnerabilities
- Minimize attack surface

**Operations:**
- Health checks for orchestrator integration
- Logs to stdout
- Configuration at runtime, not build time
- Treat containers as immutable
