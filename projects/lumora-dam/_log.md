---
project: lumora-dam
type: log
status: active
created: 2026-11-28
updated: 2026-12-03
tags:
  - proj/lumora-dam
  - type/log
  - status/active
---

# Lumora DAM — Activity Log

Append-only chronological record of ingests, architectural decisions, debugging breakthroughs, session summaries, and vault lints. Add newest entries at the top under `## Entries`.

## Entries

### 2026-12-03 — Healthcare OCR Model Evaluation & Local Benchmark (`wiki/001`)
- **Action**: Benchmarked 5 lightweight OCR models locally against a real watermarked bilingual Vietnamese/English biochemistry lab report (21 test rows; patient PII redacted in vault note). `GLM-OCR` (0.9B) scored 21/21 lab values + exact 5-col HTML table structure (~60s eval); `RapidOCR` (`PP-OCRv6` ONNX) scored 21/21 values in 3.4s CPU with confidence scores but weak Vietnamese diacritics; `Tesseract 5` dropped decimals on 10/21 values; `IBM Granite-Docling` returned 0/21 rows on the watermarked page; `Gemma 3 4B` hallucinated fake tests (2/21). Documented sidecar/hexagonal worker integration implications and queued `PaddleOCR-VL` / `VietOCR` follow-up tests.
- **Notes**: [[wiki/001_healthcare_ocr_model_evaluation|001 Healthcare Report OCR Model Evaluation]], [[architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009]], [[architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010]].

### 2026-12-03 — PR #5 Merged to `main` (`324ae65`) & Session 003 Handoff
- **Action**: Resolved 4 P2 review findings (schema-aware `/ready` migration check in `PostgresDatabase::check_health`, `U+0000` validation in `AssetTitle`/`AssetDescription`/`SearchQuery`, preserved `413`/`415` rejection statuses in HTTP extractors, and explicit `application/problem+json` in OpenAPI handlers + contract test), enforced strict parameterized-query guardrail in `AGENTS.md`, verified `just ci` (57 passed) + `just test-integration` (15 passed), merged PR #5 into `main`, and synced local `main` to `324ae65`.
- **Notes**: [[specs/sessions/003_assets_slice_and_workspace_migration|Session 003 Handoff]], [[architecture/001_codebase_map|001 Codebase Map]], [[architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010]], [[specs/002_asset_entity_vertical_slice|Spec 002]].

### 2026-12-03 — `atom/` Layout Refactor, Runtime Config, `AGENTS.md` & KB Documentation Sync
- **Action**: Standardized shared primitive folders to `atom/` across `domain`, `postgres`, and `http-api`; split `postgres` (`atom/`, `outbox/`, `assets/`), `http-api` (`atom/`, `assets/`), and `application` (`assets/`); refactored `crates/runtime/src/config.rs` (`env_vars`, `defaults`, per-section `from_env()`); fixed `deny.toml` (`allow-wildcard-paths = true`); updated repo `AGENTS.md`, `Spec 002`, `ADR-010`, `_project.md`, and `_index.md`; added `001_codebase_map.md` and `Session 003`.
- **Notes**: [[architecture/001_codebase_map|001 Codebase Map]], [[architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010]], [[specs/002_asset_entity_vertical_slice|Spec 002]], [[specs/sessions/003_assets_slice_and_workspace_migration|Session 003]].

### 2026-12-02 — ADR-010 (Multi-Crate Hexagonal Cargo Workspace) & Spec 002 Implemented
- **Action**: Implemented `Spec 002` (`assets` vertical slice + nullable `outbox_events.entity_version`, PR #5), split `assets` domain into submodules, and migrated the repository to a 7-crate Hexagonal Cargo Workspace (`crates/{domain,application,runtime,postgres,storage,http-api}` + `bins/api`) verified with `just ci` (55 passed) and `just test-integration` (13 passed).
- **Notes**: [[architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010: Multi-Crate Hexagonal Cargo Workspace]], [[specs/002_asset_entity_vertical_slice|Spec 002]].

### 2026-12-02 — Spec 002 Updated (Option 2a: Transactional Outbox Without `version`)
- **Action**: Aligned `Spec 002` with merged `ADR-009` DB/outbox abstractions: kept `version` off `assets`, chose Option 2a (additive migration making `outbox_events.entity_version` nullable `Option<EntityVersion>`), added `SELECT ... FOR UPDATE` inside `in_transaction` with atomic `outbox::enqueue`/`enqueue_batch`, `EventContext` (`x-request-id`), no-op `PATCH` skipping, `LIKE`/`ILIKE` wildcard escaping, and shared RFC 9457 extractors (`ApiJson`/`ApiPath`/`ApiQuery`).
- **Notes**: [[specs/002_asset_entity_vertical_slice|Spec 002]], [[architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009]].

### 2026-12-02 — Session 002 Handoff (PRs #3 & #4 Merged)
- **Action**: Recorded session handoff summary after merging PR #3 (ADR-008 Database Foundation Layer) and PR #4 (ADR-009 Transactional Outbox & Entity Change Events) into `main`, queuing `Spec 002` (`assets` vertical slice) as the next session's starting point.
- **Notes**: [[specs/sessions/002_db_foundation_and_transactional_outbox|002 DB Foundation & Transactional Outbox Handoff]], [[specs/002_asset_entity_vertical_slice|Spec 002]].

### 2026-12-02 — ADR-009 (Transactional Outbox & Entity Change Events)
- **Action**: Implemented standalone Transactional Outbox foundation on `feat/transactional-outbox` (`outbox_events` migration, `src/domain/events.rs`, `src/db/outbox.rs` with chunked `UNNEST`, lease-based `FOR UPDATE SKIP LOCKED` claiming, exponential backoff retry/dead-letter, retention purge, `OutboxWorker`, and `tests/outbox.rs`); adopted Option 1 explicit `sqlx::query_as` repositories and marked Spec 001 accepted.
- **Notes**: [[architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009: Transactional Outbox & Workflow-Agnostic Entity Change Events]], [[specs/001_entity_change_events_and_outbox|Spec 001]].

### 2026-12-01 — Spec 002 (Asset Entity First Vertical Slice)
- **Action**: Completed design interview and captured the accepted implementation spec for the first `Asset` vertical slice (`src/modules/assets/`), minimal `assets` table with `SoftDelete`, `draft`/`active`/`archived` state machine, explicit SQL repository with targeted projection queries, `pg_trgm`/keyset list filtering, and REST API including partial-success `bulk-delete`.
- **Notes**: [[specs/002_asset_entity_vertical_slice|002 Asset Entity Vertical Slice (Accepted)]].

### 2026-11-30 — Draft Spec 001 (Entity Change Events & Transactional Outbox Handoff)
- **Action**: Saved draft handoff spec covering workflow-agnostic entity change events (`before`/`after`/`changed_fields`), `outbox_events` schema, single & bulk transactional write flows, entity-loading options, and open questions for resuming next session.
- **Notes**: [[specs/001_entity_change_events_and_outbox|001 Entity Change Events & Transactional Outbox (Draft)]].

### 2026-11-29 — ADR-008 (Foundation Database Layer)
- **Action**: Designed and implemented the PostgreSQL foundation database layer (`src/domain/entity.rs`, `Clock`, `RepositoryError`, modular `src/db/` with hardened pool, `#[sqlx(flatten)]` row mixins, SQLSTATE mapping, transactions/retry, chunked bulk operations, keyset pagination, and automated `tests/db_contract.rs` schema contract enforcement).
- **Notes**: [[architecture/adr/008_database_foundation_layer|ADR-008: Foundation Database Layer, Entity Schema Contract & Bulk Persistence]].

### 2026-11-29 — ADR-007 (Pragmatic Rust DDD)
- **Action**: Recorded accepted architectural style decision adopting Pragmatic Rust DDD with Ports & Adapters (vertical domain modules, strict inward dependency direction, and separate HTTP DTOs).
- **Notes**: [[architecture/adr/007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD & Ports-and-Adapters Architecture]].

### 2026-11-28 — ADRs 002–006 (Foundational Setup)
- **Action**: Recorded accepted architectural decisions for observability & HTTP hardening, Scalar OpenAPI & enforced REST naming conventions, 3-tier testing strategy, SQLx migrations (no DB triggers) & pure domain primitives, and GitHub Actions CI/CD + `cargo-deny` + Docker packaging.
- **Notes**: [[architecture/adr/002_observability_and_http_hardening|ADR-002]], [[architecture/adr/003_api_design_naming_and_openapi|ADR-003]], [[architecture/adr/004_testing_strategy|ADR-004]], [[architecture/adr/005_database_workflow_and_domain_primitives|ADR-005]], [[architecture/adr/006_cicd_and_supply_chain|ADR-006]].

### 2026-11-28 — ADR-001
- **Action**: Recorded accepted backend stack decision (`axum`, `tokio`, `tower-http`, PostgreSQL + `sqlx`, S3-compatible via `aws-sdk-s3`).
- **Notes**: [[architecture/adr/001_backend_stack|ADR-001: Backend Stack Selection]].

### 2026-11-28 — Session Summary
- **Action**: Captured initial Rust backend bootstrap and agent-friendly configuration.
- **Notes**: [[specs/sessions/001_init_rust_project|001 Init Rust Project]].

### 2026-11-28 — Init
- **Action**: Initialized isolated knowledge base namespace for `lumora-dam`.
- **Notes**: [[_project|Project Manifest]], [[_index|Project Index]].
