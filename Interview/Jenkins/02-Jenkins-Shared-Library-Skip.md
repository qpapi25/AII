
# Jenkins Shared Library — Mandatory Security Governance

## 1. Interview Answer — Natural Conversation

Since we operate in a shared services model, we support multiple application teams through a centralized Jenkins platform.

We maintain common build functions, security scanning integrations, agent configurations and deployment functions in a centralized Jenkins Shared Library.

However, one of the challenges is ensuring that application teams cannot skip mandatory security scanning.

To address this, we centrally manage Jenkins job configurations and pipeline definitions.

Whenever an application team triggers a build, Jenkins retrieves the approved pipeline definition from our centralized DevOps repository, rather than relying on a pipeline controlled entirely by the application team.

The centralized pipeline invokes the Shared Library, which contains mandatory security stages such as SonarQube, dependency scanning, secret scanning and Aqua container scanning.

Application teams can provide application-specific parameters, such as the technology stack, repository, environment and deployment configuration, but they cannot disable mandatory security stages.

We also restrict Jenkins job configuration and Replay permissions through role-based access control.

If any mandatory security scan fails, Jenkins terminates the pipeline and prevents artifact promotion.

This allows us to achieve centralized security governance while providing flexibility to individual project teams.

---

## 2. Real-Time Use Case

Suppose we support three application teams:

- Customer Service — Java
- Payment Service — Python
- Customer Portal — Node.js

All three applications have different build requirements.

However, the security requirements are common across all three projects.

For example:

- Every application must undergo source code scanning.
- Every application must undergo dependency scanning.
- Every repository must undergo secret scanning.
- Every container image must undergo vulnerability scanning.
- Every production release must satisfy approval requirements.

Instead of allowing each application team to independently implement these controls, we maintain them centrally in our Jenkins Shared Library.

The application team decides what application to build.

The shared services team controls how the application is securely built, scanned and promoted.

---

## 3. How the Architecture Works

```mermaid
flowchart TD

    A[Java Project]
    B[Python Project]
    C[Node.js Project]

    D[Jenkins Build Trigger]

    subgraph CONTROL["Shared Services Controlled"]
        E[Central Jenkins Job Configuration]
        F[Approved Pipeline Definition]
        G[Jenkins Shared Library]
        H[Dynamic Agent Selection]
        I[Application Build]
        J[Mandatory Security Scanning]
        K{Security Policy Passed?}
        L[Block Pipeline]
        M[Approved Artifact Promotion]
        N[Controlled CD Pipeline]
    end

    O[EKS Deployment]

    A & B & C --> D
    D --> E --> F --> G
    G --> H --> I --> J --> K
    K -->|No| L
    K -->|Yes| M --> N --> O

    classDef project fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef governance fill:#ede9fe,stroke:#9333ea,color:#581c87
    classDef security fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef failed fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,D project
    class E,F,G,H governance
    class J,K security
    class L failed
    class M,N,O success
```

---

## 4. How Do We Maintain the Central Repository?

We maintain a centralized DevOps repository in GitHub.

The repository contains approved pipeline definitions, reusable Shared Library functions, Kubernetes agent templates and security integrations.

```text
enterprise-devops/
│
├── jenkins/
│   ├── application-ci.Jenkinsfile
│   ├── application-cd.Jenkinsfile
│   └── infrastructure-ci.Jenkinsfile
│
├── vars/
│   ├── securePipeline.groovy
│   ├── javaBuild.groovy
│   ├── pythonBuild.groovy
│   ├── nodeBuild.groovy
│   ├── sastScan.groovy
│   ├── scaScan.groovy
│   ├── secretScan.groovy
│   ├── aquaScan.groovy
│   ├── dockerBuild.groovy
│   ├── publishToECR.groovy
│   └── helmDeploy.groovy
│
├── resources/
│   ├── agents/
│   │   ├── maven-agent.yaml
│   │   ├── python-agent.yaml
│   │   ├── node-agent.yaml
│   │   └── terraform-agent.yaml
│   │
│   └── policies/
│       └── gitleaks.toml
│
├── jobs/
│   └── application-jobs.groovy
│
└── README.md
```

The shared services team maintains this repository.

Application teams consume the approved capabilities but cannot independently modify the centralized security implementation.

---

## 5. How Do We Enforce Security When Jenkins Is Triggered?

This is the most important part.

Normally, Jenkins can retrieve a Jenkinsfile directly from an application repository.

However, if the application team controls that Jenkinsfile, they could potentially remove security scanning stages.

To prevent this, we configure Jenkins to retrieve the approved pipeline definition from our centralized DevOps repository.

For example, during project onboarding, we configure the Jenkins job as follows:

| Jenkins Configuration | Value |
|---|---|
| Job Name | customer-service-ci |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository | Central DevOps repository |
| Branch | Approved protected branch |
| Script Path | jenkins/application-ci.Jenkinsfile |

The application repository is checked out separately during pipeline execution.

Therefore, when a developer triggers a build, Jenkins executes our centrally controlled pipeline, not an application-controlled Jenkinsfile.

---

## 6. Centralized Jenkinsfile

File: jenkins/application-ci.Jenkinsfile

```groovy
@Library('enterprise-devops@v1.3.0') _

securePipeline(
    application: 'customer-service',
    technology: 'java',
    repository: 'https://github.com/enterprise/customer-service.git',
    branch: 'main'
)
```

This Jenkinsfile is maintained by the shared services team.

The application team cannot remove the Shared Library reference because it does not have permission to modify the centrally managed pipeline.

For multiple projects, we can use centrally managed project configurations or generate individual Jenkins jobs automatically.

---

## 7. Mandatory Security Stages in the Shared Library

File: vars/securePipeline.groovy

```groovy
def call(Map config) {

    def templates = [
        java: 'agents/maven-agent.yaml',
        python: 'agents/python-agent.yaml',
        nodejs: 'agents/node-agent.yaml'
    ]

    def template = templates[config.technology]

    if (!template) {
        error('Unsupported technology stack')
    }

    podTemplate(
        yaml: libraryResource(template)
    ) {

        node(POD_LABEL) {

            stage('Checkout Application') {

                git(
                    url: config.repository,
                    branch: config.branch,
                    credentialsId: 'application-scm'
                )
            }

            stage('Secret Scanning') {
                secretScan()
            }

            stage('Application Build') {

                switch(config.technology) {

                    case 'java':
                        javaBuild()
                        break

                    case 'python':
                        pythonBuild()
                        break

                    case 'nodejs':
                        nodeBuild()
                        break
                }
            }

            stage('SAST Scanning') {
                sastScan(config.technology)
            }

            stage('Dependency Scanning') {
                scaScan(config.technology)
            }

            stage('Docker Image Build') {
                dockerBuild(config)
            }

            stage('Container Security Scan') {
                aquaScan(config)
            }

            stage('Artifact Promotion') {
                publishToECR(config)
            }
        }
    }
}
```

The security stages are mandatory.

We do not provide application-controlled parameters such as:

```groovy
skipSecurity = true
skipAqua = true
skipSonar = true
```

Application teams can select their technology stack, but they cannot disable the applicable security controls.

The example assumes the supporting functions and agent templates contain the necessary tools and integrations.

---

## 8. How Does Jenkins Block the Pipeline?

For example, consider the SonarQube security scanning function.

File: vars/sastScan.groovy

```groovy
def call(String technology) {

    if (technology == 'java') {

        container('maven') {

            withSonarQubeEnv('Enterprise-SonarQube') {

                sh 'mvn sonar:sonar'
            }
        }

        timeout(time: 10, unit: 'MINUTES') {

            waitForQualityGate abortPipeline: true
        }

    } else {

        error("Approved SAST integration required for ${technology}")
    }
}
```

If the SonarQube Quality Gate fails, Jenkins fails the pipeline.

The subsequent artifact promotion stage will not execute.

Similarly, we configure Aqua to fail the pipeline when the container image violates the approved security policy.

The scanner integration must return a failure or explicitly terminate the pipeline when a mandatory policy fails.

Missing scan results, scanner errors and timeouts must also block promotion.

For Python and Node.js, we implement their approved SAST integrations rather than silently skipping the scan.

---

## 9. What If the Developer Removes the Shared Library?

Suppose the developer creates a Jenkinsfile inside the application repository and removes the following line:

```groovy
@Library('enterprise-devops@v1.3.0') _
```

In our centrally managed Jenkins architecture, this does not affect the approved pipeline.

Why?

Because Jenkins is configured to retrieve the pipeline definition from the centralized DevOps repository.

The application repository is checked out only for application source code and approved build inputs.

Jenkins does not execute the application repository's Jenkinsfile as its pipeline definition.

Therefore, removing the Shared Library reference from the application repository does not bypass our mandatory security controls.

---

## 10. How Do We Restrict Jenkins Permissions?

We configure Jenkins RBAC to separate application team permissions from shared services administration.

| Jenkins Permission | Application Team | Shared Services |
|---|---|---|
| View jobs | Allowed | Allowed |
| Trigger builds | Allowed | Allowed |
| View build logs | Allowed | Allowed |
| Configure protected jobs | Restricted | Allowed |
| Create privileged jobs | Restricted | Controlled |
| Replay protected pipelines | Restricted | Controlled |
| Modify Shared Library | Restricted | Allowed |
| Manage credentials | Restricted | Authorized administrators |
| Modify security stages | Restricted | Controlled |
| Access production deployment credentials | Restricted | Authorized CD pipeline |

For example, we restrict the following Jenkins permissions:

- Job/Configure
- Job/Create in protected folders
- Run/Replay
- Credentials management
- Overall/Administer

Application teams can trigger approved jobs but cannot modify their pipeline source, disable security stages or replace the approved Shared Library.

---

## 11. How Do We Configure the Shared Library in Jenkins?

Navigate to:

Manage Jenkins
  → System
  → Global Trusted Pipeline Libraries

Example configuration:

| Configuration | Value |
|---|---|
| Library Name | enterprise-devops |
| Default Version | v1.3.0 |
| Retrieval Method | Modern SCM |
| Repository | Central DevOps repository |
| Credentials | Approved SCM credentials |
| Allow Default Version Override | Disabled |

For this configuration, the centrally managed Jenkinsfile can use:

```groovy
@Library('enterprise-devops') _
```

Jenkins uses the centrally configured default version.

We can also enable Load implicitly if required.

However, loading a Shared Library does not automatically execute its security functions.

Mandatory execution is enforced through the centrally controlled pipeline definition.

Trusted Shared Libraries have elevated privileges, so repository write access must be tightly restricted.

---

## 12. How Do We Automate Project Onboarding?

Instead of manually configuring Jenkins jobs for every application, we can use Jenkins Job DSL.

For example, when a new Java project is onboarded, shared services creates a Jenkins job using the approved pipeline definition.

```groovy
pipelineJob('customer-service-ci') {

    description(
        'Centrally managed secure CI pipeline'
    )

    definition {

        cpsScm {

            scm {

                git {

                    remote {

                        url(
                            'https://github.com/enterprise/enterprise-devops.git'
                        )

                        credentials('devops-scm')
                    }

                    branch('*/main')
                }
            }

            scriptPath(
                'jenkins/application-ci.Jenkinsfile'
            )

            lightweight(true)
        }
    }
}
```

The Job DSL seed job is maintained by shared services.

Application teams do not have permission to modify the generated protected jobs.

This allows us to standardize project onboarding and apply consistent security governance across multiple projects.

---

## 13. What If the Application Team Writes Its Own Pipeline?

An application team may have a specialized requirement that is not supported by the standard Shared Library.

For example, an AI application may require:

- Python model evaluation.
- Prompt regression testing.
- RAG evaluation.
- Custom integration testing.
- Additional security validation.

We assess the requirement and extend the centralized Shared Library where appropriate.

If an alternative pipeline is approved, it must still satisfy mandatory security controls.

Most importantly, application-controlled pipelines do not have access to production deployment credentials or approved artifact promotion identities.

The controlled release pipeline independently validates the required security evidence against the exact artifact digest.

If the evidence is missing, the artifact cannot be promoted.

---

## 14. Real-Time Scenario — Cybersecurity Introduces a New Control

Suppose cybersecurity introduces mandatory SBOM generation for all container images.

Without a Shared Library, every application team would need to modify its individual Jenkinsfile.

In our shared services model, we introduce a reusable function centrally.

File: vars/generateSBOM.groovy

```groovy
def call(String image) {

    container('syft') {

        withEnv(["SCAN_IMAGE=${image}"]) {

            sh '''
                syft "$SCAN_IMAGE" \
                    -o cyclonedx-json > sbom.json
            '''
        }
    }

    archiveArtifacts artifacts: 'sbom.json'
}
```

We then add the mandatory stage to the centralized pipeline.

```groovy
stage('Generate SBOM') {
    generateSBOM(approvedImageReference)
}
```

We update the agent template to include the approved Syft scanner.

We validate the changes against representative applications and release an approved Shared Library version.

Once the centrally controlled jobs adopt that version, the applicable project teams automatically execute the new security stage.

This is one of the biggest advantages of maintaining centralized Shared Libraries.

---

## 15. Additional Production Security Controls

Jenkins-level enforcement is our primary pipeline governance mechanism.

However, we also implement additional controls to prevent alternative deployment paths.

| Security Layer | Responsibility |
|---|---|
| Jenkins Shared Library | Reusable mandatory security functions |
| Central Pipeline Definition | Mandatory execution of security stages |
| Jenkins RBAC | Prevent unauthorized pipeline modifications |
| ECR IAM Permissions | Restrict approved artifact promotion |
| Artifact Signature | Verify artifact authenticity |
| Production IAM Role | Restrict production deployments |
| Kubernetes RBAC | Restrict cluster deployment permissions |
| Release Evidence Validation | Verify mandatory security results |

Application-controlled build code must run with isolated, least-privilege identities.

Production credentials must never be exposed to application-controlled build stages.

For EKS Fargate, we can use separate service accounts and IRSA roles for build, artifact promotion and deployment workloads.

Privileged Docker-in-Docker is not supported on Fargate, so an approved external image build service such as AWS CodeBuild can be used.

---

## 16. Interview Follow-Up Questions

### Q: Does Jenkins automatically enforce Shared Library usage?

No. Jenkins can automatically load a Shared Library, but that does not guarantee that its functions are executed.

We enforce execution through centrally managed pipeline definitions and restricted Jenkins permissions.

### Q: What happens if the developer skips Aqua scanning?

The application team cannot remove the mandatory Aqua stage from the centrally controlled pipeline.

If Aqua scanning fails or its results are missing, artifact promotion is blocked.

### Q: Can application teams customize their pipelines?

Yes. We allow application-specific build parameters and approved extensions, but mandatory security controls remain centrally governed.

### Q: How do you upgrade security controls across multiple projects?

We update the centralized Shared Library, validate the changes, release an approved version and roll it out through centrally managed Jenkins jobs.

### Q: Why do you use Jenkins Job DSL?

We use Job DSL to automate project onboarding and create standardized Jenkins jobs that reference approved pipeline definitions.

### Q: What if someone triggers a different Jenkins job?

That job should not have access to approved artifact promotion or production deployment credentials.

The controlled release pipeline independently validates the required security evidence.

---

## 17. Final Interview Summary — 30 Seconds

In our shared services model, we use Jenkins Shared Libraries to standardize common build, security and deployment activities across multiple application teams.

However, we don't allow application teams to independently control mandatory security stages.

We centrally manage Jenkins job configurations using approved pipeline definitions and Job DSL.

Whenever a build is triggered, Jenkins invokes our centralized Shared Library and executes the applicable mandatory security controls.

We restrict job modification and Replay permissions through Jenkins RBAC.

If security scanning fails or the required evidence is missing, we block artifact promotion.

This is how we achieve centralized security governance without restricting application teams from developing their business functionality.

---

## Technical Accuracy Note

These configurations are reference implementations.

Jenkins Shared Library usage alone does not guarantee security enforcement.

The effective controls are centrally managed pipeline definitions, restricted Jenkins permissions, isolated execution identities, fail-closed security gates and independent artifact promotion validation.

The example functions, scanner integrations and job configurations must be adapted and validated before production use.
```
 
**The key interview point:** We don't enforce security simply by asking developers to use the Shared Library. We enforce it by controlling which pipeline Jenkins executes whenever a build is triggered.

The Markdown above is ready to copy into your repository. It describes the recommended architecture rather than verified configurations from your existing Jenkins environment.