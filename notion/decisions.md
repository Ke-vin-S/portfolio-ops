# Decision log

Dated, append-only record of *why* the portfolio is structured the way it is
(ADR-lite). Newest first. Git history tracks the exact file changes; this
captures the reasoning that diffs don't.

---

## 2026-06-13 — Source of truth is this git repo, not Notion or chat memory

**Decision:** Portfolio/Notion conventions and IDs live in this versioned repo
(`portfolio-ops`). Notion holds the content; this repo holds the *rules about*
the content. Claude Code's memory keeps only a one-line pointer here.

**Why:** Needed decisions that (a) persist across sessions, (b) are versioned,
and (c) can be handed to any tool. Compared options:
- *Chat/agent memory* — auto-loaded but local, weakly versioned, single-tool.
- *Notion meta-page* — co-located but poor versioning (no diffs/PRs) and only
  consumable via live API calls.
- *Git-versioned doc* — strong versioning, portable, any tool can read it.

Git won on versioning + portability. A machine-readable `workspace.yaml`
companion was added so future automation has structured truth, not prose.

**Trade-off accepted:** the repo can drift from live Notion if not updated;
mitigated by the "Keeping this in sync" checklist in `conventions.md`.

---

## 2026-06-13 — Two databases (stream + garden), not one

**Decision:** Separate **Journal** (dated stream) and **Docs** (evergreen
garden) databases, rather than one database with a Type field.

**Why:** They're different shapes. A doc is referenced by *many* journal
entries (a many-to-many relation, awkward inside one table); journal entries
are date-sorted while docs are topic-sorted with different properties. Splitting
keeps each clean and lets a journal entry link the docs it produced.

**Rejected:** single DB with `Type = Journal | Doc` — simpler to create but
muddies sort/visibility and can't model the journal→doc reference cleanly.

---

## 2026-06-13 — Relations + rollups to connect everything

**Decision:** Two-way relations `Journal↔Projects`, `Docs↔Projects`,
`Journal↔Docs`; plus rollups on Projects (`Latest entry`, `Entries`,
`Doc count`).

**Why:** The brief was explicitly "show the connection to projects, not
isolated learning." Two-way relations + rollups make each project surface its
own activity at a glance, while still allowing standalone (project-less)
learnings.

---

## 2026-06-13 — Public via a Status=Published filter

**Decision:** A single `Status` (Draft/Published) gates public visibility; the
hub's "Build journal (latest)" view filters to Published.

**Why:** Build-in-public was the chosen audience, but drafts happen. One flag is
the lightest mechanism that still lets work-in-progress stay hidden.

---

## 2026-06-13 — Known limitation: per-project view filters are manual

**Decision / constraint:** Per-project embedded views are created unfiltered by
automation; the `Project contains <project>` filter is set by hand in the UI.

**Why:** Relation-property filters cannot be set through the Notion MCP view DSL
(verified — the filter is silently dropped; select/status/text filters work).
Recorded so future tooling doesn't keep retrying the impossible. See
`workspace.yaml > api_limitations`.
