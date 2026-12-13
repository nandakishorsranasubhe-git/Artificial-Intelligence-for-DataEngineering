# Phase 6: AI Data Engineering and Infrastructure

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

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
