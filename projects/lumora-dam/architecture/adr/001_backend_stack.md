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
  - ADR-001
sources: []
---

# ADR-001: Backend Stack Selection

## Context

`lumora-dam` is a Digital Asset Management (DAM) web backend written in Rust (Edition 2024, MSRV `1.100.1`). A DAM workload combines:

- Relational metadata, tagging, folder hierarchies, permissions, and rich search queries.
- Large binary asset uploads/downloads and renditions (images, documents, video), where direct-to-storage presigned URLs and streaming I/O prevent the API tier from becoming a memory or bandwidth bottleneck.
- CPU-heavy media tasks (thumbnails, hashing, metadata extraction) that must stay isolated from async HTTP worker threads.

We need a cohesive, idiomatic Rust stack that minimizes ecosystem friction, supports fast in-memory testing, and works predictably for both humans and AI coding agents.

## Decision

Adopt the following core backend stack:

- **HTTP & Async Runtime:** `axum` + `tokio` + `tower-http`
- **Relational Database:** PostgreSQL via `sqlx` (using `runtime-tokio`, `tls-rustls`, `postgres`, `migrate`)
- **Object Storage:** S3-compatible storage (AWS S3, MinIO, Cloudflare R2, Garage) via `aws-sdk-s3` + `aws-config`, wrapped behind a domain-owned `ObjectStorage` trait so business logic stays decoupled and testable with fakes
- **Observability, Config & Errors:** `tracing` + `tracing-subscriber`, typed environment config (`dotenvy`), and `thiserror`

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| `actix-web` | High raw throughput, mature ecosystem, macro-based routing | Separate middleware ecosystem from `tower`; thread-per-core (`actix-rt`) adds friction when sharing state with Tokio-native crates | `axum` shares `tokio`/`tower` natively, streams cleanly, and tests in-memory with `oneshot` |
| `sea-orm` | Entity structs and high-level ORM query builder | Extra abstraction layer over SQL; less ergonomic for PostgreSQL-specific JSONB, GIN indexes, and full-text search | `sqlx` gives direct SQL control, built-in migrations, and full Postgres feature access |
| `object_store` | Unified trait across S3, GCS, Azure, and local disk | Less focus on S3-specific workflows like presigned upload/download URLs | `aws-sdk-s3` gives first-class presigned URLs for direct client uploads; our own trait preserves abstraction |

## Consequences

- **Positive**:
  - Single native async runtime (`tokio`) across HTTP, database, and object storage.
  - Pure-Rust TLS (`rustls`) avoids system OpenSSL build differences across macOS/Linux.
  - First-class presigned URL and streaming support for large DAM assets.
  - Router can be tested directly in-memory via `tower::ServiceExt::oneshot`.
- **Trade-offs / Risks**:
  - `aws-sdk-s3` has a larger initial compile footprint than minimal HTTP clients.
  - Writing raw SQL with `sqlx` requires maintaining SQL migrations and queries manually.
- **Follow-up Actions**:
  - Scaffold local PostgreSQL + MinIO (S3-compatible) via `docker-compose.yml`.
  - Keep S3 and Postgres implementations behind clean boundaries (`storage/`, `db/`) decoupled from domain types.
  - Add `cargo-deny` (`deny.toml`) and CI workflow once the walking skeleton stabilizes.

## Related

- [[../../_index|Project Index]]
- [[../../_project|Project Manifest]]
- [[../../specs/sessions/001_init_rust_project|001 Init Rust Project]]
