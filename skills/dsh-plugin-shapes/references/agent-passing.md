## Agent-passing and `agent.inbox`

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


**`ctx.agent` does not exist.** Callers pass the Agent explicitly.
Confirmed against `docs/subsystems/core.md`'s `ctx.agents` (`AgentRegistry`)
section — there is no `ctx.agent` getter anywhere in it. A plugin that
reads `ctx.agent` fails to compile against the pinned tag.

**Two ways to get an `Agent`, per `docs/subsystems/core.md`:**

1. **Explicit parameter.** A call that needs an Agent takes it as an
   argument. This is the pattern
   throughout every doc-verified service below (`ctx.agentTeams`,
   `ctx.subagents`, `ctx.workflowEngine`) — every method that needs an
   acting agent takes `agent: Agent` explicitly rather than reading it
   ambiently. Design your own hook or service the same way: if a callback
   needs "the agent driving this," take it as a parameter, not from `ctx`.

2. **`ctx.agents.currentInitiator()` / `ctx.agents.requireInitiator()`**,
   for the case an explicit parameter genuinely isn't available (logging,
   tracing, metrics, host attribution) — the process-local initiator
   carried through the current asynchronous driver chain:
   ```ts
   export const inject = ['agents']
   export function apply(ctx: Context) {
     ctx.on('tools/result', () => {
       const agent = ctx.agents.currentInitiator() // Agent | undefined
       // requireInitiator() instead, if absence should throw
     })
   }
   ```
   Per the doc: "Ambient presence is neither liveness proof nor
   authorization" — don't use either method as an authorization check;
   they're for attribution only.

**`ctx.agents` also creates and looks
up agents**, not just attribution reads. A plugin that needs to spin up a
fresh agent (a background-job or workflow plugin's own subordinate agent,
for example) has a doc-verified path:

```ts
export const inject = ['agents']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'spawn-worker',
    async execute() {
      const handle = await ctx.agents.create({
        /* shared identity, session seed/metadata, agent options, setup —
           see CreateAgentOptions in core.md */
      })
      return handle.agent.id
    },
  }))
}
```

Confirmed methods: `create(options: CreateAgentOptions): Promise<AgentHandle>`
(construct a fresh agent and session through the registered factory,
returning a handle the owner can tear down), `resume(options:
ResumeAgentOptions): Promise<AgentHandle>` (load a persisted session and
resume an agent on it — rejects if persistence isn't configured), `get(id:
SessionId): Agent | undefined` (look up a live agent by id), `list():
Agent[]` (every live agent, registration order), and
`turnBoundaryOf(session): TurnBoundaryProjection` (the Session's recorded
`openTurnStartSeq`, `lastStepStartSeq`, `lastStepBoundary`, and `lastTurn`,
without a live Agent; don't mutate the returned value).
`createFromData(data: SessionData, options: CreateAgentFromDataOptions):
Promise<AgentHandle>` builds an agent on writable Session data the caller
acquired from `ctx.sessionData` (`options.mode` is `create` for new data,
`restore` for opened stored data); the registry owns `data` from the call
on and closes it on every failure and at agent teardown. A fork passes
`seed` plus `parentSource: { sessionId, endSeq }`, the parent whose first
`endSeq` stored events the seed reproduces.
`CreateAgentOptions` carries no parent field: the caller Context owns the
returned handle's lifetime, and subagent ancestry belongs to Shape 6's
subagent tree. `ctx.agentLoop` (`AgentLoop`, a separate confirmed
service — `inject = ['agentLoop']`) registers the factory these calls
delegate to; its only public creation method is `create(id, options,
meta)`, a convenience over `ctx.agents.create`. `createAgent`, `resume`,
and `createFromData` are private to the loop and the declarative `agents`
config is gone, so create and resume through `ctx.agents` from the
owning Context.

**Honesty note:** `register(agent)`, `enter(agent)`, and
`announce(agent, source, signal?)` are also confirmed methods on
`ctx.agents`, but the doc frames them as an "advanced ordered-lifecycle
primitive" for a plugin implementing its own `AgentFactory` via
`setFactory()` — "ordinary callers use `register`" is the doc's own
guidance for `enter`, and `register` itself is for recording an
already-constructed agent, not the common case. Reach for `create`/
`resume` above unless a plugin's whole purpose is providing an alternative
agent factory (the Shape 4 class-form pattern, applied to
`AgentFactory`); `CreateAgentOptions`, `ResumeAgentOptions`, `AgentHandle`,
and `AgentFactory`'s exact field shapes aren't transcribed here — read
`docs/subsystems/core.md`'s `ctx.agents`/`ctx.agentLoop` sections and
`packages/core/agent-loop/src/index.ts` directly before constructing one.

**Confirmed `ctx.agentDefaultModel`** (`AgentDefaultModelConfig`, a small,
separate service) owns the default model selection independently of any
Host or transport: `currentSelection(): ModelSelection` and `async
saveSelection(next: ModelSelection): Promise<void>`. Saves commit in
submission order; a failed save rejects its own caller without blocking
later saves. `ModelSelection` is `{ provider: string; model: string;
reasoningEffort?: ReasoningEffortId }` (`core.md`).

**`agent.model` — per-Session model selection (`dsh-v0.2.2-rc.3`).** Each
`Agent` exposes a readonly `model: Model` with two confirmed methods:
`current(): Readonly<ModelSelection> | undefined` (the choice the next step
uses — a recorded choice, then the last request, then the Agent's live
`options`; it neither starts a step nor changes a prepared one) and
`select(selection: Readonly<ModelSelection>): void` (records a complete
choice as a `model/selection` event for future steps; omitted effort
follows adapter defaults; an equal recorded choice is a no-op). The caller
owns availability and capability validation. This replaces switching routes
from the deprecated `agent/request` hook:
```ts
ctx.on('agent/pre-step', async (payload, next) => {
  const { agent, modelSelection } = payload
  if (modelSelection.model !== 'deepseek-v4-flash' && shouldDowngrade(agent)) {
    agent.model.select({ provider: modelSelection.provider, model: 'deepseek-v4-flash' })
  }
  return next()
})
```
A selection recorded during `agent/pre-step` applies to the following step,
not the step already captured in `modelSelection`. The `modelSelection`
Session projection (`lastUsed`, `next`) is its client view; the Agent model
API's selection-precedence and resume rules are owned by
`packages/core/agent/README.md`, which this skill did not read.

**`agent.inbox` — the `Inbox` type, not a runtime class.** Per the same
release's notes ("Inbox API 调整" / "Inbox API changes"): "Make `Inbox` a
type-only interface instead of an exported runtime class. Plugins access
pending messages through `agent.inbox`; `hasPending` and `claim` are no
longer public API." Confirmed against `core.md`'s `Agent`/`Inbox`
interfaces: `Agent.inbox` is a readonly property (`readonly inbox: Inbox`),
and `Inbox` exposes `nextTurn`/`nextStep` (readonly arrays) plus
`clear()`, `append()`, `prepend()`, `replace()`, `remove()`, and `splice()`
— no `hasPending` or `claim` anywhere in the interface:

```ts
function inspectInbox(agent: Agent) {
  const pending = [...agent.inbox.nextTurn, ...agent.inbox.nextStep]
  agent.inbox.append('next-turn', someUserMessage)
}
```

**Honesty note:** `Agent`, `Inbox`, `InboxTarget`, and `UserMessage` are
declared in `packages/core/agent/src/types.ts` per `core.md`'s own
"Source" lines — not in `@deepseek-ai/cordis` (that package owns `Context`
and `Service`, per Shape 4's confirmed imports). The doc does not state
which published npm package re-exports these agent types, or under what
name. Don't guess an import specifier for `Agent`/`Inbox`/`InboxTarget`/
`UserMessage` — check the actual `dsh` / `dsh-agent-*` package's exports at
the pinned tag (or the generated `.d.ts` in `node_modules` after `pnpm
install`) before writing the import line, and log friction via `hedgehog
friction add` if the published package doesn't cleanly re-export them.

Don't `import { Inbox } from ...` expecting a constructible class
regardless of where you resolve the type from, and don't call
`agent.inbox.hasPending()` or
`agent.inbox.claim()` — neither exists at this tag. Claiming (removing the
proposed batch at a step boundary) is loop-internal
(`ReactLoopInbox`) and, per the doc, explicitly "not part of `Agent.inbox`."
A plugin that needs to react to a message leaving the inbox listens for
the `agent/inbox/claimed`, `agent/inbox/inserted`, or `agent/inbox/discarded`
events (Shape 2's `ctx.on` pattern) instead of polling or claiming.

The `Agent` interface's other members most plugins reach for:
`agent.followup(message)` (queue an ordinary follow-up turn),
`agent.steer(message)` (submit steering for the nearest step boundary),
`agent.inject(message)` (queue model-facing context for the next pre-step
without waking the driver), `agent.send(message, target, wakeup)` (the
unified primitive the three aliases above are built on), `agent.cancel(cause,
options)`, and `agent.whenIdle()`. These match the signatures in
Shape 3's `agent.followup()` / `agent.steer()` mentions — that shape's
honesty note about unconfirmed exact signatures is now resolved by this
section for `followup`/`steer`/`inject`/`send`; what Shape 3 still leaves
unconfirmed is only `ConversationNodeDefinition`, the Web Client
contribution point.
