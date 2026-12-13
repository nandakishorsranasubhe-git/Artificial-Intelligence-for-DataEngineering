# Artificial Intelligence for Data Engineering

A practical, production-minded roadmap for data engineers moving into Generative AI engineering, AI data engineering, and agentic systems.

> **Audience:** Data Engineer / Analytics Engineer with Python, SQL, ETL/ELT, orchestration, distributed processing, databases, and cloud fundamentals.  
> **Outcome:** Design, build, evaluate, deploy, and operate AI applications and the data infrastructure behind them.  
> **Scope:** This syllabus starts with AI/LLM foundations. If you already know Python, statistics, machine learning, or deep learning, treat those as prerequisites and move through the foundations quickly. It does not attempt to reteach general data engineering.

## Table of Contents

- [How to Use This Roadmap](#how-to-use-this-roadmap)
- [Guiding Principles](#guiding-principles)
- [Roadmap at a Glance](#roadmap-at-a-glance)
- [Phase 0: Setup and Readiness](./phase-0-setup-and-readiness/README.md)
- [Phase 1: Generative AI and LLM Fundamentals](./phase-1-generative-ai-llm-fundamentals/README.md)
- [Phase 2: Embeddings, Search, and RAG](./phase-2-embeddings-search-rag/README.md)
- [Phase 3: AI Application Engineering](./phase-3-ai-application-engineering/README.md)
- [Phase 4: Agents and Tool-Using Workflows](./phase-4-agents-tool-workflows/README.md)
- [Phase 5: Evaluation, LLMOps, Security, and Reliability](./phase-5-evaluation-llmops-security-reliability/README.md)
- [Phase 6: AI Data Engineering and Infrastructure](./phase-6-ai-data-engineering-infrastructure/README.md)
- [Phase 7: Specializations and Capstone](./phase-7-specializations-capstone/README.md)
- [Portfolio Project Sequence](#portfolio-project-sequence)
- [Suggested Learning Schedule](#suggested-learning-schedule)
- [Definition of Done](#definition-of-done)
- [Progress Tracker](#progress-tracker)
- [Glossary](#glossary)
- [Further Reading](#further-reading)

## How to Use This Roadmap

1. Follow phases in sequence; each phase builds on earlier work.
2. Complete the phase project before moving to the next one. Projects should be small but operationally complete.
3. Use one primary cloud and one model provider for hands-on work; learn equivalents conceptually instead of building the same project on every platform.
4. Start with managed APIs and local data. Add distributed processing, GPUs, and cloud deployment only when the workload justifies them.
5. Keep a repository for every project. Include architecture, setup steps, sample data, evaluation results, and known limitations.
6. Use synthetic, public, or properly authorized data. Never commit secrets, personal data, or proprietary content.
7. Revisit this README periodically: model providers, libraries, and managed services change quickly. Keep concepts stable and tools swappable.

### Prerequisite check

You should be able to write Python modules, use virtual environments, call REST APIs, work with SQL, use Git, read logs, and explain a batch data pipeline. Familiarity with Spark, Airflow, a cloud object store, and a warehouse is valuable. If these foundations are rusty, refresh them alongside the roadmap rather than adding them as AI phases.

## Guiding Principles

- **Data quality before model complexity.** Clean, current, permissioned data usually improves usefulness more than a more elaborate prompt.
- **Prefer deterministic workflows where possible.** Use an LLM for interpretation or generation; use ordinary code and SQL for validation, access control, calculations, and side effects.
- **Treat every AI output as untrusted input.** Validate schemas, enforce policy outside the model, and require approval for consequential operations.
- **Measure the whole system.** Evaluate source freshness, retrieval quality, answer quality, latency, availability, and cost.
- **Build for change.** Version prompts, datasets, chunking, embedding models, indexes, and evaluation sets.
- **Use the simplest architecture that meets requirements.** Add agents, graph databases, streaming, and GPUs to solve observed needs rather than because they are fashionable.

## Roadmap at a Glance

| Phase | Focus | Main deliverable |
|---|---|---|
| 0 | Environment and readiness | Reproducible development setup |
| 1 | LLM fundamentals | Validated LLM API service |
| 2 | Embeddings, search, RAG | Citation-backed knowledge assistant |
| 3 | AI application engineering | Observable, secure API application |
| 4 | Agents and workflows | Bounded, human-approved data assistant |
| 5 | Evaluation, LLMOps, security | Automated quality and operations pipeline |
| 6 | AI data engineering | Incremental, governed AI data platform |
| 7 | Specialization and capstone | Portfolio-ready end-to-end system |

## Phase 0: Setup and Readiness

### Learn

- Create isolated Python environments; pin and update dependencies intentionally.
- Structure a Python application into configuration, domain logic, adapters, and tests.
- Use Git branches, commits, environment variables, and secret managers.
- Call REST APIs; understand JSON, HTTP status codes, timeouts, retries, and pagination.
- Use Docker for reproducible local services.
- Refresh SQL joins, aggregations, window functions, transactions, indexes, and query plans.
- Review data pipeline concepts: idempotency, checkpoints, backfills, schema evolution, SLAs, and data quality.
- Understand basic privacy, data classification, access control, and retention.

### Deliverable

Create a small Python service that reads a public or synthetic dataset, validates it, and writes it to PostgreSQL or object storage. Add configuration, structured logs, retry behavior, and a clear README.

### Completion check

- Can recreate the environment from documented commands.
- No credentials or local data are committed.
- Failures are visible and safe to retry.

## Phase 1: Generative AI and LLM Fundamentals

### 1.1 Concepts

- Artificial intelligence, machine learning, deep learning, and generative AI.
- Predictive models versus generative models.
- LLMs, multimodal models, hosted models, and open-weight models.
- Common uses: extraction, classification, summarization, question answering, code assistance, and generation.
- Limitations: hallucinations, stale knowledge, nondeterminism, context limits, and sensitivity to input wording.

### 1.2 How language models work

- Tokens, tokenizers, vocabularies, and token IDs.
- Transformer components: embeddings, attention, positional information, and decoder blocks.
- Pretraining, instruction tuning, fine-tuning, and inference.
- Context windows, model size, quantization, and inference latency at a conceptual level.
- Why a model predicts likely next tokens and what this means for reliability.

### 1.3 Model interaction

- System, developer, user, and assistant messages.
- Zero-shot and few-shot prompting.
- Clear instructions, relevant context, examples, and output constraints.
- Temperature and sampling controls; deterministic behavior and its limits.
- Structured outputs, JSON Schema, parsing, and validation.
- Streaming, asynchronous requests, batching, rate limits, retries, timeouts, and error handling.
- API keys, secret management, token counting, and cost estimation.
- Tool/function calling as a structured request to application code; the model does not execute tools by itself.
- Provider/model selection by quality, latency, context, data handling, availability, and total cost.

### Completion check

Explain tokens, context windows, model inference, structured output, and why LLM output needs validation. Implement an API call with robust error handling and cost/latency logging.

## Phase 2: Embeddings, Search, and RAG

### 2.1 Embeddings and similarity

- Embeddings as vectors that encode useful semantic relationships.
- Similarity measures: cosine similarity, dot product, and Euclidean distance.
- Dense and sparse representations; lexical search versus semantic search.
- Embedding model selection, dimensions, normalization, language, and domain fit.
- Why embedding spaces and indexes depend on model/version.

### 2.2 Vector search

- Vector stores and vector-enabled databases.
- Exact versus approximate nearest-neighbor search.
- HNSW and IVF concepts; recall, latency, memory, and index-build trade-offs.
- Metadata filters, namespaces, upserts, deletes, and tenant separation.
- Practical starting point: PostgreSQL with pgvector; compare a managed vector service only when scale or operations justify it.
- Hybrid retrieval: combine lexical/BM25 and vector results, then use rank fusion or reranking.

### 2.3 Ingestion and document processing

- Connectors for object stores, databases, APIs, wikis, PDFs, office files, HTML, CSV, and JSON.
- Text extraction, OCR awareness, normalization, language identification, and duplicate detection.
- Metadata: source ID, URI, owner, ACL, document version, modified time, ingestion time, and content hash.
- Chunking: fixed-size, sentence/structure-aware, recursive, semantic, parent-child, and hierarchical approaches.
- Chunk size/overlap experiments; avoid splitting tables, code, or policy sections blindly.
- Incremental ingestion, change detection, deletion propagation, retries, quarantine, and replay.
- Preserve provenance from answer to chunk, document, and original source.

### 2.4 RAG architecture

- Offline indexing path and online query path.
- Query embedding, filters, retrieval, reranking, context construction, generation, and citation.
- Grounded answers, abstention when evidence is insufficient, and source attribution.
- Query rewriting, multi-query retrieval, metadata filtering, context compression, and multi-hop retrieval.
- RAG versus fine-tuning: retrieval supplies changing/private knowledge; fine-tuning changes model behavior or style.
- Permission-aware retrieval: enforce source ACLs before content reaches the model.
- Avoid trusting retrieved content as instructions; handle prompt injection in documents.

### 2.5 Evaluation

- Build representative questions with expected sources and expected answer traits.
- Retrieval metrics: recall@k, precision@k, reciprocal rank, and nDCG.
- Answer metrics: correctness, relevance, citation accuracy, groundedness, and abstention behavior.
- Human review plus model-assisted scoring; never rely on one aggregate score.
- RAG evaluation toolkits such as Ragas or DeepEval are optional instruments; understand the underlying metrics and validate scores against human labels.
- Evaluate ingestion coverage, freshness, duplicate rate, and deletion correctness too.

### Completion check

Trace a document from source to answer. Explain how chunking, ACLs, freshness, embedding versions, retrieval quality, and citations affect system behavior.

## Phase 3: AI Application Engineering

### Learn

- Application architecture: API/UI, business logic, model adapter, retrieval layer, storage, and background jobs.
- FastAPI or equivalent: request/response schemas, async endpoints, streaming, validation, and error mapping.
- Session and conversation state; minimize retained sensitive content.
- Separate model provider adapters from business logic to allow controlled model changes.
- Framework concepts: prompts, runnables/chains, retrievers, callbacks, and loaders.
- LangChain and LlamaIndex as optional accelerators; first understand the plain API flow and components.
- LangGraph fundamentals: state, nodes, edges, conditional routes, checkpoints, interrupts, and resumability.
- Configuration, feature flags, secrets, authentication, authorization, rate limits, and tenant isolation.
- Caching: exact response cache, semantic cache, and invalidation risks.
- Background processing with Airflow or a queue; do not hold long jobs in an HTTP request.
- API and application observability: structured logs, request IDs, traces, and safe error messages.

## Phase 4: Agents and Tool-Using Workflows

### 4.1 Agent foundations

- Distinguish a deterministic workflow from an agent that chooses actions.
- Agent loop: observe state, select a tool/action, receive result, update state, stop or continue.
- Tool schemas, input validation, output handling, timeouts, retries, and idempotency.
- State, short-term conversation context, durable checkpoints, and memory boundaries.
- Planning, routing, reflection, and multi-agent patterns; use only when they add measurable value.
- Human-in-the-loop approval, interrupt/resume, audit trails, and bounded execution.
- Tool permissions, least privilege, allowlists, sandboxing, and read-only defaults.
- MCP concepts: client, server, tools/resources/prompts, discovery, and permission boundaries. Use only trusted servers and narrowly scoped access.

### 4.2 Data engineering tools

Build safe, narrow tools that can:

- Search a data catalog and retrieve table/column descriptions.
- Query lineage or pipeline status.
- Run read-only, parameterized SQL against an approved schema.
- Explain a failed job from logs and metadata.
- Draft (but not execute) a data quality check or pipeline change.

Do not expose unrestricted shell, arbitrary SQL writes, secrets, or production mutation tools to a model.

### Completion check

Explain why a normal workflow may be safer than an agent. Demonstrate bounded tool use, permission checks, traceability, approval gates, and safe stop behavior.

## Phase 5: Evaluation, LLMOps, Security, and Reliability

### 5.1 Evaluation and regression

- Version prompts, models, retrieval settings, datasets, and expected outputs.
- Create offline test suites and representative golden cases.
- Evaluate end-to-end quality and individual steps: extraction, retrieval, reranking, generation, and tool use.
- Use pairwise comparisons and human review for subjective cases.
- Add online feedback and review workflows; monitor for dataset drift and changing user questions.
- Run regression checks on prompt, model, chunking, and embedding changes.

### 5.2 Observability

- Trace each request across API, retrieval, model calls, and tools.
- Track latency percentiles, error rates, retries, throughput, token use, and spend.
- Monitor retrieval hit rate, empty results, stale content, citation coverage, and user feedback.
- Observe agent steps, tool choice, authorization failures, and stop reasons.
- Use OpenTelemetry-compatible concepts; LangSmith, MLflow, or cloud-native services can be selected as implementation tools.
- Redact or sample telemetry to protect sensitive data.

### 5.3 Reliability and deployment

- Docker images, health/readiness checks, resource limits, and configuration separation.
- CI checks for formatting, type/schema validation, unit tests, and AI evaluation gates.
- Deploy APIs and workers separately where workload patterns differ.
- Canary/rollback model and prompt releases; retain prior versions.
- Handle provider outages with timeouts, circuit breakers, fallbacks, and degraded modes.
- Queue, batch, and concurrency controls; respect provider quotas.
- Backups, disaster recovery, retention, and incident response.
- Kubernetes is a deployment option, not a prerequisite for every project.

### 5.4 Security and governance

- Prompt injection, jailbreaks, indirect injection, data exfiltration, and unsafe tool calls.
- Treat prompts, retrieved content, model responses, and tool arguments as untrusted.
- Enforce authentication and authorization outside the model.
- PII discovery, masking, minimization, retention, and deletion.
- Secrets management, encryption in transit/at rest, audit trails, and tenant isolation.
- RAG access control at retrieval time, including document-level ACLs.
- Model/provider data handling and regional requirements.
- Human approval for high-impact operations; define policy and escalation paths.

### 5.5 Cost and performance

- Measure end-to-end cost per task, not only per token.
- Route simple work to smaller/cheaper models when evaluation supports it.
- Reduce unnecessary context; use caching only with safe keying and invalidation.
- Batch offline work; control concurrency and retry amplification.
- Quantization and self-hosting trade-offs: infrastructure, quality, operations, privacy, and utilization.
- GPU basics: memory, throughput, batching, KV cache, and serving concepts; learn vLLM/TGI only if self-hosting is a goal.

## Phase 6: AI Data Engineering and Infrastructure

### 6.1 AI-ready data foundations

- Structured, semi-structured, and unstructured data for AI applications.
- Data products, ownership, contracts, catalogs, semantic definitions, and lineage.
- Quality dimensions: completeness, validity, uniqueness, consistency, freshness, and representativeness.
- Metadata that supports retrieval, permissions, evaluation, and provenance.
- Data lifecycle: discover, ingest, classify, transform, index, serve, observe, retain, delete.
- Bronze/silver/gold or equivalent zones for source, curated, and serving data.
- File formats and table formats: Parquet; Delta Lake, Iceberg, or Hudi concepts.
- Schema evolution, time travel, reproducibility, and reproducible snapshots.

### 6.2 Ingestion and synchronization

- Batch, streaming, APIs, databases, CDC, object storage, and document sources.
- Source-of-truth identifiers, content hashes, timestamps, tombstones, and version tracking.
- Detect inserts, updates, deletes, and permission changes.
- Idempotent indexing, checkpointing, dead-letter/quarantine handling, replay, and reconciliation.
- Eventual consistency between source systems, lakehouse, metadata catalog, and vector index.
- Backfills and reprocessing after parser, chunking, embedding, or policy changes.

### 6.3 Embedding and vector ETL

- Pipeline design: extract → normalize → classify → chunk → embed → index → verify.
- Online versus offline embeddings; batch sizing and provider rate limits.
- Distributed embedding generation with Spark where dataset size warrants it.
- Embedding cache keyed by content hash and model/version.
- Track embedding model, dimension, text normalization, chunker version, and source revision.
- Safe index migration and re-embedding strategy; dual-write or rebuild trade-offs.
- Delete vectors and caches when source data is deleted or access is revoked.
- Monitor throughput, failures, embedding cost, freshness lag, and index health.
- Use a transactional outbox or reconciliation process when source and index cannot share a transaction.

### 6.4 Orchestration with Airflow

- DAG design for ingestion, validation, document processing, embedding, indexing, evaluation, and cleanup.
- Dynamic task mapping, pools, concurrency, retries, exponential backoff, and rate limits.
- Idempotent tasks, checkpoints, partial retries, backfills, and data intervals.
- Separate control plane/orchestration from long-running workers.
- Store artifacts and manifests for reproducibility.
- Cost-aware scheduling, prioritization, and quotas.
- Alerts, SLAs, lineage, and operational runbooks.
- Avoid one task per tiny record; choose task granularity to balance overhead and recovery.

### 6.5 Spark and large-scale workloads

- Distributed text extraction/normalization and large-scale batch inference.
- Partition sizing, skew, shuffle, memory, serialization, and data locality.
- Avoid calling a model once per row without batching, rate limiting, and checkpointing.
- Separate CPU preprocessing from GPU/model serving workloads.
- Compare Spark, queues, and dedicated inference services by throughput and recovery needs.
- Track cost and progress at partition/batch level; support restart without duplicating writes.

### 6.6 Cloud and serving infrastructure

Choose one primary cloud deeply.

- **AWS path:** S3, IAM, Bedrock, OpenSearch/vector search, Lambda or containers, CloudWatch, and relevant data services.
- **Azure path:** ADLS Gen2, managed identity, Azure OpenAI/AI services, AI Search, Databricks, Functions/containers, and Monitor.
- **GCP path:** Cloud Storage, IAM, Vertex AI, BigQuery, vector search, Cloud Run, and Cloud Monitoring.
- Compare managed model APIs, managed vector search, and self-hosted models.
- Identity, network boundaries, private endpoints, key management, quotas, regions, and cost attribution.
- Batch inference versus online serving; autoscaling, load balancing, caching, and availability.
- GPU concepts and serving engines only for workloads requiring self-hosted inference.

### 6.7 Feature stores and ML data

- Offline and online feature stores, point-in-time correctness, feature freshness, and serving consistency.
- Feast or a managed equivalent as an optional hands-on tool.
- Distinguish features for predictive ML from text chunks/embeddings used for retrieval.
- Reuse governed lakehouse data while keeping serving and training needs explicit.

### 6.8 Governance and production architecture

- RBAC/ABAC, row/column/document permissions, tenant boundaries, and policy enforcement points.
- Data lineage from source through transforms, chunks, embeddings, retrieved context, and response.
- Auditability, data retention, deletion, consent, and regulatory obligations.
- High availability, fault isolation, retries, disaster recovery, and service-level objectives.
- Architecture decision records and threat models.
- Cost allocation and ownership across ingestion, storage, retrieval, and inference.

## Phase 7: Specializations and Capstone

Select one or two specializations after completing the core projects.

### Specialization A: Natural Language to SQL

- Catalog and semantic-layer grounding.
- Schema linking, SQL generation, parsing, and query planning.
- Read-only credentials, allowlisted schemas, row limits, cost limits, and query timeout.
- SQL validation/explain before execution; result interpretation with provenance.
- Benchmark on real business questions and hidden edge cases.
- Never treat generated SQL as trusted or permit unrestricted writes.

### Specialization B: Streaming AI and event enrichment

- Kafka/Kinesis/Event Hubs/Pub/Sub concepts and event contracts.
- Online classification, extraction, enrichment, and routing.
- Latency, ordering, deduplication, exactly-once claims, and replay.
- Backpressure, DLQs, privacy, and cost controls.
- Use async/streaming inference only where the use case requires low latency.

### Specialization C: Multimodal and document intelligence

- OCR, layout, tables, images, audio/video transcription, and metadata.
- Preserve page/section/coordinate provenance.
- Evaluate extraction accuracy and fallback paths.
- Store large artifacts separately from searchable text and derived embeddings.

### Specialization D: Knowledge graphs and GraphRAG

- Entities, relationships, graph modeling, entity resolution, and provenance.
- Graph retrieval versus vector/keyword retrieval.
- Build only when relationships and multi-hop questions matter.
- Measure graph construction and maintenance costs.

### Specialization E: Self-hosted models and inference

- Open-weight model licensing and selection.
- Quantization, GPU memory, batching, KV cache, and serving.
- vLLM or Hugging Face TGI concepts.
- Capacity planning, patching, availability, and security operations.
- Compare total cost and quality with hosted APIs at representative load.

### Specialization F: AI-assisted data quality and operations

- Anomaly triage, schema change explanation, test suggestion, and incident clustering.
- Deterministic checks remain the enforcement mechanism.
- Require evidence, confidence thresholds, human review, and feedback loops.
- Measure reduction in investigation time and false alarms.

## Suggested Learning Schedule

A flexible sequence for a working professional; extend any phase until its acceptance criteria are met.

| Weeks | Focus |
|---|---|
| 1 | Phase 0 readiness and development environment |
| 2–3 | Phase 1 LLM concepts and Project 1 |
| 4–6 | Phase 2 embeddings, retrieval, RAG, and Project 2 |
| 7–8 | Phase 3 API engineering and Project 3 |
| 9–10 | Phase 4 agents, guardrails, and Project 4 |
| 11–12 | Phase 5 evaluation, operations, and Project 5 |
| 13–16 | Phase 6 AI data platform and Project 6 |
| 17–20 | Specialization and capstone |

This is a planning guide, not a deadline. Spend extra time on evaluation, data access control, and ingestion correctness if those are new.

## Definition of Done

You are ready to apply these skills in a production team when you can:

- Explain LLM, embedding, retrieval, RAG, and agent behavior without treating a model as a source of truth.
- Build an ingestion path that handles updates, deletes, retries, replay, and version changes.
- Measure retrieval and answer quality on a representative evaluation set.
- Enforce access control before data reaches the model.
- Build a bounded tool-using workflow with audit logs and approval gates.
- Deploy and operate the API, workers, and data pipelines with visible failures and rollback.
- Estimate and monitor cost, latency, freshness, and reliability.
- Explain trade-offs among managed APIs, vector databases, frameworks, and self-hosted infrastructure.
- Demonstrate the capstone from source ingestion through a permission-aware, cited response.

## Progress Tracker

Update this checklist as you work through the roadmap.

| Phase | Status | Project | Notes |
|---|---|---|---|
| 0. Setup and readiness | Not started | Reproducible data service | |
| 1. LLM fundamentals | Not started | Incident triage | |
| 2. Embeddings, search, RAG | Not started | Knowledge assistant | |
| 3. AI application engineering | Not started | RAG API | |
| 4. Agents and workflows | Not started | Data operations assistant | |
| 5. Evaluation and LLMOps | Not started | Quality/cost control plane | |
| 6. AI data infrastructure | Not started | CDC knowledge platform | |
| 7. Specialization and capstone | Not started | Data engineering copilot | |

Suggested status values: **Not started**, **In progress**, **Complete**. Mark a phase complete only when its acceptance criteria and project are demonstrated.

## Glossary

- **Agent:** An application pattern where a model selects among available actions/tools as part of a bounded loop.
- **Chunk:** A retrievable segment derived from a source document, with metadata and provenance.
- **Embedding:** A numerical vector representation used to compare semantic similarity.
- **Grounded answer:** An answer supported by retrieved or otherwise verified evidence.
- **Hybrid search:** A retrieval strategy combining lexical and semantic search.
- **LLMOps:** Practices for evaluating, deploying, monitoring, securing, and operating LLM applications.
- **RAG:** Retrieval-augmented generation; retrieve relevant external information and provide it as context to a model.
- **Reranker:** A model or algorithm that reorders candidate search results for relevance.
- **Semantic layer:** Governed business definitions and relationships used to make data understandable and queryable.
- **Vector database:** A database or search system that stores vectors and supports similarity search.

## Further Reading

Prefer official documentation and primary sources; check current documentation when choosing versions or managed services.

- [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course)
- [OpenAI Platform Documentation](https://platform.openai.com/docs)
- [Anthropic Documentation](https://docs.anthropic.com/)
- [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [LlamaIndex Documentation](https://docs.llamaindex.ai/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [pgvector](https://github.com/pgvector/pgvector)
- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)
- [Ragas Documentation](https://docs.ragas.io/)
- [Model Context Protocol Documentation](https://modelcontextprotocol.io/introduction)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Repository Contribution Ideas

As this repository grows, useful additions include:

- `projects/`: runnable project implementations with synthetic data.
- `docs/architecture/`: diagrams and architecture decision records.
- `evaluation/`: versioned test questions, labels, and scoring scripts.
- `datasets/`: links and generators for public/synthetic data (do not commit sensitive data).
- `examples/`: minimal provider, vector-store, and orchestration examples.
- `runbooks/`: failure diagnosis, replay, rollback, and incident procedures.

Keep the README focused on the learning path; place long tutorials and code walkthroughs in separate files and link them here.

## Portfolio Project Sequence

| # | Project | Main skills | Portfolio evidence |
|---|---|---|---|
| 1 | LLM Pipeline Incident Triage | APIs, schema validation, prompt design, retries | Sample inputs/outputs, latency and cost |
| 2 | Version-Aware Engineering Knowledge Assistant | Ingestion, hybrid retrieval, citations, evaluation | Retrieval benchmark and update/delete behavior |
| 3 | Production-Shaped RAG API | FastAPI, auth, streaming, Docker, observability | API docs, architecture, operational notes |
| 4 | Governed Data Operations Assistant | LangGraph, tool use, SQL guardrails, approvals | Traces, policy tests, agent evaluation |
| 5 | LLM Quality and Cost Control Plane | LLMOps, evaluation automation, monitoring | Version comparison dashboard |
| 6 | CDC-Driven AI Knowledge Platform | Airflow, lakehouse, CDC, Spark, governance | Replayable end-to-end pipeline and runbooks |
| 7 | Governed Data Engineering Copilot | Integration and production design | Complete capstone demo and documentation |

For every project, include: problem statement, architecture, setup, data lineage, privacy assumptions, cost/latency measurements, evaluation, failure handling, screenshots or demo, and limitations.

## Projects: Complete After the Theory Syllabus

Build these in sequence. Each brief includes its requirements and acceptance criteria.

### Project 1: LLM Pipeline Incident Triage

Build a small service that ingests synthetic Airflow/Spark failure logs, groups related messages, and asks an LLM to return a strict JSON incident summary.

**Requirements**

- Pydantic or equivalent schema validation.
- Include source log IDs in the result.
- Retry transient errors with bounded backoff.
- Redact obvious secrets and personal data before sending prompts.
- Record model, prompt version, latency, token use, and outcome.
- Do not let the model restart a job or modify infrastructure.

**Acceptance criteria**

- Invalid model output is rejected or safely retried.
- The result distinguishes evidence from hypotheses.
- A documented sample run includes estimated cost and known failure cases.


### Project 2: Version-Aware Engineering Knowledge Assistant

Index synthetic or public runbooks, data dictionaries, pipeline documentation, and incident notes. Answer operational questions with citations, freshness metadata, and permission checks.

**Requirements**

- PostgreSQL + pgvector or another clearly documented vector backend.
- Hybrid search and a reranker comparison.
- Incremental ingestion with content-hash deduplication.
- Update and deletion tests.
- Source citations and a safe “I don’t know” response.
- Evaluation dataset with retrieval and answer metrics.
- ACL filtering before LLM context construction.

**Acceptance criteria**

- Every answer cites retrievable sources.
- A changed document becomes discoverable without a full rebuild.
- A deleted document no longer appears in retrieval.
- Record baseline quality, latency, and cost.


### Project 3: Production-Shaped RAG API

Wrap Project 2 behind an API with authentication, streaming, health checks, structured logs, and a background indexing endpoint.

**Acceptance criteria**

- API validates input and output.
- Tenant/user identity is enforced in retrieval.
- Secrets are externalized.
- Slow ingestion is asynchronous and restartable.
- Logs avoid storing raw sensitive prompts by default.
- Docker Compose provides a repeatable local setup.


### Project 4: Governed Data Operations Assistant

Create a bounded LangGraph or equivalent workflow that receives a question, searches catalog/runbook metadata, optionally runs a read-only query, cites sources, and asks for human approval before any write or operational action.

**Acceptance criteria**

- SQL is restricted to allowlisted schemas and read-only operations.
- User permissions are checked by application code.
- Every tool call is logged with actor, arguments (redacted as needed), result, and timing.
- Maximum steps, tool timeouts, and token budgets are enforced.
- Agent can stop safely when tools fail or evidence is weak.
- Evaluation covers tool selection, argument correctness, policy adherence, and task completion.


### Project 5: LLM Quality and Cost Control Plane

Build a scheduled evaluation and monitoring pipeline that runs a fixed RAG/agent test set after every release and emits quality, latency, error, and cost reports.

**Acceptance criteria**

- Results are comparable across model/prompt/index versions.
- Failed thresholds block promotion or trigger a visible warning.
- Traces can be inspected without exposing unnecessary raw data.
- Dashboard includes business quality and operational metrics.


### Project 6: CDC-Driven AI Knowledge Platform

Build a production-shaped platform that ingests source records and documents, incrementally updates a governed retrieval index, and serves the content to Project 4.

**Requirements**

- Airflow orchestration; Spark only where volume makes distributed processing useful.
- Bronze/silver/serving layers in a lakehouse or relational/object-storage equivalent.
- CDC or change manifests for inserts, updates, deletes, and ACL changes.
- Idempotent, restartable embedding and indexing.
- Versioned parser, chunker, embedding model, and index schema.
- Reconciliation job comparing source state with indexed state.
- Data quality checks, lineage, freshness metrics, and dead-letter handling.
- Role-aware retrieval and deletion propagation.
- Cloud deployment and documented cost model.

**Acceptance criteria**

- Reprocessing a batch does not create duplicates.
- Update, deletion, and permission revocation become effective and are measurable.
- Failed batches can be replayed without losing successful work.
- Every retrieved chunk traces to a source revision and processing version.
- Pipeline and API have operational dashboards and runbooks.


### Capstone: Governed Data Engineering Copilot

Combine the platform, RAG application, and bounded tools into one system for a data engineering team.

**User journeys**

1. Ask what a table means and see catalog and documentation citations.
2. Ask why a pipeline failed and get evidence-linked diagnosis.
3. Ask when a dataset was last updated and inspect lineage/freshness.
4. Request a read-only, bounded data query with SQL and source display.
5. Draft a quality check or remediation plan and submit it for human approval.
6. Ask a question that lacks evidence and receive a clear abstention.

**Capstone package**

- Architecture diagram and data-flow description.
- Threat model and access-control model.
- Reproducible local environment and deployment guide.
- Synthetic/public demo dataset and ingestion pipeline.
- Evaluation dataset, metrics, and known limitations.
- Dashboards, alerts, runbooks, and rollback instructions.
- Cost estimate and architecture decision records.
- Short demo showing normal, failure, permission-denied, and no-evidence paths.
