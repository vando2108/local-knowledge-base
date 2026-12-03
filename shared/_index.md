---
project: shared
type: moc
status: active
created: 2026-11-28
updated: 2026-12-03
tags:
  - shared
  - type/moc
  - status/active
---

# Shared Knowledge Index

Cross-project patterns, tooling guides, and reusable snippets.

> [!warning] Hygiene Rule
> Everything in `shared/` must be **project-agnostic**. Never include project secrets, private business logic, or project-specific file paths here. Projects may link *into* `shared/`, and `shared/` never links back into any `projects/<slug>/`.

## Patterns (`shared/patterns/`)

Reusable architectural, testing, and engineering patterns.

- *(None yet — promote recurring project insights here)*

## Tools (`shared/tools/`)

Setup guides, CLI tips, and workflows used across projects.

- [[tools/antigravity-default-dark|Antigravity Default Dark in Pi, Ghostty, and Neovim]] — Matching palette, config paths, and reload steps; explains why Pi inherits the terminal background.

## Snippets (`shared/snippets/`)

Reusable commands, config templates, and queries.

- *(None yet)*
