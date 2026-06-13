# portfolio-ops

The operating manual for my public **Notion portfolio** — the conventions, the
workspace IDs/schema, and the decision log behind how it's structured. The
portfolio *content* lives in Notion; this repo is the versioned source of truth
for the *rules about* that content, so any tool or future session can act on it
without re-deriving everything.

## The canonical instructions (tool-neutral)

Two files are the source of truth. Everything else — and every agent
integration below — is just a pointer to these:

1. **[`notion/conventions.md`](./notion/conventions.md)** — the policies (what
   goes in Journal vs Docs, linking rules, visibility, naming, per-project
   surfacing).
2. **[`notion/workspace.yaml`](./notion/workspace.yaml)** — machine-readable
   facts: database/data-source IDs, property schemas, view configs, and the
   **API limitations** (notably: relation-property filters can't be set via the
   API — that step is manual).

Use the bodies in [`templates/`](./templates/) for new entries/docs.

## Use this with your agent

You don't copy the rules into each tool — you point the tool at the two files
above. Pick your agent:

### Claude Code
- **In this repo:** [`CLAUDE.md`](./CLAUDE.md) already `@import`s the two files,
  so sessions here load them automatically.
- **From another repo / globally:** add a pointer to that repo's `CLAUDE.md` or
  your user-level `~/.claude/CLAUDE.md`:
  ```
  For any Notion portfolio work, follow ~/projects/portfolio-ops/notion/conventions.md
  and use the IDs in ~/projects/portfolio-ops/notion/workspace.yaml.
  ```
  (Or inline-import with `@~/projects/portfolio-ops/notion/conventions.md`.)

### AGENTS.md-compatible tools
This repo ships a root [`AGENTS.md`](./AGENTS.md) pointing at the same files, so
agents that read `AGENTS.md` pick it up with no extra setup.

### Cursor / Windsurf
Add a rules file referencing the repo — `.cursor/rules/notion-portfolio.mdc`
(Cursor) or `.windsurfrules` (Windsurf):
> When working on the Notion portfolio, follow
> `~/projects/portfolio-ops/notion/conventions.md` and use the IDs/schema in
> `workspace.yaml`. Relation-property view filters are a manual UI step.

### GitHub Copilot
Add the same pointer line to `.github/copilot-instructions.md`.

### Any other agent (generic)
Give it filesystem or git access and tell it: *"read `README.md`, then
`notion/conventions.md` and `notion/workspace.yaml` before touching the Notion
portfolio."* No file access? Paste those two files into its system prompt. For
automation, parse `workspace.yaml` directly (it's structured for exactly that).

## Adapt it for your own workspace

The IDs in `workspace.yaml` belong to one Notion workspace. To reuse this:

1. Copy [`notion/workspace.example.yaml`](./notion/workspace.example.yaml) →
   `notion/workspace.yaml` and fill in your own hub page + database/data-source
   IDs.
2. Keep or tweak the policies in `conventions.md`.
3. Point your agent at the repo (see above).

The reusable part is the **structure** — a dated Journal (stream) + an evergreen
Docs (garden), two-way relations to Projects, and a `Published` gate for public
visibility. The IDs are yours.

## Layout

```
AGENTS.md            # cross-tool entry point (mirrors CLAUDE.md)
CLAUDE.md            # Claude Code: @imports the canonical docs
README.md            # this file
notion/
  conventions.md     # human: policies & operating manual
  workspace.yaml     # machine: IDs, schemas, views, API limitations
  workspace.example.yaml  # placeholder template for forks
  decisions.md       # dated ADR-lite log of why it's built this way
templates/
  journal-entry.md   # body structure for a Journal row
  doc.md             # body structure for a Docs row
```

## Versioning

Git history is the version record (what changed, when). `notion/decisions.md`
records *why*. When the Notion structure changes, follow the "Keeping this in
sync" checklist in `conventions.md` and commit.

## Scope

Currently covers the Notion portfolio. Other portfolio/personal-brand ops
(README backlink conventions, LinkedIn publishing) can grow here too.

## License

[MIT](./LICENSE) — fork it, adapt it, use it. Attribution appreciated but not
required.
