# Level 4: DevOps Engineer

## Who This Level Is For

You can design and build distributed systems. Now you need to understand the infrastructure that runs them: how to provision it, secure it, deploy to it, and maintain it without heroics.

This level is about automation and operational excellence.

---

## The DevOps Mindset

DevOps is not a role—it is a practice. It means:

1. **Infrastructure as Code:** Everything is version-controlled and reproducible
2. **Automation:** Manual steps are eliminated wherever possible
3. **Continuous Delivery:** Code can be deployed to production at any time
4. **Monitoring and Feedback:** Systems are observable, issues are detected early
5. **Shared Responsibility:** Developers own their services in production

If you think DevOps means "ops team that also writes scripts," you are missing the point.

---

## What You Will Learn

### Linux Fundamentals
- File permissions and ownership
- Process management
- Systemd services
- Networking basics
- Performance troubleshooting

### Terraform and Infrastructure as Code
- State management
- Module design
- Provider patterns
- State locking and collaboration
- Import and drift detection

### CI/CD Pipelines
- Build vs Deploy distinction
- Pipeline design patterns
- Artifact management
- Environment promotion
- Rollback strategies

### GitOps with ArgoCD
- Declarative deployments
- Sync strategies
- Multi-environment management
- Secret handling
- Disaster recovery

### Security
- Secrets management
- Certificate management
- Cloud IAM
- Least privilege principle
- Security scanning in pipelines

---

## Key Concepts

### Everything Is Code

```
Traditional Operations:
1. SSH into server
2. Manually install packages
3. Edit configuration files
4. Restart services
5. Document changes in wiki
6. Hope you can reproduce it

Infrastructure as Code:
1. Write Terraform/Ansible/Pulumi code
2. Code review changes
3. Apply through CI/CD
4. Version controlled history
5. Can recreate entire infrastructure from scratch
```

### Immutable Infrastructure

```
Mutable (Traditional):
Server starts with OS v1
  → Upgrade to OS v2
    → Install package A
      → Upgrade package A
        → Install package B
          → ...
Server state is unknown accumulation of changes.
"Configuration drift"

Immutable:
Server v1: OS + packages (frozen)
  ↓ need change?
Build NEW server v2: OS + updated packages
  ↓ deploy
Replace v1 with v2
  ↓ verify
Terminate v1

Server state is always known.
Rollback = deploy previous version.
```

### Shift Left

```
Traditional:
Code → Build → Test → Security Scan → Deploy
                                 ↑
                          Issues found here
                          Expensive to fix

Shift Left:
Security Scan → Code Review → Build → Test → Deploy
     ↑             ↑
Issues found early
Cheap to fix
```

---

## Level 4 Topics

| Document | Focus Areas |
|----------|-------------|
| [Linux Fundamentals](linux-fundamentals.md) | Permissions, processes, systemd, networking |
| [Terraform and IaC](terraform-iac.md) | State, modules, providers, collaboration |
| [CI/CD Pipelines](cicd.md) | Pipeline design, artifacts, environments |
| [GitOps with ArgoCD](gitops-argocd.md) | Declarative deployment, sync strategies |
| [Secrets Management](secrets-security.md) | Vault, External Secrets, certificate management |
| [Cloud IAM](cloud-iam.md) | Identity, roles, policies, least privilege |
| [Interview Q&A](interview-qna.md) | Practice questions for this level |

---

## Before and After: Level 4 Transformation

**Before Level 4:**
- "I'll just SSH in and fix it"
- Manual deployments with runbooks
- Secrets in config files
- "It works in staging"
- Fear of deploying on Friday

**After Level 4:**
- "Let me push a fix through the pipeline"
- Automated deployments with rollback
- Secrets from vault, rotated automatically
- Identical environments, reproducible issues
- Deploy any time, confidence in rollback

---

## Self-Assessment Questions

Before moving to Level 5, you should be able to answer:

1. What is Terraform state and why is remote state important?
2. How do you handle secrets in CI/CD pipelines?
3. What is the difference between CI and CD?
4. How does ArgoCD know when to sync?
5. What is the principle of least privilege?
6. How do you debug a failing systemd service?
7. What happens when Terraform plan shows a resource will be destroyed?
8. How do you rotate secrets without downtime?

If any of these are unclear, spend more time with the materials before proceeding.

---

## Common Mistakes at This Level

### 1. Manual Changes in Production

```
"I'll just quickly fix this in production"

Problems:
- Change is not tracked
- Cannot be reproduced
- Will be overwritten by next deployment
- Others don't know about it

Rule: ALL changes through code and pipelines.
Emergency? Create a fast-track pipeline, not SSH access.
```

### 2. Storing Secrets in Git

```
# NEVER
database_password = "secretpassword123"
api_key = "sk_live_abc123"

# Even in "private" repos
# Even base64 encoded
# Even encrypted with weak key

# INSTEAD
database_password = var.database_password  # From Vault/Secrets Manager
api_key = data.aws_secretsmanager_secret.api_key.value
```

### 3. Not Testing Infrastructure Changes

```
# Dangerous
terraform apply -auto-approve

# Safe
terraform plan -out=tfplan    # Review the plan
terraform apply tfplan        # Apply reviewed plan

# Safer
terraform plan -out=tfplan
# PR review of plan output
# Only approved plans can be applied
```

### 4. Environment-Specific Code

```
# Bad
resource "aws_instance" "web" {
  instance_type = "t3.large"  # Hardcoded for prod
}

# Good
resource "aws_instance" "web" {
  instance_type = var.instance_type  # Different per environment
}

# Different tfvars per environment:
# environments/dev.tfvars:   instance_type = "t3.small"
# environments/prod.tfvars:  instance_type = "t3.large"
```

---

## Progression Path

```
Level 3: "I can design distributed systems"
    │
    ▼
Level 4: "I can build and operate the infrastructure those systems run on"
    │
    ▼
Level 5: "I can ensure those systems are reliable and make informed trade-offs"
```

DevOps skills are force multipliers. A developer who understands infrastructure can ship faster, debug issues across the stack, and design systems that are operable from day one.

---

## Tools You Should Know

### Must Know
- **Terraform** or Pulumi (Infrastructure as Code)
- **GitHub Actions** or GitLab CI (CI/CD)
- **Docker** (Containerization)
- **Kubernetes** (Orchestration)
- **Linux command line** (Operations)

### Should Know
- **ArgoCD** or Flux (GitOps)
- **Vault** or cloud secrets managers
- **Prometheus/Grafana** (Monitoring)
- **Ansible** (Configuration management)

### Nice to Know
- **Crossplane** (Kubernetes-native IaC)
- **Backstage** (Developer portal)
- **OPA/Gatekeeper** (Policy enforcement)
- **Cosign/Sigstore** (Supply chain security)

Focus on understanding concepts deeply. Tools change, principles persist.
