
# EKS Fargate — Kubernetes Security Governance

## Interview Answer

At the Kubernetes level, we provide standardized
Helm charts and deployment templates to project teams.

Within these templates, we define service accounts,
resource limits, health probes and container
security contexts.

For example, we recommend that containers run as
non-root users without unnecessary Linux capabilities
or privilege escalation.

We also enforce namespace-level access governance
through Kubernetes RBAC and workload-level IAM
permissions through IRSA.

Since we use Fargate, AWS manages the underlying
compute infrastructure.

However, application security, container configuration,
IAM and network access remain our responsibility.

---

## Container Security Context

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true

  capabilities:
    drop:
      - ALL
```

These settings must be validated against application
requirements.

## Security Controls

| Control | Purpose |
|---|---|
| Namespace | Logical workload separation |
| RBAC | Kubernetes API access governance |
| Service Account | Workload identity |
| IRSA | AWS service permissions |
| Security Context | Container privilege restrictions |
| Resource Limits | Resource consumption control |
| Admission Policy | Prevent non-compliant deployments |
| Approved Registry | Trusted container source |

Namespace separation alone does not provide complete
network or security isolation.

## Admission Control

We can introduce Kyverno or OPA Gatekeeper to enforce
additional security policies.

For example, an admission policy can reject containers
using unapproved registries or prohibited privileges.

```mermaid
flowchart TD
    A[Jenkins Helm Deployment]
    B[Kubernetes API Server]
    C[Admission Policy]
    D{Compliant?}
    E[EKS Fargate Deployment]
    F[Reject Deployment]

    A --> B --> C --> D
    D -->|Yes| E
    D -->|No| F
```

## Key Terminology

Workload Isolation, Admission Control, Kubernetes RBAC,
Container Hardening and Shared Responsibility Model.
