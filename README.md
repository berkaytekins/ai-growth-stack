# AI Growth Stack

> The agent teams I built to run growth, from creative production to CRM operations.

`70+ agents` · `6 tool repos` · `6 languages` · `one governance model` · `a human approves every shared write`

Every layer of the funnel has its own agent team. The teams share one set of rules about who may read, who may propose and who may write. This repo is the map. Each linked repo explains one team: what it was built for and how it works.

## The stack

```mermaid
flowchart TB
  subgraph ATTRACT[Attract]
    A1[Website case study]
    A2[Multilingual website agent team]
  end
  subgraph ACQUIRE[Acquire]
    B1[Paid acquisition agents]
  end
  subgraph MEASURE[Measure]
    C1[Marketing intelligence agents]
  end
  subgraph CONVERT[Convert]
    D1[Sales meeting intelligence]
  end
  subgraph OPERATE[Operate]
    E1[RevOps agent team]
  end

  ATTRACT --> ACQUIRE --> MEASURE --> CONVERT --> OPERATE
  MEASURE -. weekly findings .-> ATTRACT
  MEASURE -. performance and LTV .-> ACQUIRE

  CONNECT[[Connect: custom MCP servers for analytics, tags and ads]]
  GOVERN[[Govern: permission levels, shadow mode, single writer, approval gates]]
  OPERATE --- CONNECT
  CONNECT --- GOVERN
```

| Layer | Team | What it does |
|---|---|---|
| **Attract** | [solarvis-website-case-study](https://github.com/berkaytekins/solarvis-website-case-study) <!-- scan:allow --> | A 6-language product website, designed and built end to end: information architecture, design system, i18n, SEO and AEO architecture, first-party attribution |
| **Attract** | [multilingual-website-agent-team](https://github.com/berkaytekins/multilingual-website-agent-team) | An orchestrator and its subagents run that website in 6 languages, and a content team takes a blog post from keyword research to a pull request |
| **Acquire** | [paid-acquisition-agents](https://github.com/berkaytekins/paid-acquisition-agents) | Video, image and voiceover production in 6 languages, publishing after approval, weekly performance, a power-curve LTV forecast and budget proposals |
| **Measure** | [marketing-intelligence-agents](https://github.com/berkaytekins/marketing-intelligence-agents) | Weekly reports, an SEO and AEO watchdog, AI answer engine outreach and an app store (ASO) intelligence module |
| **Convert** | [sales-meeting-intelligence](https://github.com/berkaytekins/sales-meeting-intelligence) | Meeting summaries, CRM qualification briefs and a rule engine that fills in meeting outcomes |
| **Operate** | [revops-agent-team](https://github.com/berkaytekins/revops-agent-team) | A 24-agent team that keeps a CRM clean: specialists propose, a verifier checks, a human approves, one writer applies |
| **Connect** | [this repo](docs/mcp-design.md) | The design decisions behind the custom MCP servers the teams use |
| **Govern** | [this repo](docs/guardrails.md) | The governance model every team follows |

## Guardrails

Agents are fast and confident, and they are confident when they are wrong too. So every team runs under the same rules. The details are in [docs/guardrails.md](docs/guardrails.md).

1. **Permission levels.** Most agents read and propose. Some write only to fields, notes and tasks they own. Shared data changes only through a batch a human approved. Human-only actions (delete, merge, message a customer, publish, change budgets or consent) are never done by an agent.
2. **Shadow mode first.** A new agent only logs what it would do, next to what the human actually decided. It earns write access when the two agree often enough.
3. **One writer.** Agents that find problems do not fix them. A single executor applies approved changes, so there is exactly one place where writes happen.
4. **Scripts compute, LLMs explain.** Numbers come from queries and scripts. The model reads them and explains what they mean. It never estimates a count.
5. **Approval is a return value.** A subagent cannot ask the human. It stops and returns `APPROVAL NEEDED` with what it wants to do. The orchestrator asks, then resumes the same agent with the answer.
6. **Everything is logged.** Every write is recorded with its before value, so a batch can be traced and reversed.

## Connect: custom MCP servers

The teams reach analytics, tag management and ad platforms through MCP servers. For the write side I built my own, because the safety rules had to live in the server and not in a prompt. In short:

- **Read and write are separate servers.** An agent that only reports never sees a write tool.
- **Dry run by default.** Every mutating tool validates without changing anything unless the call explicitly says `live`.
- **A kill switch.** One environment variable turns every write into a dry run without touching any agent.
- **Bounded blast radius.** Allowed accounts are pinned, operations per call are capped, destructive tools first report what they would remove, and new campaigns are always created paused.

More in [docs/mcp-design.md](docs/mcp-design.md).

## How a new agent gets built

1. **Pick the simplest layer.** If a fixed rule in the CRM or a workflow can do it, there is no agent. Judgment on a schedule gets a scheduled agent. Several independent jobs that end in one decision get an orchestrated run.
2. **The spec is the prompt.** Each agent is one reviewed file: purpose, inputs, allowed writes per permission level, outputs, when to stop and ask, and how its shadow period is measured.
3. **Roll out in stages.** Created disabled, run by hand a few times, then shadow mode, then promotion.

More in [docs/operating-model.md](docs/operating-model.md).

## Toolbox

Claude Code (subagents, hooks, skills, headless runs) · Claude Opus, Sonnet and Haiku · Codex workers · MCP (custom and third-party servers) · n8n · HubSpot · GA4, Search Console and Tag Manager · Google Ads and Meta Ads · Stripe · ElevenLabs · Remotion · Semrush · Slack · Notion · Next.js and Vercel · GitHub

---
*Tool showcases. The code is private; each repo explains what the tool does and how it works.*

Built by Berkay Tekin · [LinkedIn](https://www.linkedin.com/in/berkay-tekin/)
