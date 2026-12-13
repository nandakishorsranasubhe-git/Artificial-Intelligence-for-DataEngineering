# Phase 4: Agents and Tool-Using Workflows

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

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
