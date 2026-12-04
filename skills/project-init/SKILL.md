---
name: project-init
description: Create a human-readable project record from supplied facts in the configured project-current-state destination, whether a page hierarchy or an existing database. Use when starting a new project; use project-update for existing records.
---
# project-init
Read `references/operating-contract.md` and `references/project-template.md` before operating. Read `references/achievement-format.md` before adding personal contributions.

## Procedure
1. Read the user-approved workspace mapping from the location chosen during setup; it is the only authority for destinations and storage shapes. Resolve the project-current-state role and whether it is a page hierarchy or an existing database. If the mapping is missing or the role is unconfigured, report that project records cannot be created and offer notion-setup. If the role is intentionally disabled, report it unavailable and suggest notion-setup only if the user wants to enable it. In either case do not create a substitute page, hierarchy or database. Never change destinations, schema or permissions without explicit approval.
2. Search existing records by project name, repository URL or other identity, and page or entry content before creating. In a database, query the configured title property and identity properties; in a page hierarchy, search titles and content. If a match exists, offer a targeted update via project-update instead of a duplicate.
3. Collect supplied facts; ask only for essential missing identity or destination. A name alone is sufficient for an explicitly requested new record.
4. Use the approved project-record layout; apply the suggested project template only if selected during setup, and omit empty sections. In a page hierarchy, create an ordinary child page. In a database, create an entry using the configured title property for the project name and only supported existing properties, keeping approved sections in the entry body. Do not add properties or options or duplicate the title in the body. Link the repository and any user-designated authoritative Git specifications rather than copying them.
5. Verify the new record and return its link, storage shape and populated sections.
