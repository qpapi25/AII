
# Enterprise Conversational and Agentic AI Architecture

## 1. Why We Introduced Conversational AI

In our existing insurance environment, we have multiple
enterprise applications supporting different business
functions.

For example, eBao manages life insurance policies,
EASE supports new business, and SGMI manages claims.

These applications are effective at executing business
transactions.

However, customers and employees still need to navigate
different application screens or search multiple systems
to retrieve information.

Through our conversational AI POC, we explored how to
provide a unified conversational experience above these
existing applications.

The objective is not to replace the core applications.

The objective is to make existing business capabilities
more accessible through natural language while maintaining
security, governance and existing business controls.

## 2. Traditional Architecture vs AI Architecture

```mermaid
flowchart TD
    subgraph Traditional
        A[Customer]
        B[Application Screens]
        C[Business Application]
        D[Enterprise APIs]
        A --> B --> C --> D
    end

    subgraph Agentic_AI
        E[Customer]
        F[Conversational Interface]
        G[AI Orchestrator]
        H[Specialized AI Agents]
        I[MCP / Enterprise Tools]
        J[Enterprise APIs]
        E --> F --> G --> H --> I --> J
    end
```

In traditional architecture, the user determines
which application and functionality to access.

In agentic AI architecture, the user explains what
they want in natural language.

The AI orchestrator identifies the intent and selects
the appropriate workflow or enterprise tool.

The underlying business systems remain unchanged.

## 3. Complete Enterprise AI Architecture

```mermaid
flowchart TD
    A[Customer / Agent / Employee]
    B[Conversational AI Portal]
    C[WAF / API Gateway / Authentication]
    D[FastAPI Backend]
    E[Input Guardrails / PII Protection]
    F[LangGraph Supervisor]

    G[New Business Agent]
    H[Policy Servicing Agent]
    I[Claims Agent]
    J[Knowledge Agent]

    K[AI Gateway - LiteLLM]
    L[Amazon Bedrock]
    M[Azure OpenAI]
    N[Internal vLLM]
    O[Approved External LLM]

    P[MCP Client / Tool Authorization]
    Q[Enterprise MCP Servers]
    R[GIIL / Enterprise APIs]

    S[EASE]
    T[eBao]
    U[SGMI Pega]
    V[CorePAS]

    W[RAG Retrieval Service]
    X[PostgreSQL pgvector]
    Y[Amazon S3 Documents]

    Z[Human Approval]
    AA[Output Guardrails]
    AB[Final Response]

    A --> B --> C --> D --> E --> F

    F --> G
    F --> H
    F --> I
    F --> J

    F <--> K
    K --> L
    K --> M
    K --> N
    K --> O

    G --> P
    H --> P
    I --> P

    P --> Q --> R
    R --> S
    R --> T
    R --> U
    R --> V

    J --> W --> X
    Y --> X

    R --> F
    W --> F

    F <--> Z
    F --> AA --> AB
```

## 4. How I Explain the Complete Architecture

From an architecture perspective, we introduce a
conversational frontend that communicates with our
application backend through API Gateway.

Before the request reaches the AI layer, we validate
the user's identity, check the request and protect
sensitive information.

We use LangGraph as the proposed orchestration framework.

Its responsibility is to understand the user's intent
and route the request to the appropriate specialized
agent.

For example, if the customer asks about claim status,
the orchestrator selects the Claims Agent.

If the customer asks about premium payments, it selects
the Policy Servicing Agent.

If the customer asks about insurance product terms,
it can retrieve approved knowledge through RAG.

For real-time business information, the agents communicate
with enterprise applications through MCP or authorized APIs.

We can introduce LiteLLM as a centralized AI gateway
to manage access to multiple approved model providers.

Finally, before returning the response, we apply output
guardrails to reduce sensitive information leakage and
unsupported business statements.

## 5. Real-Time Scenario — Claim Status

Suppose a customer opens the conversational AI portal
and asks:

"What is the status of my hospitalization claim?"

The customer doesn't need to know that the underlying
claims application is SGMI or Pega.

The AI orchestrator understands that the customer wants
to retrieve claim information.

It routes the request to the Claims Agent.

The agent selects an approved claim status tool, which
retrieves information from the existing enterprise
application through MCP and GIIL.

Once the claim information is returned, the LLM converts
the structured response into natural language.

For example:

"Your claim has been approved, and the payment is
currently being processed."

The important point is that the LLM does not invent
the claim status.

It retrieves the information from the authoritative
business application.

```mermaid
sequenceDiagram
    actor Customer
    participant API as API Gateway
    participant Backend as FastAPI
    participant Guard as Input Guardrails
    participant LG as LangGraph
    participant Agent as Claims Agent
    participant MCP
    participant GIIL
    participant SGMI as SGMI Pega
    participant LLM as AI Gateway / LLM
    participant Output as Output Guardrails

    Customer->>API: What is my claim status?
    API->>Backend: Authenticated request
    Backend->>Guard: Validate and protect input
    Guard-->>Backend: Approved input
    Backend->>LG: Process request
    LG->>Agent: Route claims intent
    Agent->>MCP: Get authorized claim status
    MCP->>GIIL: Invoke claims API
    GIIL->>SGMI: Retrieve claim status
    SGMI-->>GIIL: Claim information
    GIIL-->>MCP: Structured response
    MCP-->>Agent: Validated result
    Agent->>LLM: Generate grounded response
    LLM-->>Agent: Natural language response
    Agent->>Output: Validate response
    Output-->>Backend: Approved response
    Backend-->>Customer: Claim status
```

## 6. Why LangGraph?

In a simple chatbot, we can send a user question
directly to an LLM and return the response.

However, enterprise business scenarios are more complex.

For example, a customer may start by asking about
policy coverage, then ask about claim eligibility
and finally request assistance with claim submission.

These requests require different business capabilities.

LangGraph helps us manage the workflow, maintain state,
select the appropriate agent and control tool execution.

It also allows us to introduce conditional routing
and human approval wherever required.

```mermaid
flowchart TD
    A[User Request]
    B[LangGraph Supervisor]
    C{Identify Intent}
    D[New Business Agent]
    E[Policy Agent]
    F[Claims Agent]
    G[Knowledge Agent]
    H[Authorized Tools / RAG]
    I{Human Approval Required?}
    J[Human Review]
    K[Generate Response]
    L[Output Guardrails]

    A --> B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I
    I -->|Yes| J --> K
    I -->|No| K
    K --> L
```

The main benefit is controlled orchestration rather
than allowing the LLM to independently execute every
business operation.

## 7. Why MCP When We Already Have APIs?

We already have enterprise APIs through GIIL.

However, when multiple AI applications need to consume
these APIs, each application may need to maintain
its own integration logic and tool definitions.

For example, a customer chatbot, an employee assistant
and a claims copilot may all need access to the same
claim status functionality.

Instead of duplicating the integration logic in each
AI application, we can expose the approved functionality
through a reusable MCP server.

### Before MCP

```mermaid
flowchart TD
    A[Customer Chatbot]
    B[Employee Assistant]
    C[Claims Copilot]
    D[Custom Integration A]
    E[Custom Integration B]
    F[Custom Integration C]
    G[GIIL Claims API]

    A --> D --> G
    B --> E --> G
    C --> F --> G
```

### After MCP

```mermaid
flowchart TD
    A[Customer Chatbot]
    B[Employee Assistant]
    C[Claims Copilot]
    D[MCP Clients]
    E[Enterprise MCP Server]
    F[GIIL APIs]
    G[SGMI Pega]
    H[eBao]
    I[EASE]

    A --> D
    B --> D
    C --> D
    D --> E --> F
    F --> G
    F --> H
    F --> I
```

MCP provides a standardized interface for AI applications
to discover and invoke approved tools.

The underlying enterprise APIs continue to perform
the actual business operations.

MCP is not replacing APIs. It is standardizing how
AI applications interact with those capabilities.

Authorization must still be enforced by the tool
server and underlying business API.

## 8. Why RAG?

Not every customer question requires a business
transaction or a real-time API call.

Suppose a customer asks:

"What documents are required for hospitalization claims?"

The answer may already exist in an approved claims
guideline or insurance policy document.

Instead of relying on the LLM's general knowledge,
we retrieve the relevant information from approved
enterprise documents.

This is where Retrieval-Augmented Generation helps.

We process the documents, divide them into meaningful
chunks, generate embeddings and store them in a vector
database such as PostgreSQL with pgvector.

When the customer asks a question, we retrieve the
most relevant information and provide it to the LLM
as context.

This helps improve response relevance and grounding.

### Document Ingestion

```mermaid
flowchart LR
    A[Approved Documents]
    B[Amazon S3]
    C[Document Parsing / OCR]
    D[Semantic Chunking]
    E[Embedding Model]
    F[PostgreSQL pgvector]

    A --> B --> C --> D --> E --> F
```

### RAG Retrieval

```mermaid
flowchart TD
    A[Customer Question]
    B[Query Embedding]
    C[Vector Search]
    D[Keyword Search]
    E[Hybrid Retrieval]
    F[Reranking]
    G[Relevant Document Chunks]
    H[LLM]
    I[Grounded Response with Citations]

    A --> B --> C
    A --> D
    C --> E
    D --> E
    E --> F --> G --> H --> I
```

### RAG vs MCP

| Customer Question | Approach |
|---|---|
| What documents are required? | RAG |
| What does my policy generally cover? | Authorized RAG and policy API as needed |
| What is my current claim status? | MCP / Enterprise API |
| When is my next premium due? | MCP / Enterprise API |
| Can you submit my claim? | Authorized business workflow |

RAG is primarily for knowledge retrieval.

MCP provides standardized access to tools and business
capabilities.

Both complement each other.

## 9. Why LiteLLM and an AI Gateway?

In an enterprise environment, we may have access to
multiple approved model providers.

For example, Amazon Bedrock, Azure OpenAI and an
internally hosted LLM.

If every project team independently integrates with
these providers, it becomes difficult to manage
model access, credentials, cost and governance.

We can introduce LiteLLM as a centralized AI gateway.

```mermaid
flowchart LR
    A[AI Applications]
    B[LangGraph Agents]
    C[LiteLLM Gateway]
    D[Amazon Bedrock]
    E[Azure OpenAI]
    F[Internal vLLM]
    G[Approved OpenAI APIs]

    A --> B --> C
    C --> D
    C --> E
    C --> F
    C --> G
```

The gateway gives us a common model access interface.

We can centrally manage approved models, rate limits,
token consumption, application budgets and fallback
routing.

For example, a simple intent classification request
may not require the most expensive model.

We can use a smaller model for classification and
a more capable model for complex reasoning.

For sensitive workloads, we restrict routing to models
and environments approved for that data classification.

This gives us centralized model governance and better
control over inference costs.

## 10. Internal LLM vs External LLM

External or managed LLM services provide access to
powerful models without requiring us to manage the
underlying GPU infrastructure.

For certain enterprise workloads, we may also evaluate
internally hosted models to meet specific data governance
or deployment requirements.

We can use vLLM as an inference serving framework
for compatible internal models.

```mermaid
flowchart TD
    A[AI Application on EKS Fargate]
    B[LiteLLM Gateway]
    C[Managed LLM Providers]
    D[Private Inference Endpoint]
    E[vLLM]
    F[Dedicated GPU Infrastructure]

    A --> B
    B --> C
    B --> D --> E --> F
```

Since our application environment uses EKS Fargate,
we cannot directly run GPU-backed model inference
pods on Fargate.

For internal model hosting, we would require separate
supported GPU infrastructure.

The application can continue running on Fargate
and access the inference service through private
connectivity.

## 11. AI Security and Guardrails

Traditional application security remains necessary.

However, AI introduces additional risks such as prompt
injection, sensitive information leakage, hallucination
and unauthorized tool execution.

We therefore need additional security controls at
different stages of the AI request lifecycle.

```mermaid
flowchart TD
    A[User Input]
    B[Input Guardrails]
    C[PII Detection and Masking]
    D[AI Orchestrator]
    E[Pre-LLM Security Validation]
    F[AI Gateway / LLM]
    G[Tool Authorization]
    H[MCP / Enterprise API]
    I[Tool Response Validation]
    J[Output Guardrails]
    K[Final Response]

    A --> B --> C --> D
    D --> E --> F
    F --> D
    D --> G --> H --> I --> D
    D --> J --> K
```

### Input Guardrails

Suppose a user attempts to manipulate the chatbot
by asking it to ignore security instructions and
retrieve another customer's policy information.

The input guardrail can identify suspicious requests.

However, we do not depend only on prompt filtering.

The backend and enterprise APIs must independently
enforce authentication and authorization.

### PII Protection

Suppose the customer enters their identification
number, phone number or email address.

We can use a framework such as Microsoft Presidio
to identify and mask sensitive information before
sending the request to an approved LLM.

For example:

Original:
"My phone number is +65 8123 4567."

Protected:
"My phone number is <PHONE_NUMBER>."

The actual customer identity remains within the
trusted application backend.

### Tool Guardrails

Even if an LLM selects a tool, it does not automatically
mean the operation is authorized.

We validate the user's permissions, tool arguments
and applicable business rules before execution.

### Output Guardrails

Before returning the generated response, we check
for sensitive information leakage, unsupported
statements and policy violations.

This provides defense in depth across the AI workflow.

## 12. Human-in-the-Loop

One of the most important requirements in banking
and insurance is that AI must not independently
make unauthorized financial or business decisions.

For example, a customer may ask the AI assistant
to approve and settle an insurance claim.

The AI can retrieve claim information, summarize
documents and assist the authorized claims officer.

However, the final approval remains with the
established business workflow and authorized personnel.

```mermaid
flowchart TD
    A[Customer Request]
    B[Claims Agent]
    C[Retrieve Claim Information]
    D[Prepare Business Action]
    E[Validate Authorization]
    F{Approval Required?}
    G[Human Approval Workflow]
    H{Approved?}
    I[Execute Authorized Business API]
    J[Reject / Request Information]
    K[Audit and Customer Notification]

    A --> B --> C --> D --> E --> F
    F -->|Yes| G --> H
    H -->|Yes| I
    H -->|No| J
    F -->|No| I
    I --> K
    J --> K
```

LangGraph can manage the conversational workflow
and pause the interaction when approval is required.

The formal business approval can remain within
Pega or the existing enterprise workflow system.

Once the authorized approval is received, the
workflow can continue and notify the customer.

This maintains human accountability and segregation
of duties.

## 13. Context Engineering

In conversational AI, we need to maintain enough
context to understand the customer's ongoing enquiry.

However, sending the entire conversation history
and every retrieved document to the LLM can increase
cost, latency and irrelevant information.

For example, if a customer has already provided
a claim reference, we don't need to repeatedly send
the entire conversation to identify that reference.

We can maintain structured workflow state containing
the relevant business intent and transaction reference.

We retrieve only the information required for the
current task.

This helps reduce token consumption and context rot
while improving response relevance.

## 14. Traditional DevSecOps vs AI DevSecOps

Our traditional DevSecOps pipeline already focuses
on source code security, dependency security,
infrastructure compliance and container security.

For AI applications, we need to extend the same
delivery framework with additional evaluation controls.

```mermaid
flowchart TD
    A[GitHub]
    B[Jenkins Shared Library]

    subgraph Traditional_Security
        C[SAST / SCA]
        D[Secret Scanning]
        E[IaC Scanning]
        F[Unit and Integration Tests]
    end

    subgraph AI_Evaluation
        G[Prompt Regression Tests]
        H[RAG Evaluation]
        I[Agent Tool Selection Tests]
        J[PII / Guardrail Tests]
        K[Human Approval Tests]
    end

    L[Combined Quality Gate]
    M[Docker Build]
    N[Aqua Container Scan]
    O[SBOM / Signing]
    P[Amazon ECR]
    Q[SIT / UAT]
    R[DAST / End-to-End AI Tests]
    S[Release Manifest / Approval]
    T[Production EKS Fargate]
    U[Continuous Monitoring]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    B --> J
    B --> K

    C --> L
    D --> L
    E --> L
    F --> L
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M --> N --> O --> P
    P --> Q --> R --> S --> T --> U

    classDef traditional fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef ai fill:#f3e8ff,stroke:#9333ea,color:#3b0764
    classDef release fill:#dcfce7,stroke:#16a34a,color:#14532d

    class C,D,E,F traditional
    class G,H,I,J,K ai
    class L,M,N,O,P,Q,R,S,T,U release
```

### How I Explain This in an Interview

In a traditional application, we validate whether
the application code is secure and whether the
business functionality works as expected.

In AI applications, the application may be technically
healthy, but the AI response could still be incorrect.

For example, the agent might select the wrong tool,
retrieve an irrelevant document or expose sensitive
information.

Therefore, we extend our existing DevSecOps framework
with AI-specific evaluation.

We can maintain a regression dataset of approximately
200 representative test scenarios covering business
intents, RAG retrieval, tool selection, PII protection
and human approval enforcement.

Whenever the application, prompt, model configuration
or agent workflow changes, we execute the relevant
evaluation tests.

Only releases satisfying the approved quality and
security requirements can proceed.

## 15. LLMOps and Release Management

Traditional releases primarily track application
code, container images and deployment configurations.

AI applications have additional components that
influence their behavior.

For example, changing a prompt without changing
the application code can still significantly affect
the AI response.

Therefore, we need to maintain version control for:

- Application code
- Container image digest
- LLM model configuration
- Prompt version
- Agent workflow
- MCP tool definitions
- RAG index version
- Guardrail policies
- Evaluation results

We associate these components with an AI release
manifest.

If response quality deteriorates after a release,
we can identify which component changed and apply
the appropriate rollback strategy.

This is an important part of LLMOps and AI release
governance.

## 16. AI Monitoring and Observability

Traditional monitoring focuses on application
availability, response time, CPU, memory and errors.

AI monitoring requires additional visibility.

For example, suppose customers complain that the
chatbot is taking too long to respond.

The application infrastructure may be healthy.

The actual delay could originate from the LLM,
vector database, enterprise API or excessive agent
iterations.

```mermaid
flowchart TD
    A[AI Application]
    B[OpenTelemetry / Application Tracing]
    C[AI Gateway Metrics]
    D[AppDynamics]
    E[CloudWatch]
    F[Prometheus / Grafana]
    G[Operational Alerts]

    A --> B
    A --> C
    B --> D
    B --> E
    B --> F
    C --> F
    D --> G
    E --> G
    F --> G
```

We need end-to-end tracing across the AI workflow
to understand where the time is being consumed.

We also monitor token consumption, model latency,
tool execution failures, guardrail violations and
cost per successful request.

This helps us manage both application reliability
and AI operational performance.

## 17. AI Cost Optimization

Suppose our enterprise AI platform supports
multiple project teams.

If every request is routed to a powerful and
expensive model, our inference costs can increase
significantly.

However, not every request requires complex reasoning.

For example, identifying whether a question relates
to claims or policy servicing can be handled using
a smaller model or deterministic classification.

Complex document analysis may require a more
capable model.

```mermaid
flowchart TD
    A[AI Request]
    B[Data Classification / Routing Policy]
    C[Budget and Rate Limit Validation]
    D{Request Complexity}
    E[Small Model]
    F[Standard Model]
    G[Advanced Model]
    H[Usage and Cost Monitoring]

    A --> B --> C --> D
    D -->|Simple| E
    D -->|Moderate| F
    D -->|Complex| G
    E --> H
    F --> H
    G --> H
```

Through the AI gateway, we can establish project-level
budgets, rate limits and approved model routing.

We also reduce unnecessary token consumption through
context optimization and controlled agent iterations.

The objective is not simply to use the cheapest model.

The objective is to achieve the required business
outcome with an appropriate balance of quality,
security, latency and cost.

## 18. My Role as a DevOps Shared Services Lead

My primary responsibility is to establish a secure
and standardized delivery platform that multiple
application and AI project teams can consume.

I work with application teams, architecture,
cybersecurity and cloud platform teams to define
the appropriate infrastructure and delivery patterns.

For AI workloads, we can extend our existing
DevSecOps framework to support AI evaluation,
model configuration management, secure tool access,
release traceability and operational monitoring.

The AI engineers remain responsible for developing
agent logic, prompts and retrieval capabilities.

Cybersecurity defines the applicable security
requirements.

Our DevOps responsibility is to automate the
approved controls and ensure that the delivery
process is consistent, secure and auditable.

## 19. Complete Interview Answer — 2 to 3 Minutes

In our existing insurance environment, we have
multiple enterprise applications supporting different
business functions.

For example, eBao supports life policy administration,
EASE supports new business, and SGMI based on Pega
supports claims processing.

These applications communicate through enterprise
integration interfaces such as GIIL.

Through our conversational AI POC, we explored how
to introduce an intelligent interaction layer above
these existing applications.

Instead of asking customers to navigate multiple
screens, they can interact with the platform using
natural language.

From an architecture perspective, the proposed
solution uses a conversational frontend, API Gateway
and a Python application backend.

Before sending any information to an LLM, we
introduce input guardrails, PII protection and
authorization controls.

LangGraph manages the orchestration. Based on the
user's intent, it selects the appropriate specialized
agent.

For example, if a customer asks about claim status,
the Claims Agent can retrieve real-time information
from SGMI through MCP and GIIL.

If the customer asks about claim submission guidelines,
we can use RAG to retrieve relevant information from
approved enterprise documents.

We can introduce LiteLLM as a centralized AI gateway
to manage multiple approved model providers, model
routing, token consumption and cost governance.

For sensitive business operations, we retain the
existing human approval and authorization workflows.

The AI can assist the user, but it cannot bypass
established business controls.

From a DevSecOps perspective, we extend our existing
Jenkins delivery framework with AI-specific evaluation,
prompt regression testing, RAG validation and
guardrail testing.

The overall objective is to establish a secure,
scalable and governed AI platform that integrates
with existing enterprise systems rather than
replacing them.

## 20. Professional Terminology

- Conversational AI
- Agentic orchestration
- Intent-based routing
- Specialized agents
- Enterprise tool integration
- Retrieval-Augmented Generation
- Grounded responses
- Centralized AI gateway
- Model abstraction
- Model routing
- Context engineering
- Data minimization
- Defense in depth
- Human-in-the-loop
- Responsible AI governance
- AI release assurance
- Prompt regression testing
- AI evaluation framework
- LLMOps
- Token optimization
- Inference cost governance
- End-to-end observability
- Regulatory compliance

## Architecture and Experience Note

This architecture represents our conversational AI
POC discussions and proposed enterprise design.

The listed AI technologies, evaluation thresholds,
model routing policies and production controls should
not be presented as fully implemented capabilities
unless they were actually implemented.

The existing enterprise applications remain the
authoritative systems of record.
