---
name: session-handoff
description: Preserve meaningful engineering session outcomes across agents by coordinating project, historical-record, reusable-knowledge and achievement updates in configured destinations. Use when pausing or handing off work with records to update; use engineering-journal for a single historical event.
---
# session-handoff
Read `references/operating-contract.md` before operating. Read `references/journal-formats.md`, `references/project-template.md` and `references/achievement-format.md` before writing their respective records without companion skills.

## Procedure
1. Read the user-approved workspace mapping from the location chosen during setup and resolve which roles are configured. Gather outcomes from the user's summary, repository changes, tool results and existing project or historical records. Identify changes and decisions with their status (proposed or accepted), investigations, reusable findings, accomplishments and unresolved work. Do not assume access to unavailable chat history; if context is missing, ask for a summary rather than inventing outcomes.
2. Present a concise routing plan limited to the configured roles. If the user requested a handoff, that authorizes relevant routine writes to confirmed destinations, not schema changes, new destinations or unrelated writes. If the mapping is missing, offer notion-setup. For a role that is unconfigured, offer notion-setup; for one intentionally disabled, report it unavailable and mention enabling it only if the user asks. Never substitute another destination or create one.
3. Delegate to installed companion skills when available: engineering-journal for historical records; technology-knowledge for reusable facts; project-update for project-current-state; achievement-capture for completed contributions. If a companion is missing but its role is configured, use the bundled project, historical-record or achievement formats for those records. If technology-knowledge is missing, report reusable-knowledge capture unavailable rather than inventing a format. If a role is unconfigured or intentionally disabled, report that outcome as unavailable; never claim delegation or a write that did not occur.
4. Record historical entries first where that role is enabled, then link them from project updates where relevant. Skip empty categories. Track partial failures and retry only missing operations after re-reading.
5. Return a handoff summary with links, skipped or unavailable roles, next actions and unresolved blockers. Do not create a second diary or dump raw transcripts.
