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
  - ADR-007
sources: []
---

# ADR-007: Pragmatic Rust DDD & Ports-and-Adapters Architecture

## Context

With foundational infrastructure (`ADR-001`–`ADR-006`) complete, `lumora-dam` is moving into core Digital Asset Management features (`assets`, `uploads`, `folders`, `tags`, `collections`, `renditions`). Without an explicit architectural style, business invariants (e.g., valid asset upload state transitions, folder hierarchy rules, size/MIME constraints) tend to leak into Axum handlers or SQL queries. Conversely, strict Java-style DDD with zero shared derives across every layer creates heavy mapping boilerplate in Rust.

## Decision

Adopt **Pragmatic Rust Domain-Driven Design (DDD)** paired with **Ports & Adapters (Hexagonal Architecture)**:

1. **Vertical Domain Modules**:
   - Group business capabilities by bounded domain context (e.g., `assets`, `folders`, `tags`, `collections`) rather than global horizontal `controllers/` + `models/` + `repositories/` folders.
   - Keep shared foundational primitives (`define_entity_id!`, `Timestamp`, `Page<T>`, `DomainError`) in `src/domain/`.
2. **Dependency Direction (`http` / `infra` → `application` → `domain`)**:
   - **Domain**: Aggregates, entities, value objects, state transitions (e.g., `Asset::complete_upload()`), invariants, and port traits (repositories, storage). Must never depend on `axum`, HTTP status codes, concrete `sqlx` queries, or `aws-sdk-s3`.
   - **Application (Use Cases / Services)**: Orchestrates domain aggregates and port traits (repositories, `ObjectStorage`) to execute use cases and manage transaction boundaries.
   - **Infrastructure (Adapters)**: Concrete `sqlx` PostgreSQL repositories and `aws-sdk-s3` storage implementations fulfilling domain port traits.
   - **HTTP (Presentation)**: Thin Axum handlers, OpenAPI annotations, request/response DTOs, and mapping `DomainError` → RFC 9457 `ApiError`.
3. **Pragmatic Rust Ergonomics**:
   - Foundational value objects and typed IDs (`src/domain/`) may derive lightweight traits (`serde`, `sqlx::Type`, `utoipa::ToSchema`) directly to avoid duplicating every newtype three times.
   - Keep HTTP request/response DTOs distinct from domain aggregates and DB row structs so API wire contracts (enforced by `tests/openapi_contract.rs`) can evolve independently of storage schemas.
   - Skip premature CQRS, Event Sourcing, or generic ORM/repository abstractions; write explicit domain-specific repository methods verified with `#[sqlx::test]`.

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| Strict Pure DDD (zero `serde`/`sqlx`/`utoipa` in `domain/`) | Maximum theoretical decoupling of domain crate | Significant repetitive newtype/mapper boilerplate on every field change | Pragmatic derives on value objects keep domain invariants pure without fighting Rust ergonomics |
| Simple Layered CRUD (`handlers` → `sqlx` directly) | Minimal upfront structure | Business rules and state transitions scatter across handlers and SQL queries; hard to unit test | DAM lifecycles (presigned uploads, versions, folders, permissions) benefit strongly from explicit domain boundaries |

## Consequences

- **Positive**: Business invariants live in pure, unit-testable Rust types and methods; HTTP handlers stay thin; Postgres and S3 adapters remain swappable and testable with fakes.
- **Trade-offs / Risks**: Contributors must respect the layer direction (`domain` never imports `http` or concrete `aws_sdk_s3` / SQL query code), enforced via code review and `AGENTS.md`.

## Related

- [[../../_index|Project Index]]
- [[../../_project|Project Manifest]]
- [[001_backend_stack|ADR-001: Backend Stack Selection]]
- [[005_database_workflow_and_domain_primitives|ADR-005: Database Workflow & Domain Primitives]]
