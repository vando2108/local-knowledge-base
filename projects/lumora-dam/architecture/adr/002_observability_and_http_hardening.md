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
  - ADR-002
sources: []
---

# ADR-002: Observability, Structured Logging & HTTP Hardening

## Context

The initial walking skeleton installed `tracing` with a hardcoded `.compact()` formatter and minimal middleware (`TraceLayer`, `RequestBodyLimitLayer`, `TimeoutLayer`). Production operation of a Digital Asset Management backend requires machine-parseable logs in production, human-readable logs locally, end-to-end request correlation, secret redaction, panic safety, explicit CORS rules, and low-cardinality HTTP metrics.

## Decision

1. **Structured Logging (`src/telemetry.rs`, `src/config.rs`)**:
   - Keep `tracing` + `tracing-subscriber` with `RUST_LOG` (`EnvFilter`) and make output format env-configurable via `LOG_FORMAT` (`compact` default for dev, `pretty` for verbose local debugging, `json` with `flatten_event(true)` and `with_current_span(true)` for production log aggregators).
   - Keep `tracing_subscriber::registry()` layered so OpenTelemetry (`tracing-opentelemetry` / OTLP) can be attached later without refactoring call sites.
2. **HTTP Middleware Hardening (`src/http/middleware.rs`, `src/http/mod.rs`)**:
   - Apply `tower-http` middleware in strict outer-to-inner order:
     1. `SetRequestIdLayer` (`MakeRequestUuidV7`) + `PropagateRequestIdLayer` on `x-request-id`.
     2. `SetSensitiveRequestHeadersLayer` (`Authorization`, `Cookie`, `x-api-key`) + `SetSensitiveResponseHeadersLayer` (`Set-Cookie`) before trace logging.
     3. `TraceLayer` binding `request_id`, HTTP method, and Axum `MatchedPath` into `http_request` spans.
     4. `CatchPanicLayer::custom(panic_response)` converting unexpected panics into safe RFC 9457 `500` responses.
     5. `CorsLayer` driven by explicit `CORS_ALLOWED_ORIGINS` allow-list.
     6. `CompressionLayer` (gzip), `RequestBodyLimitLayer` (16 MiB), and `TimeoutLayer` (30s).
3. **Prometheus Metrics (`src/http/middleware.rs`, `src/telemetry.rs`)**:
   - Instrument HTTP requests via the `metrics` facade (`http_requests_in_flight`, `http_requests_total`, `http_request_duration_seconds`) using Axum's `MatchedPath` template (never raw dynamic URIs) to avoid cardinality explosion.
   - Serve Prometheus exposition output at `GET /metrics` via `metrics-exporter-prometheus` (`default-features = false`, toggled by `METRICS_ENABLED`).

## Alternatives Considered

| Option | Pros | Cons | Why Not Chosen |
| :--- | :--- | :--- | :--- |
| Full OpenTelemetry SDK now | End-to-end distributed traces immediately | Extra collector infra and heavy dependency footprint before multi-service tracing exists | Layered `tracing_subscriber` keeps OTLP trivial to add later without premature complexity |
| Raw URI path labels in metrics | Simple to read from `Request::uri()` | High-cardinality explosion per asset UUID breaks Prometheus memory | Axum `MatchedPath` keeps label cardinality strictly bounded to route templates |

## Consequences

- **Positive**: Every log line within a request automatically carries `request_id`, sensitive auth headers cannot leak into logs, and `/metrics` works out-of-the-box with Prometheus/Grafana.
- **Trade-offs / Risks**: `/metrics` is served on the main HTTP port and must be restricted to internal scrape networks at ingress/reverse proxy in production (or disabled via `METRICS_ENABLED=false`).

## Related

- [[../../_index|Project Index]]
- [[001_backend_stack|ADR-001: Backend Stack Selection]]
- [[003_api_design_naming_and_openapi|ADR-003: API Design, Naming Conventions & OpenAPI]]
