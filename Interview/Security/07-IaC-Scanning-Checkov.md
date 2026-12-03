
# Infrastructure as Code Security — Checkov

## Interview Answer

Since we provision infrastructure using Terraform,
we need to validate infrastructure security before
the resources are actually created.

For example, if a project team configures a publicly
accessible RDS database without encryption, Checkov
can identify those security violations before Terraform
provisions the database.

We integrate Checkov into our centralized Jenkins
pipeline and evaluate both Terraform configurations
and generated plans.

Rather than repeatedly fixing the same issues across
multiple projects, we improve our centralized Terraform
modules so that teams inherit approved security controls.

This is what we call Policy as Code and preventive
security governance.

---

## Example — Insecure RDS Configuration

```hcl
publicly_accessible = true
storage_encrypted   = false
```

## Recommended Configuration

```hcl
publicly_accessible = false
storage_encrypted   = true
kms_key_id          = var.kms_key_arn
```

We also validate private subnet placement, security
groups and database access permissions.

## Pipeline Commands

```bash
terraform fmt -check

terraform validate

checkov -d terraform/

terraform plan -out=tfplan

terraform show -json tfplan > tfplan.json

checkov -f tfplan.json
```

Terraform plans and state may contain sensitive data
and must be stored securely.

## Where Do We Define Policies?

Checkov provides predefined security policies.

We can maintain additional organization-specific
policies using supported YAML or Python policy formats.

## What Do We Validate?

- S3 public access.
- RDS encryption.
- Unrestricted security groups.
- IAM permissions.
- Kubernetes security configurations.
- Logging and encryption requirements.

## Key Terminology

Infrastructure as Code, Policy as Code,
Preventive Security and Automated Compliance.
