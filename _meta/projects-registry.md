---
project: meta
type: moc
status: active
created: 2026-11-28
updated: 2026-11-28
tags:
  - type/moc
  - status/active
---

# Projects Registry

Maps local workspace directories and aliases to their isolated knowledge base namespace under `projects/<project-slug>/`.

> [!important] For AI Agents
> Match the user's current repository/working directory against **Local Repo Path(s)** below to determine the active `project-slug`. Never guess across projects—if no row matches, ask the user before initializing a new project folder.

| Project Slug | Local Repo Path(s) | Aliases | Status | Vault Index |
| :--- | :--- | :--- | :--- | :--- |
| `local-knowledge-base` | `/Users/kdimo2108/Workspace/local-knowledge-base` | `kb`, `obsidian-kb`, `vault` | `active` | [[projects/local-knowledge-base/_index\|Index]] |
| `lumora-dam` | `/Users/kdimo2108/Workspace/PersonalProjects/lumora-dam` | `lumora`, `dam` | `active` | [[projects/lumora-dam/_index\|Index]] |

## Registration Rules

1. **Slug format**: lowercase `kebab-case` (e.g., `docs-explorer`, `crypto-portfolio-review`, `my-java-app`).
2. **One slug per logical project**: If a project spans multiple repos (e.g., frontend + backend), list all repo paths separated by `; ` in **Local Repo Path(s)**.
3. **Status values**: `active`, `paused`, `archived`.
