
# Production Release and Change Governance

## Interview Answer

Before moving into production, we ensure that all
mandatory security and application validation
requirements have been satisfied.

We validate source code approvals, security scan
results, functional testing, infrastructure compliance
and the required change approvals.

Production deployment is performed through controlled
automation rather than allowing developers to directly
modify production resources.

Depending on the application architecture, we recommend
rolling, blue-green or canary deployment strategies.

We also maintain release evidence, including Git
commit IDs, image digests, scan reports, approvals
and deployment logs.

This ensures release integrity, segregation of duties
and complete auditability.

---

## Production Release Flow

```mermaid
flowchart TD
    A[Approved Application Artifact]
    B[Security Validation]
    C[SIT and UAT Sign-Off]
    D[Change Approval]
    E[Implementation and Rollback Plan]
    F[Production Deployment]
    G[Smoke Testing]
    H{Validation Successful?}
    I[Release Closure]
    J[Rollback or Recovery]

    A --> B --> C --> D --> E --> F --> G --> H
    H -->|Yes| I
    H -->|No| J
```

## Deployment Strategies

| Strategy | Approach |
|---|---|
| Rolling | Replace application replicas incrementally |
| Blue-Green | Switch traffic between two environments |
| Canary | Introduce the new release to limited traffic |

## Rollback Example

```bash
helm history customer-service -n application

helm rollback customer-service 3 -n application
```

Helm rollback does not automatically reverse database
changes or external business transactions.

## Release Evidence

- Git commit ID.
- Approved container digest.
- Security scan reports.
- Functional test evidence.
- Approval records.
- Deployment logs.
- Rollback and recovery plan.

## Key Terminology

Change Governance, Release Integrity, Segregation of
Duties, Controlled Promotion and End-to-End Auditability.
