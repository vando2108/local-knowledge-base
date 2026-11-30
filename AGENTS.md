# AGENTS.md — Local Knowledge Base Schema & Operating Rules

This vault (`/Users/kdimo2108/Workspace/local-knowledge-base`) is an Obsidian-based local knowledge base shared by humans and Antigravity AI agents across multiple local projects.

## 1. Non-Negotiable Isolation Rules

1. **Resolve the active project first**: Before reading, searching, or writing project knowledge, inspect `_meta/projects-registry.md` to map the active workspace/repository path to its `<project-slug>`. If the project is not registered, ask the user whether to initialize it or which existing slug to use.
2. **Never bleed across projects**:
   - When working on `<project-slug>`, restrict all reads and `rg` searches to `projects/<project-slug>/` and (only when looking for reusable patterns) `shared/`.
   - **Never** read, cite, or edit files inside another `projects/<other-slug>/` unless the user explicitly asks to cross-reference that project.
   - **Never** create wikilinks between two different projects (`projects/A` <-> `projects/B`). If an insight is reusable across projects, generalize it (strip project-specific details) and store it in `shared/`, then link to `shared/` from each project.
3. **Preserve `raw/` immutability**: Files inside `projects/<slug>/raw/` are immutable source material (clipped docs, research notes, logs, excerpts). Agents may add new raw files, but must never rewrite or delete existing `raw/` content. Synthesize and evolve knowledge in `wiki/` instead.
4. **Keep `_index.md` and `_log.md` in sync**: Every time you create, rename, deprecate, or substantially update a note inside `projects/<slug>/`, update `projects/<slug>/_index.md` and append a dated entry to `projects/<slug>/_log.md`.

## 2. Directory Structure per Project

Every project under `projects/<project-slug>/` follows this layout:

```text
projects/<project-slug>/
├── _project.md             # Manifest: repo path(s), stack, boundaries, goals
├── _index.md               # Map of Content (read this FIRST on every query)
├── _log.md                 # Append-only chronological changelog
├── architecture/           # System design, codebase maps (001_..., 002_...)
│   └── adr/                # Numbered ADRs (001_..., 002_...)
├── debugging/              # Postmortems, tricky bugs, gotchas (001_..., 002_...)
│   └── runbooks/           # Step-by-step operational guides (001_..., 002_...)
├── specs/                  # Feature specs, proposals, decisions (001_..., 002_...)
│   └── sessions/           # Session summaries (001_..., 002_...)
├── raw/                    # Immutable external docs, research (001_..., 002_...)
└── wiki/                   # Agent-compiled synthesis pages (001_..., 002_...)
```

## 3. Frontmatter Contract

Every Markdown note (except `README.md` and `AGENTS.md`) MUST begin with YAML frontmatter:

```yaml
---
project: <project-slug | shared | meta>
type: <moc | project | log | architecture | adr | debugging | runbook | spec | session | wiki | raw | pattern>
status: <active | draft | accepted | superseded | resolved | archived>
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags:
  - proj/<project-slug> # omit for shared/meta; use shared for shared/
  - type/<type>
  - status/<status>
aliases: []
sources: [] # optional: relative paths or URLs backing this note
---
```

## 4. Naming & Linking Conventions

- **Project Memory Filenames (Sequential)**: Every memory file inside `projects/<slug>/` subfolders MUST use a per-folder, zero-padded 3-digit sequence prefix with lowercase `snake_case`: `NNN_<short_topic>.md` (e.g., `001_init_project.md`, `002_auth_token_flow.md`).
  - Before creating a new file in a folder, inspect existing `NNN_*.md` files in that folder and use `max + 1` (starting at `001_`; expand to 4 digits after `999_`).
  - **Never renumber existing files** when archiving, superseding, or deleting older notes—sequence IDs are permanent so file explorer order stays stable and links never break.
  - Project control files stay `_project.md`, `_index.md`, and `_log.md`.
  - Dates live in YAML frontmatter (`created`, `updated`) and titles rather than filename prefixes.
- **Shared Filenames**: Notes in `shared/` use descriptive lowercase `kebab-case.md` (or `snake_case.md`).
- **Wikilinks**: Use Obsidian wikilinks with relative paths from the current note (or full vault-relative path with display alias when linking into `shared/`, e.g. `[[shared/patterns/retry-backoff|Retry with Backoff]]`) so duplicate basenames across projects never collide.
- **Line-level code references**: When referring to codebase files in a project note, use relative paths from the repo root (e.g., `` `src/auth/token.ts` ``) rather than fragile line numbers unless quoting a specific historical bug.

## 5. Fast Retrieval Protocol (No RAG Required)

Because this vault is pure Markdown with zero code dependencies, keep context usage lean:

1. Read `projects/<slug>/_project.md` and `projects/<slug>/_index.md` first.
2. Pick only the 2–5 most relevant notes listed in `_index.md` and read them.
3. If needed, run a narrow `rg` search strictly inside `projects/<slug>/` (e.g., `rg -n -- 'keyword' /Users/kdimo2108/Workspace/local-knowledge-base/projects/<slug>`).
4. Check `shared/_index.md` only if the question involves general patterns, snippets, or tools.

## 6. Core Operations

Detailed step-by-step procedures live in the Antigravity skill:
`.agents/skills/local-knowledge-base/SKILL.md`

- **Init Project**: Scaffold `projects/<slug>/` from `_templates/project-scaffold/`, register repo path in `_meta/projects-registry.md`, and link from `Home.md`.
- **Query**: Read `_index.md` -> targeted reads -> scoped `rg` -> cite vault notes.
- **Capture**: Create note using the matching `_templates/*.md` template -> link related notes -> update `_index.md` and `_log.md`.
- **Ingest (LLM Wiki)**: Save raw source in `raw/` -> synthesize or update atomic pages in `wiki/` with `sources` and backlinks -> update `_index.md` and `_log.md`.
- **Promote to Shared**: Extract project-agnostic lesson into `shared/` -> update `shared/_index.md` -> replace duplicated explanation in project note with link to `shared/`.
- **Lint**: Check for broken wikilinks, orphan notes not listed in `_index.md`, cross-project link leaks, missing frontmatter, and superseded decisions.
