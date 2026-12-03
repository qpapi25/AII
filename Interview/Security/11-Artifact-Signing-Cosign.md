
# Artifact Signing — Cosign

## Interview Answer

Once a Docker image passes all security checks,
we need to ensure that the same approved image is
deployed into production.

For example, an image may pass the Aqua scan, but
how do we ensure that nobody replaces that image
before production deployment?

This is where artifact signing comes into the picture.

We can publish the image into a restricted registry,
sign its immutable digest using Cosign and verify
the signature before deployment.

If signature verification fails, the pipeline should
block further promotion.

This gives us artifact authenticity, integrity
and software supply chain governance.

---

## Implementation

### Sign the Image Digest

```bash
cosign sign --key "$SIGNING_KEY" "$IMAGE_DIGEST"
```

### Verify the Signature

```bash
cosign verify --key cosign.pub "$IMAGE_DIGEST"
```

In an enterprise environment, we can use an approved
KMS-backed signing key and restrict signing permissions
to authorized build pipelines.

## Artifact Promotion Flow

```mermaid
flowchart TD
    A[Docker Image Build]
    B[Aqua Security Scan]
    C[SBOM Generation]
    D[Restricted ECR Repository]
    E[Identify Image Digest]
    F[Cosign Signing]
    G[Signature Verification]
    H{Valid Signature?}
    I[Production Deployment]
    J[Block Deployment]

    A --> B --> C --> D --> E --> F --> G --> H
    H -->|Yes| I
    H -->|No| J
```

## What Is Build Provenance?

Build provenance provides evidence of which source
code, build process and pipeline produced an artifact.

## Important Difference

Vulnerability scanning identifies known security issues.

SBOM provides the software component inventory.

Artifact signing establishes authenticity and integrity.

Build provenance establishes artifact origin.

## Key Terminology

Artifact Integrity, Digital Signature,
Build Provenance and Software Supply Chain Security.
