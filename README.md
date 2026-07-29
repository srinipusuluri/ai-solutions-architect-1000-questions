# AI Solutions Architect — 1000 Interview Questions

**Target roles:** AI Solutions Architect, Principal AI Architect, Applied AI Architect, Forward Deployed Architect
**Target companies:** Microsoft, Amazon (AWS), OpenAI, Anthropic, Salesforce, Google (Cloud/DeepMind)

## How to use this bank

- **Foundational** questions are screen/recruiter-tech-screen level. Expect 2–4 minute answers.
- **Intermediate** questions are hiring-manager loop level. Expect a structured answer with trade-offs.
- **Advanced / Scenario** questions are panel and bar-raiser level. Expect a whiteboard, a diagram, or a decision framework.
- Tags like `[AWS]`, `[MSFT]`, `[ANTH]`, `[OAI]`, `[SFDC]`, `[GOOG]` mark questions weighted toward that company's loop style.
- For every scenario question, answer in this order: **clarify constraints → propose architecture → name the trade-off you accepted → state how you'd measure it.**

---

## Section 1 — Enterprise Architecture (Q1–Q100)

### 1.1 Foundational (Q1–Q30)

1. Define the difference between an AI reference architecture and an AI implementation architecture.
2. What are the layers of a typical enterprise LLM platform, from data to user experience?
3. What is the difference between an AI Center of Excellence and an AI platform team?
4. Explain the build-vs-buy decision for an enterprise LLM gateway.
5. What is a capability map, and how would you build one for enterprise AI?
6. Which enterprise architecture framework (TOGAF, Zachman, ArchiMate) maps best to AI systems, and why?
7. What does "AI landing zone" mean in a cloud context?
8. Define the boundary between an application team's responsibility and the AI platform team's responsibility.
9. What is the difference between horizontal AI capabilities and vertical AI use cases?
10. Explain model lifecycle management in enterprise terms.
11. What is a golden path in platform engineering, and what would an AI golden path include?
12. Describe the role of an API façade in front of multiple model providers.
13. What is the difference between an inference workload and a training workload from an architecture standpoint?
14. Explain the distinction between fine-tuning, RAG, and prompt engineering as architectural choices.
15. What is a system of record vs. a system of intelligence vs. a system of engagement?
16. What non-functional requirements matter most for a customer-facing LLM application?
17. Define tenancy models for enterprise AI: shared, siloed, pooled, bridge.
18. What is the difference between logical and physical data isolation in an AI platform?
19. Explain the concept of a "model registry" and what belongs in it.
20. What does "human-in-the-loop" mean architecturally, not just conceptually?
21. What is an AI capability maturity model and what are its typical stages?
22. Describe the difference between batch, near-real-time, and interactive AI workloads.
23. What is the role of a feature store in a GenAI-era architecture — is it still relevant?
24. Explain the difference between an orchestration layer and an integration layer.
25. What is a semantic layer and why does it matter for enterprise AI?
26. Define "shadow AI" and what architectural controls reduce it.
27. What is the difference between an AI use case backlog and an AI roadmap?
28. Explain the concept of a control plane vs. a data plane for AI services.
29. What architectural artifacts do you produce in the first 30 days of an enterprise engagement?
30. How do you document an AI architecture so it survives your departure?

### 1.2 Intermediate (Q31–Q70)

31. How do you decide between a centralized AI platform and federated per-business-unit AI teams?
32. Design a governance model for 200 internal AI use cases at different maturity levels.
33. How would you architect a multi-provider model strategy without vendor lock-in becoming multi-vendor chaos?
34. What is your approach to standardizing prompts as reusable enterprise assets?
35. How do you architect for model deprecation when a provider sunsets a model with 60 days' notice?
36. Explain how you would introduce an AI gateway into an organization that already has an API gateway.
37. How do you handle conflicting requirements between the security team and the product team on model access?
38. Design the intake and triage process for AI use case requests from the business.
39. How do you architect a system where some workloads must stay on-premises and others can use hosted APIs?
40. What is your strategy for handling PII across an AI platform that spans multiple jurisdictions?
41. How would you architect prompt and response logging without creating a compliance liability?
42. Describe how you'd structure environments (dev/test/stage/prod) for LLM applications where behavior is non-deterministic.
43. How do you version a prompt, a model, and a retrieval index together as one deployable unit?
44. How would you introduce evaluation gates into an existing enterprise CI/CD pipeline?
45. What does a disaster recovery plan look like for an AI application whose primary dependency is a third-party API?
46. How do you architect graceful degradation when the model provider is down?
47. Design a chargeback/showback model for AI consumption across business units.
48. How do you handle the architectural implications of a model that improves over time (silent upgrades)?
49. What is your approach to legacy integration when the target system has only SOAP endpoints?
50. How would you architect an AI capability that must work for both internal employees and external customers?
51. Explain how you'd manage the transition from pilot to production for 12 concurrent AI pilots.
52. How do you decide which use cases should be agentic vs. a simple prompt chain?
53. Describe your approach to reference architecture reuse across industries.
54. How would you design an architecture review board process specifically for AI systems?
55. What architectural changes are needed when an assistant moves from read-only to write-capable?
56. How do you architect for auditability when the system takes autonomous actions?
57. Explain the trade-offs of embedding AI into an existing monolith vs. building a separate AI service.
58. How would you structure a data contract between the AI platform and source systems?
59. How do you architect for multi-language and multi-region from day one without over-engineering?
60. What is your approach to managing context window growth as a scaling constraint?
61. How would you architect a solution where the customer refuses to send any data to a third-party API?
62. Describe how you'd design an internal developer portal for AI capabilities.
63. How do you handle architectural drift between what was designed and what teams actually built?
64. What is your approach to standardizing observability across heterogeneous AI applications?
65. How would you architect a system where accuracy requirements differ by user segment?
66. Explain how you would phase a three-year enterprise AI transformation into architectural milestones.
67. How do you architect for the case where the business wants "one assistant for everything"?
68. What is the right architectural response to a business unit that has already bought a competing AI tool?
69. How would you design the integration between an AI platform and an existing identity provider?
70. How do you architect knowledge freshness guarantees across dozens of source systems?

### 1.3 Advanced / Scenario (Q71–Q100)

71. `[MSFT]` A global bank wants an enterprise copilot across 40 internal systems. Whiteboard the architecture end to end.
72. `[AWS]` Design a multi-account AWS architecture for an AI platform serving 15 business units with strict blast-radius isolation.
73. `[SFDC]` A customer runs Salesforce, SAP, and ServiceNow. Design the AI layer that spans all three without duplicating data.
74. `[GOOG]` Design an architecture that serves 10M consumer users with sub-second first-token latency across three continents.
75. `[ANTH]` A customer wants to move from a single-prompt integration to a multi-agent system. Design the migration architecture.
76. `[OAI]` A startup grew from 10 to 10,000 enterprise customers in a year. Re-architect their single-tenant deployment.
77. Your reference architecture was approved but three teams built something else. What do you do architecturally and organizationally?
78. A regulator demands you reproduce the exact output a model gave a customer 14 months ago. Design for that requirement.
79. The CFO says AI spend tripled with no measurable value. Design the architecture changes that make value measurable.
80. Design an architecture that supports both a 99.9% availability SLA and a third-party model provider with no SLA.
81. A merger brings in a second company with an entirely different AI stack. Design the 18-month convergence architecture.
82. Design an AI architecture for an air-gapped defense environment with no internet connectivity.
83. Your enterprise has 4,000 legacy business rules in a rules engine. Architect the path to an agentic system.
84. Design an architecture where the same knowledge base must serve a chatbot, a search UI, and an API for partners.
85. A customer wants AI features but has no data engineering team. Design the minimum viable data architecture.
86. Design the architecture for an AI system whose outputs feed a downstream system that cannot tolerate malformed data.
87. Whiteboard an architecture where 30% of requests must go to an on-prem model for data residency and 70% to a hosted API.
88. The board asks for an "AI strategy." Produce the architectural view that answers them in one diagram.
89. Design an architecture that lets non-engineers safely build and publish internal AI assistants.
90. A critical use case requires 200-page document reasoning. Architect it including cost and latency budgets.
91. Design a system where AI-generated content must be reviewed and approved before publication, at 5,000 items/day.
92. Two business units want conflicting behavior from the same shared assistant. Resolve architecturally.
93. Design the architecture for an AI platform that must support models from three providers plus two open-weight models.
94. Your customer's data is 80% in unstructured PDFs across 12 SharePoint tenants. Architect the ingestion layer.
95. Design an architecture that supports A/B testing of models in production with statistically valid results.
96. A high-value use case has a 15% error rate that the business finds unacceptable. Architect the mitigation, not just the model fix.
97. Design an architecture for an AI capability that must be white-labeled and deployed into 40 customer environments.
98. The CISO blocks all outbound traffic to model providers. Design the compliant path forward.
99. Design an enterprise architecture where AI agents call other teams' agents across organizational boundaries.
100. Present a 12-month enterprise AI architecture roadmap to a skeptical CIO in five slides. What are the slides?

---
## Section 2 — Claude (Q101–Q190)

### 2.1 Foundational (Q101–Q125)

101. What are the Claude model tiers and how do you choose between them for a given workload?
102. Explain the role of the system prompt in the Claude Messages API and how it differs from a user turn.
103. What is the structure of a Messages API request, and what are the required fields?
104. How does Claude's tool use (function calling) work at the API level, turn by turn?
105. What is the difference between `max_tokens` and the model's context window?
106. Explain stop reasons in the Messages API and how each should be handled in production code.
107. What is extended thinking and when does it change your architecture?
108. How does prompt caching work, and what parts of a request are cacheable?
109. What is the difference between streaming and non-streaming responses, and what events does a stream emit?
110. Explain the batch API and the workloads it suits.
111. What are content blocks, and why does a response contain a list rather than a string?
112. How does Claude handle images and documents in a multimodal request?
113. What is the citations feature and what problem does it solve for enterprises?
114. Explain the difference between `temperature` and `top_p`, and which one you'd expose to users.
115. What is a tool result block and how must it be paired with a tool use block?
116. How do you force Claude to use a specific tool, and when is that appropriate?
117. What is the Claude Agent SDK and how does it differ from calling the Messages API directly?
118. Explain what MCP is and how it relates to Claude's tool use.
119. What are the deployment options for Claude in an enterprise (first-party API, Bedrock, Vertex)?
120. How does token counting work, and why should you count before sending?
121. What is the role of the `stop_sequences` parameter?
122. Explain how Claude handles long conversations and where context management becomes your responsibility.
123. What is the difference between Claude's behavior with XML-tagged prompts vs. unstructured prompts?
124. How do rate limits work and what headers should your client inspect?
125. What is a refusal, and how should an enterprise application handle one gracefully?

### 2.2 Intermediate (Q126–Q160)

126. Design a prompt-caching strategy for a RAG application with a 40,000-token static knowledge preamble.
127. When would you choose the smallest Claude model over the largest, and how would you prove the choice?
128. How do you architect a fallback chain across Claude model tiers under load?
129. Explain how you'd structure a system prompt for a regulated-industry assistant.
130. How do you get reliable JSON out of Claude, and what do you do when it fails validation?
131. Design a tool-use loop with proper error handling, retries, and a maximum turn limit.
132. How would you use extended thinking for a complex reasoning task while controlling cost?
133. What is your approach to migrating a prompt from one Claude version to a newer one?
134. How do you evaluate whether prompt caching actually saved money in your workload?
135. Explain the trade-offs between running Claude via the first-party API vs. Bedrock for an AWS-native customer.
136. How would you architect multi-turn conversation memory that stays inside the context budget?
137. Design a strategy for handling documents larger than the context window.
138. How do you handle streaming responses when a downstream system needs the complete structured output?
139. What is your approach to prompt versioning and rollback for Claude-based applications?
140. How do you use Claude to evaluate Claude's own outputs without circular bias?
141. Explain how you'd implement a guardrail layer around Claude for a customer-facing product.
142. How would you design a system that routes between Claude and a smaller in-house model?
143. What is your approach to reducing hallucination in a Claude-based document Q&A system?
144. How do you architect a Claude integration that must respect per-tenant rate limits?
145. Explain how you would use the batch API to cut costs for an overnight classification workload.
146. How do you handle a tool that takes 90 seconds to execute inside an agent loop?
147. Design an approach for citation-backed answers where every claim maps to a source.
148. How do you test a Claude-based feature deterministically in CI?
149. What is your approach when Claude's refusal behavior blocks a legitimate business use case?
150. How would you architect a Claude-powered assistant that must work offline for 4 hours a day?
151. Explain how you'd structure few-shot examples for a classification task with 40 categories.
152. How do you decide between a longer prompt and a fine-tuned/distilled smaller model?
153. What is your approach to token budget allocation across system prompt, retrieved context, history, and output?
154. How would you implement a "show your work" audit trail for an agentic Claude workflow?
155. Design a caching layer that combines prompt caching with a semantic response cache.
156. How do you handle PII redaction before sending content to Claude without destroying answer quality?
157. Explain how you'd use MCP servers to standardize tool access across multiple Claude applications.
158. What is your approach to concurrency and connection management for a high-throughput Claude service?
159. How would you architect for a workload with a strict 2-second p95 latency budget?
160. How do you decide what belongs in the system prompt vs. retrieved context vs. a tool?

### 2.3 Advanced / Scenario (Q161–Q190)

161. `[ANTH]` A customer's Claude costs are 5x their forecast. Diagnose it live, in order of what you'd check first.
162. `[ANTH]` A customer says "Claude is worse than it was last month." Walk through your investigation.
163. `[ANTH]` Design a Claude-based contract analysis system for 50,000 documents with legal-grade traceability.
164. Your agent loop occasionally runs 40 tool calls and burns the budget. Design the control mechanism.
165. A customer needs Claude to output data that always conforms to a 60-field schema. Architect the guarantee.
166. Prompt caching is enabled but hit rate is 12%. Debug the cause and propose fixes.
167. Design a Claude deployment for a healthcare customer with HIPAA and no-retention requirements.
168. A customer wants Claude to act on their behalf in 6 SaaS systems. Design the permission and audit model.
169. Streaming responses intermittently truncate for 3% of users. Walk through root-cause analysis.
170. Design a multi-agent Claude system with a lead agent and four specialists. Define the contracts between them.
171. A customer compares Claude against another model with a badly designed eval. Redesign the evaluation.
172. Design the architecture for a Claude-powered assistant embedded in a Salesforce Lightning page.
173. Extended thinking improves accuracy 8% but triples latency. Present the trade-off decision to the business.
174. Design a Claude integration for a customer whose data must never leave their VPC.
175. Your Claude-based agent has a 4% rate of taking a wrong action. Design the containment architecture.
176. A prompt works in testing and fails in production 20% of the time. List the likely causes in priority order.
177. Design a system that uses Claude to generate code, run it, and self-correct, with safety boundaries.
178. Migrate a 3,000-line monolithic prompt into a maintainable structure. What is your method?
179. Design a Claude-based system that must handle 12 languages with consistent quality.
180. A customer is hitting rate limits at peak. Design the queuing and backpressure architecture.
181. Design an approach to A/B test two Claude system prompts in production with real users.
182. A regulator asks how you prevent the assistant from giving financial advice. Show your architecture.
183. Design a Claude-powered triage system for 20,000 daily support tickets with human escalation.
184. Your tool-use success rate is 91% and the business needs 99%. Where do you look and in what order?
185. Design the observability stack for a Claude application: what do you log, trace, and alert on?
186. A customer wants to fine-tune. Talk them through whether they should, and what you'd do instead.
187. Design a Claude architecture for a workload that mixes real-time chat and nightly batch processing.
188. Present the technical differentiation of Claude to a CTO who is currently standardized on another provider.
189. Design a Claude-based agent that operates on a customer's file system with least-privilege guarantees.
190. Build the 90-day plan to take a Claude proof-of-concept to production at enterprise scale.

---

## Section 3 — GPT, Multi-Model & Model Selection (Q191–Q260)

### 3.1 Foundational (Q191–Q215)

191. What are the practical differences between the major frontier model families for enterprise work?
192. Explain the difference between a base model, an instruct model, and a reasoning model.
193. What is the difference between open-weight and open-source models?
194. Explain how tokenization differences between providers affect cost comparisons.
195. What is the difference between structured outputs and function calling in the OpenAI API?
196. How do embeddings models differ from chat models architecturally?
197. What is a mixture-of-experts model and why does it matter for cost?
198. Explain context window vs. effective context — why do they differ?
199. What is model distillation and when is it the right enterprise answer?
200. Define quantization and its trade-offs for self-hosted models.
201. What is the difference between LoRA fine-tuning and full fine-tuning?
202. Explain what a model card is and what an architect should extract from one.
203. What are the main serving frameworks for open-weight models?
204. What is speculative decoding and what problem does it solve?
205. Explain the difference between latency, time-to-first-token, and tokens-per-second.
206. What is a router model and where does it sit in an architecture?
207. Define benchmark contamination and why it affects your model selection.
208. What is the difference between a provider SLA and a model quality guarantee?
209. Explain multimodal capability differences and when they matter architecturally.
210. What is an embedding dimension and how does it affect vector DB cost?
211. What is the role of a reranker model?
212. Explain the difference between a small language model and a frontier model in deployment terms.
213. What does "model provider abstraction layer" mean and what does it typically get wrong?
214. What is a model gateway and how does it differ from an API gateway?
215. Explain provisioned throughput vs. on-demand inference.

### 3.2 Intermediate & Scenario (Q216–Q260)

216. Design a model selection framework you'd hand to 20 application teams.
217. How do you compare two models fairly when they have different tokenizers and pricing units?
218. Design a multi-model routing strategy based on task complexity.
219. When is self-hosting an open-weight model genuinely cheaper than an API? Show the math.
220. How do you architect an abstraction layer that doesn't reduce every model to the lowest common denominator?
221. A team wants to use five different models across five features. Argue for or against consolidation.
222. Design a migration plan from one model provider to another for 30 production prompts.
223. How do you handle the fact that prompts are not portable across model families?
224. Design an evaluation harness that scores candidate models on your actual workload, not benchmarks.
225. What is your approach to shadow-testing a new model against production traffic?
226. How do you decide when a smaller model plus retrieval beats a larger model alone?
227. Design a cost/quality/latency scoring model for choosing among six candidate models.
228. How would you handle a provider price change that breaks your unit economics?
229. Design an architecture that uses a cheap model to triage and an expensive model to resolve.
230. What is your approach to multi-provider redundancy without doubling maintenance cost?
231. How do you evaluate whether reasoning models are worth their latency for a given use case?
232. Design a strategy for using open-weight models for PII-sensitive steps and hosted APIs elsewhere.
233. How do you convince a team that their fine-tuning project should be a RAG project?
234. Design the GPU capacity plan for a self-hosted model serving 500 concurrent users.
235. `[AWS]` Design a Bedrock-based multi-model architecture with cross-region failover.
236. `[GOOG]` Design a Vertex AI architecture that mixes first-party and third-party models.
237. `[MSFT]` Design an Azure OpenAI deployment across three regions with quota management.
238. `[OAI]` A customer wants to migrate 200 prompts from another provider. Design the process and the eval gates.
239. How do you handle a model upgrade that improves benchmarks but regresses your specific use case?
240. Design an architecture that lets you swap the model behind a feature with zero application changes.
241. A team reports that a newer, better model produces worse results. Diagnose.
242. Design the deprecation runbook for a model your platform will retire in 90 days.
243. How would you architect for a future where models get 10x cheaper every 18 months?
244. Design a hybrid architecture: frontier model for reasoning, fine-tuned small model for extraction.
245. What is your framework for deciding fine-tune vs. RAG vs. prompt vs. tool?
246. How do you benchmark models on latency in a way that reflects real user experience?
247. Design a strategy for handling different providers' rate limits inside one gateway.
248. How do you handle the fact that different models have different safety refusal boundaries?
249. Design an approach to detect silent model behavior changes in production.
250. A customer insists on the "best model" for everything. Reframe the conversation architecturally.
251. Design a multi-model system where outputs from two models are compared for high-stakes decisions.
252. How do you architect for models with vastly different context windows behind one interface?
253. Design a caching strategy that works across multiple model providers.
254. How do you handle model-specific features (caching, thinking, citations) inside a provider-agnostic layer?
255. Design an internal "model catalog" service: what metadata does each entry carry?
256. What is your approach to a customer who wants only open-weight models for sovereignty reasons?
257. Design an evaluation that determines whether a reasoning model justifies 5x the cost.
258. How would you architect for on-device or edge inference alongside cloud inference?
259. Design a plan to reduce your model portfolio from 11 models to 3 without breaking teams.
260. Present a model strategy recommendation to an executive committee. What are your three slides?

---
## Section 4 — RAG & Enterprise Knowledge (Q261–Q380)

### 4.1 Foundational (Q261–Q295)

261. Explain the full RAG pipeline from document ingestion to grounded answer.
262. What problem does RAG solve that fine-tuning does not?
263. What is chunking and why is chunk size a quality decision, not a technical one?
264. Explain fixed-size, recursive, semantic, and structure-aware chunking.
265. What is chunk overlap and what does too much overlap cost you?
266. Define embedding, vector, and cosine similarity in plain language.
267. What is an ANN index and how does it differ from exact nearest-neighbor search?
268. Compare HNSW and IVF-PQ indexes.
269. What is hybrid search and why does it usually beat pure vector search?
270. Explain BM25 and why keyword search still matters.
271. What is a reranker and where does it sit in the pipeline?
272. Define recall@k and precision@k for retrieval.
273. What is Mean Reciprocal Rank and when do you use it?
274. Explain the difference between retrieval failure and generation failure.
275. What is metadata filtering and why is it essential in enterprise RAG?
276. Define document-level vs. chunk-level permissions.
277. What is query rewriting and why does it help?
278. Explain HyDE (hypothetical document embeddings).
279. What is multi-query retrieval?
280. Define contextual retrieval and the problem it solves.
281. What is a parent-child (small-to-big) chunking strategy?
282. Explain graph RAG and when it outperforms vector RAG.
283. What is an agentic RAG pattern?
284. Define "lost in the middle" and its implications for context assembly.
285. What is a grounding score and how would you compute one?
286. Explain citation generation and why span-level citations are harder than document-level.
287. What is a knowledge cutoff and how does RAG interact with it?
288. Define freshness SLA for a knowledge base.
289. What is incremental indexing vs. full reindexing?
290. Explain the difference between a vector database and a vector index in an existing database.
291. What is a semantic cache and how does it differ from an exact-match cache?
292. Define the role of an ETL/ELT pipeline in RAG.
293. What is OCR's role in enterprise RAG and where does it break?
294. Explain table extraction challenges in PDF-heavy corpora.
295. What is the difference between a document store and a vector store in a RAG architecture?

### 4.2 Intermediate (Q296–Q340)

296. Design a RAG architecture for 10 million documents across 6 source systems.
297. How do you enforce per-user document-level access control at retrieval time?
298. Design the chunking strategy for legal contracts with nested clauses.
299. Design the chunking strategy for API documentation with code samples.
300. How do you handle tables and charts inside PDFs in a RAG pipeline?
301. What is your approach to deduplicating near-identical documents across systems?
302. Design a re-indexing strategy that doesn't take the system offline.
303. How do you evaluate a RAG system end to end — what are the metrics at each stage?
304. Design a golden dataset for RAG evaluation. How many examples and how do you source them?
305. How do you diagnose whether a bad answer came from retrieval or generation?
306. Design an approach to handle queries the knowledge base cannot answer.
307. How would you architect multi-hop question answering?
308. Design a RAG system for a knowledge base that changes 5,000 times per day.
309. What is your approach to handling conflicting information across two source systems?
310. Design a strategy for versioned documents where users may need the version as of a past date.
311. How do you handle multilingual corpora — translate, multilingual embeddings, or per-language indexes?
312. Design a hybrid search implementation and explain how you'd tune the fusion weights.
313. How do you decide top-k, and how would you make it adaptive?
314. Design a context assembly strategy that respects a token budget across retrieved chunks and history.
315. How do you handle a corpus where 60% of documents are outdated but not deleted?
316. Design an approach for RAG over structured data (SQL databases) rather than documents.
317. When would you use text-to-SQL instead of vector retrieval, and what are its failure modes?
318. Design an architecture combining structured and unstructured retrieval in one answer.
319. How do you architect RAG when the source of truth is a live API rather than a document store?
320. Design the ingestion pipeline for SharePoint, Confluence, and Google Drive with permission sync.
321. How do you keep vector store permissions in sync when a user changes roles?
322. Design a strategy for handling deleted source documents and their embeddings.
323. What is your approach to embedding model upgrades that require full reindexing?
324. Design an evaluation that catches retrieval regressions in CI.
325. How would you build a feedback loop from user thumbs-down to retrieval improvement?
326. Design a chunk enrichment pipeline: what metadata do you add and how?
327. How do you handle very long documents where the answer requires the whole document?
328. Design a summarization-index tier for a corpus that is too large for direct retrieval.
329. What is your approach to reducing the cost of a RAG system that retrieves 20 chunks per query?
330. Design an approach where retrieval quality differs by document type.
331. How do you architect RAG for a customer with 400 SharePoint sites and inconsistent metadata?
332. Design a system that tells the user when its answer is low-confidence.
333. How do you prevent prompt injection through retrieved documents?
334. Design a strategy to detect and handle poisoned or adversarial content in the corpus.
335. How would you architect a RAG system that must cite regulatory sources exactly?
336. Design the caching layers for a RAG system and where each one sits.
337. How do you handle queries that are conversational follow-ups requiring prior turn context?
338. Design a retrieval strategy for a corpus with heavy acronym and jargon usage.
339. How would you architect RAG for a customer with 200TB of data where only 2% is ever queried?
340. Design an approach for retrieval over images and diagrams.

### 4.3 Advanced / Scenario (Q341–Q380)

341. Users say the assistant "makes things up." Walk through your diagnostic sequence.
342. Retrieval recall is 94% but answer quality is poor. What is happening and how do you fix it?
343. A pilot worked on 500 documents and fails on 500,000. Explain what broke and redesign.
344. Design a RAG architecture with a 300ms retrieval budget and a 2s total latency budget.
345. A customer's vector DB costs more than their model spend. Redesign the economics.
346. Design a RAG system where different business units cannot see each other's documents but share an index.
347. Your embeddings are 3 months stale relative to source systems. Design the fix and the monitoring.
348. Design a RAG evaluation program with human raters: sampling, rubric, and inter-rater agreement.
349. A legal team requires that no answer be given without a citation. Architect the enforcement.
350. Design a RAG architecture that supports both natural language questions and Boolean expert search.
351. `[MSFT]` Design an enterprise RAG solution on Azure AI Search for a 100,000-employee company.
352. `[AWS]` Design a RAG architecture on AWS with OpenSearch, Bedrock, and S3, including permission propagation.
353. `[GOOG]` Design a RAG system on Google Cloud with Vertex AI Search and BigQuery-sourced metadata.
354. `[SFDC]` Design RAG over Salesforce Knowledge, Cases, and attachments with sharing-rule fidelity.
355. `[ANTH]` Design a citation-grounded RAG system where every sentence traces to a source span.
356. `[OAI]` Design a RAG system that must scale from 100 to 100,000 queries per minute in 6 months.
357. A customer's corpus is 70% duplicated boilerplate. Design the ingestion fix.
358. Design a system where retrieved context must be redacted per user before reaching the model.
359. Your RAG system is accurate but users don't trust it. Architect for trust, not just accuracy.
360. Design a strategy for continuous corpus quality improvement driven by production queries.
361. Two retrieval strategies each win 50% of the time. Design the router that picks between them.
362. Design a RAG system that can explain why it did not find an answer.
363. A customer demands 99% accuracy on factual questions. Is that achievable? Design toward it and state the honest ceiling.
364. Design an architecture for RAG over a corpus containing conflicting policy versions across regions.
365. Design a chunking and retrieval strategy for source code repositories.
366. Design RAG for a call center where source material is 2 million transcribed calls.
367. Your reranker adds 400ms. Justify or eliminate it with data.
368. Design a system where the knowledge base is user-editable and must not degrade retrieval.
369. Design a rollback strategy for a bad index deployment.
370. Design an approach to measure the business value of RAG improvements, not just retrieval metrics.
371. A single 900-page document must be queryable at clause level. Architect it.
372. Design an approach for RAG when 40% of queries are actually navigational, not informational.
373. Design a RAG architecture that degrades gracefully when the vector DB is unavailable.
374. Design an approach to handle "compare X and Y" queries that require two separate retrievals.
375. Design a knowledge graph layer on top of an existing vector store, and justify the added complexity.
376. Design the migration path from a keyword search portal to a RAG assistant without a big-bang cutover.
377. Design a RAG system for time-series and numeric data where semantic similarity is meaningless.
378. Present the RAG architecture trade-off between quality and cost to a CFO in business terms.
379. Design a RAG platform used by 30 internal teams: what is shared and what is per-team?
380. Whiteboard a complete enterprise RAG reference architecture including ingestion, retrieval, generation, evaluation, and governance.

---
## Section 5 — Agents & Agentic Systems (Q381–Q490)

### 5.1 Foundational (Q381–Q410)

381. Define an AI agent in a way that distinguishes it from a prompt chain.
382. What is the agent loop, step by step?
383. Explain the ReAct pattern.
384. What is the difference between a tool, a function, and a skill?
385. Define planning, execution, and reflection phases in an agent.
386. What is a multi-agent system and what problem does it solve that a single agent doesn't?
387. Explain the orchestrator-worker pattern.
388. What is the difference between hierarchical and peer-to-peer agent topologies?
389. Define agent memory: short-term, long-term, episodic, semantic.
390. What is a scratchpad and why does it matter?
391. Explain the concept of tool selection accuracy.
392. What is a terminal condition in an agent loop and why must it be explicit?
393. Define human-in-the-loop vs. human-on-the-loop.
394. What is an approval gate and where does it belong in an agent architecture?
395. Explain the difference between deterministic workflows and agentic workflows.
396. What is MCP and what does it standardize for agents?
397. Explain MCP tools vs. resources vs. prompts.
398. What is a computer-use agent and what are its risks?
399. Define agent handoff and the state it must carry.
400. What is a subagent and when should the lead agent spawn one?
401. Explain context isolation between agents and why it matters.
402. What is a guardrail agent?
403. Define the difference between agent autonomy levels.
404. What is a trajectory and how is it used in evaluation?
405. Explain idempotency in the context of agent tool calls.
406. What is a compensating action and why do agents need them?
407. Define the "many small tools vs. few powerful tools" trade-off.
408. What is tool description quality and how does it affect accuracy?
409. Explain the risk of unbounded recursion in agent systems.
410. What is a sandbox and what belongs inside one for a code-executing agent?

### 5.2 Intermediate (Q411–Q455)

411. Design an agent that resolves customer support tickets across three systems.
412. How do you decide when a use case needs an agent vs. a workflow with LLM steps?
413. Design the tool schema for an agent that manages calendar scheduling.
414. How do you handle a tool that fails intermittently inside an agent loop?
415. Design a retry and backoff strategy that doesn't cause duplicate side effects.
416. How would you architect approval gates for actions above a monetary threshold?
417. Design the permission model for an agent acting on behalf of a user.
418. Explain how OAuth token delegation works for an agent calling third-party APIs.
419. How do you prevent an agent from exceeding a cost budget within a single session?
420. Design a multi-agent system for enterprise research: what are the agents and their contracts?
421. How do you handle state when an agent's task spans hours or days?
422. Design a durable execution model for long-running agents.
423. How do you architect agent observability — what does a trace contain?
424. Design an evaluation framework for agents that measures more than final-answer accuracy.
425. How do you test an agent whose behavior depends on live external systems?
426. Design a mocking strategy for agent tools in CI.
427. How do you handle conflicting instructions between the system prompt and a retrieved document?
428. Design the architecture for an agent with 40 available tools without degrading selection accuracy.
429. What is your approach to dynamic tool loading based on task context?
430. Design an MCP server architecture for an enterprise with 25 internal systems.
431. How do you secure an MCP server that exposes write operations?
432. Design an agent that can pause, ask a clarifying question, and resume.
433. How do you handle agents that need to operate across organizational trust boundaries?
434. Design an audit log format for agent actions that satisfies a compliance auditor.
435. How would you architect rollback for an agent that performed 6 actions before failing on the 7th?
436. Design a supervisor pattern that detects and halts a misbehaving agent.
437. How do you handle non-determinism when the business demands repeatable processes?
438. Design a system where agents hand off to human operators mid-task.
439. How do you architect agent-to-agent communication across teams with different owners?
440. Design a memory architecture for an agent that supports a user over 12 months.
441. How do you prevent memory poisoning in a long-lived agent?
442. Design a cost attribution model for multi-agent workflows.
443. How do you decide parallel vs. sequential subagent execution?
444. Design an agent that must operate under a strict 30-second wall-clock limit.
445. How would you architect a fleet of 500 concurrent agents?
446. Design the queueing and scheduling layer for asynchronous agent workloads.
447. How do you handle partial failure in a parallel multi-agent fan-out?
448. Design an approach to caching within agent loops.
449. How do you architect an agent framework choice — build vs. adopt? Name your criteria.
450. Design a migration from a chatbot to an agentic system without breaking existing users.
451. How would you introduce agents into a process governed by SOX controls?
452. Design guardrails that prevent an agent from taking irreversible actions.
453. How do you evaluate tool-call correctness separately from reasoning correctness?
454. Design an approach for agents to operate on stale or eventually-consistent data.
455. How do you architect an agent that must explain its plan before executing it?

### 5.3 Advanced / Scenario (Q456–Q490)

456. `[ANTH]` Design a multi-agent system for enterprise financial close with full auditability.
457. `[AWS]` Design an agent architecture on AWS with Step Functions, Lambda, and Bedrock Agents.
458. `[MSFT]` Design an agent that spans Microsoft 365, Dynamics, and a legacy ERP.
459. `[SFDC]` Design an agentic solution over Salesforce with Apex, Flow, and external API actions.
460. `[GOOG]` Design an agent system serving consumers at 50,000 QPS with strict safety requirements.
461. `[OAI]` A customer's agent works in demos and fails in production. Diagnose systematically.
462. An agent deleted production records it shouldn't have. Conduct the post-incident architecture review.
463. Your agent's task completion rate is 62%. Design the improvement program.
464. Design an agent system where the cost per task must stay under $0.40.
465. An agent takes 14 minutes for a task users expect in 2. Redesign.
466. Design a multi-agent architecture where agents are owned by different vendors.
467. Design the trust and verification model when one agent consumes another's output.
468. A customer wants full autonomy; risk wants full approval. Design the middle ground.
469. Design an agent that negotiates with an external party's agent. What controls do you add?
470. Your agents make redundant tool calls, tripling cost. Diagnose and fix.
471. Design an architecture where agent capabilities are gated by user entitlement.
472. Design an evaluation suite of 200 agent trajectories: how do you build and maintain it?
473. Design an agent system that handles 6 concurrent tenants with strict isolation.
474. Design the incident response runbook for an agent behaving anomalously in production.
475. Design a canary deployment strategy for agent prompt and tool changes.
476. Design an agent that must comply with a "no autonomous customer contact" policy.
477. Design an approach to detect an agent stuck in a reasoning loop, in real time.
478. Design an agent architecture for a warehouse operations system with physical-world consequences.
479. A tool's API changes without notice and agents fail silently. Design the detection layer.
480. Design a contract-testing approach between agents and the tools they call.
481. Design the architecture for agent skills that non-engineers can author safely.
482. Design an approach for agents that must work with an unreliable legacy mainframe interface.
483. Design a system where agent decisions must be reviewable by a compliance officer weeks later.
484. Design agent orchestration when three specialist agents disagree.
485. Design an agent architecture that supports both synchronous chat and asynchronous background work.
486. Present the ROI case for replacing an RPA estate with agents. What are the risks you name upfront?
487. Design an agent system that degrades to a deterministic workflow when confidence is low.
488. Design the security architecture for agents with database write access.
489. Whiteboard a complete enterprise agent platform: runtime, tools, memory, evaluation, governance, observability.
490. Design the 12-month roadmap from a single agent pilot to an enterprise agent platform.

---
## Section 6 — APIs & Integration (Q491–Q570)

### 6.1 Foundational (Q491–Q515)

491. Describe the anatomy of an LLM API request and response.
492. What is the difference between synchronous, streaming, and batch inference APIs?
493. Explain server-sent events and why LLM APIs use them.
494. What HTTP status codes should an LLM client handle explicitly?
495. Explain exponential backoff with jitter and why jitter matters.
496. What is idempotency and how do you implement it for a non-deterministic API?
497. Define rate limiting by requests, tokens, and concurrency.
498. What is a token bucket vs. a leaky bucket algorithm?
499. Explain the difference between a hard rate limit and a soft quota.
500. What is API versioning and how should an AI platform handle it?
501. Define a webhook and when you'd use one instead of polling.
502. Explain OAuth 2.0 authorization code flow vs. client credentials flow.
503. What is a service account and when is it the wrong choice?
504. Define token exchange and on-behalf-of flows.
505. What is mTLS and when would you require it?
506. Explain the difference between an API key, a bearer token, and a signed request.
507. What is a circuit breaker and what states does it have?
508. Define bulkhead isolation.
509. What is a dead letter queue and where does it fit in an AI pipeline?
510. Explain the difference between at-least-once and exactly-once delivery.
511. What is backpressure and how do you signal it to callers?
512. Define an API contract and how you'd test it.
513. What is GraphQL's relevance, if any, to AI APIs?
514. Explain gRPC vs. REST for inference services.
515. What is an OpenAPI spec's role in tool definition for agents?

### 6.2 Intermediate & Scenario (Q516–Q570)

516. Design an AI gateway: what are its responsibilities?
517. How do you implement per-tenant token quotas in a gateway?
518. Design a request routing layer that considers model health, cost, and latency.
519. How do you handle streaming responses through a gateway without losing observability?
520. Design a retry strategy for streaming requests that fail mid-stream.
521. How do you architect timeouts across a chain of five services ending in an LLM call?
522. Design an approach for handling long-running inference behind a synchronous HTTP API.
523. How do you expose an AI capability as an internal API that 40 teams can consume?
524. Design the SDK you'd give internal teams. What does it hide and what does it expose?
525. How do you handle API contract changes when consumers are agents, not humans?
526. Design an approach to convert 300 existing REST endpoints into agent-usable tools.
527. How would you decide which endpoints become MCP tools and which stay REST-only?
528. Design an integration between an LLM application and an event-driven architecture.
529. How do you handle ordering guarantees when AI processing is asynchronous?
530. Design an approach for AI-driven writes into a system of record with optimistic locking.
531. How do you architect an integration when the source system rate-limits you at 10 requests/second?
532. Design a bulk data synchronization pattern between a SaaS system and a vector store.
533. How do you handle schema drift in an upstream API that your agent depends on?
534. Design an anti-corruption layer between an AI platform and a legacy ERP.
535. How would you architect an integration where the legacy system only supports flat-file exchange?
536. Design a webhook receiver that handles bursts of 100,000 events triggered by an AI action.
537. How do you secure webhooks from spoofing?
538. Design a callback architecture for asynchronous batch inference completion.
539. How do you handle partial success in a bulk API call to a model provider?
540. Design an approach for API cost attribution down to the end user.
541. How do you architect multi-region API routing for data residency compliance?
542. Design an approach for API-level canary releases of a new model version.
543. How do you handle a provider's breaking API change with 100 downstream consumers?
544. Design the error taxonomy your AI API returns. What do consumers need to distinguish?
545. How do you architect graceful degradation when a dependency's latency spikes 10x?
546. Design a request coalescing strategy for identical concurrent queries.
547. How do you handle authentication for an agent that acts as multiple different users?
548. Design an approach to propagate user identity through a chain: UI → gateway → agent → tool → system of record.
549. How do you prevent the confused-deputy problem in an AI integration layer?
550. Design an API design review checklist specifically for AI-consumed APIs.
551. `[SFDC]` Design the integration architecture between an LLM platform and Salesforce using Platform Events and REST.
552. `[SFDC]` How do you handle Salesforce governor limits when an agent triggers bulk operations?
553. `[MSFT]` Design an integration with Microsoft Graph including permission scoping and throttling.
554. `[AWS]` Design an event-driven AI pipeline with EventBridge, SQS, Lambda, and Bedrock.
555. `[GOOG]` Design an integration using Pub/Sub and Cloud Run for asynchronous AI processing.
556. `[ANTH]` Design an MCP server that fronts three internal systems, including auth and error semantics.
557. `[OAI]` Design a public-facing API for an AI product with tiered rate limits and abuse protection.
558. An integration works for 99% of records and fails for a specific 1%. Design your investigation.
559. Design an approach for replaying failed AI processing without duplicating side effects.
560. How do you architect testing for an integration you cannot call in a test environment?
561. Design an approach to migrate integrations from point-to-point to a hub model.
562. How do you handle a downstream system that returns 200 OK with an error body?
563. Design the observability for an integration chain spanning six systems.
564. How do you handle very large payloads (50MB documents) through an API chain?
565. Design an approach for streaming a model response into a downstream system incrementally.
566. How do you architect for a partner that can only consume a nightly file?
567. Design an integration pattern for AI results that must reach five consumers with different formats.
568. How do you version tools exposed to agents when older agents still depend on the old shape?
569. Design the deprecation policy for AI APIs consumed by autonomous agents.
570. Whiteboard the complete integration architecture for an AI assistant that reads and writes across CRM, ITSM, and HR systems.

---

## Section 7 — Security (Q571–Q660)

### 7.1 Foundational (Q571–Q600)

571. What is prompt injection and how does it differ from jailbreaking?
572. Explain direct vs. indirect prompt injection.
573. What is the OWASP Top 10 for LLM Applications? Name and explain each.
574. Define the lethal trifecta: private data, untrusted content, and external communication.
575. What is data exfiltration via model output, and how does it happen?
576. Explain training data extraction risk.
577. What is model inversion?
578. Define excessive agency in the OWASP LLM context.
579. What is insecure output handling and give a concrete example.
580. Explain supply chain risk for AI systems, including model and dataset provenance.
581. What is a system prompt leak and how serious is it?
582. Define a denial-of-wallet attack.
583. What is a sponge example?
584. Explain the risk of tool poisoning in MCP.
585. What is a rug-pull attack on an MCP server?
586. Define confused deputy in an agent context.
587. What is Zero Trust and how do its principles apply to AI systems?
588. Explain least privilege for an AI agent's credentials.
589. What is a data classification scheme and how does it drive AI controls?
590. Define tokenization vs. encryption vs. redaction for sensitive data.
591. What is a DLP control and where does it sit in an AI architecture?
592. Explain the difference between encryption in transit, at rest, and in use.
593. What is a customer-managed key and why do enterprises ask for it?
594. Define zero data retention and what it does and does not guarantee.
595. What is an input guardrail vs. an output guardrail?
596. Explain constitutional or policy-based filtering.
597. What is red teaming for AI systems?
598. Define an AI bill of materials.
599. What is secrets management and how do agents complicate it?
600. Explain the security implications of code execution tools.

### 7.2 Intermediate & Scenario (Q601–Q660)

601. Design a defense-in-depth architecture against prompt injection.
602. How do you protect an agent that reads untrusted email content?
603. Design controls for an agent that browses the public web.
604. How do you architect so that a successful prompt injection cannot cause data exfiltration?
605. Design an approach to separate trusted instructions from untrusted data in a prompt.
606. How would you detect prompt injection attempts at scale?
607. Design an output filter that prevents leaking one tenant's data to another.
608. How do you handle a model that reveals its system prompt under adversarial pressure?
609. Design a secrets architecture for an agent that needs 12 different API credentials.
610. How do you prevent an agent from logging credentials into traces?
611. Design a permission model where the agent can never exceed the invoking user's rights.
612. How do you architect just-in-time credential issuance for agent actions?
613. Design the security review checklist for onboarding a new MCP server.
614. How do you validate the provenance of a third-party MCP server?
615. Design a sandbox for agent-executed code: what is allowed and what is blocked?
616. How do you prevent SSRF through an agent's URL-fetching tool?
617. Design controls against denial-of-wallet on a public AI endpoint.
618. How do you architect abuse detection for a consumer-facing AI product?
619. Design a PII detection and redaction pipeline in front of a model API.
620. How do you handle the case where redaction breaks the use case?
621. Design an approach to prove to auditors that no PII reached a third-party API.
622. How do you architect for GDPR right-to-erasure when data is embedded in a vector store?
623. Design controls for a model that must not be used for prohibited use cases.
624. How would you architect content provenance and watermarking for AI-generated assets?
625. Design a threat model for an enterprise AI assistant. What are the top 8 threats?
626. How do you conduct a security architecture review of an agentic system?
627. Design an approach to continuous red teaming integrated into CI/CD.
628. How do you handle a zero-day prompt injection technique published publicly?
629. Design a kill switch for an AI system across 30 applications.
630. How do you architect network controls when the model provider is external?
631. Design a private connectivity architecture to a model provider (private endpoints, no public egress).
632. How do you handle a CISO requirement that all AI traffic be inspected?
633. Design an approach for securing embeddings, which can leak source content.
634. How do you architect multi-tenant isolation so a bug cannot cross tenant boundaries?
635. Design authentication for agent-to-agent communication.
636. How do you prevent replay attacks on agent action requests?
637. Design an approach to detect an agent that has been hijacked mid-session.
638. How would you architect anomaly detection on agent behavior?
639. Design the incident response plan for a suspected data leak through an LLM.
640. How do you handle a supply chain compromise of an open-weight model you deployed?
641. Design the controls for a self-hosted model on shared GPU infrastructure.
642. How do you architect protection against membership inference on a fine-tuned model?
643. Design the security architecture for a customer-facing agent with write access to billing.
644. `[MSFT]` Design an AI security architecture using Entra ID, Purview, and Defender.
645. `[AWS]` Design AI security using IAM, Bedrock Guardrails, KMS, and PrivateLink.
646. `[GOOG]` Design AI security using VPC Service Controls, CMEK, and IAM conditions.
647. `[SFDC]` Design security for an AI feature respecting Salesforce sharing rules, FLS, and shield encryption.
648. `[ANTH]` Explain how you'd secure an MCP-based enterprise deployment end to end.
649. `[OAI]` Design abuse and safety systems for an API product with 200,000 developers.
650. A penetration test extracted 40 customer records via the assistant. Lead the remediation.
651. Design a policy for what employees may and may not paste into AI tools, plus the technical enforcement.
652. How do you architect approval for AI tools that employees adopt independently?
653. Design a strategy for detecting shadow AI usage on the corporate network.
654. How would you evaluate the security posture of an AI vendor in a procurement review?
655. Design controls so that an agent's compromise cannot escalate into lateral movement.
656. How do you architect for the case where the model itself is the untrusted component?
657. Design a dual-control mechanism for high-risk agent actions.
658. How do you architect audit evidence that satisfies SOC 2 for an AI system?
659. Design a security architecture that supports both innovation speed and control. What do you actually trade?
660. Whiteboard a complete AI security reference architecture spanning identity, network, data, model, and application layers.

---
## Section 8 — Cost Optimization & FinOps (Q661–Q740)

### 8.1 Foundational (Q661–Q685)

661. What are the cost drivers of an LLM application, ranked?
662. Explain the difference between input token cost and output token cost, and why it matters.
663. What is cost per successful task and why is it better than cost per call?
664. Define unit economics for an AI feature.
665. What is prompt caching and how does it change cost math?
666. Explain batch processing discounts and their trade-offs.
667. What is provisioned throughput and when does it beat on-demand pricing?
668. Define the cost profile of a vector database.
669. What drives embedding cost, and is it usually significant?
670. Explain GPU cost drivers for self-hosted inference.
671. What is GPU utilization and why is 30% utilization a cost problem?
672. Define the cost impact of context window growth in a multi-turn conversation.
673. What is a semantic cache's expected hit rate and cost benefit?
674. Explain how retries multiply cost invisibly.
675. What is the cost impact of an agent loop with no turn limit?
676. Define showback vs. chargeback.
677. What is a cost anomaly and how would you detect one?
678. Explain the relationship between latency optimization and cost optimization — when do they conflict?
679. What is the cost of an evaluation suite and how do you keep it sustainable?
680. Define the total cost of ownership components for an enterprise AI platform.
681. What is the hidden cost of a fine-tuned model?
682. Explain reserved capacity commitments and their risk.
683. What is the cost of data egress in a multi-cloud AI architecture?
684. Define the cost of human review in a human-in-the-loop system.
685. What is the cost of an incident caused by an AI error, and how do you model it?

### 8.2 Intermediate & Scenario (Q686–Q740)

686. A customer spends $180k/month on inference. Walk through your optimization plan in priority order.
687. Design a cost model for an AI feature before it is built.
688. How do you forecast AI spend for a product with unknown adoption?
689. Design a tiered model routing strategy and quantify its savings.
690. How would you cut a RAG system's cost by 60% without hurting quality?
691. Design a prompt optimization program: what do you shorten first?
692. How do you measure whether caching is working, and what confounds the measurement?
693. Design a budget enforcement mechanism that doesn't break production.
694. How would you architect per-tenant cost caps with graceful degradation?
695. Design a cost dashboard for an executive audience. What are the five metrics?
696. How do you attribute cost to a business outcome rather than a service?
697. Design an approach to identify the 5% of users driving 60% of cost.
698. How would you handle a single query that costs $12 to answer?
699. Design a strategy for reducing output tokens without reducing answer usefulness.
700. How do you decide whether to summarize conversation history or truncate it?
701. Design an approach to reduce cost in an agent system making 25 tool calls per task.
702. How do you evaluate whether a reasoning model's extra cost is justified?
703. Design a self-hosting business case including staffing and opportunity cost.
704. At what volume does self-hosting break even? Show your model and assumptions.
705. How do you optimize GPU utilization for a bursty workload?
706. Design a strategy for using spot/preemptible capacity for AI workloads.
707. How would you reduce vector DB cost for a 200M-vector index?
708. Explain how dimensionality reduction affects cost and quality.
709. Design a data lifecycle policy for embeddings and logs.
710. How do you reduce the cost of an evaluation suite that runs on every commit?
711. Design a sampling strategy for production evaluation that keeps cost bounded.
712. How would you handle a 3x cost spike detected at 2am?
713. Design a cost regression test for prompt changes.
714. How do you prevent a well-meaning prompt improvement from doubling spend?
715. Design a chargeback model that changes team behavior, not just accounting.
716. How do you handle a business unit that refuses to pay for shared platform costs?
717. Design a negotiation position for an enterprise agreement with a model provider.
718. How do you build a cost/benefit case for prompt caching to a skeptical engineering lead?
719. Design an approach to model cost for a product with a flat-fee customer contract.
720. How do you price an AI feature for external customers given variable inference cost?
721. Design guardrails against denial-of-wallet on a freemium AI product.
722. How would you architect for a 10x traffic increase without a 10x cost increase?
723. Design a plan to move 40% of traffic from a frontier model to a smaller one, safely.
724. How do you quantify the cost of quality regressions when downgrading models?
725. `[AWS]` Design a cost optimization plan for a Bedrock-heavy architecture.
726. `[MSFT]` Design quota and PTU management for Azure OpenAI across 15 teams.
727. `[GOOG]` Design cost controls for a Vertex AI deployment with committed use discounts.
728. `[SFDC]` How would you model the cost of AI features consumed inside a Salesforce org?
729. `[ANTH]` A customer's spend is dominated by repeated long system prompts. Diagnose and fix.
730. `[OAI]` Design usage-based pricing for an AI SaaS product that protects margin.
731. Design an approach for cost-aware model selection at request time.
732. How do you handle the cost of maintaining three model providers for redundancy?
733. Design a plan to reduce total AI TCO by 30% over 12 months across an enterprise.
734. How do you decide when to stop optimizing cost?
735. Present the cost story to a CFO who thinks AI is a science project.
736. Design an approach to prove ROI for an AI platform investment.
737. How do you model the cost of an AI system that replaces 20 FTEs of manual work?
738. Design cost observability that ties a trace to a dollar amount.
739. How do you handle a provider price increase mid-contract?
740. Whiteboard an end-to-end FinOps architecture for enterprise AI: metering, attribution, budgeting, and optimization.

---

## Section 9 — Cloud & Infrastructure (Q741–Q820)

### 9.1 Foundational (Q741–Q765)

741. Compare the AI service stacks of AWS, Azure, and Google Cloud at the architecture level.
742. What is a landing zone and what does an AI landing zone add?
743. Explain VPC design considerations for AI workloads.
744. What is a private endpoint and why do enterprises require it for AI services?
745. Define region, availability zone, and their relevance to AI availability design.
746. What is data residency and how does it constrain model choice?
747. Explain the shared responsibility model as applied to managed AI services.
748. What is an identity federation and why does it matter for multi-cloud AI?
749. Define autoscaling for inference workloads and why it's harder than for web workloads.
750. What is cold start and how does it affect AI serving?
751. Explain GPU instance families and how you choose among them.
752. What is a Kubernetes node pool and how do you design one for GPUs?
753. Define model serving vs. model hosting.
754. What is an inference endpoint and what does it encapsulate?
755. Explain blue/green vs. canary deployment for models.
756. What is infrastructure as code's role in AI platforms?
757. Define a service mesh and whether AI workloads need one.
758. What is an object store's role in an AI architecture?
759. Explain data lake vs. data warehouse vs. lakehouse in an AI context.
760. What is a managed vector search service vs. self-hosted, at an infrastructure level?
761. Define multi-cloud vs. hybrid cloud and which one AI customers actually mean.
762. What is edge inference and when is it necessary?
763. Explain the network cost implications of cross-region AI traffic.
764. What is a quota and how does it differ from a rate limit in cloud AI services?
765. Define a well-architected review and its AI-specific dimensions.

### 9.2 Intermediate & Scenario (Q766–Q820)

766. `[AWS]` Design a production AI architecture on AWS: name every service and justify it.
767. `[MSFT]` Design a production AI architecture on Azure with Entra, AI Foundry, and AI Search.
768. `[GOOG]` Design a production AI architecture on Google Cloud with Vertex AI and GKE.
769. Design a multi-cloud AI architecture and then argue why the customer probably shouldn't do it.
770. Design an AI architecture that must run identically on-premises and in the cloud.
771. How do you architect for data residency across EU, US, and APAC with one codebase?
772. Design an autoscaling strategy for an inference service with 20:1 peak-to-trough traffic.
773. How do you handle GPU scarcity in capacity planning?
774. Design a disaster recovery plan with RTO of 1 hour and RPO of 5 minutes for an AI platform.
775. How do you architect cross-region failover when the model provider's regions differ from yours?
776. Design a Kubernetes architecture for hosting open-weight models with GPU sharing.
777. How would you architect a hybrid solution where embeddings are generated on-prem and stored in cloud?
778. Design the network architecture for zero public internet egress to a model provider.
779. How do you handle latency for global users when the model is served from two regions?
780. Design a caching and CDN strategy for AI-generated content.
781. How would you architect a system that must survive a full region outage?
782. Design the infrastructure for a nightly batch job processing 40M documents.
783. How do you architect storage tiering for a document corpus with 200TB of cold data?
784. Design an IaC structure for an AI platform used by 20 teams.
785. How do you handle environment parity when the model API has no test environment?
786. Design the CI/CD pipeline for an AI application including evaluation gates.
787. How do you architect secrets distribution across environments and clouds?
788. Design a strategy for migrating an AI workload from one cloud to another.
789. How do you handle a cloud provider's AI service being deprecated?
790. Design an architecture where compliance requires all inference logs to remain in-country.
791. How do you architect for FedRAMP or sovereign cloud requirements?
792. Design a strategy for GPU cost efficiency using mixed instance types.
793. How would you architect model weight distribution to 50 edge locations?
794. Design an approach to keep 12 self-hosted model deployments patched and consistent.
795. How do you monitor infrastructure health in a way that correlates with AI quality?
796. Design a load testing strategy for an LLM-backed service.
797. How do you determine capacity requirements before launch with no production data?
798. Design a queue-based architecture that smooths bursty inference demand.
799. How do you handle a workload where 5% of requests need 10x the compute?
800. Design an architecture for streaming inference over WebSockets at scale.
801. How do you architect connection pooling for high-concurrency model API access?
802. Design an approach for zero-downtime index migration in a vector database.
803. How do you architect backups for a vector store, and what does "restore" actually mean?
804. Design the observability infrastructure: metrics, logs, traces, and evals in one picture.
805. How do you handle clock skew and ordering in a distributed AI pipeline?
806. Design a multi-tenant serving architecture with noisy-neighbor protection.
807. How would you architect for a customer that requires their own dedicated infrastructure?
808. Design the infrastructure cost model for a dedicated-tenancy offering.
809. How do you architect a platform where teams can self-serve new AI environments in under an hour?
810. Design a policy-as-code approach for AI infrastructure guardrails.
811. How do you handle drift between IaC and manually changed resources in AI environments?
812. Design a strategy for testing disaster recovery without impacting production.
813. How do you architect for a 30-second maximum cold start on a self-hosted 70B model?
814. Design an approach for serving 40 fine-tuned model variants efficiently.
815. How would you architect for hardware heterogeneity across GPU generations?
816. Design a data pipeline architecture that feeds both analytics and AI retrieval.
817. How do you handle schema evolution in a lakehouse feeding a RAG system?
818. Design the infrastructure for a real-time AI feature with a 150ms p99 budget.
819. Present a cloud strategy recommendation for enterprise AI to a CIO. What are the decision criteria?
820. Whiteboard the complete cloud reference architecture for an enterprise AI platform, including networking, identity, data, serving, and operations.

---
## Section 10 — Design Patterns (Q821–Q900)

### 10.1 Pattern Knowledge (Q821–Q855)

821. Describe the prompt chaining pattern and its failure modes.
822. Explain the routing pattern and how you'd implement the router.
823. Describe the parallelization pattern (sectioning and voting).
824. Explain the orchestrator-workers pattern.
825. Describe the evaluator-optimizer loop and when it converges.
826. Explain the reflection pattern and its cost implications.
827. Describe the tool-use pattern and its preconditions.
828. What is the plan-and-execute pattern?
829. Explain the tree-of-thoughts pattern and when it's worth the cost.
830. Describe the self-consistency pattern.
831. What is the guardrail sandwich pattern?
832. Explain the cascade pattern (cheap model first, escalate on low confidence).
833. Describe the ensemble pattern for high-stakes decisions.
834. What is the extract-then-reason pattern?
835. Explain the map-reduce pattern for long documents.
836. Describe the refine pattern for iterative summarization.
837. What is the semantic router pattern?
838. Explain the fallback chain pattern.
839. Describe the circuit breaker pattern applied to model providers.
840. What is the shadow mode pattern for safe rollout?
841. Explain the strangler fig pattern applied to AI migration.
842. Describe the anti-corruption layer pattern in an AI context.
843. What is the saga pattern and how does it apply to agent actions?
844. Explain the outbox pattern for reliable AI-triggered events.
845. Describe the CQRS pattern's relevance to AI read models.
846. What is the sidecar pattern and where does it appear in AI platforms?
847. Explain the ambassador pattern for model provider access.
848. Describe the bulkhead pattern for tenant isolation.
849. What is the write-ahead log pattern for agent durability.
850. Explain the idempotency key pattern for agent tool calls.
851. Describe the human approval queue pattern.
852. What is the confidence gating pattern?
853. Explain the structured output validation-and-repair pattern.
854. Describe the context compression pattern.
855. What is the memory summarization pattern and where does it lose information?

### 10.2 Pattern Application (Q856–Q900)

856. Given a document classification workload, which pattern do you choose and why?
857. Given a complex research task, which patterns compose and in what order?
858. When would you choose cascade over routing?
859. When does reflection actively hurt output quality?
860. Design a pattern for a workflow where three extraction steps must all succeed.
861. Which pattern handles "the model sometimes returns invalid JSON," and what's the fallback?
862. Design a pattern for handling a request that may need 1 or 30 tool calls.
863. Which pattern would you use to reduce hallucination in summarization?
864. Design a pattern for a workflow with a strict latency budget and variable task complexity.
865. When is a deterministic state machine better than an agent, and how do you tell?
866. Design a pattern for combining a rules engine with an LLM.
867. Which pattern handles a task requiring both breadth and depth of search?
868. Design a pattern for multi-document comparison and synthesis.
869. Which pattern do you use when the answer must be verified against a source of truth?
870. Design a pattern for progressive disclosure of information to the model.
871. When would you use voting/ensemble and how do you resolve ties?
872. Design a pattern for a workflow where the user can interrupt and redirect mid-execution.
873. Which pattern supports resuming a failed workflow at the failure point?
874. Design a pattern for handling a task that exceeds the context window by 10x.
875. Which pattern reduces cost the most for a workload with 70% repeated queries?
876. Design a pattern for gradually increasing autonomy as confidence grows.
877. Which patterns would you standardize as a platform team, and which would you leave to app teams?
878. Design an anti-pattern catalogue: name six AI architecture anti-patterns you've seen.
879. Why is "one giant prompt that does everything" an anti-pattern, and when is it actually fine?
880. Why is "agent for everything" an anti-pattern?
881. Explain the anti-pattern of evaluating with the same model that generated the output — and when it's acceptable.
882. Why is "fine-tune first" usually an anti-pattern?
883. Explain the anti-pattern of unbounded context accumulation.
884. Why is "wrap the model in a thin abstraction" often an anti-pattern?
885. Design a decision tree that takes a use case to a pattern in five questions.
886. Given a support-deflection use case, compose the full pattern stack.
887. Given a document-processing use case with compliance review, compose the pattern stack.
888. Given a sales-research use case, compose the pattern stack and justify each choice.
889. Given a code-migration use case, compose the pattern stack.
890. Given a real-time voice assistant, which patterns are ruled out by latency?
891. Design the pattern for an AI feature that must work with 3 seconds of user attention.
892. Design the pattern stack for a workflow with a legal sign-off requirement.
893. Which pattern would you use for a task where the model must ask clarifying questions first?
894. Design a pattern for AI output that must be consistent across repeated identical requests.
895. How do you convert an inconsistent generative task into a deterministic one architecturally?
896. Design a pattern library structure you'd publish internally. What does each entry contain?
897. How do you get 30 teams to actually adopt your pattern library?
898. Design a pattern for handling ambiguity in user intent.
899. Design a pattern for graceful failure that preserves user trust.
900. Whiteboard a pattern-selection framework you'd teach to a team of 50 engineers.

---

## Section 11 — Whiteboard & System Design Exercises (Q901–Q960)

*Treat each as a 45-minute exercise. Clarify requirements first, sketch the architecture, state trade-offs, then name your metrics and failure modes.*

901. Design an enterprise AI assistant for 100,000 employees across 30 countries.
902. Design a customer support automation system handling 500,000 tickets/month.
903. Design an AI-powered document processing system for insurance claims.
904. Design a code review assistant for a 5,000-engineer organization.
905. Design an AI sales research assistant integrated with a CRM.
906. Design a contract analysis and risk-flagging platform for a legal department.
907. Design a clinical documentation assistant with HIPAA constraints.
908. Design a financial research assistant with citation requirements and market data feeds.
909. Design an AI system for regulatory compliance monitoring across 12 jurisdictions.
910. Design a multilingual customer chatbot serving 18 languages.
911. Design a voice-based AI agent for a call center with 800 concurrent calls.
912. Design an AI system that drafts and sends 50,000 personalized emails per day.
913. Design an internal search system that replaces an enterprise search portal.
914. Design an AI-powered onboarding assistant for new employees.
915. Design an AI system for supply chain exception handling.
916. Design an AI assistant embedded in a mobile app with offline requirements.
917. Design an AI system that generates and validates test cases from requirements.
918. Design a data-analysis agent that queries a warehouse and produces charts.
919. Design an AI system for real-time fraud investigation support.
920. Design an AI feature that summarizes 3-hour meeting recordings with action items.
921. Design an AI system that migrates 2 million lines of legacy code.
922. Design a knowledge management system that stays current without manual curation.
923. Design an AI grading system for 200,000 student essays.
924. Design an AI-powered incident response copilot for an SRE team.
925. Design a personalization engine that uses an LLM without violating privacy rules.
926. Design an AI system that reviews and approves expense reports.
927. Design a marketing content generation platform with brand-safety controls.
928. Design an AI system for product catalog enrichment across 10M SKUs.
929. Design an AI agent that manages IT service requests end to end.
930. Design a real-time translation system for a global video conferencing product.
931. Design an AI system that reads emails and updates a CRM automatically.
932. Design an AI assistant for field technicians with poor connectivity.
933. Design an AI-driven pricing recommendation system with human approval.
934. Design an AI system that monitors 5,000 news sources for risk signals.
935. Design a compliance chatbot that must never give incorrect regulatory guidance.
936. Design an AI system that reconciles data discrepancies across three ERPs.
937. Design a developer platform that lets teams ship AI features in a week.
938. Design an AI evaluation platform used by 40 product teams.
939. Design an AI observability platform from scratch.
940. Design a prompt management system for an enterprise with 2,000 prompts.
941. Design an AI gateway serving 200 internal applications.
942. Design a multi-agent system that runs a weekly business review.
943. Design an AI system with a hard requirement of zero data retention anywhere.
944. Design an AI system for a government agency with air-gapped classified data.
945. Design an AI product for 50M consumer users at $0.002 cost per session.
946. Design an AI system where 100% of outputs must be human-reviewed at 10,000/day.
947. Design a system that detects AI-generated content in user submissions.
948. Design an AI-powered recommendation system for an e-commerce site with 100M users.
949. Design an AI system that must be certified under the EU AI Act as high-risk.
950. Design a migration from an existing rules-based chatbot serving 2M users.
951. Design a platform that lets customers bring their own model.
952. Design an AI system that operates on streaming data with sub-second decisions.
953. Design an AI-powered ETL system that self-heals on schema changes.
954. Design an AI system that must produce identical output for identical input, forever.
955. Design an AI feature for a product where 40% of users are on 3G connections.
956. Design an AI system with a 10-year data retention and reproducibility requirement.
957. Design an AI platform for a company that acquires 4 companies per year.
958. Design an AI system where the model is one of five ensemble decision sources.
959. Design an AI capability that must be sold as a product to 500 enterprise customers.
960. Design your ideal enterprise AI reference architecture, then critique it yourself.

---
## Section 12 — Company-Specific & Behavioral (Q961–Q1000)

### 12.1 Microsoft (Q961–Q967)

961. `[MSFT]` Walk me through how you'd position Azure AI Foundry against a customer's existing multi-cloud strategy.
962. `[MSFT]` A customer has Copilot licenses but low adoption. Diagnose architecturally and organizationally.
963. `[MSFT]` Design a solution that extends Microsoft 365 Copilot with custom enterprise data.
964. `[MSFT]` How would you handle a customer who wants Azure OpenAI but is blocked on quota?
965. `[MSFT]` Explain the Growth Mindset principle with a concrete example of a technical decision you got wrong.
966. `[MSFT]` Describe a time you influenced an architecture decision without authority.
967. `[MSFT]` How do you handle a partner-led delivery where the partner's architecture is weaker than yours?

### 12.2 Amazon / AWS (Q968–Q975)

968. `[AWS]` Tell me about a time you dove deep into a problem others had given up on. (Dive Deep)
969. `[AWS]` Describe a time you disagreed with a decision and committed anyway. (Have Backbone; Disagree and Commit)
970. `[AWS]` Tell me about a time you delivered results under a hard constraint. (Deliver Results)
971. `[AWS]` Describe a time you simplified an over-engineered design. (Invent and Simplify)
972. `[AWS]` Tell me about a time you were wrong about a customer's needs. (Customer Obsession)
973. `[AWS]` Write the press release and FAQ for an enterprise AI platform you'd build. (Working Backwards)
974. `[AWS]` Design a Bedrock-centric architecture and defend every service choice against a cheaper alternative.
975. `[AWS]` Tell me about a time you raised the bar on a team's technical standards. (Hire and Develop the Best)

### 12.3 OpenAI (Q976–Q981)

976. `[OAI]` A customer is evaluating you against two competitors. Structure the technical evaluation you'd propose.
977. `[OAI]` Design a solution for a customer who wants to move from prototype to 1M users in 90 days.
978. `[OAI]` How do you explain model non-determinism to an enterprise buyer who expects software to be deterministic?
979. `[OAI]` Tell me about the most technically ambiguous project you've led.
980. `[OAI]` How do you decide what to build for one customer vs. what to push into the product?
981. `[OAI]` Describe how you'd run a two-week technical POC with a Fortune 100 customer.

### 12.4 Anthropic (Q982–Q988)

982. `[ANTH]` How do you think about the trade-off between capability and safety in an enterprise deployment?
983. `[ANTH]` A customer wants to remove all guardrails to improve task completion. How do you respond?
984. `[ANTH]` Describe how you'd help a customer design an agent system they can actually trust.
985. `[ANTH]` Explain to a non-technical executive why the model sometimes refuses, and what to do about it.
986. `[ANTH]` Tell me about a time you told a customer their idea was a bad one.
987. `[ANTH]` How would you help a customer build an evaluation practice from nothing?
988. `[ANTH]` Design the enterprise deployment story for MCP inside a security-conservative organization.

### 12.5 Salesforce (Q989–Q994)

989. `[SFDC]` Design an AI solution that respects the Salesforce sharing model end to end.
990. `[SFDC]` How do you architect around governor limits when AI triggers bulk data operations?
991. `[SFDC]` Design an architecture connecting Data Cloud, an LLM, and a customer-facing experience.
992. `[SFDC]` A customer has 12 years of customizations. How do you introduce AI without a rewrite?
993. `[SFDC]` Explain how you'd handle AI features across a multi-org Salesforce landscape.
994. `[SFDC]` Design the trust and audit story for AI-generated actions inside a CRM.

### 12.6 Google (Q995–Q997)

995. `[GOOG]` Design an AI system for consumer scale and explain what changes vs. an enterprise design.
996. `[GOOG]` How do you balance model quality against serving cost at billions of requests?
997. `[GOOG]` Design a Vertex AI architecture with strict data governance via VPC Service Controls.

### 12.7 Cross-Company Behavioral (Q998–Q1000)

998. Tell me about the most complex AI architecture you've delivered. What would you change now?
999. Describe a time an AI project you led failed. What was the architectural root cause?
1000. How do you keep your architecture judgment current in a field that changes every quarter?

---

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

## Appendix C — Question Count by Section

| Section | Topic | Range | Count |
|---|---|---|---|
| 1 | Enterprise Architecture | 1–100 | 100 |
| 2 | Claude | 101–190 | 90 |
| 3 | GPT / Multi-Model | 191–260 | 70 |
| 4 | RAG | 261–380 | 120 |
| 5 | Agents | 381–490 | 110 |
| 6 | APIs & Integration | 491–570 | 80 |
| 7 | Security | 571–660 | 90 |
| 8 | Cost Optimization | 661–740 | 80 |
| 9 | Cloud & Infrastructure | 741–820 | 80 |
| 10 | Design Patterns | 821–900 | 80 |
| 11 | Whiteboard / System Design | 901–960 | 60 |
| 12 | Company-Specific & Behavioral | 961–1000 | 40 |
| | **Total** | | **1000** |
