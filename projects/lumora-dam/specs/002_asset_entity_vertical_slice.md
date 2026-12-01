---
project: lumora-dam
type: spec
status: accepted
created: 2026-12-01
updated: 2026-12-01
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

With the PostgreSQL foundation layer ([[../architecture/adr/008_database_foundation_layer|ADR-008]]) and Pragmatic Rust DDD guidelines ([[../architecture/adr/007_pragmatic_ddd_architecture|ADR-007]]) in place, `lumora-dam` needs its first real business entity implemented end-to-end. Implementing the `Asset` vertical slice validates the full persistence, domain, application, HTTP/OpenAPI, and testing workflow and establishes the canonical module template for subsequent entities (`folders`, `tags`, `collections`, `asset_versions`).

Success means:
- A complete, cleanly layered `src/modules/assets/` slice adhering to `http` / `postgres` → `application` → `domain`.
- Full exercise of the ADR-008 DB foundation (`AuditRow`, `SoftDeleteRow`, `in_transaction`, chunked bulk operations, keyset pagination, SQLSTATE error mapping, `Clock`/`FixedClock`, and `tests/db_contract.rs`).
- Full compliance with API naming & OpenAPI contracts (`tests/openapi_contract.rs`) and green `just ci` + `just test-integration`.

## Requirements

### In Scope
- Append-only SQLx migration creating the `assets` table and supporting indexes.
- Pure `Asset` domain aggregate, strongly typed value objects, `AssetStatus` state machine, query/sort models, and `AssetRepository` port trait (including targeted lightweight reads such as `find_existing_ids`).
- `AssetService` application layer using `Arc<dyn AssetRepository>` and `Arc<dyn Clock>`.
- `PostgresAssetRepository` using explicit `sqlx::query_as` SQL (no `SELECT *`, no generic CRUD abstraction).
- REST endpoints under `/api/v1/assets` with Scalar/OpenAPI docs and RFC 9457 Problem Details errors:
  - Create, Get by ID, Cursor-Paginated List (sort + filters + search), Partial Update (`PATCH`), Soft Delete, Restore, and Partial-Success Bulk Delete.
- 3-tier test suite (unit, in-memory HTTP + OpenAPI contract, live `#[sqlx::test]` Postgres + `tests/db_contract.rs`).

### Non-Goals (Deferred to Future Slices)
- S3 presigned uploads and binary storage columns (`storage_key`, `checksum_sha256`).
- `custom_metadata` (`JSONB`) schema and dynamic metadata fields.
- Optimistic locking (`version` / `EntityVersion` / `If-Match`) on `assets` (can be added additively later).
- Relational links to `folders`, `tags`, `collections`, or `asset_versions`.
- Transactional outbox / entity change events (see [[001_entity_change_events_and_outbox|001 Entity Change Events & Transactional Outbox (Draft)]]).

## Proposed Design

### 1. Canonical Vertical Module Layout
Nested under `src/modules/` to separate business bounded contexts from shared kernel/infra (`config`, `db`, `domain`, `http`, `storage`, `telemetry`):

```text
src/modules/
├── mod.rs
└── assets/
    ├── mod.rs
    ├── domain.rs       # AssetId, value objects, AssetStatus, Asset, queries, AssetRepository trait
    ├── application.rs  # AssetService (uses Arc<dyn AssetRepository> + Arc<dyn Clock>)
    ├── postgres.rs     # PostgresAssetRepository (explicit SQL + AuditRow/SoftDeleteRow)
    └── http.rs         # Axum handlers, OpenAPI annotations, camelCase DTOs, PatchField
```

### 2. PostgreSQL Schema (`migrations/<timestamp>_create_assets.sql`)
Conforms to the default `PrimaryEntity` contract enforced by `tests/db_contract.rs` (no `NON_ENTITY_TABLES` override, no DB triggers):

| Column | PostgreSQL Type & Constraints | Notes |
| :--- | :--- | :--- |
| `id` | `UUID PRIMARY KEY` | App-generated UUIDv7 (`AssetId`) |
| `title` | `TEXT NOT NULL CHECK (char_length(btrim(title)) BETWEEN 1 AND 255)` | Human-readable display title |
| `description` | `TEXT NULL CHECK (description IS NULL OR char_length(description) <= 4000)` | Optional description |
| `original_filename` | `TEXT NOT NULL CHECK (char_length(btrim(original_filename)) BETWEEN 1 AND 255)` | Original uploaded filename |
| `mime_type` | `TEXT NOT NULL CHECK (char_length(btrim(mime_type)) BETWEEN 3 AND 127)` | Normalized lowercase `type/subtype` |
| `byte_size` | `BIGINT NOT NULL CHECK (byte_size >= 0)` | Allows `0` for draft placeholders |
| `status` | `TEXT NOT NULL CHECK (status IN ('draft', 'active', 'archived'))` | `TEXT + CHECK` for easy migration evolution |
| `created_at` | `TIMESTAMPTZ NOT NULL` | Managed explicitly in app code |
| `updated_at` | `TIMESTAMPTZ NOT NULL` | Managed explicitly in app code |
| `deleted_at` | `TIMESTAMPTZ NULL` | Opt-in soft-delete mixin (`SoftDelete`) |

**Indexes (partial `WHERE deleted_at IS NULL` for active rows)**:
- Keyset pagination: `(created_at DESC, id DESC)`, `(updated_at DESC, id DESC)`, and `(status, created_at DESC, id DESC)`.
- Exact & prefix MIME queries (`LIKE 'image/%'`): `(mime_type text_pattern_ops)`.
- Trigram substring search (`pg_trgm` from migration `20261128000001_init_foundation.sql`): `GIN (title gin_trgm_ops)` and `GIN (original_filename gin_trgm_ops)`.

### 3. Domain Model, Invariants & Entity Loading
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
- **Explicit Repository Loading Pattern**:
  - **Write paths** load the full `Asset` aggregate (`find_by_id`) so domain invariants are always enforced.
  - **Targeted read paths** use purpose-built projection methods on `AssetRepository` with minimal `SELECT` lists (e.g., `find_existing_ids(&[AssetId])`, `exists(AssetId)`, and later `AssetSummary` if heavy metadata columns are added) rather than hydrating every column unnecessarily.

### 4. HTTP API Contract (`/api/v1/assets`, OpenAPI tag `assets`)

| Method & Path | `operationId` | Status & Payload | Behavior & Edge Cases |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/assets` | `createAsset` | `201 Created` (`AssetResponse`) | Creates a new `draft` asset (`byteSize >= 0`). |
| `GET /api/v1/assets` | `listAssets` | `200 OK` (`Page<AssetResponse>`) | Query params: `limit` (`1..=100`, default `25`), `cursor` (`TimestampIdCursor`), `sort` (`-created_at` default, `created_at`, `-updated_at`, `updated_at`), `status`, `mime_type` (exact or trailing `/` prefix e.g. `image/`), `q` (case-insensitive `pg_trgm` match on `title`/`original_filename`), `include_deleted` (`false` default). |
| `GET /api/v1/assets/{asset_id}` | `getAsset` | `200 OK` (`AssetResponse`) | Supports `?include_deleted=true` (default `false`); returns `404 Not Found` for soft-deleted assets unless `include_deleted=true`. |
| `PATCH /api/v1/assets/{asset_id}` | `updateAsset` | `200 OK` (`AssetResponse`) | Partial update for `title`, `description` (tri-state: omitted = unchanged, `null` = clear, string = set), `originalFilename`, `mimeType`, `byteSize`, `status`. Rejects updates on deleted assets or invalid status transitions with `409 Conflict`. |
| `DELETE /api/v1/assets/{asset_id}` | `deleteAsset` | `204 No Content` | Soft-deletes active asset (`404` missing, `409` already deleted). |
| `POST /api/v1/assets/{asset_id}/restore` | `restoreAsset` | `200 OK` (`AssetResponse`) | Restores soft-deleted asset (`404` missing, `409` not deleted). |
| `POST /api/v1/assets/bulk-delete` | `bulkDeleteAssets` | `200 OK` (`BulkResult<AssetId>`) | Accepts `1..=500` `ids` (deduped via `dedup_preserving_order`), chunk-deletes active rows via `try_for_each_chunk` + `ANY($1)` inside `in_transaction`, reports `NOT_FOUND` and `ALREADY_DELETED` item failures in `failed`. |

## Decisions Resolved

- [x] **Scope**: Asset entity vertical slice only; defer S3 uploads and transactional outbox.
- [x] **Schema granularity**: Minimal `assets` table (`title`, `description`, `original_filename`, `mime_type`, `byte_size`, `status` + audit/soft-delete); defer `storage_key`, `checksum_sha256`, `custom_metadata`, and `asset_versions`.
- [x] **Lifecycle mixins**: Opt into `SoftDelete` (`deleted_at`) only; defer `EntityVersion` optimistic locking.
- [x] **Status enum**: Editorial lifecycle (`draft` | `active` | `archived`, stored as `TEXT + CHECK`), transitions exposed via `PATCH /api/v1/assets/{asset_id}`.
- [x] **Module layout**: `src/modules/assets/` (`domain.rs`, `application.rs`, `postgres.rs`, `http.rs`, `mod.rs`).
- [x] **Persistence style**: Explicit SQL per method in `PostgresAssetRepository` (Option A from [[001_entity_change_events_and_outbox|Spec 001]]) with targeted projection methods (`find_existing_ids`, etc.) when full entity hydration is unnecessary.
- [x] **Listing & search**: Keyset cursor pagination + sort (`created_at`/`updated_at` asc/desc) + `status`, `mime_type` prefix/exact, `q` (`pg_trgm`), `include_deleted`.
- [x] **Bulk & soft-delete semantics**: Partial-success `BulkResult<AssetId>` (max 500 IDs) on `bulk-delete`; `GET /{asset_id}` hides deleted assets unless `?include_deleted=true`.
- [x] **Create invariants**: Always starts in `draft`; `byte_size >= 0`.

## Implementation Checklist

- [ ] Add `migrations/<timestamp>_create_assets.sql` and verify against `tests/db_contract.rs`.
- [ ] Implement `src/modules/assets/domain.rs` (ID, value objects, `AssetStatus`, `Asset`, query/sort types, `AssetRepository` trait) + unit tests.
- [ ] Implement `src/modules/assets/application.rs` (`AssetService`) + unit tests with fake repo & `FixedClock`.
- [ ] Implement `src/modules/assets/postgres.rs` (`PostgresAssetRepository`) using `src/db/` helpers (`AuditRow`, `SoftDeleteRow`, `in_transaction`, `try_for_each_chunk`, `TimestampIdCursor`, `build_page`, `map_sqlx_error`).
- [ ] Implement `src/modules/assets/http.rs` and wire `AssetService` into `AppState`, `src/lib.rs`, and `src/http/openapi.rs`.
- [ ] Add in-memory HTTP tests (`tests/assets_http.rs`) and verify `tests/openapi_contract.rs`.
- [ ] Add live PostgreSQL integration tests (`tests/assets_postgres.rs` with `#[sqlx::test]`).
- [ ] Pass `just ci` and `just test-integration`.

## Related

- [[../_index|Project Index]]
- [[../_project|Project Manifest]]
- [[../architecture/adr/003_api_design_naming_and_openapi|ADR-003: API Design, Naming & OpenAPI]]
- [[../architecture/adr/004_testing_strategy|ADR-004: Testing Strategy]]
- [[../architecture/adr/005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Domain Primitives]]
- [[../architecture/adr/007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD]]
- [[../architecture/adr/008_database_foundation_layer|ADR-008: Foundation Database Layer]]
- [[001_entity_change_events_and_outbox|001 Entity Change Events & Transactional Outbox (Draft)]]
