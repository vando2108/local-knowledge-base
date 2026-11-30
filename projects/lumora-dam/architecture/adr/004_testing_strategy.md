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
  - ADR-004
sources: []
---

# ADR-004: Testing Strategy & Integration Harness

## Context

Previously `lumora-dam` only had in-memory `oneshot` tests for `/health` and `/ready`. As database schemas, object storage workflows, middleware, and API endpoints expand, we need a predictable testing pyramid that keeps local developer feedback instant while still validating real PostgreSQL and MinIO behavior in CI.

## Decision

Adopt a 3-tier testing pyramid:

1. **Tier 1 — Fast Inline Unit Tests (`src/**/tests`)**:
   - Test pure domain logic (`src/domain/*`), configuration parsing/redaction (`src/config.rs`), and error mappings (`src/error.rs`) with zero I/O.
2. **Tier 2 — Fast In-Memory HTTP & Contract Tests (`tests/health.rs`, `tests/openapi_contract.rs`)**:
   - Exercise the full Axum router and middleware stack via `tower::ServiceExt::oneshot` with hand-written trait fakes (`tests/common/mod.rs`) and `pretty_assertions`.
   - Enforce API naming conventions against the live OpenAPI spec on every `just test` / `just ci` run with **zero Docker dependency**.
3. **Tier 3 — Real Dependency Integration Tests (`tests/integration_infra.rs`)**:
   - Mark real PostgreSQL / MinIO tests with `#[ignore = "requires live ..."]` so `just test` stays instant offline, while `just test-integration` (`cargo test -- --ignored`) and the GitHub Actions `integration` job run them against real services.
   - Use `#[sqlx::test(migrations = "./migrations")]` for PostgreSQL tests so every test receives an isolated ephemeral database with all migrations applied and automatic teardown.
   - Use `cargo-nextest` in GitHub Actions CI for parallel execution and clear failure reporting, while keeping `cargo test` as the zero-install local default in `justfile`.

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| `testcontainers` for all DB/S3 tests | Self-contained container lifecycle per test run | Slow cold starts, Docker-in-Docker complexity in CI, duplicates `docker-compose.yml` and GitHub Actions service containers | `#[sqlx::test]` + GitHub Actions services / `docker-compose.yml` is faster and simpler |
| `mockall` auto-generated mocks | Less hand-written stub code | Macro complexity, brittle expectation assertions, friction with async traits | Small domain traits (`DatabaseHealth`, `ObjectStorage`) are cleaner with explicit hand-written fakes |

## Consequences

- **Positive**: `just ci` runs completely offline in seconds; real PostgreSQL migrations and MinIO connectivity are still continuously verified in CI and via `just test-integration`.
- **Trade-offs / Risks**: Live integration tests require running `just dev-up` locally before `just test-integration`.

## Related

- [[../../_index|Project Index]]
- [[003_api_design_naming_and_openapi|ADR-003: API Design, Naming Conventions & OpenAPI]]
- [[005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Domain Primitives]]
- [[006_cicd_and_supply_chain|ADR-006: CI/CD & Supply-Chain Guardrails]]
