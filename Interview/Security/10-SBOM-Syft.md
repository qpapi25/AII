
# SBOM — Software Bill of Materials

Tool: Syft

## Interview Answer

Coming to software supply chain security, vulnerability
scanning alone is not sufficient.

Suppose we support 30 project teams, and a new critical
vulnerability is published against Log4j.

Without a centralized software inventory, we may need
to contact every project team individually.

With an SBOM, we can identify which application images
contain the affected package and version much faster.

We can generate the SBOM during the build process,
associate it with the container image digest and retain
it as part of the release evidence.

This improves vulnerability impact assessment,
software transparency and auditability.

---

## How Do We Generate an SBOM?

```bash
syft "$IMAGE" -o cyclonedx-json > sbom.json
```

Alternatively:

```bash
syft "$IMAGE" -o spdx-json > sbom.json
```

## Jenkins Integration

```groovy
stage('Generate SBOM') {
    steps {
        sh 'syft "$IMAGE" -o cyclonedx-json > sbom.json'
        archiveArtifacts artifacts: 'sbom.json'
    }
}
```

## What Information Does It Contain?

| Component | Version |
|---|---|
| log4j-core | 2.14.1 |
| openssl | 3.0.2 |
| curl | 7.81.0 |

Illustrative component inventory.

## SBOM vs Vulnerability Scanner

| SBOM | Vulnerability Scanner |
|---|---|
| Identifies software components | Identifies known vulnerabilities |
| Provides package inventory | Provides CVE findings |
| Supports impact assessment | Supports remediation decisions |

An SBOM does not itself prove that an application
is secure.

## Key Terminology

Software Supply Chain Transparency, Component Inventory,
Dependency Governance and Release Traceability.
