---
project: lumora-dam
type: adr
status: accepted
created: 2026-11-29
updated: 2026-11-29
tags:
  - proj/lumora-dam
  - type/adr
  - status/accepted
aliases:
  - ADR-008
sources: []
---

# ADR-008: Foundation Database Layer, Entity Schema Contract & Bulk Persistence

## Context

Following [[005_database_workflow_and_domain_primitives|ADR-005]] and [[007_pragmatic_ddd_architecture|ADR-007]], `lumora-dam` needed a concrete database foundation before authoring feature tables (`assets`, `folders`, `tags`, `collections`, `asset_versions`). Every entity table must share consistent identity and audit timestamp columns, repositories need safe transaction and bulk-operation primitives without coupling domain code to `sqlx`, and PostgreSQL schema hygiene should be enforced automatically in CI just like OpenAPI naming (`tests/openapi_contract.rs`).

## Decision

1. **Standard Table & Lifecycle Column Contract (Enforced by `tests/db_contract.rs`)**:
   - **Naming**: Use lowercase `snake_case` plural table names and `created_at` / `updated_at` consistently across PostgreSQL, Rust, and camelCase JSON APIs (`createdAt` / `updatedAt`).
   - **Table kinds**:
     - **Primary entity tables** (default for all `public` tables): MUST define `id UUID PRIMARY KEY` (app-generated UUIDv7), `created_at TIMESTAMPTZ NOT NULL`, and `updated_at TIMESTAMPTZ NOT NULL`.
     - **Pure many-to-many join tables**: Use composite `PRIMARY KEY (a_id, b_id)` + `created_at TIMESTAMPTZ NOT NULL` (+ reverse index). Registered explicitly in `NON_ENTITY_TABLES`.
     - **Append-only / immutable tables**: Define `id UUID PRIMARY KEY` + `created_at TIMESTAMPTZ NOT NULL`, omitting `updated_at`. Registered explicitly in `NON_ENTITY_TABLES`.
   - **Opt-in lifecycle mixins**: Mutable aggregates may opt into soft delete (`deleted_at TIMESTAMPTZ NULL`, paired with `WHERE deleted_at IS NULL` partial indexes) and optimistic concurrency (`version BIGINT NOT NULL DEFAULT 1`).
   - **Tenancy & actor audit**: Remain single-tenant for now and defer `workspace_id` and `created_by` / `updated_by` until authentication and tenancy are designed.
   - **Constraints & indexing**: Keep full PostgreSQL relational integrity (`PK`, `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`), always add a leading index on every foreign key column, avoid `ON DELETE CASCADE` on S3-backed entities, keep ADR-005's no-DB-trigger policy, and only index `created_at` / `updated_at` on tables that query or paginate by them.
2. **Pure Domain Primitives (`src/domain/`)**:
   - `src/domain/entity.rs`: Composition value objects (`AuditTimestamps` with monotonic `.touch(now)`, `EntityVersion`, `SoftDelete`), lightweight `Entity` trait, and `BulkResult<Id>` / `BulkFailure<Id>` for opt-in partial-success bulk operations.
   - `src/domain/time.rs`: `Clock` trait (`SystemClock` + test `FixedClock`) for deterministic application services while passing `now: Timestamp` explicitly into pure domain methods.
   - `src/domain/error.rs`: Dedicated `RepositoryError` (`NotFound`, `UniqueViolation`, `ForeignKeyViolation`, `CheckViolation`, `OptimisticLockConflict`, `Transient`, `Unexpected`) mapped cleanly into `DomainError` and RFC 9457 `ApiError`.
3. **PostgreSQL Adapter Foundation (`src/db/`)**:
   - `src/db/pool.rs`: Hardened `PostgresDatabase::connect` applying startup session options (`TimeZone=UTC`, configurable `statement_timeout` & `lock_timeout`), pool lifecycle bounds (`min_connections`, `max_connections`, `acquire_timeout`, `idle_timeout`, `max_lifetime`), and slow-query `tracing` logs.
   - `src/db/rows.rs`: Composable `#[sqlx(flatten)]` row mixins (`AuditRow`, `SoftDeleteRow`, `VersionRow`).
   - `src/db/error.rs`: Central PostgreSQL SQLSTATE mapper (`23505`, `23503`, `23514`, `40001`, `40P01`) and `ensure_optimistic_lock_updated`.
   - `src/db/tx.rs`: Closure-based `in_transaction` and `in_transaction_with_retry` using Rust Edition 2024 `AsyncFnOnce` / `AsyncFnMut` over `&mut PgConnection` (`PgExecutor`) so single and bulk queries compose cleanly inside transactions; single-aggregate multi-table transactions stay inside repository methods (deferring a generic cross-repo `UnitOfWork` trait until needed).
   - `src/db/batch.rs`: Bounded `BatchSize` (`1..=5_000`, default `500`), zero-clone `try_for_each_chunk` / `try_fold_chunks`, and `dedup_preserving_order` designed for parameterized set-based `ANY($1)` and `UNNEST(...)` SQL queries.
   - `src/db/pagination.rs`: SQL-injection-safe `SortDirection::as_sql()`, `TimestampIdCursor` (`(Timestamp, Uuid)`), `fetch_limit` (`limit + 1`), and `build_page` (`Vec<T>` → `Page<T>` without `COUNT(*)`).
4. **Automated Schema Contract Verification (`tests/db_contract.rs`)**:
   - Pure unit tests validate contract rules in fast `just ci` runs, while live `#[sqlx::test]` integration tests inspect `pg_catalog` after migrations to enforce naming, table-kind column rules, indexed foreign keys, and absence of `updated_at` triggers.

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| Drop PostgreSQL `FOREIGN KEY` constraints | Avoids FK lookup/locks under extreme sharded write scale | Concurrent race conditions easily leave orphaned rows across DAM folders/tags/assets | Single-primary PostgreSQL handles read-heavy DAM write rates easily when child FK columns are indexed |
| Force `(id, created_at, updated_at)` on every table including join & append-only tables | Zero exceptions to track | Redundant surrogate PK index on join tables alongside `UNIQUE`; misleading static `updated_at` on append-only logs | Explicit table-kind rules enforced by `tests/db_contract.rs` keep schemas clean and idiomatic |
| Upfront generic `UnitOfWork` trait in `src/domain/` | Enables abstract cross-repo transactions immediately | Heavy Rust lifetime/factory boilerplate before any cross-context write exists | `in_transaction` + `PgExecutor` composition handles aggregate & bulk transactions cleanly; can add UoW later if genuinely needed |
| `create_date` / `edit_date` column names | Shorter words | Diverges from ADR-005, `AGENTS.md`, and idiomatic PostgreSQL/API conventions | Standardizing on `created_at` / `updated_at` keeps schema, Rust, and API uniform |

## Consequences

- **Positive**: Every future DAM table and repository inherits hardened UTC/timeout connections, consistent `(id, created_at, updated_at)` + opt-in soft-delete/optimistic-lock building blocks, fast set-based bulk operations, deterministic clock testing, and CI-enforced schema contracts.
- **Trade-offs / Risks**: New pure join tables and append-only tables must be explicitly registered in `NON_ENTITY_TABLES` in `tests/db_contract.rs`, and dynamic query sorting must always route through static enum-matched SQL fragments rather than string interpolation.

## Related

- [[../../_index|Project Index]]
- [[005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Foundational Domain Primitives]]
- [[007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD & Ports-and-Adapters Architecture]]
