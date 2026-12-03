---
project: lumora-dam
type: project
status: active
created: 2026-11-28
updated: 2026-12-03
tags:
  - proj/lumora-dam
  - type/project
  - status/active
---

# Lumora DAM

> Digital Asset Management (DAM) web backend written in Rust.

## Quick Metadata

- **Slug**: `lumora-dam`
- **Local Repo Path(s)**: `/Users/kdimo2108/Workspace/PersonalProjects/lumora-dam`
- **Primary Stack**: Rust (Edition 2024, MSRV `1.100.0`), `axum`, `tokio`, `tower-http`, PostgreSQL (`sqlx`), S3-compatible (`aws-sdk-s3`), `tracing`, `just`
- **Key Entry Points**: `Cargo.toml`, `bins/api/src/main.rs`, `justfile`, `AGENTS.md`
- **Index**: [[_index|Project Index]]
- **Activity Log**: [[_log|Activity Log]]

## Scope & Boundaries

- **Owns**: Core DAM web backend API, domain models, metadata/asset workflows, and storage integrations.
- **External Dependencies**: PostgreSQL (relational metadata/search), S3-compatible object storage (MinIO in local dev, AWS S3 / R2 in prod).
- **Isolation Note**: Keep all wikilinks inside `projects/lumora-dam/` or `shared/`.

## Current Goals & Active Focus

- [x] Initialize Rust Edition 2024 backend scaffold with agent-friendly lint, format, and `just` guardrails
- [x] Decide core backend stack ([[architecture/adr/001_backend_stack|ADR-001]])
- [x] Build walking skeleton (Docker Compose, config, tracing, `/health` & `/ready`, graceful shutdown)
- [x] Establish observability, Scalar OpenAPI + naming enforcement, testing harness, DB migrations/domain primitives, and GitHub Actions CI/CD ([[architecture/adr/002_observability_and_http_hardening|ADR-002]]–[[architecture/adr/006_cicd_and_supply_chain|ADR-006]])
- [x] Decide architectural style: Pragmatic Rust DDD + Ports & Adapters ([[architecture/adr/007_pragmatic_ddd_architecture|ADR-007]])
- [x] Design and implement foundation database layer, bulk persistence helpers, and schema contract tests ([[architecture/adr/008_database_foundation_layer|ADR-008]])
- [x] Implement standalone Transactional Outbox & workflow-agnostic entity change events foundation ([[architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009]])
- [x] Implement first DAM vertical slice (`assets`) with nullable outbox `entity_version` ([[specs/002_asset_entity_vertical_slice|Spec 002]])
- [x] Migrate to Multi-Crate Hexagonal Cargo Workspace ([[architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010]])
- [ ] Design next vertical slices (`folders`, `worker` / Workflow Engine)
