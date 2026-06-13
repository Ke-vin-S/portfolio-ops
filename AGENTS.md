# AGENTS.md

Instructions for AI agents working in this repo and on the Notion portfolio it
documents. (Cross-tool entry point; mirrors `CLAUDE.md` so the repo works across
agents.)

**Before creating or editing anything in the Notion portfolio, read:**

- [`notion/conventions.md`](./notion/conventions.md) — policies: what goes in
  Journal (dated stream) vs Docs (evergreen garden), linking rules, visibility
  (`Status = Published`), naming, per-project surfacing.
- [`notion/workspace.yaml`](./notion/workspace.yaml) — machine-readable IDs,
  property schemas, view configs, and **API limitations**. Notably:
  relation-property view filters **cannot** be set via the API — that is a
  manual UI step; don't keep retrying it. Relation values are set as a JSON array
  of page URLs; multi-selects as JSON arrays of names.

Use [`templates/`](./templates/) for new entry/doc bodies.

**When the workspace changes:** update `workspace.yaml` (facts), update
`conventions.md` if a policy changed, append a dated entry to
[`notion/decisions.md`](./notion/decisions.md) (newest first), then commit.
