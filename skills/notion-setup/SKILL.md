---
name: notion-setup
description: Discover and validate Notion engineering workspace destinations and configuration. Use when locating Projects, Technologies or the Engineering Journal before writing to a workspace.
---
# notion-setup
Read `references/operating-contract.md` and `references/journal-formats.md` before inspecting the workspace; read `references/project-template.md` when validating the Projects hierarchy. This skill performs no test writes.

## Procedure
1. Inspect available Notion capabilities and search for Projects, Technologies and Engineering Journal/Diary. Read candidate pages and existing journal schema; confirm ambiguous matches with the user.
2. Confirm Projects is a page hierarchy, identify Technologies organization, and map journal fields/types/statuses. Identify supported read/write and filtered-view operations without performing test writes unless authorized.
3. Produce a workspace mapping with URLs/IDs, journal property names and allowed values, optional authoritative Git links, and capability limitations. Ask where to persist it; if authorized, use an untracked `workspace.local.json` in the current project only after confirming it is ignored there, or another user-approved location. Never commit personal IDs or credentials to the public repository.
4. Reuse existing structure. Propose missing fields or destinations separately and obtain approval before creation or migration. Return a validated mapping or explicit unresolved items.
