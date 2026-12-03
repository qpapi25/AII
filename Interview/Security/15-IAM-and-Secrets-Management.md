
# IAM and Secrets Management

## Interview Answer

From an identity governance perspective, we follow
the principle of least privilege.

We avoid storing static AWS credentials inside
Jenkins pipelines or application configurations.

For deployment automation, we use approved IAM
roles and temporary credentials.

Since our Kubernetes environment runs on EKS Fargate,
we use IRSA for application-level AWS access.

For example, if an application needs access to S3,
instead of providing an access key and secret key,
we associate a restricted IAM role with its
Kubernetes service account.

For database passwords and API credentials, we
recommend AWS Secrets Manager with appropriate
access controls and rotation policies.

This gives us workload-level access control and
credential lifecycle management.

---

## IRSA Configuration

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: application-sa
  namespace: application

  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT:role/app-role
```

Deployment pod configuration:

```yaml
spec:
  serviceAccountName: application-sa
```

The IAM role trust policy must authorize the specific
OIDC provider, namespace and service account.

## IRSA Architecture

```mermaid
flowchart TD
    A[Application Pod]
    B[Kubernetes Service Account]
    C[OIDC Identity Token]
    D[AWS STS]
    E[Temporary AWS Credentials]
    F[Authorized AWS Services]

    A --> B --> C --> D --> E --> F
```

## Fargate Execution Role vs IRSA

| Fargate Execution Role | IRSA |
|---|---|
| Used by Fargate infrastructure | Used by application workload |
| Pulls images from ECR | Accesses authorized AWS services |
| Associated with Fargate profile | Associated with service account |

## Key Terminology

Least Privilege, Workload Identity, Temporary Credentials,
Identity Federation and Credential Lifecycle Management.
