---
name: project-context
description: Retrieve concise project context and relevant journal and technology records without modifying Notion. Use when starting or resuming project work that needs current state, decisions or reusable facts.
---
# project-context
Read `references/operating-contract.md`, `references/project-template.md` and `references/journal-formats.md` before operating. This skill never writes.

## Procedure
1. Read the user-approved workspace mapping if available; otherwise resolve the destination read-only. Resolve the project page by name or link; disambiguate matches. If none exists, report it and suggest project-init rather than inventing context. Read current sections and relevant nested specifications, including user-designated authoritative Git links where accessible.
2. Search journal entries scoped to project and requested topic; prioritize accepted decisions, open questions and recent relevant progress. Search Technologies for relevant reusable facts only.
3. Return objective, architecture, requirements, constraints, current state, relevant decisions, open questions, evidence links and gaps. Cite the source page for each reported fact; distinguish historical proposals from current decisions and flag divergence from authoritative specifications. Surface contradictions and stale information. Do not write anything. Limit retrieval to the task rather than dumping the entire workspace.
