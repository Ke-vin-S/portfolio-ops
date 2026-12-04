---
name: project-context
description: Retrieve concise project context and relevant historical or reusable-knowledge records without modifying Notion. Use when starting or resuming project work that needs current state, decisions or reusable facts.
---
# project-context
Read `references/operating-contract.md`, `references/project-template.md` and `references/journal-formats.md` before operating. This skill never writes.

## Procedure
1. Resolve validated configuration through `references/operating-contract.md` and require the enabled `project-current-state` role read-only. If disabled, report it unavailable and mention setup only if the user wants it enabled. Locate the project record by title, identity or link in the configured page hierarchy or database; disambiguate matches. If no record exists, report it and suggest project-init rather than inventing context.
2. Read the current record and relevant nested specifications, including user-designated authoritative Git links where accessible. In a database, read only supported title, identity and other existing properties plus the entry body; do not assume properties or schema.
3. Search enabled historical records scoped to the project and requested topic; prioritize accepted decisions, open questions and recent progress. Search enabled reusable-knowledge records only for relevant facts. Note deliberately disabled roles as gaps without substituting another destination; continue with available sources.
4. Return objective, architecture, requirements, constraints, current state, relevant decisions, open questions, evidence links and gaps. Cite the source record for each reported fact; distinguish historical proposals from current decisions and flag divergence from authoritative specifications. Surface contradictions and stale information. Do not write anything. Limit retrieval to the task rather than dumping the entire workspace.
