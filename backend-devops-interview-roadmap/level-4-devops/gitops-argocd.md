# GitOps with ArgoCD

## What GitOps Is

GitOps uses Git as the single source of truth for declarative infrastructure and applications. The actual state is automatically reconciled to match the desired state in Git.

```
Traditional deployment:
Developer → CI builds → CI pushes to cluster
                        └── "Push" model

GitOps:
Developer → Git (desired state) ← Operator reads and applies
                                  └── "Pull" model

Key differences:
- Git is the source of truth, not CI
- Cluster pulls changes, not pushed to
- Drift is automatically corrected
- Complete audit trail in Git
```

---

## ArgoCD Core Concepts

### Application

An Application in ArgoCD represents a deployed instance of your manifests.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: https://github.com/org/manifests
    targetRevision: main
    path: apps/my-app
  
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Project

Projects provide logical grouping and access control.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  description: Production applications
  
  # Allowed source repos
  sourceRepos:
    - https://github.com/org/manifests
  
  # Allowed destinations
  destinations:
    - namespace: production
      server: https://kubernetes.default.svc
    - namespace: production-*
      server: https://kubernetes.default.svc
  
  # Allowed cluster resources
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace
  
  # Denied resources
  namespaceResourceBlacklist:
    - group: ''
      kind: Secret  # Secrets managed by External Secrets
```

### Repository

```yaml
# Add private repository
apiVersion: v1
kind: Secret
metadata:
  name: private-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  url: https://github.com/org/private-manifests
  username: argocd
  password: ghp_xxxxxxxxxxxx  # Or use SSH key
```

---

## Sync Strategies

### Manual Sync

```yaml
# Default: Manual sync required
spec:
  syncPolicy: {}

# Sync via UI, CLI, or API
argocd app sync my-app
```

### Automated Sync

```yaml
spec:
  syncPolicy:
    automated:
      prune: true      # Delete resources not in Git
      selfHeal: true   # Revert manual changes
      allowEmpty: false  # Don't sync if manifests are empty
```

**prune: true**
```
What happens:
- You delete a Deployment from Git
- ArgoCD deletes it from cluster

Without prune:
- Orphaned resources remain in cluster
- Git becomes inaccurate representation
```

**selfHeal: true**
```
What happens:
- Someone manually edits a Deployment (kubectl edit)
- ArgoCD reverts it to match Git

Without selfHeal:
- Manual changes persist until next sync
- Drift between Git and cluster
```

### Sync Options

```yaml
spec:
  syncPolicy:
    syncOptions:
      - CreateNamespace=true     # Create namespace if missing
      - PrunePropagationPolicy=foreground  # Wait for dependents
      - PruneLast=true           # Prune after other syncs
      - ApplyOutOfSyncOnly=true  # Only sync changed resources
```

### Sync Waves and Hooks

```yaml
# Deploy in order using waves
apiVersion: v1
kind: Namespace
metadata:
  name: my-app
  annotations:
    argocd.argoproj.io/sync-wave: "-1"  # First

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: config
  annotations:
    argocd.argoproj.io/sync-wave: "0"  # Second

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  annotations:
    argocd.argoproj.io/sync-wave: "1"  # Third
```

```yaml
# Hooks for lifecycle events
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
        - name: migrate
          image: myapp:v1
          command: ["./migrate.sh"]
      restartPolicy: Never

# Hook types:
# PreSync: Before sync
# Sync: During sync
# PostSync: After successful sync
# SyncFail: After failed sync
```

---

## Multi-Environment Management

### Directory Structure

```
manifests/
├── base/                    # Shared resources
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
├── overlays/
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── patches/
│   │       └── replica-count.yaml
│   ├── staging/
│   │   └── kustomization.yaml
│   └── production/
│       ├── kustomization.yaml
│       └── patches/
│           ├── replica-count.yaml
│           └── resources.yaml
```

### Kustomize Overlays

```yaml
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: app
          image: myapp:v1
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
```

```yaml
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namespace: production

patches:
  - path: patches/replica-count.yaml
  - path: patches/resources.yaml

images:
  - name: myapp
    newTag: v1.2.3
```

```yaml
# overlays/production/patches/replica-count.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 5
```

### ApplicationSet for Multiple Environments

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: my-app
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - env: dev
            cluster: https://dev-cluster
          - env: staging
            cluster: https://staging-cluster
          - env: production
            cluster: https://prod-cluster
  
  template:
    metadata:
      name: 'my-app-{{env}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/org/manifests
        targetRevision: main
        path: 'overlays/{{env}}'
      destination:
        server: '{{cluster}}'
        namespace: my-app
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

### Git Branch Strategy

```yaml
# Option 1: Branch per environment
# - main → production
# - staging → staging
# - develop → dev

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-prod
spec:
  source:
    repoURL: https://github.com/org/manifests
    targetRevision: main
    path: apps/my-app

---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-staging
spec:
  source:
    repoURL: https://github.com/org/manifests
    targetRevision: staging
    path: apps/my-app

# Option 2: Directory per environment (recommended)
# - Single branch (main)
# - Directory structure provides environment config

spec:
  source:
    targetRevision: main
    path: overlays/production  # or staging, dev
```

---

## Secret Management

### The Problem

```yaml
# Don't do this!
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
data:
  password: c2VjcmV0cGFzc3dvcmQ=  # In Git! Bad!

# Even base64 is readable:
# echo "c2VjcmV0cGFzc3dvcmQ=" | base64 -d
# secretpassword
```

### Solution 1: External Secrets Operator

```yaml
# ExternalSecret fetches from vault/cloud secrets manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
```

### Solution 2: Sealed Secrets

```bash
# Encrypt secret locally
kubeseal --format yaml < secret.yaml > sealed-secret.yaml

# sealed-secret.yaml can be committed to Git
# Only cluster with matching key can decrypt
```

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: db-credentials
spec:
  encryptedData:
    password: AgBy8hCi...  # Encrypted, safe for Git
```

### Solution 3: Vault Integration

```yaml
# Using ArgoCD Vault Plugin
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  annotations:
    avp.kubernetes.io/path: "secret/data/production/database"
stringData:
  password: <password>  # Replaced by Vault value during sync
```

---

## Progressive Delivery

### Canary with Argo Rollouts

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app
spec:
  replicas: 10
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: app
          image: myapp:v2
  
  strategy:
    canary:
      steps:
        - setWeight: 10      # 10% traffic to new version
        - pause: {duration: 5m}
        - setWeight: 30
        - pause: {duration: 5m}
        - setWeight: 50
        - pause: {}          # Manual promotion
        - setWeight: 100
      
      # Automatic rollback on metrics failure
      analysis:
        templates:
          - templateName: success-rate
        startingStep: 1
```

### Blue-Green Deployment

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app
spec:
  replicas: 10
  selector:
    matchLabels:
      app: my-app
  template:
    spec:
      containers:
        - name: app
          image: myapp:v2
  
  strategy:
    blueGreen:
      activeService: my-app
      previewService: my-app-preview
      autoPromotionEnabled: false  # Manual promotion
      prePromotionAnalysis:
        templates:
          - templateName: smoke-tests
```

---

## Disaster Recovery

### Backup ArgoCD

```bash
# Export all applications
kubectl get applications -n argocd -o yaml > applications-backup.yaml

# Export all projects
kubectl get appprojects -n argocd -o yaml > projects-backup.yaml

# Export all repositories
kubectl get secrets -n argocd -l argocd.argoproj.io/secret-type=repository -o yaml > repos-backup.yaml
```

### Recovery Procedure

```bash
# 1. Install ArgoCD in new cluster
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 2. Restore repositories
kubectl apply -f repos-backup.yaml

# 3. Restore projects
kubectl apply -f projects-backup.yaml

# 4. Restore applications
kubectl apply -f applications-backup.yaml

# 5. ArgoCD will sync all applications from Git
# (Git is the source of truth, not the backup)
```

### GitOps Recovery Benefit

```
Traditional:
Cluster dies → Restore from backup → Hope backup is current

GitOps:
Cluster dies → Create new cluster → Point ArgoCD at Git → Everything recreated

The manifests in Git ARE the backup.
No separate backup/restore process needed for app manifests.
```

---

## Best Practices

### Repository Structure

```
# Option 1: Single repo (monorepo)
manifests/
├── apps/
│   ├── app-a/
│   ├── app-b/
│   └── app-c/
├── infrastructure/
│   ├── cert-manager/
│   └── external-secrets/
└── argocd/
    └── applications.yaml

# Option 2: Separate repos
app-a-manifests/
app-b-manifests/
infrastructure-manifests/
```

### Avoid Direct kubectl

```bash
# Bad: Manual changes
kubectl edit deployment my-app
kubectl scale deployment my-app --replicas=5

# Good: Change in Git
# Edit manifests/overlays/production/patches/replica-count.yaml
# Commit and push
# ArgoCD syncs automatically

# If selfHeal is enabled, manual changes are reverted
```

### Image Tag Strategy

```yaml
# Bad: Using 'latest' tag
image: myapp:latest
# ArgoCD won't detect change (tag doesn't change)

# Good: Specific tags
image: myapp:v1.2.3
# ArgoCD detects change when tag changes

# Alternative: Image digest
image: myapp@sha256:abc123...
# Most explicit, guaranteed immutability
```

### Notifications

```yaml
# Configure notifications
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
data:
  service.slack: |
    token: $slack-token
  template.app-sync-succeeded: |
    message: |
      Application {{.app.metadata.name}} sync succeeded
  trigger.on-sync-succeeded: |
    - when: app.status.operationState.phase == 'Succeeded'
      send: [app-sync-succeeded]
```

---

## Troubleshooting

### Common Issues

**Out of Sync but won't sync:**
```bash
# Check sync status
argocd app get my-app

# Check for sync errors
argocd app sync my-app --dry-run

# Common causes:
# - Invalid YAML
# - Resource already exists (not managed by ArgoCD)
# - Insufficient permissions
```

**Application Degraded:**
```bash
# Check application health
argocd app get my-app

# Check specific resource status
kubectl describe deployment my-app -n production

# Check events
kubectl get events -n production --sort-by='.lastTimestamp'
```

**Sync taking too long:**
```yaml
# Increase timeout
spec:
  syncPolicy:
    syncOptions:
      - ServerSideApply=true  # Faster for large resources
```

### Debugging Commands

```bash
# CLI commands
argocd app list
argocd app get my-app
argocd app sync my-app
argocd app history my-app
argocd app rollback my-app <revision>
argocd app diff my-app

# Check ArgoCD logs
kubectl logs -n argocd deployment/argocd-application-controller
kubectl logs -n argocd deployment/argocd-repo-server
```

---

## Summary

**GitOps Principles:**
- Git is the single source of truth
- Declarative configuration
- Automatic reconciliation
- All changes through Git (audit trail)

**ArgoCD Components:**
- Application: What to deploy
- Project: Access control
- Sync Policy: How to deploy

**Best Practices:**
- Enable selfHeal for drift correction
- Use Kustomize overlays for environments
- Never commit plain secrets
- Use ApplicationSets for multiple environments
- Image tags should be specific, not 'latest'

**Recovery:**
- Git IS the backup
- New cluster + ArgoCD + Git = Full recovery
- No separate backup process needed
