---

copyright:
  years: 2026
lastupdated: "2026-11-04"

keywords: insurance, AI architecture, agentic AI, underwriting, claims, policy servicing, Red Hat AI, watsonx, governance, constitutional AI

subcollection: pattern-ibm-insurance-ai-architecture

---

{{site.data.keyword.attribute-definition-list}}

# Building an insurance architecture for underwriting, claims, and policy service platform on IBM Cloud and Red Hat AI
{: #white-paper}

Insurance workflows such as underwriting, claims, and policy servicing are document-heavy, judgment-intensive, and tightly regulated. Generative and agentic AI can accelerate them only if every decision stays safe, explainable, and auditable. This white paper presents a reference architecture that builds governance and human oversight into the design from the start, following a "constitutional AI" approach.
{: shortdesc}

## Executive summary
{: #executive-summary}

The insurance value chain (distribution, underwriting, policy servicing, claims, and reinsurance) remains one of the most document-heavy, judgment-intensive, and tightly regulated processes in financial services. Decisions hinge on unstructured evidence, such as submissions, policy wordings, medical reports, and loss adjuster notes. These decisions must be defensible to regulators, auditors, and customers. Generative and agentic AI can compress cycle times and dramatically increase straight-through processing, but only if every decision remains safe, explainable, and auditable.

This pattern describes a reference architecture that places Red Hat AI on IBM Cloud at the center as a shared, governed reasoning engine. Several layers surround the engine and span customer engagement, agentic orchestration, enterprise knowledge, core-system integration, the data fabric, governance, and human oversight. The design treats governance and human control as first-class, cross-cutting concerns rather than afterthoughts. This is the essence of a "constitutional AI" approach, in which the system operates within explicit, enforced boundaries.

## Problem statement
{: #problem-statement}

Carriers are caught between rising cost-to-serve and rising customer expectations. Five structural pressures define the problem that this pattern addresses:

- **Manual, sequential processing.** Underwriting and claims still rely on human triage of unstructured evidence and repeated hand-offs across teams, which lengthens cycle times and inflates loss-adjustment expense.

- **Fragmented data and siloed core systems.** Policy administration, claims, and billing typically live in separate platforms (for example, Guidewire, SAP, or mainframe systems). Critical context is locked in documents that traditional integration cannot reason over.

- **Brittle first-generation automation.** Rules engines, RPA, and scripted chatbots break on edge cases, cannot explain themselves, and do not generalize across the value chain.

- **Escalating fraud and leakage.** Sophisticated, organized fraud outpaces static rules, while genuine claims are delayed by blunt controls.

- **Intensifying regulatory scrutiny.** Frameworks such as the EU AI Act, NAIC model bulletins on AI, GDPR, Solvency II, IFRS 17, and DORA raise the bar for fairness, explainability, data lineage, and operational resilience in automated decisioning.

## Objective of the pattern
{: #objective-of-the-pattern}

The objective is to define a vendor-aligned, layered, and reusable architecture pattern that enterprise teams can adopt to operationalize agentic AI across insurance, with governance and human oversight built in from day one. The pattern aims to:

1. Establish Red Hat AI on IBM Cloud as a single, governed reasoning engine that specialized agents share across underwriting, claims, fraud, and policy servicing.

2. Provide a clear separation of concerns across seven conceptual layers so that engagement, orchestration, knowledge, integration, data, governance, and human oversight can each evolve independently.

3. Embed safety, explainability, and compliance as cross-cutting controls rather than bolt-on reviews, which is a constitutional AI posture.

4. Connect AI to existing systems of record through event-driven integration and packaged connectors, avoiding rip-and-replace.

5. Define measurable, KPI-anchored outcomes that justify investment and guide implementation sequencing.

## Target audience
{: #target-audience}

This pattern is written for the stakeholders who design, approve, and govern AI-enabled insurance platforms:

- **Enterprise and solution architects** who design the target-state platform and integration approach.

- **CIOs, CTOs, and Chief Data and Analytics Officers** who set AI strategy and platform standards.

- **Heads of Underwriting, Claims, and Servicing** who are accountable for cycle time, automation ratio, and customer experience.

- **Chief Risk and Compliance Officers and AI governance leads** who are responsible for model risk, fairness, explainability, and regulatory alignment.

- **Data, platform, and MLOps engineering teams** who build and operate the data fabric, pipelines, and model lifecycle.

- **IBM and partner solutioning teams** who shape client proposals and delivery roadmaps.

## Architecture overview
{: #architecture-overview}

The architecture is organized as seven layers:

- Five functional layers (1-5: Engagement, Agentic AI Orchestration, Insurance Knowledge, Integration, and Data Intelligence) that handle the flow of work from top to bottom.
- Two cross-cutting layers (6-7: Governance and Security, and Human Oversight) that apply to every functional layer.

The Red Hat AI on IBM Cloud reasoning engine is not a separate layer. It is a shared core service that all functional layers consume and that the orchestration layer surfaces, where the specialized agents invoke it.

- **Layer 1: Engagement.** Natural-language channels for customers, brokers, and adjusters, exposed through managed APIs behind a secure prompt gateway with guardrails and data-loss protection.

- **Layer 2: Agentic AI Orchestration.** Specialized agents for each function (Underwriting, Claims, Fraud, and Policy Service), coordinated through LangChain, LangGraph, and the watsonx Orchestrate control plane, all reasoning on the shared Red Hat AI engine.

- **Layer 3: Insurance Knowledge.** Enterprise LLM memory and retrieval (RAG) over policies, contracts, wordings, and endorsements, backed by a vector database.

- **Layer 4: Integration (event-driven).** Event streaming, any-to-any transformation, and packaged connectors that link AI to core policy, claims, and billing systems.

- **Layer 5: Data Intelligence.** A unified, governed data fabric with pipelines, ML lifecycle management, and data observability.

- **Layer 6: Governance and Security (cross-cutting).** Model safety, explainability, bias and compliance monitoring, lineage, metadata, and security controls.

- **Layer 7: Human Oversight (cross-cutting).** Approval checkpoints and a human-review portal for high-risk and regulatory decisions.

## Proposed IBM Cloud and software components
{: #proposed-ibm-cloud-and-software-components}

The following table maps each architecture layer to its primary capability and to the IBM Cloud and partner software that realizes it. Component choices are indicative. You can substitute equivalents to fit the existing estate of your enterprise.

| Layer or concern | Capability | IBM Cloud and software components |
|---|---|---|
| Reasoning engine | Shared, governed LLM inference and tuning | Red Hat AI Inference on IBM Cloud with RHEL AI, the open Granite model family, and InstructLab. Companion: IBM watsonx (AI studio, embeddings, prompt engineering, model lifecycle) |
| (1) Engagement | Natural-language channels and secure prompt gateway | IBM API Connect; IBM App Connect; web, mobile, and voice channels; IBM Granite Guardian safety models for prompt-injection and jailbreak detection and PII and DLP filtering |
| (2) Agentic orchestration | Function-specific agents and multi-agent coordination | IBM watsonx Orchestrate as the supported control plane (supervisor workflows, human-approval steps); LangChain and LangGraph as the agent-build framework, wrapped as Orchestrate skills and tools; MCP and A2A protocols |
| (3) Insurance knowledge | Enterprise memory and retrieval (RAG) | IBM watsonx.data with integrated Milvus vector database; watsonx embeddings and semantic search; document and clause store |
| (4) Integration (EDA) | Event-driven connectivity to core systems | IBM Event Streams (Apache Kafka); IBM webMethods Hybrid Integration and IBM App Connect (any-to-any transformation); IBM MQ; IBM API Connect; Guidewire, SAP, and other core-system connectors |
| (5) Data intelligence | Unified data fabric, pipelines, and ML lifecycle | IBM watsonx.data lakehouse; IBM DataStage (data integration); IBM Knowledge Catalog; IBM watsonx (model lifecycle). Optional third-party ecosystem: Databricks and Delta Live Tables, dbt, MLflow, and Elementary (data observability) |
| (6) Governance and security | Model safety, explainability, compliance, and lineage | IBM watsonx.governance, one integrated solution that bundles AI Factsheets (model inventory and documentation), Watson OpenScale (fairness, bias, drift, quality, and explainability), and the OpenPages-based governance console (model risk governance), with foundation-model risk evaluation against the AI Risk Atlas; IBM Granite Guardian (run-time guardrails); IBM Guardium AI Security (part of IBM Guardium Data Security Center); IBM Knowledge Catalog; IBM Cloud IAM, Key Protect, Secrets Manager, and Security and Compliance Center |
| (7) Human oversight | Approval checkpoints, human review, and deterministic fallback | IBM Cloud Pak for Business Automation (Business Automation Workflow, Operational Decision Manager and decision services, Business Automation Document Processing); watsonx Orchestrate human-in-the-loop approvals; review portal |
{: caption="Seven-layer architecture pattern with IBM Cloud and Red Hat AI components" caption-side="bottom"}

## Architecture diagram
{: #architecture-diagram}

The diagram presents the seven layers and the central Red Hat AI reasoning engine. Functional layers 1-5 flow from top to bottom. Layers 6 and 7 are cross-cutting and apply to every functional layer.

![Seven-layer IBM Cloud and Red Hat AI insurance architecture pattern with central reasoning engine and targeted business outcomes.](images/Insurance_Architecture_Diagram.png){: caption="Seven-layer intelligent insurance architecture pattern on IBM Cloud" caption-side="bottom"}

## Seven-stage architecture pipeline
{: #end-to-end-pipeline-7-stage-architecture}

The following walkthrough traces a request, for example a new claim or an underwriting submission, through the seven layers. It shows how reasoning, knowledge, integration, and control combine.

### Stage 1: Engagement
{: #stage-1-engagement}

A customer, broker, or adjuster interacts in natural language through web, mobile, voice, or partner channels. Requests enter through IBM API Connect and pass a secure prompt gateway that authenticates the caller, applies rate limits, strips or tokenizes PII, and runs prompt-injection and content guardrails (IBM Granite Guardian) before any text reaches a model. This process establishes a controlled, auditable boundary between the outside world and the reasoning engine.

### Stage 2: Agentic AI orchestration
{: #stage-2-agentic-ai-orchestration}

A supervisor pattern routes the request to the appropriate specialized agent: Underwriting, Claims, Fraud, or Policy Service. IBM watsonx Orchestrate is the central agent plane and the supported control plane. It defines the supervised workflows, routing, and human-in-the-loop approval gates, and it integrates with Red Hat AI. You can build agent logic with LangChain and LangGraph and wrap it as Orchestrate skills and tools, which gives teams open frameworks for stateful reasoning under an enterprise-governed plane. Each agent decomposes the task into steps, calls tools and sub-agents (by using MCP and A2A interoperability), and reasons on the shared Red Hat AI on IBM Cloud engine. Because all agents draw on the same governed inference service, behavior, safety policy, and observability stay consistent across the value chain.

### Stage 3: Insurance knowledge and retrieval
{: #stage-3-insurance-knowledge-and-retrieval}

To ground reasoning in fact, agents retrieve relevant policy wordings, endorsements, contracts, and prior decisions from the knowledge layer. Documents are chunked, embedded (watsonx embeddings), and indexed in the Milvus vector database that is integrated into IBM watsonx.data. You provision the database through the watsonx.data console and its built-in Milvus connector, so the supported Milvus version tracks the platform rather than being pinned in the design. Results are surfaced through semantic search. Retrieval-augmented generation (RAG) keeps responses anchored to authoritative, governed content rather than model memory. IBM Granite Guardian can also validate groundedness to flag answers that the retrieved context does not support, which is essential for explainability and accuracy in regulated decisions.

### Stage 4: Integration with core systems
{: #stage-4-integration-with-core-systems}

Agents read from and write to systems of record through an event-driven integration layer:

- IBM Event Streams (Apache Kafka) carries business events (FNOL received, risk re-rated, payment authorized) to and from policy, claims, and billing platforms.
- IBM webMethods Hybrid Integration and IBM App Connect perform any-to-any transformation.
- IBM MQ provides assured messaging.
- Packaged Guidewire and SAP connectors handle core-system semantics.

Event-driven design decouples AI from the core systems. This design enables near-real-time orchestration without tight, fragile point-to-point coupling.

### Stage 5: Data intelligence
{: #stage-5-data-intelligence}

Underneath, a unified data fabric on IBM watsonx.data consolidates structured and unstructured insurance data. IBM DataStage provides data integration, and IBM Knowledge Catalog provides cataloging and governance. Red Hat AI manages the model lifecycle. If a client already runs a third-party data estate, ecosystem tools plug in at this layer so that the intelligence feeding agents and models stays trustworthy and monitored:

- Databricks and Delta Live Tables, and dbt (a SQL-based, version-controlled transformation tool with built-in data tests), for pipelines
- MLflow for experiment tracking
- Elementary for data observability (freshness, volume, and quality tests)

### Stage 6: Governance and security
{: #stage-6-governance-and-security}

Every model interaction is governed. IBM watsonx.governance is a single integrated solution that bundles the following components:

- AI Factsheets, a model inventory and documentation of each use case and model.
- Watson OpenScale, which provides run-time monitoring of fairness, bias, drift, quality, and explainability by using techniques such as SHAP and LIME.
- An OpenPages-based governance console for model risk governance, control evidence, and workflow.

IBM watsonx.governance also evaluates foundation-model risk against the AI Risk Atlas (risk dimensions such as prompt injection, toxicity, and hallucination).

Other IBM components complete the layer:

- IBM Granite Guardian enforces run-time guardrails on inputs, outputs, and agent tool calls.
- IBM Guardium AI Security (part of IBM Guardium Data Security Center) secures the AI deployments and surfaces shadow-AI and policy-violation risks.
- IBM Knowledge Catalog maintains lineage, glossary, domains, and metadata tagging.

This layer is where the "constitutional" boundaries are defined, measured, and enforced.

### Stage 7: Human oversight
{: #stage-7-human-oversight}

High-risk and regulatory decisions are routed to human reviewers before they take effect. Such decisions include large or contentious underwriting calls, complex or high-value claims, and reinsurance payouts. IBM Cloud Pak for Business Automation provides the workflow, decision, and document-processing engine, and watsonx Orchestrate can pause an agent flow to request human approval.

For resilience, IBM Operational Decision Manager (decision services within Cloud Pak for Business Automation) runs deterministic business rules as a fallback when a decision awaits human approval or when model health degrades below thresholds that are defined in Watson OpenScale monitors. This fallback keeps the process safe and predictable, even during a model outage.

The architecture targets an 8-10% human-override ratio. This ratio provides enough oversight to satisfy regulators and manage tail risk, without eroding the automation gains that the other layers deliver.

## Key considerations
{: #key-considerations}

### Model strategy and tuning
{: #model-strategy-and-tuning}

Favor smaller, governed open models (for example, the Granite family) that are tuned for insurance language with InstructLab over very large general models. This approach controls cost, latency, and risk.

### Agent design and orchestration
{: #agent-design-and-orchestration}

Keep agents narrow and tool-using rather than monolithic. Use LangGraph for explicit, inspectable state machines, and use watsonx Orchestrate as the enterprise control plane for discovery, governance, and human-approval steps. Define clear tool contracts and guardrails so that an agent cannot take a consequential action outside its mandate.

### Grounding and accuracy
{: #grounding-and-accuracy}

Anchor every consequential answer in retrieved, governed content (RAG), and require citations to source documents. Treat hallucination as a measured risk dimension, not a vague concern, and gate deployment on acceptable scores.

### Integration and change isolation
{: #integration-and-change-isolation}

Prefer event-driven integration and packaged connectors so that the AI layer evolves independently of core systems. Version events and contracts, and design for idempotency and replay.

### Data quality and observability
{: #data-quality-and-observability}

Poor input data undermines even the best models. Enforce data tests and observability (Elementary), and treat data lineage in IBM Knowledge Catalog as a compliance artifact, not just engineering hygiene.

### Human-in-the-loop calibration
{: #human-in-the-loop-calibration}

Set override thresholds by decision risk, not uniformly. Monitor the override rate as a live signal. A rate that climbs well above the 8-10% target indicates model or data drift. A rate near zero on high-risk decisions might indicate insufficient scrutiny.

## Security, compliance, and responsible AI
{: #security-compliance-and-responsible-ai}

### Defense in depth and zero trust
{: #defence-in-depth-and-zero-trust}

Apply least-privilege access through IBM Cloud IAM, encrypt data in transit and at rest with customer-managed keys (IBM Key Protect), store credentials in Secrets Manager, and keep traffic on private endpoints within a VPC. Route all inbound and outbound traffic for API Connect, Event Streams, watsonx.data, and Red Hat AI inference through IBM Cloud VPC private endpoints, so that no service call traverses the public internet. Use the IBM Cloud Security and Compliance Center to manage and evidence compliance posture continuously. Segment environments, and log every access and model call for audit.

### LLM-specific threats
{: #llm-specific-threats}

Treat the prompt gateway as a security control plane. Defend against prompt injection, jailbreaking, sensitive-data leakage, and insecure tool use (aligned to the OWASP Top 10 for LLM applications). IBM Granite Guardian (input, output, and agent function-call screening) and the Red Hat AI Guardrails orchestration framework provide concrete, model-level enforcement. Validate and sanitize both inputs and tool outputs, constrain agent actions with allow-lists, and red-team agents before and during production.

Granite Guardian screens the following risk dimensions at the gateway and in RAG and agent flows:

- Prompt injection and jailbreak attempts
- Harmful or unethical content (for example, harm, social bias, profanity, violence, and sexual content)
- Hallucination and groundedness, which identify answers that the retrieved context does not support
- Context relevance and answer relevance for RAG responses
- Function-calling errors in agentic tool use

### Responsible and constitutional AI
{: #responsible-and-constitutional-ai}

Use IBM watsonx.governance to operationalize responsible AI as one integrated solution. Maintain AI Factsheets for every use case and model, evaluate models against the AI Risk Atlas, and continuously monitor fairness, bias, drift, and explainability with Watson OpenScale through the OpenPages-based governance console. Define explicit behavioral boundaries (the "constitution"), and enforce them at run time through Granite Guardian guardrails and human approval gates, so that the system stays within policy by design.

### Additional capabilities to consider
{: #good-to-have-capabilities}

This white paper doesn't cover the following capabilities, but consider them in your design:

- **MLOps and LLMOps automation.** CI/CD for prompts, agents, and models with automated evaluation gates before promotion.

- **End-to-end observability.** Distributed tracing of agent and tool calls (for example, OpenTelemetry GenAI conventions) that feeds into IBM Cloud Logs and Instana for latency, cost, and quality.

- **Resilience and disaster recovery.** Multizone deployment, graceful degradation to deterministic rules when models are unavailable, and tested recovery objectives.

- **Synthetic data and evaluation harness.** Curated test sets and adversarial cases to benchmark agents against insurance scenarios over time.

- **Feedback loops.** Capture of adjuster and underwriter corrections to drive continual improvement (for example, with InstructLab) under governance.

- **Sustainability.** Right-sized models and efficient serving to manage energy cost and carbon footprint.

## References and further reading
{: #references-and-further-reading}

The following sources were used to verify current product capabilities and are recommended for deeper reading. Always confirm against the latest official documentation, because cloud services evolve rapidly.

### Red Hat AI platform
{: #red-hat-ai-platform}

- [Red Hat AI on IBM Cloud](https://www.ibm.com/products/redhat-ai){: external}: RHEL AI, OpenShift AI, InstructLab, and Inference services
- [Red Hat AI InstructLab on IBM Cloud](https://www.redhat.com/en/products/ai/instructlab-on-ibm-cloud){: external}: Model customization and tuning
- [Red Hat OpenShift AI](https://www.redhat.com/en/products/ai/openshift-ai){: external}: Enterprise AI platform

### IBM watsonx platform
{: #ibm-watsonx-platform}

- [IBM watsonx.ai](https://www.ibm.com/products/watsonx-ai){: external}: AI studio and model lifecycle management
- [Governing AI assets with watsonx.governance](https://www.ibm.com/docs/en/watsonx/saas?topic=governing-ai){: external}: Documentation
- [IBM watsonx Orchestrate](https://www.ibm.com/products/watsonx-orchestrate){: external}: AI orchestration and automation
- [IBM watsonx.data](https://www.ibm.com/products/watsonx-data){: external}: Data lakehouse platform

### IBM Granite models and guardrails
{: #ibm-granite-models-and-guardrails}

- [IBM Granite Guardian](https://www.ibm.com/granite/docs/models/guardian/){: external}: Safety and guardrail models
- [IBM Granite models](https://www.ibm.com/granite){: external}: Open foundation models

### Integration and automation
{: #integration-and-automation}

- [IBM Cloud Pak for Business Automation](https://www.ibm.com/products/business-automation-workflow){: external}: Workflow and decision automation
- [Connecting watsonx Orchestrate to Cloud Pak for Business Automation](https://www.ibm.com/docs/en/watsonx/watson-orchestrate/current?topic=apps-cloud-pak-business-automation-as-service){: external}: Integration documentation
- [IBM webMethods Hybrid Integration](https://www.ibm.com/solutions/ipaas){: external}: iPaaS and integration portfolio
- [IBM API Connect](https://www.ibm.com/products/api-connect){: external}: API management
- [IBM Event Streams](https://www.ibm.com/products/event-streams){: external}: Apache Kafka service

### Security and governance
{: #security-and-governance}

- [IBM Guardium Data Security Center](https://www.ibm.com/products/guardium-data-security-center){: external}: Data security and AI security
- [IBM Cloud Security and Compliance Center](https://www.ibm.com/products/security-compliance-center){: external}: Compliance management
- [IBM Cloud IAM](/docs/account?topic=account-iamoverview): Identity and access management
- [IBM Key Protect](https://www.ibm.com/products/key-protect){: external}: Key management service

### Industry standards and frameworks
{: #industry-standards-and-frameworks}

- [EU AI Act](https://artificialintelligenceact.eu/){: external}: European Union AI regulation
- [NAIC Model Bulletin on AI](https://content.naic.org/article/naic-adopts-model-bulletin-use-artificial-intelligence-systems-insurers){: external}: US insurance AI guidance
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/){: external}: LLM security risks
- [GDPR](https://gdpr.eu/){: external}: General Data Protection Regulation
- [DORA](https://www.digital-operational-resilience-act.com/){: external}: Digital Operational Resilience Act
