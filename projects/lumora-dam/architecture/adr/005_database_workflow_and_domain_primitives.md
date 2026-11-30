---
project: lumora-dam
type: adr
status: accepted
created: 2026-11-28
updated: 2026-11-28
tags:
  - proj/lumora-dam
  - type/adr
  - status/accepted
aliases:
  - ADR-005
sources: []
---

# ADR-005: Database Workflow & Foundational Domain Primitives

## Context

Before implementing core DAM entities (`assets`, `folders`, `tags`, `collections`), `lumora-dam` needs a clear database migration workflow, timestamp/trigger policy, and reusable pure domain types so every module shares consistent IDs, timestamps, pagination, and error semantics without leaking HTTP or storage details into domain code.

## Decision

1. **PostgreSQL Migrations (`migrations/`, `src/db.rs`, `justfile`)**:
   - Store append-only SQL migrations in `migrations/`, starting with `20261128000001_init_foundation.sql` enabling `citext` (case-insensitive tags/slugs) and `pg_trgm` (trigram GIN indexes for DAM search).
   - Embed migrations via `sqlx::migrate!("./migrations")` in `PostgresDatabase::migrate()`.
   - Keep `DATABASE_AUTO_MIGRATE=false` by default for production safety; run migrations explicitly via `just db-migrate` (`sqlx migrate run`) or opt-in on startup in dev/ephemeral environments.
   - **No DB Triggers for `updated_at`**: Manage `updated_at` explicitly in application/repository code using `Timestamp::now_utc()` (or explicit SQL `updated_at = NOW()`), verified by `#[sqlx::test]` repository tests. This avoids per-row PL/pgSQL trigger overhead on bulk updates and prevents silent `updated_at` corruption during data backfills.
   - Use runtime-typed `sqlx::query_as` paired with real Postgres `#[sqlx::test]` integration tests initially, keeping compile-time `sqlx::query!` + offline `.sqlx/` optional once core tables stabilize.
2. **Pure Domain Primitives (`src/domain/`)**:
   - **Typed UUIDv7 IDs (`src/domain/id.rs`)**: `define_entity_id!` macro generates strongly typed UUIDv7 newtypes (`sqlx::Type`, `serde`, `utoipa::ToSchema`) for B-tree index locality in PostgreSQL and compile-time prevention of ID mix-ups.
   - **UTC Timestamps (`src/domain/time.rs`)**: `Timestamp` newtype wrapping `time::OffsetDateTime` (reusing `time` already in `Cargo.lock`), always normalized to UTC, serialized strictly as RFC 3339, and mapped to `TIMESTAMPTZ`.
   - **Cursor Pagination (`src/domain/pagination.rs`)**: Bounded `PageLimit` (`1..=100`, default `25`), opaque URL-safe base64 `Cursor`, and generic `Page<T>` / `PageInfo` (`camelCase`).
   - **Domain Errors (`src/domain/error.rs`)**: Pure `DomainError` + `FieldError` mapped into RFC 9457 `ApiError` at the HTTP boundary (`src/error.rs`).

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| PostgreSQL `BEFORE UPDATE` trigger for `updated_at` | Automatic even for ad-hoc SQL updates | Per-row PL/pgSQL overhead during bulk updates/backfills; hidden side effects outside app code and traces | Explicit app/query updates are transparent, deterministic in tests, and backfill-safe |
| `chrono` instead of `time` | Slightly shorter direct formatting | Duplicates date/time dependency already present (`time` is already in `Cargo.lock`) | Wrapping `time::OffsetDateTime` in `Timestamp` provides ergonomic UTC RFC 3339 API with zero extra crate weight |
| Random UUIDv4 primary keys | Standard UUID | Random B-tree index page splits and fragmentation in PostgreSQL | UUIDv7 preserves standard UUID format while adding time ordering for Postgres index locality |

## Consequences

- **Positive**: Every future DAM entity shares consistent UUIDv7 IDs, UTC RFC 3339 timestamps, cursor pagination, and pure error mapping; bulk backfills never suffer trigger side effects.
- **Trade-offs / Risks**: Repository `UPDATE` queries must explicitly set `updated_at`, enforced via repository integration tests.

## Related

- [[../../_index|Project Index]]
- [[001_backend_stack|ADR-001: Backend Stack Selection]]
- [[004_testing_strategy|ADR-004: Testing Strategy & Harness]]
