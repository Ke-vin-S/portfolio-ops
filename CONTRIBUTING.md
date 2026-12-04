# Contributing

Contributions are welcome as either pull requests or issues. Send a pull request directly when a change is ready; opening an issue first is optional. Use an issue to report a bug, ask a question, or discuss a proposed change before implementation. Explain the workflow and expected behavior so reviewers can assess it.

## Skill conventions

- Keep each skill self-contained: valid Agent Skills frontmatter, a matching directory name, and all references needed for independent installation. When editing a shared reference, update its copy in every skill.
- Preserve the user's approved Notion architecture and the boundaries between project state, historical records, reusable knowledge, and read-only retrieval. Do not require fixed workspace names or storage types. Discuss changes to those boundaries before implementing them.
- Do not hardcode personal workspace IDs or provider-specific MCP tool names. Never commit credentials, private workspace mappings, or private Notion content.
- Read before writing to Notion; do not change destinations, schemas, views or existing content without the required approval. Never change sharing permissions. Use a disposable workspace for write tests; never write test data to someone's existing workspace.

## Verification

GitHub Actions validates every skill with the Agent Skills reference validator, checks identical bundled references, and checks Markdown links on pushes and pull requests. Locally, run `uvx --from skills-ref==0.1.1 agentskills validate skills/<name>` for every changed skill and confirm all four bundled references remain identical across the nine skill directories. Test changed Notion behavior only in a disposable workspace. Describe what was actually tested and any MCP/schema limitations; do not claim live compatibility from format checks alone. Include only sanitized evidence in a pull request or issue.

This repository is licensed under [MIT](LICENSE). Each standalone skill includes its own license notice.
