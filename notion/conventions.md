# Notion portfolio — conventions

Policies for how the public portfolio is structured and maintained. The
machine-readable facts (IDs, schemas, view configs, API limitations) live in
[`workspace.yaml`](./workspace.yaml); the *why* behind each rule lives in
[`decisions.md`](./decisions.md). This file is the human operating manual.

## The model: stream + garden

Three databases under the **Portfolio** hub, all cross-linked:

- **Projects** — one row per project. The spine.
- **Journal** (the *stream*) — dated, chronological build-in-public log: what
  was built/decided on a given day. Sorted by date.
- **Docs** (the *garden*) — evergreen reference write-ups (architecture, a
  technology deep-dive, a decision record). Sorted by topic; updated over time.

Relations are all two-way: `Journal ↔ Projects`, `Docs ↔ Projects`,
`Journal ↔ Docs`. A journal entry links the project it belongs to **and** the
docs it produced or references.

## What goes where

| Content | Database | `Type` |
|---|---|---|
| "Here's what I shipped today / this session" | Journal | Build log |
| A finished, notable chunk of work (e.g. merged a big PR) | Journal | Milestone |
| A choice made and its rationale (lightweight) | Journal | Decision |
| A retrospective | Journal | Retro |
| Something I learned (project-linked or standalone) | Journal | Learning |
| A bug worth recording | Journal | Bug |
| How a system is designed | Docs | Architecture |
| A deep-dive on a technology | Docs | Technology |
| A durable, referenceable decision record | Docs | Decision record |
| A how-to | Docs | Guide |

Rule of thumb: **dated and chronological → Journal; evergreen and
referenceable → Docs.** If you'd come back to re-read it later as reference,
it's a Doc. If it's "what happened on this date," it's a Journal entry.

## Rules for entries

- **Journal entries** should set `Project` (skip only for a genuinely
  standalone learning), set `Date`, pick a `Type`, write a one-line `Summary`,
  and link any `Docs` they produced. Put external links (PR, commit) in `Link`.
- **Docs** should set `Project` (optional for general tech write-ups not tied
  to one project), a `Type` and `Topic`, and a one-line `Summary`.
- **Title convention:** the `Date` field carries the date — keep titles to a
  concise topic (e.g. "Test pyramid + CI hardening"), don't repeat the date in
  the title.
- Use the templates in [`../templates/`](../templates/) for body structure.

## Visibility (build-in-public)

`Status` controls public surfacing: **Published** appears in the hub's public
"Build journal (latest)" stream; **Draft** stays hidden. Default new entries to
Draft; flip to Published when ready to show.

## Per-project surfacing

Each project page embeds two filtered list views — its Journal entries and its
Docs. **Replicating for a new project:** add the two linked views, then set the
`Project contains <project>` filter **by hand in the UI** — relation filters
can't be set via the API (see `workspace.yaml > api_limitations`). The two-way
relation properties (`Journal`, `Docs`) and the rollups (`Latest entry`,
`Entries`, `Doc count`) on the Projects row are set automatically and need no
manual step.

## Cross-linking back to code

For each project, put the Notion project-page URL in the repo's `README` and
the GitHub "About" field, so the code and the write-up point at each other.
Publish the Projects **Gallery** view for the LinkedIn-shareable link.

## Keeping this in sync

When the Notion structure changes (new property, new DB, renamed option):
1. Update `workspace.yaml` (facts).
2. Update this file if a *policy* changed.
3. Add a dated entry to `decisions.md` if it was a deliberate decision.
4. Commit. Git history is the version record.
