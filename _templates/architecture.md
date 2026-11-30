---
project: <project-slug>
type: architecture
status: active
created: {{date}}
updated: {{date}}
tags:
  - proj/<project-slug>
  - type/architecture
  - status/active
aliases: []
sources: []
---

# {{title}}

## Purpose & Boundaries

What subsystem or capability does this cover, and what is explicitly out of scope?

## High-Level Flow

```mermaid
flowchart LR
  A[Input] --> B[Component] --> C[Output]
```

## Codebase Map

| Path | Responsibility | Notes |
| :--- | :--- | :--- |
| `src/...` | | |

## Key Invariants & Contracts

- *(Rules that must remain true across changes)*

## Related

- [[../_index|Project Index]]
