# portfolio-ops

The operating manual for my public **Notion portfolio** — the conventions, the
workspace IDs/schema, and the decision log behind how it's structured. The
portfolio *content* lives in Notion; this repo is the versioned source of truth
for the *rules about* that content, so any tool or future session can act on it
without re-deriving everything.

## For agents / tools

Before creating or editing anything in the Notion portfolio, read:

1. **[`notion/conventions.md`](./notion/conventions.md)** — the policies (what
   goes in Journal vs Docs, linking rules, visibility, naming, per-project
   surfacing).
2. **[`notion/workspace.yaml`](./notion/workspace.yaml)** — machine-readable
   facts: database/data-source IDs, property schemas, view configs, and the
   **API limitations** (notably: relation-property filters can't be set via the
   API — that step is manual).

Then use the bodies in [`templates/`](./templates/) for new entries/docs.

## Layout

```
notion/
  conventions.md   # human: policies & operating manual
  workspace.yaml   # machine: IDs, schemas, views, API limitations
  decisions.md     # dated ADR-lite log of why it's built this way
templates/
  journal-entry.md # body structure for a Journal row
  doc.md           # body structure for a Docs row
```

## Versioning

Git history is the version record (what changed, when). `notion/decisions.md`
records *why*. When the Notion structure changes, follow the "Keeping this in
sync" checklist in `conventions.md` and commit.

## Scope

Currently covers the Notion portfolio. Other portfolio/personal-brand ops
(README backlink conventions, LinkedIn publishing) can grow here too.
