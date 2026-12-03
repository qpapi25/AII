
# Aqua Security — Centralized Container Governance

## Interview Answer

Once the Docker image is built, we perform container
vulnerability scanning using Aqua Security.

Even if the application source code and dependencies
have passed their security checks, the Docker base
image may contain vulnerable operating system packages.

For example, it could contain an outdated OpenSSL
or curl package.

From a shared services perspective, we work with
cybersecurity to define centralized Image Assurance
Policies in Aqua.

Whenever a project team builds an image, our Jenkins
pipeline invokes the Aqua scanner and evaluates the
image against these approved policies.

If the image is non-compliant, the pipeline blocks
further promotion.

This allows us to enforce consistent container security
standards across multiple project teams.

---

## Where Do We Configure Aqua Policies?

Aqua Enterprise Console:

Policies → Assurance Policies → Image Policy

Exact navigation depends on the installed Aqua version.

## Example Enterprise Image Assurance Policy

| Security Finding | Action |
|---|---|
| Critical vulnerability | Block |
| High vulnerability with fix | Block |
| High vulnerability without fix | Risk assessment |
| Malware | Block |
| Embedded credentials | Block |
| Unapproved base image | Block |
| Medium vulnerability | Remediation SLA |
| Approved risk exception | Allow within approved scope and expiry |

These are illustrative cybersecurity policy thresholds.

---

## Jenkins Integration

```groovy
stage('Container Security Scan') {
    steps {
        aqua(
            locationType: 'local',
            localImage: "${IMAGE_NAME}:${BUILD_NUMBER}",
            policies: 'Enterprise-Image-Policy',
            onDisallowed: 'fail'
        )
    }
}
```

Plugin parameters depend on the installed Aqua version.

---

## How Does Aqua Get the Latest Vulnerabilities?

Aqua maintains a vulnerability intelligence service
called CyberCenter.

CyberCenter collects vulnerability information from
public CVE databases, operating system vendor advisories,
open-source security databases and Aqua security research.

Whenever Aqua scans an image, it identifies the installed
packages and compares them against available vulnerability
intelligence.

The Image Assurance Policy then determines whether
the image should be allowed or blocked.

## What If Aqua Is Self-Hosted?

Even if Aqua is hosted within our enterprise AWS
environment, we can establish controlled outbound
HTTPS connectivity to CyberCenter.

We coordinate with the network and cybersecurity teams
to configure approved FQDN allowlisting, firewall or
proxy connectivity, DNS and TLS validation.

For air-gapped environments, offline vulnerability
intelligence updates may be available depending on
the product configuration.

---

## Aqua Architecture

```mermaid
flowchart TD
    A[Jenkins Pipeline]
    B[Docker Image]
    C[Aqua Scanner]
    D[Aqua Enterprise Console]
    E[Image Assurance Policies]
    F[Aqua CyberCenter]
    G[Vendor Advisories and CVE Intelligence]

    A --> B --> C
    C <--> D
    D <--> E
    D <-->|Controlled HTTPS| F
    G --> F

    E --> H{Policy Decision}
    H -->|Compliant| I[Approved Artifact]
    H -->|Non-Compliant| J[Block Promotion]

    classDef security fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef pass fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef fail fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class C,D,E,F security
    class I pass
    class J fail
```

## Key Message

CyberCenter provides vulnerability intelligence.

Aqua Scanner identifies vulnerabilities.

Image Assurance Policies determine whether the
image should be allowed or blocked.
    