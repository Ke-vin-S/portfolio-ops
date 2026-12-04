---
name: project-init
description: Create a human-readable Notion project page from supplied project facts. Use when starting a new project under Projects; use project-update for existing pages.
---
# project-init
Read `references/operating-contract.md` and `references/project-template.md` before operating. Read `references/achievement-format.md` before adding personal contributions.

## Procedure
1. Read the user-approved workspace mapping if available; otherwise resolve the Projects parent with notion-setup or confirm it with the user. Search existing pages by project name and repository URL, including page content, before creating; if an existing project matches, offer targeted update instead.
2. Collect supplied facts; ask only for essential missing identity or destination. A name alone is sufficient for an explicitly requested new page.
3. Apply the canonical project template; omit all empty sections. Create an ordinary child page, never a database row. Use the page title property rather than duplicating the title in its body. Link the repository and any user-designated authoritative Git specifications rather than copying them.
4. Verify the new page and return its link and populated sections.
