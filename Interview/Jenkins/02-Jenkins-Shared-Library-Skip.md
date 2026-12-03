
## 13. What If Application Teams Do Not Use the Shared Library?

### Interview Answer — Natural Conversation

In a shared services model, providing reusable libraries alone is not sufficient. We also need to establish centralized governance.

During project onboarding, we configure Jenkins jobs using approved pipeline templates and establish mandatory security checks in GitHub branch protection rules.

Application teams can customize their application-specific build requirements, but they cannot bypass mandatory security and release controls.

For example, even if a project team develops its own Jenkinsfile without consuming our Shared Library, it cannot promote an artifact to production unless it satisfies the mandatory security checks and release approval requirements.

We achieve this by restricting production deployment credentials, controlling artifact promotion and enforcing approved pipeline configurations.

The Shared Library provides standardization and reusability, while centralized governance ensures compliance.

---

## 14. How Do We Technically Enforce This?

We implement governance at multiple layers rather than relying only on the Jenkins Shared Library.

```mermaid
flowchart TD

    A[Application Developer]
    B[GitHub Pull Request]
    C[Branch Protection and CODEOWNERS]
    D[Approved Jenkins CI Pipeline]
    E[Mandatory Security Checks]
    F{Security Checks Passed?}
    G[Block Merge or Release]
    H[Approved Artifact Promotion]
    I[Production Release Approval]
    J[Controlled Jenkins CD Pipeline]
    K[Restricted Production IAM Role]
    L[EKS Production Deployment]

    A --> B --> C --> D --> E --> F
    F -->|No| G
    F -->|Yes| H --> I --> J --> K --> L

    classDef control fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef blocked fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef approved fill:#dcfce7,stroke:#16a34a,color:#14532d

    class C,D,E,I,J,K control
    class G blocked
    class H,L approved
```

### Layer 1 — GitHub Branch Protection

During project onboarding, we configure GitHub branch protection rules or repository rulesets for protected branches such as main and release branches.

We enforce the following controls:

- Restrict direct commits to protected branches.
- Require pull requests.
- Require mandatory code reviews.
- Require CODEOWNERS approval.
- Require successful CI and security checks.
- Restrict unauthorized bypass permissions.

For example, if the SonarQube Quality Gate fails or Aqua identifies a policy violation, the required check fails and GitHub blocks the merge.

The required checks must originate from an approved and trusted CI integration.

### Example Mandatory Status Checks

```text
jenkins/build
jenkins/unit-test
jenkins/sonarqube-quality-gate
jenkins/dependency-scan
jenkins/secret-scan
jenkins/container-security
```

These are illustrative check names. The actual names depend on the Jenkins and GitHub integration.

---

### Layer 2 — Protect Jenkinsfile Changes Using CODEOWNERS

We maintain a CODEOWNERS file in each application repository.

File: .github/CODEOWNERS

```text
/Jenkinsfile              @enterprise/devops-team
/jenkins/                 @enterprise/devops-team
/Dockerfile               @enterprise/devops-team
/terraform/               @enterprise/cloud-team
/helm/                    @enterprise/platform-team
/.github/                 @enterprise/devops-team
```

For example, if an application developer removes the Shared Library reference or disables a security scanning stage, the Jenkinsfile change requires approval from the designated DevOps code owners.

CODEOWNERS must be combined with branch protection requiring code-owner approval.

This prevents unauthorized modifications to protected pipeline configurations.

---

### Layer 3 — Jenkins Job Configuration and RBAC

As a shared services team, we centrally manage Jenkins job configurations and access permissions.

During project onboarding, we configure the application repository, approved pipeline definition, build triggers, credentials and execution permissions.

Application teams are allowed to trigger builds and view pipeline results.

However, they are not allowed to independently modify protected production deployment jobs, security controls or production credentials.

| Permission | Application Team | Shared Services |
|---|---|---|
| Trigger application build | Yes | Yes |
| View build logs | Yes | Yes |
| Modify application code | Yes | As required |
| Modify protected Jenkins jobs | No | Yes |
| Modify Shared Library | No | Yes |
| Disable security gates | No | Controlled change only |
| Access production credentials | No | Restricted pipeline identity |

We implement this using Jenkins folder-level permissions, Role-Based Access Control and centrally managed job configurations.

We can also automate project onboarding using Jenkins Job DSL.

---

### Layer 4 — Shared Library Version Governance

We maintain approved Shared Library versions in GitHub.

For example:

```text
v1.0.0 - Initial pipeline framework
v1.1.0 - Mandatory secret scanning
v1.2.0 - Updated build agent images
v1.3.0 - Enhanced container security
```

An application team consumes the approved version:

```groovy
@Library('enterprise-devops@v1.3.0') _

securePipeline(
    application: 'customer-service',
    technology: 'java',
    deployment: 'eks'
)
```

However, an application team might attempt to use an older version that does not contain the latest security controls.

To prevent this, we validate the library version through centrally controlled pipeline configurations or an independent mandatory compliance check.

For centrally managed pipelines, we can also disable the option to override the configured default library version.

The application repository must not be able to modify or bypass the independent compliance validation.

---

### Layer 5 — Mandatory Security Gates

We integrate security scanning into the approved CI pipeline.

For example, SonarQube Quality Gate enforcement:

```groovy
stage('SAST Scan') {

    container('maven') {

        withSonarQubeEnv('Enterprise-SonarQube') {
            sh 'mvn sonar:sonar'
        }
    }

    timeout(time: 10, unit: 'MINUTES') {
        waitForQualityGate abortPipeline: true
    }
}
```

If the Quality Gate fails, Jenkins stops the pipeline.

Similarly, we configure mandatory controls for:

- SAST
- SCA
- Secret scanning
- IaC scanning
- Container vulnerability scanning
- SBOM generation
- Artifact signing
- DAST before production promotion

The production release pipeline independently validates the required security evidence.

This is important because an application-controlled Jenkinsfile must not be able to bypass a scan simply by removing a pipeline stage.

---

### Layer 6 — Restrict ECR Artifact Promotion

We separate development artifact publishing from approved production artifact promotion.

For example:

```text
Application CI Pipeline
        |
        v
Development ECR Repository
        |
        v
Security Scan and SBOM Validation
        |
        v
Artifact Signing and Approval
        |
        v
Approved Release ECR Repository
        |
        v
Production Deployment Pipeline
```

Application build pipelines can publish images to development repositories using restricted IAM permissions.

Only the authorized artifact promotion pipeline can publish approved images to the release repository.

We also enable ECR tag immutability and deploy applications using immutable image digests.

This ensures that the artifact deployed to production is the same artifact that was scanned and approved.

---

### Layer 7 — Restrict Production Deployment Credentials

This is one of the most important controls.

Even if an application team creates its own Jenkinsfile, it should not have access to the production deployment IAM role.

We maintain separate identities for:

| Pipeline | IAM Role |
|---|---|
| Application build | jenkins-build-role |
| Development deployment | jenkins-dev-deploy-role |
| SIT deployment | jenkins-sit-deploy-role |
| Artifact promotion | jenkins-artifact-promotion-role |
| Production deployment | jenkins-prod-deploy-role |

The production deployment role is accessible only to the authorized CD pipeline.

For Jenkins agents running on EKS Fargate, we can use IAM Roles for Service Accounts (IRSA).

### Production Deployment Service Account

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-prod-deploy
  namespace: jenkins-prod
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/jenkins-prod-deploy-role
```

### IAM Role Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/OIDC_PROVIDER"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "OIDC_PROVIDER:aud": "sts.amazonaws.com",
          "OIDC_PROVIDER:sub": "system:serviceaccount:jenkins-prod:jenkins-prod-deploy"
        }
      }
    }
  ]
}
```

We restrict who can create pods using this service account and who can modify the production agent templates.

The production namespace and deployment jobs must be isolated from application-controlled pipelines.

The deployment role also requires appropriate EKS access and Kubernetes RBAC permissions.

Simply knowing the IAM role name does not provide access to production.

---

### Layer 8 — Production Release Approval

Before deploying to production, we validate the release evidence.

For example:

- Approved change request.
- Successful CI pipeline.
- Security scan results.
- Approved artifact digest.
- Valid artifact signature.
- Required SIT and UAT results.
- Authorized release approval.

A simplified Jenkins approval stage:

```groovy
stage('Production Approval') {

    input(
        message: 'Approve production deployment?',
        submitter: 'production-release-approvers'
    )
}
```

The approval group must be centrally managed.

After approval, the controlled CD pipeline deploys the approved artifact.

```groovy
stage('Production Deployment') {

    container('helm') {

        sh '''
            helm upgrade --install customer-service ./chart \
              --namespace customer-service \
              --set-string image.digest="$APPROVED_IMAGE_DIGEST" \
              --atomic \
              --timeout 10m
        '''
    }
}
```

The Helm chart must support digest-based image references.

The approval must be associated with the specific artifact and release evidence, rather than being a generic approval for any deployment.

---

## 15. Real-Time Scenario — Application Team Bypasses Shared Library

Suppose one application team decides to maintain its own Jenkinsfile instead of consuming our centralized Shared Library.

The developer removes the following reference:

```groovy
@Library('enterprise-devops@v1.3.0') _
```

The developer then creates a simple pipeline:

```groovy
pipeline {

    agent any

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}
```

This pipeline performs the application build but does not execute mandatory security scanning.

What happens in our shared services model?

First, the Jenkinsfile change requires DevOps CODEOWNERS approval.

Second, GitHub requires successful security status checks from the approved CI integration.

Third, even if the team successfully builds the application using its own pipeline, it cannot publish directly to the approved production release repository.

Fourth, the production CD pipeline validates the mandatory security evidence and approved artifact digest.

Finally, the application pipeline does not have access to the production deployment IAM role.

Therefore, the application team cannot bypass the mandatory production release controls.

This is how we implement defense in depth across GitHub, Jenkins, ECR, IAM and Kubernetes.

---

## 16. What If a Project Has a Special Requirement?

We do not force every project to use exactly the same build commands.

For example, a project might require:

- A different Java version.
- A specialized Python environment.
- Custom integration testing.
- AI model evaluation.
- Additional database migration steps.
- Vendor-specific deployment tools.

We assess the requirement and either extend the Shared Library or approve an alternative pipeline implementation.

However, the alternative pipeline must still satisfy the mandatory security, artifact promotion and production release controls.

This gives application teams flexibility without compromising enterprise governance.

---

## 17. Key Benefits of the Shared Services Model

- Develop once and reuse across multiple projects.
- Centralize engineering standards.
- Standardize build environments.
- Simplify Maven, Python and Terraform upgrades.
- Centralize security scanning integrations.
- Reduce pipeline duplication.
- Accelerate project onboarding.
- Prevent unauthorized production deployments.
- Improve auditability and regulatory compliance.
- Enable application team independence.

---

## 18. Final Interview Summary

In our shared services model, we provide reusable engineering capabilities through a centralized Jenkins Shared Library.

Application teams consume these capabilities based on their technology and deployment requirements.

However, we do not rely solely on the Shared Library for security enforcement.

We implement governance across GitHub branch protection, CODEOWNERS, Jenkins RBAC, mandatory security gates, ECR artifact promotion, IAM permissions and production release approvals.

This allows us to provide flexibility to application teams while maintaining centralized security and release governance.

Our objective is centralized governance with decentralized application delivery.

---

## Technical Accuracy Note

These configurations represent a recommended enterprise implementation pattern.

Jenkins Shared Library usage is not automatically mandatory.

Effective enforcement requires independent security validation, protected pipeline configurations, restricted credentials and controlled artifact promotion.

The actual implementation depends on the organization's Jenkins configuration, GitHub rulesets, IAM policies, Kubernetes RBAC and cybersecurity requirements.
