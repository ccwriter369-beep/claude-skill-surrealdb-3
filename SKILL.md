---
name: surrealdb-3
description: |
  Expert guidance for implementing SurrealDB 3.0 features, optimizing multi-model queries, and migrating from legacy futures to computed fields. Use this when designing high-performance 'datagentic' applications or upgrading database schemas. Use when user says: "migrate to SurrealDB 3.0", "replace futures with computed fields", "optimize SurrealDB performance", "setup bidirectional links".
source: "/tmp/surrealdb3-transcript.txt"
extracted: "2026-02-22"
---

# Surrealdb 3.0 Architecture, Features, And Migration Patterns

## Core Rules

- Separate values from expressions to ensure the engine evaluates data only when necessary.
- Replace legacy futures with top-level computed fields defined in the schema for consistent query-time evaluation.
- Utilize compound indexes for prefix equality and range queries to avoid full table scans.
- Use record references with the 'REFERENCE' keyword to enable bidirectional links and reverse traversal.
- Rely on synced writes as the default durable behavior for ACID compliance.
- Implement Surrealism plugins for sandboxed Rust/WebAssembly logic running transactionally inside the database.
- Maintain a proper document wrapper by storing user content and metadata separately.

## When to Apply

- When migrating a SurrealDB instance from version 2.x to 3.0.
- When query latency on million-row tables needs to drop from seconds to milliseconds.
- When building AI agentic systems that require unified semantic context and transactional memory.
- When logic requires multi-step transactions across multiple client requests.
- When storing and managing files natively within the database lifecycle.

## Anti-Patterns

- Don't use futures; they are deprecated in 3.0 in favor of the 'computed' keyword.
- Avoid scanning full tables when compound indexes can provide tight index lookups.
- Don't push AI inference to external services when it can be processed locally via Surrealism plugins.
- Avoid variable-length names in catalog references if you need the ability to rename resources via stable IDs.
- Don't rely on OS-level flush behavior since synced writes are now standard for safety.

## Workflow

1. Audit the schema for legacy futures and refactor them into top-level computed fields.
2. Define compound indexes to support prefix equality and range queries in a single plan.
3. Establish bidirectional links by adding the 'REFERENCE' keyword to record link fields.
4. Configure buckets for native file support and use 'f' prefix strings for file pointers.
5. Develop and compile Rust plugins to WebAssembly for secure, high-performance in-database logic.
6. Update client-side application code to handle multi-request transactions for complex workflows.
7. Leverage the in-memory storage engine for workloads requiring sub-millisecond serializable transactions.

## Examples

- Defining a license validity check: `DEFINE FIELD valid ON license COMPUTED { issued + 2y > time::now() };`.
- Enabling bidirectional person-license links: `DEFINE FIELD owner ON license TYPE record<person> REFERENCE;`.
- Setting up a storage bucket: `DEFINE BUCKET uploads;` then using `put(f'file_id', bytes)`.
