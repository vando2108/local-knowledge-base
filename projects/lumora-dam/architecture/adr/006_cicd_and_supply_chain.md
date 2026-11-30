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
  - ADR-006
sources: []
---

# ADR-006: CI/CD Pipeline, Supply-Chain Auditing & Container Packaging

## Context

`ADR-001` deferred CI workflows and `cargo-deny` until the walking skeleton stabilized. With observability, OpenAPI enforcement, migrations, and integration tests now in place, we need automated GitHub Actions verification on every push and pull request so formatting, Clippy lints, API naming contracts, live Postgres/MinIO integration tests, license/security advisories, and container builds cannot regress.

## Decision

1. **GitHub Actions CI (`.github/workflows/ci.yml`)**:
   - Run four parallel jobs on `push` to `main` and all `pull_request`s (with concurrency cancellation for superseded PR runs):
     1. `ci`: `cargo fmt --all --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo nextest run` (unit, HTTP, and OpenAPI contract tests) with `Swatinem/rust-cache@v2`.
     2. `integration`: Service containers for `postgres:17-alpine` and `minio/minio:latest`, bucket initialization, and `cargo nextest run --run-ignored ignored-only`.
     3. `supply-chain`: `EmbarkStudios/cargo-deny-action@v2` enforcing `deny.toml`.
     4. `docker`: Multi-stage Docker Buildx verification with GitHub Actions layer caching (`push: false` until a deployment registry is chosen).
2. **Supply-Chain Policy (`deny.toml` & `.github/dependabot.yml`)**:
   - Deny RustSec security advisories, wildcard dependencies, and non-`crates.io` sources; allow explicit OSI-approved licenses only; warn on duplicate crate versions.
   - Enable weekly grouped Dependabot PRs for Cargo crates and GitHub Actions.
3. **Production Container Packaging (`Dockerfile`, `.dockerignore`)**:
   - Multi-stage `cargo-chef` build (`planner` -> `builder`) into a minimal `debian:bookworm-slim` runtime image with `ca-certificates`, non-root `lumora` user, `APP_HOST=0.0.0.0`, and `LOG_FORMAT=json`.

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| Single monolithic CI job | Slightly shorter YAML | Serializes Clippy, integration tests, cargo-deny, and Docker build; slower PR feedback | Parallel jobs keep PR turnaround fast and isolate failure signals |
| `scratch` / `musl` static binary | Smallest container image | Extra musl cross-compilation quirks and slower allocator performance | `debian:bookworm-slim` with non-root user + `rustls` gives simple native glibc builds and small footprint |

## Consequences

- **Positive**: Every PR is gated on formatting, strict Clippy, OpenAPI naming rules, real Postgres 17 + MinIO integration, RustSec/license audits, and Docker buildability.
- **Trade-offs / Risks**: Adding new dependencies with unusual licenses requires explicit review and update in `deny.toml`.

## Related

- [[../../_index|Project Index]]
- [[001_backend_stack|ADR-001: Backend Stack Selection]]
- [[004_testing_strategy|ADR-004: Testing Strategy & Harness]]
