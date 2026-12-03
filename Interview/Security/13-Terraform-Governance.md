
# Terraform — Infrastructure Security Governance

## Interview Answer

From an infrastructure perspective, we maintain
centralized reusable Terraform modules.

For example, if a project team requires an S3 bucket,
we don't expect them to independently write the
complete infrastructure configuration.

We provide an approved module that incorporates
encryption, public access blocking and secure transport.

Similarly, we maintain standardized modules for
EKS, RDS, VPC and ECR.

Before provisioning, we validate the Terraform
configuration, scan the infrastructure plan and
obtain the required approvals.

We also secure Terraform state using encryption,
restricted access and state locking.

This ensures that infrastructure is provisioned
consistently across multiple project teams.

---

## Central Module Structure

```text
enterprise-terraform-modules/
├── vpc/
├── eks/
├── fargate/
├── rds/
├── s3/
├── ecr/
├── iam/
└── kms/
```

## Example — Project Consumption

```hcl
module "application_storage" {
  source = "git::https://github.com/example/terraform-modules.git//s3?ref=v1.2.0"

  bucket_name = "customer-service-storage"
  kms_key_arn = var.kms_key_arn
}
```

The module internally enforces approved security
baselines.

## Infrastructure Delivery Flow

```mermaid
flowchart TD
    A[Project Terraform Configuration]
    B[Approved Central Modules]
    C[Terraform Validate]
    D[Checkov Scan]
    E[Terraform Plan]
    F[Plan Security Validation]
    G[Technical Approval]
    H[Terraform Apply]

    A --> B --> C --> D --> E --> F --> G --> H
```

We apply the same reviewed plan through a controlled
deployment identity.

## Key Terminology

Infrastructure as Code, Reusable Modules,
State Management, Policy as Code and Drift Detection.
