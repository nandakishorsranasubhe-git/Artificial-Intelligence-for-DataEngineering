# Phase 3: AI Application Engineering

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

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
