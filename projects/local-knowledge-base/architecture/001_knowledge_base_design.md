---
project: local-knowledge-base
type: architecture
status: active
created: 2026-11-28
updated: 2026-11-28
tags:
  - proj/local-knowledge-base
  - type/architecture
  - status/active
aliases:
  - Vault Architecture
  - Knowledge Base Design
sources: []
---

# 001: Knowledge Base Design

## Purpose & Boundaries

Defines the architecture of this Obsidian-based, zero-dependency local knowledge base built for both human navigation and AI coding agents (Antigravity, Claude Code, Codex) working across multiple local projects.

- **In scope**: Single-vault multi-project isolation, fast non-RAG retrieval, permanent sequential file ordering, LLM Wiki ingestion (`raw/` -> `wiki/`), and cross-agent discovery rules.
- **Out of scope**: Custom databases, vector stores, or MCP servers (pure Markdown + `rg` + Obsidian native features only).

## High-Level Architecture

```mermaid
flowchart TD
  Global["Global Agent Rules\n~/.gemini/GEMINI.md\n~/.claude/CLAUDE.md\n~/.codex/AGENTS.md"] --> Registry["_meta/projects-registry.md\n(Repo Path -> project-slug)"]
  Registry --> Project["projects/<slug>/\n(_project.md, _index.md, _log.md)"]
  Project --> Arch["architecture/ & adr/"]
  Project --> Debug["debugging/ & runbooks/"]
  Project --> Specs["specs/ & sessions/"]
  Project --> Wiki["raw/ (immutable) -> wiki/"]
  Project -. "project-agnostic patterns only" .-> Shared["shared/\n(patterns, snippets, tools)"]
```

## Core Design Decisions

1. **Single Vault, Strict Project Isolation**
   - One Obsidian vault at `/Users/kdimo2108/Workspace/local-knowledge-base` keeps browsing, templates, and Graph View unified while isolating each project under `projects/<project-slug>/`.
   - Every note carries YAML frontmatter (`project`, `type`, `status`, `created`, `updated`, `tags` with `proj/<slug>`, `type/<type>`, `status/<status>`).
   - Cross-project links (`projects/A` <-> `projects/B`) are prohibited. Reusable insights are generalized (stripped of project-specific details) and promoted to `shared/`.

2. **Collision-Free Relative Links**
   - `.obsidian/app.json` configures `"newLinkFormat": "relative"` with wikilinks (`useMarkdownLinks: false`) so identical filenames across projects (e.g., `_index.md`, `001_init_project.md`) never collide.

3. **Permanent Sequential File Ordering**
   - Every project memory file inside a subfolder uses a per-folder, zero-padded 3-digit prefix in lowercase `snake_case`: `NNN_<short_topic>.md` (e.g., `001_knowledge_base_design.md`).
   - Existing files are **never renumbered** when older notes are archived or deleted, so Obsidian's File Explorer order stays permanently stable for humans and existing links never churn.
   - Control files (`_project.md`, `_index.md`, `_log.md`) remain pinned at the project root; dates live in YAML frontmatter.

4. **Control Plane for Fast Agent Retrieval (No RAG)**
   - Agents read `projects/<slug>/_project.md` and `projects/<slug>/_index.md` first to pick only the 2–5 relevant notes, falling back to project-scoped `rg` strictly inside `projects/<slug>/`.
   - Every write updates `_index.md` and prepends a dated entry to `_log.md`.

5. **Four Knowledge Tracks + Immutable `raw/`**
   - `architecture/` & `architecture/adr/` — system design, codebase maps, ADRs.
   - `debugging/` & `debugging/runbooks/` — bug postmortems, gotchas, operational guides.
   - `specs/` & `specs/sessions/` — feature specs, decisions, session summaries.
   - `raw/` & `wiki/` — LLM Wiki pattern where `raw/` stores immutable source material and `wiki/` stores agent-synthesized, interlinked pages.

6. **Multi-Agent Integration**
   - **Canonical vault rules**: `AGENTS.md` (always loaded when working inside the vault).
   - **Reusable skill**: `.agents/skills/local-knowledge-base/SKILL.md` + `references/workflows.md`, symlinked at `/Users/kdimo2108/Workspace/.agents/skills/local-knowledge-base`.
   - **Global instructions**: Synced across `~/.gemini/GEMINI.md`, `~/.claude/CLAUDE.md`, and `~/.codex/AGENTS.md` so agents operating in any local repo automatically resolve and isolate the active project's notes.

## Codebase Map (Vault Files)

| Path | Responsibility |
| :--- | :--- |
| `Home.md` | Vault landing page & active project directory |
| `AGENTS.md` | Canonical schema, isolation rules, frontmatter & naming contract |
| `README.md` | Human setup and usage guide |
| `_meta/projects-registry.md` | Lookup table mapping local repo paths -> `<project-slug>` |
| `_templates/` | 12 reusable Obsidian & AI note templates |
| `.obsidian/` | Relative links, Templates folder, and color-coded Graph View config |
| `.agents/skills/local-knowledge-base/` | Step-by-step agent skill (`SKILL.md` + `references/workflows.md`) |
| `shared/` | Cross-project reusable patterns, snippets, and tools |
| `projects/<slug>/` | Strictly isolated per-project memory namespaces |

## Key Invariants & Contracts

- Always resolve `<project-slug>` via `_meta/projects-registry.md` before reading or writing project notes; never guess or bleed across projects.
- Never modify or delete existing files in `raw/`.
- Always assign `max + 1` for new `NNN_<topic>.md` files per folder and never renumber existing files.
- Keep `_index.md` and `_log.md` synchronized on every note creation, update, or deprecation.

## Related

- [[../_project|Project Manifest]]
- [[../_index|Project Index]]
- [[../_log|Activity Log]]
- [[../../../shared/_index|Shared Knowledge Index]]
