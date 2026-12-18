# Guardrails

Every team in the stack follows this model. The individual repos show how each team applies it.

## Why a shared model

An agent returns its mistakes in the same confident tone as its findings. One wrong batch can move hundreds of CRM records, publish a page in the wrong language or shift ad budget. I did not want safety to depend on each prompt being perfect, so the rules sit in layers: what each agent is allowed to call, what a hook blocks, what a human approves, and what gets logged.

## 1. Permission levels

| Level | What the agent may do | Approval |
|---|---|---|
| **Read** | Read, report, propose | None |
| **Own** | Write to fields it owns (an `ai_*` prefix), add notes, create tasks | None after shadow mode, with a cap per run. More than the cap needs approval |
| **Shared** | Change shared data: lifecycle stage, owner, deal stage, amount, country, language, associations | A human approves the batch every time |
| **Human-only** | Delete or merge records, send anything to a customer, publish a website or tag container, change ad budgets or campaigns, change consent | **Never by an agent.** The agent lists it, a human does it |

Agent-owned fields carry their own prefix so they are easy to filter, report on and remove if an agent is retired.

## 2. Shadow mode and promotion

```mermaid
stateDiagram-v2
  [*] --> Disabled: spec written
  Disabled --> Shadow: three manual test runs look right
  Shadow --> Shadow: logs proposals next to human decisions
  Shadow --> Suggest: agreement at or above 85% and zero human-only attempts
  Suggest --> AutoWrite: humans accept suggestions consistently
  AutoWrite --> Shadow: two misses in review
  Shadow --> Paused: spec needs a rewrite
```

- **Shadow:** the agent writes only its run log. Every proposal sits next to what the human actually did.
- **Promotion:** at least two weeks in shadow, enough decisions to judge, agreement at 85% or higher, and no attempt at a human-only action.
- **Demotion:** an agent that misses twice in the monthly review goes back to shadow or is paused.

## 3. One writer

Agents that find and propose never write. Each write surface has exactly one owner:

```mermaid
flowchart LR
  F1[Finder agents] -->|batch file| V[Independent verifier]
  V -->|verdict| H{Human}
  H -->|approved rows| W[Single writer]
  W --> SYS[(Production system)]
  W --> LOG[(Write log)]
```

One writer means one place to audit, one place to throttle and one place to stop. It also means two agents can never race on the same record.

## 4. Scripts compute, LLMs explain

Numbers come from a query or a script that the run cites. The model reads them and says what they mean, which actions follow, and who owns each action. A model never estimates a count. If two numbers disagree, the agent reports the gap instead of picking one.

## 5. Approval as a return value

Subagents cannot talk to the human. When a job needs a decision, the subagent stops and returns it:

```mermaid
sequenceDiagram
  participant H as Human
  participant O as Orchestrator
  participant S as Subagent
  O->>S: brief (goal, scope, files, return format)
  S-->>O: APPROVAL NEEDED: what, why, before and after
  O->>H: one self-contained question
  H->>O: approve or change
  O->>S: resume the same agent with the answer
  S-->>O: done, with evidence
```

Approval lives in one place (the orchestrator), and the subagent keeps its context when it resumes.

## 6. Every change is logged and reversible

- Each write is appended to a log with the record ID, the property, the before value and the after value.
- A batch row is written only if the live value still matches its `before`. If someone changed the record in the meantime, the row is skipped and reported as drift.
- Because every row keeps its before value, a batch can be reversed by applying it the other way round.
- Logs and committed files use record IDs, never names, emails or phone numbers.

## 7. Defense in depth

| Layer | What it stops |
|---|---|
| Tool list per agent | An agent cannot call a write tool it was not given |
| Prompt rules | The agent knows its permission level, its scope and when to stop |
| Pre-tool hook | Blocks writes by the wrong role, printing secrets, git commits and recursive deletes |
| Deny rules for headless runs | Hooks defined in agent files do not run in non-interactive sessions, so scheduled runs start with explicit deny rules |
| Server-side limits | The MCP servers enforce dry run by default, a kill switch and caps (see [mcp-design.md](mcp-design.md)) |
| Human gate | No shared-data change is applied without approval, no human-only action is done by an agent |

## 8. Stop conditions

Every agent stops and returns early when:
- a count moves more than 50% against the last log for the same check,
- every query errors or comes back empty,
- the job would need a human-only action or another agent's write surface,
- the record was last written by a system that will overwrite the change.

A run always ends with one status line: `ok`, `proposals only`, `stopped: <reason>` or `failed: <error>`. Silence is not success: the weekly report lists the last successful run of every agent.
