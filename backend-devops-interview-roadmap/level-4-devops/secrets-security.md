# Secrets Management and Security

## The Secrets Problem

Applications need secrets: database passwords, API keys, certificates, encryption keys. The challenge is getting secrets to applications securely without:
- Committing them to Git
- Hardcoding them in images
- Exposing them in logs or environment dumps

```
Bad patterns:
┌─────────────────────────────────────────────────┐
│ ❌ Secrets in Git (even in private repos)       │
│ ❌ Secrets in Docker images                      │
│ ❌ Secrets in CI/CD variables (unencrypted)      │
│ ❌ Secrets in environment variables (logged)     │
│ ❌ Secrets shared via Slack/email                │
└─────────────────────────────────────────────────┘

Good patterns:
┌─────────────────────────────────────────────────┐
│ ✓ Centralized secret management (Vault)         │
│ ✓ External Secrets Operator                     │
│ ✓ Short-lived credentials                       │
│ ✓ Automatic rotation                            │
│ ✓ Audit logging                                 │
└─────────────────────────────────────────────────┘
```

---

## HashiCorp Vault

### Core Concepts

```
┌──────────────────────────────────────────────────────────────────┐
│                          VAULT                                    │
│                                                                   │
│  ┌─────────────────┐    ┌─────────────────┐    ┌──────────────┐ │
│  │   Auth Methods   │    │  Secrets Engines │    │   Policies   │ │
│  │                  │    │                  │    │              │ │
│  │ - Kubernetes     │    │ - KV (key-value) │    │ - Path-based │ │
│  │ - AppRole        │    │ - Database       │    │ - Capabilities│ │
│  │ - AWS IAM        │    │ - AWS            │    │ - Tokens     │ │
│  │ - OIDC           │    │ - PKI            │    │              │ │
│  └─────────────────┘    └─────────────────┘    └──────────────┘ │
│                                                                   │
│                        Storage Backend                            │
│                    (Consul, Raft, Cloud)                         │
└──────────────────────────────────────────────────────────────────┘
```

### Basic Operations

```bash
# Enable secrets engine
vault secrets enable -path=secret kv-v2

# Write a secret
vault kv put secret/myapp/database \
    username="dbuser" \
    password="s3cr3t"

# Read a secret
vault kv get secret/myapp/database

# List secrets
vault kv list secret/myapp/
```

### Authentication Methods

**Kubernetes Auth:**
```bash
# Enable Kubernetes auth
vault auth enable kubernetes

# Configure Kubernetes auth
vault write auth/kubernetes/config \
    kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" \
    token_reviewer_jwt="@/var/run/secrets/kubernetes.io/serviceaccount/token" \
    kubernetes_ca_cert="@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt"

# Create role for application
vault write auth/kubernetes/role/myapp \
    bound_service_account_names=myapp \
    bound_service_account_namespaces=production \
    policies=myapp-policy \
    ttl=1h
```

**AppRole Auth:**
```bash
# Enable AppRole auth
vault auth enable approle

# Create role
vault write auth/approle/role/myapp \
    token_policies="myapp-policy" \
    token_ttl=1h \
    token_max_ttl=4h

# Get role ID and secret ID
vault read auth/approle/role/myapp/role-id
vault write -f auth/approle/role/myapp/secret-id
```

### Policies

```hcl
# myapp-policy.hcl
# Read database credentials
path "secret/data/myapp/database" {
  capabilities = ["read"]
}

# Read all secrets under myapp path
path "secret/data/myapp/*" {
  capabilities = ["read", "list"]
}

# Generate database credentials
path "database/creds/myapp-role" {
  capabilities = ["read"]
}

# No access to other paths (implicit deny)
```

```bash
# Create policy
vault policy write myapp-policy myapp-policy.hcl
```

### Dynamic Secrets

```bash
# Enable database secrets engine
vault secrets enable database

# Configure PostgreSQL connection
vault write database/config/postgresql \
    plugin_name=postgresql-database-plugin \
    connection_url="postgresql://{{username}}:{{password}}@db:5432/mydb" \
    allowed_roles="myapp-role" \
    username="vault" \
    password="vault-password"

# Create role that generates credentials
vault write database/roles/myapp-role \
    db_name=postgresql \
    creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
    default_ttl="1h" \
    max_ttl="24h"

# Application requests credentials
vault read database/creds/myapp-role
# Returns: username=v-approle-myapp-xxxx, password=A1B2C3D4...
# Credentials are unique and short-lived
```

---

## External Secrets Operator

### How It Works

```
┌─────────────┐     ┌─────────────────────┐     ┌─────────────────┐
│   Git       │     │  External Secrets   │     │  Secret Store   │
│             │     │     Operator        │     │   (Vault/AWS)   │
│ External    │────>│                     │────>│                 │
│ Secret CRD  │     │ Watches and fetches │     │ Actual secrets  │
└─────────────┘     └─────────────────────┘     └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Kubernetes      │
                    │ Secret          │
                    │ (auto-created)  │
                    └─────────────────┘
```

### Installation

```bash
# Install External Secrets Operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
    -n external-secrets --create-namespace
```

### Configure Secret Store

**AWS Secrets Manager:**
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa
            namespace: external-secrets
```

**HashiCorp Vault:**
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault
spec:
  provider:
    vault:
      server: "https://vault.example.com"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "external-secrets"
          serviceAccountRef:
            name: external-secrets-sa
```

### Create ExternalSecret

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: production
spec:
  refreshInterval: 1h  # How often to sync
  
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  
  target:
    name: database-credentials  # Name of K8s Secret to create
    creationPolicy: Owner
  
  data:
    - secretKey: username       # Key in K8s Secret
      remoteRef:
        key: production/database  # Path in AWS Secrets Manager
        property: username        # Property in secret
    
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
```

### Using Templates

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-url
spec:
  secretStoreRef:
    name: vault
    kind: ClusterSecretStore
  
  target:
    name: database-url
    template:
      data:
        # Template using fetched values
        DATABASE_URL: "postgresql://{{ .username }}:{{ .password }}@db:5432/mydb"
  
  data:
    - secretKey: username
      remoteRef:
        key: secret/database
        property: username
    - secretKey: password
      remoteRef:
        key: secret/database
        property: password
```

---

## Certificate Management

### Cert-Manager

```yaml
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# ClusterIssuer for Let's Encrypt
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
      - http01:
          ingress:
            class: nginx

---
# Request certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: myapp-tls
  namespace: production
spec:
  secretName: myapp-tls-secret
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  commonName: myapp.example.com
  dnsNames:
    - myapp.example.com
    - www.myapp.example.com
```

### Internal CA with Vault

```bash
# Enable PKI secrets engine
vault secrets enable pki

# Configure CA
vault write pki/root/generate/internal \
    common_name="Internal CA" \
    ttl=87600h

# Create role for certificates
vault write pki/roles/internal-certs \
    allowed_domains="internal.example.com" \
    allow_subdomains=true \
    max_ttl=72h

# Generate certificate
vault write pki/issue/internal-certs \
    common_name="service.internal.example.com" \
    ttl=24h
```

### mTLS with Istio

```yaml
# Enable strict mTLS
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT

# Istio automatically:
# - Generates certificates via citadel/istiod
# - Rotates certificates
# - Encrypts service-to-service traffic
```

---

## Kubernetes Secrets Best Practices

### Encryption at Rest

```yaml
# /etc/kubernetes/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - identity: {}  # Fallback for reading old unencrypted secrets
```

### RBAC for Secrets

```yaml
# Restrict who can read secrets
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["myapp-secrets"]  # Specific secrets only
    verbs: ["get"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: myapp-secret-reader
  namespace: production
subjects:
  - kind: ServiceAccount
    name: myapp
    namespace: production
roleRef:
  kind: Role
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

### Mounting Secrets

```yaml
# As environment variables (less secure - visible in process list)
env:
  - name: DATABASE_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: password

# As files (more secure)
volumeMounts:
  - name: secrets
    mountPath: /etc/secrets
    readOnly: true
volumes:
  - name: secrets
    secret:
      secretName: db-credentials
      defaultMode: 0400  # Read-only for owner

# Application reads from /etc/secrets/password
```

---

## Secret Rotation

### Automatic Rotation with Vault

```bash
# Enable rotation for database credentials
vault write database/config/postgresql \
    plugin_name=postgresql-database-plugin \
    connection_url="postgresql://{{username}}:{{password}}@db:5432/mydb" \
    allowed_roles="myapp-role" \
    username="vault" \
    password="vault-password" \
    root_rotation_statements="ALTER USER \"{{username}}\" WITH PASSWORD '{{password}}';"

# Rotate root credentials
vault write -force database/rotate-root/postgresql

# Application credentials rotate automatically
# (TTL-based, new creds on each request)
```

### Application-Side Rotation

```python
# Watch for secret file changes
import os
import time
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

class SecretReloader(FileSystemEventHandler):
    def on_modified(self, event):
        if event.src_path == '/etc/secrets/password':
            reload_database_connection()

observer = Observer()
observer.schedule(SecretReloader(), '/etc/secrets/', recursive=False)
observer.start()

# Or periodic reload
def get_database_password():
    # Re-read on each connection (for short-lived creds)
    with open('/etc/secrets/password') as f:
        return f.read().strip()
```

### Zero-Downtime Rotation

```
Strategy: Dual-password support

1. Application supports two passwords
2. Add new password to database
3. Update secret with new password
4. Rotate application pods (pick up new secret)
5. Remove old password from database

Timeline:
t=0:  DB accepts password A, App uses A
t=1:  DB accepts A and B, App uses A
t=2:  DB accepts A and B, App uses B
t=3:  DB accepts only B, App uses B
```

---

## Audit and Compliance

### Vault Audit Logging

```bash
# Enable file audit
vault audit enable file file_path=/var/log/vault/audit.log

# Enable syslog audit
vault audit enable syslog tag="vault" facility="AUTH"

# Audit log format
{
  "time": "2024-01-15T10:30:00Z",
  "type": "request",
  "auth": {
    "token_type": "service",
    "policies": ["myapp-policy"]
  },
  "request": {
    "path": "secret/data/myapp/database",
    "operation": "read"
  }
}
```

### Kubernetes Audit

```yaml
# Audit policy for secrets
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # Log all secret access at RequestResponse level
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["secrets"]
    # Log who, when, what
```

### Compliance Requirements

```
SOC 2 / PCI-DSS Requirements:
┌─────────────────────────────────────────────────────────────────┐
│ Requirement              │ Implementation                       │
├─────────────────────────────────────────────────────────────────┤
│ Encryption at rest       │ Vault encrypted storage, K8s etcd    │
│ Encryption in transit    │ TLS everywhere, mTLS between services│
│ Access logging           │ Vault audit logs, K8s audit logs     │
│ Least privilege          │ Policies limit to needed secrets     │
│ Rotation                 │ Automatic rotation, short TTLs       │
│ Separation of duties     │ Different roles for admin vs read    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Common Patterns

### Init Container Pattern

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  serviceAccountName: myapp
  
  initContainers:
    - name: vault-agent
      image: vault:1.15
      command:
        - vault
        - agent
        - -config=/etc/vault/agent-config.hcl
        - -exit-after-auth
      volumeMounts:
        - name: vault-token
          mountPath: /home/vault
        - name: vault-config
          mountPath: /etc/vault
  
  containers:
    - name: app
      image: myapp:v1
      volumeMounts:
        - name: vault-token
          mountPath: /home/vault
          readOnly: true
      env:
        - name: VAULT_TOKEN_PATH
          value: /home/vault/.vault-token
```

### Sidecar Pattern

```yaml
# Vault Agent sidecar keeps secrets fresh
apiVersion: v1
kind: Pod
metadata:
  name: myapp
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/role: "myapp"
    vault.hashicorp.com/agent-inject-secret-database: "secret/data/myapp/database"
spec:
  containers:
    - name: app
      image: myapp:v1
      # Secrets automatically injected at /vault/secrets/database
```

### Environment-Specific Secrets

```yaml
# ExternalSecret per environment
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: production  # Different namespace per env
spec:
  secretStoreRef:
    name: vault
    kind: ClusterSecretStore
  data:
    - secretKey: password
      remoteRef:
        key: secret/production/database  # Different path per env
        property: password
```

---

## Troubleshooting

### External Secrets Issues

```bash
# Check ExternalSecret status
kubectl get externalsecret database-credentials -o yaml

# Look for sync errors
kubectl describe externalsecret database-credentials

# Check operator logs
kubectl logs -n external-secrets deployment/external-secrets

# Common issues:
# - SecretStore authentication failed
# - Secret path doesn't exist
# - Policy doesn't allow read
```

### Vault Issues

```bash
# Check Vault status
vault status

# Verify authentication
vault token lookup

# Test policy
vault token capabilities secret/data/myapp/database
# Should return: read

# Check audit log for denies
grep "permission denied" /var/log/vault/audit.log
```

---

## Summary

**Secrets Hierarchy:**
1. Never commit secrets to Git
2. Use centralized secret management (Vault)
3. External Secrets Operator bridges Vault → Kubernetes
4. Short-lived, automatically rotated credentials

**Key Components:**
- Vault: Centralized secrets, dynamic credentials, PKI
- External Secrets Operator: Sync external secrets to K8s
- Cert-Manager: Automatic certificate management
- Sealed Secrets: Encrypt secrets for Git

**Best Practices:**
- Mount secrets as files, not environment variables
- Use RBAC to restrict secret access
- Enable audit logging everywhere
- Rotate credentials automatically
- Use dynamic secrets where possible (database, AWS)
