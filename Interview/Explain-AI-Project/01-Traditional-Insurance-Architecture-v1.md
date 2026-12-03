
# Traditional Enterprise Insurance Application Architecture

## 1. Business Overview

The enterprise insurance platform supports multiple business lines:

- Life Insurance
- Individual Health Insurance
- Corporate Health Insurance
- General Insurance

The application landscape supports the complete insurance lifecycle, from customer acquisition and policy issuance to claims settlement and financial reporting.

## 2. Insurance Business Lifecycle

Customer Acquisition
→ Product Selection
→ Quotation
→ Application Submission
→ Underwriting
→ Policy Issuance
→ Premium Collection
→ Policy Servicing
→ Claims Processing
→ Claims Settlement
→ Financial Reporting

## 3. Core Enterprise Applications

| Application | Business Function |
|---|---|
| Salesforce / DigiOne | Customer acquisition and sales |
| EASE / iPOS | New business application submission |
| DMS | Distribution and agent management |
| Product Engine | Insurance product configuration |
| Quotation Engine | Premium calculation and quotation |
| URE / AURA | Underwriting and risk assessment |
| eBao / InsureMo | Life insurance policy administration |
| CorePAS | Health insurance policy administration |
| Compass | Corporate health insurance |
| SGMI / Pega | Claims processing and workflow |
| HLS | Customer and policy servicing |
| GIIL | Enterprise application integration |
| ODS | Operational data store |
| MDP | Email and SMS notifications |
| OTX | Document and letter generation |
| LifePay / 2C2P | Payment processing |
| PSGL | Financial accounting |
| GCP / Qlik Sense | Analytics and reporting |

## 4. Traditional Application Architecture

```mermaid
flowchart TD
    A[Customers / Agents / Brokers / Staff]
    B[Web Portal / Mobile / Staff Applications]
    C[Salesforce / DigiOne / EASE / iPOS]
    D[GIIL Enterprise Integration Layer]
    E[eBao Life Policy Administration]
    F[CorePAS Health Insurance]
    G[Compass Corporate Insurance]
    H[SGMI Pega Claims]
    I[HLS Policy Servicing]
    J[Operational Data Store]
    K[Payment Systems]
    L[Finance and Reporting]
    M[MDP Notifications]
    N[OTX Document Generation]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
    E --> J
    F --> J
    G --> J
    H --> D
    D --> K
    D --> M
    D --> N
    J --> L
    K --> L
```

## 5. Infrastructure Architecture

The following represents a reference AWS infrastructure
pattern for containerized enterprise applications.

```mermaid
flowchart TD
    A[Customer / Enterprise User]
    B[Route 53 DNS]
    C[AWS WAF]
    D[Application Load Balancer]
    E[EKS Fargate]
    F[Frontend Application Pods]
    G[Backend Application Pods]
    H[Batch Processing Pods]
    I[GIIL Integration APIs]
    J[Amazon RDS]
    K[Amazon EFS]
    L[Amazon S3]
    M[Amazon MSK Kafka]
    N[AWS Secrets Manager]
    O[AWS KMS]
    P[Amazon CloudWatch]
    Q[AppDynamics Controller]
    R[Amazon ECR]

    A --> B --> C --> D
    D --> E
    E --> F
    F --> G
    E --> H
    G --> I
    G --> J
    G --> K
    G --> L
    G --> M
    G --> N
    N --> O
    E --> P
    G --> Q
    R --> E
```

## 6. AWS Infrastructure Components

| AWS Service | Purpose |
|---|---|
| Route 53 | DNS resolution |
| AWS WAF | Web application protection |
| ALB | Application traffic distribution |
| Amazon EKS | Kubernetes orchestration |
| AWS Fargate | Serverless Kubernetes compute |
| Amazon ECR | Container image repository |
| Amazon RDS | Managed relational database |
| Amazon EFS | Shared persistent file storage |
| Amazon S3 | Documents and object storage |
| Amazon MSK | Kafka-based event streaming |
| AWS Secrets Manager | Application secrets |
| AWS KMS | Encryption key management |
| AWS IAM | Identity and access management |
| Amazon CloudWatch | Logs, metrics and alerts |
| AWS CloudTrail | AWS API activity auditing |
| AWS GuardDuty | Threat detection |
| AWS Security Hub | Centralized security findings |
| AWS Backup | Supported resource backup management |

## 7. EKS Fargate Architecture

Our Kubernetes infrastructure pattern uses AWS Fargate
rather than self-managed EC2 worker nodes.

### Control Plane

- Kubernetes API Server
- etcd
- Kubernetes Scheduler
- Controller Manager
- AWS-managed control plane infrastructure

### Data Plane

- Fargate profiles
- Kubernetes application pods
- Private subnets
- Pod execution roles
- Kubernetes service accounts
- IAM Roles for Service Accounts (IRSA)

### Application Deployment Flow

GitHub
→ Jenkins
→ Docker Image Build
→ Aqua Security Scan
→ Amazon ECR
→ Helm Deployment
→ EKS Fargate
→ Application Pods
→ ALB IP Target Registration

### Important Characteristics

- AWS manages the underlying compute infrastructure.
- Each Fargate pod receives isolated compute capacity.
- Application pods consume private subnet IP addresses.
- ALB uses IP targets for Fargate workloads.
- IRSA provides workload-level AWS permissions.
- Privileged containers and DaemonSets are not supported.
- Application scaling is managed through Kubernetes
  replica counts and supported autoscaling mechanisms.

## 8. eBao Life Insurance Architecture

eBao is the core life insurance policy administration
platform.

Its business responsibilities include:

- Policy issuance
- Policy administration
- Policy lifecycle management
- Policy information retrieval
- Policy servicing
- Premium-related information

### Kubernetes Application Organization

The documented application architecture contains two
logical namespaces:

- ebao
- hsbcsg

### ebao Namespace

Shared platform services include:

- gateway
- api-mgmt-web
- audit-service
- audit-web
- batch
- configcenter-web
- user-mgmt-service
- otel-collector
- traefik
- db-init
- db-release

### hsbcsg Namespace

Insurance business application services include:

- hsbcsg-bs
- hsbcsg-nb-bff
- hsbcsg-nb2-ui
- hsbcsg-pa-bff
- hsbcsg-pa2-ui
- hsbcsg-claim-bff
- hsbcsg-claim-bs
- hsbcsg-claim-ui
- hsbcsg-communication-bff
- hsbcsg-dashboard-ui
- hsbcsg-sor
- hsbcsg-admin-ui

### BFF Architecture

BFF stands for Backend for Frontend.

A BFF provides backend services tailored to the
requirements of a specific frontend application.

Example:

Policy Administration User
→ Policy Administration UI
→ Policy Administration BFF
→ Business Services
→ Policy Data

```mermaid
flowchart TD
    A[Policy Administration User]
    B[Policy Administration UI]
    C[Policy Administration BFF]
    D[Business Services]
    E[Policy Data]

    A --> B --> C --> D --> E
```

The BFF helps separate frontend requirements from
underlying business service implementations.

## 9. GIIL Enterprise Integration Layer

GIIL provides enterprise integration between multiple
insurance applications.

Instead of every application directly integrating with
every other application, the enterprise integration layer
provides controlled integration interfaces.

### Integration Capabilities

- REST APIs
- HTTPS communication
- JSON payloads
- Authentication and authorization
- Request and response transformation
- Routing
- Error handling
- Integration monitoring
- Audit logging

Exact capabilities depend on the implemented interface.

### Example Without Enterprise Integration

```mermaid
flowchart LR
    A[EASE] --> B[eBao]
    A --> C[Pega]
    A --> D[HLS]
    C --> B
    D --> B
    D --> C
```

### Example With GIIL

```mermaid
flowchart LR
    A[EASE] --> G[GIIL]
    B[Pega] --> G
    C[HLS] --> G
    D[Salesforce] --> G
    G --> E[eBao]
    G --> F[CorePAS]
    G --> H[Enterprise Services]
```

### Benefits

- Reduced point-to-point integration.
- Centralized integration governance.
- Standardized API contracts.
- Improved security and auditability.
- Reduced application coupling.
- Reusable enterprise interfaces.

## 10. Enterprise Integration Matrix

| Source / System | Business Purpose | Integration Pattern |
|---|---|---|
| EASE | New business submission | GIIL APIs |
| Salesforce / DigiOne | Sales and new business | GIIL APIs |
| HLS | Customer and policy servicing | GIIL APIs |
| SGMI | Policy and claims information | GIIL APIs |
| DMS | Agent and distribution information | Files / Kafka |
| ODS | Operational data distribution | Data integration / DMS |
| GCP | Reporting and analytics | Data pipelines / Airflow |
| Strategic Payment | Payment processing | GIIL APIs |
| ARE / PSGL | Accounting and reconciliation | S3 / Finance integration |
| OTX | Dynamic letter generation | GIIL APIs |
| MDP | Email and SMS notifications | GIIL APIs |
| Toppan | Hardcopy printing | File / Document integration |

Note: AWS Database Migration Service and the insurance
Distribution Management System are different systems,
although both may be referred to as DMS.

## 11. Real-Time Business Use Case — Claims Processing

### Scenario

A customer submits a hospitalization claim.

The claims officer registers the claim in SGMI/Pega.

### Step-by-Step Flow

1. Claims officer logs into the claims application.
2. Customer and policy information is entered.
3. SGMI retrieves relevant policy information through GIIL.
4. GIIL invokes the appropriate eBao policy API.
5. eBao returns policy information.
6. SGMI evaluates the claim using its business workflow.
7. Supporting documents are reviewed.
8. Authorized claims personnel approve or reject the claim.
9. Approved settlement is processed through the appropriate
   payment integration.
10. Customer notification is generated.
11. Financial records are updated.

Exact approval and settlement rules are governed by the
implemented claims workflow.

```mermaid
sequenceDiagram
    actor Officer as Claims Officer
    participant Pega as SGMI Pega
    participant GIIL
    participant eBao as eBao Life PAS
    participant Payment as Payment System
    participant MDP as Notification Service

    Officer->>Pega: Register hospitalization claim
    Pega->>GIIL: Request policy information
    GIIL->>eBao: Retrieve policy details
    eBao-->>GIIL: Policy information
    GIIL-->>Pega: Policy response
    Pega->>Pega: Claims workflow and validation
    Pega-->>Officer: Review required
    Officer->>Pega: Authorized approval
    Pega->>GIIL: Initiate approved settlement
    GIIL->>Payment: Process payment
    Payment-->>GIIL: Payment status
    GIIL-->>Pega: Settlement status
    Pega->>GIIL: Request notification
    GIIL->>MDP: Notify customer
```

## 12. Traditional Application Security

### Network Security

- Private application and database subnets
- Security groups
- Network ACLs
- AWS WAF
- Restricted inbound and outbound connectivity
- Private endpoints where supported
- TLS encryption

### Identity Security

- Enterprise SSO
- Active Directory integration
- Role-Based Access Control
- IAM least privilege
- Kubernetes RBAC
- IRSA for application workloads
- Secrets Manager

### Data Security

- KMS encryption at rest
- TLS encryption in transit
- Database access controls
- Data classification
- Audit logging
- Backup and recovery

### Application Security

- SAST
- SCA
- Secret scanning
- IaC scanning
- Container vulnerability scanning
- DAST
- Controlled artifact promotion

## 13. Traditional DevSecOps Pipeline

```mermaid
flowchart TD
    A[GitHub Pull Request]
    B[Jenkins Shared Library]
    C[SAST - SonarQube]
    D[SCA - Snyk]
    E[Secret Scan - Gitleaks]
    F[IaC Scan - Checkov]
    G[Security Quality Gate]
    H[Docker Build]
    I[Aqua Container Scan]
    J[SBOM Generation]
    K[Amazon ECR]
    L[Artifact Signing]
    M[SIT Deployment]
    N[DAST and Integration Testing]
    O[Release Approval]
    P[Production EKS Fargate]
    Q[Monitoring and Operations]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H --> I --> J --> K --> L
    L --> M --> N --> O --> P --> Q
```

This represents a comprehensive reference pipeline.
Individual controls must be distinguished as implemented,
evaluated or proposed.

## 14. Monitoring and Observability

### AppDynamics

Application-level monitoring:

- Business transactions
- Application response time
- JVM heap utilization
- Garbage collection
- Thread utilization
- Database response time
- External service dependencies
- Transaction snapshots
- Application flow maps
- Health rules and alerts

### CloudWatch

Infrastructure and application monitoring:

- Container logs
- AWS service metrics
- Application alarms
- Operational dashboards

### Kubernetes Monitoring

- Pod availability
- Pod restarts
- Deployment replica status
- CPU and memory utilization
- Application readiness
- Container termination reasons

## 15. Limitations of Traditional Architecture

Traditional enterprise applications are effective for
structured business processes.

However, users may need to:

- Navigate multiple application screens.
- Understand application-specific workflows.
- Search documents manually.
- Contact support teams for information.
- Perform repetitive information retrieval.
- Access different applications for related information.

Traditional applications require predefined interfaces
and deterministic business workflows.

Conversational AI can provide an additional intelligent
interaction layer without replacing the underlying
enterprise systems.

## 16. Natural Interview Explanation

Our existing enterprise application landscape supports
the complete insurance business lifecycle.

For new business, we have applications such as EASE
and iPOS. For life policy administration, we use eBao.
For claims processing, we have SGMI based on Pega.

These applications communicate through enterprise
integration interfaces such as GIIL.

For example, when a claims officer registers a claim
in SGMI, the application can retrieve relevant policy
information from eBao through GIIL.

The claims workflow manages validation, approval and
settlement according to established business rules.

From an infrastructure perspective, we support
cloud-native application delivery using AWS, Kubernetes,
EKS Fargate, Terraform, Jenkins and centralized security
governance.

The existing architecture is primarily application-driven
and workflow-driven.

The opportunity we explored through conversational AI
was to introduce an intelligent interaction layer above
these existing applications while retaining the core
systems as the authoritative systems of record.

## 17. Architecture Accuracy

This document combines the previously discussed
application landscape with a reference infrastructure
architecture.

Exact production network topology, database mappings,
recovery configurations and integration sequences
require verification against approved architecture
documents.
