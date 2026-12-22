## Shape 6: Subagent-spawning plugin (`ctx.subagents`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that delegates work to a subagent — a local child Agent or an
external backend (e.g. a Claude Code or Codex provider). Confirmed against
`docs/subsystems/subagent.md`'s generated Cordis surface.

Both one-shot and durable-child delegation go through one overloaded
`startActivation(spec)`, keyed off `spec.delivery` (`'parent'` notifies the
model; `'caller'` only returns the result to the calling code).
`SubagentActivationSpec` extends `SubagentStartRequest` (minus its `label`
and `signal`), so the task fields — `prompt`, `parent`, and the optional
`cwd`, `agentPreset`, `agentOptions`, `outputSchema`, `maxDepth` — sit
directly on the spec beside `provider`, `label`, `delivery`, `signal`, an
optional reserved `childId`, and an optional `name`. There is no nested
`request` object; a plugin written with `startActivation({ ..., request: {
prompt, parent } })` targets a stale tag:

```ts
export const inject = ['subagents']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'delegate-oneshot',
    // ...
    async execute(args, exec) {
      if (!exec.agent) throw new Error('delegate-oneshot needs a calling agent')
      const activation = await ctx.subagents.startActivation({
        provider: 'claude-code',
        label: 'delegate-oneshot',
        delivery: 'caller',
        signal: exec.signal,
        prompt: [{ type: 'text', text: args.task }],
        parent: exec.agent,
        // optional: name, cwd, agentOptions, outputSchema, maxDepth, agentPreset
        // — each capability field requires the matching SubagentCapabilities flag; see doc
      })
      const result = await activation.result // SubagentResult: output (ContentBlock[]), optional structured
      return result.output
    },
  }))
}
```

For a durable local or external child instead of a one-shot caller-only
run, set `delivery: 'parent'` so the result also reaches the model, and use
`activation.childId` for later messaging:
```ts
const activation = await ctx.subagents.startActivation({
  provider: 'claude-code',
  label: 'long-running-helper',
  name: 'helper',
  delivery: 'parent',
  signal,
  prompt,
  parent: parentAgent,
})
// activation.name is the model-facing name ("helper", or "reviewer/helper" under a named creator)
await ctx.subagents.sendMessage(parentAgent, activation.childId, contentBlocks, { signal })
```

**Subagent tree and names (`dsh-v0.2.2-alpha.3`).** Creation ancestry,
runtime ownership, and messaging belong to the subagent tree rooted at the
Session that started it; an ordinary Session fork starts an independent
tree. A requested `name` is 1–32 lower-case letters, digits, or hyphens
starting with a letter, unique among the parent's children, and never
`lead` (the root's name); omission selects the first free `agent-N`.
`SubagentActivation.name` is the slash-separated path from the root when
every creator below the root is named, otherwise the child Session id.
Session ids stay the only identity for routing, authorization, persistence,
and task ownership — names are model-facing references only, and resolving
one grants no authority.

Confirmed methods: `startActivation(spec)` (a spec carrying `childId`
resolves `messageId` on the returned `SubagentActivation`, whose
`dispose()` releases only that activation), `resolveMaxDepth(configured?)`
(resolves a delegation tool's depth policy against the current user
setting), `rootOf(caller)` (the live tree root), `namesOf(agent)`
(`SubagentMemberNames`: `self`, and `parent` for a descendant),
`resolveName(caller, name, signal)` (Session id for `lead`, a full name, or
a Session id; an unmatched slash path throws `AGENT_NAME_NOT_FOUND`),
`waitForTreeWork(root)` (join progressing tree work for a root),
`sendMessage(sender, targetId, content, options)` (any root or continuable
member of the sender's tree, across branches; a running target receives it
at its next step, an idle one starts a turn, a cold one resumes),
`interrupt(targetSessionId, authority)` (authority `{ kind: 'user' }` — a
trusted host operation — or `{ kind: 'ancestor', agent }`),
`capacityOf(caller)` (`SubagentCapacity`: `running` occupied slots,
including starting, resident, and stopping children and excluding the
root, and the configured `limit`; observing it reserves nothing, and
`running` may exceed `limit` after the limit is lowered;
`ctx.subagents.maxActiveSubagents` reads the current limit),
`selectModel(childId, selection, authority, signal)` (records a durable
continuable child's complete `ModelSelection` for future steps without a
message or a user-default change; authority is `{ kind: 'user' }` or an
exact live ancestor, and the receipt follows the persistence barrier;
`PERSISTENCE_UNCONFIRMED` means the choice may have changed with unknown
durability), `listDescendants(rootSessionId, signal?)`,
`drainDescendants(parents)` (whole-tree teardown for the given live
roots), and `registerProvider(provider)` / `getProvider(name)`. `listChildren`,
`waitForChildren`, `drainChildren`, and the provider-name `list()` don't
exist at this tag; a parent's direct children are
`observation.projections?.values.subagentCatalog` on
`ctx.sessionQuery.observeSession(parentSessionId, { signal })` (release the
observation with `using`). `listDescendants` walks parent-owned subagent
catalogs recursively in stable pre-order — each row carries its catalog
`parentId`, root-relative `depth`, and, when every link from the root is
named, its full name as `path` — so a Session absent from every reachable
catalog (an ordinary Session fork, and any subagent below one) is not
discovered; an unreadable child catalog yields a `corrupt`/`unavailable`
diagnostic and stops only that branch, while a root read failure or
cancellation rejects the whole listing. Don't use it as a complete
Session-tree walk; `ctx.sessionQuery`'s `traceSession` (Shape 9) is the
ancestry/descendant tracer. A plugin that implements its own backend
(rather than delegating to a built-in one) implements `SubagentProvider`
and calls `registerProvider`. A provider declares `continuable: true` to
run children as local continuable Agents (the continuation manager owns
identity, history selection from `inheritsParentContext`, composition,
creation, prompt delivery, cold resume, and disposal, and `start` is
never called), or implements `start` for a single external execution;
one that does neither is rejected with `UNSUPPORTED_CAPABILITY`. The
doc names this contract but its full
method-by-method shape lives in `docs/subsystems/subagent.md`'s "The
provider contract: `SubagentProvider`" section; re-read that section
directly before implementing one rather than working from this summary.

**Per-child preset.** `agentPreset?: string` selects an independent Agent
Preset id for the child; omission joins the parent's current generation.
It requires a provider whose `SubagentCapabilities.agentPreset` is `true`
and that does not inherit parent context. Spawn alone supports it; fork and
omission inherit the parent's active composition. `toolFilter` and
`persona` don't exist as request fields or `SubagentCapabilities` flags —
move that scoping into an Agent Preset (Shape 11) and select it with
`agentPreset`. The explicit selection rules, event ordering, and historical
restoration are owned by
`packages/subagent/subagent/README.md#restoring-child-composition`, which
the doc links but this skill did not read; re-read it before depending on
those details.

**Honesty note:** `SubagentStartRequest` and `SubagentCapabilities` are
transcribed in the doc's "Capabilities and activation requests" section;
`SubagentResult`'s fields beyond `output` and `structured` live in its
"Results and backend handles" section. Read those sections directly when
constructing a request rather than guessing field names; log friction via
`hedgehog friction add` if a needed field still isn't documented at the
depth needed. A custom `SubagentProvider` must support the
completion-notification path (tools return a child id immediately; the
provider's result settles independently) — re-read "The provider contract"
section rather than assuming an older callback shape applies.

**Confirmed `subagent/*` events** (per `docs/subsystems/subagent.md`), all
Shape 2's `ctx.on` pattern: `subagent/start` (emit — a provider established
a published child; for in-process providers `ctx.agents.get(info.id)`
resolves during this notification), `subagent/end` (emit — a published
child settled, paired with `subagent/start`), `subagent/provider-added` and
`subagent/provider-removed` (emit — a provider entered or left the
registry). Both lifecycle payloads carry the durable direct creator's
`parentSessionId`. Scope-filtered dispatch on `start`/`end` keys the
carrier by the subagent tree root, so a root-scoped listener sees every
activation in its tree, not only its direct delegations.

**`ctx.subagentModelSelection`** (`SubagentModelSelectionConfig`, same doc)
is a Host settings owner whose current value authorizes explicit child
routes and names the default child route in every Session. Plugin-callable
reads: `allowedRoutes(): AllowedModelRoute[] | undefined` (undefined when
the setting is disabled; throws `INVALID_MODEL_SELECTION_SETTINGS` when an
enabled setting has no route or malformed or repeated routes) and
`defaultRoute(): AllowedModelRoute | undefined`. Each call samples the
live setting.

A request's `cwd` is Host-chosen: a relative path resolves against the
parent's current directory, an omitted one captures that directory at
admission, and the model-facing delegation tools pass none.
