
# Traditional Enterprise Insurance Application Architecture

## 1. Business Overview

Our insurance application landscape supports the complete
insurance lifecycle, starting from customer acquisition
and new business through policy administration,
servicing, claims and settlement.

We have multiple enterprise applications, each responsible
for a specific business function.

For example, eBao manages life insurance policies,
EASE supports new business applications, and SGMI,
which is based on Pega, supports claims processing.

These applications communicate through an enterprise
integration layer called GIIL.

## 2. Business Application Landscape

| Application | Business Function |
|---|---|
| Salesforce / DigiOne | Customer acquisition and sales |
| EASE / iPOS | New business |
| eBao | Life policy administration |
| CorePAS | Health insurance |
| Compass | Corporate insurance |
| SGMI / Pega | Claims processing |
| HLS | Policy servicing |
| GIIL | Enterprise integration |
| ODS | Operational data store |
| MDP | Customer notifications |
| PSGL | Financial accounting |

## 3. Traditional Application Architecture

```mermaid
flowchart TD
    A[Customers / Agents / Employees]
    B[Web Portal / Mobile / Staff Applications]
    C[Enterprise Integration - GIIL]
    D[EASE - New Business]
    E[eBao - Life Insurance]
    F[CorePAS - Health Insurance]
    G[SGMI Pega - Claims]
    H[HLS - Policy Servicing]
    I[ODS - Operational Data]
    J[Payment Systems]
    K[Finance and Reporting]
    L[Customer Notifications]

    A --> B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    E --> I
    F --> I
    G --> C
    C --> J
    C --> L
    I --> K
    J --> K
```

### How I Explain This in an Interview

In our insurance environment, we have different
applications supporting different business functions.

For example, when a customer purchases a life insurance
policy, the new business application manages the
application submission, and eBao maintains the policy
after issuance.

Later, if the customer submits a claim, SGMI manages
the claims workflow.

However, SGMI needs to know whether the customer's
policy is active and what coverage is available.

Rather than directly connecting to the eBao database,
SGMI retrieves the required information through GIIL.

This gives us controlled integration between applications
while maintaining clear ownership of business data.

## 4. AWS Infrastructure Architecture

```mermaid
flowchart TD
    A[Enterprise Users]
    B[Route 53]
    C[AWS WAF]
    D[Application Load Balancer]
    E[EKS Fargate]
    F[Frontend Pods]
    G[Backend Pods]
    H[Batch Pods]
    I[GIIL Integration APIs]
    J[Amazon RDS]
    K[Amazon EFS]
    L[Amazon S3]
    M[Amazon MSK Kafka]
    N[Secrets Manager / KMS]
    O[CloudWatch / AppDynamics]
    P[Amazon ECR]

    A --> B --> C --> D --> E
    E --> F --> G
    E --> H
    G --> I
    G --> J
    G --> K
    G --> L
    G --> M
    G --> N
    E --> O
    P --> E
```

### How I Explain This in an Interview

From an infrastructure perspective, we support
containerized enterprise applications on AWS.

Our Kubernetes environment uses EKS Fargate, which
means we don't maintain EC2 worker nodes ourselves.

Application traffic comes through the load balancer
and reaches the respective application pods.

Depending on the application requirements, the backend
connects to services such as RDS, EFS, S3 and Kafka.

We use Terraform for infrastructure provisioning,
Jenkins for delivery automation, Aqua for container
security and AppDynamics and CloudWatch for monitoring.

As a shared services team, our responsibility is to
provide a secure, standardized infrastructure platform
that multiple project teams can consume.

## 5. Real-Time Business Scenario — Claims Processing

Suppose a customer submits a hospitalization claim.

The claims officer registers the claim in SGMI.

Before processing the claim, the application needs to
verify the customer's policy information.

SGMI invokes GIIL, which retrieves the relevant policy
details from eBao.

Once the policy information is available, SGMI continues
with its established claims workflow.

After the authorized claims personnel approve the claim,
the settlement and notification processes can continue.

```mermaid
sequenceDiagram
    actor Officer as Claims Officer
    participant SGMI as SGMI Pega
    participant GIIL
    participant eBao
    participant Payment
    participant MDP as Notification Service

    Officer->>SGMI: Register claim
    SGMI->>GIIL: Request policy details
    GIIL->>eBao: Retrieve policy information
    eBao-->>GIIL: Policy information
    GIIL-->>SGMI: Policy response
    SGMI->>SGMI: Validate claim
    SGMI-->>Officer: Request review
    Officer->>SGMI: Authorized approval
    SGMI->>GIIL: Initiate settlement
    GIIL->>Payment: Process approved payment
    SGMI->>GIIL: Request notification
    GIIL->>MDP: Notify customer
```

The important point is that each application maintains
its own business responsibility.

eBao owns policy information, SGMI manages the claims
workflow, and GIIL facilitates enterprise integration.

## 6. Why Do We Need an Integration Layer?

Without a common integration layer, every application
may need to maintain separate connections with multiple
backend systems.

Over time, this increases application dependencies
and maintenance complexity.

### Before Centralized Integration

```mermaid
flowchart LR
    A[Application A] --> D[eBao]
    A --> E[SGMI]
    B[Application B] --> D
    B --> F[HLS]
    C[Application C] --> E
    C --> F
```

### After Centralized Integration

```mermaid
flowchart LR
    A[Application A] --> G[GIIL]
    B[Application B] --> G
    C[Application C] --> G
    G --> D[eBao]
    G --> E[SGMI]
    G --> F[HLS]
```

With GIIL, we can provide reusable integration interfaces
and establish more consistent security, authentication
and monitoring controls.

This reduces unnecessary point-to-point integration
and improves maintainability.

## 7. Traditional DevSecOps Architecture

```mermaid
flowchart TD
    A[GitHub]
    B[Jenkins Shared Library]
    C[SAST / SCA / Secret Scanning]
    D[Terraform / Checkov]
    E[Security Quality Gate]
    F[Docker Build]
    G[Aqua Security Scan]
    H[SBOM / Artifact Signing]
    I[Amazon ECR]
    J[SIT / UAT]
    K[DAST / Integration Testing]
    L[Release Approval]
    M[Production EKS Fargate]
    N[AppDynamics / CloudWatch]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F --> G --> H --> I
    I --> J --> K --> L --> M --> N
```

### How I Explain This in an Interview

Since we operate as a centralized shared services team,
we don't expect every project team to independently
implement its own infrastructure and security framework.

We provide reusable Terraform modules, Jenkins Shared
Libraries and Kubernetes deployment templates.

Whenever a project team builds an application, the
pipeline executes the applicable security checks.

If a vulnerability is identified, we help the project
team understand the root cause and recommend remediation.

Once the application satisfies the required security
and release controls, it can proceed to deployment.

This gives us centralized governance while allowing
project teams to deliver independently.

## 8. Monitoring and Observability

We use application and infrastructure monitoring
to understand application health and performance.

For example, if a customer-facing application becomes
slow, we can use AppDynamics to identify whether the
delay originates from the application, database or
an external API.

At the same time, CloudWatch and Kubernetes monitoring
help us identify infrastructure issues such as pod
restarts, memory utilization and application errors.

This helps us correlate application performance with
underlying infrastructure behavior.

## 9. Why Introduce AI into This Architecture?

The existing applications are effective at processing
insurance transactions.

However, users still need to understand which application
to access, which screen to navigate and where to find
the required information.

For example, a customer who wants to know their claim
status may need to navigate a portal or contact customer
support.

An employee may need to search multiple applications
and documents to answer a customer enquiry.

This is where conversational AI can add value.

Instead of replacing the existing applications,
we introduce an intelligent interaction layer above them.

The existing systems continue to manage business
transactions, while AI helps users interact with those
systems more naturally.

## 10. Professional Terminology

- Enterprise application integration
- System of record
- Business process orchestration
- Cloud-native architecture
- Infrastructure standardization
- Centralized shared services
- API-driven integration
- Loose coupling
- Security governance
- Operational resilience
- Reusable delivery automation
- Separation of responsibilities

## Architecture Note

The diagrams represent the previously discussed insurance
application landscape and reference infrastructure
patterns. Exact production integrations, infrastructure
mappings and settlement workflows require verification.

The DevSecOps diagram includes both established controls
and potential enhancements.
