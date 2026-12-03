---
project: lumora-dam
type: adr
status: accepted
created: 2026-12-02
updated: 2026-12-03
tags:
  - proj/lumora-dam
  - type/adr
  - status/accepted
aliases:
  - ADR-010
sources: []
---

# ADR-010: Multi-Crate Hexagonal Cargo Workspace

## Context

[[007_pragmatic_ddd_architecture|ADR-007]] originally organized `lumora-dam` as a single Cargo crate with vertical domain modules under `src/modules/`. As the DAM domain grows (upcoming `folders`, `tags`, `collections`, permissions, S3 media pipelines, and an asynchronous **Workflow Engine** worker binary), a single-crate layout has three limitations:

1. **Social vs. compile-time boundaries**: Nothing stops `domain` or `application` from accidentally importing `axum`, `sqlx` queries, or `aws-sdk-s3`.
2. **Multiple binaries**: We will soon need a separate `worker` binary (for `OutboxWorker`, workflow dispatch, and media/thumbnail jobs) alongside the HTTP `api` binary without pulling Axum/OpenAPI into the worker or duplicating config/telemetry/shutdown setup.
3. **Incremental build speed**: Editing HTTP handlers or SQL queries shouldn't recompile `domain` or `application`.

## Decision

Evolve [[007_pragmatic_ddd_architecture|ADR-007]] into a **Multi-Crate Hexagonal Cargo Workspace** (Option B, without a `lumora-` crate prefix, using `http-api` to avoid colliding with crates.io's `http` crate in `cargo-deny`), while keeping **bounded-context submodules inside each layer crate**:

```text
Cargo.toml                  # Virtual workspace root ([workspace.dependencies], [workspace.lints])
.cargo/config.toml          # Points CLIPPY_CONF_DIR to repo-root clippy.toml
migrations/                 # Shared PostgreSQL SQLx migrations
crates/
├── domain/                 # Pure `atom/` kernel, `ports` (`DatabaseHealth`, `ObjectStorage`), and contexts (`assets/`)
├── application/            # Use-case services (`assets/{mod,service,tests}`) — depends ONLY on `domain`
├── runtime/                # Shared process boot (`config`, `telemetry`, `shutdown`) for all binaries
├── postgres/               # Driven DB adapter (`atom/`, `outbox/`, `assets/`) + live DB tests
├── storage/                # Driven S3 adapter (`S3Storage`) + live MinIO test
└── http-api/               # Driving Axum adapter (`atom/`, `assets/{mod,dto,handlers}`) + DB-free HTTP tests
bins/
└── api/                    # Thin HTTP server composition root (`--bin api`); future `bins/worker/` slots alongside it
```

### Key Guardrails
1. **Optional Feature Gates on `domain`**: `crates/domain` exposes `default = []`, `sqlx = ["dep:sqlx"]`, and `openapi = ["dep:utoipa"]`. `application` depends on `domain` with no features (pure build), `postgres` enables `domain/sqlx`, and `http-api` enables `domain/openapi` — preserving zero orphan-rule friction on shared newtypes (`AssetId`, `Timestamp`, `Page<T>`, `EntityVersion`) while keeping `domain` pure by default.
2. **Adapter Isolation**: `crates/http-api` has **zero** dependency on `postgres` or `storage` (coding strictly against `domain::ports` and `application`), keeping `tests/health.rs`, `tests/openapi_contract.rs`, and `tests/assets_http.rs` completely DB/S3-free.
3. **Shared Workspace Lints, Clippy & Supply Chain**: `[workspace.lints]` enforces `unsafe_code = "forbid"` and pedantic Clippy across all crates; `.cargo/config.toml` sets `CLIPPY_CONF_DIR` to the root `clippy.toml` (with targeted `#[expect(clippy::unwrap_used, reason = "...")]` on integration-test helper functions inside `crates/*/tests/`); and `deny.toml` sets `allow-wildcard-paths = true` under `[bans]` so private internal `path = "crates/..."` workspace dependencies pass `cargo-deny`.
4. **`atom/` & Bounded-Context Submodules**: Inside every crate, shared low-level primitives live under `atom/` (never `shared/`), while business features live in bounded-context submodules (`assets/`, future `folders/`, `tags/`, `workflows/`). Promote single files (`foo.rs`) to directory modules (`foo/mod.rs`) once they cross ~500 lines (e.g., `crates/domain/src/assets/{mod,value_objects,model,query,repository}.rs`, `crates/postgres/src/assets/{mod,row,queries,mutations}.rs`, `crates/http-api/src/assets/{mod,dto,handlers}.rs`, `crates/application/src/assets/{mod,service,tests}.rs`).
5. **Modular Runtime Configuration**: `crates/runtime/src/config.rs` exposes `pub mod env_vars`, `pub mod defaults`, secret redaction (`REDACTED`), and public per-section `from_env()` loaders (`ServerConfig`, `ObservabilityConfig`, `HttpConfig`, `DatabaseConfig`, `S3Config`) so `bins/api` and future `bins/worker` share configuration primitives without pulling unrelated sections.

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| Keep single crate (`src/modules/`) | Simplest `Cargo.toml` | No compile-time layer enforcement; awkward when adding `worker` binary | DAM domain + upcoming async worker benefit directly from multi-crate workspace |
| 4-crate workspace (`domain`, `application`, `infrastructure`, `server`) | Fewer manifests | Requires splitting `infrastructure` and `server` again as soon as `worker` arrives | Extra migration later for minimal savings now |
| Name HTTP crate `http` | Shorter name | Collides with crates.io `http` (`1.x`) in `Cargo.lock` and `cargo-deny` | `http-api` avoids shadowing and `multiple-versions` conflicts |

## Consequences

- **Positive**: Strict compile-time hexagonal boundaries, fast isolated unit/HTTP tests, clean multi-binary path (`bins/api` + future `bins/worker`), and zero new external crates added.
- **Trade-offs**: Slightly more `Cargo.toml` manifests to maintain (mitigated by centralized `[workspace.dependencies]` and `[workspace.lints]`); `crates/postgres` migrations reference `../../migrations`.

## Related

- [[../../_index|Project Index]]
- [[../../_project|Project Manifest]]
- [[../001_codebase_map|001 Codebase Map]]
- [[007_pragmatic_ddd_architecture|ADR-007: Pragmatic Rust DDD & Ports-and-Adapters Architecture]]
- [[008_database_foundation_layer|ADR-008: Foundation Database Layer]]
- [[009_transactional_outbox_and_entity_change_events|ADR-009: Transactional Outbox & Entity Change Events]]
- [[../../specs/002_asset_entity_vertical_slice|Spec 002: Asset Entity Vertical Slice]]
