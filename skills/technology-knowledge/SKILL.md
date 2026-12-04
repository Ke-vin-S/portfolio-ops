---
name: technology-knowledge
description: Retrieve and consolidate reusable technical knowledge in the configured reusable-knowledge destination. Use for cross-project technical facts; use project-context for project-scoped retrieval and engineering-journal for project-specific findings.
---
# technology-knowledge
Read `references/operating-contract.md` before operating. Read `references/journal-formats.md` before routing project-specific findings to the journal.

## Procedure
1. Read the user-approved workspace mapping from the location chosen during setup and resolve the reusable-knowledge role and its storage shape: pages or an existing database. If the mapping is missing or the role is unconfigured, report that reusable-knowledge capture or retrieval is unavailable and offer notion-setup. If the role is intentionally disabled, report it unavailable and suggest notion-setup only if the user wants to enable it. Do not improvise a schema, create a destination or write reusable facts into another role. Determine whether the request is retrieval or capture.
2. Search the configured destination by concept, aliases and relevant version; read matching pages or entries and only supported existing properties. If the destination or a match is ambiguous, ask.
3. For retrieval, return concise sourced facts, version/context, applicability, limitations, verification state and unresolved contradictions without writes.
4. For capture, extract reusable knowledge rather than project-specific reasoning. Route project-specific findings to engineering-journal as Findings when the historical-record role is configured; if it is unconfigured or intentionally disabled, report that historical routing is unavailable and offer notion-setup when unconfigured, instead of writing them here. Record concept, explanation, practical usage, version/context, evidence, limitations and references where known. Distinguish verified behavior from hypotheses. Do not change schema or add properties, options or statuses without approval.
5. Update a matching topic page or entry, or create one following existing organization and title semantics. Preserve conflicting version-specific facts with context. Link project historical-record evidence rather than duplicating it. Verify and return links.
