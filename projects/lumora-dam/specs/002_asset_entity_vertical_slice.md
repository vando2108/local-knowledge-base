---
project: lumora-dam
type: spec
status: accepted
created: 2026-12-01
updated: 2026-12-03
tags:
  - proj/lumora-dam
  - type/spec
  - status/accepted
aliases:
  - Asset Entity Vertical Slice Spec
  - Asset v1 Spec
sources: []
---

# Spec: Asset Entity First Vertical Slice (`assets`)

## Problem & Goal

With the PostgreSQL foundation layer ([[../architecture/adr/008_database_foundation_layer|ADR-008]]), Transactional Outbox foundation ([[../architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009]]), and Pragmatic Rust DDD guidelines ([[../architecture/adr/007_pragmatic_ddd_architecture|ADR-007]]) in place, `lumora-dam` needs its first real business entity implemented end-to-end. Implementing the `Asset` vertical slice validates the full persistence, transactional outbox, domain, application, HTTP/OpenAPI, and testing workflow and establishes the canonical module template for subsequent entities (`folders`, `tags`, `collections`, `asset_versions`).

Success means:
- A complete, cleanly layered `src/modules/assets/` slice adhering to `http` / `postgres` → `application` → `domain`.
- Full exercise of the ADR-008 & ADR-009 DB foundations (`AuditRow`, `SoftDeleteRow`, `in_transaction`, `SELECT ... FOR UPDATE`, chunked bulk operations via `try_fold_chunks`, atomic `outbox::enqueue` / `outbox::enqueue_batch`, keyset pagination, SQLSTATE error mapping, `Clock`/`FixedClock`, and `tests/db_contract.rs`).
- Full compliance with API naming, RFC 9457 error formatting, and OpenAPI contracts (`tests/openapi_contract.rs`) and green `just ci` + `just test-integration`.

## Requirements

### In Scope
- Small additive SQLx migration making `outbox_events.entity_version` nullable (`Option<EntityVersion>` in `src/domain/events.rs`, `src/db/outbox.rs`, and `tests/outbox.rs`) so unversioned entities emit `NULL` cleanly instead of a dummy `1` (Option 2a).
- Append-only SQLx migration creating the `assets` table (without `version`) and supporting partial indexes.
- Pure `Asset` domain aggregate, strongly typed value objects, `AssetStatus` state machine, dedicated `AssetSnapshot` outbox DTO, `changed_fields` tracking, query/sort models, and `AssetRepository` port trait (including targeted lightweight reads such as `find_existing_ids`).
- `AssetService` application layer using `Arc<dyn AssetRepository>` and `Arc<dyn Clock>`, forwarding `EventContext` (`x-request-id`).
- `PostgresAssetRepository` using explicit `sqlx::query_as` SQL (Option 1 from ADR-009; no `SELECT *`, no generic CRUD abstraction), `SELECT ... FOR UPDATE` inside `in_transaction` for race-free `before`/`after` outbox snapshots without optimistic locking, and atomic `outbox::enqueue` / `outbox::enqueue_batch` (with `entity_version = None`).
- Shared RFC 9457 HTTP extractors (`ApiJson<T>`, `ApiPath<T>`, `ApiQuery<T>`) in `src/http/` so malformed JSON, invalid UUID path params, and invalid query strings consistently return `application/problem+json`.
- REST endpoints under `/api/v1/assets` with Scalar/OpenAPI docs and RFC 9457 Problem Details errors:
  - Create, Get by ID, Cursor-Paginated List (sort + filters + search with `LIKE`/`ILIKE` escaping), Partial Update (`PATCH` with no-op skip), Soft Delete, Restore, and Partial-Success Bulk Delete.
- 3-tier test suite (unit, in-memory HTTP + OpenAPI contract with in-memory `FakeAssetRepository` recording outbox events, live `#[sqlx::test]` Postgres verifying CRUD, outbox atomicity, no-op `PATCH` skipping, and `tests/db_contract.rs`).

### Non-Goals (Deferred to Future Slices)
- S3 presigned uploads and binary storage columns (`storage_key`, `checksum_sha256`).
- `custom_metadata` (`JSONB`) schema and dynamic metadata fields.
- Optimistic locking (`version` / `EntityVersion` / `If-Match`) on `assets` (can be added additively later and populated into `outbox_events.entity_version`).
- Spawning `OutboxWorker` in `src/lib.rs` and building Workflow Engine consumers (emitted events remain `pending` in `outbox_events` until the Workflow Engine slice).
- Relational links to `folders`, `tags`, `collections`, or `asset_versions`.

## Proposed Design

### 1. Canonical Vertical Module Layout

> [!note] Implemented Layout (Evolved under [[../architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010]])
> Initially implemented under single-crate `src/modules/assets/` and then migrated in the same PR (`#5`) into the 7-crate Hexagonal Cargo Workspace with `atom/` for shared primitives and bounded-context submodules per crate:

```text
crates/
├── domain/src/assets/{mod,value_objects,model,query,repository}.rs
├── application/src/assets/{mod,service,tests}.rs
├── postgres/src/assets/{mod,row,queries,mutations}.rs
└── http-api/src/assets/{mod,dto,handlers}.rs
```

Shared RFC 9457 HTTP extractors live in `crates/http-api/src/atom/extractors.rs` (`ApiJson<T>`, `ApiPath<T>`, `ApiQuery<T>`, `RequestEventContext`).

### 2. PostgreSQL Migrations
1. **Additive Outbox Nullable Version (`migrations/<timestamp>_make_outbox_entity_version_nullable.sql`)**:
   - `ALTER TABLE outbox_events ALTER COLUMN entity_version DROP NOT NULL;`
   - Keep `CHECK (entity_version IS NULL OR entity_version >= 1)` (existing `CHECK (entity_version >= 1)` in Postgres already permits `NULL`, so update/verify constraint explicitly for clarity).
   - Update `NewEntityChangeEvent` / `OutboxEvent` (`entity_version: Option<EntityVersion>`) and `src/db/outbox.rs` (`enqueue`, `enqueue_batch`, `OutboxEventRow`).
2. **Assets Table (`migrations/<timestamp>_create_assets.sql`)**:
   Conforms to the default `PrimaryEntity` contract enforced by `tests/db_contract.rs` (no `NON_ENTITY_TABLES` override, no DB triggers, no `version` column):

| Column | PostgreSQL Type & Constraints | Notes |
| :--- | :--- | :--- |
| `id` | `UUID PRIMARY KEY` | App-generated UUIDv7 (`AssetId`) |
| `title` | `TEXT NOT NULL CHECK (char_length(btrim(title)) BETWEEN 1 AND 255)` | Human-readable display title |
| `description` | `TEXT NULL CHECK (description IS NULL OR (char_length(btrim(description)) > 0 AND char_length(description) <= 4000))` | Optional trimmed description; blank normalized to `NULL` |
| `original_filename` | `TEXT NOT NULL CHECK (char_length(btrim(original_filename)) BETWEEN 1 AND 255)` | Original uploaded filename |
| `mime_type` | `TEXT NOT NULL CHECK (char_length(btrim(mime_type)) BETWEEN 3 AND 127)` | Normalized lowercase `type/subtype` |
| `byte_size` | `BIGINT NOT NULL CHECK (byte_size >= 0)` | Allows `0` for draft placeholders |
| `status` | `TEXT NOT NULL CHECK (status IN ('draft', 'active', 'archived'))` | `TEXT + CHECK` for easy migration evolution |
| `created_at` | `TIMESTAMPTZ NOT NULL` | Managed explicitly in app code |
| `updated_at` | `TIMESTAMPTZ NOT NULL` | Managed explicitly in app code |
| `deleted_at` | `TIMESTAMPTZ NULL` | Opt-in soft-delete mixin (`SoftDelete`) |

**Indexes (partial `WHERE deleted_at IS NULL` for active rows)**:
- Keyset pagination: `(created_at DESC, id DESC)`, `(updated_at DESC, id DESC)`, and `(status, created_at DESC, id DESC)`.
- Exact & prefix MIME queries (`LIKE 'image/%' ESCAPE '\'`): `(mime_type text_pattern_ops)`.
- Trigram substring search (`pg_trgm` from migration `20261128000001_init_foundation.sql`): `GIN (title gin_trgm_ops)` and `GIN (original_filename gin_trgm_ops)`.

### 3. Domain Model, Invariants, Transactions & Outbox Wiring
- **Value objects**:
  - `AssetTitle`: trimmed, 1–255 chars.
  - `AssetDescription`: trimmed; empty/blank normalized to `None`; max 4,000 chars.
  - `OriginalFilename`: trimmed, 1–255 chars; rejects `/`, `\`, and control chars (`\0`, `\r`, `\n`, etc.).
  - `MimeType`: trimmed + lowercased; valid `type/subtype` token format (max 127 chars).
  - `ByteSize`: `i64 >= 0`.
- **Lifecycle & State Machine (`AssetStatus`)**:
  - Newly created assets always start in `draft`.
  - Allowed transitions: `draft -> active`, `active <-> archived`. Setting the current status is an idempotent no-op. Invalid transitions (e.g., `draft -> archived`, `active -> draft`, `archived -> draft`) return `DomainError::Conflict` (`409 Conflict`).
  - Mutating or re-deleting a soft-deleted asset returns `DomainError::Conflict` (`409 Conflict`) until restored.
- **Transactional Write & Outbox Pattern (No `version`, Race-Free via `FOR UPDATE`)**:
  - Dedicated `AssetSnapshot` camelCase DTO (`id`, `title`, `description`, `originalFilename`, `mimeType`, `byteSize`, `status`, `createdAt`, `updatedAt`, `deletedAt`) serialized into `before_snapshot` / `after_snapshot`.
  - **`create`**: Runs inside `in_transaction`: `INSERT INTO assets ...` + `outbox::enqueue` (`entity_type = "asset"`, `entity_version = None`, `action = Created`, `before = None`, `after = Some(snapshot)`).
  - **`update` / `delete` / `restore`**: Runs inside `in_transaction`: locks row with `SELECT ... FROM assets WHERE id = $1 FOR UPDATE`, applies pure domain mutation returning `changed_fields` (camelCase):
    - On no-op `PATCH` (`changed_fields.is_empty()`): returns unchanged `Asset` with **no** `UPDATE`, **no** `updated_at` bump, and **no** outbox row.
    - Otherwise executes `UPDATE assets ... WHERE id = $1` + `outbox::enqueue` (`entity_version = None`, `before`, `after`, `changed_fields`, `EventContext`).
  - **`bulk_delete`**: Runs inside `in_transaction` using `try_fold_chunks` (`BatchSize::default()`): per chunk locks rows with `SELECT ... FROM assets WHERE id = ANY($1) FOR UPDATE`, classifies `NOT_FOUND` vs `ALREADY_DELETED` vs active rows in input order, executes set-based `UPDATE assets SET deleted_at = $2, updated_at = GREATEST(updated_at, $2) WHERE id = ANY($1) AND deleted_at IS NULL`, and calls `outbox::enqueue_batch` with matching `(before, after)` snapshots (`changed_fields = ["deletedAt"]`, `entity_version = None`).
- **Targeted Read Paths**:
  - Purpose-built projection methods on `AssetRepository` with minimal `SELECT` lists (e.g., `find_existing_ids(&[AssetId])`, `exists(AssetId)`) alongside full-row reads (`find_by_id`, `list`).
- **Database Pool Sharing (`src/lib.rs`)**:
  - Wrap `PostgresDatabase` in `Arc` once, pass `database.pool().clone()` to `PostgresAssetRepository::new(...)`, and reuse the same `Arc` for `AppState.database: Arc<dyn DatabaseHealth>`.

### 4. HTTP API Contract (`/api/v1/assets`, OpenAPI tag `assets`)

| Method & Path | `operationId` | Status & Payload | Behavior & Edge Cases |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/assets` | `createAsset` | `201 Created` (`AssetResponse`) | Creates a new `draft` asset (`byteSize >= 0`) and enqueues a `created` outbox event. |
| `GET /api/v1/assets` | `listAssets` | `200 OK` (`Page<AssetResponse>`) | Query params: `limit` (`1..=100`, default `25`), `cursor` (`TimestampIdCursor`), `sort` (`-created_at` default, `created_at`, `-updated_at`, `updated_at`), `status`, `mime_type` (exact or trailing `/` prefix e.g. `image/`, `LIKE` wildcards escaped with `ESCAPE '\'`), `q` (trimmed, max 200 chars, blank ignored, `ILIKE` wildcards escaped with `ESCAPE '\'` over `title`/`original_filename`), `include_deleted` (`false` default). |
| `GET /api/v1/assets/{asset_id}` | `getAsset` | `200 OK` (`AssetResponse`) | Supports `?include_deleted=true` (default `false`); returns `404 Not Found` for soft-deleted assets unless `include_deleted=true`. |
| `PATCH /api/v1/assets/{asset_id}` | `updateAsset` | `200 OK` (`AssetResponse`) | Partial update for `title`, `description` (tri-state `PatchField<String>` rendered as nullable string in OpenAPI: omitted = unchanged, `null` = clear, string = set), `originalFilename`, `mimeType`, `byteSize`, `status`. No-op patches return `200 OK` without DB write or outbox event. Rejects updates on deleted assets or invalid status transitions with `409 Conflict`. |
| `DELETE /api/v1/assets/{asset_id}` | `deleteAsset` | `204 No Content` | Soft-deletes active asset (`404` missing, `409` already deleted) and enqueues a `deleted` outbox event. |
| `POST /api/v1/assets/{asset_id}/restore` | `restoreAsset` | `200 OK` (`AssetResponse`) | Restores soft-deleted asset (`404` missing, `409` not deleted) and enqueues a `restored` outbox event. |
| `POST /api/v1/assets/bulk-delete` | `bulkDeleteAssets` | `200 OK` (`BulkResult<AssetId>`) | Rejects empty (`0`) or `> 500` ID arrays with `422`. Deduplicates via `dedup_preserving_order`, chunk-deletes active rows inside `in_transaction`, enqueues batch `deleted` outbox events via `outbox::enqueue_batch`, and reports `NOT_FOUND` and `ALREADY_DELETED` failures in input order. |

- **Request Correlation**: Extract `RequestId` (`x-request-id`) in `http.rs` into `EventContext` and pass it into all write methods on `AssetService`.
- **Consistent Problem Details**: Use shared `ApiJson<T>`, `ApiPath<T>`, and `ApiQuery<T>` extractors so malformed requests return RFC 9457 `application/problem+json` rather than Axum's default `text/plain`.

## Decisions Resolved

- [x] **Scope**: Asset entity vertical slice + atomic transactional outbox emission (`ADR-009`); defer S3 uploads, `OutboxWorker` startup, and Workflow Engine.
- [x] **Schema granularity**: Minimal `assets` table (`title`, `description`, `original_filename`, `mime_type`, `byte_size`, `status` + audit/soft-delete); defer `storage_key`, `checksum_sha256`, `custom_metadata`, and `asset_versions`.
- [x] **Lifecycle mixins & Outbox `entity_version` (Option 2a)**: Opt into `SoftDelete` (`deleted_at`) only and defer `EntityVersion` on `assets`; make `outbox_events.entity_version` nullable (`Option<EntityVersion>`) via an additive migration so unversioned entities emit `NULL` cleanly.
- [x] **Concurrency without `version`**: Run read-modify-write mutations (`update`, `delete`, `restore`, `bulk-delete`) inside `in_transaction` with `SELECT ... FOR UPDATE` for race-free `before`/`after` outbox snapshots.
- [x] **No-op `PATCH` semantics**: Skip DB `UPDATE`, `updated_at` bump, and outbox event when `changed_fields` is empty.
- [x] **Status enum**: Editorial lifecycle (`draft` | `active` | `archived`, stored as `TEXT + CHECK`), transitions exposed via `PATCH /api/v1/assets/{asset_id}`.
- [x] **Module layout**: `src/modules/assets/` (`domain.rs`, `application.rs`, `postgres.rs`, `http.rs`, `mod.rs`) + shared `src/http/extractors.rs`.
- [x] **Persistence style**: Explicit SQL per method in `PostgresAssetRepository` (Option 1 from [[../architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009]]) with targeted projection methods (`find_existing_ids`, `exists`).
- [x] **Listing & search**: Keyset cursor pagination + sort (`created_at`/`updated_at` asc/desc) + `status`, `mime_type` prefix/exact, `q` (`pg_trgm`, bounded length + `LIKE` escaping), `include_deleted`.
- [x] **Bulk & soft-delete semantics**: Partial-success `BulkResult<AssetId>` (`1..=500` IDs) on `bulk-delete` with batch outbox enqueue; `GET /{asset_id}` hides deleted assets unless `?include_deleted=true`.
- [x] **Create invariants**: Always starts in `draft`; `byte_size >= 0`.

## Implementation Checklist

- [x] Add `migrations/20261202000002_make_outbox_entity_version_nullable.sql` and update `crates/domain/src/atom/events.rs`, `crates/postgres/src/outbox/`, and `crates/postgres/tests/outbox.rs` for `Option<EntityVersion>`.
- [x] Add `migrations/20261202000003_create_assets.sql` and verify against `crates/postgres/tests/db_contract.rs`.
- [x] Add shared RFC 9457 extractors (`ApiJson`, `ApiPath`, `ApiQuery`, `RequestEventContext`) in `crates/http-api/src/atom/extractors.rs`.
- [x] Implement `crates/domain/src/assets/{mod,value_objects,model,query,repository}.rs` (ID, value objects, `AssetStatus`, `Asset`, `AssetSnapshot`, `changed_fields`, query/sort types, `AssetRepository` trait) + unit tests.
- [x] Implement `crates/application/src/assets/{mod,service,tests}.rs` (`AssetService` with `EventContext` forwarding) + unit tests with fake repo & `FixedClock`.
- [x] Implement `crates/postgres/src/assets/{mod,row,queries,mutations}.rs` (`PostgresAssetRepository`) using `crates/postgres/src/atom/` and `crates/postgres/src/outbox/` (`AuditRow`, `SoftDeleteRow`, `in_transaction`, `FOR UPDATE`, chunked `BatchSize` loops, `outbox::enqueue`/`enqueue_batch`, `TimestampIdCursor`, `build_page`, `map_sqlx_error`).
- [x] Implement `crates/http-api/src/assets/{mod,dto,handlers}.rs` and wire `AssetService` into `AppState`, `bins/api/src/main.rs`, `crates/http-api/src/atom/openapi.rs`, and `crates/http-api/tests/common/mod.rs`.
- [x] Add in-memory HTTP tests (`crates/http-api/tests/assets_http.rs`) and verify `crates/http-api/tests/openapi_contract.rs`.
- [x] Add live PostgreSQL integration tests (`crates/postgres/tests/assets_postgres.rs` with `#[sqlx::test]`) covering CRUD, search/pagination, bulk delete, no-op `PATCH`, and atomic `outbox_events` verification.
- [x] Pass `just ci` (55 passed) and `just test-integration` (13 passed).

## Related

- [[../_index|Project Index]]
- [[../_project|Project Manifest]]
- [[../architecture/001_codebase_map|001 Codebase Map]]
- [[../architecture/adr/003_api_design_naming_and_openapi|ADR-003: API Design, Naming & OpenAPI]]
- [[../architecture/adr/004_testing_strategy|ADR-004: Testing Strategy]]
- [[../architecture/adr/005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Domain Primitives]]
- [[../architecture/adr/007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD]]
- [[../architecture/adr/008_database_foundation_layer|ADR-008: Foundation Database Layer]]
- [[../architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009: Transactional Outbox & Entity Change Events]]
- [[../architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010: Multi-Crate Hexagonal Cargo Workspace]]
- [[001_entity_change_events_and_outbox|001 Entity Change Events & Transactional Outbox]]
- [[sessions/003_assets_slice_and_workspace_migration|Session 003: Assets Slice & Workspace Migration]]
