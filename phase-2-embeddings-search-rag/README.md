# Phase 2: Embeddings, Search, and RAG

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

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
