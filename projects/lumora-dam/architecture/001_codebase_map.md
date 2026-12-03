---
project: lumora-dam
type: architecture
status: active
created: 2026-12-03
updated: 2026-12-03
tags:
  - proj/lumora-dam
  - type/architecture
  - status/active
aliases:
  - Codebase Map
  - Workspace Architecture Map
sources: []
---

# Codebase Map — Multi-Crate Hexagonal Workspace

Current architectural map of `lumora-dam` following [[adr/010_multi_crate_hexagonal_workspace|ADR-010]] and [[../specs/002_asset_entity_vertical_slice|Spec 002]].

## 1. Compile-Time Crate Dependency Graph

```text
                bins/api  (future: bins/worker)
               /   |   \  \
              v    |    v  v
         http-api  | postgres storage
            |      |    |        |
            v      |    |        |
       application |    |        |
            \      |   /        /
             v     v  v        v
           domain (default: pure)
             ├── feature `sqlx`    (enabled by `postgres`)
             └── feature `openapi` (enabled by `http-api`)

  runtime (standalone boot utilities: config, telemetry, shutdown)
     ^── used by `bins/*` (and `DatabaseConfig` / `S3Config` consumed by `postgres` / `storage`)
```

- **Strict boundaries**:
  - `domain` has zero Axum, raw SQL, or AWS SDK dependencies.
  - `application` depends **only** on `domain` (default features).
  - `http-api` depends **only** on `domain` (`openapi` feature) and `application` — zero `postgres` or `storage` deps.

## 2. Repository Layout

Shared low-level primitives inside crates live under `atom/`; business domains live in bounded-context submodules (`assets/`, future `folders/`, `tags/`, `workflows/`).

```text
lumora-dam/
├── Cargo.toml                     # Virtual workspace root ([workspace.dependencies], [workspace.lints])
├── .cargo/config.toml             # CLIPPY_CONF_DIR -> repo-root clippy.toml
├── clippy.toml                    # allow-unwrap-in-tests, lint thresholds
├── deny.toml                      # cargo-deny (licenses, advisories, bans + allow-wildcard-paths = true)
├── justfile                       # check, fmt, lint, test, test-integration, run, dev-up/down, db-*, deny, ci
├── Dockerfile                     # cargo-chef multi-stage build targeting --bin api
├── AGENTS.md                      # Coding agent guardrails & workspace conventions
├── migrations/
│   ├── 20261128000001_init_foundation.sql               # citext, pg_trgm extensions
│   ├── 20261202000001_create_outbox_events.sql          # outbox_events table + polling/lease/purge indexes
│   ├── 20261202000002_make_outbox_entity_version_nullable.sql
│   └── 20261202000003_create_assets.sql                 # assets table + keyset, mime_type, pg_trgm indexes
├── crates/
│   ├── domain/src/
│   │   ├── lib.rs
│   │   ├── ports.rs               # BoxFuture, DatabaseHealth, ObjectStorage
│   │   ├── atom/                  # id (UUIDv7), time (Timestamp, Clock), entity, events, pagination, error
│   │   └── assets/                # mod, value_objects, model, query, repository
│   ├── application/src/
│   │   ├── lib.rs
│   │   └── assets/                # mod, service (AssetService), tests (in-memory fake repo + FixedClock)
│   ├── runtime/src/
│   │   ├── lib.rs
│   │   ├── config.rs              # env_vars, defaults, REDACTED, AppConfig + per-section from_env()
│   │   ├── telemetry.rs           # tracing (compact/pretty/json) + Prometheus handle
│   │   └── shutdown.rs            # graceful SIGINT/SIGTERM signal handler
│   ├── postgres/
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── atom/              # pool, rows, error, tx, batch, pagination
│   │   │   ├── outbox/            # mod, row, store, worker (OutboxWorker)
│   │   │   └── assets/            # mod, row, queries, mutations (PostgresAssetRepository)
│   │   └── tests/                 # db_contract.rs, outbox.rs, assets_postgres.rs (../../migrations)
│   ├── storage/
│   │   ├── src/lib.rs             # S3Storage implementing ObjectStorage
│   │   └── tests/integration_s3.rs
│   └── http-api/
│       ├── src/
│       │   ├── lib.rs             # AppState, router construction
│       │   ├── atom/              # error (RFC 9457), extractors, health, middleware, openapi (Scalar)
│       │   └── assets/            # mod, dto, handlers
│       └── tests/                 # common/mod.rs, health.rs, openapi_contract.rs, assets_http.rs
└── bins/
    └── api/src/main.rs            # Thin composition root (--bin api)
```

## 3. HTTP Endpoints

### Operational Probes & Docs (Root)
- `GET /health` — liveness probe
- `GET /ready` — readiness probe (`DatabaseHealth` + `ObjectStorage`)
- `GET /metrics` — Prometheus scrape endpoint (when `METRICS_ENABLED=true`)
- `GET /docs` — Scalar interactive OpenAPI UI (when `API_DOCS_ENABLED=true`)
- `GET /openapi.json` — generated OpenAPI 3.1 JSON spec

### Business API (`/api/v1/...`)
- `POST /api/v1/assets` (`createAsset`)
- `GET /api/v1/assets` (`listAssets`)
- `GET /api/v1/assets/{asset_id}` (`getAsset`)
- `PATCH /api/v1/assets/{asset_id}` (`updateAsset`)
- `DELETE /api/v1/assets/{asset_id}` (`deleteAsset`)
- `POST /api/v1/assets/{asset_id}/restore` (`restoreAsset`)
- `POST /api/v1/assets/bulk-delete` (`bulkDeleteAssets`)

## 4. Verification & Test Matrix

| Suite | Command | Scope & Infrastructure |
| :--- | :--- | :--- |
| Fast local gate | `just ci` (`fmt-check`, `lint`, `test`) | Workspace unit tests (`domain`, `application`, `runtime`, `postgres`), DB-free HTTP tests (`http-api/tests/{health,assets_http}`), OpenAPI naming linter (`http-api/tests/openapi_contract.rs`) — no Docker required. |
| Live integration | `just test-integration` (`requires just dev-up`) | `#[sqlx::test]` Postgres suites (`postgres/tests/{db_contract,outbox,assets_postgres}`) + MinIO S3 suite (`storage/tests/integration_s3`). |
| Supply chain | `just deny` | `cargo deny check` (runs in GitHub Actions; `allow-wildcard-paths = true` for workspace path deps). |

## Related

- [[../_index|Project Index]]
- [[../_project|Project Manifest]]
- [[adr/010_multi_crate_hexagonal_workspace|ADR-010: Multi-Crate Hexagonal Cargo Workspace]]
- [[../specs/002_asset_entity_vertical_slice|Spec 002: Asset Entity Vertical Slice]]
