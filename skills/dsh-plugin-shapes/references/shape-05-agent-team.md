## Shape 5: Agent Team task-board plugin (`ctx.agentTeams`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that reads or changes a subagent tree's shared Team task board —
creating tasks, assigning and completing them, and switching Team mode for
a root Session. Confirmed against `docs/subsystems/agent-team.md`'s
generated Cordis surface (`TeamService`, `packages/team/agent-team`). Team
membership is the ordinary subagent tree (Shape 6): teammates are named
subagents, and members exchange messages through
`ctx.subagents.sendMessage`. The Team service does not spawn, message,
interrupts, or rosters members, and task changes do not wake idle agents
or end inbox waits — send an explicit message when an agent must act on a
task update.

Every method takes the acting `Agent` as an explicit first argument (the
pattern described above, not `ctx.agent`):

```ts
export const inject = ['agentTeams']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'file-followup-task',
    // ...
    async execute(args, exec) {
      if (!exec.agent || !ctx.agentTeams.isEnabled(exec.agent)) {
        throw new Error('Team mode is off for this Session tree')
      }
      const task = await ctx.agentTeams.createTask(exec.agent, {
        /* task text, blockers, advisory write scopes — see CreateTeamTaskRequest */
      }, exec.signal)
      return task.id
    },
  }))
}
```

Confirmed methods: `isEnabled(caller)` (the Team selection shared by the
caller's subagent tree), `setEnabled(agent, enabled, signal?)` (`@Remote`;
only the live root may call it, the selection takes effect before
persistence is awaited, and it neither stops children nor deletes tasks),
`createTask(caller, request, signal?)`, `getTask(caller, id)` (includes a
deleted tombstone), `listTasks(caller)`, and `updateTask(caller, request,
signal?)` (compare-and-set against an expected revision). Both writes can
throw `TEAM_TASK_PERSISTENCE_UNCONFIRMED` when the task is visible but its
durability is unknown — read it back before retrying. New Sessions default
to Team mode off. A task is claimable only while pending and when every
dependency is complete; a rejected claim reports a non-pending status or
unfinished dependencies as `TEAM_TASK_BLOCKED` (ownership checks run
first). A corrupt task-board projection rejects reads and mutations with
`TeamError` `TEAM_STATE_CORRUPT` while Team mode can still be switched.
Pending and in-progress tasks report advisory write-scope overlap
warnings against other in-progress tasks; completed and deleted tasks
report none, and warnings never block. `TeamTaskView` carries `ownerId` and, for owners named at
assignment, `ownerName`; display `ownerName ?? ownerId`.

**Honesty note:** the exact field shapes of `CreateTeamTaskRequest` and
`UpdateTeamTaskRequest` are declared in `packages/team/agent-team/src/types.ts`
and not restated in the doc; task operations and limits are owned by
`packages/team/agent-team/README.md`, which this skill did not read. Read
both before constructing a request or writing error handling, and log
friction via `hedgehog friction add` if they're still thin.
