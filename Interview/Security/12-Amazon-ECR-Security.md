
# Amazon ECR — Artifact Repository Governance

## Interview Answer

Coming to Amazon ECR, we provide standardized Terraform
modules with repository security controls.

These include encryption, image tag immutability,
restricted IAM permissions and lifecycle policies.

One important principle is build once and promote
multiple times.

Instead of rebuilding the Docker image separately
for development, SIT, UAT and production, we promote
the same approved image digest across environments.

Environment-specific configurations are managed separately.

This ensures that the artifact tested and approved
during UAT is the same artifact deployed into production.

---

## Terraform Configuration

```hcl
resource "aws_ecr_repository" "application" {
  name                 = "customer-service"
  image_tag_mutability = "IMMUTABLE"

  encryption_configuration {
    encryption_type = "KMS"
    kms_key         = var.kms_key_arn
  }
}
```

## Image Tag vs Image Digest

### Mutable Reference

```text
customer-service:latest
```

### Immutable Content Reference

```text
customer-service@sha256:<image-digest>
```

We recommend deploying approved image digests rather
than relying only on tags.

## Artifact Promotion

```mermaid
flowchart LR
    A[Build Once]
    B[Security Scan]
    C[Approved Image Digest]
    D[DEV]
    E[SIT]
    F[UAT]
    G[PROD]

    A --> B --> C --> D --> E --> F --> G
```

## Security Controls

- KMS encryption.
- Image tag immutability.
- Restricted repository access.
- Lifecycle policies.
- Vulnerability scanning where applicable.
- Controlled artifact promotion.

## Key Terminology

Immutable Artifact Promotion, Release Consistency,
Artifact Repository Governance and Traceability.
