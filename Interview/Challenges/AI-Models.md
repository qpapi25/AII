
# Agentic AI — Model Selection and Routing

## 1. Interview Answer — Natural Conversation

In our agentic AI architecture, we evaluated a multi-model approach rather than depending on a single LLM for every activity.

For example, when a customer asks a simple question or requests a claim status, we don't necessarily need a powerful reasoning model.

We can use lightweight models such as Claude Haiku for intent classification and simple enquiries.

For complex reasoning, multi-step workflows and tool calling, we can use Claude Sonnet through Amazon Bedrock or an approved OpenAI model.

For sensitive workloads that require internal hosting, we can evaluate open-weight models such as Llama or Qwen using vLLM.

We can manage these models centrally through LiteLLM, where we configure model routing, token limits, budgets, rate limits and approved fallback models.

This helps us balance response accuracy, performance, data privacy and inference cost.

---

## 2. Recommended Model Families

| Model Family | Use Case | Relative Cost |
|---|---|---|
| Claude Haiku | Intent classification, simple enquiries | Low |
| Claude Sonnet | Agent orchestration, tool calling | Medium |
| Claude Opus | Complex reasoning and analysis | High |
| OpenAI GPT | Reasoning, tool calling, structured output | Model-dependent |
| Gemini Flash | Document processing and summarization | Low |
| Amazon Nova | AWS-native AI workloads | Model-dependent |
| Llama | Internally hosted AI workloads | Infrastructure-dependent |
| Qwen | Self-hosted reasoning and tool calling | Infrastructure-dependent |

Exact model versions must be selected from approved
provider catalogs and validated through enterprise testing.

---

## 3. Which Model Do We Use for Each Agent?

| Agent Activity | Recommended Model or Approach |
|---|---|
| Intent classification | Claude Haiku |
| Supervisor agent | Claude Sonnet |
| Claims status | Lightweight model with MCP/API |
| Policy coverage analysis | Claude Sonnet with RAG |
| Complex reasoning | Claude Opus or approved GPT model |
| Document summarization | Gemini Flash or Claude Haiku |
| Sensitive internal processing | Llama or Qwen |
| Embedding generation | Amazon Titan Embeddings or approved embedding model |
| Model serving | Amazon Bedrock, Azure OpenAI or vLLM |
| Centralized model routing | LiteLLM |

---

## 4. Multi-Model Architecture

```mermaid
flowchart TD

    A[Customer Request]
    B[PII Masking and Input Guardrails]
    C[LangGraph Supervisor]
    D[LiteLLM Gateway]
    E{Model Routing Policy}

    F[Claude Haiku - Simple Tasks]
    G[Claude Sonnet - Tool Calling]
    H[Approved GPT or Opus - Complex Reasoning]
    I[Llama or Qwen - Internal Workloads]

    J[Output Guardrails]
    K[Customer Response]

    A --> B --> C --> D --> E

    E --> F & G & H & I

    F & G & H & I --> J --> K

    classDef security fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef gateway fill:#ede9fe,stroke:#9333ea,color:#581c87
    classDef model fill:#dcfce7,stroke:#16a34a,color:#14532d

    class B,J security
    class C,D,E gateway
    class F,G,H,I model
```

---

## 5. How Do We Configure LiteLLM?

File: config.yaml

```yaml
model_list:

  - model_name: small-model
    litellm_params:
      model: os.environ/BEDROCK_SMALL_MODEL_ID
      aws_region_name: ap-southeast-1

  - model_name: reasoning-model
    litellm_params:
      model: os.environ/BEDROCK_REASONING_MODEL_ID
      aws_region_name: ap-southeast-1

  - model_name: internal-model
    litellm_params:
      model: openai/internal-llm
      api_base: http://vllm-service:8000/v1
      api_key: os.environ/INTERNAL_LLM_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

The application consumes logical model aliases rather
than directly referencing individual model versions.

The Bedrock environment variables must contain valid
LiteLLM provider-prefixed model identifiers.

This allows the platform team to change approved models
centrally without modifying every application.

---

## 6. Code-Level Model Routing

File: model_router.py

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["LITELLM_GATEWAY_URL"],
    api_key=os.environ["LITELLM_API_KEY"]
)

def select_model(task_type, data_classification):

    if data_classification == "restricted":
        return "internal-model"

    if task_type in [
        "intent_classification",
        "simple_enquiry"
    ]:
        return "small-model"

    return "reasoning-model"


def invoke_model(prompt, task_type, classification):

    model = select_model(
        task_type,
        classification
    )

    response = client.chat.completions.create(
        model=model,
        messages=[
            {
                "role": "user",
                "content": prompt
            }
        ],
        max_tokens=1000,
        temperature=0.1
    )

    return response.choices[0].message.content
```

Data classification must come from trusted application
security logic, not an untrusted user parameter.

The gateway must independently enforce model access
and data-handling policies.

---

## 7. Real-Time Insurance Use Case

Suppose a customer asks:

"What is the status of my insurance claim?"

We can use a lightweight model to identify the intent.

LangGraph routes the request to the claims agent.

The claims agent invokes an authorized MCP tool to
retrieve the actual claim status from the backend API.

The lightweight model can then format the response.

We do not need an expensive reasoning model for this
simple transaction.

However, if the customer asks a complex question about
policy exclusions and coverage conditions, we can use
RAG with a more capable reasoning model.

This is how we optimize inference cost without
compromising response quality.

---

## 8. How Do We Select the Best Model?

We evaluate models against enterprise-specific criteria:

| Evaluation Criteria | Purpose |
|---|---|
| Intent accuracy | Correct request classification |
| Tool-calling accuracy | Correct tool and parameter selection |
| Reasoning capability | Complex business scenarios |
| Structured output | Valid JSON and schema compliance |
| Groundedness | Answers supported by retrieved documents |
| Latency | Response time and time to first token |
| Token consumption | Inference efficiency |
| Cost per request | Financial optimization |
| PII protection | Sensitive information handling |
| Prompt injection resistance | Security validation |
| Data residency | Regulatory compliance |

We do not select a model purely based on public
benchmarks or model popularity.

We evaluate it against our actual business use cases.

---

## 9. How Do We Control LLM Costs?

We implement centralized cost governance through:

- Task-based model routing.
- Maximum input and output token limits.
- Application-level budgets.
- Rate limits and concurrency limits.
- Conversation context compaction.
- Approved response caching.
- Monitoring token consumption.
- Limiting agent execution iterations.
- Controlled model fallback.

LiteLLM can provide centralized usage tracking and
budget controls when appropriately configured.

---

## 10. What Happens If a Model Is Unavailable?

We configure approved fallback models through the
centralized gateway.

For example:

Primary model:
Claude Sonnet through Amazon Bedrock.

Fallback model:
Another approved reasoning model.

However, fallback must comply with the same data
classification, security and residency requirements.

We also implement bounded retries, exponential backoff,
timeouts and circuit breakers.

Restricted workloads must fail securely if no approved
internal model is available.

---

## 11. Model Governance in Shared Services

As a shared services team, we centrally maintain:

- Approved model catalog.
- Model aliases and provider configurations.
- Gateway access policies.
- Application-specific budgets.
- Model routing rules.
- Evaluation standards.
- Model upgrade and rollback procedures.
- Monitoring and audit requirements.

Application teams consume approved model aliases
through the centralized gateway.

They should not independently connect to unapproved
external LLM providers.

We enforce this through gateway authentication,
restricted provider credentials and network controls.

---

## 12. Interview Follow-Up Questions

### Why do you use multiple models?

Because different tasks have different reasoning
requirements. Using a powerful model for every request
increases cost and latency unnecessarily.

### Which model is best for Agentic AI?

Claude Sonnet and capable GPT models are strong
candidates for reasoning and tool calling.

However, the final selection depends on enterprise
evaluation results.

### Why do you use LiteLLM?

It provides a centralized interface for multiple LLM
providers and supports model routing, usage tracking,
budget controls and fallback configurations.

### Why do you use vLLM?

We can use vLLM to serve approved open-weight models
within our own infrastructure, particularly when
internal hosting or greater deployment control is needed.

### Does every agent need an LLM?

No. Deterministic business rules, API calls, validation
and authorization can execute without an LLM.

We use LLMs where language understanding or reasoning
provides genuine value.

### How do you upgrade an LLM?

We evaluate the new model against our regression
datasets, validate security and tool-calling behavior,
obtain approval and update the centralized model alias
through a controlled release process.

---

## 13. Final Interview Answer — 30 Seconds

We evaluated a multi-model architecture where we use
lightweight models for intent classification and simple
enquiries, and more capable models for complex reasoning
and agent orchestration.

We can use Amazon Bedrock, Azure OpenAI and internally
hosted models through a centralized LiteLLM gateway.

This allows us to manage model selection, inference
cost, security policies and fallback centrally.

Our objective is to use the right model for the right
task rather than using the most powerful model for
every request.

---

## Technical Accuracy Note

This document describes a proposed enterprise
architecture and illustrative implementation.

Model versions, regional availability, pricing and
tool-calling capabilities must be validated before
production adoption.

Describe these capabilities as POC evaluation unless
they have actually been implemented in production.
