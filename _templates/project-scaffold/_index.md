---
project: <project-slug>
type: moc
status: active
created: {{date}}
updated: {{date}}
tags:
  - proj/<project-slug>
  - type/moc
  - status/active
---

# <Project Name> — Index

> [!info] Agent Entry Point
> Read [[_project|Project Manifest]] and this index first before searching or opening individual notes. Keep one-line descriptions crisp and up to date.

- **Manifest**: [[_project|Project Manifest]]
- **Chronological Log**: [[_log|Activity Log]]

## Architecture & ADRs (`architecture/`)

### System Design & Codebase Maps
- *(Add links like `- [[architecture/001_system_overview|System Overview]] — High-level component boundaries and data flow.`)*

### Architecture Decision Records (`architecture/adr/`)
- *(Add links like `- [[architecture/adr/001_database_choice|ADR-001: Database Choice]] — Accepted; why we chose X over Y.`)*

## Debugging & Runbooks (`debugging/`)

### Postmortems & Gotchas
- *(Add links like `- [[debugging/001_token_refresh_race|Token Refresh Race]] — Root cause and fix for concurrent 401 refreshes.`)*

### Runbooks (`debugging/runbooks/`)
- *(Add links like `- [[debugging/runbooks/001_local_dev_reset|Local Dev Reset]] — Resetting local DB and seed data.`)*

## Specs & Sessions (`specs/`)

### Feature Specs & Proposals
- *(Add links like `- [[specs/001_billing_webhooks|Billing Webhooks Spec]] — Event contract and idempotency plan.`)*

### Session Summaries (`specs/sessions/`)
- *(Add links like `- [[specs/sessions/001_init_project|001 Init Project]] — Bootstrapped project scaffold.`)*

## LLM Wiki (`wiki/` & `raw/`)

### Compiled Wiki Pages (`wiki/`)
- *(Agent-synthesized concepts, domain entities, and comparisons backed by `raw/` sources.)*

### Raw Sources (`raw/` — immutable)
- *(Original articles, API doc captures, transcripts, and excerpts ingested into `wiki/`.)*

## Related Shared Patterns

- [[../../shared/_index|Shared Knowledge Index]]
