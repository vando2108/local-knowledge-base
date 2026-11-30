# Local Knowledge Base — Detailed Workflows

Vault root: `/Users/kdimo2108/Workspace/local-knowledge-base`

---

## Workflow 1: Init Project

Use when onboarding a local repo/project into the knowledge base.

1. Confirm `<project-slug>` (lowercase `kebab-case`), display name, local repo path(s), and primary tech stack.
2. Check `_meta/projects-registry.md` to verify `<project-slug>` does not already exist.
3. Create the directory tree under `projects/<project-slug>/`:
   - `architecture/adr/`
   - `debugging/runbooks/`
   - `specs/sessions/`
   - `raw/`
   - `wiki/`
4. Create `_project.md`, `_index.md`, and `_log.md` from `_templates/project-scaffold/`, replacing `<project-slug>`, `<Project Name>`, repo path(s), stack, and `{{date}}` with today's `YYYY-MM-DD`.
5. Add a row to `_meta/projects-registry.md` mapping the local repo path(s) and aliases to `projects/<project-slug>/`.
6. Add a row to `Home.md` under `## Projects` linking to `[[projects/<project-slug>/_index|<Project Name> Index]]`.
7. Confirm isolation: verify every file under `projects/<project-slug>/` has `project: <project-slug>` and `#proj/<project-slug>`.

---

## Workflow 2: Query / Recall

Use before making architectural changes, debugging recurring errors, or answering project-specific questions.

1. Resolve `<project-slug>` from `_meta/projects-registry.md`.
2. Read `projects/<project-slug>/_project.md` and `projects/<project-slug>/_index.md`.
3. Identify the 2–5 most relevant notes from `_index.md` and read them.
4. If the answer isn't obvious from `_index.md`, run a scoped ripgrep query:
   `rg -n -i -- '<term>' /Users/kdimo2108/Workspace/local-knowledge-base/projects/<project-slug>`
5. Optionally check `shared/_index.md` if the topic is a general engineering pattern or tool.
6. Answer the user clearly, citing the exact vault notes (and note when information is stale or missing so it can be captured).

---

## Workflow 3: Capture Knowledge (Architecture, ADR, Debugging, Runbook, Spec, Session)

Use when capturing durable project knowledge during or after work.

1. Resolve `<project-slug>` from `_meta/projects-registry.md`.
2. Read `projects/<project-slug>/_index.md` first to avoid creating duplicates—update an existing note if the topic already exists.
3. Pick the matching template from `_templates/` and target folder, then determine the next per-folder sequence number (`NNN = max_existing + 1`, zero-padded to 3 digits starting at `001`, lowercase `snake_case`, **never renumber existing files**):
   - **ADR**: `architecture/adr/NNN_<short_title>.md` (if superseding an older ADR, update the old ADR's `status: superseded` and link to the new ADR).
   - **Architecture**: `architecture/NNN_<topic>.md`
   - **Debugging**: `debugging/NNN_<symptom>.md`
   - **Runbook**: `debugging/runbooks/NNN_<procedure>.md`
   - **Spec**: `specs/NNN_<feature>.md`
   - **Session Summary**: `specs/sessions/NNN_<topic>.md`
4. Write the note with complete YAML frontmatter, relative wikilinks to related notes inside `projects/<project-slug>/`, and repo-relative file paths (e.g., `` `src/auth/jwt.ts` ``).
5. Update `projects/<project-slug>/_index.md` (add/refresh the link + one-line summary + bump `updated:` date).
6. Prepend a dated entry under `## Entries` in `projects/<project-slug>/_log.md`.

---

## Workflow 4: Ingest Raw Source -> Wiki (LLM Wiki Pattern)

Use when adding external documentation, articles, papers, API specs, meeting notes, or research dumps.

1. Resolve `<project-slug>` from `_meta/projects-registry.md`.
2. Determine the next `NNN_` prefix in `projects/<project-slug>/raw/` and save the raw material verbatim (or structured excerpts) into `projects/<project-slug>/raw/NNN_<source_slug>.md` using `_templates/raw-source.md`. Never edit or overwrite previously captured raw files.
3. Read `projects/<project-slug>/_index.md` to see which existing `wiki/` pages overlap with the new source.
4. Synthesize the source into 1–3 atomic, well-linked pages inside `projects/<project-slug>/wiki/`:
   - Update existing `wiki/` pages if they cover the same concept (merge new evidence, note contradictions, add the raw file to `sources:`).
   - Create new `wiki/NNN_<concept>.md` pages (using next sequence number in `wiki/`) from `_templates/wiki-page.md` for new concepts/entities.
   - Cross-link relevant `architecture/`, `specs/`, and other `wiki/` pages inside the same project.
5. Update the `Synthesized Into:` metadata line in the newly created `raw/` file so humans can jump directly from raw source to compiled wiki pages.
6. Update `projects/<project-slug>/_index.md` (both `Compiled Wiki Pages` and `Raw Sources` sections) and prepend an `Ingest` entry to `projects/<project-slug>/_log.md`.

---

## Workflow 5: Promote Pattern to `shared/`

Use when an insight, debugging lesson, config snippet, or architecture pattern applies across multiple projects.

1. Extract the project-agnostic core—remove all project names, proprietary domain terms, secrets, and repo-specific paths.
2. Read `shared/_index.md` to confirm the pattern does not already exist.
3. Create or update the note under `shared/patterns/`, `shared/tools/`, or `shared/snippets/` using `_templates/shared-pattern.md` (`project: shared`, tag `shared`).
4. Update `shared/_index.md`.
5. In the originating project note, link to the shared note via relative wikilink (e.g., `[[../../shared/patterns/<topic>|<Title>]]`) and keep only the project-specific context locally.
6. Ensure the `shared/` note contains **zero** links pointing back into `projects/`.

---

## Workflow 6: Lint & Health Check

Use periodically or when asked to audit a project's knowledge base.

Scope the audit to `projects/<project-slug>/` (plus `shared/` if requested):

1. **Cross-project link leak check**:
   - Run `rg -n -- 'projects/' /Users/kdimo2108/Workspace/local-knowledge-base/projects/<project-slug>`
   - Flag any wikilink referencing another project folder.
2. **Frontmatter check**:
   - Verify every `.md` file starts with `---` and contains `project: <project-slug>`, `type:`, `status:`, `updated:`, and `proj/<project-slug>`.
3. **Index completeness (orphan check)**:
   - List all `.md` files under `projects/<project-slug>/` and verify every content file is linked in `projects/<project-slug>/_index.md`.
4. **Sequential naming check**:
   - Verify every memory file inside `projects/<project-slug>/` subfolders matches `^\d{3,}_[a-z0-9_]+\.md$` and that no two files in the same folder share the same numeric prefix.
5. **Broken relative wikilinks check**:
   - Inspect all `[[...]]` targets inside `projects/<project-slug>/` and verify each target `.md` file exists at its resolved relative path.
6. **Staleness & contradictions**:
   - Flag superseded ADRs still marked `accepted`, draft specs that appear implemented, or conflicting claims across `wiki/` and `architecture/`.
7. Apply approved fixes, update `_index.md`, and append a `Lint` summary entry to `_log.md`.
