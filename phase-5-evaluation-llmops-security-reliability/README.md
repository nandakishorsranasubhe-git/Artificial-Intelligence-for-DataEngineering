# Phase 5: Evaluation, LLMOps, Security, and Reliability

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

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
