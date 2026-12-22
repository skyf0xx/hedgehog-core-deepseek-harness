## Shape 7: Background job plugin (`ctx.jobs`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


`ctx.jobs` is an **abstract seam**, not a ready-to-call service by
default — per `docs/subsystems/jobs.md`: "Subclass, implement the
abstract methods, and load the subclass as a plugin — it registers as
`ctx.jobs` (one implementation per context; loading a second throws)."
The doc names the package for the Service Definition contract as
`dsh-jobs` (`packages/jobs/jobs`), and confirms a ready-made concrete
provider already exists: `dsh-jobs-local`'s `LocalJobRegistry` (process-local,
with a configurable `maxConcurrentJobsPerOwner`, default `10`). **Load
`dsh-jobs-local` and use `ctx.jobs` directly** rather than subclassing
`JobRegistry` yourself, unless the plugin's whole purpose is providing an
alternative job backend (the class form from Shape 4, applied to this
specific abstract contract — same shape, just a different base class):

```ts
export const inject = ['jobs']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'start-long-task',
    async execute(args) {
      const id = ctx.jobs.start(/* spec: identity, owner session id, output sources, synchronous starter */)
      return id
    },
  }))
}
```

Confirmed methods on `ctx.jobs`: `start(spec)`, `list(caller?)`,
`get(id, caller?)`, `read(id, caller?)` (consumes the ring from the
model's own cursor), `readAt(id, from, caller?)` (non-consuming, resumes
from a prior read's offset), `kill(id, caller?, reason?)`,
`wait(id, timeoutMs, caller?, signal?)`, `remove(id, caller?)`,
`attachController(name)` — each optional `caller` a `SessionId`, not an
`Agent` (ownership is fenced by session id, not by an explicit-agent
pass). Rather than callback-style `onJobDone`/`onJobsChanged` listeners,
consumers subscribe to one filtered `events` stream carrying lifecycle
events (`registered`, `progress`, `stopping`, `removed`, `settled`) and
`output` events (id + new ring total only, so an observer schedules its
own `readAt`). "Access control relies on owner authorization, not id secrecy," per the
doc; ids are `<kind>-<short-uuid>` (16 lowercase hex characters after the
kind), not sequential. A job controller (something that can
read/stop jobs for a scope of owners) calls `attachController(name)` —
`start` refuses work for an owner no attached controller serves.

The starter (`spec.run`) receives a `JobHandle` — `{ id, append(text,
options?), updateProgress(line) }` — instead of returning a
`readOutput()` closure: a streaming producer calls `handle.append()` as
output arrives, and `updateProgress()` replaces the live progress line.
A job whose result is a single value rather than a stream (a subagent's
report, a workflow's rendered result) returns it as `JobOutcome.result`,
delivered once on the model's next `read()`. `spec.output` can instead
list pull sources (`JobOutputSource`, the subprocess `readFrom` family)
that the registry pumps into the ring on its own cadence — a producer
using pull sources folds nothing into `done`.

`JobOutcome` and the settled `JobView` carry an optional `exitCode`, the
exit code of the process a producer ran; a nonzero code on a `completed`
job means the command reported failure while the job itself finished.

**Session lifecycle records (`dsh-v0.2.1-alpha.3`).** Owned jobs publish
log-only `job/registered` and `job/settled` records in their original owner
Session, paired by the globally unique `jobId`; `JobRegisteredData` carries
`jobId`, `owner`, `kind`, `label`, `startedAt`, and an optional `toolCall`
(`JobToolCall`: `callId` plus `rootCallId`), and `JobSettledData` adds
`finishedAt`, `status`, `cause`, `producerReported`, and optional `detail`.
`JobSpec` gained an optional `toolCall?: JobToolCall`. `job/settled` may
follow `turn/end`, and app teardown can drop it, so a missing settlement
means incomplete — never invent a finish timestamp. `producerReported` means
`done` fulfilled with a terminal outcome and does not certify resource
release.

**Honesty note:** `JobSpec`'s exact fields (including `owner?: SessionId`
and `output?: readonly JobOutputSource[]`), `JobView`, `JobRead`,
`JobOutputRead`, `JobOutcome`, and `JobEvent`'s full variant shapes are
declared in `packages/jobs/jobs/src/types.ts` and the client-safe
`packages/jobs/jobs/src/view.ts`, not fully restated in this skill.
Confirm field names against the doc or source before constructing a
`JobSpec` or handling a `JobEvent`.
