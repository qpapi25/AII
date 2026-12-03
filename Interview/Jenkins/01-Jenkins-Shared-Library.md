
# Jenkins Shared Library — Shared Services Model

## 1. Interview Answer — 30–60 Seconds

Since we operate in a centralized shared services model, we support multiple project teams with different technology stacks, such as Java, Python and Node.js.

If you look at these projects, most of their CI/CD activities are common, such as application builds, unit testing, security scanning, Docker image creation and Kubernetes deployments.

Rather than asking every project team to develop and maintain its own pipeline, we maintain these common capabilities as reusable functions in a centralized Jenkins Shared Library in GitHub.

The application teams simply reference the library in their Jenkinsfile and provide application-specific parameters.

For example, if it is a Java application, our pipeline uses a Maven agent. If it is an infrastructure project, it uses a Terraform agent.

Whenever we need to upgrade a build tool, introduce a security control or improve the deployment process, we make the changes centrally, validate them and release an approved library version.

This reduces duplication, simplifies maintenance and ensures consistent security and engineering standards across multiple projects.

---

## 2. How Does It Help Project Teams?

For example, suppose we support 20 different application teams.

Without a Shared Library, each team would need to maintain its own build logic, security scanning, deployment scripts and agent configurations.

If cybersecurity introduces a new mandatory security control, we would potentially need to modify 20 different pipelines.

With a Shared Library, we implement the control centrally, validate it and roll out the approved library version across the applicable projects.

This allows application teams to focus on business functionality while shared services takes responsibility for the common delivery framework.

---

## 3. Shared Services Architecture

```mermaid
flowchart TD

    subgraph PROJECTS["Application Project Teams"]
        A[Java Application]
        B[Python Application]
        C[Node.js Application]
        D[Terraform Project]
    end

    E[Application Jenkinsfiles]

    subgraph SHARED["Centralized Shared Services - GitHub"]
        F[Jenkins Shared Library]
        G[Agent Templates]
        H[Security Scan Functions]
        I[Deployment Functions]
        J[Reusable Scripts]
    end

    K[Jenkins Controller]
    L[Kubernetes Plugin]

    subgraph AGENTS["Dynamic Kubernetes Agents"]
        M[Maven Agent]
        N[Python Agent]
        O[Node.js Agent]
        P[Terraform Agent]
        Q[Security Scanner]
        R[Helm and kubectl]
    end

    A & B & C & D --> E
    E --> K
    K --> F
    F --> G & H & I & J
    K --> L
    G --> L
    L --> M & N & O & P & Q & R

    classDef project fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef shared fill:#ede9fe,stroke:#9333ea,color:#581c87
    classDef agent fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef jenkins fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B,C,D,E project
    class F,G,H,I,J shared
    class K,L jenkins
    class M,N,O,P,Q,R agent
```

---

## 4. What Do We Maintain in the Shared Library?

| Common Activity | Reusable Capability |
|---|---|
| Java application build | Maven build function |
| Python application build | Python build function |
| Frontend application build | Node.js build function |
| Agent provisioning | Kubernetes pod templates |
| SAST | SonarQube integration |
| SCA | Dependency scanning |
| Secret scanning | Gitleaks integration |
| IaC scanning | Checkov integration |
| Container scanning | Aqua Security integration |
| Docker image build | Standardized image build workflow |
| ECR publishing | Authentication and artifact publishing |
| Infrastructure provisioning | Terraform workflows |
| Application deployment | Helm and kubectl functions |
| Release governance | Security gates and approvals |
| Notifications | Email or Teams notifications |

---

## 5. How Do We Maintain It in GitHub?

We maintain a dedicated GitHub repository for the Shared Library, separate from application source code repositories.

```text
enterprise-devops/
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
│   ├── terraformPipeline.groovy
│   ├── dockerBuild.groovy
│   ├── publishToECR.groovy
│   ├── helmDeploy.groovy
│   └── sendNotification.groovy
│
├── resources/
│   ├── agents/
│   │   ├── maven-agent.yaml
│   │   ├── python-agent.yaml
│   │   ├── node-agent.yaml
│   │   ├── terraform-agent.yaml
│   │   └── deployment-agent.yaml
│   │
│   └── scripts/
│       ├── build.sh
│       └── validation.sh
│
├── src/
│   └── org/enterprise/devops/
│
└── README.md
```

The vars directory contains reusable Groovy functions.

The resources directory contains agent templates and supporting scripts.

The src directory contains supporting Groovy classes and common implementation logic.

---

## 6. How Does a Project Team Consume the Library?

For example, a Java application team maintains its application source code in a separate GitHub repository.

```text
customer-service/
├── src/
├── pom.xml
├── Dockerfile
└── Jenkinsfile
```

The application Jenkinsfile is very simple.

```groovy
@Library('enterprise-devops@v1.0.0') _

securePipeline(
    application: 'customer-service',
    technology: 'java',
    deployment: 'eks',
    namespace: 'customer-service'
)
```

The project team provides its application-specific parameters.

The centralized Shared Library determines the applicable build stages, agent templates and security controls.

The project team does not need to independently maintain the entire CI/CD pipeline.

---

## 7. How Does Jenkins Select the Correct Agent?

We maintain approved container images and Kubernetes pod templates centrally.

For example, for a Java application, we define a Maven container in the agent template.

### File: resources/agents/maven-agent.yaml

```yaml
apiVersion: v1
kind: Pod

spec:
  serviceAccountName: jenkins-build-agent

  containers:
    - name: maven
      image: maven:3.9-eclipse-temurin-21
      command:
        - cat
      tty: true
```

Similarly, for infrastructure projects, we maintain a Terraform agent.

### File: resources/agents/terraform-agent.yaml

```yaml
apiVersion: v1
kind: Pod

spec:
  serviceAccountName: jenkins-terraform-agent

  containers:
    - name: terraform
      image: hashicorp/terraform:1.9.8
      command:
        - cat
      tty: true

    - name: checkov
      image: bridgecrew/checkov:3.2.300
      command:
        - cat
      tty: true
```

Jenkins uses the Kubernetes plugin to provision the required agent pod dynamically.

---

## 8. How Does the Shared Library Execute the Build?

### File: vars/securePipeline.groovy

```groovy
def call(Map config) {

    def agentTemplates = [
        java: 'agents/maven-agent.yaml',
        python: 'agents/python-agent.yaml',
        nodejs: 'agents/node-agent.yaml'
    ]

    def agentTemplate = agentTemplates[config.technology]

    if (!agentTemplate) {
        error("Unsupported technology")
    }

    podTemplate(
        yaml: libraryResource(agentTemplate)
    ) {

        node(POD_LABEL) {

            stage('Checkout') {
                checkout scm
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
        }
    }
}
```

Based on the technology parameter, the Shared Library selects the corresponding agent template and build function.

This example demonstrates agent selection and build execution. Mandatory security and deployment stages would also be implemented in the complete enterprise pipeline.

---

## 9. Where Do We Maintain the Actual Build Commands?

### File: vars/javaBuild.groovy

```groovy
def call() {

    container('maven') {

        sh 'mvn clean verify'
    }
}
```

### File: vars/pythonBuild.groovy

```groovy
def call() {

    container('python') {

        sh 'pip install -r requirements.txt'

        sh 'pytest'
    }
}
```

### File: vars/nodeBuild.groovy

```groovy
def call() {

    container('nodejs') {

        sh 'npm ci'

        sh 'npm test'

        sh 'npm run build'
    }
}
```

Each container name must match the corresponding Kubernetes agent template.

The sh command executes the actual build activity inside the selected container.

---

## 10. How Do We Introduce a New Security Control?

Suppose cybersecurity introduces mandatory secret scanning for all application repositories.

Instead of asking every project team to modify its Jenkinsfile, we create a reusable secretScan function in the centralized Shared Library.

### File: vars/secretScan.groovy

```groovy
def call() {

    container('gitleaks') {

        sh 'gitleaks git --config .gitleaks.toml'
    }
}
```

We then introduce the mandatory stage in the applicable centralized pipeline.

```groovy
stage('Secret Scanning') {
    secretScan()
}
```

The corresponding agent template must include the approved Gitleaks container, and the scanning policy must be centrally controlled.

We validate the new control, release an approved library version and coordinate its adoption across the relevant projects.

This is how we achieve centralized security enforcement.

---

## 11. How Do We Maintain and Upgrade the Shared Library?

From a maintenance perspective, we treat the Shared Library as an enterprise engineering product.

For example, if a vulnerability is identified in the Maven agent image, we update the approved image in the centralized agent template.

We validate the changes against representative applications, obtain peer review and release a new version of the library.

```text
v1.0.0 - Initial release
v1.1.0 - Added secret scanning
v1.2.0 - Updated Maven agent
v1.3.0 - Enhanced Aqua security integration
```

Application teams consume the approved version.

```groovy
@Library('enterprise-devops@v1.3.0') _
```

For mandatory security updates, we enforce approved minimum versions and deployment controls rather than allowing teams to indefinitely use older library versions.

This gives us controlled upgrades, backward compatibility and centralized maintenance.

---

## 12. Ownership in Shared Services

| Shared Services Team | Application Team |
|---|---|
| Maintain Shared Library | Consume reusable functions |
| Maintain approved agent images | Provide technology requirements |
| Maintain security integrations | Remediate application findings |
| Maintain common deployment logic | Provide application configurations |
| Release approved library versions | Adopt approved versions |
| Troubleshoot pipeline framework | Troubleshoot application code |
| Automate security enforcement | Comply with security requirements |

Cybersecurity defines or approves the security policies.

Shared services automates the implementation and enforcement of those policies.

Application teams own their application code and vulnerability remediation.

---

## 13. Key Benefits

- Develop once and reuse across multiple projects.
- Reduce pipeline code duplication.
- Centralize security controls.
- Standardize build environments.
- Simplify tool and agent upgrades.
- Accelerate project onboarding.
- Reduce maintenance overhead.
- Improve compliance and auditability.
- Enable application team independence.
- Improve engineering productivity.

---

## 14. Key Message for the Interview

Our objective is not to maintain individual pipelines manually for every project.

Our objective is to provide a centralized engineering framework that application teams can consume independently, while shared services maintains governance, security and engineering standards.

We develop once, maintain centrally and reuse across multiple projects.

---

## Technical Accuracy Note

These configurations are illustrative reference implementations.

Agent image versions must be validated and approved before use.

A Shared Library alone cannot prevent security bypass. Mandatory checks, protected repositories, approved library versions and restricted deployment credentials are also required.

If Jenkins agents run on EKS Fargate, privileged Docker-in-Docker is not supported. An approved external build service such as AWS CodeBuild can be used instead.
