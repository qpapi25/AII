
# GitHub — Source Code Governance

## Interview Answer

Coming to source code management, we provide standardized
GitHub repository structures and governance controls.

We configure branch protection, mandatory pull request
approvals and security status checks.

For example, if a developer modifies a Terraform module
or Jenkins pipeline, we want the respective technical
owner to review the change before it is merged.

We can achieve this using CODEOWNERS and protected branches.

Developers can independently work on their application
code, but changes to critical infrastructure and delivery
configurations require appropriate approvals.

This gives us segregation of duties, controlled changes
and complete traceability.

---

## Technical Implementation

### CODEOWNERS

File: `.github/CODEOWNERS`

```text
/terraform/          @organization/cloud-team
/Jenkinsfile         @organization/devops-team
/helm/               @organization/platform-team
/.github/CODEOWNERS  @organization/security-admins
```

### Branch Protection

We configure repository rules to enforce:

- Mandatory pull requests.
- Required reviewer approvals.
- Required CODEOWNERS reviews.
- Mandatory security status checks.
- Restricted direct pushes to main.
- Restricted bypass permissions.

## Where Do We Configure It?

GitHub Repository Settings → Rules / Branch Protection.

For centralized governance, organization-level rulesets
can be applied across multiple repositories.

## Key Terminology

Source Code Governance, Segregation of Duties,
Branch Protection and End-to-End Auditability.
