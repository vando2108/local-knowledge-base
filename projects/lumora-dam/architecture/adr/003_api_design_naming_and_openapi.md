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
  - ADR-003
sources: []
---

# ADR-003: API Design, Naming Conventions & Scalar OpenAPI Documentation

## Context

`lumora-dam` needs a consistent, industry-standard REST API contract for frontend clients, third-party integrations, and AI agents, alongside always-in-sync interactive API documentation. Relying solely on informal guidelines leads to drift across endpoints as features grow.

## Decision

1. **OpenAPI 3.1 + Scalar UI (`src/http/openapi.rs`)**:
   - Adopt `utoipa` + `utoipa-axum` (`OpenApiRouter`) + `utoipa-scalar` so routes and OpenAPI schemas are registered together and cannot drift.
   - Serve Scalar interactive docs at `GET /docs` and raw machine-readable OpenAPI JSON at `GET /openapi.json` (toggleable via `API_DOCS_ENABLED`).
2. **REST API Naming Conventions** (synthesized from Google AIP, Zalando RESTful API Guidelines, Microsoft REST API Guidelines, and RFC 9457):
   - **Probes vs Versioned API**: Operational endpoints live at root (`/health`, `/ready`, `/metrics`, `/docs`, `/openapi.json`); all business endpoints live under `/api/v1/...`.
   - **Paths**: Plural nouns, lowercase `kebab-case`, no trailing slashes, never CRUD verb prefixes (e.g., `/api/v1/asset-versions`, never `/api/v1/get-assets`).
   - **Path & Query Parameters**: Lowercase `snake_case` (e.g., `/api/v1/assets/{asset_id}`, `?limit=25&cursor=...&sort=-created_at`).
   - **Non-CRUD Domain Actions**: Use `POST /api/v1/<resources>/{id}/<action>` (e.g., `POST /api/v1/upload-sessions/{session_id}/complete`) rather than Google AIP `:action` colon syntax to stay clean with Axum's `matchit` router.
   - **JSON Payloads**: `camelCase` via `#[serde(rename_all = "camelCase")]`, UTC RFC 3339 timestamps, and `[]` for empty arrays.
   - **Operations**: Every route declares a `camelCase` `operation_id`, at least one `tag`, and a non-empty `summary`.
3. **Standardized Errors — RFC 9457 Problem Details (`src/error.rs`)**:
   - All API errors return `application/problem+json` via `ProblemDetails` (`type`, `title`, `status`, `detail`, optional `instance`, machine-readable `code`, optional `requestId`, optional `errors` field list).
4. **Automated Enforcement (`tests/openapi_contract.rs` & `AGENTS.md`)**:
   - Codify the naming rules in `AGENTS.md` and enforce them programmatically in `tests/openapi_contract.rs`, which inspects the generated OpenAPI JSON on every `just ci` / GitHub Actions run and fails the build on any violation.

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| Swagger UI (`utoipa-swagger-ui`) | Familiar legacy UI | Older UX compared to Scalar | User selected Scalar (`utoipa-scalar`) for modern UI and clean OpenAPI 3.1 support |
| `aide` | Type-based OpenAPI without proc-macro attributes | Smaller ecosystem adoption and more boilerplate for custom extractors | `utoipa` + `utoipa-axum` has first-class Axum 0.8 + Scalar integration |
| Custom error JSON envelope | Slightly shorter payloads | Non-standard across HTTP clients and tools | RFC 9457 (`application/problem+json`) is the IETF standard and supports typed extensions (`code`, `requestId`, `errors`) |

## Consequences

- **Positive**: Naming conventions are enforced mechanically in CI rather than relying on code review alone; `/openapi.json` enables typed frontend SDK generation and AI/MCP tooling.
- **Trade-offs / Risks**: Every handler and DTO requires `#[utoipa::path]` / `#[derive(ToSchema)]` annotations, adding minor compile-time macro work.

## Related

- [[../../_index|Project Index]]
- [[002_observability_and_http_hardening|ADR-002: Observability, Structured Logging & HTTP Hardening]]
- [[004_testing_strategy|ADR-004: Testing Strategy & Harness]]
