---
project: lumora-dam
type: spec
status: accepted
created: 2026-11-30
updated: 2026-12-02
tags:
  - proj/lumora-dam
  - type/spec
  - status/accepted
aliases:
  - Entity Change Events Draft
  - Transactional Outbox Draft
sources: []
---

# Draft Spec: Entity Change Events, Transactional Outbox & Entity Loading

> [!info] Handoff Status (`draft`)
> Research and architecture discussion paused here to resume in a future session. Nothing in this spec has been implemented in code yet.

## 1. Handoff Checkpoint (What Is Already Done)

- **Foundation DB Layer (Accepted & Implemented)**: [[../architecture/adr/008_database_foundation_layer|ADR-008]] implemented on branch `feat/database-foundation` (PR #3: `https://github.com/vando2108/lumora-dam/pull/3`, all 4 CI checks green + follow-up commit `9028b43` hardening `AuditTimestamps`/`EntityVersion` deserialization, `VersionRow::try_into_domain`, and `in_transaction_with_retry` tests).
- **Available Building Blocks**:
  - `src/domain/`: `define_entity_id!` (UUIDv7), `Timestamp` + `Clock`/`FixedClock`, `AuditTimestamps`, `EntityVersion`, `SoftDelete`, `BulkResult`, `DomainError`/`RepositoryError`.
  - `src/db/`: Hardened `PostgresDatabase` (`TimeZone=UTC`, `statement_timeout`, `lock_timeout`, slow-query logs), `#[sqlx(flatten)]` row mixins (`AuditRow`, `SoftDeleteRow`, `VersionRow`), central SQLSTATE mapper (`23505`/`23503`/`23514`/`40001`/`40P01`), `in_transaction` / `in_transaction_with_retry` (`&mut PgConnection`), chunked bulk helpers (`src/db/batch.rs`), and keyset pagination (`src/db/pagination.rs`).
  - `tests/db_contract.rs`: Automated `pg_catalog` schema contract enforcer.

## 2. Problem & Core Architectural Principle

We want entity mutations (create, update, delete) to trigger downstream workflows (e.g., sending an email when an asset is created or approved) **without slowing down write APIs** and **without coupling entities to specific workflows**:

1. **Fast, focused write path**: Create/Update/Delete APIs only mutate the target entity and append a neutral change event inside the same PostgreSQL transaction (~1–2 ms overhead, zero network/SMTP/workflow execution on the request path).
2. **Workflow-agnostic events**: The entity/write layer only records *what changed* (`before`, `after`, `changed_fields`, metadata). It never decides which workflow to trigger.
3. **Async Workflow Engine dispatch**: A background worker claims events from PostgreSQL and passes them to a Workflow Engine (to be designed separately), which evaluates workflow definitions/rules and triggers matching actions (email, webhook, indexer, etc.).
4. **No dual-write loss & no DB triggers**: Writing the entity and outbox row inside one `in_transaction` block guarantees atomicity while honoring [[../architecture/adr/005_database_workflow_and_domain_primitives|ADR-005]] (no PostgreSQL triggers).

## 3. Target Flow

```mermaid
flowchart LR
    API["Write API (Create / Update / Delete)"] -->|"1. Mutate entity + emit ChangeEvent"| TX["Single DB Transaction (src/db/tx.rs: in_transaction)"]
    TX --> Entities[("Entity Tables (assets, folders, ...)")]
    TX --> Outbox[("outbox_events (id, before, after, changed_fields, ...)")]

    Outbox -->|"2. Async claim (FOR UPDATE SKIP LOCKED)"| Worker["Outbox Dispatcher Worker"]
    Worker --> Engine["Workflow Engine (Match Rules / Definitions)"]
    Engine -->|"Rule A matches"| W1["Send Email Workflow"]
    Engine -->|"Rule B matches"| W2["Webhook / Thumbnail / Indexer"]
    Engine -->|"No match"| Done["Mark Published / Processed"]
```

## 4. Draft Event Envelope & `outbox_events` Table

Because the worker mutates delivery state (`status`, `attempts`, `available_at`), `outbox_events` fits our standard **primary entity table** contract (`id`, `created_at`, `updated_at`) with zero `NON_ENTITY_TABLES` exceptions in `tests/db_contract.rs`.

| Column / Field | PostgreSQL Type | Purpose |
| :--- | :--- | :--- |
| `id` | `UUID PRIMARY KEY` | App-generated UUIDv7; doubles as downstream **idempotency key** |
| `schema_version` | `SMALLINT NOT NULL DEFAULT 1` | Supports forward-compatible event payload evolution |
| `entity_type` | `TEXT NOT NULL` | e.g., `asset`, `folder`, `collection` |
| `entity_id` | `UUID NOT NULL` | ID of the mutated entity |
| `entity_version` | `BIGINT NOT NULL` | Matches `EntityVersion`; detects out-of-order delivery |
| `action` | `TEXT NOT NULL` | `created`, `updated`, `deleted`, `restored` |
| `before` | `JSONB NULL` | Dedicated snapshot DTO before change (`NULL` on `created`) |
| `after` | `JSONB NULL` | Dedicated snapshot DTO after change (`NULL` on hard delete) |
| `changed_fields` | `TEXT[] NOT NULL DEFAULT '{}'` | Explicit list of changed camelCase field names for fast rule matching |
| `occurred_at` | `TIMESTAMPTZ NOT NULL` | Exact UTC event time from `Clock` |
| `request_id` | `TEXT NULL` | Correlates with `x-request-id` (UUIDv7) for tracing |
| `actor_id` | `UUID NULL` | Nullable now; ready when authentication is introduced |
| `status` | `TEXT NOT NULL` | `pending`, `published`, `dead_letter` |
| `attempts` | `INTEGER NOT NULL DEFAULT 0` | Delivery attempt count |
| `available_at` | `TIMESTAMPTZ NOT NULL` | Next eligible dispatch time (exponential backoff on retries) |
| `created_at` | `TIMESTAMPTZ NOT NULL` | Standard audit column |
| `updated_at` | `TIMESTAMPTZ NOT NULL` | Standard audit column (updated explicitly in code) |

- **Key Index**: Partial index `(available_at ASC, id ASC) WHERE status = 'pending'` keeps worker polling O(1) over pending rows only.
- **Snapshot Discipline**: Serialize a dedicated `EntitySnapshot` DTO (not raw DB rows) into `before`/`after` so large blobs (e.g., raw EXIF/OCR text) or internal fields never bloat `outbox_events`.
- **Table Hygiene**: Periodically purge/archive `published` rows so the hot outbox queue stays small.

## 5. Adapting Write Paths & Entity Loading (`src/db/`)

### Single-Entity Write Pattern (Inside `in_transaction`)
1. Load current entity (`find_by_id`, optionally `FOR UPDATE` inside the tx) and take `before = Snapshot::from(&entity)`.
2. Run pure domain mutation (`let changed_fields = entity.apply_edit(cmd, now)?;`); skip DB write & event if `changed_fields.is_empty()`.
3. Build `EntityChangeEvent` with `after = Snapshot::from(&entity)`.
4. Inside `in_transaction(&pool, async |conn| { ... })`:
   - Execute `UPDATE ... WHERE id = $1 AND version = $expected_version` + `ensure_optimistic_lock_updated(...)`.
   - Call `outbox::enqueue(&mut *conn, &event).await?`.
   - `COMMIT` atomically (any DB/lock error rolls back both entity & event).

### Bulk Write Pattern (Set-Based, No N+1)
- Inside `in_transaction` + `src/db/batch.rs` (`try_for_each_chunk`), use a single CTE per chunk (`WITH before_rows AS (SELECT ... WHERE id = ANY($1) FOR UPDATE) UPDATE ... FROM before_rows ... RETURNING ...`) to capture `(before, after)` pairs in one round trip, then call `outbox::enqueue_batch(&mut *conn, &events)` via `UNNEST(...)`.

### Entity Loading Abstraction (To Decide Next)
No concrete entity tables or generic `load_entity(id)` helper exist yet (per [[../architecture/adr/007_pragmatic_ddd_architecture|ADR-007]], `sqlx` uses explicit SQL rather than reflection ORM mapping). Two candidate options were identified:

- **Option A — Explicit Repo per Entity + Shared Outbox Helper**: Each vertical module writes explicit `sqlx::query_as` (`find_by_id`, `find_by_ids`, `update`) using `#[sqlx(flatten)]` row mixins, paired with a shared `src/db/outbox.rs` helper (`enqueue` / `enqueue_batch`).
- **Option B — Lightweight Static `TableRow` Trait for Standard PK Lookups + Outbox**: Add a compile-time `TableRow` trait (`const TABLE: &'static str`, `const COLUMNS: &'static str`, `const SOFT_DELETE: bool`) powering generic `db::find_by_id::<Row>` / `db::find_by_ids::<Row>` with parameterized `$1` binds, while keeping complex queries explicit SQL.

### Why App-Level Outbox Over CDC (Debezium)
- Zero extra infrastructure (PostgreSQL + Tokio only), preserves rich application context (`request_id`, `actor_id`, `changed_fields`, semantic actions like `restored` vs. `updated`), and aligns with ADR-005 (no DB triggers).

## 6. Open Questions to Resume Next Session

1. **Entity loading style**: Choose between **Option A** (explicit SQL per repository) vs. **Option B** (lightweight static `TableRow` trait for standard PK lookups).
2. **Guaranteeing events aren't forgotten**: Decide whether to enforce outbox writes via repository conventions/integration tests or a typed wrapper/trait (`TrackableEntity` + helper).
3. **Implementation sequencing**: Build `src/db/outbox.rs` + `outbox_events` migration standalone first, or alongside the first vertical slice (`assets` / `folders`) so the pattern is battle-tested against a real aggregate?
4. **Worker runtime & latency**: In-process Tokio background worker in `src/lib.rs` vs. separate worker binary; polling-only vs. `LISTEN/NOTIFY` wakeup hint + polling fallback; retention/purge window for `published` rows.
5. **Workflow Engine (separate follow-up spec/ADR)**: Rule definition schema, matching semantics over `(entity_type, action, changed_fields, before, after)`, action handlers (email, webhooks, internal jobs), and execution audit/idempotency.

## Related

- [[../_index|Project Index]]
- [[../architecture/adr/005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Foundational Domain Primitives]]
- [[../architecture/adr/007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD & Ports-and-Adapters Architecture]]
- [[../architecture/adr/008_database_foundation_layer|ADR-008: Foundation Database Layer, Entity Schema Contract & Bulk Persistence]]
