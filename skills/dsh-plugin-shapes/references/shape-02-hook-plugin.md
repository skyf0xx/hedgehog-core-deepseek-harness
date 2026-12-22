## Shape 2: Hook plugin

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that observes or intercepts framework activity rather than
exposing a new callable. Registers on a Cordis event or a durable
session-event type via `ctx.on`, inside function-form `apply`.

**Confirmed Cordis-level events** (per `docs/user/develop/framework/events.md`
at the tag pinned above): `agent/pre-step`, `agent/request-error`,
`tools/result`, `session/event`. `agent/pre-step`'s payload carries the
step's captured `modelSelection`, retained across retries.

**`agent/request` is deprecated.** It is gone from the generated `core.md`
catalog and `events.md`'s list; `llm-streaming.md` keeps it only for
existing listeners, which may change request controls such as sampling but
must preserve provider, model, and explicit reasoning effort. Don't write a
new `agent/request` listener. A plugin that changes the model records a
Session selection with `agent.model.select(...)` before the next step (see
the Agent-passing section below).

**Confirmed as of `dsh-v0.1.7-rc.1`, per `docs/subsystems/core.md`:**
`agent/created` (serial mode) — fires once an entered agent is ready for
per-agent initialization after factory setup; listeners run in order and
are awaited before creation resolves, and a throw or rejection fails
creation and skips later listeners:
```ts
export function apply(ctx: Context) {
  ctx.on('agent/created', async ({ agent, source, signal }) => {
    // per-agent initialization; must not await agent.whenIdle() or its own owner's disposal
  })
}
```
`agent/created` is the confirmed name; `agent/session-start` is
unconfirmed. `agent/disposed` (emit mode, fires after driver quiescence and
scoped-registration unwind) is also confirmed in the same doc, for the
symmetric teardown case.

**Confirmed durable session-event types** (delivered through the
`session/event` Cordis event, not separate `ctx.on` names of their own):
`turn/*`, `step/*`, `tool/call`, `tool/result`, `compaction/*`.

Basic listener pattern:
```ts
ctx.on('event-name', (payload) => {
  // Handle the event.
})
```

Listener failure and removal semantics (`upgrade-guide/v0.2.3-alpha.3`):
`ctx.emit()` runs every listener, then throws one `AggregateError`
(`.errors` in listener order) when any threw synchronously; a listener's
returned promise that rejects is logged at error level through that
listener's logger instead of escaping. A listener unregistered before its
turn in an active dispatch no longer runs, in every dispatch mode; a
`waterfall` chain continues at the next listener. Handle your own errors
inside the listener.

Emission pattern (a plugin can emit its own events, not just consume
framework ones):
```ts
ctx.emit('event-name', payload)
```

Bail mode — short-circuits on the first listener that returns a
non-null result, useful for a hook that can veto or replace something:
```ts
ctx.on('some-check', (input) => {
  if (shouldBlock(input)) return 'blocked'
})
```

Waterfall mode — each listener can transform the value before it reaches
the next, useful for a hook that rewrites content in a pipeline:
```ts
ctx.on('my-plugin/transform', async (_input, next) => {
  const downstream = await next()
  return downstream.trim()
})
```

Type-safe custom events, via TypeScript declaration merging on Cordis's
own `Events` interface:
```ts
declare module '@deepseek-ai/cordis' {
  interface Events {
    'my-plugin/ready': (payload: { id: string }) => void
  }
}
```

The same declaration-merge pattern types a plugin's auxiliary LLM request
purpose. `GenerateOptions.purpose` accepts only keys of
`LlmRequestPurposeMap` (`@deepseek-ai/dsh-llm/types`, one of `core.md`'s six
canonical merge maps); the shared package declares none, so a plugin that
calls the LLM for its own purpose declares it, and one reusing `compaction`
or `session-title` type-imports `@deepseek-ai/dsh-compaction-basic` or
`@deepseek-ai/dsh-session-title-llm`:
```ts
import type {} from '@deepseek-ai/dsh-llm/types'

declare module '@deepseek-ai/dsh-llm/types' {
  interface LlmRequestPurposeMap {
    'my-plugin-purpose': true
  }
}
```

A concrete, doc-given example hooking a real framework event:
```ts
export function apply(ctx: Context) {
  ctx.on('tools/result', (exec, result) => {
    console.log(`[tool] ${exec.name}(${JSON.stringify(exec.arguments)})`)
  })
}
```

**Tool-interception waterfalls — confirmed per `docs/subsystems/tools.md`.**
`events.md` lists only the framework-level events above; the tool
pipeline's own events live in `tools.md`'s generated `tools/*` section.
`ctx.tools.execute(input: ToolBatchInput)` runs a complete raw
model-call batch against the entries of the Agent's selected root
`ToolRegistry` (native or PTC, selected through `ctx.tools.setRoot()`; a
registry owns no batch execution). Every parsed call goes through the
shared `ToolExecutionPipeline`, which runs it through `tools/pre-execute`
→ registered monotonic guards → `tools/execute` → content projection →
`tools/post-execute` → optional `finalizeContent` → `tools/result`. All
four hook points below are scope-filtered: an agent-scoped listener sees
only that agent's calls. Each `ToolExecution` carries the `definition`
its call resolved, so a policy reads `exec.definition` instead of looking
the name up again through `ctx.tools.get()`; `host` is the call's
execution target (undefined for the local host). Implementing a root
registry is registry authoring, not a hook plugin — read `tools.md`'s
"Tool registries, roots, and model steps" first.

- **`tools/pre-execute`** (waterfall) — `(exec: ToolExecution, next) =>
  Promise<PreToolDecision>`. Allow, deny, cancel, or ask before dispatch;
  `next()` delegates to allow. Arguments cannot be rewritten here — history,
  audit, UI, and execution must agree.
- **`tools/execute`** (waterfall) — `(exec: ToolDispatchExecution, next) =>
  Promise<ToolExecutionResult>`. Around-dispatch wrapper for timeout, retry,
  or metrics; a wrapper may change only `exec.signal`.
- **`tools/post-execute`** (waterfall) — `(exec, result, next) =>
  Promise<PostToolDecision>`. Accept, replace content *or* value (never
  both), attach `additionalContexts`, or `block` with corrective feedback.
- **`tools/change`** (emit, no payload) — the available tool set changed.
  Deliberately unfiltered: a scoped listener sees every change.

`tools/ptc-dispatch-log` (waterfall) is also confirmed, but only rewrites
the durable-log copy of a `run_code` sub-dispatch — reach for it only when
building a spill/redaction policy for PTC logs.

```ts
export function apply(ctx: Context) {
  ctx.on('tools/pre-execute', async (exec, next) => {
    if (exec.name === 'bash' && isDestructive(exec.arguments)) {
      return { kind: 'ask', reason: 'Destructive shell command',
        displayReason: { en: 'This command deletes files. Allow it once?' } }
    }
    return next()
  })
}
```

`PreToolDecision` is `{ kind: 'allow' } | { kind: 'deny'; reason: string;
info?: ToolErrorInfo } | { kind: 'cancel' } | { kind: 'ask'; reason?:
string; displayReason?: { en: string; [locale: string]: string } }` —
`reason` on `ask` is the audited approval reason, `displayReason` the
localized prompt text. `ask` proceeds only when an approval service
returns `allowed-once`; a missing approval channel, a non-grant, or an
agent-less call becomes a denial. Async gates must observe `exec.signal`.
`PostToolDecision` is `{ kind: 'accept'; content?; additionalContexts? } |
{ kind: 'accept'; value; additionalContexts? } | { kind: 'block'; feedback;
info?: ToolErrorInfo; additionalContexts? }` — `info` is the blocked
result's structured error identity. A guard registered with
`ctx.tools.guard(guard)` returns `undefined`, a denial reason string, or a
`ToolGuardDenial` (`{ reason, info? }`) whose `info` becomes the failed
result's structured error; it can never allow.

**Honesty note:** don't invoke an extension-point string that isn't in
the confirmed lists above or in a doc you've just re-fetched; if a
plugin's intent needs a hook point these lists don't cover, that's a gap
in DSH's own docs (or a signal the event doesn't exist yet), not
something to fill by guessing a plausible-sounding name. Log it with
`hedgehog friction add` and pick a confirmed event or a different shape
instead. `ToolExecution`'s full field list (`callId`, `rootCallId`,
`name`, `arguments`, `agent`, `toolSet`, `signal`, …) is in `tools.md`'s "Execution"
section — read it there rather than assuming a field exists.
