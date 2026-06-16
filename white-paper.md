---

copyright:
  years: 2026
lastupdated: "2026-06-16"

keywords:

subcollection: pattern-ibm-insurance-ai-architecture

---

{{site.data.keyword.attribute-definition-list}}


# Building an IBM Cloud and Red Hat AI—Powered Insurance Architecture Pattern for Underwriting, Claims & Policy Service
{: #white-paper}

A short description of what your white paper is about and what the reader will learn.
{: shortdesc}

- Re-imagining the insurance value chain through safe, explainable and constitutional AI — across policy, underwriting, claims and servicing.

## 1. Executive Summary
{: #executive-summary}

The insurance value chain — distribution, underwriting, policy servicing, claims and reinsurance — remains one of the most document-heavy, judgment-intensive and tightly regulated processes in financial services. Decisions hinge on unstructured evidence (submissions, policy wordings, medical reports, loss adjuster notes) and must be defensible to regulators, auditors and customers. Generative and agentic AI can compress cycle times and lift straight-through processing dramatically, but only if every decision remains safe, explainable and auditable.

This pattern describes a reusable reference architecture that places Red Hat AI on IBM Cloud at the centre as a shared, governed reasoning engine, surrounded by seven cooperating layers that span customer engagement, agentic orchestration, enterprise knowledge, core-system integration, the data fabric, governance and human oversight. The design treats governance and human control as first-class, cross-cutting concerns rather than afterthoughts — the essence of a “constitutional AI” approach in which the system operates within explicit, enforced boundaries.

**The pattern is engineered to deliver measurable business outcomes** (illustrative target ranges based on typical industry pilot implementations; they should be validated and re-baselined against each client’s own starting metrics rather than treated as guaranteed results):

- **Significant  reduction** in underwriting turnaround time through agent-assisted risk assessment and pricing.

- **Drastic improvement** in the automation ratio of the claims lifecycle, from first notice of loss (FNOL) to settlement.

- ** Performance improvement** in first-contact resolution across customer and broker servicing.

- **Scalable reduction** in compliance exceptions through governed, policy-aware decisioning.

- ** Reduction human-override ratio** on critical decisions — a deliberate, healthy level of human-in-the-loop control on high-risk underwriting, claims and reinsurance payouts.

Crucially, these gains are realised without surrendering control: high-risk and regulatory decisions pass through explicit human checkpoints, and every model interaction is monitored for bias, drift, explainability and policy compliance.

## 2. Problem Statement
{: #problem-statement}

Carriers are caught between rising cost-to-serve and rising expectations. Five structural pressures define the problem this pattern addresses:

- **Manual, sequential processing.** Underwriting and claims still rely on human triage of unstructured evidence and repeated hand-offs across teams, lengthening cycle times and inflating loss-adjustment expense.

- **Fragmented data and siloed core systems.** Policy administration, claims and billing typically live in separate platforms (e.g. Guidewire, SAP, mainframe systems), with critical context locked in documents that traditional integration cannot reason over.

- **Brittle first-generation automation.** Rules engines, RPA and scripted chatbots break on edge cases, cannot explain themselves and do not generalise across the value chain.

- **Escalating fraud and leakage.** Sophisticated, organised fraud outpaces static rules, while genuine claims are delayed by blunt controls.

- **Intensifying regulatory scrutiny.** Frameworks such as the EU AI Act, NAIC model bulletins on AI, GDPR, Solvency II, IFRS 17 and DORA raise the bar for fairness, explainability, data lineage and operational resilience in automated decisioning.

The result is a capability gap: carriers need AI that can reason across the entire value chain, integrate safely with systems of record, and remain governed, explainable and controllable end to end. No single product solves this — it requires a deliberate, layered architecture.

## 3. Objective of the Pattern
{: #objective-of-the-pattern}

The objective is to define a vendor-aligned, layered and reusable architecture pattern that enterprise teams can adopt to operationalise agentic AI across insurance, with governance and human oversight built in from day one. Specifically, the pattern aims to:

1.  Establish Red Hat AI on IBM Cloud as a single, governed reasoning engine that specialised agents share across underwriting, claims, fraud and policy servicing.

2.  Provide a clear separation of concerns across seven conceptual layers so that engagement, orchestration, knowledge, integration, data, governance and human oversight can each evolve independently.

3.  Embed safety, explainability and compliance as cross-cutting controls rather than bolt-on reviews — a constitutional-AI posture.

4.  Connect AI to existing systems of record through event-driven integration and packaged connectors, avoiding rip-and-replace.

5.  Define measurable, KPI-anchored outcomes that justify investment and guide implementation sequencing.

## 4. Target Audience
{: #target-audience}

This pattern is written for the stakeholders who design, approve and govern AI-enabled insurance platforms:

- **Enterprise and solution architects** designing the target-state platform and integration approach.

- **CIO / CTO / Chief Data & Analytics Officers** setting AI strategy and platform standards.

- **Heads of Underwriting, Claims and Servicing** accountable for cycle time, automation ratio and customer experience.

- **Chief Risk and Compliance Officers and AI governance leads** responsible for model risk, fairness, explainability and regulatory alignment.

- **Data, platform and MLOps engineering teams** building and operating the data fabric, pipelines and model lifecycle.

- **IBM and partner solutioning teams** shaping client proposals and delivery roadmaps.

## 5. Architecture Overview
{: #architecture-overview}

The architecture is organised as seven numbered layers: five functional layers (1–5: Engagement, Agentic Orchestration, Knowledge, Integration, Data Intelligence) that handle the flow of work top-to-bottom, plus two cross-cutting layers (6–7: Governance & Security and Human Oversight) that apply to every functional layer. The Red Hat AI on IBM Cloud reasoning engine is not a separate layer but a shared core service: it is consumed by all functional layers and surfaced through the Orchestration layer, where the specialised agents invoke it.

- **1 · Engagement Layer** — natural-language channels for customers, brokers and adjusters, exposed through managed APIs behind a secure prompt gateway with guardrails and data-loss protection.

- **2 · Agentic AI Orchestration Layer** — specialised agents per function (Underwriting, Claims, Fraud, Policy Service) coordinated through LangChain / LangGraph and the watsonx Orchestrate control plane, all reasoning on the shared Red Hat AI engine.

- **3 · Insurance Knowledge Layer** — enterprise LLM memory and retrieval (RAG) over policies, contracts, wordings and endorsements, backed by a vector database.

- **4 · Integration Layer (Event-Driven)** — event streaming, any-to-any transformation and packaged connectors linking AI to core policy, claims and billing systems.

- **5 · Data Intelligence Layer** — a unified, governed data fabric with pipelines, ML lifecycle management and data observability.

- **6 · Governance & Security Layer (cross-cutting)** — model safety, explainability, bias and compliance monitoring, lineage, metadata and security controls.

- **7 · Human Oversight Layer (cross-cutting)** — approval checkpoints and a human-review portal for high-risk and regulatory decisions.

**On the reasoning engine.** Red Hat AI on IBM Cloud is delivered as managed services. Red Hat AI Inference on IBM Cloud provides fully managed, OpenAI-compatible model serving (built on vLLM) with built-in governance hooks (IBM Cloud IAM, audit logging and privacy controls); RHEL AI offers a hardened runtime with the open Granite model family and InstructLab tooling; Red Hat OpenShift AI serves open-weight models and autonomous agents at scale; and Red Hat AI InstructLab on IBM Cloud lets teams customise models for insurance language without full retraining. IBM watsonx.ai complements this as the enterprise AI studio for embeddings, prompt engineering and model lifecycle. Together they give the pattern a portable, governed and tunable reasoning core; an OpenAI-compatible interface keeps agents portable across models.

## 6. Proposed IBM Cloud & Software Components
{: #proposed-ibm-cloud-and-software-components}

The table below maps each architecture layer to its primary capability and the IBM Cloud and partner software that realises it. Component choices are indicative; equivalents can be substituted to fit an enterprise’s existing estate.

| **Layer / concern**       | **Capability**                                              | **IBM Cloud & software components**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|---------------------------|-------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Reasoning engine          | Shared, governed LLM inference and tuning                   | Red Hat AI Inference on IBM Cloud (OpenAI-compatible serving on vLLM); RHEL AI with the open Granite model family + InstructLab; Red Hat OpenShift AI; Red Hat AI InstructLab on IBM Cloud. Companion: IBM watsonx.ai (AI studio, embeddings, prompt engineering, model lifecycle)                                                                                                                                                                                                                                                                            |
| 1 · Engagement            | Natural-language channels & secure prompt gateway           | IBM API Connect; IBM App Connect; web / mobile / voice channels; IBM Granite Guardian safety models for prompt-injection / jailbreak detection and PII / DLP filtering                                                                                                                                                                                                                                                                                                                                                                                        |
| 2 · Agentic Orchestration | Function-specific agents & multi-agent coordination         | IBM watsonx Orchestrate as the supported control plane (supervisor workflows, human-approval steps, OpenAI-compatible integration with Red Hat AI); LangChain / LangGraph as the agent-build framework, wrapped as Orchestrate skills/tools; MCP / A2A protocols                                                                                                                                                                                                                                                                                              |
| 3 · Insurance Knowledge   | Enterprise memory & retrieval (RAG)                         | IBM watsonx.data with integrated Milvus vector database; watsonx.ai embeddings & semantic search; document and clause store                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 4 · Integration (EDA)     | Event-driven connectivity to core systems                   | IBM Event Streams (Apache Kafka); IBM webMethods Hybrid Integration / IBM App Connect (any-to-any transformation); IBM MQ; IBM API Connect; Guidewire / SAP / core-system connectors                                                                                                                                                                                                                                                                                                                                                                          |
| 5 · Data Intelligence     | Unified data fabric, pipelines & ML lifecycle               | IBM watsonx.data lakehouse; IBM DataStage (data integration); IBM Knowledge Catalog; IBM watsonx.ai (model lifecycle). Optional third-party ecosystem: Databricks / Delta Live Tables, dbt, MLflow, Elementary (data observability)                                                                                                                                                                                                                                                                                                                           |
| 6 · Governance & Security | Model safety, explainability, compliance, lineage           | IBM watsonx.governance — one integrated solution bundling AI Factsheets (model inventory & documentation), Watson OpenScale (fairness, bias, drift, quality, explainability) and the OpenPages-based governance console (model risk governance), with foundation-model risk evaluation against the AI Risk Atlas; IBM Granite Guardian (run-time guardrails); IBM Guardium AI Security (part of IBM Guardium Data Security Center); IBM Knowledge Catalog; IBM Cloud IAM, Key Protect / Hyper Protect Crypto, Secrets Manager, Security and Compliance Center |
| 7 · Human Oversight       | Approval checkpoints, human review & deterministic fallback | IBM Cloud Pak for Business Automation (Business Automation Workflow, Operational Decision Manager / decision services, Business Automation Document Processing); watsonx Orchestrate human-in-the-loop approvals; review portal                                                                                                                                                                                                                                                                                                                               |
{: caption="Table 1. Seven-layer architecture pattern with IBM Cloud and Red Hat AI components"}

## 7. Architecture Diagram
{: #architecture-diagram}

The diagram presents the seven layers and the central Red Hat AI reasoning engine. Functional layers 1–5 flow top-to-bottom; layers 6 and 7 are cross-cutting and apply to every functional layer.

![Seven-layer IBM Cloud and Red Hat AI insurance architecture pattern with central reasoning engine and targeted business outcomes.](Diagrams/Insurance_Architecture_Diagram.png)
{: caption="Figure 1. Seven-layer intelligent insurance architecture pattern on IBM Cloud"}

*Figure 1. Seven-layer intelligent insurance architecture pattern on IBM Cloud.*

## 8. End-to-End Pipeline — 7-Stage Architecture
{: #end-to-end-pipeline-7-stage-architecture}

The following walkthrough traces a request — for example a new claim or an underwriting submission — through the seven layers, showing how reasoning, knowledge, integration and control combine.

### Stage 1 — Engagement
{: #stage-1-engagement}

A customer, broker or adjuster interacts in natural language through web, mobile, voice or partner channels. Requests enter through IBM API Connect and pass a secure prompt gateway that authenticates the caller, applies rate limits, strips or tokenises PII, and runs prompt-injection and content guardrails (IBM Granite Guardian) before any text reaches a model. This establishes a controlled, auditable boundary between the outside world and the reasoning engine.

### Stage 2 — Agentic AI Orchestration
{: #stage-2-agentic-ai-orchestration}

The request is routed to the appropriate specialised agent — Underwriting, Claims, Fraud or Policy Service — by a supervisor pattern. IBM watsonx Orchestrate is the supported control plane that defines the supervised workflows, routing and human-in-the-loop approval gates and integrates with Red Hat AI through its OpenAI-compatible API. Agent logic itself can be built with LangChain / LangGraph and wrapped as Orchestrate skills/tools, giving teams open frameworks for stateful reasoning under an enterprise-governed plane. Each agent decomposes the task into steps, calls tools and sub-agents (using MCP / A2A interoperability), and reasons on the shared Red Hat AI on IBM Cloud engine. Because all agents draw on the same governed inference service, behaviour, safety policy and observability stay consistent across the value chain.

### Stage 3 — Insurance Knowledge & Retrieval
{: #stage-3-insurance-knowledge-and-retrieval}

To ground reasoning in fact, agents retrieve relevant policy wordings, endorsements, contracts and prior decisions from the knowledge layer. Documents are chunked, embedded (watsonx.ai embeddings) and indexed in the Milvus vector database integrated into IBM watsonx.data — provisioned through the watsonx.data console and its built-in Milvus connector, so the supported Milvus version tracks the platform rather than being pinned in the design. Results are surfaced through semantic search. Retrieval-augmented generation (RAG) keeps responses anchored to authoritative, governed content rather than model memory, and Granite Guardian can validate groundedness to flag answers not supported by the retrieved context — essential for explainability and accuracy in regulated decisions.

### Stage 4 — Integration with Core Systems
{: #stage-4-integration-with-core-systems}

Agents read and write to systems of record through an event-driven integration layer. IBM Event Streams (Apache Kafka) carries business events (FNOL received, risk re-rated, payment authorised) to and from policy, claims and billing platforms; IBM webMethods Hybrid Integration / IBM App Connect performs any-to-any transformation; IBM MQ provides assured messaging; and packaged Guidewire / SAP connectors handle core-system semantics. Event-driven design decouples AI from the cores, enabling near-real-time orchestration without tight, fragile point-to-point coupling. (Where a client has an existing non-IBM integration estate — for example MuleSoft — it can be substituted at this layer.)

### Stage 5 — Data Intelligence
{: #stage-5-data-intelligence}

Underneath, a unified data fabric on IBM watsonx.data consolidates structured and unstructured insurance data, with IBM DataStage for data integration and IBM Knowledge Catalog for cataloguing and governance. IBM watsonx.ai manages the model lifecycle. Where a client already runs a third-party data estate, ecosystem tools — Databricks / Delta Live Tables and dbt for pipelines, MLflow for experiment tracking, and Elementary for data observability (freshness, volume and quality tests) — plug in at this layer so the intelligence feeding agents and models stays trustworthy and monitored.

### Stage 6 — Governance & Security (cross-cutting)
{: #stage-6-governance-and-security}

Every model interaction is governed. IBM watsonx.governance is a single integrated solution that bundles AI Factsheets (a model inventory and documentation of each use case and model), Watson OpenScale (run-time monitoring of fairness, bias, drift, quality and explainability, using techniques such as SHAP and LIME) and an OpenPages-based governance console for model risk governance, control evidence and workflow. It evaluates foundation-model risk against the AI Risk Atlas (risk dimensions such as prompt injection, toxicity and hallucination). IBM Granite Guardian enforces run-time guardrails on inputs, outputs and agent tool-calls; IBM Guardium AI Security (part of IBM Guardium Data Security Center) secures the AI deployments and surfaces shadow-AI and policy-violation risks; and IBM Knowledge Catalog maintains lineage, glossary, domains and metadata tagging. This is where the “constitutional” boundaries are defined, measured and enforced.

### Stage 7 — Human Oversight (cross-cutting)
{: #stage-7-human-oversight}

High-risk and regulatory decisions — large or contentious underwriting calls, complex or high-value claims, and reinsurance payouts — are routed to human reviewers before they take effect. IBM Cloud Pak for Business Automation provides the workflow, decision and document-processing engine, and watsonx Orchestrate can pause an agent flow to request human approval. For resilience, IBM Operational Decision Manager (decision services within Cloud Pak for Business Automation) executes deterministic business rules as a fallback when a decision awaits human approval or when model health degrades below thresholds defined in Watson OpenScale monitors — so the process stays safe and predictable even during a model outage. The architecture targets an 8–10% human-override ratio: enough oversight to satisfy regulators and manage tail risk, without eroding the automation gains delivered by the other layers.

### Mapping Layers to Business Outcomes
{: #mapping-layers-to-business-outcomes}

The ranges below are illustrative targets drawn from typical pilot implementations, not guaranteed outcomes; confirm each against the client’s measured baseline before committing to a business case.

| **Target outcome**                     | **Primary mechanism in the pattern**                                                                                        |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| 20–30% lower underwriting turnaround   | Underwriting Agent + RAG over wordings & risk data; straight-through assessment with human sign-off only on high-risk cases |
| 30–40% higher claims automation ratio  | Claims Agent automating FNOL, triage, document extraction and settlement recommendation over event-driven core integration  |
| 30–40% better first-contact resolution | Engagement layer + Policy Service Agent resolving servicing requests in one interaction using grounded knowledge            |
| 50–60% fewer compliance exceptions     | Governance layer enforcing policy-aware, explainable decisions with continuous bias / drift monitoring and full lineage     |
| 8–10% human-override ratio             | Human Oversight layer applying calibrated approval gates to high-risk underwriting, claims and reinsurance payouts          |
{: caption="Table 2. Target business outcomes and primary mechanisms"}

## 9. Key Considerations
{: #key-considerations}

### Model strategy and tuning
{: #model-strategy-and-tuning}

Favour smaller, governed open models (e.g. the Granite family) tuned for insurance language with InstructLab over very large general models, to control cost, latency and risk. Standardise on the OpenAI-compatible interface so agents are portable across models, and route tasks to the cheapest model that meets the quality bar.

### Agent design and orchestration
{: #agent-design-and-orchestration}

Keep agents narrow and tool-using rather than monolithic. Use LangGraph for explicit, inspectable state machines and watsonx Orchestrate as the enterprise control plane for discovery, governance and human-approval steps. Define clear tool contracts and guardrails so an agent cannot take a consequential action outside its mandate.

### Grounding and accuracy
{: #grounding-and-accuracy}

Anchor every consequential answer in retrieved, governed content (RAG) and require citations to source documents. Treat hallucination as a measured risk dimension, not a vague concern, and gate deployment on acceptable scores.

### Integration and change isolation
{: #integration-and-change-isolation}

Prefer event-driven integration and packaged connectors so the AI layer evolves independently of core systems. Version events and contracts; design for idempotency and replay.

### Data quality and observability
{: #data-quality-and-observability}

Garbage-in undermines even the best models. Enforce data tests and observability (Elementary) and treat data lineage in IBM Knowledge Catalog as a compliance artefact, not just engineering hygiene.

### Human-in-the-loop calibration
{: #human-in-the-loop-calibration}

Set override thresholds by decision risk, not uniformly. Monitor the override rate as a live signal: a rate climbing well above the 8–10% target indicates model or data drift; a rate near zero on high-risk decisions may indicate insufficient scrutiny.

### Cost and FinOps
{: #cost-and-finops}

Inference and vector search dominate run cost at scale. Track cost-per-decision, cache and batch where possible, right-size serving, and tie spend to the realised KPI improvements above.

## 10. Security, Compliance & Responsible AI
{: #security-compliance-and-responsible-ai}

### Defence in depth and zero trust
{: #defence-in-depth-and-zero-trust}

Apply least-privilege access through IBM Cloud IAM, encrypt data in transit and at rest with customer-managed keys (Key Protect / Hyper Protect Crypto Services), store credentials in Secrets Manager, and keep traffic on private endpoints within a VPC. Concretely, route all inbound and outbound traffic for API Connect, Event Streams, watsonx.data and Red Hat AI inference through IBM Cloud VPC private endpoints, so no service call traverses the public internet. Use the IBM Cloud Security and Compliance Center to manage and evidence compliance posture continuously. Segment environments and log every access and model call for audit.

### LLM-specific threats
{: #llm-specific-threats}

Treat the prompt gateway as a security control plane: defend against prompt injection, jailbreaking, sensitive-data leakage and insecure tool use (aligned to the OWASP Top 10 for LLM applications). IBM Granite Guardian (input/output and agent function-call screening) and the Red Hat AI Guardrails orchestration framework provide concrete, model-level enforcement. Validate and sanitise both inputs and tool outputs, constrain agent actions with allow-lists, and red-team agents before and during production.

**Granite Guardian risk dimensions screened at the gateway and in RAG/agent flows include:**

- Prompt injection and jailbreak attempts.

- Harmful or unethical content (e.g. harm, social bias, profanity, violence, sexual content).

- Hallucination and groundedness — answers not supported by the retrieved context.

- Context relevance and answer relevance for RAG responses.

- Function-calling errors in agentic tool use.

### Responsible & constitutional AI
{: #responsible-and-constitutional-ai}

Use IBM watsonx.governance to operationalise responsible AI as one integrated solution: maintain AI Factsheets for every use case and model, evaluate models against the AI Risk Atlas, and continuously monitor fairness, bias, drift and explainability with Watson OpenScale through the OpenPages-based governance console. Define explicit behavioural boundaries (the “constitution”) and enforce them at run time through Granite Guardian guardrails and human approval gates, so the system stays within policy by design.

### Insurance regulatory alignment
{: #insurance-regulatory-alignment}

Map the architecture to the controls regulators expect. Indicative obligations and how the pattern supports them:

| **Framework**                      | **Relevance & how the pattern helps**                                                                                               |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| EU AI Act                          | Insurance pricing / underwriting may be high-risk; supported via documented use cases, risk evaluation, human oversight and logging |
| NAIC Model Bulletin on AI (US)     | Governance, testing and accountability for AI in insurance decisions — evidenced through OpenPages and Factsheets                   |
| GDPR / data protection             | PII minimisation at the gateway, consent and lineage tracking, customer-managed encryption                                          |
| Solvency II / IFRS 17              | Auditable, explainable inputs to reserving and capital decisions via governed data lineage                                          |
| DORA (operational resilience)      | Resilient, monitored services with incident logging and tested failover                                                             |
| Fair-lending / anti-discrimination | Continuous bias and fairness monitoring on protected attributes via Watson OpenScale                                                             |
{: caption="Table 3. Regulatory requirements and pattern support"}

**Note:** this section is general guidance, not legal advice. Confirm the applicable obligations and high-risk classifications with your compliance and legal functions for each jurisdiction and line of business.

### Good-to-have capabilities
{: #good-to-have-capabilities}

- **MLOps / LLMOps automation** — CI/CD for prompts, agents and models with automated evaluation gates before promotion.

- **End-to-end observability** — distributed tracing of agent and tool calls (e.g. OpenTelemetry GenAI conventions) feeding into IBM Cloud Logs / Instana for latency, cost and quality.

- **Resilience & DR** — multi-zone deployment, graceful degradation to deterministic rules when models are unavailable, and tested recovery objectives.

- **Synthetic data & evaluation harness** — curated test sets and adversarial cases to benchmark agents against insurance scenarios over time.

- **Feedback loops** — capture adjuster / underwriter corrections to drive continual improvement (e.g. InstructLab) under governance.

- **Sustainability** — prefer right-sized models and efficient serving to manage energy cost and carbon footprint.

## 11. References & Further Reading
{: #references-and-further-reading}

The sources below were used to verify current product capabilities and are recommended for deeper reading. Always confirm against the latest official documentation, as cloud services evolve rapidly.

### Red Hat AI Platform
{: #red-hat-ai-platform}

- [Red Hat AI on IBM Cloud](https://www.ibm.com/products/redhat-ai) — RHEL AI, OpenShift AI, InstructLab and Inference services
- [Red Hat AI InstructLab on IBM Cloud](https://www.redhat.com/en/products/ai/instructlab-on-ibm-cloud) — Model customization and tuning
- [Red Hat OpenShift AI](https://www.redhat.com/en/products/ai/openshift-ai) — Enterprise AI platform

### IBM watsonx Platform
{: #ibm-watsonx-platform}

- [IBM watsonx.ai](https://www.ibm.com/products/watsonx-ai) — AI studio and model lifecycle management
- [IBM watsonx.governance](https://www.ibm.com/products/watsonx-governance) — AI governance and risk management
- [Governing AI assets with watsonx.governance](https://www.ibm.com/docs/en/watsonx/saas?topic=governing-ai) — Documentation
- [IBM watsonx Orchestrate](https://www.ibm.com/products/watsonx-orchestrate) — AI orchestration and automation
- [IBM watsonx.data](https://www.ibm.com/products/watsonx-data) — Data lakehouse platform
- [watsonx.data integrated Milvus vector database](https://www.ibm.com/new/announcements/ibm-watsonx-data-vector-database-ai-ready-data-management) — Vector database announcement

### IBM Granite Models & Guardrails
{: #ibm-granite-models-and-guardrails}

- [IBM Granite Guardian](https://www.ibm.com/granite/docs/models/guardian/) — Safety and guardrail models
- [IBM Granite Models](https://www.ibm.com/granite) — Open foundation models

### Integration & Automation
{: #integration-and-automation}

- [IBM Cloud Pak for Business Automation](https://www.ibm.com/products/business-automation-workflow) — Workflow and decision automation
- [Connecting watsonx Orchestrate to Cloud Pak for Business Automation](https://www.ibm.com/docs/en/watsonx/watson-orchestrate/current?topic=apps-cloud-pak-business-automation-as-service) — Integration documentation
- [IBM webMethods Hybrid Integration](https://www.ibm.com/solutions/ipaas) — iPaaS and integration portfolio
- [IBM API Connect](https://www.ibm.com/products/api-connect) — API management
- [IBM Event Streams](https://www.ibm.com/products/event-streams) — Apache Kafka service

### Security & Governance
{: #security-and-governance}

- [IBM Guardium Data Security Center](https://www.ibm.com/products/guardium-data-security-center) — Data security and AI security
- [IBM Cloud Security and Compliance Center](https://www.ibm.com/products/security-compliance-center) — Compliance management
- [IBM Cloud IAM](https://cloud.ibm.com/docs/account?topic=account-iamoverview) — Identity and access management
- [IBM Key Protect](https://www.ibm.com/products/key-protect) — Key management service
- [IBM Hyper Protect Crypto Services](https://www.ibm.com/products/hyper-protect-crypto) — Hardware security module

### Industry Standards & Frameworks
{: #industry-standards-and-frameworks}

- [EU AI Act](https://artificialintelligenceact.eu/) — European Union AI regulation
- [NAIC Model Bulletin on AI](https://content.naic.org/article/naic-adopts-model-bulletin-use-artificial-intelligence-systems-insurers) — US insurance AI guidance
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — LLM security risks
- [GDPR](https://gdpr.eu/) — General Data Protection Regulation
- [DORA](https://www.digital-operational-resilience-act.com/) — Digital Operational Resilience Act

### Agent Frameworks & Tools
{: #agent-frameworks-and-tools}

- [LangChain](https://www.langchain.com/) — Agent development framework
- [LangGraph](https://langchain-ai.github.io/langgraph/) — Stateful agent orchestration
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Agent interoperability standard
