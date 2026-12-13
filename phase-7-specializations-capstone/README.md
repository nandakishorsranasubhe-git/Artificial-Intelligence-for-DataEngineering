# Phase 7: Specializations and Capstone

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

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
