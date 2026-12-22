## Shape 12: Scheduled-task plugin (`ctx.schedule`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that schedules a future message — a one-shot reminder, a
fixed-rate check, or a calendar recurrence — delivered to an existing
Session or to a Session the Host creates, without keeping any Agent alive.
Confirmed against `docs/subsystems/schedule.md`'s generated Cordis surface
(`ScheduleService`, package `@deepseek-ai/dsh-schedule`) and
`docs/upgrade-guide/v0.2.2-alpha.2/schedule-remote-host-tasks/guide.md`.

Schedule manages **Host tasks by id**: one management API addresses every
task on the Host, regardless of which Session created it. A profile that
lacks the service should be handled with `ctx.get('schedule')` (Shape 4's
optional-dependency pattern) rather than `inject`.

```ts
export const inject = ['schedule']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'remind-later',
    // ...
    async execute(args, exec) {
      if (!exec.agent) throw new Error('remind-later needs a calling agent')
      const task = await ctx.schedule.create({
        title: 'Flaky suite re-run',
        prompt: 'Re-run the flaky integration suite and report.',
        timing: { kind: 'after', after_seconds: 1800 },
        target: { kind: 'session', sessionId: exec.agent.id },
      }, exec.agent.id, exec.signal)
      return task.id
    },
  }))
}
```

`create(request, actorSessionId?, signal?)` stores one task and resolves to
its `ScheduleCatalogEntry`; `actorSessionId` records the acting Agent's
Session as involved (omit it for a human caller). `ScheduleCreateRequest`
is `{ title, prompt, timing, target? }`: `title` is non-empty after trimming
and at most 120 characters, `prompt` is non-empty, and `timing` is a typed
`ScheduleTiming` discriminated on `kind` — `{ kind: 'after', after_seconds
}`, `{ kind: 'at', at }`, `{ kind: 'every', every_seconds }` (≥ 60),
`{ kind: 'daily', daily: { time, time_zone } }`, `{ kind: 'weekly', weekly:
{ time, time_zone, weekdays } }`, `{ kind: 'cron', cron: { expression,
time_zone } }`, or `{ kind: 'rrule', rrule }` (one `DTSTART` line and one
`RRULE` line). Wall-clock kinds require an explicit IANA zone. `target` is
`{ kind: 'session', sessionId }` (an existing Session that is not a
delegated child), `{ kind: 'new_once', create? }` (the default: the first
delivery creates one Session, later deliveries reuse it), or `{ kind:
'new', create? }` (a fresh Session per delivery); `create` takes optional
`cwd` and `agentPreset`. `new` and `new_once` need the embedding's Session
creation provider — SDK compositions without it reject them with
`invalid_rule`. Invalid input throws `ScheduleInputError`. Cancellation is
checked before the durable write begins and does not roll back a write
already in flight.

The other confirmed methods: `list(request?)` (one page `{ items, shown,
total, limit, offset }`; default 100, maximum 500, optional `active`
filter), `catalog()`, `view({ id })`, `history({ id, limit, before? })`
(newest first, `limit` 1-100), `edit(request, actorSessionId?, signal?)`
(`{ id, action: 'update', patch, expectedUpdatedAt? }` — `patch` may change
`title`, `prompt`, `timing`, `target`, or `active` to pause/resume — or `{
id, action: 'delete' }`; a mismatched `expectedUpdatedAt` returns
`schedule_conflict`), `deleteInactive()` (removes `ended` tasks),
`run({ id }, signal?)` (deliver now without moving the scheduled
occurrence), and `deliveryLimits()`. The Session-bound `update`/`delete`
and the root `scheduleView` helper don't exist at this tag. A plugin whose
job is "show or edit the task list" is duplicating shipped UI. A plugin that
needs to react to task changes listens for **`schedule/changed`** (emit, no
payload — refetch rather than expecting a diff). An embedding that owns
Session activation answers **`schedule/resolve-agent`** (waterfall,
`(sessionId, next) => Promise<Agent>`; `next()` uses the Web Session
controller).

**Source delivery (`schedule.md`'s "Source instances",
`packages/schedule/schedule/README.md#source-delivery`).**
`ctx.schedule.submit(id: ScheduleId, candidate: AutomationCandidate):
Promise<void>` delivers an observation (`candidate.text`) to an existing
active task without consuming its scheduled occurrence. It is a local
service method, not a Remote method, and a producer is an ordinary class
that receives a submission callback; build it inside the owning
`ctx.effect`, capturing `ctx.schedule` there, and return a disposer that
stops observation and drains outstanding calls. The promise resolves when
the Session inbox write and the task receipt are both persisted, not when
the model responds. The delivery appends the task's unchanged reminder
framing plus `source_input_json` (treated as observed data, not
instructions). Rejections: `SOURCE_TASK_UNAVAILABLE` (no such task),
`SOURCE_TASK_INACTIVE` (paused or ended), `SOURCE_TASK_BUSY` (executing,
inside the per-target minimum interval, or recovering a previous delivery;
the candidate is neither consumed nor queued), `SOURCE_INPUT_TOO_LARGE`
(`JSON.stringify(candidate.text)` over 10 MiB), `SOURCE_CLOSED`,
`SOURCE_TASK_RECEIVER_UNAVAILABLE` (Schedule not ready or stopping), and
Cordis `INACTIVE_EFFECT` for a disposed caller. A failure can follow inbox
acceptance and `submit` never retries. Timed, manual, and source
deliveries share the 60-second per-task floor, so a source that publishes
at the floor can postpone a timed occurrence indefinitely; bound the
producer's rate.

**Delivery semantics a plugin must not assume away:** one Host timer drives
active tasks; each delivery appends the prompt to the target Session's inbox
and records a receipt (`scheduledAt`, `deliveredAt`, `messageId`,
`targetSessionId`) that acknowledges the durable inbox write, not model
completion. A per-task minimum interval of 60 seconds applies to timed and
manual deliveries. Session inbox persistence precedes the receipt write, so
a crash between them can repeat a delivery — design the prompt to be safe
to receive twice. The Host must be running; `sessionPersistence` is a
load-order requirement of this service. A call whose actor is a delegated
subagent's tool receives `subagent_session` from the shipped model tools.

**Honesty note:** `ScheduleCatalogEntry`/`ScheduleRecord`'s full fields,
`ScheduleEditResult`, `ScheduleRunResult`, and the `at`/`daily`/`weekly`
input shapes are declared in `packages/schedule/schedule/src/types.ts`; the
v2 storage schema and composition rules are owned by
`packages/schedule/schedule/README.md`, which this skill did not read. The
example relies on two doc-confirmed facts: `execute`'s second argument is a
`ToolRunContext`, which extends `ToolExecution` and so carries the optional
calling `agent` and required `signal` (`tools.md`); and `Agent.id` is the
agent's `SessionId` (`core.md`).
