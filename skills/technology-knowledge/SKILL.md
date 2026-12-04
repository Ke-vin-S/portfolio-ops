---
name: technology-knowledge
description: Retrieve and consolidate reusable technical knowledge in the configured reusable-knowledge destination. Use for cross-project technical facts; use project-context for project-scoped retrieval and engineering-journal for project-specific findings.
---
# technology-knowledge
Read `references/operating-contract.md` before operating. Read `references/journal-formats.md` before routing project-specific findings to the journal.

## Procedure
1. Resolve validated configuration through `references/operating-contract.md` and require the enabled `reusable-knowledge` role. If disabled, report it unavailable and offer notion-setup only if the user wants to enable it. Follow its approved pages or database and existing schema; determine whether the request is retrieval or capture. Do not write reusable facts to another role.
2. Search the configured destination by concept, aliases and relevant version; read matching pages or entries and only supported existing properties. If the destination or a match is ambiguous, ask.
3. For retrieval, return concise sourced facts, version/context, applicability, limitations, verification state and unresolved contradictions without writes.
4. For capture, extract reusable knowledge rather than project-specific reasoning. Route project-specific findings to engineering-journal as Findings only if the historical-record role is enabled; if disabled, report that historical routing is unavailable instead of writing them here. Record concept, explanation, usage, version/context, evidence, limitations and references where known. Distinguish verified behavior from hypotheses. Do not change schema or add properties, options or statuses without approval.
5. Update a matching topic page or entry, or create one following existing organization and title semantics. Preserve conflicting version-specific facts with context. Link project historical-record evidence rather than duplicating it. Verify and return links.
