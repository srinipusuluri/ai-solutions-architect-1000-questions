# AI Solutions Architect — 1000 Interview Questions

**Target roles:** AI Solutions Architect, Principal AI Architect, Applied AI Architect, Forward Deployed Architect
**Target companies:** Microsoft, Amazon (AWS), OpenAI, Anthropic, Salesforce, Google (Cloud/DeepMind)

<!-- toc -->
<a id="contents"></a>

## Table of Contents — Question Count by Section

Every question has a simple-English **Answer** right below it. Click a topic to jump to it.

| Section | Topic | Range | Count |
|---|---|---|---|
| 1 | [Enterprise Architecture](#section-1) | 1–100 | 100 |
| 2 | [Claude](#section-2) | 101–190 | 90 |
| 3 | [GPT / Multi-Model](#section-3) | 191–260 | 70 |
| 4 | [RAG](#section-4) | 261–380 | 120 |
| 5 | [Agents](#section-5) | 381–490 | 110 |
| 6 | [APIs & Integration](#section-6) | 491–570 | 80 |
| 7 | [Security](#section-7) | 571–660 | 90 |
| 8 | [Cost Optimization](#section-8) | 661–740 | 80 |
| 9 | [Cloud & Infrastructure](#section-9) | 741–820 | 80 |
| 10 | [Design Patterns](#section-10) | 821–900 | 80 |
| 11 | [Whiteboard / System Design](#section-11) | 901–960 | 60 |
| 12 | [Company-Specific & Behavioral](#section-12) | 961–1000 | 40 |
| | **Total** | | **1000** |

**Appendices:** [A — Answer Frameworks](#appendix-a) · [B — Suggested Study Order](#appendix-b)

---
<!-- /toc -->

## How to use this bank

- **Foundational** questions are screen/recruiter-tech-screen level. Expect 2–4 minute answers.
- **Intermediate** questions are hiring-manager loop level. Expect a structured answer with trade-offs.
- **Advanced / Scenario** questions are panel and bar-raiser level. Expect a whiteboard, a diagram, or a decision framework.
- Tags like `[AWS]`, `[MSFT]`, `[ANTH]`, `[OAI]`, `[SFDC]`, `[GOOG]` mark questions weighted toward that company's loop style.
- For every scenario question, answer in this order: **clarify constraints → propose architecture → name the trade-off you accepted → state how you'd measure it.**

---

<a id="section-1"></a>

## Section 1 — Enterprise Architecture (Q1–Q100)

### 1.1 Foundational (Q1–Q30)

**Q1.** Define the difference between an AI reference architecture and an AI implementation architecture.

<!-- answer -->
> **Answer:**
>
> - A **reference architecture** is a reusable template: the standard building blocks, patterns, and rules for AI systems in a company (for example "every RAG app uses the gateway, the shared search service, and the eval service").
> - An **implementation architecture** is the specific design for one real system: exact services, versions, data sources, sizes, and settings.
>
> Think of it as a house style guide vs. the blueprint for one particular house.

**Q2.** What are the layers of a typical enterprise LLM platform, from data to user experience?

<!-- answer -->
> **Answer:** From bottom to top:
>
> 1. **Data layer:** source systems, data pipelines, document stores.
> 2. **Knowledge layer:** chunking, embeddings, vector/keyword indexes.
> 3. **Model layer:** model providers, AI gateway, routing.
> 4. **Orchestration layer:** prompts, RAG flows, agents, tools.
> 5. **Safety and governance:** guardrails, access control, audit.
> 6. **Experience layer:** chat UI, APIs, plugins in apps (Teams, Slack).
>
> Across all of them: observability, evaluation, security, and cost management.

**Q3.** What is the difference between an AI Center of Excellence and an AI platform team?

<!-- answer -->
> **Answer:**
>
> - **AI Center of Excellence (CoE):** a small group of experts that sets standards, shares best practices, trains people, and advises teams. It guides.
> - **AI platform team:** an engineering team that **builds and runs** shared tools and services (gateway, RAG service, eval tools). It builds.
>
> Many companies have both: the CoE decides "how we should do AI," and the platform team makes it easy to do it that way.

**Q4.** Explain the build-vs-buy decision for an enterprise LLM gateway.

<!-- answer -->
> **Answer:** **Buy (or open source)** when you need common features quickly — routing, keys, logging, rate limits, caching — and your team is small.
>
> **Build** when you have special needs: strict internal security rules, deep integration with your own identity and billing systems, or very high scale where a product does not fit.
>
> Common answer: start with an open-source or bought gateway and extend it with your own policies and cost tracking. Compare 3-year total cost, not just license price.

**Q5.** What is a capability map, and how would you build one for enterprise AI?

<!-- answer -->
> **Answer:** A capability map is a picture of **what the business needs to be able to do**, not which tools it uses.
>
> For enterprise AI:
>
> 1. List capabilities: document understanding, search, summarization, conversation, agents/automation, prediction, governance, evaluation.
> 2. For each, mark current maturity (none, pilot, production).
> 3. Map which use cases need each capability.
> 4. Highlight gaps and shared capabilities to build once.
>
> It helps decide what to build first and avoid duplicate work.

**Q6.** Which enterprise architecture framework (TOGAF, Zachman, ArchiMate) maps best to AI systems, and why?

<!-- answer -->
> **Answer:**
>
> - **TOGAF:** a method for planning and governing architecture (phases, governance). Good for the overall process.
> - **Zachman:** a classification grid (what, how, where, who, when, why). Good for completeness checks.
> - **ArchiMate:** a modeling language for diagrams.
>
> For AI, **TOGAF + ArchiMate** usually fits best: TOGAF for governance and roadmap, ArchiMate to draw AI components (models, data, agents) and how they connect. None of them has AI-specific parts, so add AI items like models, prompts, eval, and guardrails yourself.

**Q7.** What does "AI landing zone" mean in a cloud context?

<!-- answer -->
> **Answer:** An **AI landing zone** is a ready-made, secure cloud setup where teams can start building AI safely. It includes:
>
> - Accounts/subscriptions structure.
> - Networking (private endpoints, no public internet access).
> - Identity and access roles.
> - Approved AI services and models.
> - Guardrails: policies, logging, monitoring, cost controls.
>
> Teams get a safe "landing spot" instead of each setting up their own.

**Q8.** Define the boundary between an application team's responsibility and the AI platform team's responsibility.

<!-- answer -->
> **Answer:**
>
> - **AI platform team owns:** the gateway, model access, shared RAG and evaluation services, security controls, monitoring tools, and platform uptime.
> - **Application team owns:** the use case, prompts, business logic, UI, their test data, quality of their feature, and how users are supported.
>
> Rule: the platform owns "how AI is accessed safely"; the app team owns "what the AI does for users."

**Q9.** What is the difference between horizontal AI capabilities and vertical AI use cases?

<!-- answer -->
> **Answer:**
>
> - **Horizontal capabilities:** shared tools many teams can use — for example search over documents, summarization, a chat assistant, the AI gateway.
> - **Vertical use cases:** solutions for one business area — for example claims processing in insurance, or contract review in legal.
>
> Build horizontal capabilities once, then reuse them to build many vertical use cases faster.

**Q10.** Explain model lifecycle management in enterprise terms.

<!-- answer -->
> **Answer:** Model lifecycle management means managing a model from start to retirement:
>
> 1. **Select/approve** — test and approve the model.
> 2. **Deploy** — make it available with a pinned version.
> 3. **Monitor** — quality, cost, safety, drift.
> 4. **Update** — test new versions before switching.
> 5. **Retire** — move users off old versions before the provider removes them.
>
> All with records of who approved what and when.

**Q11.** What is a golden path in platform engineering, and what would an AI golden path include?

<!-- answer -->
> **Answer:** A **golden path** is the easy, recommended, pre-approved way to build something — with templates and tools that already follow the rules.
>
> An AI golden path might include:
>
> - A project template with gateway access, logging, and auth already set up.
> - Standard RAG and agent building blocks.
> - Prompt registry and eval tests in CI.
> - Guardrails and PII redaction on by default.
> - One-click deployment and dashboards.
>
> Teams that follow it get fast approval.

**Q12.** Describe the role of an API façade in front of multiple model providers.

<!-- answer -->
> **Answer:** An API façade is one simple, stable API that sits in front of many model providers. Apps call the façade, not the providers directly.
>
> It:
>
> - Hides differences between provider APIs.
> - Lets you switch or add providers without changing apps.
> - Adds shared features: auth, logging, rate limits, cost tracking, failover.
>
> It is a key part of an AI gateway.

**Q13.** What is the difference between an inference workload and a training workload from an architecture standpoint?

<!-- answer -->
> **Answer:**
>
> - **Inference** (using a model): runs all the time, must be fast and highly available, scales with user traffic, cost per request.
> - **Training** (building/fine-tuning a model): runs in big batch jobs, needs lots of GPUs for hours or days, latency does not matter, needs large datasets and experiment tracking.
>
> So inference needs autoscaling and reliability; training needs batch scheduling, big compute, and data pipelines.

**Q14.** Explain the distinction between fine-tuning, RAG, and prompt engineering as architectural choices.

<!-- answer -->
> **Answer:**
>
> - **Prompt engineering:** change the instructions. Cheapest and fastest. Try first.
> - **RAG:** give the model your own documents at question time. Use when the model needs private or fresh facts and you need citations.
> - **Fine-tuning:** train the model further on examples. Use for consistent style, format, or narrow tasks that prompting cannot fix. Costly to maintain, and not good for facts that change.
>
> Architecturally: prompting needs a prompt registry; RAG needs a data pipeline and index; fine-tuning needs training data, training jobs, and model hosting.

**Q15.** What is a system of record vs. a system of intelligence vs. a system of engagement?

<!-- answer -->
> **Answer:**
>
> - **System of record:** where official data lives (ERP, CRM, HR system).
> - **System of engagement:** where people interact (apps, portals, chat, email).
> - **System of intelligence:** the layer that analyzes data and gives insights or decisions (analytics, AI models, recommendations).
>
> AI usually sits in the system of intelligence, reads from systems of record, and shows results in systems of engagement.

**Q16.** What non-functional requirements matter most for a customer-facing LLM application?

<!-- answer -->
> **Answer:**
>
> - **Latency:** fast first response (streaming).
> - **Availability:** works even when a provider has problems.
> - **Safety:** no harmful or wrong content; guardrails.
> - **Privacy and security:** protect customer data.
> - **Accuracy/groundedness:** answers are correct and cited.
> - **Cost per conversation:** affordable at scale.
> - **Scalability:** handles traffic spikes.
> - **Observability:** you can see and fix problems.

**Q17.** Define tenancy models for enterprise AI: shared, siloed, pooled, bridge.

<!-- answer -->
> **Answer:**
>
> - **Shared:** all tenants use the same resources and data stores, separated by a tenant ID. Cheapest, weakest isolation.
> - **Siloed:** each tenant has its own resources. Strongest isolation, most costly.
> - **Pooled:** a mix — tenants share pools of resources (for example shared compute) but some parts are separate.
> - **Bridge:** some layers shared (like the app), others siloed (like the database per tenant).
>
> Pick based on security needs, cost, and tenant size.

**Q18.** What is the difference between logical and physical data isolation in an AI platform?

<!-- answer -->
> **Answer:**
>
> - **Logical isolation:** data shares the same database or index but is separated by rules (tenant IDs, filters, access policies). Cheaper, but a bug can leak data.
> - **Physical isolation:** data is in separate databases, indexes, accounts, or even servers. Stronger and easier to prove to auditors, but costs more.
>
> Use physical isolation for highly sensitive or regulated tenants.

**Q19.** Explain the concept of a "model registry" and what belongs in it.

<!-- answer -->
> **Answer:** A model registry is a catalog of all models the company uses or has built.
>
> It contains:
>
> - Model name, provider, and version.
> - Owner and approved uses.
> - Evaluation results and approval status.
> - Risk level and data allowed.
> - Deployment locations and status (active, deprecated).
> - Links to documentation (model cards) and training data (for your own models).

**Q20.** What does "human-in-the-loop" mean architecturally, not just conceptually?

<!-- answer -->
> **Answer:** Architecturally, it means the system has **real points where a human must act** before the flow continues:
>
> - A queue or task where items wait for review.
> - A UI showing what the AI proposes and why.
> - The workflow pauses (saved state) until approve/reject/edit.
> - Rules that decide which items need review (by risk or confidence).
> - Logs of who approved what.
> - Timeouts and escalation if no one acts.

**Q21.** What is an AI capability maturity model and what are its typical stages?

<!-- answer -->
> **Answer:** Typical stages:
>
> 1. **Exploring:** experiments, no rules.
> 2. **Piloting:** a few pilots, basic guidelines.
> 3. **Operational:** some use cases in production, shared platform starting, governance in place.
> 4. **Scaling:** many use cases, self-service platform, metrics, and cost control.
> 5. **Transforming:** AI built into core processes and products; continuous improvement.
>
> It helps a company see where it is and what to work on next.

**Q22.** Describe the difference between batch, near-real-time, and interactive AI workloads.

<!-- answer -->
> **Answer:**
>
> - **Batch:** process lots of data at once, results later (nightly document tagging). Cheap, uses batch APIs.
> - **Near-real-time:** results within seconds to minutes (enrich a ticket when created). Uses queues and streams.
> - **Interactive:** a user is waiting (chat). Needs low latency, streaming, and high availability.
>
> Each needs different infrastructure and cost strategies.

**Q23.** What is the role of a feature store in a GenAI-era architecture — is it still relevant?

<!-- answer -->
> **Answer:** A feature store keeps prepared data "features" (for example customer's spend last 30 days) for ML models, both for training and real-time use.
>
> In the GenAI era it is **still relevant** for:
>
> - Traditional ML models that still run (fraud, scoring).
> - Giving LLMs fresh, structured facts about a user or account as context.
>
> But for document knowledge, vector stores and RAG are used instead.

**Q24.** Explain the difference between an orchestration layer and an integration layer.

<!-- answer -->
> **Answer:**
>
> - **Integration layer:** connects systems so data can flow — APIs, connectors, message queues, data mapping (for example getting customer data from SAP).
> - **Orchestration layer:** decides the **order of steps and logic** — which services or AI calls to run, when, and what to do with results (for example: retrieve → call model → check → act).
>
> Integration moves data; orchestration directs the work.

**Q25.** What is a semantic layer and why does it matter for enterprise AI?

<!-- answer -->
> **Answer:** A semantic layer gives business meaning to raw data: clear names and definitions like "Revenue," "Active Customer," and how they are calculated.
>
> For AI it matters because:
>
> - LLMs understand business terms better than raw table names.
> - It makes generated queries correct and consistent.
> - Everyone (and every AI) uses the same definitions.

**Q26.** Define "shadow AI" and what architectural controls reduce it.

<!-- answer -->
> **Answer:** **Shadow AI** is when employees use AI tools that IT has not approved (for example pasting company data into a public chatbot).
>
> Controls that reduce it:
>
> - Provide **good approved tools** so people do not need others.
> - Network and DLP controls that block or warn on unapproved AI sites.
> - An AI gateway that makes approved access easy.
> - Clear policies and training.
> - Discovery tools that find unapproved AI usage.

**Q27.** What is the difference between an AI use case backlog and an AI roadmap?

<!-- answer -->
> **Answer:**
>
> - **Use case backlog:** a list of ideas and requests, with value and effort scores. It is a "to-do list."
> - **AI roadmap:** a plan over time — which use cases and platform capabilities will be delivered when, with dependencies, resources, and goals.
>
> The backlog feeds the roadmap after prioritization.

**Q28.** Explain the concept of a control plane vs. a data plane for AI services.

<!-- answer -->
> **Answer:**
>
> - **Control plane:** the management side — configuring models, routing rules, prompts, policies, quotas, and deployments. It changes slowly.
> - **Data plane:** the side that handles live requests — sending prompts to models, retrieval, streaming responses. It must be fast and always up.
>
> Keep them separate so the data plane keeps working even if the control plane has problems.

**Q29.** What architectural artifacts do you produce in the first 30 days of an enterprise engagement?

<!-- answer -->
> **Answer:**
>
> - Current-state map: systems, data sources, existing AI tools.
> - Stakeholder map and business goals.
> - Use case list with prioritization.
> - Target reference architecture diagram.
> - Key risks and constraints (security, compliance, data).
> - Architecture decision records (ADRs) for early decisions.
> - A short roadmap with first pilots.

**Q30.** How do you document an AI architecture so it survives your departure?

<!-- answer -->
> **Answer:**
>
> - Write **Architecture Decision Records (ADRs)**: what was decided, why, and the alternatives.
> - Keep clear diagrams at different levels (context, containers, components — the C4 model).
> - Store docs next to the code in Git, so they update together.
> - Document runbooks, data flows, and security controls.
> - Name owners for each part.
> - Keep it short and current, and review it regularly.

### 1.2 Intermediate (Q31–Q70)

**Q31.** How do you decide between a centralized AI platform and federated per-business-unit AI teams?

<!-- answer -->
> **Answer:**
>
> - **Centralized platform:** consistent security, less duplication, lower cost. Can become a bottleneck.
> - **Federated teams:** close to the business and faster for each unit. Risk of duplication and inconsistent controls.
>
> Decide by: company size, how different the business units' needs are, regulation level, and AI maturity. Most companies choose **hybrid**: a central platform with shared controls, plus federated teams that build use cases on top.

**Q32.** Design a governance model for 200 internal AI use cases at different maturity levels.

<!-- answer -->
> **Answer:**
>
> - Classify each use case by **risk tier** (low, medium, high) and **maturity** (idea, pilot, production).
> - Low risk: self-service with automatic checks.
> - Medium: light review.
> - High: full review board, testing, and monitoring.
> - Keep all 200 in a central AI inventory.
> - Re-review when use cases change or move to production.
> - Automate rules with policy-as-code in the platform.

**Q33.** How would you architect a multi-provider model strategy without vendor lock-in becoming multi-vendor chaos?

<!-- answer -->
> **Answer:**
>
> - Use **one AI gateway** so all providers are accessed the same way.
> - Approve a **small list** of providers and models (for example 2–3), not every model.
> - Standard evaluation so models are compared fairly.
> - Keep prompts portable and tested on backup models.
> - Route by use case with clear rules.
> - Central cost and usage tracking.
>
> This gives choice without chaos.

**Q34.** What is your approach to standardizing prompts as reusable enterprise assets?

<!-- answer -->
> **Answer:**
>
> - Store prompts in a **prompt registry** with versions, owners, and descriptions.
> - Build prompts from shared reusable blocks (safety rules, tone, formats).
> - Test every prompt with an eval set.
> - Review changes like code.
> - Share a library of approved prompt templates for common tasks.

**Q35.** How do you architect for model deprecation when a provider sunsets a model with 60 days' notice?

<!-- answer -->
> **Answer:**
>
> - Always know which apps use which model versions (from the gateway).
> - Keep an eval suite ready to test the replacement model quickly.
> - Have tested backup models for each use case.
> - Use the gateway to switch models without app changes.
> - Plan: week 1–2 test; week 3–4 fix prompts; week 5–6 canary and full switch.

**Q36.** Explain how you would introduce an AI gateway into an organization that already has an API gateway.

<!-- answer -->
> **Answer:**
>
> - Do not replace the API gateway — add the AI gateway **behind** it or next to it.
> - The API gateway still handles general API traffic and external access.
> - The AI gateway handles AI-specific needs: token-based limits, model routing, prompt logging, PII redaction, cost tracking.
> - Reuse the same identity system and logging.
> - Move AI traffic to it gradually.

**Q37.** How do you handle conflicting requirements between the security team and the product team on model access?

<!-- answer -->
> **Answer:**
>
> - Write down both sides' needs (security risks vs. product goals).
> - Find options that meet both, for example: allow the model but only through the gateway with PII redaction and logging; use a provider with zero data retention; start with non-sensitive data.
> - Use risk tiers: lower controls for low-risk data.
> - If no agreement, escalate to the governance board with a clear recommendation.

**Q38.** Design the intake and triage process for AI use case requests from the business.

<!-- answer -->
> **Answer:**
>
> 1. A simple intake form: problem, users, data, expected value.
> 2. Automatic risk tiering from the answers.
> 3. Quick triage meeting (weekly): value vs. effort vs. risk.
> 4. Decision: approve, send to self-service, park, or reject — with reasons.
> 5. Track everything in a backlog visible to the business.

**Q39.** How do you architect a system where some workloads must stay on-premises and others can use hosted APIs?

<!-- answer -->
> **Answer:**
>
> - Classify data and workloads by sensitivity.
> - **Sensitive** → on-premises or private models.
> - **Non-sensitive** → hosted APIs.
> - An AI gateway routes requests by data classification.
> - Same APIs and tools for both, so apps don't care where the model runs.
> - Secure private connectivity between on-prem and cloud.

**Q40.** What is your strategy for handling PII across an AI platform that spans multiple jurisdictions?

<!-- answer -->
> **Answer:**
>
> - Find and classify PII at ingestion and at the gateway.
> - Mask or tokenize PII before sending to models.
> - Keep data in its home region (regional deployments).
> - Apply rules per jurisdiction (GDPR, CCPA, etc.).
> - Limit access and log everything.
> - Support deletion requests across all stores.

**Q41.** How would you architect prompt and response logging without creating a compliance liability?

<!-- answer -->
> **Answer:**
>
> - Redact PII and secrets before logging.
> - Keep raw logs only briefly, encrypted, with restricted access.
> - Long-term audit logs store metadata, not full content.
> - Set retention periods per data type and delete automatically.
> - Log who accesses logs.

**Q42.** Describe how you'd structure environments (dev/test/stage/prod) for LLM applications where behavior is non-deterministic.

<!-- answer -->
> **Answer:**
>
> - **Dev:** fast experiments, small test sets, cheap models.
> - **Test:** automated eval suites with fixed datasets.
> - **Stage:** production-like data and models, full eval suite, load tests.
> - **Prod:** pinned model and prompt versions, monitoring, canary releases.
>
> Because outputs vary, test with evaluation scores and thresholds, not exact outputs.

**Q43.** How do you version a prompt, a model, and a retrieval index together as one deployable unit?

<!-- answer -->
> **Answer:**
>
> - Create a **release manifest**: code version + prompt version + model version + index version.
> - Store it in Git; deploy it as one unit.
> - Test the combination together.
> - Roll back by switching to the previous manifest.

**Q44.** How would you introduce evaluation gates into an existing enterprise CI/CD pipeline?

<!-- answer -->
> **Answer:**
>
> - Add an "eval" step to the pipeline after unit tests.
> - It runs the test set against the changed prompt/model/retrieval.
> - Compare results with the baseline; fail the build if scores drop beyond a threshold.
> - Show results in the pull request.
> - Run fast evals on every PR and full evals before release.

**Q45.** What does a disaster recovery plan look like for an AI application whose primary dependency is a third-party API?

<!-- answer -->
> **Answer:**
>
> - Second provider or region ready as a backup, with tested prompts.
> - Automatic failover in the gateway.
> - Cached answers and degraded modes (search only).
> - Backups of your own data (indexes, prompts, configs).
> - Clear RTO/RPO goals and regular failover tests.

**Q46.** How do you architect graceful degradation when the model provider is down?

<!-- answer -->
> **Answer:**
>
> - Detect the outage quickly (health checks, circuit breaker).
> - Switch to a backup model or provider.
> - If none: serve cached answers or plain search results.
> - Show a clear message to users.
> - Queue non-urgent work to process later.

**Q47.** Design a chargeback/showback model for AI consumption across business units.

<!-- answer -->
> **Answer:**
>
> - Tag every AI request with business unit and use case at the gateway.
> - Calculate cost per request.
> - **Showback:** monthly reports showing each unit's usage.
> - **Chargeback:** charge units from their budgets.
> - Include shared platform costs fairly (for example by usage share).
> - Budgets and alerts per unit.

**Q48.** How do you handle the architectural implications of a model that improves over time (silent upgrades)?

<!-- answer -->
> **Answer:**
>
> - **Pin model versions** where possible.
> - Run evaluations continuously to detect behavior changes.
> - Log the model version for every response.
> - Treat upgrades as releases: test first, then canary.
> - Monitor quality, cost, and latency after any change.

**Q49.** What is your approach to legacy integration when the target system has only SOAP endpoints?

<!-- answer -->
> **Answer:**
>
> - Build a small **adapter service** that calls SOAP and exposes simple REST/JSON endpoints (or MCP tools).
> - Translate XML to clean JSON with only the needed fields.
> - Handle auth, retries, and errors in the adapter.
> - AI tools call the adapter, never SOAP directly.

**Q50.** How would you architect an AI capability that must work for both internal employees and external customers?

<!-- answer -->
> **Answer:**
>
> - One shared core (models, RAG, tools), but **separate front doors** for employees and customers.
> - Different data access: employees see internal data; customers only public and their own data.
> - Different guardrails, prompts, and tone.
> - Separate authentication (SSO vs. customer login).
> - Separate rate limits and monitoring.

**Q51.** Explain how you'd manage the transition from pilot to production for 12 concurrent AI pilots.

<!-- answer -->
> **Answer:**
>
> - Score each pilot on value, readiness, and risk; pick the best to move forward; stop weak ones.
> - Define a production checklist (security, eval, monitoring, support).
> - Move pilots onto the shared platform.
> - Stagger launches so the team is not overloaded.
> - Assign owners and success metrics.

**Q52.** How do you decide which use cases should be agentic vs. a simple prompt chain?

<!-- answer -->
> **Answer:**
>
> - **Simple prompt chain:** the steps are known and fixed (extract → summarize → format). Cheaper, faster, easier to test.
> - **Agentic:** the steps depend on what is found, many tools are needed, and the path changes per request.
>
> Start with chains; use agents only when the flexibility is truly needed.

**Q53.** Describe your approach to reference architecture reuse across industries.

<!-- answer -->
> **Answer:**
>
> - Keep a **core reference architecture** that is the same across industries (gateway, RAG, eval, security).
> - Add **industry overlays**: compliance rules, data types, and integrations for healthcare, banking, etc.
> - Store patterns in a catalog with examples.
> - Update based on lessons from real projects.

**Q54.** How would you design an architecture review board process specifically for AI systems?

<!-- answer -->
> **Answer:**
>
> - Review board with architecture, security, data, and risk members.
> - AI-specific checklist: data use, model choice, evaluation results, guardrails, human oversight, cost, monitoring.
> - Risk-based: low-risk projects get light or automatic review.
> - Fast cadence (weekly) and clear timelines.
> - Record decisions as ADRs.

**Q55.** What architectural changes are needed when an assistant moves from read-only to write-capable?

<!-- answer -->
> **Answer:**
>
> - Add **authorization checks** for every write action.
> - Add **human approval** for risky actions.
> - Add **idempotency** and rollback plans.
> - Add **audit logs** for all changes.
> - Stronger prompt-injection defenses.
> - Limits on how many changes can be made.
> - More testing, including dry runs.

**Q56.** How do you architect for auditability when the system takes autonomous actions?

<!-- answer -->
> **Answer:**
>
> - Log every action with: who started it, the agent version, inputs, tool calls, results, and approvals.
> - Store logs in tamper-proof storage.
> - Link actions to the triggering request (trace ID).
> - Keep the model version and prompt version used.
> - Provide reports that answer "what did the AI do, and why."

**Q57.** Explain the trade-offs of embedding AI into an existing monolith vs. building a separate AI service.

<!-- answer -->
> **Answer:**
>
> - **Inside the monolith:** quick to start, easy data access, but hard to scale, update, or reuse AI features.
> - **Separate AI service:** independent scaling and deployment, reusable by other apps, clear ownership — but needs APIs and more ops.
>
> Usually choose a **separate AI service** that the monolith calls through an API.

**Q58.** How would you structure a data contract between the AI platform and source systems?

<!-- answer -->
> **Answer:** A data contract defines:
>
> - Which data the source provides (fields, types, formats).
> - How often it updates and how changes are sent.
> - Quality rules (no missing IDs, valid dates).
> - Permissions and classification for each field.
> - Owner and support contacts.
> - Versioning rules for changes.
>
> It is checked automatically so pipeline breaks are found early.

**Q59.** How do you architect for multi-language and multi-region from day one without over-engineering?

<!-- answer -->
> **Answer:**
>
> - Use **multilingual models and embeddings** from the start.
> - Keep text outside code (for translation).
> - Store a region field on data and users.
> - Use a design that can be deployed per region (infrastructure as code).
> - But only deploy to new regions when there is real demand.

**Q60.** What is your approach to managing context window growth as a scaling constraint?

<!-- answer -->
> **Answer:**
>
> - Track context size per request.
> - Retrieve fewer, better chunks.
> - Summarize long histories.
> - Load only needed tools.
> - Use prompt caching for stable parts.
> - Use long-context models only where needed.
> - Set budgets for each part of the context.

**Q61.** How would you architect a solution where the customer refuses to send any data to a third-party API?

<!-- answer -->
> **Answer:**
>
> - Use **self-hosted open models** in the customer's environment (their cloud or data center).
> - Or use a cloud provider's model service inside the customer's own cloud account with private networking, if that counts as "not third party."
> - All data, indexes, and logs stay in their environment.
> - Accept that model quality may be lower; test carefully.

**Q62.** Describe how you'd design an internal developer portal for AI capabilities.

<!-- answer -->
> **Answer:**
>
> - A portal listing all AI services, models, and tools with docs.
> - Self-service: get API keys, create projects from templates.
> - Examples and SDKs.
> - Usage and cost dashboards per team.
> - Guides on security and best practices.
> - Support channels.

**Q63.** How do you handle architectural drift between what was designed and what teams actually built?

<!-- answer -->
> **Answer:**
>
> - Compare the designs with what is running (diagrams vs. real cloud resources and gateway data).
> - Automated checks (policy-as-code) for key rules.
> - Regular architecture reviews.
> - Understand why teams changed things — maybe the design needs updating.
> - Agree on fixes or update the reference architecture.

**Q64.** What is your approach to standardizing observability across heterogeneous AI applications?

<!-- answer -->
> **Answer:**
>
> - Use **OpenTelemetry** everywhere with standard AI fields (model, tokens, cost, latency).
> - Route all model calls through the gateway for consistent logging.
> - Provide a shared SDK.
> - One central dashboard and alert setup.
> - Standard trace IDs across apps.

**Q65.** How would you architect a system where accuracy requirements differ by user segment?

<!-- answer -->
> **Answer:**
>
> - Route by user segment: high-accuracy segments use stronger models, more retrieval, verification steps, or human review.
> - Lower-need segments use faster, cheaper paths.
> - Set different quality targets and monitor them separately.

**Q66.** Explain how you would phase a three-year enterprise AI transformation into architectural milestones.

<!-- answer -->
> **Answer:**
>
> - **Year 1 – Foundation:** governance, AI gateway, first use cases, shared RAG and evaluation.
> - **Year 2 – Scale:** self-service platform, agents, many use cases, integrations.
> - **Year 3 – Transform:** AI built into core processes, automation, continuous improvement.
>
> Each year has measurable milestones and reviews.

**Q67.** How do you architect for the case where the business wants "one assistant for everything"?

<!-- answer -->
> **Answer:**
>
> - Build **one front door** (single assistant UI) that routes requests to **specialized skills or agents** (HR, IT, sales, etc.).
> - A router decides the intent.
> - Each skill has its own data, tools, and owner.
> - This feels like one assistant but stays maintainable.

**Q68.** What is the right architectural response to a business unit that has already bought a competing AI tool?

<!-- answer -->
> **Answer:**
>
> - Understand why they bought it and what it does well.
> - Integrate it into governance: security review, data rules, cost tracking.
> - If it fits, connect it to the platform (SSO, gateway, logging).
> - If it overlaps, plan to converge when the contract ends.
> - Avoid forcing a switch without good reasons.

**Q69.** How would you design the integration between an AI platform and an existing identity provider?

<!-- answer -->
> **Answer:**
>
> - Use **SSO (OIDC/SAML)** for user login.
> - Use the identity provider's **groups** for permissions in retrieval and tools.
> - Use **token exchange** to act as the user in other systems.
> - Sync user and group changes (SCIM).
> - Log all identities in audit logs.

**Q70.** How do you architect knowledge freshness guarantees across dozens of source systems?

<!-- answer -->
> **Answer:**
>
> - Define a freshness target per source.
> - Use change events (webhooks, CDC) where possible; scheduled delta sync elsewhere.
> - Track "last updated" per document.
> - Monitor lag and alert when it exceeds targets.
> - Show document dates in answers.

### 1.3 Advanced / Scenario (Q71–Q100)

**Q71.** `[MSFT]` A global bank wants an enterprise copilot across 40 internal systems. Whiteboard the architecture end to end.

<!-- answer -->
> **Answer:** **Architecture:**
>
> - **Identity:** Entra ID SSO; user identity passed to all systems.
> - **Connectors:** to the 40 systems (Graph for M365, APIs for others) with permissions.
> - **Knowledge:** indexing with permission filters (Azure AI Search).
> - **Models:** Azure OpenAI via an AI gateway with PII redaction and logging.
> - **Orchestration:** copilot agent that uses RAG for documents and tools for live data.
> - **Channels:** Teams and web.
> - **Governance:** audit logs, DLP, Purview labels, regulatory retention.
> - **Regions:** per jurisdiction for data residency.

**Q72.** `[AWS]` Design a multi-account AWS architecture for an AI platform serving 15 business units with strict blast-radius isolation.

<!-- answer -->
> **Answer:**
>
> - Use **AWS Organizations** with separate accounts per business unit (plus dev/prod per unit).
> - A shared **AI platform account** hosts the gateway and shared services; access via PrivateLink.
> - **Service Control Policies** limit regions, services, and allowed models.
> - Central logging and security accounts.
> - Each unit's data stays in its own account — a problem in one account does not affect others.
> - Cost tracking per account.

**Q73.** `[SFDC]` A customer runs Salesforce, SAP, and ServiceNow. Design the AI layer that spans all three without duplicating data.

<!-- answer -->
> **Answer:**
>
> - Do not copy all data into one big store.
> - Build **connectors/tools** that query Salesforce, SAP, and ServiceNow live, as the user.
> - Index only unstructured content (knowledge articles, docs) for RAG.
> - Use a shared ID mapping (customer, order) to join information.
> - The AI layer combines results at answer time.

**Q74.** `[GOOG]` Design an architecture that serves 10M consumer users with sub-second first-token latency across three continents.

<!-- answer -->
> **Answer:**
>
> - Deploy in regions on all three continents; route users to the nearest region.
> - Stream responses; use fast models.
> - Prompt caching and response caching.
> - Keep prompts short.
> - Autoscaling and reserved capacity for peaks.
> - Edge/CDN for static content; keep the AI call path short.

**Q75.** `[ANTH]` A customer wants to move from a single-prompt integration to a multi-agent system. Design the migration architecture.

<!-- answer -->
> **Answer:**
>
> - Step 1: measure the current single prompt with an eval set.
> - Step 2: split the work into steps (chain) and test.
> - Step 3: add an orchestrator with a few specialized agents only where needed.
> - Use structured messages, tracing, and limits.
> - Run old and new side by side; switch when the new version is better.

**Q76.** `[OAI]` A startup grew from 10 to 10,000 enterprise customers in a year. Re-architect their single-tenant deployment.

<!-- answer -->
> **Answer:**
>
> - Move from one deployment per customer to a **multi-tenant** platform with tenant IDs.
> - Keep a siloed option for large or regulated customers.
> - Shared services with per-tenant quotas, isolation, and encryption.
> - Automation for onboarding.
> - Migrate customers gradually.

**Q77.** Your reference architecture was approved but three teams built something else. What do you do architecturally and organizationally?

<!-- answer -->
> **Answer:**
>
> - **Architecturally:** compare what they built with the reference; check if it meets key rules (security, data). Decide what must change and what can stay.
> - **Organizationally:** talk to the teams to understand why. Maybe the reference was missing something or was too hard to use. Improve the reference, make the golden path easier, and set up regular reviews.

**Q78.** A regulator demands you reproduce the exact output a model gave a customer 14 months ago. Design for that requirement.

<!-- answer -->
> **Answer:**
>
> - Log the **full input**: prompt, retrieved documents (or exact versions), tool results, settings, model version, prompt version, and the full output.
> - Store in immutable storage for the required period.
> - Keep old versions of documents and prompts.
> - "Reproduce" means showing exactly what was given and what was returned — not re-running the model.

**Q79.** The CFO says AI spend tripled with no measurable value. Design the architecture changes that make value measurable.

<!-- answer -->
> **Answer:**
>
> - Tag every request with use case and business unit.
> - Track outcome metrics per use case (tickets resolved, hours saved).
> - Calculate cost per outcome.
> - Dashboards linking spend to value.
> - Stop or fix use cases with low value.

**Q80.** Design an architecture that supports both a 99.9% availability SLA and a third-party model provider with no SLA.

<!-- answer -->
> **Answer:**
>
> - Use **multiple providers/regions** with automatic failover.
> - Cache answers and offer degraded modes.
> - Make your own components highly available.
> - In the SLA, define availability as "the service responds" (possibly in degraded mode).

**Q81.** A merger brings in a second company with an entirely different AI stack. Design the 18-month convergence architecture.

<!-- answer -->
> **Answer:**
>
> - **Months 0–3:** inventory both stacks; put a common gateway and identity in front.
> - **Months 3–9:** choose target platform per layer; move new work there.
> - **Months 9–18:** migrate use cases; retire duplicate tools.
> - Keep governance consistent from day one.

**Q82.** Design an AI architecture for an air-gapped defense environment with no internet connectivity.

<!-- answer -->
> **Answer:**
>
> - Self-hosted open models inside the air-gapped network.
> - Local vector database and search.
> - Models and updates brought in through a secure, approved transfer process.
> - Local monitoring and evaluation.
> - Strict access controls and logging.

**Q83.** Your enterprise has 4,000 legacy business rules in a rules engine. Architect the path to an agentic system.

<!-- answer -->
> **Answer:**
>
> - Keep the rules engine for strict decisions.
> - Add AI in steps: first to explain rules and handle exceptions, then let agents call the rules engine as a **tool**.
> - Gradually replace rules only where AI is clearly better, with testing.
> - Keep audit trails.

**Q84.** Design an architecture where the same knowledge base must serve a chatbot, a search UI, and an API for partners.

<!-- answer -->
> **Answer:**
>
> - One **knowledge service** (ingestion, index, retrieval API).
> - Three front ends: chatbot, search UI, partner API.
> - Each front end has its own auth, permissions, and rate limits.
> - Partners see only content allowed for them.

**Q85.** A customer wants AI features but has no data engineering team. Design the minimum viable data architecture.

<!-- answer -->
> **Answer:**
>
> - Use managed services: cloud storage for files and a managed RAG/search service with built-in connectors.
> - Start with 1–2 data sources.
> - Simple scheduled syncs.
> - No custom pipelines at first.
> - Grow as needs grow.

**Q86.** Design the architecture for an AI system whose outputs feed a downstream system that cannot tolerate malformed data.

<!-- answer -->
> **Answer:**
>
> - Use **structured outputs** with a schema.
> - Validate every output in code.
> - Repair or retry on failure.
> - If still invalid, send to a dead-letter queue or human review — never pass bad data downstream.
> - Contract tests between systems.

**Q87.** Whiteboard an architecture where 30% of requests must go to an on-prem model for data residency and 70% to a hosted API.

<!-- answer -->
> **Answer:**
>
> - Classify each request by data residency (from user, data source, or a classifier).
> - The gateway routes 30% to the on-prem model and 70% to the hosted API.
> - Same API for both.
> - Log routing decisions.
> - Test both paths for quality.

**Q88.** The board asks for an "AI strategy." Produce the architectural view that answers them in one diagram.

<!-- answer -->
> **Answer:** One diagram with:
>
> - **Top:** business goals and top use cases.
> - **Middle:** shared AI platform (gateway, knowledge, agents, evaluation, governance).
> - **Bottom:** data sources and infrastructure.
> - **Side:** governance, security, and success metrics.
> - Arrows show how use cases use shared capabilities.

**Q89.** Design an architecture that lets non-engineers safely build and publish internal AI assistants.

<!-- answer -->
> **Answer:**
>
> - A no-code builder with templates.
> - Only approved data sources and models.
> - Built-in guardrails and logging.
> - Automatic risk checks before publishing; human review for high-risk assistants.
> - Every assistant has an owner and an expiry date.

**Q90.** A critical use case requires 200-page document reasoning. Architect it including cost and latency budgets.

<!-- answer -->
> **Answer:**
>
> - 200 pages ≈ 100K+ tokens.
> - Options: a long-context model for full-document reasoning, or map-reduce (process sections, then combine).
> - Use prompt caching if users ask several questions about the same document.
> - Budget: estimate tokens × price per question; latency might be 20–60 seconds, so use async processing with progress updates.

**Q91.** Design a system where AI-generated content must be reviewed and approved before publication, at 5,000 items/day.

<!-- answer -->
> **Answer:**
>
> - AI drafts content into a review queue.
> - Automatic checks first (brand, legal, safety) to filter issues.
> - Reviewers prioritize by risk; low-risk items get lighter review or sampling.
> - Bulk actions in the review UI.
> - Track throughput and reviewer staffing for 5,000 items/day.

**Q92.** Two business units want conflicting behavior from the same shared assistant. Resolve architecturally.

<!-- answer -->
> **Answer:**
>
> - Use **per-unit configuration**: each business unit gets its own prompt settings, data scope, and rules on top of a shared core.
> - The user's unit decides which configuration applies.
> - Shared parts stay the same; differences live in config, not code.

**Q93.** Design the architecture for an AI platform that must support models from three providers plus two open-weight models.

<!-- answer -->
> **Answer:**
>
> - One AI gateway with adapters for each provider and for self-hosted open-weight models.
> - Common request format; provider-specific options allowed.
> - Model registry with approved uses for each.
> - Evaluate all models with the same eval tools.
> - Routing rules by use case, cost, and data sensitivity.

**Q94.** Your customer's data is 80% in unstructured PDFs across 12 SharePoint tenants. Architect the ingestion layer.

<!-- answer -->
> **Answer:**
>
> - Connect to all 12 SharePoint tenants with Graph connectors.
> - Read files and permissions.
> - Parse PDFs (OCR for scanned ones), chunk by structure, embed.
> - Store tenant ID and permissions with each chunk.
> - Incremental sync with change notifications.

**Q95.** Design an architecture that supports A/B testing of models in production with statistically valid results.

<!-- answer -->
> **Answer:**
>
> - Randomly assign users to model A or B (sticky by user).
> - Log model version with every request.
> - Choose a main metric ahead of time.
> - Calculate the needed sample size.
> - Run until enough data; use statistical tests to compare.

**Q96.** A high-value use case has a 15% error rate that the business finds unacceptable. Architect the mitigation, not just the model fix.

<!-- answer -->
> **Answer:** Do not only change the model. Add layers:
>
> - Better retrieval and data quality.
> - Validation checks and business rules.
> - Confidence scoring: low-confidence cases go to humans.
> - Human review for high-impact cases.
> - Clear UX that shows sources and asks users to verify.
> - Track errors and add them to tests.

**Q97.** Design an architecture for an AI capability that must be white-labeled and deployed into 40 customer environments.

<!-- answer -->
> **Answer:**
>
> - Package everything as deployable units (containers, Helm charts, infrastructure as code).
> - Configurable branding and settings per customer.
> - Deploy in each customer's environment.
> - Central way to push updates and collect (anonymous) health metrics.
> - Strong versioning and support processes.

**Q98.** The CISO blocks all outbound traffic to model providers. Design the compliant path forward.

<!-- answer -->
> **Answer:**
>
> - Use self-hosted models inside the network, or
> - Use the cloud provider's model service through **private connectivity** (no public internet) with approved data terms.
> - Add a gateway with logging and DLP.
> - Present the security controls to the CISO for approval.

**Q99.** Design an enterprise architecture where AI agents call other teams' agents across organizational boundaries.

<!-- answer -->
> **Answer:**
>
> - Agents talk through defined APIs with schemas.
> - Strong authentication between agents.
> - Each team's agent checks permissions of the calling user and agent.
> - Treat incoming messages as data, not instructions.
> - Register agents in a central catalog.
> - Log all cross-agent calls.

**Q100.** Present a 12-month enterprise AI architecture roadmap to a skeptical CIO in five slides. What are the slides?

<!-- answer -->
> **Answer:** Five slides:
>
> 1. **Why:** business goals and the cost of doing nothing.
> 2. **Where we are:** current state and risks (shadow AI, scattered pilots).
> 3. **Target architecture:** one simple diagram of the shared platform.
> 4. **12-month roadmap:** quarterly milestones and use cases.
> 5. **Investment and returns:** budget, expected value, metrics, and governance.

---

[↑ Back to contents](#contents)

<a id="section-2"></a>

## Section 2 — Claude (Q101–Q190)

### 2.1 Foundational (Q101–Q125)

**Q101.** What are the Claude model tiers and how do you choose between them for a given workload?

<!-- answer -->
> **Answer:** Claude comes in tiers that trade speed and price against capability:
>
> - **Haiku:** fastest and cheapest. Good for classification, extraction, routing, high volume.
> - **Sonnet:** balanced. Good for most everyday chat, coding, and agent work.
> - **Opus:** very capable. Good for hard reasoning, complex agents, and important work.
> - **Fable:** the most capable (and most expensive) tier for the hardest long tasks.
>
> How to choose: start with the cheapest tier you think might work, test it on your own eval set, and move up only if quality is not good enough. Also tune the **effort** setting, which trades depth for cost within one model.

**Q102.** Explain the role of the system prompt in the Claude Messages API and how it differs from a user turn.

<!-- answer -->
> **Answer:**
>
> - The **system prompt** (the `system` field) sets the rules for the whole conversation: the role, tone, limits, and output format. It is written by the developer (operator).
> - A **user turn** (a message with `role: "user"`) is what the end user says or the data for this request.
>
> Put stable instructions in the system prompt; put the question and per-request data in user messages. Treat user content as less trusted than the system prompt.

**Q103.** What is the structure of a Messages API request, and what are the required fields?

<!-- answer -->
> **Answer:** A request is sent to `POST /v1/messages`. Required fields:
>
> - `model` — which Claude model (for example `claude-opus-5-5`).
> - `max_tokens` — the most output tokens allowed.
> - `messages` — the conversation list, each with a `role` (`user` or `assistant`) and `content`.
>
> Common optional fields: `system`, `tools`, `tool_choice`, `stop_sequences`, `stream`, `thinking`, `output_config` (effort, structured output format), and `metadata`.

**Q104.** How does Claude's tool use (function calling) work at the API level, turn by turn?

<!-- answer -->
> **Answer:**
>
> 1. You send the user message plus a list of `tools` (name, description, JSON input schema).
> 2. Claude replies with `stop_reason: "tool_use"` and one or more `tool_use` blocks (each has an `id`, `name`, and `input`).
> 3. **Your code** runs the tool(s).
> 4. You send a new `user` message with `tool_result` blocks, each linked to its `tool_use_id`.
> 5. Claude continues — it may call more tools or give the final answer (`stop_reason: "end_turn"`).
>
> The SDK's Tool Runner can run this loop for you.

**Q105.** What is the difference between `max_tokens` and the model's context window?

<!-- answer -->
> **Answer:**
>
> - **Context window:** the total amount of text (input + output) the model can handle in one request — for current models up to 1M tokens.
> - **`max_tokens`:** the most tokens Claude may **write** in this response. It is your limit on output length.
>
> Your input plus `max_tokens` must fit inside the context window. If the answer reaches `max_tokens`, it is cut off.

**Q106.** Explain stop reasons in the Messages API and how each should be handled in production code.

<!-- answer -->
> **Answer:**
>
> - `end_turn` — Claude finished normally. Use the answer.
> - `max_tokens` — the answer was cut off. Raise the limit, ask to continue, or handle the partial result.
> - `stop_sequence` — one of your stop strings was hit. Expected; process normally.
> - `tool_use` — Claude wants to call a tool. Run it and send results back.
> - `pause_turn` — a long server-tool turn was paused. Send the response back to let Claude continue.
> - `refusal` — Claude declined for safety reasons. Show a polite message, log it, and (on supported models) consider a fallback model.
>
> Always check `stop_reason` before reading the content.

**Q107.** What is extended thinking and when does it change your architecture?

<!-- answer -->
> **Answer:** Extended thinking lets Claude reason internally before answering. On current models this is **adaptive thinking** (`thinking: {type: "adaptive"}`): Claude decides how much to think, and you control depth and cost with the **effort** level (`low` to `max`). The old fixed `budget_tokens` setting is deprecated or removed on new models.
>
> Architecture changes: responses take longer (use streaming and longer timeouts), thinking tokens are billed as output, thinking blocks must be passed back unchanged in multi-turn tool loops, and you tune effort per route (low for simple chat, high for hard tasks).

**Q108.** How does prompt caching work, and what parts of a request are cacheable?

<!-- answer -->
> **Answer:** Prompt caching stores the **start (prefix)** of your prompt so later requests with the exact same prefix are cheaper and faster.
>
> - The order is **tools → system → messages**. You mark cache points with `cache_control` (up to 4 breakpoints), or use automatic caching.
> - Anything can be cached as long as it is identical: tool definitions, the system prompt, long documents, and earlier conversation turns.
> - Cache reads are much cheaper than normal input tokens; there is a minimum prefix size, and caches expire after a short time unless used.
>
> Any change in the prefix (even a timestamp) breaks the cache for everything after it. Check `usage.cache_read_input_tokens` to confirm hits.

**Q109.** What is the difference between streaming and non-streaming responses, and what events does a stream emit?

<!-- answer -->
> **Answer:**
>
> - **Non-streaming:** you wait for the full answer, then get it all at once.
> - **Streaming:** text arrives piece by piece as it is generated, so users see it sooner (and long requests avoid HTTP timeouts).
>
> Stream events in order: `message_start` → `content_block_start` → many `content_block_delta` (text or tool-input pieces) → `content_block_stop` → `message_delta` (stop reason and usage) → `message_stop`. There are also `ping` and `error` events. The SDK has helpers to collect the final message.

**Q110.** Explain the batch API and the workloads it suits.

<!-- answer -->
> **Answer:** The **Message Batches API** lets you send many requests at once and get results later (within 24 hours, usually much sooner) at about **50% lower cost**.
>
> Good for: nightly classification, bulk summarization, evaluations, data enrichment, and backfills — anything where nobody is waiting.
>
> Results come back in any order, so match them by `custom_id`.

**Q111.** What are content blocks, and why does a response contain a list rather than a string?

<!-- answer -->
> **Answer:** A response's `content` is a **list of blocks** because one answer can contain different kinds of things: `text` blocks, `tool_use` blocks, `thinking` blocks, and with citations, several text blocks each with its own sources.
>
> A list keeps each part separate and typed, so your code can handle text, tool calls, and reasoning correctly instead of parsing one long string.

**Q112.** How does Claude handle images and documents in a multimodal request?

<!-- answer -->
> **Answer:** You include images and documents as content blocks inside a user message:
>
> - **Image block:** base64 data or a URL/file ID, with its media type (PNG, JPEG, etc.).
> - **Document block:** for PDFs (base64 or Files API `file_id`) or plain text.
>
> Claude reads text and visuals (charts, tables, scanned pages). Large files use many tokens, and PDFs have page and size limits. Put files before the question in the message.

**Q113.** What is the citations feature and what problem does it solve for enterprises?

<!-- answer -->
> **Answer:** With **citations** turned on (`citations: {enabled: true}` on document blocks), Claude's answer comes back split into text blocks, and each claim includes the exact quoted source text and its location (page or character range).
>
> It solves trust and audit problems: users and reviewers can check exactly where each statement came from, which reduces unsupported answers in enterprise and regulated settings.

**Q114.** Explain the difference between `temperature` and `top_p`, and which one you'd expose to users.

<!-- answer -->
> **Answer:**
>
> - **Temperature** changes randomness overall; **top_p** limits choices to the most likely words.
>
> On the newest Claude models these sampling settings are **no longer accepted** (sending them returns an error) — you control behavior with the prompt, the **effort** level, and structured outputs instead.
>
> On older models, if you used them at all you would change only one (usually temperature), and you would not expose them to end users — keep them as an internal setting.

**Q115.** What is a tool result block and how must it be paired with a tool use block?

<!-- answer -->
> **Answer:** A `tool_result` block is what your code sends back after running a tool. It must:
>
> - Have `tool_use_id` equal to the `id` of the matching `tool_use` block.
> - Be in the **next user message**, right after the assistant message that asked for the tool.
> - Include **all** results for parallel calls in one user message.
> - Use `is_error: true` if the tool failed (do not just leave it out).
>
> Missing or mismatched pairs cause an API error.

**Q116.** How do you force Claude to use a specific tool, and when is that appropriate?

<!-- answer -->
> **Answer:** `tool_choice` options are `auto` (Claude decides), `none` (no tools), and on older models `any` (must use some tool) or `tool` (must use a named tool).
>
> On the newest models, forcing a tool (`any`/`tool`) is not supported. Instead use `auto` with a clear instruction naming the tool, `strict: true` on the tool for valid inputs, or **structured outputs** when you just need JSON back.
>
> Forcing makes sense for extraction pipelines where you always want one specific structured result.

**Q117.** What is the Claude Agent SDK and how does it differ from calling the Messages API directly?

<!-- answer -->
> **Answer:**
>
> - **Messages API:** the basic API. You send messages and get replies. For agents, **you** write the loop, define every tool, manage context, and host it.
> - **Claude Agent SDK:** Claude Code packaged as a library. It includes the full agent loop, built-in tools (read/write/edit files, bash, search, web), context management, hooks, subagents, and permissions. You give it a prompt and options.
>
> Use the Messages API for simple calls or full custom control; use the Agent SDK for a ready-made coding/file-system agent you host yourself.

**Q118.** Explain what MCP is and how it relates to Claude's tool use.

<!-- answer -->
> **Answer:** **MCP (Model Context Protocol)** is an open standard for connecting AI apps to tools and data through "MCP servers."
>
> Claude's **tool use** is the mechanism where Claude asks to call a tool. MCP is a standard way to **package and share** tools: an MCP server exposes tools, and an MCP client (like Claude Code, Claude apps, or the API's MCP connector) turns them into tools Claude can call. Build an integration once as an MCP server and reuse it everywhere.

**Q119.** What are the deployment options for Claude in an enterprise (first-party API, Bedrock, Vertex)?

<!-- answer -->
> **Answer:**
>
> - **Claude API (first-party)** from Anthropic — newest features first.
> - **Amazon Bedrock** — Claude inside AWS, with AWS IAM, VPC endpoints, and billing.
> - **Google Cloud Vertex AI** — Claude inside Google Cloud.
> - **Microsoft Foundry** — Claude in Azure.
> - Also Anthropic-operated options on cloud marketplaces.
>
> Choose based on where your data and security controls live, contracts and billing, data residency, and which features you need (feature availability can differ by platform).

**Q120.** How does token counting work, and why should you count before sending?

<!-- answer -->
> **Answer:** Tokens are the pieces of text the model reads; cost and limits are counted in tokens, not words. Images and documents also use tokens.
>
> Use the **token counting endpoint** (`/v1/messages/count_tokens`) with the same request to get the exact input count **before** sending. Why: to check you fit the context window, estimate cost, decide what to trim, and avoid failed requests. Do not use other providers' tokenizers — they count differently.

**Q121.** What is the role of the `stop_sequences` parameter?

<!-- answer -->
> **Answer:** `stop_sequences` is a list of strings. When Claude writes one of them, it stops right there and returns `stop_reason: "stop_sequence"` (the stop string itself is not included).
>
> Use it to end output at a clear marker, for example stop at `</answer>` or before a new section. It is a simple way to control where output ends.

**Q122.** Explain how Claude handles long conversations and where context management becomes your responsibility.

<!-- answer -->
> **Answer:** The API is **stateless**: every request must include the conversation history you want Claude to see. So **you** are responsible for:
>
> - Storing the history.
> - Keeping it inside the context window (trim, summarize, or use the API's compaction and context-editing features).
> - Deciding what is important to keep (key facts, decisions).
>
> Long conversations also cost more each turn, so caching and summarization matter.

**Q123.** What is the difference between Claude's behavior with XML-tagged prompts vs. unstructured prompts?

<!-- answer -->
> **Answer:** XML tags (like `<document>`, `<instructions>`, `<example>`) clearly separate parts of the prompt. Claude follows tagged prompts more reliably because it knows which text is instructions, which is data, and which is an example. It also makes it easy to ask for output in tags and parse it.
>
> Unstructured prompts work for simple tasks but are more likely to mix up instructions and content, especially with long documents.

**Q124.** How do rate limits work and what headers should your client inspect?

<!-- answer -->
> **Answer:** Limits are measured in **requests per minute**, **input tokens per minute**, and **output tokens per minute**, per model and organization tier.
>
> Check response headers such as `anthropic-ratelimit-requests-remaining`, `anthropic-ratelimit-input-tokens-remaining`, `anthropic-ratelimit-output-tokens-remaining`, and their reset times. On a `429`, wait for the `retry-after` header. A `529` means the service is overloaded (retry with backoff or fail over).

**Q125.** What is a refusal, and how should an enterprise application handle one gracefully?

<!-- answer -->
> **Answer:** A **refusal** is when Claude declines a request, for example for safety reasons. On new models this can show up as `stop_reason: "refusal"` (with details about the category).
>
> Handle it gracefully:
>
> - Check `stop_reason` before using content.
> - Show the user a polite, helpful message (and a way to get help).
> - Log it for review.
> - If it blocks legitimate use, adjust the prompt/context, or use the API's fallback-model option where supported.

### 2.2 Intermediate (Q126–Q160)

**Q126.** Design a prompt-caching strategy for a RAG application with a 40,000-token static knowledge preamble.

<!-- answer -->
> **Answer:**
>
> - Put the **40,000-token preamble** in the system prompt (and stable tool definitions before it), and add a `cache_control` breakpoint at its end.
> - Put changing parts after it: retrieved chunks, history, and the user question.
> - Never put dates, user names, or IDs in the cached part.
> - Keep traffic steady (or pre-warm the cache) so it does not expire.
> - Monitor `cache_read_input_tokens`; you should see most of the 40K tokens billed as cheap cache reads.

**Q127.** When would you choose the smallest Claude model over the largest, and how would you prove the choice?

<!-- answer -->
> **Answer:** Choose the smallest model when the task is simple and high volume (classification, extraction, routing, short answers) and latency or cost matters.
>
> Prove it:
>
> - Run the same eval set on small and large models.
> - Compare accuracy, latency, and cost per task.
> - If the small model meets the quality bar, it wins. Also try the larger model at **lower effort** — sometimes it matches the quality at similar cost.

**Q128.** How do you architect a fallback chain across Claude model tiers under load?

<!-- answer -->
> **Answer:**
>
> - Default: send each request to its preferred model.
> - On `429`/`529` or timeouts: retry briefly, then fall back to another tier or the same model on another platform/region.
> - Use a circuit breaker so you stop hammering an overloaded model.
> - Test prompts on every model in the chain, and validate outputs after a fallback.
> - Log which model served each request.

**Q129.** Explain how you'd structure a system prompt for a regulated-industry assistant.

<!-- answer -->
> **Answer:** Structure it in tagged sections:
>
> - **Role and scope:** who the assistant serves and which topics it covers.
> - **Rules:** what it must never do (for example no personal investment advice), required disclaimers.
> - **Sources:** answer only from provided documents, with citations.
> - **Escalation:** when to hand over to a human.
> - **Format and tone.**
>
> Keep it clear and specific, and back it with code-level controls (filters, approvals), not prompt text alone.

**Q130.** How do you get reliable JSON out of Claude, and what do you do when it fails validation?

<!-- answer -->
> **Answer:**
>
> - Use **structured outputs** (`output_config.format` with a JSON schema) or a tool with `strict: true` so the response must match the schema.
> - Still validate in code (for example with Pydantic or Zod) for business rules.
> - If validation fails: send the error back and ask for a fix (limit retries), or route to a fallback/human.
> - Check `stop_reason` first — a `max_tokens` cut-off can produce incomplete JSON.

**Q131.** Design a tool-use loop with proper error handling, retries, and a maximum turn limit.

<!-- answer -->
> **Answer:**
>
> - Loop while `stop_reason == "tool_use"`.
> - Run each tool with a timeout; on failure return `tool_result` with `is_error: true` and a clear message.
> - Retry API errors (429/5xx) with backoff; do not blindly retry non-idempotent tools.
> - Cap the loop (for example 15 turns) and a total cost/time budget.
> - When the limit is hit, stop and return partial results with an explanation.
>
> Or use the SDK's Tool Runner, which handles the loop and gives hooks for these controls.

**Q132.** How would you use extended thinking for a complex reasoning task while controlling cost?

<!-- answer -->
> **Answer:**
>
> - Use **adaptive thinking** and set **effort** per task: `low` for simple steps, `high` for hard reasoning.
> - Only route hard requests to high effort.
> - Set a sensible `max_tokens` (and, for agent loops, a task budget where supported).
> - Use streaming so long thinking does not hit timeouts.
> - Measure accuracy vs. cost on an eval set to pick the lowest effort that meets the bar.

**Q133.** What is your approach to migrating a prompt from one Claude version to a newer one?

<!-- answer -->
> **Answer:**
>
> 1. Run your eval set on the old and new versions.
> 2. Read the migration notes (API changes like removed parameters or new defaults).
> 3. Simplify the prompt — newer models often need fewer, less forceful instructions.
> 4. Fix regressions with prompt changes.
> 5. Shadow-test or canary in production, then switch, keeping the old version for rollback.

**Q134.** How do you evaluate whether prompt caching actually saved money in your workload?

<!-- answer -->
> **Answer:**
>
> - Look at `usage` in responses: `cache_creation_input_tokens` (cache writes), `cache_read_input_tokens` (cheap reads), and `input_tokens` (uncached).
> - Calculate cost with and without caching using the price list.
> - Track cache hit rate (cache reads ÷ total input) over time.
> - Compare monthly spend before and after enabling it, at similar traffic.

**Q135.** Explain the trade-offs between running Claude via the first-party API vs. Bedrock for an AWS-native customer.

<!-- answer -->
> **Answer:**
>
> - **First-party API:** newest models and features first, Anthropic's direct support.
> - **Bedrock:** stays inside AWS — IAM, VPC endpoints, CloudTrail, AWS billing and commitments, data in their AWS setup; some new features may arrive later or differ.
>
> For an AWS-native customer, Bedrock is often easier for security and procurement. Choose first-party if they need a feature not yet on Bedrock.

**Q136.** How would you architect multi-turn conversation memory that stays inside the context budget?

<!-- answer -->
> **Answer:**
>
> - Keep the last few turns in full.
> - Summarize older turns into a short "conversation summary," keeping key facts and decisions.
> - Store long-term facts in a separate memory store and add only relevant ones.
> - Use the API's **compaction** (beta) or context editing to manage long sessions automatically.
> - Use prompt caching for the stable history prefix.

**Q137.** Design a strategy for handling documents larger than the context window.

<!-- answer -->
> **Answer:**
>
> - **Retrieval (RAG):** split the document, search for the relevant parts, and send only those.
> - **Map-reduce:** process sections separately, then combine the results.
> - **Hierarchical summaries:** summarize sections, then summarize the summaries.
>
> Pick based on the question: specific questions → RAG; "summarize everything" → map-reduce. Never silently cut the document — tell the user how it is handled.

**Q138.** How do you handle streaming responses when a downstream system needs the complete structured output?

<!-- answer -->
> **Answer:**
>
> - Stream to give the user fast feedback, but **collect** the full output before handing it to the downstream system (the SDK can return the final message).
> - Validate the complete structured output against the schema first.
> - If the UI needs progress, show partial fields, but only pass validated data downstream.

**Q139.** What is your approach to prompt versioning and rollback for Claude-based applications?

<!-- answer -->
> **Answer:**
>
> - Store each prompt version in a registry or Git, with an ID.
> - Pin a version per environment; log the version for each request.
> - Test new versions with evals, release with canaries.
> - Roll back by switching the pinned version (no code deploy).

**Q140.** How do you use Claude to evaluate Claude's own outputs without circular bias?

<!-- answer -->
> **Answer:**
>
> - Give the judge a **clear rubric** and the reference answer or source documents.
> - Use a **different model or tier** (or at least a separate prompt and context) as the judge.
> - Use pairwise comparisons with swapped order to reduce bias.
> - Validate the judge against human labels before trusting it.
> - Use exact checks (tests, schema validation) where possible instead of opinions.

**Q141.** Explain how you'd implement a guardrail layer around Claude for a customer-facing product.

<!-- answer -->
> **Answer:**
>
> - **Input layer:** authentication, rate limits, injection and abuse detection, PII redaction.
> - **Prompt layer:** clear rules in the system prompt; untrusted content marked as data.
> - **Output layer:** content safety checks, PII/secret scanning, link allowlists, groundedness checks.
> - **Action layer:** tool permissions and approvals for risky actions.
> - **Monitoring:** logging, alerts, red-team tests.

**Q142.** How would you design a system that routes between Claude and a smaller in-house model?

<!-- answer -->
> **Answer:**
>
> - A router (rules or a small classifier) sends simple, low-risk requests to the in-house model and complex ones to Claude.
> - If the in-house model's answer fails validation or has low confidence, escalate to Claude.
> - Use one internal API for both.
> - Track quality, cost, and latency per route.

**Q143.** What is your approach to reducing hallucination in a Claude-based document Q&A system?

<!-- answer -->
> **Answer:**
>
> - Good retrieval (hybrid search + reranking) so the right passages are in context.
> - Instructions: answer only from the documents; say "I don't know" if not covered.
> - Turn on **citations** so every claim is tied to a quoted source.
> - Run groundedness checks on answers.
> - Evaluate regularly with a test set including unanswerable questions.

**Q144.** How do you architect a Claude integration that must respect per-tenant rate limits?

<!-- answer -->
> **Answer:**
>
> - Track usage per tenant at your gateway (requests and tokens per minute).
> - Use a token bucket per tenant; queue or reject (with a clear 429) when a tenant is over its limit.
> - Make sure the sum of tenant limits fits your overall Claude limits; reserve capacity for important tenants.
> - Optionally use separate API keys/workspaces per tenant tier.

**Q145.** Explain how you would use the batch API to cut costs for an overnight classification workload.

<!-- answer -->
> **Answer:**
>
> - Collect the day's items and create a **Message Batch** (one request per item, each with a `custom_id`).
> - Use a cheaper model and a short, cached prompt.
> - Poll until the batch ends, then read results and match by `custom_id`.
> - Retry failed or expired items in a new batch.
>
> This costs about half of normal requests.

**Q146.** How do you handle a tool that takes 90 seconds to execute inside an agent loop?

<!-- answer -->
> **Answer:**
>
> - Do not block on it if you can avoid it: run the tool asynchronously.
> - Set a timeout longer than 90 seconds for this tool only.
> - Show the user progress ("this may take a minute").
> - If the agent runs in a durable workflow, save state and resume when the tool finishes.
> - Return a clear `is_error` result if it fails, so Claude can adapt.

**Q147.** Design an approach for citation-backed answers where every claim maps to a source.

<!-- answer -->
> **Answer:**
>
> - Send sources as document blocks with **citations enabled**, so Claude returns quoted source text with each claim.
> - Or require claims to reference source IDs and check them in code.
> - Verify each citation (the quoted text exists in the source).
> - Block or flag answers with uncited claims.

**Q148.** How do you test a Claude-based feature deterministically in CI?

<!-- answer -->
> **Answer:**
>
> - **Unit tests:** mock the API with recorded responses — fully deterministic and free.
> - **Contract tests:** check schemas, tool calls, and stop-reason handling.
> - **Eval tests:** run real calls on a small set and check **properties** (correct field values, citations present) or use pass-rate thresholds, not exact text.
> - Pin model versions and prompts during tests.

**Q149.** What is your approach when Claude's refusal behavior blocks a legitimate business use case?

<!-- answer -->
> **Answer:**
>
> - Check the request: add clear, legitimate business context in the system prompt (who the users are, why it is needed).
> - Rephrase or split the task.
> - Check the refusal category to understand why.
> - Use the fallback-model option where supported.
> - If it is still blocked, contact Anthropic support with examples; do not try to trick the model.

**Q150.** How would you architect a Claude-powered assistant that must work offline for 4 hours a day?

<!-- answer -->
> **Answer:** Claude itself needs internet access, so plan for offline hours:
>
> - Cache answers and content locally for common questions.
> - Queue requests made offline and process them when back online.
> - Use a small local model for basic offline help, if acceptable.
> - Clearly show offline status to users.

**Q151.** Explain how you'd structure few-shot examples for a classification task with 40 categories.

<!-- answer -->
> **Answer:**
>
> - Too many examples for 40 categories would be huge. Instead:
> - Give a short **description of each category** (clear definitions).
> - Add a few examples only for confusing categories.
> - Or select examples dynamically: pick the most similar examples for each input.
> - Use structured output with an enum of the 40 labels.
> - Evaluate per category and add examples where accuracy is low.

**Q152.** How do you decide between a longer prompt and a fine-tuned/distilled smaller model?

<!-- answer -->
> **Answer:**
>
> - **Longer prompt:** quick to change, no training, but costs tokens every request (caching helps).
> - **Fine-tuned/distilled small model:** cheaper per request at high volume, but takes time to train and update.
>
> Decide by volume, how stable the task is, and quality. Start with prompting + caching; consider a smaller specialized model only for very high-volume, stable tasks where the math works out.

**Q153.** What is your approach to token budget allocation across system prompt, retrieved context, history, and output?

<!-- answer -->
> **Answer:** Example budget:
>
> - System prompt + tools: fixed (cached).
> - Retrieved context: the biggest flexible share, limited to the best chunks.
> - History: recent turns full, older summarized.
> - Output: reserve enough `max_tokens` so answers are not cut.
>
> Measure real usage, and trim the lowest-priority parts first when over budget.

**Q154.** How would you implement a "show your work" audit trail for an agentic Claude workflow?

<!-- answer -->
> **Answer:**
>
> - Log each step: Claude's text, tool calls (name and inputs), tool results, and decisions.
> - Keep (summarized) thinking where available and allowed.
> - Store everything with a trace ID, model version, and prompt version.
> - Show it in a readable timeline UI.
> - Keep it in tamper-evident storage for audits.

**Q155.** Design a caching layer that combines prompt caching with a semantic response cache.

<!-- answer -->
> **Answer:**
>
> - **Semantic response cache** first: if a very similar question was answered before (same tenant/permissions), return that answer — no model call.
> - On a miss, call Claude with **prompt caching** on the stable prefix — cheaper input.
> - Store the new answer in the response cache.
> - Invalidate response-cache entries when source documents change.

**Q156.** How do you handle PII redaction before sending content to Claude without destroying answer quality?

<!-- answer -->
> **Answer:**
>
> - Replace PII with **consistent placeholders** (`<PERSON_1>`, `<ACCOUNT_1>`), so Claude still understands who is who.
> - Keep non-identifying useful details (dates, amounts, states).
> - Put real values back after the response.
> - Test answer quality with and without masking; mask only what policy requires.

**Q157.** Explain how you'd use MCP servers to standardize tool access across multiple Claude applications.

<!-- answer -->
> **Answer:**
>
> - Build each company integration once as an **MCP server** (CRM, tickets, docs).
> - All Claude apps (assistants, IDE tools, agents) connect to the same servers.
> - Put a gateway in front for auth, policy, and logging.
> - Maintain a registry of approved servers.
>
> This gives one standard way to access tools across apps.

**Q158.** What is your approach to concurrency and connection management for a high-throughput Claude service?

<!-- answer -->
> **Answer:**
>
> - Reuse one SDK client (connection pooling).
> - Use async calls for high concurrency.
> - Limit concurrency to stay within rate limits; queue extra work.
> - Use the SDK's built-in retries (with backoff) for 429/5xx.
> - Set reasonable timeouts; stream long responses.

**Q159.** How would you architect for a workload with a strict 2-second p95 latency budget?

<!-- answer -->
> **Answer:**
>
> - Use a fast model (and low effort).
> - Keep prompts short and use prompt caching.
> - Stream output; measure time to first token.
> - Limit output length.
> - Retrieve fewer chunks and run steps in parallel.
> - Cache answers for repeated questions.
> - Consider fast mode on supported models if budget allows.

**Q160.** How do you decide what belongs in the system prompt vs. retrieved context vs. a tool?

<!-- answer -->
> **Answer:**
>
> - **System prompt:** stable rules, role, format, and safety — same for every request.
> - **Retrieved context:** facts and documents relevant to this question — changes per request.
> - **Tool:** live data or actions (look up an order, create a ticket) — things that must be fetched or done at the time.
>
> Rule: rules go in the system prompt, knowledge comes from retrieval, and actions/live data go through tools.

### 2.3 Advanced / Scenario (Q161–Q190)

**Q161.** `[ANTH]` A customer's Claude costs are 5x their forecast. Diagnose it live, in order of what you'd check first.

<!-- answer -->
> **Answer:** Check in this order:
>
> 1. **Usage by model** — are requests going to a more expensive model than planned?
> 2. **Input tokens per request** — prompt bloat, long histories, big tool definitions or tool results.
> 3. **Prompt caching** — is it on and hitting (`cache_read_input_tokens`)?
> 4. **Output tokens and effort** — long answers or high effort where not needed.
> 5. **Request count** — retries, agent loops, duplicate calls.
> 6. **Batch-able work** sent as real-time requests.
>
> Then fix the biggest item first.

**Q162.** `[ANTH]` A customer says "Claude is worse than it was last month." Walk through your investigation.

<!-- answer -->
> **Answer:**
>
> - Ask for specific examples and the date it changed.
> - Check what changed on their side: prompts, data, model version/alias, settings, tools.
> - Run their old examples against the current setup and compare.
> - Check if they moved to a new model version that needs prompt changes (for example less prescriptive prompts, different effort defaults).
> - Build a small eval set to measure "worse" objectively, then fix prompts or settings.

**Q163.** `[ANTH]` Design a Claude-based contract analysis system for 50,000 documents with legal-grade traceability.

<!-- answer -->
> **Answer:**
>
> - Ingest 50,000 contracts; store each contract and clause with IDs, version, and page numbers.
> - Extract key fields with structured outputs (parties, dates, obligations, risky clauses).
> - Use **citations** so every finding points to exact text and pages.
> - Use the Batch API for the bulk processing; real-time API for questions.
> - Human review for high-risk findings.
> - Log model version, prompt version, and outputs for traceability.

**Q164.** Your agent loop occasionally runs 40 tool calls and burns the budget. Design the control mechanism.

<!-- answer -->
> **Answer:**
>
> - Set a hard maximum of tool calls per run (for example 20) and a cost/token budget (task budgets where supported).
> - Detect repeated identical calls and stop them.
> - Use lower effort for simple tasks (fewer, more consolidated tool calls).
> - Give better tools that do more per call.
> - When limits are hit, stop and return partial results.

**Q165.** A customer needs Claude to output data that always conforms to a 60-field schema. Architect the guarantee.

<!-- answer -->
> **Answer:**
>
> - Use **structured outputs** with the 60-field JSON schema (or a strict tool).
> - Validate in code against the schema and business rules.
> - For hard cases, split into smaller groups of fields.
> - If validation fails, retry with error feedback (limited), then route to human review.
> - Never pass invalid data downstream.

**Q166.** Prompt caching is enabled but hit rate is 12%. Debug the cause and propose fixes.

<!-- answer -->
> **Answer:** Common causes of a low cache hit rate:
>
> - Something changes at the start of the prompt (timestamps, user names, request IDs).
> - Tools are listed in different orders or change per request.
> - The cache breakpoint is in the wrong place or the prefix is too short to cache.
> - Traffic is too sparse, so the cache expires between requests.
> - Different models or settings break the prefix.
>
> Fixes: move all changing content after the cached part, sort tools consistently, place breakpoints correctly, keep a steady stream or pre-warm, and check `cache_read_input_tokens`.

**Q167.** Design a Claude deployment for a healthcare customer with HIPAA and no-retention requirements.

<!-- answer -->
> **Answer:**
>
> - Use a HIPAA-eligible setup with a signed **BAA** (first-party API or a cloud platform like Bedrock/Vertex under their BAA).
> - Use only features and models covered by that agreement and zero-data-retention settings (check eligibility — some features and models are not covered).
> - Minimize PHI sent; encrypt data; keep your own logs secure and access-controlled.
> - Private networking where available.

**Q168.** A customer wants Claude to act on their behalf in 6 SaaS systems. Design the permission and audit model.

<!-- answer -->
> **Answer:**
>
> - Each SaaS system uses the **user's own OAuth token** with minimum scopes.
> - Tools check permissions; risky actions need user confirmation.
> - Tokens stored encrypted; short-lived; easy to revoke.
> - Every action logged: user, system, action, data, result, time.
> - Users can view connections and actions taken.

**Q169.** Streaming responses intermittently truncate for 3% of users. Walk through root-cause analysis.

<!-- answer -->
> **Answer:**
>
> - Check `stop_reason` in failing cases: is it `max_tokens` (limit too low)?
> - Check timeouts: proxies, load balancers, or client timeouts cutting long streams.
> - Check network drops for mobile users; add reconnect logic.
> - Check for errors mid-stream (`error` events, overloaded responses) that are not handled.
> - Compare affected users by region, client version, and response length.

**Q170.** Design a multi-agent Claude system with a lead agent and four specialists. Define the contracts between them.

<!-- answer -->
> **Answer:**
>
> - **Lead agent:** plans, assigns tasks, and combines results.
> - **Four specialists** (for example research, data analysis, writing, review), each with its own tools and instructions.
> - **Contracts:** each task message has a task ID, goal, inputs, expected output schema, limits (time/tokens), and allowed tools. Each result has status, structured output, sources, and errors.
> - Specialists cannot call each other directly; only the lead coordinates.

**Q171.** A customer compares Claude against another model with a badly designed eval. Redesign the evaluation.

<!-- answer -->
> **Answer:** A good evaluation:
>
> - Uses the customer's **real tasks** and data.
> - Uses the **same prompts style adjusted fairly** for each model (or each model's best prompt).
> - Has enough examples (hundreds), with clear scoring rules.
> - Uses blind scoring (judges don't know which model).
> - Measures quality, latency, and cost together.
> - Is repeated to account for randomness.

**Q172.** Design the architecture for a Claude-powered assistant embedded in a Salesforce Lightning page.

<!-- answer -->
> **Answer:**
>
> - A Lightning Web Component in the Salesforce page.
> - It calls an Apex controller, which calls a backend service (or uses a Named Credential to call your API).
> - The backend calls Claude with record context, fetched with the user's permissions.
> - Return the answer to the component; actions go through Salesforce APIs with confirmation.
> - Respect Salesforce permissions and log usage.

**Q173.** Extended thinking improves accuracy 8% but triples latency. Present the trade-off decision to the business.

<!-- answer -->
> **Answer:**
>
> - Show the numbers: +8% accuracy, 3× latency, and the cost change.
> - Show what an error costs the business vs. what waiting costs.
> - Options: use higher effort only for high-value or hard requests; keep fast mode for simple ones.
> - Recommend the option with the best value, and test it with users.

**Q174.** Design a Claude integration for a customer whose data must never leave their VPC.

<!-- answer -->
> **Answer:**
>
> - Use Claude through the customer's cloud: **Bedrock** (AWS) or **Vertex AI** (Google Cloud) or Foundry (Azure), with **private endpoints** so traffic stays on the private network.
> - Keep data stores, retrieval, and logs inside the VPC.
> - Note: the model runs in the cloud provider's service, not inside the customer's VPC — confirm that this meets their requirement.

**Q175.** Your Claude-based agent has a 4% rate of taking a wrong action. Design the containment architecture.

<!-- answer -->
> **Answer:**
>
> - Require approval for risky actions.
> - Validate every action in code (rules, limits).
> - Use dry-run/preview before execution.
> - Limit permissions and the number of changes.
> - Make actions reversible and keep undo logs.
> - Monitor for unusual actions and stop the agent automatically.

**Q176.** A prompt works in testing and fails in production 20% of the time. List the likely causes in priority order.

<!-- answer -->
> **Answer:** Most likely causes, in order:
>
> 1. **Inputs differ** — real data is longer, messier, or different from test data.
> 2. **Context differences** — production adds history, documents, or tools that confuse the model.
> 3. **Limits** — `max_tokens` too low, timeouts, rate limits.
> 4. **Different model or settings** in production.
> 5. **Bugs** in prompt assembly (missing variables, wrong order).
> 6. Test set too small or too easy.

**Q177.** Design a system that uses Claude to generate code, run it, and self-correct, with safety boundaries.

<!-- answer -->
> **Answer:**
>
> - Claude writes code → code runs in an **isolated sandbox** (no network, no secrets, CPU/memory/time limits) — for example the code execution tool.
> - Errors and test results go back to Claude to fix.
> - Limit the number of attempts.
> - Code that will be used in real systems needs tests and human review.
> - Never run generated code with production access.

**Q178.** Migrate a 3,000-line monolithic prompt into a maintainable structure. What is your method?

<!-- answer -->
> **Answer:**
>
> 1. Read and list all instructions; group them by purpose.
> 2. Remove duplicates, outdated rules, and things the model does by default.
> 3. Split into modules: core rules, task-specific sections, examples, and formats.
> 4. Store modules separately; build the final prompt from them.
> 5. Test each change with an eval set to keep behavior the same.

**Q179.** Design a Claude-based system that must handle 12 languages with consistent quality.

<!-- answer -->
> **Answer:**
>
> - Write the system prompt in one language; tell Claude to answer in the user's language.
> - Use multilingual retrieval.
> - Build an eval set for each of the 12 languages.
> - Have native speakers review samples.
> - Track quality per language and fix the weakest.

**Q180.** A customer is hitting rate limits at peak. Design the queuing and backpressure architecture.

<!-- answer -->
> **Answer:**
>
> - Put requests in a queue in front of Claude.
> - Workers send requests at a rate that matches the limits (token bucket).
> - Prioritize interactive traffic; delay batch work (or move it to the Batch API).
> - When the queue is too long, return "busy, try again" quickly.
> - Request higher limits and use caching to reduce token usage.

**Q181.** Design an approach to A/B test two Claude system prompts in production with real users.

<!-- answer -->
> **Answer:**
>
> - Randomly assign users to prompt A or B (sticky per user).
> - Log the prompt version with every request.
> - Choose a main metric (resolution rate, thumbs up).
> - Calculate sample size; run until reached.
> - Compare with statistical tests; check safety metrics too.

**Q182.** A regulator asks how you prevent the assistant from giving financial advice. Show your architecture.

<!-- answer -->
> **Answer:**
>
> - The system prompt defines what the assistant may and may not say.
> - An output classifier checks for personal investment recommendations and blocks them.
> - Approved content and templates for financial information.
> - Questions asking for advice are routed to licensed advisors.
> - All conversations logged and reviewed by compliance.

**Q183.** Design a Claude-powered triage system for 20,000 daily support tickets with human escalation.

<!-- answer -->
> **Answer:**
>
> - Claude (a fast, cheap tier) classifies each ticket: category, priority, sentiment, and suggested team.
> - Use structured output.
> - High-confidence, low-risk tickets are routed automatically; others go to humans.
> - Use the Batch API for non-urgent backlogs.
> - Measure accuracy and improve with feedback.

**Q184.** Your tool-use success rate is 91% and the business needs 99%. Where do you look and in what order?

<!-- answer -->
> **Answer:** Look in this order:
>
> 1. **Tool descriptions** — are they clear? When to use, when not?
> 2. **Too many or similar tools** — reduce and rename.
> 3. **Input schemas** — use `strict: true` and clear parameter descriptions.
> 4. **Error handling** — return clear error messages so Claude can recover.
> 5. **Context** — does Claude have the info it needs?
> 6. **Model and effort** — try a stronger model or higher effort.
> 7. Add human approval or fallbacks for the remaining failures.

**Q185.** Design the observability stack for a Claude application: what do you log, trace, and alert on?

<!-- answer -->
> **Answer:**
>
> - **Log:** request ID, model, prompt version, tokens (including cache reads), cost, latency, stop reason, tool calls, errors.
> - **Trace:** each step (retrieval, model call, tools) with OpenTelemetry.
> - **Alert on:** error rates, 429/529 spikes, latency, cost spikes, refusal-rate changes, quality score drops.
> - Dashboards for usage, cost, and quality.

**Q186.** A customer wants to fine-tune. Talk them through whether they should, and what you'd do instead.

<!-- answer -->
> **Answer:** Ask: what problem are you trying to fix?
>
> - Facts or company knowledge → use **RAG**, not fine-tuning.
> - Format or style → try better prompts, examples, and structured outputs.
> - Cost or speed → try a smaller model, caching, and lower effort.
>
> Fine-tuning costs time and money, needs data, and must be redone for new models. Try these cheaper options first and measure.

**Q187.** Design a Claude architecture for a workload that mixes real-time chat and nightly batch processing.

<!-- answer -->
> **Answer:**
>
> - **Real-time chat:** streaming Messages API, fast model, prompt caching.
> - **Nightly batch:** Message Batches API (about half price).
> - Share prompts, tools, and evaluation between both.
> - Separate rate-limit budgets so batch work never slows chat.

**Q188.** Present the technical differentiation of Claude to a CTO who is currently standardized on another provider.

<!-- answer -->
> **Answer:** Focus on the CTO's needs:
>
> - Show results on **their own tasks** (a quick eval).
> - Strengths: strong coding and agentic work, long context, tool use, safety, and enterprise features (caching, batch, citations, structured outputs).
> - Available through their cloud (Bedrock, Vertex, Foundry) — easy procurement and security.
> - Suggest a low-risk pilot alongside the current provider using a gateway, so switching costs stay low.

**Q189.** Design a Claude-based agent that operates on a customer's file system with least-privilege guarantees.

<!-- answer -->
> **Answer:**
>
> - Give the agent access only to one specific folder (sandbox or container).
> - Read-only by default; write access only where needed.
> - No access to secrets, system files, or the network unless required.
> - Require approval for deletes or overwrites.
> - Log every file action; keep backups.
>
> (The Agent SDK and Claude Code have built-in permission settings to help with this.)

**Q190.** Build the 90-day plan to take a Claude proof-of-concept to production at enterprise scale.

<!-- answer -->
> **Answer:**
>
> - **Days 1–30:** set production goals and metrics; build an eval set; security and legal review; choose the platform (API, Bedrock, or Vertex).
> - **Days 31–60:** production architecture (gateway, logging, guardrails, caching), integrations, load testing, pilot with real users.
> - **Days 61–90:** fix issues, monitoring and alerts, runbooks, cost controls, gradual rollout to all users, and handover to the operations team.

---

[↑ Back to contents](#contents)

<a id="section-3"></a>

## Section 3 — GPT, Multi-Model & Model Selection (Q191–Q260)

### 3.1 Foundational (Q191–Q215)

**Q191.** What are the practical differences between the major frontier model families for enterprise work?

**Q192.** Explain the difference between a base model, an instruct model, and a reasoning model.

**Q193.** What is the difference between open-weight and open-source models?

**Q194.** Explain how tokenization differences between providers affect cost comparisons.

**Q195.** What is the difference between structured outputs and function calling in the OpenAI API?

**Q196.** How do embeddings models differ from chat models architecturally?

**Q197.** What is a mixture-of-experts model and why does it matter for cost?

**Q198.** Explain context window vs. effective context — why do they differ?

**Q199.** What is model distillation and when is it the right enterprise answer?

**Q200.** Define quantization and its trade-offs for self-hosted models.

**Q201.** What is the difference between LoRA fine-tuning and full fine-tuning?

**Q202.** Explain what a model card is and what an architect should extract from one.

**Q203.** What are the main serving frameworks for open-weight models?

**Q204.** What is speculative decoding and what problem does it solve?

**Q205.** Explain the difference between latency, time-to-first-token, and tokens-per-second.

**Q206.** What is a router model and where does it sit in an architecture?

**Q207.** Define benchmark contamination and why it affects your model selection.

**Q208.** What is the difference between a provider SLA and a model quality guarantee?

**Q209.** Explain multimodal capability differences and when they matter architecturally.

**Q210.** What is an embedding dimension and how does it affect vector DB cost?

**Q211.** What is the role of a reranker model?

**Q212.** Explain the difference between a small language model and a frontier model in deployment terms.

**Q213.** What does "model provider abstraction layer" mean and what does it typically get wrong?

**Q214.** What is a model gateway and how does it differ from an API gateway?

**Q215.** Explain provisioned throughput vs. on-demand inference.

### 3.2 Intermediate & Scenario (Q216–Q260)

**Q216.** Design a model selection framework you'd hand to 20 application teams.

**Q217.** How do you compare two models fairly when they have different tokenizers and pricing units?

**Q218.** Design a multi-model routing strategy based on task complexity.

**Q219.** When is self-hosting an open-weight model genuinely cheaper than an API? Show the math.

**Q220.** How do you architect an abstraction layer that doesn't reduce every model to the lowest common denominator?

**Q221.** A team wants to use five different models across five features. Argue for or against consolidation.

**Q222.** Design a migration plan from one model provider to another for 30 production prompts.

**Q223.** How do you handle the fact that prompts are not portable across model families?

**Q224.** Design an evaluation harness that scores candidate models on your actual workload, not benchmarks.

**Q225.** What is your approach to shadow-testing a new model against production traffic?

**Q226.** How do you decide when a smaller model plus retrieval beats a larger model alone?

**Q227.** Design a cost/quality/latency scoring model for choosing among six candidate models.

**Q228.** How would you handle a provider price change that breaks your unit economics?

**Q229.** Design an architecture that uses a cheap model to triage and an expensive model to resolve.

**Q230.** What is your approach to multi-provider redundancy without doubling maintenance cost?

**Q231.** How do you evaluate whether reasoning models are worth their latency for a given use case?

**Q232.** Design a strategy for using open-weight models for PII-sensitive steps and hosted APIs elsewhere.

**Q233.** How do you convince a team that their fine-tuning project should be a RAG project?

**Q234.** Design the GPU capacity plan for a self-hosted model serving 500 concurrent users.

**Q235.** `[AWS]` Design a Bedrock-based multi-model architecture with cross-region failover.

**Q236.** `[GOOG]` Design a Vertex AI architecture that mixes first-party and third-party models.

**Q237.** `[MSFT]` Design an Azure OpenAI deployment across three regions with quota management.

**Q238.** `[OAI]` A customer wants to migrate 200 prompts from another provider. Design the process and the eval gates.

**Q239.** How do you handle a model upgrade that improves benchmarks but regresses your specific use case?

**Q240.** Design an architecture that lets you swap the model behind a feature with zero application changes.

**Q241.** A team reports that a newer, better model produces worse results. Diagnose.

**Q242.** Design the deprecation runbook for a model your platform will retire in 90 days.

**Q243.** How would you architect for a future where models get 10x cheaper every 18 months?

**Q244.** Design a hybrid architecture: frontier model for reasoning, fine-tuned small model for extraction.

**Q245.** What is your framework for deciding fine-tune vs. RAG vs. prompt vs. tool?

**Q246.** How do you benchmark models on latency in a way that reflects real user experience?

**Q247.** Design a strategy for handling different providers' rate limits inside one gateway.

**Q248.** How do you handle the fact that different models have different safety refusal boundaries?

**Q249.** Design an approach to detect silent model behavior changes in production.

**Q250.** A customer insists on the "best model" for everything. Reframe the conversation architecturally.

**Q251.** Design a multi-model system where outputs from two models are compared for high-stakes decisions.

**Q252.** How do you architect for models with vastly different context windows behind one interface?

**Q253.** Design a caching strategy that works across multiple model providers.

**Q254.** How do you handle model-specific features (caching, thinking, citations) inside a provider-agnostic layer?

**Q255.** Design an internal "model catalog" service: what metadata does each entry carry?

**Q256.** What is your approach to a customer who wants only open-weight models for sovereignty reasons?

**Q257.** Design an evaluation that determines whether a reasoning model justifies 5x the cost.

**Q258.** How would you architect for on-device or edge inference alongside cloud inference?

**Q259.** Design a plan to reduce your model portfolio from 11 models to 3 without breaking teams.

**Q260.** Present a model strategy recommendation to an executive committee. What are your three slides?

---

[↑ Back to contents](#contents)

<a id="section-4"></a>

## Section 4 — RAG & Enterprise Knowledge (Q261–Q380)

### 4.1 Foundational (Q261–Q295)

**Q261.** Explain the full RAG pipeline from document ingestion to grounded answer.

**Q262.** What problem does RAG solve that fine-tuning does not?

**Q263.** What is chunking and why is chunk size a quality decision, not a technical one?

**Q264.** Explain fixed-size, recursive, semantic, and structure-aware chunking.

**Q265.** What is chunk overlap and what does too much overlap cost you?

**Q266.** Define embedding, vector, and cosine similarity in plain language.

**Q267.** What is an ANN index and how does it differ from exact nearest-neighbor search?

**Q268.** Compare HNSW and IVF-PQ indexes.

**Q269.** What is hybrid search and why does it usually beat pure vector search?

**Q270.** Explain BM25 and why keyword search still matters.

**Q271.** What is a reranker and where does it sit in the pipeline?

**Q272.** Define recall@k and precision@k for retrieval.

**Q273.** What is Mean Reciprocal Rank and when do you use it?

**Q274.** Explain the difference between retrieval failure and generation failure.

**Q275.** What is metadata filtering and why is it essential in enterprise RAG?

**Q276.** Define document-level vs. chunk-level permissions.

**Q277.** What is query rewriting and why does it help?

**Q278.** Explain HyDE (hypothetical document embeddings).

**Q279.** What is multi-query retrieval?

**Q280.** Define contextual retrieval and the problem it solves.

**Q281.** What is a parent-child (small-to-big) chunking strategy?

**Q282.** Explain graph RAG and when it outperforms vector RAG.

**Q283.** What is an agentic RAG pattern?

**Q284.** Define "lost in the middle" and its implications for context assembly.

**Q285.** What is a grounding score and how would you compute one?

**Q286.** Explain citation generation and why span-level citations are harder than document-level.

**Q287.** What is a knowledge cutoff and how does RAG interact with it?

**Q288.** Define freshness SLA for a knowledge base.

**Q289.** What is incremental indexing vs. full reindexing?

**Q290.** Explain the difference between a vector database and a vector index in an existing database.

**Q291.** What is a semantic cache and how does it differ from an exact-match cache?

**Q292.** Define the role of an ETL/ELT pipeline in RAG.

**Q293.** What is OCR's role in enterprise RAG and where does it break?

**Q294.** Explain table extraction challenges in PDF-heavy corpora.

**Q295.** What is the difference between a document store and a vector store in a RAG architecture?

### 4.2 Intermediate (Q296–Q340)

**Q296.** Design a RAG architecture for 10 million documents across 6 source systems.

**Q297.** How do you enforce per-user document-level access control at retrieval time?

**Q298.** Design the chunking strategy for legal contracts with nested clauses.

**Q299.** Design the chunking strategy for API documentation with code samples.

**Q300.** How do you handle tables and charts inside PDFs in a RAG pipeline?

**Q301.** What is your approach to deduplicating near-identical documents across systems?

**Q302.** Design a re-indexing strategy that doesn't take the system offline.

**Q303.** How do you evaluate a RAG system end to end — what are the metrics at each stage?

**Q304.** Design a golden dataset for RAG evaluation. How many examples and how do you source them?

**Q305.** How do you diagnose whether a bad answer came from retrieval or generation?

**Q306.** Design an approach to handle queries the knowledge base cannot answer.

**Q307.** How would you architect multi-hop question answering?

**Q308.** Design a RAG system for a knowledge base that changes 5,000 times per day.

**Q309.** What is your approach to handling conflicting information across two source systems?

**Q310.** Design a strategy for versioned documents where users may need the version as of a past date.

**Q311.** How do you handle multilingual corpora — translate, multilingual embeddings, or per-language indexes?

**Q312.** Design a hybrid search implementation and explain how you'd tune the fusion weights.

**Q313.** How do you decide top-k, and how would you make it adaptive?

**Q314.** Design a context assembly strategy that respects a token budget across retrieved chunks and history.

**Q315.** How do you handle a corpus where 60% of documents are outdated but not deleted?

**Q316.** Design an approach for RAG over structured data (SQL databases) rather than documents.

**Q317.** When would you use text-to-SQL instead of vector retrieval, and what are its failure modes?

**Q318.** Design an architecture combining structured and unstructured retrieval in one answer.

**Q319.** How do you architect RAG when the source of truth is a live API rather than a document store?

**Q320.** Design the ingestion pipeline for SharePoint, Confluence, and Google Drive with permission sync.

**Q321.** How do you keep vector store permissions in sync when a user changes roles?

**Q322.** Design a strategy for handling deleted source documents and their embeddings.

**Q323.** What is your approach to embedding model upgrades that require full reindexing?

**Q324.** Design an evaluation that catches retrieval regressions in CI.

**Q325.** How would you build a feedback loop from user thumbs-down to retrieval improvement?

**Q326.** Design a chunk enrichment pipeline: what metadata do you add and how?

**Q327.** How do you handle very long documents where the answer requires the whole document?

**Q328.** Design a summarization-index tier for a corpus that is too large for direct retrieval.

**Q329.** What is your approach to reducing the cost of a RAG system that retrieves 20 chunks per query?

**Q330.** Design an approach where retrieval quality differs by document type.

**Q331.** How do you architect RAG for a customer with 400 SharePoint sites and inconsistent metadata?

**Q332.** Design a system that tells the user when its answer is low-confidence.

**Q333.** How do you prevent prompt injection through retrieved documents?

**Q334.** Design a strategy to detect and handle poisoned or adversarial content in the corpus.

**Q335.** How would you architect a RAG system that must cite regulatory sources exactly?

**Q336.** Design the caching layers for a RAG system and where each one sits.

**Q337.** How do you handle queries that are conversational follow-ups requiring prior turn context?

**Q338.** Design a retrieval strategy for a corpus with heavy acronym and jargon usage.

**Q339.** How would you architect RAG for a customer with 200TB of data where only 2% is ever queried?

**Q340.** Design an approach for retrieval over images and diagrams.

### 4.3 Advanced / Scenario (Q341–Q380)

**Q341.** Users say the assistant "makes things up." Walk through your diagnostic sequence.

**Q342.** Retrieval recall is 94% but answer quality is poor. What is happening and how do you fix it?

**Q343.** A pilot worked on 500 documents and fails on 500,000. Explain what broke and redesign.

**Q344.** Design a RAG architecture with a 300ms retrieval budget and a 2s total latency budget.

**Q345.** A customer's vector DB costs more than their model spend. Redesign the economics.

**Q346.** Design a RAG system where different business units cannot see each other's documents but share an index.

**Q347.** Your embeddings are 3 months stale relative to source systems. Design the fix and the monitoring.

**Q348.** Design a RAG evaluation program with human raters: sampling, rubric, and inter-rater agreement.

**Q349.** A legal team requires that no answer be given without a citation. Architect the enforcement.

**Q350.** Design a RAG architecture that supports both natural language questions and Boolean expert search.

**Q351.** `[MSFT]` Design an enterprise RAG solution on Azure AI Search for a 100,000-employee company.

**Q352.** `[AWS]` Design a RAG architecture on AWS with OpenSearch, Bedrock, and S3, including permission propagation.

**Q353.** `[GOOG]` Design a RAG system on Google Cloud with Vertex AI Search and BigQuery-sourced metadata.

**Q354.** `[SFDC]` Design RAG over Salesforce Knowledge, Cases, and attachments with sharing-rule fidelity.

**Q355.** `[ANTH]` Design a citation-grounded RAG system where every sentence traces to a source span.

**Q356.** `[OAI]` Design a RAG system that must scale from 100 to 100,000 queries per minute in 6 months.

**Q357.** A customer's corpus is 70% duplicated boilerplate. Design the ingestion fix.

**Q358.** Design a system where retrieved context must be redacted per user before reaching the model.

**Q359.** Your RAG system is accurate but users don't trust it. Architect for trust, not just accuracy.

**Q360.** Design a strategy for continuous corpus quality improvement driven by production queries.

**Q361.** Two retrieval strategies each win 50% of the time. Design the router that picks between them.

**Q362.** Design a RAG system that can explain why it did not find an answer.

**Q363.** A customer demands 99% accuracy on factual questions. Is that achievable? Design toward it and state the honest ceiling.

**Q364.** Design an architecture for RAG over a corpus containing conflicting policy versions across regions.

**Q365.** Design a chunking and retrieval strategy for source code repositories.

**Q366.** Design RAG for a call center where source material is 2 million transcribed calls.

**Q367.** Your reranker adds 400ms. Justify or eliminate it with data.

**Q368.** Design a system where the knowledge base is user-editable and must not degrade retrieval.

**Q369.** Design a rollback strategy for a bad index deployment.

**Q370.** Design an approach to measure the business value of RAG improvements, not just retrieval metrics.

**Q371.** A single 900-page document must be queryable at clause level. Architect it.

**Q372.** Design an approach for RAG when 40% of queries are actually navigational, not informational.

**Q373.** Design a RAG architecture that degrades gracefully when the vector DB is unavailable.

**Q374.** Design an approach to handle "compare X and Y" queries that require two separate retrievals.

**Q375.** Design a knowledge graph layer on top of an existing vector store, and justify the added complexity.

**Q376.** Design the migration path from a keyword search portal to a RAG assistant without a big-bang cutover.

**Q377.** Design a RAG system for time-series and numeric data where semantic similarity is meaningless.

**Q378.** Present the RAG architecture trade-off between quality and cost to a CFO in business terms.

**Q379.** Design a RAG platform used by 30 internal teams: what is shared and what is per-team?

**Q380.** Whiteboard a complete enterprise RAG reference architecture including ingestion, retrieval, generation, evaluation, and governance.

---

[↑ Back to contents](#contents)

<a id="section-5"></a>

## Section 5 — Agents & Agentic Systems (Q381–Q490)

### 5.1 Foundational (Q381–Q410)

**Q381.** Define an AI agent in a way that distinguishes it from a prompt chain.

**Q382.** What is the agent loop, step by step?

**Q383.** Explain the ReAct pattern.

**Q384.** What is the difference between a tool, a function, and a skill?

**Q385.** Define planning, execution, and reflection phases in an agent.

**Q386.** What is a multi-agent system and what problem does it solve that a single agent doesn't?

**Q387.** Explain the orchestrator-worker pattern.

**Q388.** What is the difference between hierarchical and peer-to-peer agent topologies?

**Q389.** Define agent memory: short-term, long-term, episodic, semantic.

**Q390.** What is a scratchpad and why does it matter?

**Q391.** Explain the concept of tool selection accuracy.

**Q392.** What is a terminal condition in an agent loop and why must it be explicit?

**Q393.** Define human-in-the-loop vs. human-on-the-loop.

**Q394.** What is an approval gate and where does it belong in an agent architecture?

**Q395.** Explain the difference between deterministic workflows and agentic workflows.

**Q396.** What is MCP and what does it standardize for agents?

**Q397.** Explain MCP tools vs. resources vs. prompts.

**Q398.** What is a computer-use agent and what are its risks?

**Q399.** Define agent handoff and the state it must carry.

**Q400.** What is a subagent and when should the lead agent spawn one?

**Q401.** Explain context isolation between agents and why it matters.

**Q402.** What is a guardrail agent?

**Q403.** Define the difference between agent autonomy levels.

**Q404.** What is a trajectory and how is it used in evaluation?

**Q405.** Explain idempotency in the context of agent tool calls.

**Q406.** What is a compensating action and why do agents need them?

**Q407.** Define the "many small tools vs. few powerful tools" trade-off.

**Q408.** What is tool description quality and how does it affect accuracy?

**Q409.** Explain the risk of unbounded recursion in agent systems.

**Q410.** What is a sandbox and what belongs inside one for a code-executing agent?

### 5.2 Intermediate (Q411–Q455)

**Q411.** Design an agent that resolves customer support tickets across three systems.

**Q412.** How do you decide when a use case needs an agent vs. a workflow with LLM steps?

**Q413.** Design the tool schema for an agent that manages calendar scheduling.

**Q414.** How do you handle a tool that fails intermittently inside an agent loop?

**Q415.** Design a retry and backoff strategy that doesn't cause duplicate side effects.

**Q416.** How would you architect approval gates for actions above a monetary threshold?

**Q417.** Design the permission model for an agent acting on behalf of a user.

**Q418.** Explain how OAuth token delegation works for an agent calling third-party APIs.

**Q419.** How do you prevent an agent from exceeding a cost budget within a single session?

**Q420.** Design a multi-agent system for enterprise research: what are the agents and their contracts?

**Q421.** How do you handle state when an agent's task spans hours or days?

**Q422.** Design a durable execution model for long-running agents.

**Q423.** How do you architect agent observability — what does a trace contain?

**Q424.** Design an evaluation framework for agents that measures more than final-answer accuracy.

**Q425.** How do you test an agent whose behavior depends on live external systems?

**Q426.** Design a mocking strategy for agent tools in CI.

**Q427.** How do you handle conflicting instructions between the system prompt and a retrieved document?

**Q428.** Design the architecture for an agent with 40 available tools without degrading selection accuracy.

**Q429.** What is your approach to dynamic tool loading based on task context?

**Q430.** Design an MCP server architecture for an enterprise with 25 internal systems.

**Q431.** How do you secure an MCP server that exposes write operations?

**Q432.** Design an agent that can pause, ask a clarifying question, and resume.

**Q433.** How do you handle agents that need to operate across organizational trust boundaries?

**Q434.** Design an audit log format for agent actions that satisfies a compliance auditor.

**Q435.** How would you architect rollback for an agent that performed 6 actions before failing on the 7th?

**Q436.** Design a supervisor pattern that detects and halts a misbehaving agent.

**Q437.** How do you handle non-determinism when the business demands repeatable processes?

**Q438.** Design a system where agents hand off to human operators mid-task.

**Q439.** How do you architect agent-to-agent communication across teams with different owners?

**Q440.** Design a memory architecture for an agent that supports a user over 12 months.

**Q441.** How do you prevent memory poisoning in a long-lived agent?

**Q442.** Design a cost attribution model for multi-agent workflows.

**Q443.** How do you decide parallel vs. sequential subagent execution?

**Q444.** Design an agent that must operate under a strict 30-second wall-clock limit.

**Q445.** How would you architect a fleet of 500 concurrent agents?

**Q446.** Design the queueing and scheduling layer for asynchronous agent workloads.

**Q447.** How do you handle partial failure in a parallel multi-agent fan-out?

**Q448.** Design an approach to caching within agent loops.

**Q449.** How do you architect an agent framework choice — build vs. adopt? Name your criteria.

**Q450.** Design a migration from a chatbot to an agentic system without breaking existing users.

**Q451.** How would you introduce agents into a process governed by SOX controls?

**Q452.** Design guardrails that prevent an agent from taking irreversible actions.

**Q453.** How do you evaluate tool-call correctness separately from reasoning correctness?

**Q454.** Design an approach for agents to operate on stale or eventually-consistent data.

**Q455.** How do you architect an agent that must explain its plan before executing it?

### 5.3 Advanced / Scenario (Q456–Q490)

**Q456.** `[ANTH]` Design a multi-agent system for enterprise financial close with full auditability.

**Q457.** `[AWS]` Design an agent architecture on AWS with Step Functions, Lambda, and Bedrock Agents.

**Q458.** `[MSFT]` Design an agent that spans Microsoft 365, Dynamics, and a legacy ERP.

**Q459.** `[SFDC]` Design an agentic solution over Salesforce with Apex, Flow, and external API actions.

**Q460.** `[GOOG]` Design an agent system serving consumers at 50,000 QPS with strict safety requirements.

**Q461.** `[OAI]` A customer's agent works in demos and fails in production. Diagnose systematically.

**Q462.** An agent deleted production records it shouldn't have. Conduct the post-incident architecture review.

**Q463.** Your agent's task completion rate is 62%. Design the improvement program.

**Q464.** Design an agent system where the cost per task must stay under $0.40.

**Q465.** An agent takes 14 minutes for a task users expect in 2. Redesign.

**Q466.** Design a multi-agent architecture where agents are owned by different vendors.

**Q467.** Design the trust and verification model when one agent consumes another's output.

**Q468.** A customer wants full autonomy; risk wants full approval. Design the middle ground.

**Q469.** Design an agent that negotiates with an external party's agent. What controls do you add?

**Q470.** Your agents make redundant tool calls, tripling cost. Diagnose and fix.

**Q471.** Design an architecture where agent capabilities are gated by user entitlement.

**Q472.** Design an evaluation suite of 200 agent trajectories: how do you build and maintain it?

**Q473.** Design an agent system that handles 6 concurrent tenants with strict isolation.

**Q474.** Design the incident response runbook for an agent behaving anomalously in production.

**Q475.** Design a canary deployment strategy for agent prompt and tool changes.

**Q476.** Design an agent that must comply with a "no autonomous customer contact" policy.

**Q477.** Design an approach to detect an agent stuck in a reasoning loop, in real time.

**Q478.** Design an agent architecture for a warehouse operations system with physical-world consequences.

**Q479.** A tool's API changes without notice and agents fail silently. Design the detection layer.

**Q480.** Design a contract-testing approach between agents and the tools they call.

**Q481.** Design the architecture for agent skills that non-engineers can author safely.

**Q482.** Design an approach for agents that must work with an unreliable legacy mainframe interface.

**Q483.** Design a system where agent decisions must be reviewable by a compliance officer weeks later.

**Q484.** Design agent orchestration when three specialist agents disagree.

**Q485.** Design an agent architecture that supports both synchronous chat and asynchronous background work.

**Q486.** Present the ROI case for replacing an RPA estate with agents. What are the risks you name upfront?

**Q487.** Design an agent system that degrades to a deterministic workflow when confidence is low.

**Q488.** Design the security architecture for agents with database write access.

**Q489.** Whiteboard a complete enterprise agent platform: runtime, tools, memory, evaluation, governance, observability.

**Q490.** Design the 12-month roadmap from a single agent pilot to an enterprise agent platform.

---

[↑ Back to contents](#contents)

<a id="section-6"></a>

## Section 6 — APIs & Integration (Q491–Q570)

### 6.1 Foundational (Q491–Q515)

**Q491.** Describe the anatomy of an LLM API request and response.

**Q492.** What is the difference between synchronous, streaming, and batch inference APIs?

**Q493.** Explain server-sent events and why LLM APIs use them.

**Q494.** What HTTP status codes should an LLM client handle explicitly?

**Q495.** Explain exponential backoff with jitter and why jitter matters.

**Q496.** What is idempotency and how do you implement it for a non-deterministic API?

**Q497.** Define rate limiting by requests, tokens, and concurrency.

**Q498.** What is a token bucket vs. a leaky bucket algorithm?

**Q499.** Explain the difference between a hard rate limit and a soft quota.

**Q500.** What is API versioning and how should an AI platform handle it?

**Q501.** Define a webhook and when you'd use one instead of polling.

**Q502.** Explain OAuth 2.0 authorization code flow vs. client credentials flow.

**Q503.** What is a service account and when is it the wrong choice?

**Q504.** Define token exchange and on-behalf-of flows.

**Q505.** What is mTLS and when would you require it?

**Q506.** Explain the difference between an API key, a bearer token, and a signed request.

**Q507.** What is a circuit breaker and what states does it have?

**Q508.** Define bulkhead isolation.

**Q509.** What is a dead letter queue and where does it fit in an AI pipeline?

**Q510.** Explain the difference between at-least-once and exactly-once delivery.

**Q511.** What is backpressure and how do you signal it to callers?

**Q512.** Define an API contract and how you'd test it.

**Q513.** What is GraphQL's relevance, if any, to AI APIs?

**Q514.** Explain gRPC vs. REST for inference services.

**Q515.** What is an OpenAPI spec's role in tool definition for agents?

### 6.2 Intermediate & Scenario (Q516–Q570)

**Q516.** Design an AI gateway: what are its responsibilities?

**Q517.** How do you implement per-tenant token quotas in a gateway?

**Q518.** Design a request routing layer that considers model health, cost, and latency.

**Q519.** How do you handle streaming responses through a gateway without losing observability?

**Q520.** Design a retry strategy for streaming requests that fail mid-stream.

**Q521.** How do you architect timeouts across a chain of five services ending in an LLM call?

**Q522.** Design an approach for handling long-running inference behind a synchronous HTTP API.

**Q523.** How do you expose an AI capability as an internal API that 40 teams can consume?

**Q524.** Design the SDK you'd give internal teams. What does it hide and what does it expose?

**Q525.** How do you handle API contract changes when consumers are agents, not humans?

**Q526.** Design an approach to convert 300 existing REST endpoints into agent-usable tools.

**Q527.** How would you decide which endpoints become MCP tools and which stay REST-only?

**Q528.** Design an integration between an LLM application and an event-driven architecture.

**Q529.** How do you handle ordering guarantees when AI processing is asynchronous?

**Q530.** Design an approach for AI-driven writes into a system of record with optimistic locking.

**Q531.** How do you architect an integration when the source system rate-limits you at 10 requests/second?

**Q532.** Design a bulk data synchronization pattern between a SaaS system and a vector store.

**Q533.** How do you handle schema drift in an upstream API that your agent depends on?

**Q534.** Design an anti-corruption layer between an AI platform and a legacy ERP.

**Q535.** How would you architect an integration where the legacy system only supports flat-file exchange?

**Q536.** Design a webhook receiver that handles bursts of 100,000 events triggered by an AI action.

**Q537.** How do you secure webhooks from spoofing?

**Q538.** Design a callback architecture for asynchronous batch inference completion.

**Q539.** How do you handle partial success in a bulk API call to a model provider?

**Q540.** Design an approach for API cost attribution down to the end user.

**Q541.** How do you architect multi-region API routing for data residency compliance?

**Q542.** Design an approach for API-level canary releases of a new model version.

**Q543.** How do you handle a provider's breaking API change with 100 downstream consumers?

**Q544.** Design the error taxonomy your AI API returns. What do consumers need to distinguish?

**Q545.** How do you architect graceful degradation when a dependency's latency spikes 10x?

**Q546.** Design a request coalescing strategy for identical concurrent queries.

**Q547.** How do you handle authentication for an agent that acts as multiple different users?

**Q548.** Design an approach to propagate user identity through a chain: UI → gateway → agent → tool → system of record.

**Q549.** How do you prevent the confused-deputy problem in an AI integration layer?

**Q550.** Design an API design review checklist specifically for AI-consumed APIs.

**Q551.** `[SFDC]` Design the integration architecture between an LLM platform and Salesforce using Platform Events and REST.

**Q552.** `[SFDC]` How do you handle Salesforce governor limits when an agent triggers bulk operations?

**Q553.** `[MSFT]` Design an integration with Microsoft Graph including permission scoping and throttling.

**Q554.** `[AWS]` Design an event-driven AI pipeline with EventBridge, SQS, Lambda, and Bedrock.

**Q555.** `[GOOG]` Design an integration using Pub/Sub and Cloud Run for asynchronous AI processing.

**Q556.** `[ANTH]` Design an MCP server that fronts three internal systems, including auth and error semantics.

**Q557.** `[OAI]` Design a public-facing API for an AI product with tiered rate limits and abuse protection.

**Q558.** An integration works for 99% of records and fails for a specific 1%. Design your investigation.

**Q559.** Design an approach for replaying failed AI processing without duplicating side effects.

**Q560.** How do you architect testing for an integration you cannot call in a test environment?

**Q561.** Design an approach to migrate integrations from point-to-point to a hub model.

**Q562.** How do you handle a downstream system that returns 200 OK with an error body?

**Q563.** Design the observability for an integration chain spanning six systems.

**Q564.** How do you handle very large payloads (50MB documents) through an API chain?

**Q565.** Design an approach for streaming a model response into a downstream system incrementally.

**Q566.** How do you architect for a partner that can only consume a nightly file?

**Q567.** Design an integration pattern for AI results that must reach five consumers with different formats.

**Q568.** How do you version tools exposed to agents when older agents still depend on the old shape?

**Q569.** Design the deprecation policy for AI APIs consumed by autonomous agents.

**Q570.** Whiteboard the complete integration architecture for an AI assistant that reads and writes across CRM, ITSM, and HR systems.

---

[↑ Back to contents](#contents)

<a id="section-7"></a>

## Section 7 — Security (Q571–Q660)

### 7.1 Foundational (Q571–Q600)

**Q571.** What is prompt injection and how does it differ from jailbreaking?

**Q572.** Explain direct vs. indirect prompt injection.

**Q573.** What is the OWASP Top 10 for LLM Applications? Name and explain each.

**Q574.** Define the lethal trifecta: private data, untrusted content, and external communication.

**Q575.** What is data exfiltration via model output, and how does it happen?

**Q576.** Explain training data extraction risk.

**Q577.** What is model inversion?

**Q578.** Define excessive agency in the OWASP LLM context.

**Q579.** What is insecure output handling and give a concrete example.

**Q580.** Explain supply chain risk for AI systems, including model and dataset provenance.

**Q581.** What is a system prompt leak and how serious is it?

**Q582.** Define a denial-of-wallet attack.

**Q583.** What is a sponge example?

**Q584.** Explain the risk of tool poisoning in MCP.

**Q585.** What is a rug-pull attack on an MCP server?

**Q586.** Define confused deputy in an agent context.

**Q587.** What is Zero Trust and how do its principles apply to AI systems?

**Q588.** Explain least privilege for an AI agent's credentials.

**Q589.** What is a data classification scheme and how does it drive AI controls?

**Q590.** Define tokenization vs. encryption vs. redaction for sensitive data.

**Q591.** What is a DLP control and where does it sit in an AI architecture?

**Q592.** Explain the difference between encryption in transit, at rest, and in use.

**Q593.** What is a customer-managed key and why do enterprises ask for it?

**Q594.** Define zero data retention and what it does and does not guarantee.

**Q595.** What is an input guardrail vs. an output guardrail?

**Q596.** Explain constitutional or policy-based filtering.

**Q597.** What is red teaming for AI systems?

**Q598.** Define an AI bill of materials.

**Q599.** What is secrets management and how do agents complicate it?

**Q600.** Explain the security implications of code execution tools.

### 7.2 Intermediate & Scenario (Q601–Q660)

**Q601.** Design a defense-in-depth architecture against prompt injection.

**Q602.** How do you protect an agent that reads untrusted email content?

**Q603.** Design controls for an agent that browses the public web.

**Q604.** How do you architect so that a successful prompt injection cannot cause data exfiltration?

**Q605.** Design an approach to separate trusted instructions from untrusted data in a prompt.

**Q606.** How would you detect prompt injection attempts at scale?

**Q607.** Design an output filter that prevents leaking one tenant's data to another.

**Q608.** How do you handle a model that reveals its system prompt under adversarial pressure?

**Q609.** Design a secrets architecture for an agent that needs 12 different API credentials.

**Q610.** How do you prevent an agent from logging credentials into traces?

**Q611.** Design a permission model where the agent can never exceed the invoking user's rights.

**Q612.** How do you architect just-in-time credential issuance for agent actions?

**Q613.** Design the security review checklist for onboarding a new MCP server.

**Q614.** How do you validate the provenance of a third-party MCP server?

**Q615.** Design a sandbox for agent-executed code: what is allowed and what is blocked?

**Q616.** How do you prevent SSRF through an agent's URL-fetching tool?

**Q617.** Design controls against denial-of-wallet on a public AI endpoint.

**Q618.** How do you architect abuse detection for a consumer-facing AI product?

**Q619.** Design a PII detection and redaction pipeline in front of a model API.

**Q620.** How do you handle the case where redaction breaks the use case?

**Q621.** Design an approach to prove to auditors that no PII reached a third-party API.

**Q622.** How do you architect for GDPR right-to-erasure when data is embedded in a vector store?

**Q623.** Design controls for a model that must not be used for prohibited use cases.

**Q624.** How would you architect content provenance and watermarking for AI-generated assets?

**Q625.** Design a threat model for an enterprise AI assistant. What are the top 8 threats?

**Q626.** How do you conduct a security architecture review of an agentic system?

**Q627.** Design an approach to continuous red teaming integrated into CI/CD.

**Q628.** How do you handle a zero-day prompt injection technique published publicly?

**Q629.** Design a kill switch for an AI system across 30 applications.

**Q630.** How do you architect network controls when the model provider is external?

**Q631.** Design a private connectivity architecture to a model provider (private endpoints, no public egress).

**Q632.** How do you handle a CISO requirement that all AI traffic be inspected?

**Q633.** Design an approach for securing embeddings, which can leak source content.

**Q634.** How do you architect multi-tenant isolation so a bug cannot cross tenant boundaries?

**Q635.** Design authentication for agent-to-agent communication.

**Q636.** How do you prevent replay attacks on agent action requests?

**Q637.** Design an approach to detect an agent that has been hijacked mid-session.

**Q638.** How would you architect anomaly detection on agent behavior?

**Q639.** Design the incident response plan for a suspected data leak through an LLM.

**Q640.** How do you handle a supply chain compromise of an open-weight model you deployed?

**Q641.** Design the controls for a self-hosted model on shared GPU infrastructure.

**Q642.** How do you architect protection against membership inference on a fine-tuned model?

**Q643.** Design the security architecture for a customer-facing agent with write access to billing.

**Q644.** `[MSFT]` Design an AI security architecture using Entra ID, Purview, and Defender.

**Q645.** `[AWS]` Design AI security using IAM, Bedrock Guardrails, KMS, and PrivateLink.

**Q646.** `[GOOG]` Design AI security using VPC Service Controls, CMEK, and IAM conditions.

**Q647.** `[SFDC]` Design security for an AI feature respecting Salesforce sharing rules, FLS, and shield encryption.

**Q648.** `[ANTH]` Explain how you'd secure an MCP-based enterprise deployment end to end.

**Q649.** `[OAI]` Design abuse and safety systems for an API product with 200,000 developers.

**Q650.** A penetration test extracted 40 customer records via the assistant. Lead the remediation.

**Q651.** Design a policy for what employees may and may not paste into AI tools, plus the technical enforcement.

**Q652.** How do you architect approval for AI tools that employees adopt independently?

**Q653.** Design a strategy for detecting shadow AI usage on the corporate network.

**Q654.** How would you evaluate the security posture of an AI vendor in a procurement review?

**Q655.** Design controls so that an agent's compromise cannot escalate into lateral movement.

**Q656.** How do you architect for the case where the model itself is the untrusted component?

**Q657.** Design a dual-control mechanism for high-risk agent actions.

**Q658.** How do you architect audit evidence that satisfies SOC 2 for an AI system?

**Q659.** Design a security architecture that supports both innovation speed and control. What do you actually trade?

**Q660.** Whiteboard a complete AI security reference architecture spanning identity, network, data, model, and application layers.

---

[↑ Back to contents](#contents)

<a id="section-8"></a>

## Section 8 — Cost Optimization & FinOps (Q661–Q740)

### 8.1 Foundational (Q661–Q685)

**Q661.** What are the cost drivers of an LLM application, ranked?

**Q662.** Explain the difference between input token cost and output token cost, and why it matters.

**Q663.** What is cost per successful task and why is it better than cost per call?

**Q664.** Define unit economics for an AI feature.

**Q665.** What is prompt caching and how does it change cost math?

**Q666.** Explain batch processing discounts and their trade-offs.

**Q667.** What is provisioned throughput and when does it beat on-demand pricing?

**Q668.** Define the cost profile of a vector database.

**Q669.** What drives embedding cost, and is it usually significant?

**Q670.** Explain GPU cost drivers for self-hosted inference.

**Q671.** What is GPU utilization and why is 30% utilization a cost problem?

**Q672.** Define the cost impact of context window growth in a multi-turn conversation.

**Q673.** What is a semantic cache's expected hit rate and cost benefit?

**Q674.** Explain how retries multiply cost invisibly.

**Q675.** What is the cost impact of an agent loop with no turn limit?

**Q676.** Define showback vs. chargeback.

**Q677.** What is a cost anomaly and how would you detect one?

**Q678.** Explain the relationship between latency optimization and cost optimization — when do they conflict?

**Q679.** What is the cost of an evaluation suite and how do you keep it sustainable?

**Q680.** Define the total cost of ownership components for an enterprise AI platform.

**Q681.** What is the hidden cost of a fine-tuned model?

**Q682.** Explain reserved capacity commitments and their risk.

**Q683.** What is the cost of data egress in a multi-cloud AI architecture?

**Q684.** Define the cost of human review in a human-in-the-loop system.

**Q685.** What is the cost of an incident caused by an AI error, and how do you model it?

### 8.2 Intermediate & Scenario (Q686–Q740)

**Q686.** A customer spends $180k/month on inference. Walk through your optimization plan in priority order.

**Q687.** Design a cost model for an AI feature before it is built.

**Q688.** How do you forecast AI spend for a product with unknown adoption?

**Q689.** Design a tiered model routing strategy and quantify its savings.

**Q690.** How would you cut a RAG system's cost by 60% without hurting quality?

**Q691.** Design a prompt optimization program: what do you shorten first?

**Q692.** How do you measure whether caching is working, and what confounds the measurement?

**Q693.** Design a budget enforcement mechanism that doesn't break production.

**Q694.** How would you architect per-tenant cost caps with graceful degradation?

**Q695.** Design a cost dashboard for an executive audience. What are the five metrics?

**Q696.** How do you attribute cost to a business outcome rather than a service?

**Q697.** Design an approach to identify the 5% of users driving 60% of cost.

**Q698.** How would you handle a single query that costs $12 to answer?

**Q699.** Design a strategy for reducing output tokens without reducing answer usefulness.

**Q700.** How do you decide whether to summarize conversation history or truncate it?

**Q701.** Design an approach to reduce cost in an agent system making 25 tool calls per task.

**Q702.** How do you evaluate whether a reasoning model's extra cost is justified?

**Q703.** Design a self-hosting business case including staffing and opportunity cost.

**Q704.** At what volume does self-hosting break even? Show your model and assumptions.

**Q705.** How do you optimize GPU utilization for a bursty workload?

**Q706.** Design a strategy for using spot/preemptible capacity for AI workloads.

**Q707.** How would you reduce vector DB cost for a 200M-vector index?

**Q708.** Explain how dimensionality reduction affects cost and quality.

**Q709.** Design a data lifecycle policy for embeddings and logs.

**Q710.** How do you reduce the cost of an evaluation suite that runs on every commit?

**Q711.** Design a sampling strategy for production evaluation that keeps cost bounded.

**Q712.** How would you handle a 3x cost spike detected at 2am?

**Q713.** Design a cost regression test for prompt changes.

**Q714.** How do you prevent a well-meaning prompt improvement from doubling spend?

**Q715.** Design a chargeback model that changes team behavior, not just accounting.

**Q716.** How do you handle a business unit that refuses to pay for shared platform costs?

**Q717.** Design a negotiation position for an enterprise agreement with a model provider.

**Q718.** How do you build a cost/benefit case for prompt caching to a skeptical engineering lead?

**Q719.** Design an approach to model cost for a product with a flat-fee customer contract.

**Q720.** How do you price an AI feature for external customers given variable inference cost?

**Q721.** Design guardrails against denial-of-wallet on a freemium AI product.

**Q722.** How would you architect for a 10x traffic increase without a 10x cost increase?

**Q723.** Design a plan to move 40% of traffic from a frontier model to a smaller one, safely.

**Q724.** How do you quantify the cost of quality regressions when downgrading models?

**Q725.** `[AWS]` Design a cost optimization plan for a Bedrock-heavy architecture.

**Q726.** `[MSFT]` Design quota and PTU management for Azure OpenAI across 15 teams.

**Q727.** `[GOOG]` Design cost controls for a Vertex AI deployment with committed use discounts.

**Q728.** `[SFDC]` How would you model the cost of AI features consumed inside a Salesforce org?

**Q729.** `[ANTH]` A customer's spend is dominated by repeated long system prompts. Diagnose and fix.

**Q730.** `[OAI]` Design usage-based pricing for an AI SaaS product that protects margin.

**Q731.** Design an approach for cost-aware model selection at request time.

**Q732.** How do you handle the cost of maintaining three model providers for redundancy?

**Q733.** Design a plan to reduce total AI TCO by 30% over 12 months across an enterprise.

**Q734.** How do you decide when to stop optimizing cost?

**Q735.** Present the cost story to a CFO who thinks AI is a science project.

**Q736.** Design an approach to prove ROI for an AI platform investment.

**Q737.** How do you model the cost of an AI system that replaces 20 FTEs of manual work?

**Q738.** Design cost observability that ties a trace to a dollar amount.

**Q739.** How do you handle a provider price increase mid-contract?

**Q740.** Whiteboard an end-to-end FinOps architecture for enterprise AI: metering, attribution, budgeting, and optimization.

---

[↑ Back to contents](#contents)

<a id="section-9"></a>

## Section 9 — Cloud & Infrastructure (Q741–Q820)

### 9.1 Foundational (Q741–Q765)

**Q741.** Compare the AI service stacks of AWS, Azure, and Google Cloud at the architecture level.

**Q742.** What is a landing zone and what does an AI landing zone add?

**Q743.** Explain VPC design considerations for AI workloads.

**Q744.** What is a private endpoint and why do enterprises require it for AI services?

**Q745.** Define region, availability zone, and their relevance to AI availability design.

**Q746.** What is data residency and how does it constrain model choice?

**Q747.** Explain the shared responsibility model as applied to managed AI services.

**Q748.** What is an identity federation and why does it matter for multi-cloud AI?

**Q749.** Define autoscaling for inference workloads and why it's harder than for web workloads.

**Q750.** What is cold start and how does it affect AI serving?

**Q751.** Explain GPU instance families and how you choose among them.

**Q752.** What is a Kubernetes node pool and how do you design one for GPUs?

**Q753.** Define model serving vs. model hosting.

**Q754.** What is an inference endpoint and what does it encapsulate?

**Q755.** Explain blue/green vs. canary deployment for models.

**Q756.** What is infrastructure as code's role in AI platforms?

**Q757.** Define a service mesh and whether AI workloads need one.

**Q758.** What is an object store's role in an AI architecture?

**Q759.** Explain data lake vs. data warehouse vs. lakehouse in an AI context.

**Q760.** What is a managed vector search service vs. self-hosted, at an infrastructure level?

**Q761.** Define multi-cloud vs. hybrid cloud and which one AI customers actually mean.

**Q762.** What is edge inference and when is it necessary?

**Q763.** Explain the network cost implications of cross-region AI traffic.

**Q764.** What is a quota and how does it differ from a rate limit in cloud AI services?

**Q765.** Define a well-architected review and its AI-specific dimensions.

### 9.2 Intermediate & Scenario (Q766–Q820)

**Q766.** `[AWS]` Design a production AI architecture on AWS: name every service and justify it.

**Q767.** `[MSFT]` Design a production AI architecture on Azure with Entra, AI Foundry, and AI Search.

**Q768.** `[GOOG]` Design a production AI architecture on Google Cloud with Vertex AI and GKE.

**Q769.** Design a multi-cloud AI architecture and then argue why the customer probably shouldn't do it.

**Q770.** Design an AI architecture that must run identically on-premises and in the cloud.

**Q771.** How do you architect for data residency across EU, US, and APAC with one codebase?

**Q772.** Design an autoscaling strategy for an inference service with 20:1 peak-to-trough traffic.

**Q773.** How do you handle GPU scarcity in capacity planning?

**Q774.** Design a disaster recovery plan with RTO of 1 hour and RPO of 5 minutes for an AI platform.

**Q775.** How do you architect cross-region failover when the model provider's regions differ from yours?

**Q776.** Design a Kubernetes architecture for hosting open-weight models with GPU sharing.

**Q777.** How would you architect a hybrid solution where embeddings are generated on-prem and stored in cloud?

**Q778.** Design the network architecture for zero public internet egress to a model provider.

**Q779.** How do you handle latency for global users when the model is served from two regions?

**Q780.** Design a caching and CDN strategy for AI-generated content.

**Q781.** How would you architect a system that must survive a full region outage?

**Q782.** Design the infrastructure for a nightly batch job processing 40M documents.

**Q783.** How do you architect storage tiering for a document corpus with 200TB of cold data?

**Q784.** Design an IaC structure for an AI platform used by 20 teams.

**Q785.** How do you handle environment parity when the model API has no test environment?

**Q786.** Design the CI/CD pipeline for an AI application including evaluation gates.

**Q787.** How do you architect secrets distribution across environments and clouds?

**Q788.** Design a strategy for migrating an AI workload from one cloud to another.

**Q789.** How do you handle a cloud provider's AI service being deprecated?

**Q790.** Design an architecture where compliance requires all inference logs to remain in-country.

**Q791.** How do you architect for FedRAMP or sovereign cloud requirements?

**Q792.** Design a strategy for GPU cost efficiency using mixed instance types.

**Q793.** How would you architect model weight distribution to 50 edge locations?

**Q794.** Design an approach to keep 12 self-hosted model deployments patched and consistent.

**Q795.** How do you monitor infrastructure health in a way that correlates with AI quality?

**Q796.** Design a load testing strategy for an LLM-backed service.

**Q797.** How do you determine capacity requirements before launch with no production data?

**Q798.** Design a queue-based architecture that smooths bursty inference demand.

**Q799.** How do you handle a workload where 5% of requests need 10x the compute?

**Q800.** Design an architecture for streaming inference over WebSockets at scale.

**Q801.** How do you architect connection pooling for high-concurrency model API access?

**Q802.** Design an approach for zero-downtime index migration in a vector database.

**Q803.** How do you architect backups for a vector store, and what does "restore" actually mean?

**Q804.** Design the observability infrastructure: metrics, logs, traces, and evals in one picture.

**Q805.** How do you handle clock skew and ordering in a distributed AI pipeline?

**Q806.** Design a multi-tenant serving architecture with noisy-neighbor protection.

**Q807.** How would you architect for a customer that requires their own dedicated infrastructure?

**Q808.** Design the infrastructure cost model for a dedicated-tenancy offering.

**Q809.** How do you architect a platform where teams can self-serve new AI environments in under an hour?

**Q810.** Design a policy-as-code approach for AI infrastructure guardrails.

**Q811.** How do you handle drift between IaC and manually changed resources in AI environments?

**Q812.** Design a strategy for testing disaster recovery without impacting production.

**Q813.** How do you architect for a 30-second maximum cold start on a self-hosted 70B model?

**Q814.** Design an approach for serving 40 fine-tuned model variants efficiently.

**Q815.** How would you architect for hardware heterogeneity across GPU generations?

**Q816.** Design a data pipeline architecture that feeds both analytics and AI retrieval.

**Q817.** How do you handle schema evolution in a lakehouse feeding a RAG system?

**Q818.** Design the infrastructure for a real-time AI feature with a 150ms p99 budget.

**Q819.** Present a cloud strategy recommendation for enterprise AI to a CIO. What are the decision criteria?

**Q820.** Whiteboard the complete cloud reference architecture for an enterprise AI platform, including networking, identity, data, serving, and operations.

---

[↑ Back to contents](#contents)

<a id="section-10"></a>

## Section 10 — Design Patterns (Q821–Q900)

### 10.1 Pattern Knowledge (Q821–Q855)

**Q821.** Describe the prompt chaining pattern and its failure modes.

**Q822.** Explain the routing pattern and how you'd implement the router.

**Q823.** Describe the parallelization pattern (sectioning and voting).

**Q824.** Explain the orchestrator-workers pattern.

**Q825.** Describe the evaluator-optimizer loop and when it converges.

**Q826.** Explain the reflection pattern and its cost implications.

**Q827.** Describe the tool-use pattern and its preconditions.

**Q828.** What is the plan-and-execute pattern?

**Q829.** Explain the tree-of-thoughts pattern and when it's worth the cost.

**Q830.** Describe the self-consistency pattern.

**Q831.** What is the guardrail sandwich pattern?

**Q832.** Explain the cascade pattern (cheap model first, escalate on low confidence).

**Q833.** Describe the ensemble pattern for high-stakes decisions.

**Q834.** What is the extract-then-reason pattern?

**Q835.** Explain the map-reduce pattern for long documents.

**Q836.** Describe the refine pattern for iterative summarization.

**Q837.** What is the semantic router pattern?

**Q838.** Explain the fallback chain pattern.

**Q839.** Describe the circuit breaker pattern applied to model providers.

**Q840.** What is the shadow mode pattern for safe rollout?

**Q841.** Explain the strangler fig pattern applied to AI migration.

**Q842.** Describe the anti-corruption layer pattern in an AI context.

**Q843.** What is the saga pattern and how does it apply to agent actions?

**Q844.** Explain the outbox pattern for reliable AI-triggered events.

**Q845.** Describe the CQRS pattern's relevance to AI read models.

**Q846.** What is the sidecar pattern and where does it appear in AI platforms?

**Q847.** Explain the ambassador pattern for model provider access.

**Q848.** Describe the bulkhead pattern for tenant isolation.

**Q849.** What is the write-ahead log pattern for agent durability.

**Q850.** Explain the idempotency key pattern for agent tool calls.

**Q851.** Describe the human approval queue pattern.

**Q852.** What is the confidence gating pattern?

**Q853.** Explain the structured output validation-and-repair pattern.

**Q854.** Describe the context compression pattern.

**Q855.** What is the memory summarization pattern and where does it lose information?

### 10.2 Pattern Application (Q856–Q900)

**Q856.** Given a document classification workload, which pattern do you choose and why?

**Q857.** Given a complex research task, which patterns compose and in what order?

**Q858.** When would you choose cascade over routing?

**Q859.** When does reflection actively hurt output quality?

**Q860.** Design a pattern for a workflow where three extraction steps must all succeed.

**Q861.** Which pattern handles "the model sometimes returns invalid JSON," and what's the fallback?

**Q862.** Design a pattern for handling a request that may need 1 or 30 tool calls.

**Q863.** Which pattern would you use to reduce hallucination in summarization?

**Q864.** Design a pattern for a workflow with a strict latency budget and variable task complexity.

**Q865.** When is a deterministic state machine better than an agent, and how do you tell?

**Q866.** Design a pattern for combining a rules engine with an LLM.

**Q867.** Which pattern handles a task requiring both breadth and depth of search?

**Q868.** Design a pattern for multi-document comparison and synthesis.

**Q869.** Which pattern do you use when the answer must be verified against a source of truth?

**Q870.** Design a pattern for progressive disclosure of information to the model.

**Q871.** When would you use voting/ensemble and how do you resolve ties?

**Q872.** Design a pattern for a workflow where the user can interrupt and redirect mid-execution.

**Q873.** Which pattern supports resuming a failed workflow at the failure point?

**Q874.** Design a pattern for handling a task that exceeds the context window by 10x.

**Q875.** Which pattern reduces cost the most for a workload with 70% repeated queries?

**Q876.** Design a pattern for gradually increasing autonomy as confidence grows.

**Q877.** Which patterns would you standardize as a platform team, and which would you leave to app teams?

**Q878.** Design an anti-pattern catalogue: name six AI architecture anti-patterns you've seen.

**Q879.** Why is "one giant prompt that does everything" an anti-pattern, and when is it actually fine?

**Q880.** Why is "agent for everything" an anti-pattern?

**Q881.** Explain the anti-pattern of evaluating with the same model that generated the output — and when it's acceptable.

**Q882.** Why is "fine-tune first" usually an anti-pattern?

**Q883.** Explain the anti-pattern of unbounded context accumulation.

**Q884.** Why is "wrap the model in a thin abstraction" often an anti-pattern?

**Q885.** Design a decision tree that takes a use case to a pattern in five questions.

**Q886.** Given a support-deflection use case, compose the full pattern stack.

**Q887.** Given a document-processing use case with compliance review, compose the pattern stack.

**Q888.** Given a sales-research use case, compose the pattern stack and justify each choice.

**Q889.** Given a code-migration use case, compose the pattern stack.

**Q890.** Given a real-time voice assistant, which patterns are ruled out by latency?

**Q891.** Design the pattern for an AI feature that must work with 3 seconds of user attention.

**Q892.** Design the pattern stack for a workflow with a legal sign-off requirement.

**Q893.** Which pattern would you use for a task where the model must ask clarifying questions first?

**Q894.** Design a pattern for AI output that must be consistent across repeated identical requests.

**Q895.** How do you convert an inconsistent generative task into a deterministic one architecturally?

**Q896.** Design a pattern library structure you'd publish internally. What does each entry contain?

**Q897.** How do you get 30 teams to actually adopt your pattern library?

**Q898.** Design a pattern for handling ambiguity in user intent.

**Q899.** Design a pattern for graceful failure that preserves user trust.

**Q900.** Whiteboard a pattern-selection framework you'd teach to a team of 50 engineers.

---

[↑ Back to contents](#contents)

<a id="section-11"></a>

## Section 11 — Whiteboard & System Design Exercises (Q901–Q960)

*Treat each as a 45-minute exercise. Clarify requirements first, sketch the architecture, state trade-offs, then name your metrics and failure modes.*

**Q901.** Design an enterprise AI assistant for 100,000 employees across 30 countries.

**Q902.** Design a customer support automation system handling 500,000 tickets/month.

**Q903.** Design an AI-powered document processing system for insurance claims.

**Q904.** Design a code review assistant for a 5,000-engineer organization.

**Q905.** Design an AI sales research assistant integrated with a CRM.

**Q906.** Design a contract analysis and risk-flagging platform for a legal department.

**Q907.** Design a clinical documentation assistant with HIPAA constraints.

**Q908.** Design a financial research assistant with citation requirements and market data feeds.

**Q909.** Design an AI system for regulatory compliance monitoring across 12 jurisdictions.

**Q910.** Design a multilingual customer chatbot serving 18 languages.

**Q911.** Design a voice-based AI agent for a call center with 800 concurrent calls.

**Q912.** Design an AI system that drafts and sends 50,000 personalized emails per day.

**Q913.** Design an internal search system that replaces an enterprise search portal.

**Q914.** Design an AI-powered onboarding assistant for new employees.

**Q915.** Design an AI system for supply chain exception handling.

**Q916.** Design an AI assistant embedded in a mobile app with offline requirements.

**Q917.** Design an AI system that generates and validates test cases from requirements.

**Q918.** Design a data-analysis agent that queries a warehouse and produces charts.

**Q919.** Design an AI system for real-time fraud investigation support.

**Q920.** Design an AI feature that summarizes 3-hour meeting recordings with action items.

**Q921.** Design an AI system that migrates 2 million lines of legacy code.

**Q922.** Design a knowledge management system that stays current without manual curation.

**Q923.** Design an AI grading system for 200,000 student essays.

**Q924.** Design an AI-powered incident response copilot for an SRE team.

**Q925.** Design a personalization engine that uses an LLM without violating privacy rules.

**Q926.** Design an AI system that reviews and approves expense reports.

**Q927.** Design a marketing content generation platform with brand-safety controls.

**Q928.** Design an AI system for product catalog enrichment across 10M SKUs.

**Q929.** Design an AI agent that manages IT service requests end to end.

**Q930.** Design a real-time translation system for a global video conferencing product.

**Q931.** Design an AI system that reads emails and updates a CRM automatically.

**Q932.** Design an AI assistant for field technicians with poor connectivity.

**Q933.** Design an AI-driven pricing recommendation system with human approval.

**Q934.** Design an AI system that monitors 5,000 news sources for risk signals.

**Q935.** Design a compliance chatbot that must never give incorrect regulatory guidance.

**Q936.** Design an AI system that reconciles data discrepancies across three ERPs.

**Q937.** Design a developer platform that lets teams ship AI features in a week.

**Q938.** Design an AI evaluation platform used by 40 product teams.

**Q939.** Design an AI observability platform from scratch.

**Q940.** Design a prompt management system for an enterprise with 2,000 prompts.

**Q941.** Design an AI gateway serving 200 internal applications.

**Q942.** Design a multi-agent system that runs a weekly business review.

**Q943.** Design an AI system with a hard requirement of zero data retention anywhere.

**Q944.** Design an AI system for a government agency with air-gapped classified data.

**Q945.** Design an AI product for 50M consumer users at $0.002 cost per session.

**Q946.** Design an AI system where 100% of outputs must be human-reviewed at 10,000/day.

**Q947.** Design a system that detects AI-generated content in user submissions.

**Q948.** Design an AI-powered recommendation system for an e-commerce site with 100M users.

**Q949.** Design an AI system that must be certified under the EU AI Act as high-risk.

**Q950.** Design a migration from an existing rules-based chatbot serving 2M users.

**Q951.** Design a platform that lets customers bring their own model.

**Q952.** Design an AI system that operates on streaming data with sub-second decisions.

**Q953.** Design an AI-powered ETL system that self-heals on schema changes.

**Q954.** Design an AI system that must produce identical output for identical input, forever.

**Q955.** Design an AI feature for a product where 40% of users are on 3G connections.

**Q956.** Design an AI system with a 10-year data retention and reproducibility requirement.

**Q957.** Design an AI platform for a company that acquires 4 companies per year.

**Q958.** Design an AI system where the model is one of five ensemble decision sources.

**Q959.** Design an AI capability that must be sold as a product to 500 enterprise customers.

**Q960.** Design your ideal enterprise AI reference architecture, then critique it yourself.

---

[↑ Back to contents](#contents)

<a id="section-12"></a>

## Section 12 — Company-Specific & Behavioral (Q961–Q1000)

### 12.1 Microsoft (Q961–Q967)

**Q961.** `[MSFT]` Walk me through how you'd position Azure AI Foundry against a customer's existing multi-cloud strategy.

**Q962.** `[MSFT]` A customer has Copilot licenses but low adoption. Diagnose architecturally and organizationally.

**Q963.** `[MSFT]` Design a solution that extends Microsoft 365 Copilot with custom enterprise data.

**Q964.** `[MSFT]` How would you handle a customer who wants Azure OpenAI but is blocked on quota?

**Q965.** `[MSFT]` Explain the Growth Mindset principle with a concrete example of a technical decision you got wrong.

**Q966.** `[MSFT]` Describe a time you influenced an architecture decision without authority.

**Q967.** `[MSFT]` How do you handle a partner-led delivery where the partner's architecture is weaker than yours?

### 12.2 Amazon / AWS (Q968–Q975)

**Q968.** `[AWS]` Tell me about a time you dove deep into a problem others had given up on. (Dive Deep)

**Q969.** `[AWS]` Describe a time you disagreed with a decision and committed anyway. (Have Backbone; Disagree and Commit)

**Q970.** `[AWS]` Tell me about a time you delivered results under a hard constraint. (Deliver Results)

**Q971.** `[AWS]` Describe a time you simplified an over-engineered design. (Invent and Simplify)

**Q972.** `[AWS]` Tell me about a time you were wrong about a customer's needs. (Customer Obsession)

**Q973.** `[AWS]` Write the press release and FAQ for an enterprise AI platform you'd build. (Working Backwards)

**Q974.** `[AWS]` Design a Bedrock-centric architecture and defend every service choice against a cheaper alternative.

**Q975.** `[AWS]` Tell me about a time you raised the bar on a team's technical standards. (Hire and Develop the Best)

### 12.3 OpenAI (Q976–Q981)

**Q976.** `[OAI]` A customer is evaluating you against two competitors. Structure the technical evaluation you'd propose.

**Q977.** `[OAI]` Design a solution for a customer who wants to move from prototype to 1M users in 90 days.

**Q978.** `[OAI]` How do you explain model non-determinism to an enterprise buyer who expects software to be deterministic?

**Q979.** `[OAI]` Tell me about the most technically ambiguous project you've led.

**Q980.** `[OAI]` How do you decide what to build for one customer vs. what to push into the product?

**Q981.** `[OAI]` Describe how you'd run a two-week technical POC with a Fortune 100 customer.

### 12.4 Anthropic (Q982–Q988)

**Q982.** `[ANTH]` How do you think about the trade-off between capability and safety in an enterprise deployment?

**Q983.** `[ANTH]` A customer wants to remove all guardrails to improve task completion. How do you respond?

**Q984.** `[ANTH]` Describe how you'd help a customer design an agent system they can actually trust.

**Q985.** `[ANTH]` Explain to a non-technical executive why the model sometimes refuses, and what to do about it.

**Q986.** `[ANTH]` Tell me about a time you told a customer their idea was a bad one.

**Q987.** `[ANTH]` How would you help a customer build an evaluation practice from nothing?

**Q988.** `[ANTH]` Design the enterprise deployment story for MCP inside a security-conservative organization.

### 12.5 Salesforce (Q989–Q994)

**Q989.** `[SFDC]` Design an AI solution that respects the Salesforce sharing model end to end.

**Q990.** `[SFDC]` How do you architect around governor limits when AI triggers bulk data operations?

**Q991.** `[SFDC]` Design an architecture connecting Data Cloud, an LLM, and a customer-facing experience.

**Q992.** `[SFDC]` A customer has 12 years of customizations. How do you introduce AI without a rewrite?

**Q993.** `[SFDC]` Explain how you'd handle AI features across a multi-org Salesforce landscape.

**Q994.** `[SFDC]` Design the trust and audit story for AI-generated actions inside a CRM.

### 12.6 Google (Q995–Q997)

**Q995.** `[GOOG]` Design an AI system for consumer scale and explain what changes vs. an enterprise design.

**Q996.** `[GOOG]` How do you balance model quality against serving cost at billions of requests?

**Q997.** `[GOOG]` Design a Vertex AI architecture with strict data governance via VPC Service Controls.

### 12.7 Cross-Company Behavioral (Q998–Q1000)

**Q998.** Tell me about the most complex AI architecture you've delivered. What would you change now?

**Q999.** Describe a time an AI project you led failed. What was the architectural root cause?

**Q1000.** How do you keep your architecture judgment current in a field that changes every quarter?

---

[↑ Back to contents](#contents)

<a id="appendix-a"></a>

## Appendix A — Answer Frameworks

**For architecture questions (use in this order):**
1. **Clarify** — users, volume, latency budget, data sensitivity, existing stack, success metric.
2. **Constrain** — state the two or three constraints that will drive the design.
3. **Sketch** — ingestion → storage → retrieval → orchestration → model → guardrails → surface.
4. **Trade off** — name what you gave up and why that was the right call here.
5. **Measure** — quality metric, latency metric, cost metric, and the failure mode you'd alert on.
6. **Evolve** — what changes at 10x scale.

**For diagnostic questions ("why is X broken?"):**
Reproduce → isolate the layer (retrieval / prompt / model / tool / downstream) → check the cheapest hypothesis first → instrument → fix → add the regression test.

**For behavioral questions:** Situation → Task → Action → **Result with a number** → what you'd do differently.

**For trade-off questions:** Never answer "it depends" alone. Answer: "It depends on X. If X is A, I choose 1 because…; if X is B, I choose 2 because…"

[↑ Back to contents](#contents)

<a id="appendix-b"></a>

## Appendix B — Suggested Study Order

| Week | Sections | Focus |
|---|---|---|
| 1 | 1, 10 | Enterprise architecture + patterns vocabulary |
| 2 | 4 | RAG depth — the most-asked topic |
| 3 | 2, 3 | Model-specific fluency and selection frameworks |
| 4 | 5 | Agents and MCP |
| 5 | 6, 7 | Integration and security |
| 6 | 8, 9 | Cost and cloud |
| 7 | 11 | Timed whiteboard practice, 2 per day |
| 8 | 12 | Company-specific and behavioral rehearsal |

[↑ Back to contents](#contents)
