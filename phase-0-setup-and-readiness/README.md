# Phase 0: Setup and Readiness

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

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
