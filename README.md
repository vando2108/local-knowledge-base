# Local Knowledge Base (Obsidian + Antigravity)

A zero-dependency, Obsidian-native local knowledge base designed for **human readability + AI agent memory**, with strict isolation between local projects.

## Opening in Obsidian

1. Open **Obsidian** → **Open folder as vault**.
2. Select `/Users/kdimo2108/Workspace/local-knowledge-base`.
3. Open `Home.md` as your starting dashboard.

Obsidian settings in `.obsidian/` are preconfigured with:
- **Relative wikilinks** (`newLinkFormat: "relative"`) so duplicate filenames across projects (e.g. `_index.md`, `overview.md`) never collide.
- **Core Templates plugin** pointed at `_templates/`.
- **Color-coded Graph View** separating `shared/` notes and note types (`#type/adr`, `#type/debugging`, `#type/wiki`, `#type/spec`).

## Vault Layout

```text
local-knowledge-base/
├── Home.md                         # Vault dashboard & project directory
├── AGENTS.md                       # Canonical schema & rules for AI agents
├── README.md                       # This guide
├── _meta/
│   └── projects-registry.md        # Maps local repo paths -> projects/<slug>/
├── _templates/                     # Obsidian & AI note templates
│   ├── project-scaffold/           # Blueprint for initializing a new project
│   ├── adr.md
│   ├── architecture.md
│   ├── debugging.md
│   ├── runbook.md
│   ├── spec.md
│   ├── session-summary.md
│   ├── wiki-page.md
│   ├── raw-source.md
│   └── shared-pattern.md
├── shared/                         # Reusable cross-project knowledge only
│   ├── _index.md                   # Shared Map of Content (MOC)
│   ├── patterns/                   # Reusable architectural/coding patterns
│   ├── snippets/                   # Reusable commands, configs, queries
│   └── tools/                      # Tooling & workflow guides
└── projects/                       # Strictly isolated per-project workspaces
    └── <project-slug>/
        ├── _project.md             # Project manifest (repo path, stack, goals)
        ├── _index.md               # Project Map of Content (agent entry point)
        ├── _log.md                 # Append-only chronological activity log
        ├── architecture/           # System design, codebase maps, and adr/
        │   └── adr/
        ├── debugging/              # Bug postmortems, gotchas, and runbooks/
        │   └── runbooks/
        ├── specs/                  # Feature specs, decisions, and sessions/
        │   └── sessions/
        ├── raw/                    # Immutable external docs/notes (LLM Wiki input)
        └── wiki/                   # Agent-compiled, interlinked synthesis pages
```

## Project Isolation & Ordering Rules

1. **Folder boundary**: Every project lives exclusively under `projects/<project-slug>/`.
2. **Sequential file ordering**: Every memory file inside a project subfolder uses a permanent, per-folder zero-padded sequence prefix: `NNN_<short_topic>.md` (e.g., `001_init_project.md`, `002_auth_flow.md`). Files are never renumbered so Obsidian's File Explorer order never shifts when new memories are added.
3. **No cross-project links**: Notes in `projects/A/` never link to `projects/B/`. Reusable insights are generalized and promoted to `shared/`.
4. **Frontmatter & tag namespacing**: Every note declares `project: <project-slug>` (or `shared`) and uses `#proj/<project-slug>` + `#type/<kind>` + `#status/<state>`.
5. **Scoped agent retrieval**: Antigravity resolves your active project via `_meta/projects-registry.md` and restricts searches and reads strictly to `projects/<project-slug>/` (+ `shared/` when needed).

## How to Use with Antigravity

The `local-knowledge-base` Antigravity skill is installed at:
- `/Users/kdimo2108/Workspace/local-knowledge-base/.agents/skills/local-knowledge-base/SKILL.md`
- `/Users/kdimo2108/Workspace/.agents/skills/local-knowledge-base/SKILL.md`

To make the skill available even when opening a standalone git repository outside `/Users/kdimo2108/Workspace`, symlink it into your global Antigravity skills folder:

```bash
mkdir -p ~/.agents/skills
ln -s /Users/kdimo2108/Workspace/local-knowledge-base/.agents/skills/local-knowledge-base ~/.agents/skills/local-knowledge-base
```

### Example Prompts

- *"Initialize a knowledge base project for this repo."*
- *"Check the knowledge base for how auth works in this project before making changes."*
- *"Save an ADR for why we chose Postgres over SQLite in this project."*
- *"Log this debugging issue and fix to the project knowledge base."*
- *"Ingest this API doc / article into the project's `raw/` folder and synthesize it into `wiki/`."*
- *"Write a session summary for what we finished today."*
- *"Lint the current project's knowledge base for broken links, orphans, or stale index entries."*
