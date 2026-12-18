# Operating model

How an agent goes from an idea to a teammate that runs on its own.

## 1. Pick the simplest layer

| Question | Layer |
|---|---|
| Can a fixed rule do it, triggered by an event? | A CRM workflow or an n8n flow. **No agent** |
| Does it need judgment, research or several tools, on a schedule? | A scheduled agent |
| Is it several independent jobs that end in one decision? | An orchestrated run: one coordinator, several workers, approval before anything changes |

An agent that does what a workflow could do is cost and risk for nothing. Several tools in the stack, like the meeting outcome engine, use no LLM at all on purpose.

## 2. The spec is the prompt

Each agent is a single file, reviewed in git. The schedule points to the file instead of carrying the prompt inline, so every change to an agent's behavior shows up as a diff.

| Field | Content |
|---|---|
| Purpose | One sentence |
| Owner and reviewer | Who reads the output, who approves changes |
| Layer and trigger | Scheduled, orchestrated or on demand |
| Inputs | Servers and files it reads |
| Allowed writes | Exact fields, objects and files, with the permission level of each |
| Output | Run log, note, task, report, draft pull request |
| Stop and ask | Conditions that pause the run |
| Shadow mode | Start date and how agreement is measured |
| Model and effort | Which model family and why |

## 3. Match the model to the job

- **Opus:** rule design, verification, orchestration. The places where a mistake is the most expensive.
- **Sonnet:** defined analysis and most specialist work.
- **Sonnet at low effort:** mechanical executors whose real work is done by a script.
- **Haiku:** frequent, high-volume classification. If its agreement in shadow mode stays low, it moves up.

Model versions are pinned to exact IDs, not aliases, so an upgrade is a deliberate change with a line in the history.

## 4. Roll out in stages

1. Write the spec.
2. Create the schedule disabled. Run it by hand three times and read the logs.
3. Shadow mode: read and propose only, every proposal logged next to the human decision.
4. Promote to writing its own fields when agreement is high enough and there were no human-only attempts.
5. Review monthly: acceptance, reverted changes, cost. An agent that misses twice is paused.

## 5. How a run reports back

Every subagent ends with the same block, and the orchestrator rejects a return that misses a field or cites no evidence:

```
Task: <queue item + one sentence>
Result: done | partial | stopped: <reason>
Findings: <at most 7 bullets, with record IDs>
Batch: <path or none> · <rows> · <permission level>
Human work: <items only a person can do, or none>
Needs decision: <questions for the human, or none>
Next agent: <name and why, or none>
Evidence: <queries, scripts, files written>
```
