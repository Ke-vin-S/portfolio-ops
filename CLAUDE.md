# portfolio-ops — instructions for Claude Code

This repo is the **source of truth** for my Notion portfolio's conventions and
schema. When working on the Notion portfolio (from this repo or any other),
load these first and follow them:

@notion/conventions.md
@notion/workspace.yaml

## How to apply

- Use the IDs in `workspace.yaml` (don't re-discover them via search unless
  verifying drift). If the live workspace differs from the file, the workspace
  changed — update `workspace.yaml` and add a `decisions.md` entry.
- Respect the **stream vs garden** split: dated logs → Journal, evergreen
  reference → Docs. Cross-link entries to their Project and to any Docs.
- Heed `workspace.yaml > api_limitations` — e.g. **do not** keep retrying to set
  relation-property filters via the API; that's a manual UI step. Relation
  values are set as a JSON array of page URLs; multi-selects as JSON arrays.
- New deliberate decision about structure → append a dated entry to
  `decisions.md`. Changed facts → update `workspace.yaml`. Then commit.

## Conventions for this repo itself

- Keep `conventions.md` (policy, human) and `workspace.yaml` (facts, machine) in
  sync; `decisions.md` is append-only, newest first.
- End commit messages with:
  `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`
