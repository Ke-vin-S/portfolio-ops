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
5. Have setup save the approved mapping in a private location you choose, and retain its locator for later sessions. Never commit workspace IDs or credentials.
6. Start using only the workflows you enabled. Other skills follow the saved mapping and ask before acting when it is missing or ambiguous.

Example prompt:

```text
Use notion-setup to inspect the Notion workspace I connected. Ask what I
want to preserve and show suitable options with tradeoffs. Do not create
or change anything, write test entries, or save a mapping until I approve.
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

## Limitations

These are instruction-based Agent Skills, not a standalone Notion application or guaranteed autonomous synchronization service. Results depend on your coding agent's skill support, available Notion MCP tools, workspace permissions, and the quality of supplied evidence. The repository does not automatically recover inaccessible conversations or infer facts that were never saved.

## License

[MIT](LICENSE)
