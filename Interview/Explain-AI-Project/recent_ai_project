Sure. Let me explain using a conversational AI use case in the insurance domain.

In our insurance environment, we have multiple enterprise applications supporting the complete insurance lifecycle, from customer acquisition, quotation and underwriting to policy administration, servicing and claims processing.

For example, we have eBAO for life insurance policy administration and ease for new business, CorePAS for health insurance, Compass for corporate insurance, and Pega SGMI for claims processing. These applications communicate through an enterprise integration layer called GIIL.

Traditionally, if a customer wants to check their claim status, verify policy coverage or check their premium payment details, they need to log into the customer portal, navigate through different screens or contact customer service.

The objective of our conversational AI POC was to simplify this experience by introducing a unified conversational interface without replacing the existing core insurance applications.

We focused on three major business use cases:
	• New Business: Product enquiries, quotations and application status.
	• Policy Servicing: Policy details, coverage and premium payment enquiries.
	• Claims: Claim registration assistance, claim status and pending document enquiries.
	
For example, a customer can ask, "What is the status of my hospitalization claim, and are there any documents pending from my side?"

In the proposed architecture, the AI application identifies the customer's intent and routes the request to the claims agent. The agent invokes an authorized business tool that communicates with Pega SGMI through the existing GIIL integration layer.

If policy verification is required, the application retrieves the relevant policy information from the appropriate policy administration system, such as eBAO or CorePAS.

If the customer asks about claim eligibility, policy exclusions or required supporting documents, we use RAG to retrieve information from approved insurance documents.
We also evaluated agentic frameworks such as LangChain and LangGraph for workflow orchestration, MCP for standardized enterprise tool integration, and an LLM gateway for model routing across approved model providers.
Since we operate in a regulated insurance environment, security is a major consideration. The proposed design includes PII masking, input and output guardrails, role-based access control, audit logging and human-in-the-loop approval for sensitive business transactions.



My primary responsibility was evaluating the supporting AI platform architecture and how these capabilities could be productionized securely. This includes cloud infrastructure, Kubernetes, infrastructure as code, CI/CD automation, software supply-chain security, AI evaluation gates, model configuration management, observability and controlled deployment across environments.
The overall objective was to introduce AI capabilities on top of our existing enterprise applications while maintaining security, regulatory compliance and operational reliability.

