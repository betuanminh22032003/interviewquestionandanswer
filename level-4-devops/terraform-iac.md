# Terraform and Infrastructure as Code

## What Infrastructure as Code Solves

Without IaC:
- "How do we recreate this environment?"
- "Who changed this setting?"
- "Why is staging different from production?"
- "The last person who knew how to set this up left"

With IaC:
- Infrastructure is version controlled
- Changes are reviewed before applying
- Environments are reproducible
- History is auditable
- Disaster recovery is possible

---

## Terraform Basics

### Core Workflow

```bash
# 1. Write configuration
# main.tf

# 2. Initialize (download providers)
terraform init

# 3. Plan (preview changes)
terraform plan

# 4. Apply (make changes)
terraform apply

# 5. Destroy (when done)
terraform destroy
```

### Basic Configuration

```hcl
# main.tf

# Specify required providers
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  required_version = ">= 1.0"
}

# Configure the provider
provider "aws" {
  region = "us-east-1"
}

# Create resources
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  
  tags = {
    Name = "web-server"
  }
}
```

### Variables

```hcl
# variables.tf
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
}

variable "allowed_cidrs" {
  description = "CIDRs allowed to access"
  type        = list(string)
  default     = ["10.0.0.0/8"]
}

variable "tags" {
  description = "Tags to apply"
  type        = map(string)
  default     = {}
}

# Using variables
resource "aws_instance" "web" {
  instance_type = var.instance_type
  
  tags = merge(var.tags, {
    Environment = var.environment
  })
}
```

**Setting Variables:**
```bash
# Command line
terraform apply -var="instance_type=t3.small"

# From file
# terraform.tfvars or *.auto.tfvars
instance_type = "t3.small"
environment   = "production"

# Environment variables
export TF_VAR_instance_type="t3.small"

# Precedence (highest to lowest):
# 1. Command line -var
# 2. *.auto.tfvars
# 3. terraform.tfvars
# 4. Environment variables
# 5. Default values
```

### Outputs

```hcl
# outputs.tf
output "instance_ip" {
  description = "Public IP of the instance"
  value       = aws_instance.web.public_ip
}

output "instance_id" {
  description = "Instance ID"
  value       = aws_instance.web.id
  sensitive   = true  # Won't show in console output
}

# Access after apply:
# terraform output instance_ip
# terraform output -json
```

---

## Terraform State

### What State Is

```
State is a mapping between:
- Resources defined in your configuration
- Real resources in your cloud provider

State contains:
- Resource IDs
- Attribute values
- Dependencies
- Metadata

terraform.tfstate:
{
  "resources": [{
    "type": "aws_instance",
    "name": "web",
    "instances": [{
      "attributes": {
        "id": "i-1234567890abcdef0",
        "public_ip": "54.123.45.67"
      }
    }]
  }]
}
```

### Local vs Remote State

**Local State (default):**
```
terraform.tfstate stored locally

Problems:
- Not shared with team
- No locking (concurrent edits corrupt state)
- State contains secrets (in plain text)
- Lost if laptop dies
```

**Remote State (required for teams):**
```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/network/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"  # Locking
  }
}
```

### State Locking

```
Without locking:
User A: terraform plan    → reads state
User B: terraform apply   → modifies state
User A: terraform apply   → overwrites B's changes

With locking (DynamoDB):
User A: terraform plan    → acquires lock, reads state
User B: terraform apply   → ERROR: state locked
User A: terraform apply   → applies, releases lock
User B: terraform apply   → acquires lock, works
```

```hcl
# DynamoDB table for locking
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### State Operations

```bash
# View current state
terraform state list
terraform state show aws_instance.web

# Move resource (rename)
terraform state mv aws_instance.web aws_instance.app

# Remove resource from state (doesn't destroy)
terraform state rm aws_instance.web

# Import existing resource
terraform import aws_instance.web i-1234567890abcdef0

# Force unlock (emergency only!)
terraform force-unlock LOCK_ID
```

### Sensitive Data in State

```
State contains ALL attribute values, including:
- Database passwords
- API keys
- Private keys

NEVER:
- Commit state to git
- Store state unencrypted
- Share state files directly

ALWAYS:
- Use remote backend with encryption
- Use IAM to control access to state bucket
- Consider state-per-environment for isolation
```

---

## Modules

### Why Modules

```
Without modules:
# Copy-paste VPC config for every environment
# 500 lines in main.tf
# Different environments drift over time

With modules:
# Reusable VPC module
# Each environment: 10 lines calling module
# Consistent configuration
```

### Module Structure

```
modules/
└── vpc/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── README.md

environments/
├── dev/
│   └── main.tf
├── staging/
│   └── main.tf
└── prod/
    └── main.tf
```

### Writing a Module

```hcl
# modules/vpc/variables.tf
variable "name" {
  description = "Name prefix for resources"
  type        = string
}

variable "cidr_block" {
  description = "VPC CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "availability_zones" {
  description = "AZs for subnets"
  type        = list(string)
}

# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.cidr_block
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = "${var.name}-vpc"
  }
}

resource "aws_subnet" "public" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.cidr_block, 8, count.index)
  availability_zone = var.availability_zones[count.index]
  
  tags = {
    Name = "${var.name}-public-${count.index + 1}"
  }
}

# modules/vpc/outputs.tf
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "public_subnet_ids" {
  description = "Public subnet IDs"
  value       = aws_subnet.public[*].id
}
```

### Using a Module

```hcl
# environments/prod/main.tf
module "vpc" {
  source = "../../modules/vpc"
  
  name               = "prod"
  cidr_block         = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

resource "aws_instance" "web" {
  subnet_id = module.vpc.public_subnet_ids[0]
  # ...
}
```

### Module Sources

```hcl
# Local path
module "vpc" {
  source = "../../modules/vpc"
}

# Git repository
module "vpc" {
  source = "git::https://github.com/org/terraform-modules.git//vpc?ref=v1.2.0"
}

# Terraform Registry
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.0"
}

# S3
module "vpc" {
  source = "s3::https://s3-eu-west-1.amazonaws.com/bucket/vpc.zip"
}
```

---

## Data Sources

```hcl
# Look up existing resources (not managed by this config)

# Get latest AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# Get info from other Terraform state
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "terraform-state"
    key    = "network/terraform.tfstate"
    region = "us-east-1"
  }
}

# Use data sources
resource "aws_instance" "web" {
  ami       = data.aws_ami.amazon_linux.id
  subnet_id = data.terraform_remote_state.network.outputs.public_subnet_ids[0]
}
```

---

## Resource Dependencies

### Implicit Dependencies

```hcl
# Terraform automatically understands:
# - Instance depends on security group
# - Creates SG first, then instance

resource "aws_security_group" "web" {
  name = "web-sg"
  # ...
}

resource "aws_instance" "web" {
  vpc_security_group_ids = [aws_security_group.web.id]
  # Reference creates dependency ^
}
```

### Explicit Dependencies

```hcl
# Sometimes Terraform can't detect dependency
# Use depends_on

resource "aws_instance" "web" {
  # ...
  
  depends_on = [
    aws_iam_role_policy_attachment.web_role
  ]
}
```

### Resource Lifecycle

```hcl
resource "aws_instance" "web" {
  # ...
  
  lifecycle {
    # Create new before destroying old (zero downtime)
    create_before_destroy = true
    
    # Prevent accidental destruction
    prevent_destroy = true
    
    # Ignore changes to specific attributes
    ignore_changes = [
      tags["LastModified"],
    ]
    
    # Replace when any of these change
    replace_triggered_by = [
      aws_security_group.web.id
    ]
  }
}
```

---

## Common Patterns

### Environment Separation

```
Option 1: Directories
environments/
├── dev/
│   ├── main.tf
│   ├── variables.tf
│   └── terraform.tfvars
├── staging/
│   └── ...
└── prod/
    └── ...

# Each environment has own state
# Run terraform in each directory

Option 2: Workspaces (simpler, less isolation)
terraform workspace new dev
terraform workspace new prod
terraform workspace select prod
terraform apply -var-file=prod.tfvars

# One config, multiple states
```

### Handling Secrets

```hcl
# NEVER hardcode secrets
resource "aws_db_instance" "main" {
  password = "secretpassword123"  # WRONG!
}

# Option 1: Variable marked sensitive
variable "db_password" {
  type      = string
  sensitive = true
}

resource "aws_db_instance" "main" {
  password = var.db_password
}
# Pass via: TF_VAR_db_password or -var

# Option 2: Reference secrets manager
data "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/db/password"
}

resource "aws_db_instance" "main" {
  password = data.aws_secretsmanager_secret_version.db.secret_string
}

# Option 3: Random generation + store in vault
resource "random_password" "db" {
  length  = 32
  special = true
}

resource "aws_secretsmanager_secret_version" "db" {
  secret_id     = aws_secretsmanager_secret.db.id
  secret_string = random_password.db.result
}
```

### Conditional Resources

```hcl
variable "create_bastion" {
  type    = bool
  default = false
}

resource "aws_instance" "bastion" {
  count = var.create_bastion ? 1 : 0
  
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
}

# Or with for_each
resource "aws_instance" "web" {
  for_each = toset(var.availability_zones)
  
  availability_zone = each.key
  # ...
}
```

---

## Terraform in CI/CD

### Pipeline Structure

```yaml
# .github/workflows/terraform.yml
name: Terraform

on:
  pull_request:
    paths:
      - 'terraform/**'
  push:
    branches:
      - main
    paths:
      - 'terraform/**'

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.6.0
      
      - name: Terraform Init
        run: terraform init
        working-directory: terraform/
      
      - name: Terraform Format Check
        run: terraform fmt -check -recursive
        working-directory: terraform/
      
      - name: Terraform Validate
        run: terraform validate
        working-directory: terraform/
      
      - name: Terraform Plan
        run: terraform plan -out=tfplan
        working-directory: terraform/
      
      - name: Upload Plan
        uses: actions/upload-artifact@v3
        with:
          name: tfplan
          path: terraform/tfplan
  
  apply:
    needs: plan
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      
      - uses: hashicorp/setup-terraform@v3
      
      - name: Download Plan
        uses: actions/download-artifact@v3
        with:
          name: tfplan
          path: terraform/
      
      - name: Terraform Init
        run: terraform init
        working-directory: terraform/
      
      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
        working-directory: terraform/
```

### Plan Review Process

```
1. Developer creates PR with Terraform changes
2. CI runs terraform plan
3. Plan output posted as PR comment
4. Reviewer checks:
   - What resources will be created/modified/destroyed?
   - Any unexpected changes?
   - Sensitive data exposed?
5. Approve PR
6. Merge triggers terraform apply
```

---

## Common Mistakes

### 1. Not Using Remote State

```
Symptom: "Why did my changes disappear?"
Cause: Different state files locally

Fix: Configure remote backend before any resources
```

### 2. Hardcoding Values

```hcl
# Bad
resource "aws_instance" "web" {
  instance_type = "t3.large"  # Different per environment!
}

# Good
resource "aws_instance" "web" {
  instance_type = var.instance_type
}
```

### 3. Not Pinning Versions

```hcl
# Bad: Provider version can change unexpectedly
provider "aws" {
  region = "us-east-1"
}

# Good: Pin provider version
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"  # 5.x but not 6.x
    }
  }
}
```

### 4. State Manipulation in Production

```bash
# DANGEROUS without understanding
terraform state rm
terraform import
terraform state mv

# Always:
# 1. Backup state first
# 2. Plan before apply
# 3. Review plan carefully
```

### 5. Ignoring Plan Output

```bash
# Never do this in production:
terraform apply -auto-approve

# Always review:
terraform plan
# Read the output!
# Then:
terraform apply
# Type 'yes' after reviewing again
```

---

## Summary

**Core Concepts:**
- State tracks resources
- Remote state for teams
- Modules for reusability
- Variables for flexibility

**Best Practices:**
- Pin provider versions
- Use remote backend with locking
- Never hardcode secrets
- Review plans before applying
- Use modules for consistency

**State Safety:**
- Encrypt remote state
- Restrict access to state bucket
- Never commit state to git
- Backup before state operations

**CI/CD Integration:**
- Plan on PR
- Apply on merge
- Require approvals for production
