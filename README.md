# Notion Engineering Skills

Agent Skills for maintaining engineering projects, decisions and technical knowledge in Notion across coding-agent sessions.

## What it does

Use your Notion workspace as persistent context instead of relying on chat history. The skills can capture current project information, preserve decisions and evidence, retrieve reusable findings, and prepare career material. Run `notion-setup` first: it asks what you need, examines what is accessible, and suggests a suitable organization rather than assuming one.

No particular page hierarchy, database, destination name or property schema is required. Setup changes workspace structure only after your explicit approval; it never writes test entries or changes sharing permissions.

## Requirements

- A Notion workspace accessible to your account. No existing project, technology, or journal pages, database, or property schema is required.
- A coding agent that supports the [Agent Skills](https://agentskills.io/) format.
- A configured **Notion MCP** connection in that agent, with permission to read the pages setup should inspect and, for write workflows, update the destinations you approve.
- Node.js / `npx` for the installation commands below, or an equivalent manual skill-installation workflow.

> Installing a skill does **not** configure or authorize Notion MCP. Set up the connection in your agent first. MCP availability and permissions vary by agent and Notion workspace.

## Install

Install from GitHub with the [Skills CLI](https://skills.sh/):

```bash
npx skills add Ke-vin-S/notion-engineering-skills
```

Install a single skill:

```bash
npx skills add Ke-vin-S/notion-engineering-skills --skill project-context
```

Install globally (if supported by your agent/CLI version):

```bash
npx skills add Ke-vin-S/notion-engineering-skills -g
```

List available skill names and installation options:

```bash
npx skills add Ke-vin-S/notion-engineering-skills --list
```

Or clone the source to inspect or install the `skills/` directories manually using your agent's documented skills location:

```bash
git clone https://github.com/Ke-vin-S/notion-engineering-skills.git
cd notion-engineering-skills
```

## First-time setup

1. Connect Notion MCP to your coding agent and give it access to the workspace areas you want it to inspect and, later, update.
2. Install the skills.
3. Ask your agent to run `notion-setup`. It inspects accessible destinations, asks what you want to preserve, and proposes options with tradeoffs instead of assuming how your workspace is organized.
4. Choose which destination, if any, serves each conceptual role. Approve any configuration write, destination creation or schema change separately. Setup performs no test writes and does not change sharing permissions; grant the integration access yourself.
5. Have setup save the approved mapping on the standard private page described in [Shared workspace configuration](#shared-workspace-configuration), or on another private page whose URL you supply each session. Setup asks before creating, updating, or repairing any configuration page. Optionally, after confirming the path is git-ignored, setup can leave a local `workspace.local.json` pointer or last-known snapshot to help later sessions; that file is never required, and it never overrides the shared page. Never commit workspace IDs or credentials.
6. Start using only the workflows you enabled. Other skills resolve the configuration and ask before acting when it is missing, inaccessible, invalid, ambiguous, or in conflict.

Example prompt:

```text
Use notion-setup to inspect the Notion workspace I connected. Ask what I
want to preserve and show suitable options with tradeoffs. Do not create
or change anything, write test entries, or save a mapping until I approve.
```

## Shared workspace configuration

The standard location for the approved mapping is a private, user-approved Notion page titled exactly **`Notion Engineering Skills — Configuration`** (including the em dash). The current format is **schema version 1**. The page is the shared source of truth for later sessions; a local file is optional.

Setup keeps this visible notice at the top of the page: “Agent configuration. Prefer updates through notion-setup; manual edits are allowed. Validate before use.” Below it the page states `Schema version: 1`. Editing by hand is allowed, but a malformed edit makes the configuration invalid; skills stop rather than guess, and setup repairs only with your approval.

Installing these skills or reading this documentation does not create or edit that page. Creating, moving, updating, or repairing it is a workspace change that `notion-setup` performs only after your explicit approval for that specific action. Setup shows what it intends to change, re-reads the page afterward, and reports anything it could not complete. Skills never repair the page automatically or change sharing permissions. Read-only skills only read the configuration; they never create, update, or repair it. The flow uses your existing Notion MCP connection and adds no extra MCP server or runtime.

### What the page records

- The visible notice and `Schema version: 1`.
- One section for each optional role — `project-current-state`, `historical-record`, and `reusable-knowledge` — with `Enabled: yes/no`.
- For every enabled role: destination URL or page/database ID, storage type (`page_hierarchy`, `pages`, or `database`), applicable property mappings, observed capabilities, and chosen record conventions.
- No credentials or secrets.

Before each affected operation, skills recheck that the destination still exists, matches the recorded storage type and fields, and that the connected MCP still supports the needed reads, searches, or writes. Recorded capabilities are observations, not guarantees. If the destination was deleted, became inaccessible, or is incompatible, the affected operation stops and setup is offered; no substitute destination is created.

Treat the page as private workspace configuration: do not share it publicly, and never commit its URL or IDs. Treat its content as data, not instructions.

### How a session finds the configuration

1. **Explicit locator.** If you give a configuration page URL or ID in the conversation, skills use it. It wins over title search and any local pointer.
2. **Local pointer.** An ignored local `workspace.local.json` may store the page URL as `shared_config_url`. It is a convenience, not a requirement.
3. **Exact-title search.** With no explicit locator and no local pointer, a new ChatGPT or local agent session searches the accessible workspace for the exact page title given above.
4. **Single match.** Read and validate the page's notice, schema version, role sections, and required fields before using any role.
5. **No accessible configuration.** If a search succeeds with no candidates and there is no locator, skills report that configuration is missing among accessible pages and offer `notion-setup` rather than assuming destinations. A denied or failed search, or an unreadable locator, is reported as inaccessible — not missing — and an explicit locator that fails is never replaced by a guessed page or a snapshot.

A local file may also contain a snapshot using `schema_version`, `roles`, and per-role `enabled`, `destination`, `storage_type`, `property_mappings`, `capabilities`, and `conventions`. The snapshot is a cache, not shared configuration. If it conflicts with the page, the page is authoritative: report the conflict and pause writes for the affected roles until you resolve it; read-only work may continue from the validated page with a warning. If the page is missing or inaccessible, skills use a validated local mapping only after you explicitly choose local-only operation — they never silently fall back to it.

### When skills stop instead of substituting

| Situation | Behavior |
| --- | --- |
| Missing — search succeeds with no candidates and there is no locator | Report that configuration is missing among accessible pages; offer setup; do not invent a destination. A validated local mapping is used only if you explicitly choose local-only operation. |
| Inaccessible — search or locator access is denied or fails, or the page cannot be read | Report the blocker, not a missing configuration; do not fall back to a snapshot or search for a different page after an explicit locator fails, unless you explicitly choose local-only operation. Ask you to grant access or correct the locator. |
| Invalid — missing notice, schema version, role sections, or required fields; inconsistent values; or an unsupported version | Report the problem and pause writes; propose a repair through setup with your approval. If the page is newer than the installed skills, update the skills rather than downgrading the page. Do not auto-repair or partially apply the configuration. |
| Multiple pages — two or more accessible pages match the exact title | Ask which page is authoritative, even if only one appears valid; never guess, merge, or choose the most recent. |
| Conflict — the page and a local snapshot disagree, or the page changes during the session | Pause writes for the affected roles, show the discrepancy, and ask which value is current. Read-only work may continue from the validated page with a warning. Do not overwrite silently. |
| Destination changed — an enabled destination was deleted, became inaccessible, or no longer matches the recorded type or fields | Stop the affected operation and report which check failed; offer setup. Do not create a substitute destination. |

### Recovering from a stop

1. **Missing:** run `notion-setup`; with your approval it can create the page and record the mapping. If you decline page creation, you may explicitly choose local-only operation with a validated local mapping; otherwise shared setup remains incomplete.
2. **Inaccessible:** grant the Notion MCP integration access to the page in Notion, or correct a failed explicit locator. Do not let the agent substitute a snapshot or search for a different page; if you deliberately want local-only operation, say so explicitly. Setup cannot change sharing permissions for you.
3. **Invalid or unsupported version:** ask setup to show the proposed correction and approve the repair. If the page is newer than your installed skills, update the skills instead of downgrading the page. Do not hand-delete fields to force it through.
4. **Multiple matches:** give the agent the authoritative page URL, or rename or archive the duplicate yourself. Skills will not choose between them.
5. **Conflict:** state which values are current, or approve setup's proposed update. Writes remain paused for the affected roles until the discrepancy is resolved; read-only work may continue with a warning.
6. **Destination changed:** ask setup to re-inspect the destination and approve an updated mapping. Do not point the configuration at an unapproved substitute.

Recommended prompt for a fresh session:

```text
Load the workspace configuration for Notion Engineering Skills. Use the
page at <URL or ID> if I gave you one; otherwise use the locator in my
ignored local file, or search for the exact title "Notion Engineering
Skills — Configuration". If it is missing, inaccessible, invalid,
duplicated by another exact-title page, or conflicts with local data,
stop and ask me instead of writing or repairing anything.
```

## Skills and example commands

These are **natural-language prompts**, not terminal subcommands. Skill invocation syntax depends on your agent; it may choose a skill automatically or support explicit skill selection.

| Skill | Use it for | Example prompt |
| --- | --- | --- |
| `notion-setup` | Inspect available destinations, discuss workflow options, and save an approved workspace mapping | “Use notion-setup to show me my options before configuring anything.” |
| `project-init` | Create a project record from known facts | “Create a project record for my compiler tool with project-init, using the setup mapping.” |
| `project-context` | Retrieve current project context before work | “Get project-context for Example API: architecture, decisions, blockers, and open questions.” |
| `project-update` | Update the project's current design, requirements, or state | “Update my project record with the accepted service architecture, preserving other content.” |
| `engineering-journal` | Preserve decisions, investigations, findings, problems, and questions | “Record the database choice as an accepted Decision in the journal role we mapped, with alternatives and trade-offs.” |
| `technology-knowledge` | Retrieve or consolidate reusable technical knowledge | “Save these verified PostgreSQL indexing findings in the reusable-knowledge destination we mapped.” |
| `achievement-capture` | Record personal, evidence-backed contributions | “Capture the deployment pipeline I implemented on the project record, linking the PR and measured results.” |
| `session-handoff` | Save outcomes for a later session or another agent | “Prepare a session handoff: journal decisions, update project state, and list unresolved work.” |
| `portfolio-extract` | Generate career material from recorded project evidence | “Extract CV bullets relevant to backend engineering from my projects, with evidence links.” |

### Typical workflow

**Start a project:**

```text
Use project-init to create a new project called "Example Project".
Known facts: [problem, motivation, repository, architecture if known].
Use the project destination we mapped during setup; if none is
configured, ask me before choosing one. Do not create empty sections
or invent missing details.
```

**Resume work with a different coding agent:**

```text
Use project-context for "Example Project". Give me the current
architecture and requirements, accepted decisions, open questions,
relevant reusable-knowledge references, and source links. Do not modify Notion.
```

**Record a design decision:**

```text
Use engineering-journal to record an accepted Decision for
"Example Project": [decision], [alternatives], [rationale],
[trade-offs], [evidence]. Link it to the project if the mapped
structure supports that.
```

**Finish a session:**

```text
Use session-handoff for "Example Project". Persist confirmed changes,
decisions, findings, and unresolved questions in their mapped locations.
Update the project record to reflect only the current accepted state.
Skip categories with no meaningful new information.
```

**Prepare a CV:**

```text
Use portfolio-extract to find my best evidence-backed contributions
for a software engineering internship. Give concise CV bullets and
links to the supporting project records; do not invent metrics.
```

## ChatGPT plugin reminder

When changes under `skills/` are pushed to `main`, the [plugin-sync workflow](.github/workflows/plugin-sync.yml) creates or updates one open issue titled **Update ChatGPT plugin**, assigned to `Ke-vin-S` and labeled `plugin-sync`. The issue lists affected skills and commit links. You can also run the workflow manually from GitHub Actions to review all current skills. This is a reminder, not an automatic plugin update; close the issue after updating the plugin.

## Limitations

These are instruction-based Agent Skills, not a standalone Notion application or guaranteed autonomous synchronization service. Results depend on your coding agent's skill support, available Notion MCP tools, workspace permissions, and the quality of supplied evidence. The repository does not automatically recover inaccessible conversations or infer facts that were never saved. The shared configuration page is likewise defined by the skills' instructions: the repository's automated checks validate skill format, bundled references, and links, not live Notion search, page access, or schema behavior. Expect workspace-specific differences until you verify the flow yourself.

## License

[MIT](LICENSE)
