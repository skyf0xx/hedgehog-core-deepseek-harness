## Shape 8: Workflow-scripting plugin (`ctx.workflowEngine`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


Another **abstract seam** (per `docs/subsystems/workflow.md`): "Workflow
Service Definition contract." The confirmed surface is a single method:

```ts
export const inject = ['workflowEngine']
export function apply(ctx: Context) {
  const run = ctx.workflowEngine.start({
    /* script, args, parent agent, optional cancel signal — see WorkflowStartRequest */
  })
  // run.result resolves when the script settles
}
```

A plugin observes workflow execution via the confirmed `workflow/*`
events (Shape 2's `ctx.on` pattern): `workflow/start`, `workflow/phase`
(a `phase(title)` call in the script), `workflow/log` (a `log(message)`
call), `workflow/agent-start` / `workflow/agent-end` (paired by
`agent.seq`, one per `agent()` call the script makes), and `workflow/end`
— which deliberately omits the result value in its payload
(`WorkflowResultInfo`), per the doc's own note.

`WorkflowResult.errorCode` (a `WorkflowErrorCode`) reports the fatal
`WorkflowError` that ended an `error` run; it is absent when the script's
own exception or the engine runtime ended it. The `workflow` tool fails
with that code (such as `AGENT_CAP`), with `RUN_FAILED` for an `error`
run without one, and with `CANCELLED` for a cancelled run.

**Honesty note:** `WorkflowStartRequest`, `WorkflowRun`, and the script
language itself (what a workflow script's body can actually contain
beyond `agent()`, `log()`, and `phase()` calls) are not covered by this
skill — `docs/subsystems/workflow.md` and its package source are the
place to confirm those before writing a script or a plugin that
constructs `WorkflowStartRequest` by hand.
