---
project: lumora-dam
type: session
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - proj/lumora-dam
  - type/session
  - status/active
aliases:
  - Session 002 Handoff
sources: []
---

# Session 002: Database Foundation Layer & Transactional Outbox Handoff

## Summary of Completed Work (Merged to `main`)

Both foundational persistence PRs were designed, implemented, verified (`just ci` + `just test-integration` + GitHub Actions), and merged into `main`:

1. **PR #3 — Foundation Database Layer ([[../../architecture/adr/008_database_foundation_layer|ADR-008]])**:
   - **Pure domain primitives (`src/domain/`)**: `AuditTimestamps` (monotonic `.touch(now)` + validated deserialization), `EntityVersion` (`>= 1` + validated deserialization), `SoftDelete`, `Entity` trait, `BulkResult`/`BulkFailure`, `Clock` (`SystemClock` + `FixedClock`), and `RepositoryError` mapped safely into `DomainError` / RFC 9457 `ApiError`.
   - **Hardened PostgreSQL module (`src/db/`)**: `pool.rs` (`TimeZone=UTC`, configurable `statement_timeout` & `lock_timeout`, pool bounds, slow-query logs), `rows.rs` (`AuditRow`, `SoftDeleteRow`, validated `VersionRow` via `#[sqlx(flatten)]`), `error.rs` (central SQLSTATE `23505`/`23503`/`23514`/`40001`/`40P01` mapper & `ensure_optimistic_lock_updated`), `tx.rs` (`AsyncFnOnce`/`AsyncFnMut` `in_transaction` & `in_transaction_with_retry`), `batch.rs` (bounded `BatchSize`, `try_for_each_chunk`, `try_fold_chunks`, `dedup_preserving_order`), and `pagination.rs` (`SortDirection::as_sql()`, `TimestampIdCursor`, `fetch_limit`, `build_page`).
   - **Automated schema contract enforcement (`tests/db_contract.rs`)**: `pg_catalog` contract test enforcing lowercase `snake_case` naming, table-kind column rules (`id`, `created_at`, `updated_at` on primary entities; composite PK + `created_at` on join tables; `(id, created_at)` on append-only tables), indexed foreign keys, and absence of `updated_at` triggers.

2. **PR #4 — Transactional Outbox & Entity Change Events ([[../../architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009]], [[../001_entity_change_events_and_outbox|Spec 001]])**:
   - **Migration**: `migrations/20261202000001_create_outbox_events.sql` (`outbox_events` primary entity table validated by `tests/db_contract.rs`, with partial indexes for pending polling, stale-lease recovery, retention purge, and entity history). Enabled `sqlx` `json` feature with zero new crates in `Cargo.lock`.
   - **Pure domain events (`src/domain/events.rs`)**: `OutboxEventId` (UUIDv7 idempotency key), `EntityAction`, `OutboxStatus`, `EventContext`, validated `NewEntityChangeEvent` (`before_snapshot`/`after_snapshot`/`changed_fields`), `OutboxEvent`, `EventHandlingError` (`Transient`/`Permanent`), `OutboxEventHandler`, and `NoopOutboxEventHandler`.
   - **Outbox persistence & worker (`src/db/outbox.rs`)**: `enqueue`, chunked `UNNEST` `enqueue_batch`, lease-based `claim_pending_batch` (`FOR UPDATE SKIP LOCKED` + `locked_until`), `mark_published`, `mark_failed` (exponential backoff capped at 1h; `dead_letter` on `Permanent` or exhausted `max_attempts`), bounded `purge_published_before`, and `OutboxWorker` (`process_once` + graceful-shutdown `run`).
   - **Entity loading decision**: Adopted **Option 1** — explicit `sqlx::query_as` per vertical repository paired with `src/db/outbox.rs` inside `in_transaction`.
   - **Tests**: `tests/outbox.rs` (43 fast `just ci` tests + 10 live `just test-integration` tests passing).

## Next Session Starting Point

1. **Sync local repo to merged `main`**:
   - Run `git checkout main && git pull origin main` (local checkout was left on `feat/transactional-outbox` before PRs #3 & #4 were merged on GitHub; local branches `feat/database-foundation` and `feat/transactional-outbox` can be cleaned up).
   - Branch off updated `main` (e.g., `git checkout -b feat/assets-vertical-slice`).
2. **Implement the first DAM entity vertical slice (`assets`)**:
   - Follow accepted spec [[../002_asset_entity_vertical_slice|002 Asset Entity Vertical Slice]].
   - **One quick alignment check before coding `Spec 002`**: `Spec 002` was authored on `2026-12-01` before PR #4 (`ADR-009`) merged, so it originally listed outbox events and `version` (`EntityVersion`) under Non-Goals. Confirm with the user whether to:
     - Implement `Spec 002` strictly as written first, **or**
     - Wire `assets` writes (`create`/`update`/`delete`/`restore`/`bulk-delete`) straight into `src/db/outbox.rs` (and add `version BIGINT NOT NULL DEFAULT 1` if desired) right away.
3. **Future Milestone (After `assets`)**:
   - Design the **Workflow Engine** consumer implementing `OutboxEventHandler` (rule definitions matching `entity_type`, `action`, `changed_fields`, `before_snapshot`, `after_snapshot` → actions such as email/webhooks).

## Related

- [[../../_index|Project Index]]
- [[../../_project|Project Manifest]]
- [[../../architecture/adr/008_database_foundation_layer|ADR-008: Foundation Database Layer]]
- [[../../architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009: Transactional Outbox & Entity Change Events]]
- [[../001_entity_change_events_and_outbox|Spec 001: Entity Change Events & Transactional Outbox]]
- [[../002_asset_entity_vertical_slice|Spec 002: Asset Entity Vertical Slice]]
