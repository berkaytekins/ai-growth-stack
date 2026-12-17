# Connect: MCP server design

The agents reach analytics, tag management and ad platforms through MCP servers. Read-only access comes from existing servers. For writes I built my own, because the safety rules had to be enforced by the server and not left to a prompt.

## Design decisions

### Read and write are separate servers
A reporting agent gets the read server only. The write server is given to the one agent that applies approved changes. An agent cannot misuse a tool it does not have.

### Dry run by default
Every mutating tool takes a `live` flag that defaults to false. Without it, the call runs the platform's native validate-only mode: nothing is created, and the response lists the operations and any validation errors. The agent shows that preview to the human, and the approved call repeats it with `live`.

### A kill switch outside the agents
One environment variable forces every write into a dry run, whatever the call says. The response is flagged so the agent knows the write did not happen. Writes can be frozen without editing a single agent.

### Pinned accounts
A default account is set in the environment, and an optional allow list rejects any account outside it before the API client is even built. An agent cannot drift into the wrong ad account through a parameter.

### Bounded blast radius
- Operations per live call are capped. Larger changes must be split into batches.
- Destructive tools report what they would remove in the dry run (for example, the parent campaign and how many keywords and ads go with an ad group), and can require the expected parent ID before they run.
- New campaigns are always created paused, even if the input says enabled. A human turns them on.

### Inputs are validated before any query is built
IDs must be digits only, enum values must match a known set, and free text is escaped before it goes into a query. A model's output is treated as untrusted input.

### Two levels of tools
Atomic tools (pause keywords, add negatives, change a bid) for precise edits, plus a few high-level tools for common jobs, such as importing a bulk editor file with a preview first. The agent uses the high-level tool when one exists, so a routine job is one reviewed call instead of many small ones.

## How the teams use them

| Server | Used by | Write path |
|---|---|---|
| Analytics (data and admin) | Reports, watchdogs, the website team | Admin changes need an explicit confirm flag |
| Search Console | Reports, SEO and AEO watchdog | Read only |
| Tag Manager | Tracking checks | Publishing needs explicit human approval |
| Ads read | Weekly performance, budget proposals | Read only |
| Ads write | Budget manager, publisher | Dry run, human approval, then `live` |
| CRM connector | RevOps team, meeting intelligence | Small writes only; bulk writes go through the single writer |
