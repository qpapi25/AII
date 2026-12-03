
# Runtime Security and Continuous Compliance

## Interview Answer

Security does not stop after production deployment.

For example, suppose an image passes all security
checks on Monday, but on Wednesday a new CVE is
published against an OpenSSL package in that image.

Even though the image has not changed, it may now
be vulnerable.

This is why we need continuous vulnerability assessment
rather than relying only on build-time scanning.

From a shared services perspective, we identify
affected applications, communicate the findings
to project teams and recommend remediation.

We track the findings against agreed security SLAs
and escalate overdue items through the appropriate
governance process.

---

## Monitoring and Security Tools

| Tool | Responsibility |
|---|---|
| Aqua Security | Container vulnerability assessment |
| AppDynamics | Application performance monitoring |
| CloudWatch | Metrics, logs and alerts |
| CloudTrail | AWS API activity and audit logging |
| GuardDuty | Threat detection |
| Security Hub | Centralized security findings |
| AWS Config | Resource configuration compliance |
| ServiceNow | Incident, change and remediation tracking |

## Continuous Vulnerability Management

```mermaid
flowchart TD
    A[Production Application]
    B[Continuous Vulnerability Assessment]
    C[New CVE Identified]
    D[Identify Affected Applications]
    E[Notify Project Owner]
    F[Remediation and Rebuild]
    G[Security Rescan]
    H[Controlled Production Release]

    A --> B --> C --> D --> E --> F --> G --> H
    H --> B
```

## AppDynamics Example

We use application performance monitoring to
identify response-time degradation, JVM memory
issues, database latency and transaction failures.

AppDynamics supports operational observability;
it is not a replacement for vulnerability scanning
or cloud threat detection.

## Key Terminology

Continuous Compliance, Operational Resilience,
Proactive Risk Management and Remediation SLA.
