
# Secret Scanning — Gitleaks

## Interview Answer

Another important security control is secret scanning.

Sometimes developers accidentally commit database
passwords, AWS access keys or API tokens into GitHub.

Even if they remove the credentials in the next commit,
the sensitive information may still exist in Git history.

We integrate Gitleaks into our centralized Jenkins pipeline
to identify recognizable secret patterns.

If a credential is exposed, we don't simply ask the
developer to remove it from the source code.

First, we revoke or rotate the credential, investigate
potential unauthorized usage and then address the
source code and Git history exposure.

We recommend IAM roles or an approved secrets management
solution instead of hardcoded credentials.

---

## Example

### Insecure Configuration

```python
import boto3

s3 = boto3.client(
    "s3",
    aws_access_key_id="EXAMPLE_ACCESS_KEY",
    aws_secret_access_key="EXAMPLE_SECRET_KEY"
)
```

### Recommended Configuration

```python
import boto3

s3 = boto3.client("s3")
```

In EKS Fargate, the AWS SDK can obtain temporary
credentials through IRSA when properly configured.

## Central Configuration

```text
.gitleaks.toml
```

This file can contain organization-specific detection
rules and controlled allowlists.

## Jenkins Integration

```groovy
stage('Secret Scanning') {
    steps {
        sh 'gitleaks git --config .gitleaks.toml'
    }
}
```

## Remediation Flow

```mermaid
flowchart TD
    A[Secret Detected]
    B[Revoke or Rotate Credential]
    C[Investigate Unauthorized Usage]
    D[Remove Hardcoded Credential]
    E[Approved Git History Remediation]
    F[Use IAM Role or Secrets Manager]
    G[Rescan]

    A --> B --> C --> D --> E --> F --> G
```

## Key Terminology

Credential Lifecycle Management, Secret Rotation,
Identity Governance and Sensitive Data Protection.
