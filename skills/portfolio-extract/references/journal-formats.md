# Journal entry formats
Use existing properties where compatible: title, date, project, type, status, tags. Project may be a select or text property because project pages are not database rows. Use the existing schema; do not add options/properties without approval. If a field is unavailable, put meaningful metadata in the entry body. Preserve original event date when known; otherwise distinguish recording date. Use actual project page links where supported.

| Type | Body fields | Suggested status vocabulary |
|---|---|---|
| Decision | Context; decision; alternatives; rationale; consequences; evidence; supersedes link if applicable | Proposed, accepted, superseded |
| Exploration | Problem; constraints; candidates; evaluation; conclusions; remaining uncertainty | Open, concluded |
| Finding | Finding; evidence; applicability; limitations; references | Unverified, verified |
| Question | Question; context; importance; investigation; resolution criteria | Open, resolved |
| Problem | Symptoms; impact; investigation; cause if known; resolution; evidence | Open, resolved |
| Progress | Change; outcome; evidence; remaining work | In progress, completed |
| Reflection | Observation; lesson; applicability; follow-up | Recorded |

Omit empty body fields. Map statuses to existing schema rather than forcing these values. A decision log is a filtered view of Type = Decision, not a new database. Never silently rewrite accepted historical decisions: record a new decision and link the superseded one, updating its status only if authorized. Correct factual errors transparently. Distinct events with similar titles are not duplicates.
