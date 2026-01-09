# CI/CD Pipelines

## The Core Distinction

**Continuous Integration (CI):** Automatically build and test code when changes are pushed. Catch bugs early, ensure code compiles, tests pass.

**Continuous Delivery (CD):** Automatically prepare code for release. Any commit that passes CI can be deployed to production with manual approval.

**Continuous Deployment:** Automatically deploy every change that passes CI. No manual approval. Requires high confidence in tests.

```
Developer commits → CI builds & tests → CD deploys to staging → Manual approval → Deploy to prod
                                                                      │
                                        Continuous Deployment: ───────┘ (automatic)
```

---

## Pipeline Design Principles

### 1. Fast Feedback

```
Bad pipeline:
Build → Unit tests → Integration tests → E2E tests → Security scan → Deploy
        (10 min)      (20 min)           (45 min)     (15 min)
Total: 90 minutes for feedback

Good pipeline:
Build + Unit tests → Integration tests → E2E tests → Security scan
(parallel: 10 min)   (parallel: 20 min)  (parallel: 45 min)
With caching: 25 minutes total

Fastest failing tests first:
- Lint/format (seconds)
- Unit tests (seconds to minutes)
- Integration tests (minutes)
- E2E tests (many minutes)
```

### 2. Immutable Artifacts

```
Bad:
CI: Build → Deploy to staging
CD: Build again → Deploy to prod
Problem: Different builds, "works in staging" issues

Good:
CI: Build → Create artifact (versioned)
CD (staging): Deploy artifact v1.2.3
CD (prod): Deploy same artifact v1.2.3
Guarantee: Exact same code in all environments
```

### 3. Environment Parity

```
Bad:
Dev: SQLite, no cache, DEBUG=true
Staging: MySQL, Redis, DEBUG=true
Prod: MySQL, Redis cluster, DEBUG=false
Problem: Bugs appear only in production

Good:
Dev: MySQL (Docker), Redis (Docker), DEBUG=true
Staging: MySQL, Redis, DEBUG=true (same config as prod)
Prod: MySQL, Redis, DEBUG=false
Only difference: Scale and debug flag
```

---

## Pipeline Stages

### Build Stage

```yaml
# GitHub Actions example
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Build package
        run: python -m build
      
      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: package
          path: dist/
```

### Test Stage

```yaml
  test:
    needs: build
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Run tests
        run: pytest --cov=myapp
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/test
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

### Security Scanning

```yaml
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Dependency vulnerabilities
      - name: Run Snyk
        uses: snyk/actions/python@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      
      # Container scanning
      - name: Run Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          severity: CRITICAL,HIGH
          exit-code: 1
      
      # Secret scanning
      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@v2
```

### Deploy Stage

```yaml
  deploy-staging:
    needs: [build, test, security]
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Download artifact
        uses: actions/download-artifact@v3
        with:
          name: package
      
      - name: Deploy to staging
        run: |
          # Deploy commands here
          kubectl set image deployment/myapp myapp=myapp:${{ github.sha }}
        env:
          KUBECONFIG: ${{ secrets.STAGING_KUBECONFIG }}
  
  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production  # Requires approval
    steps:
      - name: Deploy to production
        run: |
          kubectl set image deployment/myapp myapp=myapp:${{ github.sha }}
        env:
          KUBECONFIG: ${{ secrets.PROD_KUBECONFIG }}
```

---

## Artifact Management

### Why Artifacts Matter

```
Without artifacts:
- Build from source for each environment
- Different builds = different behavior
- Rollback means rebuild from old commit

With artifacts:
- Build once, deploy many times
- Exact same bytes everywhere
- Rollback = deploy previous artifact (seconds)
```

### Container Registry

```yaml
  build-image:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.meta.outputs.tags }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=sha
            type=ref,event=branch
            type=semver,pattern={{version}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Versioning Strategy

```
Semantic Versioning:
v1.2.3
│ │ │
│ │ └── Patch: Bug fixes, no API changes
│ └──── Minor: New features, backward compatible
└────── Major: Breaking changes

In CI:
- PR builds: myapp:pr-123-abc1234
- Branch builds: myapp:main-abc1234
- Release: myapp:v1.2.3 and myapp:latest

Image tags:
ghcr.io/org/myapp:v1.2.3          # Release
ghcr.io/org/myapp:main-abc1234    # Branch
ghcr.io/org/myapp:abc1234         # Commit SHA
ghcr.io/org/myapp:latest          # Points to latest release
```

---

## Environment Promotion

### Pattern: Stage Gates

```
Code → Build → [Dev] → [Staging] → [Production]
                 │         │            │
                 │         │            └── Manual approval
                 │         └── Automated tests
                 └── Automatic deployment
```

### Configuration Per Environment

```yaml
# Using GitHub Environments
jobs:
  deploy:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [staging, production]
    environment: ${{ matrix.environment }}
    
    steps:
      - name: Deploy
        run: |
          # Environment-specific secrets are automatically available
          echo "Deploying to ${{ matrix.environment }}"
          echo "API URL: ${{ secrets.API_URL }}"
        env:
          ENVIRONMENT: ${{ matrix.environment }}
```

```yaml
# Environment-specific config files
deploy:
  steps:
    - name: Apply environment config
      run: |
        kubectl apply -f k8s/base/
        kubectl apply -f k8s/overlays/${{ inputs.environment }}/
```

### Feature Flags for Gradual Rollout

```python
# Instead of deploying to small % of servers,
# deploy everywhere but enable for % of users

if feature_flags.is_enabled('new_checkout', user_id):
    return new_checkout_flow()
else:
    return old_checkout_flow()

# CI/CD deploys code immediately
# Feature enabled gradually: 1% → 10% → 50% → 100%
# Problem? Disable flag instantly (no deployment needed)
```

---

## Rollback Strategies

### Artifact Rollback

```yaml
# Rollback to previous version
rollback:
  runs-on: ubuntu-latest
  inputs:
    version:
      description: 'Version to rollback to'
      required: true
  
  steps:
    - name: Deploy previous version
      run: |
        kubectl set image deployment/myapp \
          myapp=ghcr.io/org/myapp:${{ inputs.version }}
        kubectl rollout status deployment/myapp
```

### Kubernetes Native Rollback

```bash
# View history
kubectl rollout history deployment/myapp

# Rollback to previous
kubectl rollout undo deployment/myapp

# Rollback to specific revision
kubectl rollout undo deployment/myapp --to-revision=3

# Check status
kubectl rollout status deployment/myapp
```

### Database Migrations

```
Problem: Code rollback doesn't rollback database schema

Solution: Forward-only migrations with compatibility window

Deploy v1: Uses column 'status'
Deploy v2: Uses columns 'status' AND 'new_status' (write both)
Migration: Copy 'status' to 'new_status'
Deploy v3: Uses only 'new_status' (drop 'status')

If v2 fails: Rollback to v1 (still works with 'status')
If v3 fails: Rollback to v2 (still works with both)
```

---

## Secrets in Pipelines

### Never Hardcode

```yaml
# NEVER
env:
  DATABASE_PASSWORD: secretpassword123
  API_KEY: sk_live_abc123

# ALWAYS
env:
  DATABASE_PASSWORD: ${{ secrets.DATABASE_PASSWORD }}
  API_KEY: ${{ secrets.API_KEY }}
```

### Secret Types

```
Repository secrets: Available to all workflows in repo
Environment secrets: Only when deploying to specific environment
Organization secrets: Shared across repos

Example:
- DOCKERHUB_TOKEN: Organization secret (shared)
- STAGING_DATABASE_URL: Environment secret (staging only)
- PROD_DATABASE_URL: Environment secret (production only)
```

### Masking Secrets

```yaml
# Secrets are automatically masked in logs
- run: echo ${{ secrets.API_KEY }}
# Output: ***

# Custom masking
- run: |
    token=$(get-dynamic-token)
    echo "::add-mask::$token"
    # Now $token is masked in all subsequent logs
```

### Rotating Secrets

```
1. Generate new secret
2. Add new secret to CI (keep old one)
3. Deploy application that accepts both
4. Remove old secret from application
5. Remove old secret from CI

For zero-downtime rotation:
- Application should accept both old and new
- Or use external secrets manager (auto-rotation)
```

---

## Pipeline Optimization

### Caching

```yaml
# Dependency caching
- uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'
    cache-dependency-path: requirements.txt

# Docker layer caching
- uses: docker/build-push-action@v5
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max

# Custom caching
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
```

### Parallelization

```yaml
# Run independent jobs in parallel
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: npm run lint
  
  test-unit:
    runs-on: ubuntu-latest
    steps:
      - run: npm test
  
  test-integration:
    runs-on: ubuntu-latest
    steps:
      - run: npm run test:integration
  
  # Only run after all parallel jobs complete
  deploy:
    needs: [lint, test-unit, test-integration]
    runs-on: ubuntu-latest
    steps:
      - run: deploy.sh
```

### Matrix Builds

```yaml
# Test across multiple versions/platforms
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest]
        python-version: ['3.9', '3.10', '3.11']
      fail-fast: false  # Continue other matrix jobs if one fails
    
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pytest
```

### Conditional Execution

```yaml
# Skip CI for documentation changes
jobs:
  test:
    if: |
      !contains(github.event.head_commit.message, '[skip ci]') &&
      !startsWith(github.head_ref, 'docs/')
    
  # Only deploy on main branch
  deploy:
    if: github.ref == 'refs/heads/main'
    
  # Only on pull requests
  review:
    if: github.event_name == 'pull_request'
```

---

## Pipeline Patterns

### Trunk-Based Development

```
Main branch is always deployable.
Short-lived feature branches (< 2 days).
Merge frequently.

developer/feature → main → auto-deploy
         │              │
    PR + Review    CI + CD

Benefits:
- Fewer merge conflicts
- Faster feedback
- Always releasable
```

### GitFlow (for longer release cycles)

```
main: Production
develop: Integration
feature/*: New features
release/*: Release preparation
hotfix/*: Emergency fixes

feature/* → develop → release/* → main
                          │
                     Testing/QA

Better for:
- Mobile apps (app store review)
- Enterprise software (scheduled releases)
```

### Monorepo Pipelines

```yaml
# Only build what changed
on:
  push:
    paths:
      - 'services/api/**'
      - 'packages/shared/**'

jobs:
  detect-changes:
    outputs:
      api: ${{ steps.changes.outputs.api }}
      frontend: ${{ steps.changes.outputs.frontend }}
    steps:
      - uses: dorny/paths-filter@v2
        id: changes
        with:
          filters: |
            api:
              - 'services/api/**'
              - 'packages/shared/**'
            frontend:
              - 'services/frontend/**'
              - 'packages/shared/**'
  
  build-api:
    needs: detect-changes
    if: needs.detect-changes.outputs.api == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: build-api.sh
```

---

## Monitoring Pipelines

### Key Metrics

```
Lead Time: Commit → Production
- How long to deliver value?
- Target: < 1 day

Deployment Frequency: Deploys per day/week
- How often can you ship?
- Target: Multiple per day

Mean Time to Recovery (MTTR): Incident → Resolution
- How fast can you fix issues?
- Target: < 1 hour

Change Failure Rate: Failed deploys / Total deploys
- How reliable are your changes?
- Target: < 5%
```

### Pipeline Notifications

```yaml
jobs:
  deploy:
    steps:
      - name: Deploy
        run: deploy.sh
      
      - name: Notify success
        if: success()
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d '{"text":"✅ Deployed ${{ github.sha }} to production"}'
      
      - name: Notify failure
        if: failure()
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d '{"text":"❌ Deploy failed for ${{ github.sha }}"}'
```

---

## Summary

**CI/CD Principles:**
- Fast feedback (fail fast)
- Immutable artifacts (build once, deploy many)
- Environment parity (same config everywhere)
- Automated testing (confidence to deploy)

**Pipeline Structure:**
1. Build and test (parallel where possible)
2. Create versioned artifact
3. Deploy to staging (automatic)
4. Deploy to production (manual approval or automatic)

**Best Practices:**
- Never hardcode secrets
- Cache dependencies
- Run tests in parallel
- Version your artifacts
- Plan for rollbacks
- Monitor pipeline metrics

**Common Mistakes:**
- Building separately for each environment
- Skipping staging
- Manual steps in pipeline
- No rollback strategy
- Slow feedback loops
