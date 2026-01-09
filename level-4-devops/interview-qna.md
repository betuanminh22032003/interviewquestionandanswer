# Level 4: DevOps Interview Q&A

## Question 1: Linux — Explain the difference between processes, threads, and file descriptors

**Short Answer:**
Processes are isolated execution units with separate memory. Threads share process memory but have their own execution stack. File descriptors are integer handles to open files, sockets, or pipes.

**Deep Answer:**

A process is the fundamental unit of execution in Linux. When you run `./myapp`, the kernel creates a process with:
- Unique PID
- Separate virtual memory space (code, heap, stack, data segments)
- File descriptor table
- Signal handlers
- Environment variables
- Process credentials (UID, GID)

Processes are isolated. One process crashing doesn't affect others (unless they're parent-child).

```
Process A                    Process B
┌─────────────────┐         ┌─────────────────┐
│ Virtual Memory  │         │ Virtual Memory  │
│ ┌─────────────┐ │         │ ┌─────────────┐ │
│ │    Code     │ │         │ │    Code     │ │
│ │    Heap     │ │         │ │    Heap     │ │
│ │    Stack    │ │         │ │    Stack    │ │
│ └─────────────┘ │         │ └─────────────┘ │
│ FD Table        │         │ FD Table        │
│ 0 → stdin       │         │ 0 → stdin       │
│ 1 → stdout      │         │ 1 → stdout      │
│ 3 → socket      │         │ 3 → file        │
└─────────────────┘         └─────────────────┘
       ↑ Isolated ↑
```

Threads exist within a process. They share the process's memory space (code, heap, global data) but have their own:
- Stack
- Thread ID
- Registers
- Signal mask

```
Process with Threads
┌───────────────────────────────────────┐
│ Shared: Code, Heap, File Descriptors  │
│                                       │
│ Thread 1       Thread 2       Thread 3│
│ ┌───────┐     ┌───────┐     ┌───────┐│
│ │ Stack │     │ Stack │     │ Stack ││
│ │ TID   │     │ TID   │     │ TID   ││
│ └───────┘     └───────┘     └───────┘│
└───────────────────────────────────────┘
```

Threads are lightweight (faster to create than processes) but dangerous—a bug in one thread can corrupt shared memory and crash all threads.

File descriptors (FDs) are integers that represent open resources:
- 0: stdin
- 1: stdout
- 2: stderr
- 3+: opened files, sockets, pipes

When you `open("/etc/passwd", O_RDONLY)`, the kernel returns the lowest available FD (e.g., 3). All I/O operations use this integer: `read(3, buffer, size)`.

FD limits matter for servers:
```bash
# Per-process limit
ulimit -n  # Default often 1024

# System-wide limit
cat /proc/sys/fs/file-max

# Each connection = 1 FD
# 10,000 connections = 10,000 FDs needed
```

**Common Wrong Answers:**
- "Threads are just small processes" — No, threads share memory
- "Each thread has its own file descriptor table" — No, FD table is per-process
- "File descriptors are file paths" — No, they're integers pointing to kernel structures

**Follow-up Questions:**
1. What happens to child process FDs after fork()?
2. How does copy-on-write work with fork()?
3. What's the difference between select(), poll(), and epoll()?

---

## Question 2: Terraform — What is Terraform state and why does it matter?

**Short Answer:**
Terraform state is a file that maps real infrastructure to your configuration. Without state, Terraform doesn't know what it created and can't update or destroy resources correctly.

**Deep Answer:**

State answers: "What does Terraform manage?" Without state, Terraform has no memory between runs.

```
main.tf                     terraform.tfstate
┌─────────────────┐         ┌──────────────────────────────┐
│ resource "aws_  │         │ {                            │
│   instance" {   │  ─────> │   "resources": [{            │
│   ami = "..."   │  Plan   │     "type": "aws_instance",  │
│   instance_type │         │     "name": "web",           │
│ }               │         │     "attributes": {          │
└─────────────────┘         │       "id": "i-1234567890",  │
                            │       "ami": "ami-xxx"       │
                            │     }                        │
                            │   }]                         │
                            │ }                            │
                            └──────────────────────────────┘
```

Without state:
- `terraform plan` would try to create everything (no knowledge of existing)
- `terraform destroy` impossible (doesn't know what to destroy)
- No dependency ordering between resources
- No detection of drift

State contains sensitive data:
- Database passwords in attributes
- Private keys
- API responses

State storage options:
```hcl
# Local (default) — not for teams
terraform {
  backend "local" {
    path = "terraform.tfstate"
  }
}

# Remote — for teams
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

Remote backends provide:
- Shared access for team
- Locking (prevents concurrent modifications)
- Encryption at rest
- Versioning (rollback if state corrupted)

State locking is critical:
```
Without locking:
Developer A: terraform apply → reading state
Developer B: terraform apply → reading state
Developer A: → writing state (resource X created)
Developer B: → writing state (overwrites, loses X)
Result: Resource X exists but not in state = orphaned
```

State commands:
```bash
# View state
terraform state list
terraform state show aws_instance.web

# Remove from state (doesn't destroy resource)
terraform state rm aws_instance.web

# Import existing resource
terraform import aws_instance.web i-1234567890

# Move resource in state
terraform state mv aws_instance.web aws_instance.api
```

**Common Wrong Answers:**
- "State is just a cache, you can delete it" — Deletion orphans all resources
- "State only tracks resource IDs" — It tracks all attributes
- "Local state is fine for production" — Locking and sharing required

**Follow-up Questions:**
1. What is state drift and how do you handle it?
2. How would you migrate from local to remote state?
3. What happens if two people run apply at the same time?

---

## Question 3: CI/CD — Explain the difference between continuous integration, delivery, and deployment

**Short Answer:**
CI automatically builds and tests code on every commit. Continuous Delivery means code is always deployable (requires manual approval). Continuous Deployment automatically deploys every passing commit to production.

**Deep Answer:**

**Continuous Integration (CI):**
- Every commit triggers build + tests
- Fast feedback on broken code
- Prevents "works on my machine" issues

```
Developer commits → CI runs:
  ├── Build
  ├── Unit tests
  ├── Lint
  └── Static analysis

Result: Verified artifact (or failure notification)
```

CI catches problems early. Without CI, bugs accumulate until integration time ("integration hell").

**Continuous Delivery (CD):**
- Everything in CI, plus
- Artifact is deployable at any time
- Requires manual approval to deploy
- "Push button deploy to production"

```
CI passes → Deploy to staging → Tests pass → 
  Artifact ready → Human clicks "Deploy" → Production
```

Most companies do continuous delivery. The manual gate provides:
- Business timing control (don't deploy before launch event)
- Final human verification
- Compliance requirements

**Continuous Deployment:**
- Everything in CI + CD, plus
- Automatic deploy to production
- No human intervention
- Requires high test confidence

```
CI passes → Deploy staging → Tests pass → 
  Automatic deploy → Production
```

Few companies do true continuous deployment. Requirements:
- Excellent test coverage
- Feature flags for incomplete features
- Robust rollback automation
- Strong monitoring and alerting

```
              CI                    CD                  CD
         ┌─────────┐          ┌─────────┐         ┌─────────┐
Commit → │ Build   │ ───────→ │ Stage   │ ──?───→ │  Prod   │
         │ Test    │  Artifact │ Test    │ Manual  │ Deploy  │
         └─────────┘          └─────────┘  or     └─────────┘
                                          Auto

Continuous Integration: Build + Test
Continuous Delivery: + Staging deploy, human gate to prod
Continuous Deployment: + Automatic production deploy
```

Why companies choose Delivery over Deployment:
- Regulatory requirements (SOX, PCI)
- Low test confidence
- Complex rollback scenarios
- Business timing needs

**Common Wrong Answers:**
- "Continuous deployment means deploying frequently" — It means automatic, not just frequent
- "CI/CD is just Jenkins" — It's a practice, not a tool
- "Continuous delivery means daily deploys" — It means always ready, not frequency

**Follow-up Questions:**
1. How do you handle database migrations in continuous deployment?
2. What testing is required before trusting continuous deployment?
3. How do feature flags enable continuous deployment?

---

## Question 4: GitOps — What is GitOps and how does it differ from traditional CI/CD?

**Short Answer:**
GitOps uses Git as the single source of truth for infrastructure and applications. A GitOps operator pulls desired state from Git and reconciles the actual state to match. Traditional CI/CD pushes changes to the cluster.

**Deep Answer:**

Traditional CI/CD (Push model):
```
Developer → Commit → CI Build → CI runs kubectl apply → Cluster
                                     │
                                     └── CI pushes to cluster
                                         CI has cluster credentials
```

Problems:
- CI has production credentials (security risk)
- Cluster state can drift from Git
- No easy way to see "what's deployed"
- Manual kubectl changes bypass CI

GitOps (Pull model):
```
Developer → Commit → Git (source of truth)
                          │
                          ↓
                    GitOps Operator (ArgoCD, Flux)
                          │
                          ↓ Pulls and applies
                       Cluster
```

Key principles:
1. **Declarative**: Everything in Git as YAML
2. **Versioned**: Git history = deployment history
3. **Automatic**: Operator continuously reconciles
4. **Auditable**: Git log shows who changed what when

Benefits:
- **Security**: Cluster pulls, CI doesn't need cluster access
- **Drift detection**: Operator reverts manual changes
- **Easy rollback**: `git revert` rolls back deployment
- **Consistency**: Git is always accurate representation

ArgoCD example:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
spec:
  source:
    repoURL: https://github.com/org/manifests
    path: apps/myapp
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      selfHeal: true  # Revert manual changes
      prune: true     # Delete resources not in Git
```

Self-healing in action:
```bash
# Someone runs:
kubectl scale deployment myapp --replicas=1

# ArgoCD notices actual (1) != desired (3)
# ArgoCD reverts to 3 replicas
# Git is truth, manual change rejected
```

When to use GitOps:
- Kubernetes-native applications
- Infrastructure as code
- Multiple environments
- Audit requirements

When traditional CI/CD might be simpler:
- Simple deployments
- Non-Kubernetes targets
- Teams unfamiliar with GitOps concepts

**Common Wrong Answers:**
- "GitOps is just storing manifests in Git" — Pull-based reconciliation is key
- "GitOps requires ArgoCD" — Flux and others work too
- "GitOps replaces CI" — CI still builds artifacts, GitOps deploys them

**Follow-up Questions:**
1. How do you handle secrets in GitOps (can't commit to Git)?
2. What happens if Git is unavailable?
3. How do you promote changes across environments?

---

## Question 5: Secrets — How would you handle secrets in a Kubernetes application?

**Short Answer:**
Use External Secrets Operator to fetch from Vault/AWS Secrets Manager, or use Sealed Secrets for encrypted secrets in Git. Never commit plain secrets to Git.

**Deep Answer:**

**Bad approaches:**

1. Plain secrets in Git:
```yaml
apiVersion: v1
kind: Secret
data:
  password: cGFzc3dvcmQ=  # base64, not encryption!
```
Anyone with repo access sees secrets.

2. Environment variables in deployment:
```yaml
env:
  - name: DB_PASSWORD
    value: "mypassword"  # In Git!
```

3. Hardcoded in Docker image:
```dockerfile
ENV DB_PASSWORD=secret  # In every image layer
```

**Good approaches:**

**External Secrets Operator:**
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault
    kind: ClusterSecretStore
  target:
    name: database-credentials
  data:
    - secretKey: password
      remoteRef:
        key: secret/production/database
        property: password
```

Flow:
```
Git contains ExternalSecret (reference, not value)
  → ESO reads reference
  → ESO fetches from Vault
  → ESO creates Kubernetes Secret
  → App reads Secret
```

**Sealed Secrets:**
```bash
# Encrypt locally
kubeseal --format yaml < secret.yaml > sealed.yaml

# sealed.yaml safe for Git (encrypted)
# Only cluster can decrypt
```

**HashiCorp Vault with sidecar:**
```yaml
annotations:
  vault.hashicorp.com/agent-inject: "true"
  vault.hashicorp.com/role: "myapp"
  vault.hashicorp.com/agent-inject-secret-db: "secret/database"
```
Vault agent sidecar fetches and injects secrets as files.

**Best practices:**
1. Mount as files, not env vars (env visible in `/proc`)
2. Short-lived credentials when possible
3. Automatic rotation
4. Audit access

```yaml
# Mount as file (better)
volumeMounts:
  - name: secrets
    mountPath: /etc/secrets
    readOnly: true

# vs Environment (worse)
env:
  - name: PASSWORD
    valueFrom:
      secretKeyRef: ...
```

**Common Wrong Answers:**
- "Base64 encoding is secure" — It's encoding, not encryption
- "Private Git repos are secure enough" — Repos get cloned, leaked, breached
- "Store secrets in CI variables" — Often logged, visible in UI

**Follow-up Questions:**
1. How do you rotate secrets without downtime?
2. What's the difference between Vault dynamic secrets and static secrets?
3. How would you audit who accessed what secrets?

---

## Question 6: IAM — Explain least privilege and how you'd implement it in AWS

**Short Answer:**
Least privilege means granting only the minimum permissions needed. Implement via specific resource ARNs, action restrictions, and conditions. Use IAM Access Analyzer to find unused permissions.

**Deep Answer:**

Least privilege principle: Users and services should have only the permissions they need, nothing more.

**Bad policy:**
```json
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}
```
This is administrator access. A compromised service can do anything.

**Better policy:**
```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```
Still too broad—access to all S3 buckets.

**Good policy:**
```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "arn:aws:s3:::myapp-uploads/*"
}
```
Only read/write to specific bucket prefix.

**Even better with conditions:**
```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::myapp-uploads/*",
  "Condition": {
    "IpAddress": {"aws:SourceIp": "10.0.0.0/8"},
    "Bool": {"aws:SecureTransport": "true"}
  }
}
```
Only from VPC, only over HTTPS.

Implementation steps:
1. Start with no permissions
2. Run application, observe failures
3. Add specific permissions for failed actions
4. Use IAM Access Analyzer to identify unused permissions
5. Regular access reviews

Tools:
- **IAM Access Analyzer**: Finds unused permissions
- **CloudTrail**: See what actions were actually used
- **IAM Policy Simulator**: Test policies before applying

For services, use IAM roles, not users:
```
EC2: IAM Instance Profile
Lambda: Execution Role  
ECS: Task Role
EKS: IRSA (IAM Roles for Service Accounts)
```

```hcl
# Terraform example
resource "aws_iam_role" "app" {
  name = "myapp-role"
  assume_role_policy = data.aws_iam_policy_document.assume.json
}

resource "aws_iam_role_policy" "app" {
  role = aws_iam_role.app.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:GetObject"]
      Resource = ["arn:aws:s3:::${var.bucket}/${var.prefix}/*"]
    }]
  })
}
```

**Common Wrong Answers:**
- "Admin access is fine for dev environments" — Dev credentials get leaked too
- "We'll tighten permissions later" — Never happens
- "Service accounts should have full access to their service" — Still overprivileged

**Follow-up Questions:**
1. How do you handle emergency access (break-glass)?
2. What's the difference between identity-based and resource-based policies?
3. How do SCPs interact with IAM policies?

---

## Question 7: Infrastructure as Code — Why use Terraform modules?

**Short Answer:**
Modules enable reusable, tested, versioned infrastructure components. They reduce duplication, enforce standards, and make infrastructure composable.

**Deep Answer:**

Without modules:
```hcl
# dev/main.tf - 500 lines
# staging/main.tf - 500 lines (copy-paste, slightly different)
# prod/main.tf - 500 lines (copy-paste, slightly different)

# Problems:
# - Bug fix requires 3 changes
# - Configurations drift over time
# - No standardization
# - Testing requires testing each copy
```

With modules:
```hcl
# modules/web-service/main.tf
variable "name" {}
variable "environment" {}
variable "instance_type" {}

resource "aws_instance" "web" {
  ami           = data.aws_ami.latest.id
  instance_type = var.instance_type
  tags = {
    Name = "${var.name}-${var.environment}"
    # Standard tags enforced
  }
}

# Plus: security groups, ALB, auto-scaling, etc.
```

```hcl
# environments/dev/main.tf
module "api" {
  source        = "../../modules/web-service"
  name          = "api"
  environment   = "dev"
  instance_type = "t3.small"
}

# environments/prod/main.tf
module "api" {
  source        = "../../modules/web-service"
  name          = "api"
  environment   = "prod"
  instance_type = "t3.large"
}
```

Module versioning:
```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.0"  # Pinned version
  
  # Upgrade deliberately, not accidentally
}

module "internal" {
  source = "git::https://github.com/org/modules.git//vpc?ref=v2.0.0"
}
```

Module design principles:
1. **Single responsibility**: One module = one logical component
2. **Sensible defaults**: Work out of box, customize when needed
3. **Expose outputs**: Return IDs, ARNs for composition
4. **Document inputs**: Required vs optional, valid values

```hcl
# Good module interface
variable "instance_type" {
  type        = string
  description = "EC2 instance type"
  default     = "t3.micro"
  
  validation {
    condition     = can(regex("^t3\\.", var.instance_type))
    error_message = "Only t3 instances allowed."
  }
}

output "instance_id" {
  value       = aws_instance.this.id
  description = "ID of created instance"
}
```

Testing modules:
```hcl
# tests/main.tf
module "test" {
  source = "../modules/web-service"
  # Test configuration
}

# Run: terraform init && terraform plan
# Or use Terratest for integration tests
```

**Common Wrong Answers:**
- "Modules are just for organizing files" — They're for reuse and encapsulation
- "Always use public modules" — Internal modules enforce company standards
- "Modules add complexity" — They reduce complexity for consumers

**Follow-up Questions:**
1. How do you test Terraform modules?
2. When would you use workspaces vs separate directories?
3. How do you handle breaking changes in modules?

---

## Question 8: Observability — A deployment went out and latency increased. How do you troubleshoot?

**Short Answer:**
Check deployment changes, compare metrics before/after, identify which service/endpoint is slow, drill down with traces to find the bottleneck (DB, external call, code change).

**Deep Answer:**

Step 1: Verify the correlation
```
Deployment: 14:00
Latency spike: 14:05
Correlation confirmed → deployment likely cause
```

Step 2: What changed in deployment?
```bash
git diff HEAD~1 HEAD
# Code changes
# Dependency updates
# Configuration changes
```

Step 3: Compare metrics
```
Before deployment (13:00-14:00):
- p50: 50ms, p99: 200ms
- CPU: 30%
- DB connections: 50

After deployment (14:00-15:00):
- p50: 150ms, p99: 800ms  ← 3x increase
- CPU: 70%                 ← Higher CPU
- DB connections: 200      ← 4x connections!
```

Observation: CPU and DB connections increased. Likely DB-related.

Step 4: Identify slow endpoints
```
Endpoint latency breakdown:
/api/users       → 50ms (unchanged)
/api/orders      → 500ms (was 100ms) ← This one
/api/products    → 60ms (unchanged)
```

Step 5: Trace /api/orders
```
Trace for /api/orders (500ms total):
├── HTTP handler (2ms)
├── Auth middleware (5ms)
├── GetOrders service (490ms) ← Bottleneck
│   ├── Query orders (15ms)
│   ├── For each order: ← N+1 query!
│   │   ├── Query customer (10ms) × 50
│   │   └── Query items (10ms) × 50
│   └── Serialize (5ms)
└── Response (3ms)
```

Root cause: Code change introduced N+1 query pattern.

Step 6: Verify with rollback
```bash
# Roll back deployment
kubectl rollout undo deployment/orders-api

# Confirm latency returns to normal
# p50 back to 100ms → confirmed
```

Step 7: Fix and redeploy
```python
# Before (N+1):
orders = db.query(Order).all()
for order in orders:
    order.customer = db.query(Customer).get(order.customer_id)
    order.items = db.query(Item).filter_by(order_id=order.id).all()

# After (eager loading):
orders = db.query(Order)\
    .options(joinedload(Order.customer))\
    .options(joinedload(Order.items))\
    .all()
```

The three pillars help:
- **Metrics**: Spotted overall latency increase
- **Logs**: Could show slow query logs
- **Traces**: Identified exactly where time spent

**Common Wrong Answers:**
- "Roll back immediately without investigation" — Need to understand cause
- "Check logs first" — Metrics give faster overview
- "Must be infrastructure" — Code changes are common cause

**Follow-up Questions:**
1. How would you set up alerts to catch this earlier?
2. What if the latency increase was gradual, not sudden?
3. How do you prevent N+1 queries in code review?

---

## Red Flags in DevOps Interviews

**Process Red Flags:**
- No version control for infrastructure
- Manual deployments to production
- No rollback procedure
- "We just SSH in and fix it"

**Security Red Flags:**
- Secrets in environment variables or Git
- Shared admin credentials
- No network segmentation
- "Everyone has admin access for simplicity"

**Reliability Red Flags:**
- No monitoring or alerting
- Single points of failure
- No disaster recovery plan
- "We'll deal with scaling when we get there"

**Team Red Flags:**
- "DevOps is just ops renamed"
- No collaboration between dev and ops
- Blame culture for outages
- "We don't have time for automation"

---

## What Senior DevOps Engineers Demonstrate

**Technical:**
- Deep Linux/networking knowledge
- Infrastructure as code mastery
- CI/CD pipeline design
- Security-first mindset
- Troubleshooting methodology

**Operational:**
- Incident response experience
- Capacity planning
- Cost optimization
- Disaster recovery planning

**Soft skills:**
- Clear communication during incidents
- Documentation habits
- Mentoring ability
- Cross-team collaboration

**Mindset:**
- Automation over manual processes
- Measure everything
- Blameless postmortems
- Continuous improvement
