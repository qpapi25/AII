
# Jenkins — Centralized DevSecOps Framework

## Interview Answer

Since we support multiple project teams, we don't expect
every team to independently develop its own CI/CD pipeline.

Instead, we maintain a centralized Jenkins Shared Library.

Within this library, we define reusable functions for
application builds, security scanning, Docker image
creation and application deployment.

The project team provides basic information such as
the application name, programming language and deployment
platform.

Our shared library determines which security controls
are applicable and executes the relevant stages.

Mandatory security gates are enforced through centrally
controlled pipelines and deployment permissions.

This reduces duplication and ensures consistent security
standards across multiple projects.

---

## Project-Level Jenkinsfile

```groovy
@Library('enterprise-devsecops') _

securePipeline(
    application: 'customer-service',
    language: 'java',
    deployment: 'eks'
)
```

## Central Shared Library Structure

```text
enterprise-devsecops/
├── vars/
│   ├── securePipeline.groovy
│   ├── sastScan.groovy
│   ├── scaScan.groovy
│   ├── secretScan.groovy
│   ├── iacScan.groovy
│   ├── aquaScan.groovy
│   ├── generateSBOM.groovy
│   ├── signArtifact.groovy
│   └── deployToEKS.groovy
├── src/
└── resources/
```

## Architecture

```mermaid
flowchart TD
    A[Project A Jenkinsfile]
    B[Project B Jenkinsfile]
    C[Project C Jenkinsfile]

    D[Central Jenkins Shared Library]

    A & B & C --> D

    D --> E[SAST]
    D --> F[SCA]
    D --> G[Secret Scanning]
    D --> H[IaC Scanning]
    D --> I[Aqua Security]

    E & F & G & H & I --> J{Security Gates}
    J -->|Pass| K[Approved Deployment]
    J -->|Fail| L[Remediation]
```

## How Do You Prevent Teams from Bypassing Security?

We protect the shared library repository, restrict
production deployment credentials and enforce mandatory
status checks.

A shared library alone is not sufficient if project teams
can bypass it using an alternative deployment pipeline.

## Key Terminology

Engineering Standardization, Reusable Automation,
Centralized Governance and Automated Compliance.
