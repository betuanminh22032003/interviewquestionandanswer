# Cloud IAM (Identity and Access Management)

## What IAM Is

IAM controls who (identity) can do what (permissions) on which resources. It's the foundation of cloud security.

```
┌───────────────────────────────────────────────────────────────────┐
│                          IAM FLOW                                  │
│                                                                    │
│   WHO                    WHAT                   WHICH              │
│   ┌─────────┐           ┌─────────┐           ┌─────────┐        │
│   │ Identity │ ────────> │ Policy  │ ────────> │ Resource│        │
│   │          │           │         │           │         │        │
│   │ - User   │           │ Allow/  │           │ - S3    │        │
│   │ - Role   │           │ Deny    │           │ - EC2   │        │
│   │ - Service│           │ Actions │           │ - RDS   │        │
│   └─────────┘           └─────────┘           └─────────┘        │
│                                                                    │
│   "Can user X perform action Y on resource Z?"                    │
└───────────────────────────────────────────────────────────────────┘
```

---

## AWS IAM

### Principals

**Users:**
```
Human users with long-term credentials
├── Console password
├── Access keys (for CLI/API)
└── MFA device

Best practice: Use IAM Identity Center (SSO) instead of IAM users
```

**Roles:**
```
Assumed by services, not humans
├── No permanent credentials
├── Temporary credentials via STS
└── Can be assumed by:
    ├── EC2 instances
    ├── Lambda functions
    ├── ECS tasks
    ├── Other AWS accounts
    └── Federated users
```

**Service-Linked Roles:**
```
AWS-managed roles for specific services
├── Created automatically by service
├── Cannot be modified
└── Required for service functionality
```

### Policies

**Identity-Based Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3Read",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
```

**Resource-Based Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCrossAccountAccess",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/cross-account-role"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

**Policy Evaluation Logic:**
```
1. Explicit Deny → DENY
2. Organization SCP → If deny, DENY
3. Resource-based policy → If allow and no deny, ALLOW
4. Identity-based policy → If allow and no deny, ALLOW
5. Permissions boundary → If not allowed, DENY
6. Session policy → If not allowed, DENY
7. Default → DENY

Key: Explicit deny ALWAYS wins
```

### Trust Policy (for Roles)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This trust policy allows EC2 instances to assume the role.

### IAM Best Practices

**Least Privilege:**
```json
// Bad: Too permissive
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}

// Good: Specific permissions
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "arn:aws:s3:::my-bucket/uploads/*"
}
```

**Conditions:**
```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": {
    "IpAddress": {
      "aws:SourceIp": "10.0.0.0/8"
    },
    "Bool": {
      "aws:SecureTransport": "true"
    }
  }
}
```

**Tags for Access Control:**
```json
{
  "Effect": "Allow",
  "Action": "ec2:StartInstances",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "ec2:ResourceTag/Environment": "development",
      "aws:PrincipalTag/Team": "dev-team"
    }
  }
}
```

### Service Control Policies (SCPs)

```json
// Deny all outside specific regions
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideAllowedRegions",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "us-east-1",
            "us-west-2"
          ]
        }
      }
    }
  ]
}
```

---

## GCP IAM

### Identities

```
Google Account (user)
├── Personal Gmail
└── Google Workspace account

Service Account
├── For applications and services
├── Keys or Workload Identity
└── Has email: name@project.iam.gserviceaccount.com

Groups
├── Google Workspace groups
└── Cloud Identity groups
```

### Roles

**Primitive Roles (Avoid):**
```
- roles/owner: Full access + billing
- roles/editor: Read/write, no IAM
- roles/viewer: Read-only

Too broad for production use
```

**Predefined Roles:**
```
- roles/storage.objectViewer: Read GCS objects
- roles/storage.objectCreator: Create GCS objects
- roles/compute.instanceAdmin: Manage Compute instances

Fine-grained, service-specific
```

**Custom Roles:**
```yaml
title: "Custom App Role"
description: "Only specific permissions needed"
stage: "GA"
includedPermissions:
  - storage.objects.get
  - storage.objects.create
  - pubsub.topics.publish
```

### IAM Bindings

```bash
# Grant role to user
gcloud projects add-iam-policy-binding my-project \
    --member="user:alice@example.com" \
    --role="roles/storage.objectViewer"

# Grant role to service account
gcloud projects add-iam-policy-binding my-project \
    --member="serviceAccount:myapp@my-project.iam.gserviceaccount.com" \
    --role="roles/cloudsql.client"

# Grant role with condition
gcloud projects add-iam-policy-binding my-project \
    --member="user:alice@example.com" \
    --role="roles/storage.objectViewer" \
    --condition="expression=resource.name.startsWith('projects/_/buckets/my-bucket/objects/public/'),title=public-only"
```

### Workload Identity

```yaml
# Kubernetes service account linked to GCP service account
# No key files needed!

# 1. Enable Workload Identity on cluster
# 2. Create GCP service account
# 3. Create Kubernetes service account
# 4. Link them:

gcloud iam service-accounts add-iam-policy-binding \
    myapp@my-project.iam.gserviceaccount.com \
    --role="roles/iam.workloadIdentityUser" \
    --member="serviceAccount:my-project.svc.id.goog[default/myapp-ksa]"

# 5. Annotate Kubernetes service account
kubectl annotate serviceaccount myapp-ksa \
    iam.gke.io/gcp-service-account=myapp@my-project.iam.gserviceaccount.com
```

### Resource Hierarchy

```
Organization
├── Folder (Business Unit)
│   ├── Folder (Team)
│   │   ├── Project A
│   │   └── Project B
│   └── Project C
└── Project D

IAM inheritance:
- Policies set at org level apply to all projects
- Policies set at folder level apply to projects in folder
- Cannot remove inherited permissions (can only deny)
```

---

## Azure IAM (RBAC)

### Identities

```
User
├── Azure AD user
└── Guest user (B2B)

Service Principal
├── Application identity
└── Managed Identity (recommended)

Managed Identity
├── System-assigned (tied to resource)
└── User-assigned (reusable)
```

### Role Assignments

```
Security Principal + Role Definition + Scope = Assignment

Example:
"user@company.com" + "Storage Blob Reader" + "/subscriptions/xxx/resourceGroups/rg/providers/Microsoft.Storage/storageAccounts/myaccount"
```

**Built-in Roles:**
```
- Owner: Full access including IAM
- Contributor: Full access except IAM
- Reader: Read-only
- User Access Administrator: Manage access

Service-specific:
- Storage Blob Data Reader
- Storage Blob Data Contributor
- AcrPush, AcrPull
- Key Vault Secrets User
```

**Custom Roles:**
```json
{
  "Name": "Custom VM Operator",
  "Description": "Can start and stop VMs",
  "Actions": [
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/powerOff/action",
    "Microsoft.Compute/virtualMachines/read"
  ],
  "NotActions": [],
  "AssignableScopes": [
    "/subscriptions/xxx/resourceGroups/production"
  ]
}
```

### Managed Identities

```bash
# System-assigned: Created with resource
az vm identity assign --resource-group rg --name my-vm

# User-assigned: Created separately, attached to multiple resources
az identity create --resource-group rg --name my-identity
az vm identity assign --resource-group rg --name my-vm \
    --identities /subscriptions/xxx/resourcegroups/rg/providers/Microsoft.ManagedIdentity/userAssignedIdentities/my-identity
```

```csharp
// Application code - no credentials needed
var credential = new DefaultAzureCredential();
var blobClient = new BlobServiceClient(
    new Uri("https://myaccount.blob.core.windows.net"),
    credential
);
```

### Azure AD Conditional Access

```
Policy Components:
├── Assignments (who)
│   ├── Users/Groups
│   └── Cloud apps
├── Conditions (when)
│   ├── Sign-in risk
│   ├── Device platform
│   └── Location
└── Access controls (what)
    ├── Grant (allow with MFA)
    └── Session (app enforced restrictions)
```

---

## Cross-Cloud IAM Patterns

### OIDC Federation

```
Eliminates long-lived credentials in CI/CD

GitHub Actions → AWS:
┌─────────────────┐    OIDC Token    ┌─────────────────┐
│ GitHub Actions  │ ────────────────>│    AWS STS      │
│                 │                  │                 │
│ Claims:         │                  │ Validates token │
│ - repo          │<───────────────  │ Returns temp    │
│ - ref           │  Temp Creds     │ credentials     │
└─────────────────┘                  └─────────────────┘
```

**GitHub Actions to AWS:**
```yaml
# AWS Trust Policy
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:myorg/myrepo:*"
        }
      }
    }
  ]
}
```

```yaml
# GitHub Actions workflow
jobs:
  deploy:
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions
          aws-region: us-east-1
```

### Service Account Key Elimination

```
Bad:
┌────────────┐  Key file   ┌────────────┐
│    CI/CD   │ ──────────> │   Cloud    │
│            │  stored     │  Provider  │
└────────────┘  in CI      └────────────┘

Good:
┌────────────┐  OIDC Token ┌────────────┐
│    CI/CD   │ ──────────> │   Cloud    │
│            │  generated  │  Provider  │
└────────────┘  per-job    └────────────┘

Benefits:
- No secrets to manage
- No rotation needed
- Scoped to specific repo/branch
- Automatic expiration
```

---

## Kubernetes RBAC

### Core Objects

**Role (namespace-scoped):**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
```

**ClusterRole (cluster-scoped):**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list", "watch"]
```

**RoleBinding:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
  - kind: User
    name: alice
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: myapp
    namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Service Account Best Practices

```yaml
# Don't use default service account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: myapp
  namespace: production
automountServiceAccountToken: false  # Don't mount token unless needed

---
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  serviceAccountName: myapp
  automountServiceAccountToken: true  # Explicitly enable if needed
```

### RBAC Debugging

```bash
# Check if user can perform action
kubectl auth can-i get pods --as=alice
kubectl auth can-i create deployments --as=system:serviceaccount:default:myapp

# List all permissions for user
kubectl auth can-i --list --as=alice

# See who can perform an action
kubectl who-can get secrets -n production
```

---

## Least Privilege Patterns

### Start with Nothing

```
Wrong approach:
1. Start with Admin
2. Remove permissions when problems occur
3. Never happens

Right approach:
1. Start with no permissions
2. Add minimum needed
3. Monitor for denied actions
4. Add only what's required
```

### Permission Boundaries

**AWS:**
```json
// Permissions boundary limits max permissions
// Even if policy grants more, boundary caps it
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:*",
        "logs:*"
      ],
      "Resource": "*"
    }
    // No EC2, no IAM, no RDS
    // Developers can't grant themselves more
  ]
}
```

### Temporary Elevation

```bash
# AWS: Assume role for elevated access
aws sts assume-role \
    --role-arn arn:aws:iam::123456789012:role/admin-role \
    --role-session-name emergency-access \
    --duration-seconds 3600

# GCP: Impersonate service account
gcloud auth print-access-token \
    --impersonate-service-account=admin@project.iam.gserviceaccount.com

# Benefits:
# - Time-limited
# - Audit logged
# - Requires separate authentication
```

### Resource-Level Permissions

```json
// Bad: All S3 buckets
{
  "Resource": "arn:aws:s3:::*"
}

// Good: Specific bucket
{
  "Resource": [
    "arn:aws:s3:::my-app-uploads",
    "arn:aws:s3:::my-app-uploads/*"
  ]
}

// Better: Specific prefix
{
  "Resource": "arn:aws:s3:::my-bucket/users/${aws:userid}/*"
}
```

---

## Audit and Monitoring

### AWS CloudTrail

```json
// All IAM actions are logged
{
  "eventTime": "2024-01-15T10:30:00Z",
  "eventSource": "iam.amazonaws.com",
  "eventName": "CreateUser",
  "userIdentity": {
    "type": "IAMUser",
    "userName": "alice"
  },
  "requestParameters": {
    "userName": "new-user"
  }
}
```

### Alerting on Suspicious Activity

```yaml
# CloudWatch alert for console login without MFA
{
  "source": "aws.signin",
  "detail-type": "AWS Console Sign In via CloudTrail",
  "detail": {
    "userIdentity": {
      "type": ["IAMUser"]
    },
    "additionalEventData": {
      "MFAUsed": ["No"]
    }
  }
}
```

### Access Analyzer

```bash
# AWS IAM Access Analyzer finds:
# - S3 buckets accessible outside account
# - IAM roles assumable by external accounts
# - KMS keys with external access
# - Unused permissions

aws accessanalyzer create-analyzer \
    --analyzer-name my-analyzer \
    --type ACCOUNT
```

---

## Common Mistakes

### Overprivileged Service Accounts

```
Problem:
Application has S3:* on all buckets
but only needs to read from one bucket

Why it happens:
- "Just works" mentality
- Copy-paste from examples
- No time to figure out minimum permissions

Risk:
- Compromised app can access all data
- Lateral movement easier

Fix:
- Start with deny all
- Add only what app actually uses
- Use Access Analyzer to find unused permissions
```

### Long-Lived Credentials

```
Problem:
API key created 3 years ago, still in use, never rotated

Why it happens:
- "If it works, don't touch it"
- No rotation process
- Fear of breaking things

Risk:
- Key may have been leaked
- No accountability (who has copy?)

Fix:
- Use short-lived credentials (roles, OIDC)
- If keys required, rotate regularly
- Monitor for key usage from unusual sources
```

### Shared Accounts

```
Problem:
"admin@company.com" password known by 10 people

Why it happens:
- Convenience
- No SSO setup
- Emergency access needs

Risk:
- No accountability
- Can't revoke individual access
- Password rarely changed

Fix:
- Individual accounts with SSO
- Break-glass procedure for emergencies
- Audit logging on all access
```

---

## Summary

**Core Principles:**
- Least privilege: Only permissions actually needed
- Defense in depth: Multiple layers of controls
- Audit everything: Know who did what
- No long-lived credentials: Use roles, OIDC, managed identities

**Cloud IAM Comparison:**
| AWS | GCP | Azure |
|-----|-----|-------|
| IAM User | Google Account | Azure AD User |
| IAM Role | Service Account | Service Principal |
| Policy | Role Binding | Role Assignment |
| SCP | Org Policy | Azure Policy |

**Best Practices:**
1. Use SSO/federation instead of individual cloud accounts
2. Service accounts: Use cloud-native identity (IRSA, Workload Identity, Managed Identity)
3. CI/CD: Use OIDC federation, not stored credentials
4. Regular access reviews: Remove unused permissions
5. Alert on privilege escalation attempts
