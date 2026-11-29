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

**Q2.** What are the layers of a typical enterprise LLM platform, from data to user experience?

**Q3.** What is the difference between an AI Center of Excellence and an AI platform team?

**Q4.** Explain the build-vs-buy decision for an enterprise LLM gateway.

**Q5.** What is a capability map, and how would you build one for enterprise AI?

**Q6.** Which enterprise architecture framework (TOGAF, Zachman, ArchiMate) maps best to AI systems, and why?

**Q7.** What does "AI landing zone" mean in a cloud context?

**Q8.** Define the boundary between an application team's responsibility and the AI platform team's responsibility.

**Q9.** What is the difference between horizontal AI capabilities and vertical AI use cases?

**Q10.** Explain model lifecycle management in enterprise terms.

**Q11.** What is a golden path in platform engineering, and what would an AI golden path include?

**Q12.** Describe the role of an API façade in front of multiple model providers.

**Q13.** What is the difference between an inference workload and a training workload from an architecture standpoint?

**Q14.** Explain the distinction between fine-tuning, RAG, and prompt engineering as architectural choices.

**Q15.** What is a system of record vs. a system of intelligence vs. a system of engagement?

**Q16.** What non-functional requirements matter most for a customer-facing LLM application?

**Q17.** Define tenancy models for enterprise AI: shared, siloed, pooled, bridge.

**Q18.** What is the difference between logical and physical data isolation in an AI platform?

**Q19.** Explain the concept of a "model registry" and what belongs in it.

**Q20.** What does "human-in-the-loop" mean architecturally, not just conceptually?

**Q21.** What is an AI capability maturity model and what are its typical stages?

**Q22.** Describe the difference between batch, near-real-time, and interactive AI workloads.

**Q23.** What is the role of a feature store in a GenAI-era architecture — is it still relevant?

**Q24.** Explain the difference between an orchestration layer and an integration layer.

**Q25.** What is a semantic layer and why does it matter for enterprise AI?

**Q26.** Define "shadow AI" and what architectural controls reduce it.

**Q27.** What is the difference between an AI use case backlog and an AI roadmap?

**Q28.** Explain the concept of a control plane vs. a data plane for AI services.

**Q29.** What architectural artifacts do you produce in the first 30 days of an enterprise engagement?

**Q30.** How do you document an AI architecture so it survives your departure?

### 1.2 Intermediate (Q31–Q70)

**Q31.** How do you decide between a centralized AI platform and federated per-business-unit AI teams?

**Q32.** Design a governance model for 200 internal AI use cases at different maturity levels.

**Q33.** How would you architect a multi-provider model strategy without vendor lock-in becoming multi-vendor chaos?

**Q34.** What is your approach to standardizing prompts as reusable enterprise assets?

**Q35.** How do you architect for model deprecation when a provider sunsets a model with 60 days' notice?

**Q36.** Explain how you would introduce an AI gateway into an organization that already has an API gateway.

**Q37.** How do you handle conflicting requirements between the security team and the product team on model access?

**Q38.** Design the intake and triage process for AI use case requests from the business.

**Q39.** How do you architect a system where some workloads must stay on-premises and others can use hosted APIs?

**Q40.** What is your strategy for handling PII across an AI platform that spans multiple jurisdictions?

**Q41.** How would you architect prompt and response logging without creating a compliance liability?

**Q42.** Describe how you'd structure environments (dev/test/stage/prod) for LLM applications where behavior is non-deterministic.

**Q43.** How do you version a prompt, a model, and a retrieval index together as one deployable unit?

**Q44.** How would you introduce evaluation gates into an existing enterprise CI/CD pipeline?

**Q45.** What does a disaster recovery plan look like for an AI application whose primary dependency is a third-party API?

**Q46.** How do you architect graceful degradation when the model provider is down?

**Q47.** Design a chargeback/showback model for AI consumption across business units.

**Q48.** How do you handle the architectural implications of a model that improves over time (silent upgrades)?

**Q49.** What is your approach to legacy integration when the target system has only SOAP endpoints?

**Q50.** How would you architect an AI capability that must work for both internal employees and external customers?

**Q51.** Explain how you'd manage the transition from pilot to production for 12 concurrent AI pilots.

**Q52.** How do you decide which use cases should be agentic vs. a simple prompt chain?

**Q53.** Describe your approach to reference architecture reuse across industries.

**Q54.** How would you design an architecture review board process specifically for AI systems?

**Q55.** What architectural changes are needed when an assistant moves from read-only to write-capable?

**Q56.** How do you architect for auditability when the system takes autonomous actions?

**Q57.** Explain the trade-offs of embedding AI into an existing monolith vs. building a separate AI service.

**Q58.** How would you structure a data contract between the AI platform and source systems?

**Q59.** How do you architect for multi-language and multi-region from day one without over-engineering?

**Q60.** What is your approach to managing context window growth as a scaling constraint?

**Q61.** How would you architect a solution where the customer refuses to send any data to a third-party API?

**Q62.** Describe how you'd design an internal developer portal for AI capabilities.

**Q63.** How do you handle architectural drift between what was designed and what teams actually built?

**Q64.** What is your approach to standardizing observability across heterogeneous AI applications?

**Q65.** How would you architect a system where accuracy requirements differ by user segment?

**Q66.** Explain how you would phase a three-year enterprise AI transformation into architectural milestones.

**Q67.** How do you architect for the case where the business wants "one assistant for everything"?

**Q68.** What is the right architectural response to a business unit that has already bought a competing AI tool?

**Q69.** How would you design the integration between an AI platform and an existing identity provider?

**Q70.** How do you architect knowledge freshness guarantees across dozens of source systems?

### 1.3 Advanced / Scenario (Q71–Q100)

**Q71.** `[MSFT]` A global bank wants an enterprise copilot across 40 internal systems. Whiteboard the architecture end to end.

**Q72.** `[AWS]` Design a multi-account AWS architecture for an AI platform serving 15 business units with strict blast-radius isolation.

**Q73.** `[SFDC]` A customer runs Salesforce, SAP, and ServiceNow. Design the AI layer that spans all three without duplicating data.

**Q74.** `[GOOG]` Design an architecture that serves 10M consumer users with sub-second first-token latency across three continents.

**Q75.** `[ANTH]` A customer wants to move from a single-prompt integration to a multi-agent system. Design the migration architecture.

**Q76.** `[OAI]` A startup grew from 10 to 10,000 enterprise customers in a year. Re-architect their single-tenant deployment.

**Q77.** Your reference architecture was approved but three teams built something else. What do you do architecturally and organizationally?

**Q78.** A regulator demands you reproduce the exact output a model gave a customer 14 months ago. Design for that requirement.

**Q79.** The CFO says AI spend tripled with no measurable value. Design the architecture changes that make value measurable.

**Q80.** Design an architecture that supports both a 99.9% availability SLA and a third-party model provider with no SLA.

**Q81.** A merger brings in a second company with an entirely different AI stack. Design the 18-month convergence architecture.

**Q82.** Design an AI architecture for an air-gapped defense environment with no internet connectivity.

**Q83.** Your enterprise has 4,000 legacy business rules in a rules engine. Architect the path to an agentic system.

**Q84.** Design an architecture where the same knowledge base must serve a chatbot, a search UI, and an API for partners.

**Q85.** A customer wants AI features but has no data engineering team. Design the minimum viable data architecture.

**Q86.** Design the architecture for an AI system whose outputs feed a downstream system that cannot tolerate malformed data.

**Q87.** Whiteboard an architecture where 30% of requests must go to an on-prem model for data residency and 70% to a hosted API.

**Q88.** The board asks for an "AI strategy." Produce the architectural view that answers them in one diagram.

**Q89.** Design an architecture that lets non-engineers safely build and publish internal AI assistants.

**Q90.** A critical use case requires 200-page document reasoning. Architect it including cost and latency budgets.

**Q91.** Design a system where AI-generated content must be reviewed and approved before publication, at 5,000 items/day.

**Q92.** Two business units want conflicting behavior from the same shared assistant. Resolve architecturally.

**Q93.** Design the architecture for an AI platform that must support models from three providers plus two open-weight models.

**Q94.** Your customer's data is 80% in unstructured PDFs across 12 SharePoint tenants. Architect the ingestion layer.

**Q95.** Design an architecture that supports A/B testing of models in production with statistically valid results.

**Q96.** A high-value use case has a 15% error rate that the business finds unacceptable. Architect the mitigation, not just the model fix.

**Q97.** Design an architecture for an AI capability that must be white-labeled and deployed into 40 customer environments.

**Q98.** The CISO blocks all outbound traffic to model providers. Design the compliant path forward.

**Q99.** Design an enterprise architecture where AI agents call other teams' agents across organizational boundaries.

**Q100.** Present a 12-month enterprise AI architecture roadmap to a skeptical CIO in five slides. What are the slides?

---

[↑ Back to contents](#contents)

<a id="section-2"></a>

## Section 2 — Claude (Q101–Q190)

### 2.1 Foundational (Q101–Q125)

**Q101.** What are the Claude model tiers and how do you choose between them for a given workload?

**Q102.** Explain the role of the system prompt in the Claude Messages API and how it differs from a user turn.

**Q103.** What is the structure of a Messages API request, and what are the required fields?

**Q104.** How does Claude's tool use (function calling) work at the API level, turn by turn?

**Q105.** What is the difference between `max_tokens` and the model's context window?

**Q106.** Explain stop reasons in the Messages API and how each should be handled in production code.

**Q107.** What is extended thinking and when does it change your architecture?

**Q108.** How does prompt caching work, and what parts of a request are cacheable?

**Q109.** What is the difference between streaming and non-streaming responses, and what events does a stream emit?

**Q110.** Explain the batch API and the workloads it suits.

**Q111.** What are content blocks, and why does a response contain a list rather than a string?

**Q112.** How does Claude handle images and documents in a multimodal request?

**Q113.** What is the citations feature and what problem does it solve for enterprises?

**Q114.** Explain the difference between `temperature` and `top_p`, and which one you'd expose to users.

**Q115.** What is a tool result block and how must it be paired with a tool use block?

**Q116.** How do you force Claude to use a specific tool, and when is that appropriate?

**Q117.** What is the Claude Agent SDK and how does it differ from calling the Messages API directly?

**Q118.** Explain what MCP is and how it relates to Claude's tool use.

**Q119.** What are the deployment options for Claude in an enterprise (first-party API, Bedrock, Vertex)?

**Q120.** How does token counting work, and why should you count before sending?

**Q121.** What is the role of the `stop_sequences` parameter?

**Q122.** Explain how Claude handles long conversations and where context management becomes your responsibility.

**Q123.** What is the difference between Claude's behavior with XML-tagged prompts vs. unstructured prompts?

**Q124.** How do rate limits work and what headers should your client inspect?

**Q125.** What is a refusal, and how should an enterprise application handle one gracefully?

### 2.2 Intermediate (Q126–Q160)

**Q126.** Design a prompt-caching strategy for a RAG application with a 40,000-token static knowledge preamble.

**Q127.** When would you choose the smallest Claude model over the largest, and how would you prove the choice?

**Q128.** How do you architect a fallback chain across Claude model tiers under load?

**Q129.** Explain how you'd structure a system prompt for a regulated-industry assistant.

**Q130.** How do you get reliable JSON out of Claude, and what do you do when it fails validation?

**Q131.** Design a tool-use loop with proper error handling, retries, and a maximum turn limit.

**Q132.** How would you use extended thinking for a complex reasoning task while controlling cost?

**Q133.** What is your approach to migrating a prompt from one Claude version to a newer one?

**Q134.** How do you evaluate whether prompt caching actually saved money in your workload?

**Q135.** Explain the trade-offs between running Claude via the first-party API vs. Bedrock for an AWS-native customer.

**Q136.** How would you architect multi-turn conversation memory that stays inside the context budget?

**Q137.** Design a strategy for handling documents larger than the context window.

**Q138.** How do you handle streaming responses when a downstream system needs the complete structured output?

**Q139.** What is your approach to prompt versioning and rollback for Claude-based applications?

**Q140.** How do you use Claude to evaluate Claude's own outputs without circular bias?

**Q141.** Explain how you'd implement a guardrail layer around Claude for a customer-facing product.

**Q142.** How would you design a system that routes between Claude and a smaller in-house model?

**Q143.** What is your approach to reducing hallucination in a Claude-based document Q&A system?

**Q144.** How do you architect a Claude integration that must respect per-tenant rate limits?

**Q145.** Explain how you would use the batch API to cut costs for an overnight classification workload.

**Q146.** How do you handle a tool that takes 90 seconds to execute inside an agent loop?

**Q147.** Design an approach for citation-backed answers where every claim maps to a source.

**Q148.** How do you test a Claude-based feature deterministically in CI?

**Q149.** What is your approach when Claude's refusal behavior blocks a legitimate business use case?

**Q150.** How would you architect a Claude-powered assistant that must work offline for 4 hours a day?

**Q151.** Explain how you'd structure few-shot examples for a classification task with 40 categories.

**Q152.** How do you decide between a longer prompt and a fine-tuned/distilled smaller model?

**Q153.** What is your approach to token budget allocation across system prompt, retrieved context, history, and output?

**Q154.** How would you implement a "show your work" audit trail for an agentic Claude workflow?

**Q155.** Design a caching layer that combines prompt caching with a semantic response cache.

**Q156.** How do you handle PII redaction before sending content to Claude without destroying answer quality?

**Q157.** Explain how you'd use MCP servers to standardize tool access across multiple Claude applications.

**Q158.** What is your approach to concurrency and connection management for a high-throughput Claude service?

**Q159.** How would you architect for a workload with a strict 2-second p95 latency budget?

**Q160.** How do you decide what belongs in the system prompt vs. retrieved context vs. a tool?

### 2.3 Advanced / Scenario (Q161–Q190)

**Q161.** `[ANTH]` A customer's Claude costs are 5x their forecast. Diagnose it live, in order of what you'd check first.

**Q162.** `[ANTH]` A customer says "Claude is worse than it was last month." Walk through your investigation.

**Q163.** `[ANTH]` Design a Claude-based contract analysis system for 50,000 documents with legal-grade traceability.

**Q164.** Your agent loop occasionally runs 40 tool calls and burns the budget. Design the control mechanism.

**Q165.** A customer needs Claude to output data that always conforms to a 60-field schema. Architect the guarantee.

**Q166.** Prompt caching is enabled but hit rate is 12%. Debug the cause and propose fixes.

**Q167.** Design a Claude deployment for a healthcare customer with HIPAA and no-retention requirements.

**Q168.** A customer wants Claude to act on their behalf in 6 SaaS systems. Design the permission and audit model.

**Q169.** Streaming responses intermittently truncate for 3% of users. Walk through root-cause analysis.

**Q170.** Design a multi-agent Claude system with a lead agent and four specialists. Define the contracts between them.

**Q171.** A customer compares Claude against another model with a badly designed eval. Redesign the evaluation.

**Q172.** Design the architecture for a Claude-powered assistant embedded in a Salesforce Lightning page.

**Q173.** Extended thinking improves accuracy 8% but triples latency. Present the trade-off decision to the business.

**Q174.** Design a Claude integration for a customer whose data must never leave their VPC.

**Q175.** Your Claude-based agent has a 4% rate of taking a wrong action. Design the containment architecture.

**Q176.** A prompt works in testing and fails in production 20% of the time. List the likely causes in priority order.

**Q177.** Design a system that uses Claude to generate code, run it, and self-correct, with safety boundaries.

**Q178.** Migrate a 3,000-line monolithic prompt into a maintainable structure. What is your method?

**Q179.** Design a Claude-based system that must handle 12 languages with consistent quality.

**Q180.** A customer is hitting rate limits at peak. Design the queuing and backpressure architecture.

**Q181.** Design an approach to A/B test two Claude system prompts in production with real users.

**Q182.** A regulator asks how you prevent the assistant from giving financial advice. Show your architecture.

**Q183.** Design a Claude-powered triage system for 20,000 daily support tickets with human escalation.

**Q184.** Your tool-use success rate is 91% and the business needs 99%. Where do you look and in what order?

**Q185.** Design the observability stack for a Claude application: what do you log, trace, and alert on?

**Q186.** A customer wants to fine-tune. Talk them through whether they should, and what you'd do instead.

**Q187.** Design a Claude architecture for a workload that mixes real-time chat and nightly batch processing.

**Q188.** Present the technical differentiation of Claude to a CTO who is currently standardized on another provider.

**Q189.** Design a Claude-based agent that operates on a customer's file system with least-privilege guarantees.

**Q190.** Build the 90-day plan to take a Claude proof-of-concept to production at enterprise scale.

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
