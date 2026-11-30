---
project: local-knowledge-base
type: project
status: active
created: 2026-11-28
updated: 2026-11-28
tags:
  - proj/local-knowledge-base
  - type/project
  - status/active
---

# Local Knowledge Base

> Pure-Markdown, Obsidian-based local knowledge base providing isolated long-term memory for AI coding agents across local projects.

## Quick Metadata

- **Slug**: `local-knowledge-base`
- **Local Repo Path(s)**: `/Users/kdimo2108/Workspace/local-knowledge-base`
- **Primary Stack**: Obsidian, Markdown, YAML Frontmatter, Antigravity / Claude Code / Codex rules & skills (zero code/runtime dependencies)
- **Key Entry Points**: `Home.md`, `AGENTS.md`, `_meta/projects-registry.md`, `.agents/skills/local-knowledge-base/SKILL.md`
- **Index**: [[_index|Project Index]]
- **Activity Log**: [[_log|Activity Log]]

## Scope & Boundaries

- **Owns**: Vault schema, Obsidian configuration (`.obsidian/`), reusable templates (`_templates/`), project isolation rules, and AI agent integration skills/rules.
- **External Dependencies**: Obsidian desktop app (human UI); Antigravity, Claude Code, and Codex global rules (`~/.gemini/GEMINI.md`, `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`).
- **Isolation Note**: Keep all wikilinks inside `projects/local-knowledge-base/` or `shared/`.

## Current Goals & Active Focus

- [x] Establish single-vault multi-project architecture with strict isolation and sequential `NNN_<topic>.md` filenames.
- [x] Wire vault skill and global rules for Antigravity, Claude Code, and Codex.
- [ ] Onboard active engineering projects from `/Users/kdimo2108/Workspace` as needed.
