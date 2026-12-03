---
project: lumora-dam
type: moc
status: active
created: 2026-11-28
updated: 2026-12-03
tags:
  - proj/lumora-dam
  - type/moc
  - status/active
---

# Lumora DAM — Index

> [!info] Agent Entry Point
> Read [[_project|Project Manifest]] and this index first before searching or opening individual notes. Keep one-line descriptions crisp and up to date.

- **Manifest**: [[_project|Project Manifest]]
- **Chronological Log**: [[_log|Activity Log]]

## Architecture & ADRs (`architecture/`)

### System Design & Codebase Maps
- [[architecture/001_codebase_map|001 Codebase Map — Multi-Crate Hexagonal Workspace]] — 7-crate dependency graph, `atom/` + bounded-context file tree, migrations inventory, HTTP routes, and test verification matrix.

### Architecture Decision Records (`architecture/adr/`)
- [[architecture/adr/001_backend_stack|ADR-001: Backend Stack Selection]] — Accepted; chose Axum/Tokio/Tower-HTTP, PostgreSQL + SQLx, and S3-compatible storage via `aws-sdk-s3`.
- [[architecture/adr/002_observability_and_http_hardening|ADR-002: Observability, Structured Logging & HTTP Hardening]] — Accepted; env-configurable `tracing` formats (`compact`/`pretty`/`json`), UUIDv7 `x-request-id`, header redaction, `CatchPanicLayer`, CORS, and low-cardinality Prometheus `/metrics`.
- [[architecture/adr/003_api_design_naming_and_openapi|ADR-003: API Design, Naming Conventions & Scalar OpenAPI Documentation]] — Accepted; `utoipa` + `utoipa-axum` + Scalar `/docs`, RFC 9457 Problem Details errors, REST naming rules enforced automatically in CI.
- [[architecture/adr/004_testing_strategy|ADR-004: Testing Strategy & Integration Harness]] — Accepted; 3-tier pyramid (unit, in-memory HTTP + OpenAPI contract linter, `#[sqlx::test]` + MinIO live integration tests).
- [[architecture/adr/005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Foundational Domain Primitives]] — Accepted; baseline Postgres extensions (`citext`, `pg_trgm`), no DB triggers (`updated_at` managed in app code), UUIDv7 IDs, UTC RFC 3339 `Timestamp`, and cursor pagination.
- [[architecture/adr/006_cicd_and_supply_chain|ADR-006: CI/CD Pipeline, Supply-Chain Auditing & Container Packaging]] — Accepted; GitHub Actions CI (`nextest`, Postgres/MinIO services, `cargo-deny`, `cargo-chef` Docker build) and Dependabot.
- [[architecture/adr/007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD & Ports-and-Adapters Architecture]] — Accepted; vertical domain modules (`http`/`infra` → `application` → `domain`), rich value objects/aggregates, explicit repository ports, and separate HTTP DTOs.
- [[architecture/adr/008_database_foundation_layer|ADR-008: Foundation Database Layer, Entity Schema Contract & Bulk Persistence]] — Accepted; `(id, created_at, updated_at)` primary entity contract + opt-in `deleted_at`/`version`, `src/db/` hardened pool/tx/batch/error/pagination modules, `Clock`/`RepositoryError`, and `tests/db_contract.rs` `pg_catalog` enforcement.
- [[architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009: Transactional Outbox & Workflow-Agnostic Entity Change Events]] — Accepted; `outbox_events` migration, `NewEntityChangeEvent`/`OutboxEventHandler` domain primitives, chunked `UNNEST` enqueue, lease-based `FOR UPDATE SKIP LOCKED` `OutboxWorker`, and Option 1 explicit `sqlx::query_as` repositories.
- [[architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010: Multi-Crate Hexagonal Cargo Workspace]] — Accepted; evolved ADR-007 into a 7-crate workspace (`crates/{domain,application,runtime,postgres,storage,http-api}` + `bins/api`) with optional `domain` `sqlx`/`openapi` features, compile-time layer boundaries, and clean multi-binary support for upcoming `bins/worker`.

## Debugging & Runbooks (`debugging/`)

### Postmortems & Gotchas
- *(No debugging postmortems yet.)*

### Runbooks (`debugging/runbooks/`)
- *(No runbooks yet.)*

## Specs & Sessions (`specs/`)

### Feature Specs & Proposals
- [[specs/001_entity_change_events_and_outbox|001 Entity Change Events & Transactional Outbox]] — Accepted & implemented in [[architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009]]; workflow-agnostic change events (`before`/`after`/`changed_fields`), `outbox_events` schema, single/bulk write patterns, and Option 1 explicit repositories.
- [[specs/002_asset_entity_vertical_slice|002 Asset Entity Vertical Slice (Implemented)]] — Implemented in PR #5 (and migrated under [[architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010]]): minimal `assets` schema with `SoftDelete` (no `version`), nullable `outbox_events.entity_version` (Option 2a), `FOR UPDATE` + transactional outbox emission, RFC 9457 extractors, cursor pagination/search (`pg_trgm`), and 7 REST endpoints including partial-success `bulk-delete`.

### Session Summaries (`specs/sessions/`)
- [[specs/sessions/001_init_rust_project|001 Init Rust Project]] — Bootstrapped Rust Edition 2024 (`1.100.1`) scaffold, strict Clippy/rustfmt/justfile guardrails, and `AGENTS.md`.
- [[specs/sessions/002_db_foundation_and_transactional_outbox|002 DB Foundation & Transactional Outbox Handoff]] — Merged PR #3 (ADR-008) & PR #4 (ADR-009); next up is syncing `main` and implementing `Spec 002` (`assets` vertical slice).
- [[specs/sessions/003_assets_slice_and_workspace_migration|003 Assets Vertical Slice, Workspace Migration & P2 Hardening Handoff]] — Merged PR #5 to `main` (`324ae65`): `Spec 002`, `ADR-010` 7-crate workspace, `atom/` layout, `runtime` config, P2 hardening (schema-aware readiness, `U+0000` validation, `413`/`415` preservation, OpenAPI `application/problem+json` contract), and parameterized-query guardrail.

## LLM Wiki (`wiki/` & `raw/`)

### Compiled Wiki Pages (`wiki/`)
- [[wiki/001_healthcare_ocr_model_evaluation|001 Healthcare Report OCR Model Evaluation]] — Local benchmark of 5 OCR models (`GLM-OCR`, `RapidOCR PP-OCRv6/v5`, `Tesseract 5`, `IBM Granite-Docling`, `Gemma 3 4B`) on a watermarked bilingual Vietnamese/English lab report, plus `bins/worker` sidecar/outbox architecture implications.

### Raw Sources (`raw/` — immutable)
- *(No raw sources ingested yet.)*

## Related Shared Patterns

- [[../../shared/_index|Shared Knowledge Index]]
