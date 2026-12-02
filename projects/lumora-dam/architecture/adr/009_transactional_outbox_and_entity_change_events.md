---
project: lumora-dam
type: adr
status: accepted
created: 2026-12-02
updated: 2026-12-02
tags:
  - proj/lumora-dam
  - type/adr
  - status/accepted
aliases:
  - ADR-009
sources: []
---

# ADR-009: Transactional Outbox & Workflow-Agnostic Entity Change Events

## Context

Entity mutations (create, update, delete, restore) in `lumora-dam` need to trigger asynchronous downstream workflows (such as sending emails, webhooks, or media jobs) without slowing down write API latency, losing events on crash (dual-write problem), introducing PostgreSQL triggers (forbidden by [[005_database_workflow_and_domain_primitives|ADR-005]]), or coupling entity write paths to specific workflow definitions. We also decided on **Option 1** from [[../../specs/001_entity_change_events_and_outbox|Spec 001]]: explicit `sqlx::query_as` SQL per vertical entity repository paired with a shared transactional outbox foundation.

## Decision

1. **Workflow-Agnostic Change Event Envelope (`src/domain/events.rs`)**:
   - Write APIs only record *what changed* via `NewEntityChangeEvent` (`OutboxEventId` UUIDv7 as idempotency key, `schema_version`, `entity_type`, `entity_id`, `entity_version`, `action`, dedicated `before_snapshot`/`after_snapshot` JSONB DTOs, `changed_fields`, `occurred_at`, `request_id`, `actor_id`).
   - Write paths never know which workflows exist; downstream consumers implement the pure `OutboxEventHandler` port trait returning `EventHandlingError::Transient` (retry with backoff) or `EventHandlingError::Permanent` (immediate `dead_letter`).
2. **PostgreSQL `outbox_events` Table (`migrations/20261202000001_create_outbox_events.sql`)**:
   - Standard primary entity table (`id UUID PRIMARY KEY`, `created_at TIMESTAMPTZ NOT NULL`, `updated_at TIMESTAMPTZ NOT NULL`) validated automatically by `tests/db_contract.rs`.
   - Partial indexes for pending polling (`WHERE status = 'pending'`), stale-lease recovery (`WHERE status = 'processing'`), retention purge (`WHERE status = 'published'`), and entity history lookup (`(entity_type, entity_id, occurred_at DESC)`).
   - Enabled `sqlx`'s `json` feature (reusing existing `serde_json` with zero new crates in `Cargo.lock`).
3. **Atomic Enqueue, Bulk `UNNEST` & Lease-Based Worker (`src/db/outbox.rs`)**:
   - `enqueue` and chunked `enqueue_batch` (`UNNEST(...)` with JSONB-encoded `changed_fields` to support ragged arrays in 15 bind parameters per chunk) execute inside the caller's `in_transaction` (`&mut PgConnection`) alongside entity mutations.
   - `claim_pending_batch` uses a short `WITH claimed AS (... FOR UPDATE SKIP LOCKED) UPDATE ... SET status = 'processing', locked_until = now + lease_duration RETURNING *` transaction so `OutboxEventHandler::handle` runs **outside** any open database transaction (preventing connection pool starvation during slow network/SMTP calls) while automatically recovering from crashed workers once `locked_until` expires.
   - `mark_published`, `mark_failed` (exponential backoff capped at 1 hour; `dead_letter` on `Permanent` or exhausted `max_attempts`), and bounded `purge_published_before` manage the full event lifecycle.
   - `OutboxWorker::new(pool, clock, handler, config)` provides both deterministic single-tick `process_once()` and graceful-shutdown `run(watch::Receiver<bool>)`.
4. **Entity Loading Policy**:
   - Adopt **Option 1**: explicit `sqlx::query_as` repositories per vertical domain slice (using `#[sqlx(flatten)]` over `AuditRow`, `SoftDeleteRow`, `VersionRow`) paired with `src/db/outbox.rs` inside `in_transaction`, keeping SQL transparent and aligned with [[007_pragmatic_ddd_architecture|ADR-007]].

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| Hold `FOR UPDATE SKIP LOCKED` transaction open during handler execution | Fewer SQL queries | Holds DB connection & row locks open during slow HTTP/SMTP I/O; risks exhausting `PgPool` and hitting `statement_timeout` | Lease-based claiming (`locked_until`) releases DB connections before I/O and auto-recovers crashed workers |
| Lightweight static `TableRow` trait for generic `find_by_id` | Slightly less `SELECT` boilerplate per entity | Extra indirection and manual column-list sync | Explicit `sqlx::query_as` per repository is clearer and fits ADR-007 |
| Debezium / Postgres WAL CDC | Automatic capture without app code | Requires Kafka/Debezium infra; loses `request_id`, `actor_id`, `changed_fields`, and semantic action intent | App-level transactional outbox requires zero extra infra and carries full domain context |

## Consequences

- **Positive**: Every upcoming DAM vertical slice (`assets`, `folders`, `tags`, `collections`) can emit atomic single and bulk change events out of the box, and the future Workflow Engine plugs directly into `OutboxEventHandler` without touching any write repository.
- **Trade-offs / Risks**: Each write repository method must explicitly enqueue change events inside `in_transaction` (enforced via repository integration tests), and published rows should be periodically purged via `purge_published_before`.

## Related

- [[../../_index|Project Index]]
- [[../../specs/001_entity_change_events_and_outbox|Spec 001: Entity Change Events & Transactional Outbox]]
- [[005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Foundational Domain Primitives]]
- [[007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD & Ports-and-Adapters Architecture]]
- [[008_database_foundation_layer|ADR-008: Foundation Database Layer, Entity Schema Contract & Bulk Persistence]]
