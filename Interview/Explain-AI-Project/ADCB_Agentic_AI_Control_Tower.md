# ADCB — Enterprise Agentic AI Control Tower

**Proposed architecture, technical follow-up and implementation guide**

## Part 1 — Email to interviewer

**Subject:** Technical Follow-up – Enterprise Agentic AI Control Tower | Architecture and Implementation Approach

Hi,

Thank you for your time and the valuable technical discussion today. I appreciate the opportunity to understand ADCB's existing Agentic AI ecosystem, particularly the operational challenges associated with managing more than 200 agents across 75 production use cases.

Following our discussion, I wanted to share a structured technical proposal outlining how I would approach the design and implementation of a centralized Agentic AI Control Tower using the existing Azure technology stack.

My proposed approach focuses on centralized agent observability using OpenTelemetry and Arize Phoenix; infrastructure and application monitoring using Dynatrace, Application Insights and Azure Log Analytics; business outcome monitoring; incident correlation and root cause analysis; LLM consumption and cost governance; agent lifecycle management and evaluation; Grafana dashboards and proactive alerting; and security and auditability.

I have also outlined a practical implementation roadmap covering Day 1, Day 5 and Day 10, including how I would allocate the five engineers across parallel workstreams. The proposed solution includes practical troubleshooting scenarios, architecture diagrams, instrumentation examples, business KPI calculations, cost governance and incident management workflows.

My objective would be to leverage the existing technology investments and establish a standardized operational framework that provides visibility into not only infrastructure health but also agent reliability, business accuracy, operational cost and measurable business outcomes.

The initial focus would be to deliver a functional Control Tower MVP without disrupting existing production applications, followed by a phased onboarding of the remaining agents.

I remain very interested in the opportunity and would welcome the chance to discuss this approach in greater technical detail.

Thank you again for your time and consideration.

Best regards,  
Satheesh

---

## Part 2 — Technical proposal

### 1. Scope and assumptions

The interview described 75 production use cases, 200+ agents, five engineers, Azure AKS and Azure Container Apps, Grafana, Dynatrace, Arize Phoenix, Azure Log Analytics and Application Insights. The following is a proposed design, not a claim of access to or implementation in ADCB's environment. Validate existing integrations, licensing, data residency, network connectivity and telemetry coverage before implementation. Code is illustrative and untested against the bank's environment. Prometheus and LiteLLM are optional proposed components, not confirmed existing services.

### 2. Architecture

```mermaid
flowchart TD
    A[AKS agent applications] --> C[Common instrumentation SDK]
    B[Azure Container Apps] --> C
    C --> D[OpenTelemetry collector or approved export path]
    D --> E[Arize Phoenix: AI traces and evaluations]
    D --> F[Dynatrace: infrastructure and dependencies]
    D --> G[Azure Monitor: application telemetry and logs]
    C --> H[Business metrics backend]
    I[LLM gateway or provider usage records] --> J[Cost attribution pipeline]
    H --> K[Grafana control tower]
    F --> K
    G --> K
    J --> K
    E --> L[Evaluation metrics export]
    L --> K
    K --> M[Alerting and incident management]
    M --> N[Owner and approved remediation]
```

Grafana queries supported data sources or exported metrics; Phoenix remains the detailed trace and evaluation interface. Do not assume a native Phoenix Grafana connector. Use existing Azure Monitor or Prometheus-compatible metrics where appropriate. Avoid duplicate ingestion and correlate W3C trace context across systems.

| Component | Responsibility |
|---|---|
| Phoenix | LLM, retrieval, tool and agent spans; evaluations |
| Dynatrace | Infrastructure and service dependencies, performance |
| Application Insights | Requests, exceptions and distributed application traces |
| Log Analytics | KQL investigation and centralized logs |
| OpenTelemetry | Common instrumentation and context propagation |
| Grafana | Operational and business dashboards, alerts |
| Azure Cost Management | Azure resource cost and allocation |
| Agent registry | Ownership, criticality, versions and runbooks |

**Interview explanation:** I would not replace the existing tools. I would standardize instrumentation and build a common operational view, retaining Phoenix for AI-specific diagnostics and using the existing Azure and Dynatrace capabilities for application and infrastructure monitoring.

### 3. Common telemetry and agent inventory

Every agent needs a stable ID, use-case ID, owner, environment, version, framework, model deployment, business criticality, SLO and runbook. Use transaction IDs and trace IDs in traces/logs, not metric labels, to avoid high cardinality. Never export raw customer data, credentials or sensitive prompt content by default.

```yaml
agent_id: loan-eligibility
use_case_id: lending
owner: lending-platform
criticality: high
environment: production
runtime: aks
version: 1.2.0
business_success_target: 0.95
runbook: loan-eligibility-incident
```

### 4. Hands-on instrumentation

```bash
pip install arize-phoenix-otel opentelemetry-api prometheus-client pydantic httpx tenacity
```

```python
import os
from phoenix.otel import register
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode
from prometheus_client import Counter, Histogram

provider = register(project_name='banking-agents',
                    endpoint=os.environ['PHOENIX_OTLP_ENDPOINT'])
tracer = trace.get_tracer('loan-agent', tracer_provider=provider)
transactions = Counter('agent_business_transactions_total',
                       'Validated business outcomes', ['agent_id', 'outcome'])
latency = Histogram('agent_execution_duration_seconds',
                    'End-to-end execution duration', ['agent_id'])

# run_agent and validate_business_result are application-specific integrations.
def execute(transaction_id, request):
    agent = 'loan-eligibility'
    with latency.labels(agent).time():
        with tracer.start_as_current_span('agent.execute') as span:
            span.set_attribute('agent.id', agent)
            span.set_attribute('agent.version', '1.2.0')
            span.set_attribute('transaction.id', transaction_id)
            try:
                with tracer.start_as_current_span('agent.workflow'):
                    result = run_agent(request)
                with tracer.start_as_current_span('business.validate'):
                    valid = validate_business_result(result)
                span.set_attribute('business.success', valid)
                transactions.labels(agent, 'success' if valid else 'failure').inc()
                if not valid:
                    span.set_status(Status(StatusCode.ERROR, 'Business validation failed'))
                return result
            except Exception:
                transactions.labels(agent, 'failure').inc()
                span.set_status(Status(StatusCode.ERROR, 'Execution failed'))
                raise
```

Configure approved exporter authentication, TLS, network access, retention and redaction. Add framework-specific OpenInference instrumentation only after verifying masking behavior. Expose metrics through an authenticated or private scrape endpoint. The functions above are integration points, not standalone implementations.

### 5. Business KPIs versus infrastructure KPIs

| Metric | Illustrative value | Meaning |
|---|---:|---|
| Pod CPU | 28% | Infrastructure utilization |
| API latency | 1.2 seconds | Request performance; confirm percentile and scope |
| Agent execution success | 90% | Workflow completed technically |
| Business success | 61% | Validated expected outcome |

These figures are an interview scenario, not verified production measurements. Define a common population, time window and denominator before comparing them. Pending human review should be tracked separately. Business success must be verified by business rules, authoritative systems or approved human review, not self-reported by an LLM.

```promql
100 * sum by (agent_id) (rate(agent_business_transactions_total{outcome="success"}[15m]))
/ sum by (agent_id) (rate(agent_business_transactions_total[15m]))
```

**Interview explanation:** A healthy pod and HTTP 200 do not prove a correct banking decision. I would capture validated business outcomes inside the application and correlate failures with the agent trace.

### 6. Incident story — incorrect loan eligibility

Suppose the agent passes monthly income to an API expecting annual income. The API responds successfully, but the business decision is wrong. This is a hypothetical root cause, not a confirmed ADCB incident.

```mermaid
sequenceDiagram
    participant U as Customer
    participant A as Agent
    participant L as LLM
    participant T as Eligibility tool
    participant V as Business validation
    U->>A: Eligibility request
    A->>L: Interpret request
    L-->>A: Tool arguments
    A->>T: Income in incorrect unit
    T-->>A: HTTP 200, incorrect decision
    A->>V: Validate decision
    V-->>A: Business failure
    Note over A,V: Correlate spans in Phoenix using trace ID
```

Investigate Grafana to identify the affected agent and time window. Retrieve the failed transaction ID and trace ID. Inspect Phoenix spans for tool selection, input schema, retrieval, model output and validation. Use Dynatrace and Application Insights to rule out dependency failures; use Log Analytics to review deployment and configuration changes. Restrict sensitive data access. If the defect is confirmed, fix the mapping, add deterministic validation, replay failed cases and canary deploy.

```python
from decimal import Decimal
from typing import Literal
from pydantic import BaseModel, Field

class Income(BaseModel):
    amount: Decimal = Field(gt=0)
    frequency: Literal['monthly', 'annual']
    currency: Literal['AED']

def normalize_income(authoritative_record: dict) -> Decimal:
    income = Income.model_validate(authoritative_record)
    return income.amount * (12 if income.frequency == 'monthly' else 1)

assert normalize_income({'amount': '10000', 'frequency': 'monthly', 'currency': 'AED'}) == Decimal('120000')
```

Use an authorized customer record as input, not an unverified LLM value. The backend remains authoritative for eligibility policy and authorization. Route sensitive decisions through required human approval.

**Interview explanation:** I would trace the failed business transaction in Phoenix, isolate the incorrect tool parameter, correct the mapping and introduce deterministic validation. Then I would replay the failed transactions and validate the business success rate before full rollout.

### 7. Timeout, retries and latency troubleshooting

Increasing a timeout from 30 to 120 seconds may hide symptoms. Inspect P95/P99 end-to-end latency and individual LLM, RAG and API spans; correlate changes in timeout, retries, throttling and deployment versions.

```python
import asyncio
import httpx
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

@retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1,max=4),
       retry=retry_if_exception_type(httpx.ConnectError), reraise=True)
async def read_only_tool(url, payload):
    async with httpx.AsyncClient(timeout=httpx.Timeout(20, connect=5)) as client:
        response = await client.post(url, json=payload)
        response.raise_for_status()
        return response.json()

async def execute_with_deadline(url, payload):
    async with asyncio.timeout(30):  # Python 3.11+
        return await read_only_tool(url, payload)
```

Only retry a read-only or demonstrably idempotent operation; financial writes require idempotency keys and reconciliation. Apply circuit breakers and controlled fallback when appropriate.

```promql
histogram_quantile(0.95, sum by (le, agent_id) (rate(agent_execution_duration_seconds_bucket[5m])))
```

### 8. Azure Log Analytics — KQL troubleshooting

```kql
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| project TimeGenerated, Name, ResultCode, DurationMs, OperationId
| order by TimeGenerated desc
```

```kql
AppDependencies
| where TimeGenerated > ago(1h)
| summarize Calls=count(), Failures=countif(Success == false), P95=percentile(DurationMs,95) by Target, Name
| order by P95 desc
```

```kql
union AppRequests, AppDependencies, AppTraces
| where OperationId == '<trace-id>'
| order by TimeGenerated asc
```

Assumes workspace-based Application Insights tables and consistent W3C trace propagation. HTTP failures alone do not capture business failures; emit explicit business events and metrics.

### 9. Cost governance

Collect model deployment, input/output tokens, agent ID, use case, price version and billed cost. Reconcile estimated model costs against provider billing. Track retries and fallback consumption. Separate Azure infrastructure cost from model consumption and allocate shared overhead using an agreed method.

```python
from decimal import Decimal as D

def estimated_cost(input_tokens, output_tokens, input_rate, output_rate):
    return (D(input_tokens)*D(input_rate)+D(output_tokens)*D(output_rate))/D(1000000)

print(estimated_cost(2000, 500, '2.5', '10'))  # 0.010 USD, illustrative pricing
```

Cost per successful business transaction = total attributed cost / validated successful transactions, including the cost of failures and retries. Do not divide by LLM call count if transactions use multiple calls.

Optional gateway configuration, subject to approval and deployed version:

```yaml
model_list:
  - model_name: banking-standard
    litellm_params:
      model: azure/standard-deployment
      api_base: os.environ/AZURE_API_BASE
      api_key: os.environ/AZURE_API_KEY
      api_version: os.environ/AZURE_API_VERSION
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
```

```bash
curl -X POST "$GATEWAY_URL/key/generate" \
  -H "Authorization: Bearer $MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"models":["banking-standard"],"max_budget":500,"budget_duration":"30d","rpm_limit":100}'
```

Validate budget enforcement, concurrency and billing lag; budget tracking is not necessarily an instantaneous hard cap. Prefer managed identity where supported. Do not introduce a gateway if an approved equivalent exists.

### 10. LLMOps, AgentOps and evaluation gates

LLMOps governs model and prompt versions, routing, evaluations, guardrails and cost. AgentOps governs the workflow, tools, ownership, retries, human approval and business outcomes. Observability supplies the evidence needed to diagnose both.

```python
# Synthetic example: replace with approved, versioned evaluation fixtures.
cases = [('TEST001','eligible'), ('TEST002','not_eligible'), ('TEST003','manual_review')]
results = [run_eligibility_agent(cid)['decision'] == expected for cid, expected in cases]
accuracy = sum(results) / len(results)
if accuracy < 0.95:
    raise SystemExit('Evaluation gate failed')
```

Use larger representative datasets, deterministic business checks, groundedness evaluation, tool authorization tests, prompt injection tests and human review. Phoenix can trace and evaluate these runs. Three examples are not adequate evidence of production quality.

```groovy
stage('Agent Evaluation') {
    steps { sh 'python tests/evaluate_agent.py' }
}
stage('Deploy Canary') {
    steps {
        sh 'helm upgrade --install loan-agent-canary ./helm/loan-agent --namespace banking-ai --set image.tag=${BUILD_NUMBER}'
    }
}
```

A separate release alone does not implement traffic splitting. Configure the approved ingress or service mesh to route a controlled share of traffic to the canary; for Container Apps use revision traffic weights. Require approval, monitoring and rollback criteria before promotion.

### 11. Incident automation

```yaml
groups:
  - name: agent-business-alerts
    rules:
      - alert: AgentBusinessSuccessLow
        expr: |
          (sum by (agent_id) (rate(agent_business_transactions_total{outcome="success"}[15m]))
          / sum by (agent_id) (rate(agent_business_transactions_total[15m]))) < 0.90
          and on(agent_id) sum by(agent_id) (increase(agent_business_transactions_total[15m])) >= 20
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: 'Business success degraded for {{ $labels.agent_id }}'
```

Thresholds are illustrative; business owners must approve SLOs, volume thresholds and severity. Route through approved Grafana/Alertmanager integration to the incident system, deduplicate alerts, assign owner and attach runbook and trace links. Automated remediation should be bounded and approved; do not automatically replay financial writes.

```mermaid
flowchart LR
    A[Business KPI alert] --> B[Incident routing and deduplication]
    B --> C[Agent owner investigates traces]
    C --> D[Root cause confirmed]
    D --> E[Approved fix or rollback]
    E --> F[Regression and business validation]
    F --> G[Monitor and close incident]
```

### 12. Security and regulatory controls

Use Entra ID, least privilege, managed identities, Key Vault, private networking, telemetry redaction, retention policies and audit trails. Separate platform administrators, access delegators and engineers. Enforce authorized tool execution, customer-level authorization, human approval for high-risk actions and controlled production deployment. Do not expose raw customer prompts, account details or model credentials in dashboards. Validate data residency and regulatory requirements with bank security and compliance teams.

### 13. Five-engineer allocation

| Engineer | Workstream | Deliverable |
|---|---|---|
| 1 | OTel and Phoenix | Common SDK and trace correlation |
| 2 | AKS/Container Apps and Dynatrace | Infrastructure and dependency baseline |
| 3 | Business KPIs and Grafana | Validated outcome dashboards |
| 4 | Cost governance | Agent-level attribution and budget alerts |
| 5 | Incident and evaluation | Runbooks, alerts and CI/CD gates |

Lead owns architecture, standards, security, prioritization, stakeholder alignment and delivery risk.

### 14. Day 1, Day 5, Day 10 roadmap

| Milestone | Actions | Acceptance criteria |
|---|---|---|
| Day 1 | Read-only access, inventory, ownership, existing telemetry and SLO assessment | Prioritized inventory and agreed pilot scope |
| Day 5 | Instrument representative agents, integrate existing data sources, build dashboards and initial alerts | Demonstrate one end-to-end business failure trace and cost attribution |
| Day 10 | Operational MVP, runbooks, incident routing, evaluation gates, security review and onboarding standard | Pilot owners accept dashboards and incident workflow; remaining gaps documented |

Do not promise full integration of 200 agents in ten days without discovery. Access approvals, heterogeneous frameworks and business metric definitions are dependencies.

### 15. Expected business outcomes

Measure coverage of registered agents, percentage with correlated traces, business success, quality, P95/P99 latency, cost per successful transaction, incident detection and resolution time, and evaluation pass rate. Establish baseline before setting improvement targets. No numerical improvement is claimed before implementation.

## Part 3 — Interview quick answers

**How do you build a control tower?** I would leverage existing tools, standardize telemetry and build Grafana dashboards across technical health, business outcomes and cost. Phoenix would provide detailed agent traces and evaluations.

**How do you instrument agents?** I would create a common OpenTelemetry SDK and capture spans for model, retrieval, tool and business validation. I would propagate trace context and include agent ID and version without exposing sensitive customer data.

**Why is 61% business success a concern when CPU is 28%?** Infrastructure health does not prove correct business outcomes. I would identify failed business transactions, trace the workflow and determine whether the defect is in model output, retrieval, tool arguments or business validation.

**How do you fix a failed agent?** In the hypothetical income-unit example, I would inspect the tool span, validate against the authoritative record, fix parameter mapping, replay failed cases and deploy a controlled canary.

**How do you handle timeout increases?** I would compare latency percentiles and individual span durations with configuration changes, then fix the slow dependency or retry loop instead of simply extending the timeout.

**How do you control cost?** Attribute tokens and billed costs to agents and use cases, establish budgets and anomaly alerts, and evaluate model routing and token limits. Measure cost per successful business transaction.

**How do you evaluate agents?** Use a versioned golden dataset with business-approved expected outcomes, security tests and regression gates. Validate quality before deployment and monitor it after release.

**How do you manage incidents?** Alert on business-impacting deviations, correlate trace IDs, route to the responsible owner, apply approved remediation and validate recovery before closure.

**How do LLMOps, AgentOps and AI observability differ?** LLMOps manages models and prompts. AgentOps manages the complete workflow and its controls. AI observability explains how the workflow executed and why it succeeded or failed.

**What can five engineers deliver in ten days?** A working pilot control tower with standardized instrumentation, business dashboards, initial cost visibility and incident workflows, followed by a repeatable onboarding plan. Full coverage depends on discovery.

---

**Submission note:** This document is a proposed solution based on the interview discussion. Code snippets require application-specific integration, security review, dependency version validation and testing. They are not a claim of previous production implementation. Mermaid diagrams render in compatible Markdown viewers; otherwise they appear as readable diagram source.
