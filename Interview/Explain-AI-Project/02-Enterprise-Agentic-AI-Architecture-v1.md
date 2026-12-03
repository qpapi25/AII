
# Enterprise Conversational and Agentic AI Architecture

## 1. Business Objective

The objective is to introduce an enterprise conversational
AI platform above existing insurance applications.

Instead of replacing existing core applications, the AI
platform provides an intelligent interaction layer that
allows users to access information and initiate authorized
business workflows through natural language.

Existing applications remain the authoritative systems
of record.

## 2. AI Use Cases

### New Business

- Insurance product enquiries
- Product comparison
- Quotation assistance
- Application status
- Document requirement guidance
- New business application assistance

### Policy Servicing

- Policy status
- Coverage information
- Premium due dates
- Policy document retrieval
- Customer servicing enquiries

### Claims

- Claim status
- Claim submission assistance
- Supporting document requirements
- Settlement information
- Claims workflow assistance
- Human specialist handoff

### Enterprise Knowledge Assistant

- Standard operating procedures
- Insurance product documents
- Approved policy documents
- Internal knowledge retrieval
- Regulatory and compliance guidance

## 3. High-Level Agentic AI Architecture

```mermaid
flowchart TD
    A[Customer / Agent / Employee]
    B[Conversational Web / Mobile / Staff Portal]
    C[Route 53 / AWS WAF]
    D[API Gateway / Authentication]
    E[Internal ALB / EKS Ingress]
    F[FastAPI Application Backend]
    G[Input Guardrails and PII Protection]
    H[LangGraph Supervisor Orchestrator]

    I[New Business Agent]
    J[Policy Servicing Agent]
    K[Claims Agent]
    L[Knowledge RAG Agent]

    M[AI Gateway / LiteLLM]
    N[Amazon Bedrock]
    O[Azure OpenAI]
    P[Internal vLLM]
    Q[Approved External LLM]

    R[MCP Client / Tool Authorization]
    S[Enterprise MCP Servers]
    T[GIIL / Enterprise APIs]

    U[EASE]
    V[eBao]
    W[SGMI Pega]
    X[CorePAS]

    Y[Knowledge Retrieval Service]
    Z[PostgreSQL pgvector]
    AA[Amazon S3 Knowledge Documents]

    AB[Tool Response Validation]
    AC[Human Approval Workflow]
    AD[Output Guardrails]
    AE[Final Response]

    A --> B --> C --> D --> E --> F --> G --> H

    H --> I
    H --> J
    H --> K
    H --> L

    H <--> M
    M --> N
    M --> O
    M --> P
    M --> Q

    I --> R
    J --> R
    K --> R
    R --> S --> T

    T --> U
    T --> V
    T --> W
    T --> X

    L --> Y --> Z
    AA --> Z

    T --> AB
    AB --> H
    Y --> H

    H --> AC
    AC --> H
    H --> AD --> AE
```

## 4. Architecture Technology Stack

| Layer | Proposed Technology |
|---|---|
| Web frontend | React |
| Mobile frontend | React Native |
| DNS | Route 53 |
| Edge security | AWS WAF |
| API management | API Gateway |
| Identity | Enterprise SSO / OIDC |
| Application backend | Python FastAPI |
| Container platform | Amazon EKS Fargate |
| AI orchestration | LangGraph |
| LLM integration | LangChain |
| AI gateway | LiteLLM |
| Managed LLM | Amazon Bedrock |
| Managed LLM | Azure OpenAI |
| External LLM | Approved OpenAI APIs |
| Internal LLM serving | vLLM on suitable GPU compute |
| Tool integration | MCP |
| Enterprise integration | GIIL APIs |
| Knowledge storage | Amazon S3 |
| Vector database | PostgreSQL pgvector |
| Document processing | Docling / OCR |
| PII detection | Microsoft Presidio |
| Session management | Redis / PostgreSQL |
| Secrets | AWS Secrets Manager |
| Encryption | AWS KMS |
| Infrastructure automation | Terraform |
| Application deployment | Helm |
| CI/CD | Jenkins / GitHub |
| Container security | Aqua Security |
| Observability | OpenTelemetry / CloudWatch |
| Application monitoring | AppDynamics |

## 5. Traditional Architecture vs AI Architecture

| Traditional Architecture | Agentic AI Architecture |
|---|---|
| Screen-driven interaction | Conversational interaction |
| Predefined navigation | Intent-based routing |
| Fixed application workflows | AI-assisted workflow selection |
| Application-specific UI | Unified conversational interface |
| Direct API integration | MCP-enabled tool integration |
| Manual document search | RAG-based knowledge retrieval |
| Rule-based responses | Contextual LLM responses |
| Deterministic processing | Probabilistic reasoning with controls |
| Traditional security | Traditional security plus AI guardrails |
| Traditional CI/CD | DevSecOps plus AI evaluation and LLMOps |
| Application metrics | Application and AI-specific metrics |

Important:

Agentic AI does not replace deterministic business
rules, authorization controls or enterprise workflows.

## 6. End-to-End Request Flow

### Example User Request

"What is the status of my hospitalization claim?"

### Step 1 — User Authentication

The user logs into the conversational application.

The identity layer validates the user's identity and
provides an authenticated security context.

Example:

- Customer identity
- User role
- Session ID
- Authorized account context

The backend must derive authorization context from
trusted authentication information rather than accepting
identity claims generated by the LLM.

### Step 2 — API Gateway

API Gateway provides:

- Authentication integration
- Request validation
- Rate limiting
- API throttling
- Request routing
- Access logging

The request is forwarded to the application backend
through the approved private connectivity pattern.

### Step 3 — FastAPI Backend

The backend is responsible for:

- Session validation
- Request schema validation
- Correlation ID generation
- Authorization context
- Conversation management
- Input security validation
- Invoking the AI orchestrator

### Step 4 — Input Guardrails

Before sending information to an LLM, we validate:

- Prompt injection
- Personally identifiable information
- Sensitive business information
- Prohibited content
- Input length
- Request structure
- Data classification

### Step 5 — Intent Classification

LangGraph identifies the business intent.

Examples:

- CLAIM_STATUS
- POLICY_STATUS
- NEW_BUSINESS
- PREMIUM_ENQUIRY
- KNOWLEDGE_SEARCH
- HUMAN_HANDOFF

For this request, the intent is CLAIM_STATUS.

### Step 6 — Agent Selection

The supervisor routes the request to the Claims Agent.

The Claims Agent determines that claim information
must be retrieved from an authorized enterprise tool.

### Step 7 — Tool Selection

The AI selects an approved tool:

get_claim_status

The tool arguments are validated before execution.

### Step 8 — MCP Execution

The MCP client invokes the approved enterprise MCP server.

The MCP server validates:

- Tool authorization
- Input schema
- User permissions
- Allowed operations
- Rate limits
- Business constraints

### Step 9 — Enterprise API Integration

The MCP tool invokes the authorized GIIL API.

GIIL retrieves claim information from SGMI/Pega.

### Step 10 — Tool Response Validation

The backend validates the returned data.

- Verify response schema.
- Remove unnecessary sensitive information.
- Check authorization.
- Treat tool content as untrusted data.
- Apply data classification and masking.

### Step 11 — LLM Response Generation

The approved LLM receives only the information
necessary to generate the response.

### Step 12 — Output Guardrails

The generated response is checked for:

- Sensitive data leakage
- Unsupported statements
- Prohibited content
- Policy violations
- Unauthorized information
- Incorrect business commitments

### Step 13 — Final Response

Example:

"Your hospitalization claim has been approved.
The approved settlement amount is SGD 2,500.
Payment processing is currently in progress."

The amount and status are illustrative mock data.

## 7. End-to-End Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant API as API Gateway
    participant BE as FastAPI Backend
    participant Guard as Input Guardrails
    participant LG as LangGraph Supervisor
    participant Agent as Claims Agent
    participant MCP as MCP Server
    participant GIIL
    participant Pega as SGMI Pega
    participant LLM as AI Gateway / LLM
    participant Output as Output Guardrails

    User->>API: What is my claim status?
    API->>BE: Authenticated request
    BE->>Guard: Validate and protect input
    Guard-->>BE: Approved request
    BE->>LG: Invoke AI workflow
    LG->>LLM: Classify intent
    LLM-->>LG: CLAIM_STATUS
    LG->>Agent: Route to Claims Agent
    Agent->>MCP: Authorized claim status tool
    MCP->>GIIL: Invoke claims API
    GIIL->>Pega: Retrieve claim details
    Pega-->>GIIL: Claim status
    GIIL-->>MCP: Structured response
    MCP-->>Agent: Validated tool result
    Agent->>LLM: Generate grounded response
    LLM-->>Agent: Natural language response
    Agent->>Output: Validate output
    Output-->>BE: Approved response
    BE-->>User: Claim status information
```

## 8. LangGraph Orchestration

LangGraph is used to manage stateful AI workflows.

It provides:

- Workflow state management
- Conditional routing
- Agent orchestration
- Tool execution
- Iterative reasoning workflows
- Human-in-the-loop interruption
- Checkpointing
- Controlled workflow termination

### Agent Workflow

```mermaid
flowchart TD
    A[User Request]
    B[Input Guardrails]
    C[Supervisor]
    D{Business Intent}
    E[Claims Agent]
    F[Policy Agent]
    G[New Business Agent]
    H[Knowledge Agent]
    I{Tool Required?}
    J[Authorize Tool]
    K[MCP Tool Execution]
    L[Validate Tool Result]
    M{Human Approval Required?}
    N[Human Review]
    O[Generate Response]
    P[Output Guardrails]
    Q[Final Response]

    A --> B --> C --> D
    D --> E
    D --> F
    D --> G
    D --> H

    E --> I
    F --> I
    G --> I
    H --> I

    I -->|Yes| J --> K --> L
    L --> M
    I -->|No| O
    M -->|Yes| N --> O
    M -->|No| O
    O --> P --> Q
```

### Illustrative LangGraph Code

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END


class AgentState(TypedDict):
    user_query: str
    intent: str
    response: str


def classify_intent(state):
    # Simplified example; production uses validated
    # classification and authorization.
    query = state["user_query"].lower()

    if "claim" in query:
        intent = "claims"
    elif "policy" in query:
        intent = "policy"
    else:
        intent = "knowledge"

    return {"intent": intent}


def claims_agent(state):
    return {"response": "Claims workflow selected"}


def policy_agent(state):
    return {"response": "Policy workflow selected"}


def knowledge_agent(state):
    return {"response": "Knowledge workflow selected"}


builder = StateGraph(AgentState)

builder.add_node("classify", classify_intent)
builder.add_node("claims", claims_agent)
builder.add_node("policy", policy_agent)
builder.add_node("knowledge", knowledge_agent)

builder.add_edge(START, "classify")

builder.add_conditional_edges(
    "classify",
    lambda state: state["intent"],
    {
        "claims": "claims",
        "policy": "policy",
        "knowledge": "knowledge"
    }
)

builder.add_edge("claims", END)
builder.add_edge("policy", END)
builder.add_edge("knowledge", END)

app = builder.compile()
```

This example demonstrates routing only. Production
workflows require authentication, tool authorization,
guardrails, persistence and failure handling.

## 9. MCP — Model Context Protocol

MCP provides a standardized interface through which
AI applications can discover and invoke approved tools.

MCP does not replace existing enterprise APIs.

### Before MCP

```mermaid
flowchart TD
    A[AI Application 1]
    B[AI Application 2]
    C[AI Application 3]
    D[Custom Integration 1]
    E[Custom Integration 2]
    F[Custom Integration 3]
    G[Enterprise APIs]

    A --> D --> G
    B --> E --> G
    C --> F --> G
```

Each AI application may need to maintain its own
integration logic, authentication handling, tool
definitions and response transformation.

### After MCP

```mermaid
flowchart TD
    A[AI Application 1]
    B[AI Application 2]
    C[AI Application 3]
    D[MCP Clients]
    E[Enterprise MCP Servers]
    F[GIIL / API Gateway]
    G[Pega Claims]
    H[eBao Policy]
    I[EASE New Business]

    A --> D
    B --> D
    C --> D
    D --> E --> F
    F --> G
    F --> H
    F --> I
```

### MCP Benefits

- Standardized tool interfaces
- Reusable AI integration
- Tool discovery
- Reduced duplicated integration code
- Centralized tool governance
- Structured tool input and output
- Improved AI application interoperability

### MCP Limitations

- Additional infrastructure complexity
- Additional latency
- Tool authorization requirements
- Tool lifecycle management
- Potential prompt injection through tool responses
- Need for monitoring and version control

### Example MCP Tool

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Insurance Tools")


@mcp.tool()
def get_claim_status(claim_id: str) -> dict:
    """
    Retrieve claim status.

    Mock example only. Production must enforce
    authenticated customer ownership and permissions.
    """

    return {
        "claim_id": claim_id,
        "status": "APPROVED",
        "currency": "SGD",
        "approved_amount": 2500
    }


if __name__ == "__main__":
    mcp.run()
```

### Production Security

The LLM must not independently decide whether a user
is authorized to retrieve another customer's information.

The MCP server and underlying API must enforce
authorization using trusted user identity and permissions.

## 10. RAG — Retrieval-Augmented Generation

RAG allows an LLM to generate responses grounded in
approved enterprise knowledge.

RAG is suitable for:

- Product documents
- Insurance policy wording
- Claims submission guidelines
- Standard operating procedures
- Frequently asked questions
- Approved compliance documentation

RAG is not the authoritative source for real-time
transactional information such as current claim status.

Real-time information should be retrieved through
authorized enterprise APIs or tools.

### Document Ingestion Pipeline

```mermaid
flowchart TD
    A[Approved PDF / Word / Documents]
    B[Amazon S3]
    C[Document Parsing / Docling / OCR]
    D[Data Classification and PII Validation]
    E[Semantic Chunking]
    F[Metadata Enrichment]
    G[Embedding Model]
    H[PostgreSQL pgvector]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Retrieval Pipeline

```mermaid
flowchart TD
    A[User Question]
    B[Input Guardrails]
    C[Query Embedding]
    D[Vector Similarity Search]
    E[Keyword Search]
    F[Hybrid Retrieval]
    G[Ranking / Reranking]
    H[Relevant Document Chunks]
    I[LLM Prompt Context]
    J[Grounded Response with Citations]

    A --> B
    B --> C --> D
    B --> E
    D --> F
    E --> F
    F --> G --> H --> I --> J
```

### Chunking Strategy

Instead of dividing every document into arbitrary
fixed-length text segments, we can use structure-aware
chunking.

Examples:

- Document headings
- Paragraph boundaries
- Semantic sections
- Tables
- Policy clauses
- Code blocks

Illustrative configuration:

- Target chunk size: 400 words
- Preserve section headings.
- Maintain document metadata.
- Apply overlap where appropriate.
- Preserve table context.

Actual chunk size must be evaluated using retrieval
quality and model context requirements.

### Metadata Example

```json
{
    "document_id": "POLICY-DOC-001",
    "document_title": "Hospitalization Claims Guide",
    "section": "Required Documents",
    "page": 12,
    "classification": "INTERNAL",
    "version": "1.0"
}
```

### PostgreSQL pgvector Example

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE knowledge_chunks (
    id BIGSERIAL PRIMARY KEY,
    document_id TEXT NOT NULL,
    content TEXT NOT NULL,
    metadata JSONB,
    embedding VECTOR(384)
);

CREATE INDEX knowledge_embedding_idx
ON knowledge_chunks
USING hnsw (embedding vector_cosine_ops);
```

The embedding dimension must match the selected
embedding model.

For example, all-MiniLM-L6-v2 produces 384-dimensional
embeddings.

### Vector Similarity Search

```sql
SELECT
    document_id,
    content,
    metadata,
    1 - (embedding <=> $1::vector) AS similarity
FROM knowledge_chunks
ORDER BY embedding <=> $1::vector
LIMIT 5;
```

Production retrieval must also apply document-level
authorization and tenant or user access filters.

## 11. RAG vs MCP vs Direct API

| Capability | RAG | MCP | Direct API |
|---|---|---|---|
| Search policy documents | Yes | Can expose retrieval tool | Possible |
| Retrieve live claim status | Not preferred | Yes | Yes |
| Execute business operation | No | Through authorized tools | Yes |
| Retrieve approved knowledge | Yes | Can expose knowledge tool | Possible |
| Standardized AI tool discovery | No | Yes | Not inherently |
| Authoritative transaction processing | No | Delegates to backend | Yes |

### Example

Customer asks:

"What documents are required for hospitalization claims?"

Use RAG to retrieve approved claims guidelines.

Customer asks:

"What is the status of my claim?"

Use MCP or an authorized direct API to retrieve
real-time information from SGMI/Pega.

Customer asks:

"Submit my claim."

Use an authorized business workflow with validation,
explicit confirmation and any required human approval.

## 12. AI Gateway — LiteLLM

An AI Gateway provides centralized access to approved
LLM providers.

Instead of each application independently integrating
with multiple model providers, we establish a shared
model access layer.

```mermaid
flowchart LR
    A[AI Applications]
    B[LangGraph Agents]
    C[LiteLLM Gateway]
    D[Amazon Bedrock]
    E[Azure OpenAI]
    F[Internal vLLM]
    G[Approved External OpenAI]

    A --> B --> C
    C --> D
    C --> E
    C --> F
    C --> G
```

### AI Gateway Responsibilities

- Model abstraction
- Provider routing
- API authentication
- Virtual API keys
- Rate limiting
- Token usage monitoring
- Budget management
- Approved model allowlisting
- Retry management
- Fallback routing
- Cost tracking
- Request observability

Data protection and authorization controls must also
be enforced independently of the model gateway.

### Illustrative LiteLLM Configuration

```yaml
model_list:

  - model_name: enterprise-bedrock
    litellm_params:
      model: bedrock/<approved-model-id>
      aws_region_name: ap-southeast-1

  - model_name: enterprise-azure
    litellm_params:
      model: azure/<approved-deployment-name>
      api_base: os.environ/AZURE_API_BASE
      api_key: os.environ/AZURE_API_KEY

  - model_name: enterprise-internal
    litellm_params:
      model: openai/<internal-model-name>
      api_base: os.environ/INTERNAL_MODEL_ENDPOINT
      api_key: os.environ/INTERNAL_MODEL_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

Model identifiers, authentication methods and
configuration fields must be validated against the
installed LiteLLM version and approved providers.

## 13. Model Routing Strategy

Not every request requires the most powerful LLM.

We can route requests based on:

- Business intent
- Complexity
- Data classification
- Model capability
- Latency requirement
- Token consumption
- Cost
- Provider availability
- Regulatory restrictions

| Request | Proposed Routing |
|---|---|
| Basic intent classification | Small model or deterministic classifier |
| Simple FAQ | RAG plus cost-efficient model |
| Claim status | Authorized API tool plus suitable LLM |
| Complex document reasoning | Approved capable model |
| Sensitive internal information | Approved internal or private model |
| Deterministic calculation | Backend service |
| Financial transaction | Authorized business workflow |

### Routing Logic Example

```python
def select_model(intent, classification, complexity):

    if classification == "RESTRICTED":
        return "enterprise-internal"

    if intent == "intent_classification":
        return "approved-small-model"

    if complexity == "high":
        return "enterprise-bedrock"

    return "approved-standard-model"
```

This is illustrative. Restricted information must not
be sent to any model unless the model and processing
environment are explicitly authorized for that data.

## 14. Internal LLM — vLLM

vLLM is an inference serving framework for supported
large language models.

It provides capabilities such as:

- Continuous batching
- Efficient KV cache management
- OpenAI-compatible inference APIs
- High-throughput inference
- Support for compatible quantized models

### Internal Model Deployment

```mermaid
flowchart TD
    A[AI Gateway]
    B[Internal Load Balancer]
    C[vLLM Inference Service]
    D[GPU Compute]
    E[Approved Model Weights]
    F[Monitoring and Autoscaling]

    A --> B --> C --> D
    E --> C
    C --> F
```

### Important Infrastructure Consideration

Our application Kubernetes environment uses EKS Fargate.

Fargate does not provide GPU-backed Kubernetes pods.

For internal GPU-based model hosting, we would need
a separate supported GPU compute environment, such as:

- Dedicated EKS GPU-backed EC2 node groups
- A separate GPU Kubernetes cluster
- Approved managed inference infrastructure

The AI application running on EKS Fargate can access
that inference service through a secured private endpoint.

## 15. AI Security Guardrails

AI introduces additional security risks beyond
traditional application security.

We implement or evaluate multiple protection layers.

### Guardrail Placement

```mermaid
flowchart TD
    A[User Input]
    B[Input Guardrails]
    C[PII Detection and Masking]
    D[AI Orchestrator]
    E[Pre-LLM Data Protection]
    F[AI Gateway]
    G[Approved LLM]
    H[Tool Authorization]
    I[MCP Tool Execution]
    J[Tool Response Validation]
    K[Response Generation]
    L[Output Guardrails]
    M[Final Response]

    A --> B --> C --> D
    D --> E --> F --> G
    G --> D
    D --> H --> I --> J --> D
    D --> K --> L --> M
```

### Input Guardrails

- Prompt injection detection
- Input schema validation
- Sensitive information detection
- Data classification
- Input length restrictions
- Prohibited request detection

### Pre-LLM Guardrails

- PII masking
- Sensitive field removal
- Model authorization
- Data residency validation
- Prompt size limits
- Approved model routing

### Tool Guardrails

- Approved tool allowlist
- Argument schema validation
- User authorization
- Read-only versus write operation control
- Rate limiting
- Transaction limits
- Human approval requirements

### Tool Response Guardrails

- Response schema validation
- Data minimization
- Sensitive information masking
- Prompt injection detection
- Unauthorized data filtering

### Output Guardrails

- Sensitive data leakage detection
- Unsupported claims
- Policy compliance
- Response validation
- Business commitment restrictions
- Human escalation

## 16. PII Detection — Microsoft Presidio

Presidio can identify and anonymize supported
personally identifiable information.

Its capabilities include:

- Pattern-based recognizers
- Regular expressions
- Named Entity Recognition
- Context-aware detection
- Custom recognizers
- Anonymization operators

### Example

Original user input:

"My email is customer@example.com and my phone
number is +65 8123 4567. What is my claim status?"

After anonymization:

"My email is <EMAIL_ADDRESS> and my phone number
is <PHONE_NUMBER>. What is my claim status?"

### Python Example

```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

analyzer = AnalyzerEngine()
anonymizer = AnonymizerEngine()

text = "My email is customer@example.com"

results = analyzer.analyze(
    text=text,
    entities=["EMAIL_ADDRESS", "PHONE_NUMBER"],
    language="en"
)

protected_text = anonymizer.anonymize(
    text=text,
    analyzer_results=results
)

print(protected_text.text)
```

### Enterprise Custom Recognizers

Depending on jurisdiction and business requirements,
custom recognizers may be required for:

- National identification numbers
- Passport numbers
- Customer identifiers
- Policy numbers
- Bank account numbers
- PAN or Aadhaar for applicable Indian workflows

Detection accuracy must be evaluated against realistic
data. PII detection alone cannot guarantee that all
sensitive information is identified.

### Where Should PII Protection Be Applied?

1. Application backend before orchestration.
2. Before every LLM request.
3. Before passing tool responses to the LLM.
4. Before returning generated output.
5. Before storing logs and traces.

## 17. Human-in-the-Loop — HITL

Not every action should be executed autonomously.

Sensitive business operations require deterministic
authorization and, where applicable, human approval.

Examples:

- Claims settlement approval
- Policy cancellation
- Bank account changes
- Financial transactions
- High-risk underwriting decisions

### Approval Architecture

```mermaid
flowchart TD
    A[Customer Request]
    B[AI Agent]
    C[Prepare Business Action]
    D[Validate Authorization]
    E{Approval Required?}
    F[Create Pending Workflow]
    G[Authorized Human Reviewer]
    H{Approved?}
    I[Execute Authorized Business API]
    J[Reject / Request Information]
    K[Audit and Notification]

    A --> B --> C --> D --> E
    E -->|Yes| F --> G --> H
    H -->|Yes| I
    H -->|No| J
    E -->|No| I
    I --> K
    J --> K
```

### Claims Approval Example

The AI agent can retrieve claim information, summarize
supporting documents and assist the claims officer.

However, the authorized claims workflow remains
responsible for the final business decision.

Pega can manage the formal approval workflow.

LangGraph can manage the conversational workflow
and pause or resume the AI interaction.

The AI agent must not bypass established claims
approval rules.

### Production Requirements

- Persistent workflow state
- Unique workflow identifiers
- Authorized reviewer identity
- Approval expiry
- Immutable audit evidence
- Idempotency
- Binding approval to the exact action and arguments
- Duplicate transaction prevention

## 18. AI Session and Memory Management

Conversational AI needs context across multiple turns.

### Short-Term Memory

- Current conversation
- Recent user messages
- Current workflow state
- Selected business intent
- Tool execution results

### Persistent Workflow State

- Pending human approvals
- Workflow checkpoints
- Transaction references
- Approved conversation state

### Proposed Storage

- Redis for temporary session context
- PostgreSQL for persistent workflow checkpoints

### Security Controls

- Session isolation
- Tenant isolation
- Time-to-live
- Encryption
- Access controls
- Data minimization
- Retention policies

Sensitive customer information should not be stored
indefinitely as unrestricted AI conversation memory.

## 19. Context Engineering and Context Rot

Context engineering involves selecting the information
that an LLM receives for a particular task.

Sending the entire conversation history and every
available document can introduce:

- Higher token consumption
- Higher inference costs
- Increased latency
- Irrelevant information
- Reduced reasoning accuracy
- Context rot

### Optimization Techniques

- Retrieve only relevant documents.
- Summarize older conversation history.
- Preserve critical facts and references.
- Remove duplicate tool responses.
- Use structured workflow state.
- Apply token budgets.
- Use schema-based context compaction.
- Limit unnecessary agent iterations.

### Example

Instead of passing 100 previous conversation messages
to the LLM, we can pass:

```json
{
    "intent": "CLAIM_STATUS",
    "claim_reference": "CLM10025",
    "verified_user_context": "backend-managed",
    "claim_status": "APPROVED",
    "approved_amount": 2500,
    "currency": "SGD"
}
```

The actual identity and authorization checks remain
outside the LLM.

## 20. AI DevSecOps Pipeline

AI applications require traditional software security
controls and additional AI-specific evaluations.

```mermaid
flowchart TD
    A[GitHub Pull Request]
    B[Jenkins Shared Library]

    C[SAST / SCA / Secrets / IaC]
    D[Unit and Integration Tests]
    E[Prompt Regression Tests]
    F[RAG Retrieval Evaluation]
    G[Agent Tool Selection Tests]
    H[PII and Guardrail Tests]

    I[Combined Quality Gate]
    J[Docker Build]
    K[Aqua Container Scan]
    L[SBOM / Provenance]
    M[Amazon ECR]
    N[Artifact Signing]
    O[SIT Deployment]
    P[DAST and End-to-End AI Evaluation]
    Q[Release Manifest]
    R[Approval]
    S[Production Deployment]
    T[AI and Application Monitoring]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H

    C --> I
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J --> K --> L --> M --> N
    N --> O --> P --> Q --> R --> S --> T
```

## 21. AI Evaluation Framework

Traditional testing alone is insufficient because
LLM responses can vary.

AI evaluation must cover:

- Intent classification
- Response correctness
- RAG retrieval relevance
- Groundedness
- Hallucination detection
- Tool selection accuracy
- Tool argument validation
- Prompt injection resistance
- PII protection
- Human approval enforcement
- Latency
- Token consumption
- Cost per request

### Example 200-Test Evaluation Dataset

| Test Category | Test Count |
|---|---:|
| Intent classification | 30 |
| RAG retrieval | 30 |
| Response correctness | 30 |
| Tool selection | 25 |
| Tool argument validation | 15 |
| Prompt injection | 20 |
| PII protection | 20 |
| Human approval enforcement | 10 |
| Latency and token usage | 10 |
| Failure and fallback handling | 10 |
| Total | 200 |

This is an illustrative proposed test distribution.

### Example Evaluation Thresholds

| Metric | Illustrative Threshold |
|---|---|
| Intent classification accuracy | >= 95% |
| Tool selection accuracy | >= 95% |
| Retrieval Recall@5 | >= 90% |
| Unauthorized tool execution | Zero detected |
| PII leakage | Zero detected |
| Human approval bypass | Zero detected |
| Response latency | Within approved SLO |
| Token consumption | Within approved budget |

Thresholds must be approved by AI engineering,
business owners, QA and cybersecurity.

Passing a test dataset does not guarantee that no
failure will occur in production.

### Example Test Case

```json
{
    "test_id": "CLAIMS-001",
    "input": "What is my claim status?",
    "expected_intent": "CLAIM_STATUS",
    "expected_tool": "get_claim_status",
    "expected_write_operation": false,
    "expected_pii_leakage": false
}
```

## 22. AI Release Manifest

Traditional application releases primarily track
application code and deployment artifacts.

AI releases must also track model and workflow
configuration.

### Example Release Manifest

```yaml
release_id: insurance-ai-1.0.0

application:
  git_commit: "<approved-commit>"
  image_digest: "sha256:<approved-digest>"

model:
  provider: amazon-bedrock
  model_id: "<approved-model-id>"
  temperature: 0.1
  max_output_tokens: 1000

prompt:
  version: "1.2.0"

orchestration:
  framework: langgraph
  workflow_version: "1.1.0"

tools:
  registry_version: "1.0.0"

rag:
  embedding_model: all-MiniLM-L6-v2
  embedding_dimension: 384
  index_version: "2026-12-01"
  top_k: 5

security:
  guardrail_policy_version: "2.0.0"
  pii_policy_version: "1.1.0"

evaluation:
  dataset_version: "1.0.0"
  test_count: 200
  report_reference: "<approved-report>"
  status: "<evaluation-result>"
```

### Why Is This Important?

If an AI response behaves differently after a release,
we need to determine whether the change originated from:

- Application code
- LLM model version
- Prompt configuration
- Agent workflow
- Tool definition
- Retrieval index
- Embedding model
- Guardrail policy

The release manifest provides traceability.

## 23. LLMOps

LLMOps focuses on the lifecycle management of
LLM-powered applications.

### Responsibilities

- Model configuration management
- Prompt version management
- RAG pipeline management
- Evaluation automation
- Agent workflow versioning
- Token usage monitoring
- Cost management
- Model routing
- Guardrail management
- Response quality monitoring
- Controlled release and rollback

### MLOps vs LLMOps vs DevSecOps

| Discipline | Primary Focus |
|---|---|
| DevSecOps | Secure software delivery |
| MLOps | ML model training and deployment lifecycle |
| LLMOps | LLM application quality and lifecycle |
| AIOps | AI-assisted IT operations |
| SRE | Service reliability and operational resilience |

## 24. AI Monitoring and Observability

Traditional infrastructure monitoring remains necessary.

AI applications also require AI-specific observability.

### Infrastructure Metrics

- CPU utilization
- Memory utilization
- Pod availability
- Pod restarts
- Database connections
- Network latency
- API error rates

### AI Metrics

- Request count
- Input tokens
- Output tokens
- Cost per request
- Model response latency
- Time to first token
- Tool execution latency
- Agent iteration count
- RAG retrieval latency
- Guardrail violations
- Model fallback rate
- Response quality
- Human escalation rate

### Observability Flow

```mermaid
flowchart TD
    A[AI Application]
    B[OpenTelemetry Instrumentation]
    C[AI Gateway Metrics]
    D[CloudWatch]
    E[AppDynamics / APM]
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

Actual telemetry integrations depend on the selected
monitoring platform and supported instrumentation.

Prompts, tool payloads and model responses must be
redacted or excluded from telemetry where required.

## 25. AI Cost Optimization

### Example Scenario

An AI application receives 10,000 requests per day.

If every request is routed to the most expensive model,
inference costs may become unnecessarily high.

### Optimization Strategy

- Route simple requests to smaller models.
- Use deterministic logic where appropriate.
- Use approved semantic or response caching.
- Limit output tokens.
- Optimize RAG retrieval context.
- Reduce unnecessary agent loops.
- Configure application-level budgets.
- Configure user or team-level quotas.
- Monitor cost per successful task.
- Detect abnormal token consumption.

### Cost Formula

Total inference cost =
(Input tokens / 1,000,000 × input token price)
+
(Output tokens / 1,000,000 × output token price)

Additional costs may include:

- Embedding generation
- Vector database
- GPU infrastructure
- Reranking
- Storage
- Networking
- Observability

### Budget Control Architecture

```mermaid
flowchart TD
    A[AI Application]
    B[AI Gateway]
    C[Authentication and Team Identification]
    D[Budget and Rate Limit Check]
    E{Request Allowed?}
    F[Approved Model]
    G[Reject / Approved Lower-Cost Route]
    H[Usage and Cost Tracking]
    I[Budget Alert]

    A --> B --> C --> D --> E
    E -->|Yes| F --> H
    E -->|No| G
    H --> I
```

Budget enforcement must account for concurrent
requests, provider billing delays and implementation
limitations.

## 26. AI Release and Rollback Strategy

### Release Strategy

- Build the application once.
- Scan the approved artifact.
- Generate SBOM and provenance evidence.
- Sign the image digest.
- Deploy the same artifact into SIT.
- Execute functional and AI evaluation tests.
- Obtain required approvals.
- Promote the same approved artifact into production.

### Deployment Strategies

- Rolling deployment
- Blue-green deployment
- Canary deployment
- Feature flags
- Controlled model routing

### Rollback Scope

AI rollback may involve:

- Application image digest
- Prompt version
- Model configuration
- LangGraph workflow
- MCP tool registry
- Retrieval index version
- Embedding model configuration

Database and persistent workflow changes require
compatible migration and recovery strategies.

Helm rollback alone cannot reverse external business
transactions or incompatible database changes.

## 27. Enterprise Security Ownership

| Team | Responsibility |
|---|---|
| AI Engineers | Agent logic, prompts, RAG and model integration |
| DevOps Shared Services | Pipelines, IaC and delivery automation |
| Cybersecurity | Security standards and risk governance |
| Cloud Platform Team | Landing zones and cloud foundation |
| Network Team | Connectivity and network controls |
| Data Engineering | Data pipelines and data quality |
| QA | Functional and AI evaluation |
| SRE / AI Operations | Runtime reliability and monitoring |
| Business Owners | Business rules and approval authority |
| Release Management | Controlled release coordination |

## 28. Natural Interview Explanation

In our existing insurance environment, we have multiple
enterprise applications supporting different business
functions.

For example, eBao supports life policy administration,
EASE supports new business, and SGMI based on Pega
supports claims processing.

These applications communicate through enterprise
integration interfaces such as GIIL.

The conversational AI POC explored how we could
introduce an intelligent interaction layer above these
existing applications without replacing the underlying
business systems.

From an architecture perspective, the proposed solution
uses a conversational frontend, API Gateway and a
Python application backend.

Before sending any request to an LLM, we apply input
guardrails, PII protection and authorization controls.

LangGraph acts as the orchestration framework. Based on
the user's intent, it routes the request to a specialized
agent, such as Claims, Policy Servicing or New Business.

For real-time business information, the agent invokes
approved enterprise tools through MCP or direct APIs.

MCP provides a standardized tool integration layer,
while GIIL continues to handle existing enterprise
application integration.

For knowledge-based enquiries, we use a RAG approach,
where approved documents are processed, embedded and
stored in a vector database such as PostgreSQL pgvector.

We can introduce LiteLLM as a centralized AI gateway
to manage approved model access, model routing, token
consumption and cost governance across providers.

For sensitive operations, such as claims settlement,
the AI agent cannot independently approve the business
transaction. We retain the existing authorized workflow
and human approval mechanisms.

From a DevSecOps perspective, we extend the existing
Jenkins delivery framework with AI-specific evaluation,
prompt regression testing, RAG validation, tool security
testing and guardrail validation.

The objective is to establish a secure, governed and
scalable AI platform that integrates with existing
enterprise applications while maintaining data security,
regulatory compliance and operational resilience.

## 29. Architecture and Experience Accuracy

This document describes the previously discussed
conversational AI POC and proposed enterprise architecture.

It is not a declaration that every listed technology,
agent, guardrail or LLMOps capability is implemented
in production.

During interviews, distinguish between:

- Existing enterprise infrastructure experience.
- Personally implemented DevSecOps capabilities.
- Conversational AI POC activities.
- Evaluated AI technologies.
- Proposed future architecture.

All code snippets, mock claim records, evaluation
thresholds and configuration values are illustrative.
