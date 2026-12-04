---
name: project-context
description: Retrieve concise project context and relevant historical or reusable-knowledge records without modifying Notion. Use when starting or resuming project work that needs current state, decisions or reusable facts.
---
# project-context
Read `references/operating-contract.md`, `references/project-template.md` and `references/journal-formats.md` before operating. This skill never writes.

## Procedure
1. Read the user-approved workspace mapping from the location chosen during setup and resolve the configured roles read-only. The project-current-state role may be a page hierarchy or an existing database; locate the record by title, identity or link and disambiguate matches. If the mapping is missing or the role is unconfigured, report that project context is unavailable and offer notion-setup. If the role is intentionally disabled, report it unavailable and suggest notion-setup only if the user wants to enable it. Do not invent context. If no record exists, report it and suggest project-init.
2. Read the current record and relevant nested specifications, including user-designated authoritative Git links where accessible. In a database, read only supported title, identity and other existing properties plus the entry body; do not assume properties or schema.
3. Search the historical-record role, if configured, for entries scoped to the project and requested topic; prioritize accepted decisions, open questions and recent relevant progress. Search the reusable-knowledge role, if configured, only for relevant facts. If an optional role is unconfigured, note the gap and offer notion-setup; if it is intentionally disabled, note the gap and mention enabling it only if the user asks. Continue with available sources and never substitute another destination.
4. Return objective, architecture, requirements, constraints, current state, relevant decisions, open questions, evidence links and gaps. Cite the source record for each reported fact; distinguish historical proposals from current decisions and flag divergence from authoritative specifications. Surface contradictions and stale information. Do not write anything. Limit retrieval to the task rather than dumping the entire workspace.
