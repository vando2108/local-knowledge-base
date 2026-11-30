---
name: local-knowledge-base
description: >-
  Read, search, capture, synthesize, and maintain project-isolated engineering
  knowledge in the Obsidian vault at /Users/kdimo2108/Workspace/local-knowledge-base.
  Use this skill whenever the user asks to recall past project context, ADRs,
  architecture, debugging lessons, specs, or wiki notes; save a decision,
  postmortem, runbook, spec, or session summary; ingest external docs/research
  into raw/ and wiki/ (LLM Wiki); initialize a new project in the knowledge base;
  promote a reusable pattern to shared/; or lint/audit the vault.
---

# Local Knowledge Base (Obsidian Vault)

Vault root: `/Users/kdimo2108/Workspace/local-knowledge-base`

## Non-Negotiable Project Isolation Rules

1. **Resolve the active project first**:
   - Read `/Users/kdimo2108/Workspace/local-knowledge-base/_meta/projects-registry.md`.
   - Match the current repository / working directory (or user-named project) to its `<project-slug>`.
   - If no project matches, **stop and ask the user** whether to initialize a new project (`projects/<slug>/`) or which existing `<project-slug>` to use.
2. **Enforce strict project boundaries**:
   - Scope all reads, edits, and `rg` searches strictly to `projects/<project-slug>/` (and `shared/` only for project-agnostic patterns/snippets/tools).
   - **Never** read, search, cite, or edit another `projects/<other-slug>/` unless the user explicitly requests a cross-project comparison.
   - **Never** create wikilinks between two different projects (`projects/A` <-> `projects/B`). Generalize reusable knowledge into `shared/` instead.
3. **Never modify `raw/` sources**:
   - `projects/<slug>/raw/` is append-only/immutable. Synthesize and update interpretations in `projects/<slug>/wiki/`.
4. **Keep project control files in sync**:
   - Every create, rename, deprecation, or major update inside `projects/<slug>/` MUST update `projects/<slug>/_index.md` and prepend a dated entry in `projects/<slug>/_log.md`.

## Vault Structure & Note Placement

| Knowledge Type | Target Directory | Template | Filename Pattern |
| :--- | :--- | :--- | :--- |
| Project manifest / MOC / log | `projects/<slug>/` | `_templates/project-scaffold/*` | `_project.md`, `_index.md`, `_log.md` |
| System design / codebase map | `projects/<slug>/architecture/` | `_templates/architecture.md` | `NNN_<topic>.md` |
| Architecture Decision Record | `projects/<slug>/architecture/adr/` | `_templates/adr.md` | `NNN_<short_title>.md` |
| Debugging postmortem / gotcha | `projects/<slug>/debugging/` | `_templates/debugging.md` | `NNN_<symptom>.md` |
| Operational / fix runbook | `projects/<slug>/debugging/runbooks/` | `_templates/runbook.md` | `NNN_<procedure>.md` |
| Feature spec / proposal | `projects/<slug>/specs/` | `_templates/spec.md` | `NNN_<feature>.md` |
| Session summary / handoff | `projects/<slug>/specs/sessions/` | `_templates/session-summary.md` | `NNN_<topic>.md` |
| Raw research / doc capture | `projects/<slug>/raw/` | `_templates/raw-source.md` | `NNN_<source_slug>.md` |
| Compiled LLM Wiki page | `projects/<slug>/wiki/` | `_templates/wiki-page.md` | `NNN_<concept>.md` |
| Cross-project reusable note | `shared/<patterns\|tools\|snippets>/` | `_templates/shared-pattern.md` | `<topic>.md` |

> **Sequential Naming Rule**: In every project memory subfolder, scan existing `NNN_*.md` files, assign the next zero-padded number (`001_`, `002_`, ...) in lowercase `snake_case`, and **never renumber** existing files so Obsidian's file order stays permanently stable.

## Fast Retrieval Protocol (Read Before Search)

1. Read `projects/<slug>/_project.md` and `projects/<slug>/_index.md`.
2. Open only the 2–5 notes relevant to the task.
3. If needed, run a project-scoped ripgrep search:
   `rg -n -- '<pattern>' /Users/kdimo2108/Workspace/local-knowledge-base/projects/<slug>`
4. Check `shared/_index.md` only for cross-project patterns, tools, or snippets.

## Core Workflows

Read [workflows.md](./references/workflows.md) for the exact step-by-step procedures for:
- **Init Project** — scaffold `projects/<slug>/`, register in `_meta/projects-registry.md`, link in `Home.md`.
- **Query / Recall** — locate and synthesize existing project memory with citations.
- **Capture Note** — create/update architecture, ADR, debugging, runbook, spec, or session notes.
- **Ingest Raw -> Wiki (LLM Wiki)** — save immutable source to `raw/`, compile/update interlinked `wiki/` pages.
- **Promote to Shared** — strip project specifics, publish under `shared/`, link back from project notes.
- **Lint & Health Check** — detect broken links, orphans, cross-project leaks, missing frontmatter, and stale indexes.

## Post-Write Validation Checklist

Before finishing any write operation in the vault, verify:
- [ ] New project memory filename follows per-folder sequential `NNN_<snake_case>.md` (`max + 1`, no duplicate prefix, no renumbering of existing files).
- [ ] YAML frontmatter has valid `project`, `type`, `status`, `created`, `updated`, and `tags` (`proj/<slug>`, `type/<type>`, `status/<status>`).
- [ ] All wikilinks use relative paths inside `projects/<slug>/` (or `../../shared/...`) and contain zero links to other projects.
- [ ] `projects/<slug>/_index.md` lists the note with a crisp one-line summary.
- [ ] `projects/<slug>/_log.md` has a new dated entry at the top of `## Entries`.
