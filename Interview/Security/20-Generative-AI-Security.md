
# Generative AI and Agentic AI Security Governance

## Interview Answer

For Generative AI and Agentic AI applications,
I would extend our existing enterprise DevSecOps
framework rather than building a completely
separate delivery platform.

Traditional security controls such as SAST, SCA,
container scanning and infrastructure security
would continue to apply.

However, AI applications introduce additional risks,
such as sensitive data leakage, prompt injection,
hallucination and unauthorized tool execution.

Therefore, I would introduce PII masking, input
and output guardrails, centralized model access
governance and MCP tool authorization.

From a CI/CD perspective, I would introduce prompt
regression testing, RAG validation and AI evaluation
gates before production promotion.

For sensitive business transactions, I would enforce
human approval before execution.

---

## AI Security Architecture

```mermaid
flowchart TD
    A[User Request]
    B[Authentication and Authorization]
    C[PII Detection and Masking]
    D[Input Guardrails]
    E[Agent Orchestrator]

    F[RAG Retrieval]
    G[Document Access Controls]

    H[MCP Tools]
    I[Tool Authorization]
    J{Sensitive Operation?}
    K[Human Approval]
    L[Authorized Business API]

    M[LLM Gateway]
    N[Approved LLM]
    O[Output Guardrails]
    P[User Response]

    A --> B --> C --> D --> E
    E --> F --> G
    G --> E

    E --> H --> I --> J
    J -->|Yes| K -->|Approved| L
    J -->|No| L
    L --> E

    E --> M --> N --> E
    E --> O --> P

    classDef security fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef ai fill:#ede9fe,stroke:#9333ea,color:#581c87

    class B,C,D,G,I,J,K,O security
    class E,F,H,M,N ai
```

## What Additional Security Controls Are Required?

| Security Control | Purpose |
|---|---|
| Microsoft Presidio | Detect and mask sensitive information |
| Input Guardrails | Identify prohibited or malicious inputs |
| Output Guardrails | Prevent unsafe responses and data leakage |
| LLM Gateway | Centralized model access and routing |
| MCP Authorization | Restrict tool execution |
| RAG Access Control | Retrieve only authorized documents |
| Human Approval | Authorize sensitive business actions |
| Token Budget | Control inference consumption |
| AI Evaluation | Validate response quality and safety |

Guardrails reduce risk but cannot guarantee complete
protection against prompt injection or hallucination.

Authorization must also be enforced at the tool
and backend API layers.

---

## AI-Specific Jenkins Pipeline

```mermaid
flowchart TD
    A[GitHub Commit]
    B[Traditional DevSecOps Checks]

    subgraph AI["AI-Specific Evaluation"]
        C[Prompt Regression Testing]
        D[RAG Retrieval Validation]
        E[PII Leakage Testing]
        F[Guardrail Testing]
        G[MCP Authorization Testing]
        H[Human Approval Validation]
    end

    I{Evaluation Gates Passed?}
    J[Approved Release]
    K[Block Promotion]

    A --> B
    B --> C & D & E & F & G & H
    C & D & E & F & G & H --> I

    I -->|Yes| J
    I -->|No| K
```

## What Do We Version in an AI Release?

- Application source code.
- Model configuration.
- Prompt templates.
- Agent workflows.
- MCP tool configuration.
- Retrieval settings.
- Embedding and index versions.
- Guardrail policies.
- Evaluation datasets and results.

## Example — AI Evaluation Gates

| Evaluation | Illustrative Acceptance Criteria |
|---|---|
| Intent classification | At least 95% accuracy |
| RAG retrieval | Recall@5 of at least 90% |
| PII leakage | Zero detected in approved test cases |
| Unauthorized tool execution | Zero successful attempts in tests |
| Human approval bypass | Zero successful attempts in tests |
| Prompt regression | Meets approved quality baseline |
| Cost and latency | Within approved limits |

The actual thresholds must be agreed with AI engineering,
QA, cybersecurity and business stakeholders.

## Key Terminology

Responsible AI Governance, LLMOps, Prompt Regression,
Agentic AI Security, Model Governance and AI Evaluation.
