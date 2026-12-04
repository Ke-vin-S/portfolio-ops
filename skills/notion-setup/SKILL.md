---
name: notion-setup
description: Discover a user's Notion workspace and propose a suitable engineering knowledge setup. Use when choosing destinations, configuring approved workflows, or saving their private mapping.
---
# notion-setup
Read `references/operating-contract.md` before operating. Read `references/project-template.md` and `references/journal-formats.md` only when proposing project and historical-record formats. Inspect provider instructions before any approved write.

## Procedure
1. Inspect the connected Notion tools and accessible workspace pages/databases read-only. Ask what the user wants to preserve (current project state, historical decisions, reusable knowledge, personal contributions), what already exists, and any preferred organization. Do not require destinations named Projects, Technologies or Engineering Journal.
2. Present a small set of concrete options with tradeoffs: reuse existing pages or databases where compatible, and suggest optional project-current-state, historical-record and reusable-knowledge roles only where useful. For each chosen role, identify destination, storage type, record format, supported property mappings, links and actual MCP limitations. Show a proposed architecture and explicitly mark missing or ambiguous decisions.
3. Confirm the selected roles and architecture. Before any page/database creation, schema/view change or configuration write, obtain explicit approval for that specific action; never perform test writes to the user's existing workspace. Apply only approved changes, re-read to verify them, and report anything not completed.
4. Ask where to save the approved mapping for later agents: a private `workspace.local.json` in the user's project (only after confirming it is ignored), or an explicitly approved Notion configuration page. Save enabled/disabled roles, destination URLs/IDs and storage types, existing property mappings, capabilities, chosen record conventions and the mapping's locator; never store credentials or commit private identifiers. Give the user the locator for subsequent sessions. If saving is unavailable or declined, return the mapping and state that cross-session reuse is not configured.
