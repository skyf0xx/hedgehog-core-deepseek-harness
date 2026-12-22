## Shape 11: Agent preset plugin (`ctx.agentPresets`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that declares a reusable, YAML-backed Agent composition — the
mechanism DSH describes as "Agent presets declared and installed through
plugin bundles." Confirmed against
`docs/subsystems/core.md`'s `ctx.agentPresets` (`AgentPresetRegistry`)
section:

```ts
export const inject = ['agentPresets']
export function apply(ctx: Context) {
  const dispose = ctx.agentPresets.register(/* PresetDefinition — see honesty note */)
  // dispose() later removes this plugin's registration
}
```

Confirmed methods on `ctx.agentPresets`: `register(definition)` (registers
and eagerly loads a definition; returns a disposer — "the declaring plugin
owns it"; activation failure stays visible in the roster rather than
throwing), `list()` (every declared preset including activation
failures), `remoteExportList()` (the selection roster — current presets,
each marked when it is the default; `@Remote`, for the Web chooser; throws
`agent-preset/no-default` when `id` is omitted and no default is configured),
`resolve(id?)` (resolve an identity without starting an Agent),
`readDocument(agentPreset)` (a declaration's child-plugin list as YAML,
view-only), `mount(ctx, id?)` (bind an unpublished Agent to the current
preset revision, called from a Agent's own `setup` callback — see the
`CreateAgentOptions`/`AgentSetup` material in the Agent-passing section
above for when `setup` runs), `composeFrom(ctx, parent)` (join a child to
its parent's exact retained revision), `composedPreset(ctx)` (read the
preset id a live Agent is bound to), `serviceFor(agent, name)` (read a
service scoped inside an Agent's isolated preset group),
`inspectCompositions(ctx?)` (synchronous; detached module references and
isolation diagnostics for every retained revision, or only the exact
revision the given Agent joined; no match returns an empty list),
`recompose(ctx, id)` (rebind an Agent whose preset can still change — the
caller owns that check), `select(agent, agentPreset)` (select a preset
while no turn is running and none has started under the Session's recorded
preset; a Session that records no preset stays selectable, and a fixed
preset throws `agent-preset/locked`), `remoteComposedPreset(agent)`
(`@Remote`; the preset a live Agent is composed under, which its log may
not record yet, or `null`), `acquireScope(id?)` (a disposable revision lease
for cold transcript presentation), `compositionInventory()` (plugin
rows without creating an Agent), and `presetForSession(session): string |
null` (the preset recorded for a Session, including one no longer in the
roster).

**Honesty note:** `PresetDefinition`'s exact field shape is still not
spelled out in prose in `core.md` — the doc's JSDoc for `register()` calls
it only "parsed configuration supplied by the declaring plugin." Read
`packages/preset/agent-preset-registry/src/types.ts` directly before
constructing one rather than guessing field names, and log friction via
`hedgehog friction add` if that source file doesn't cleanly resolve the
shape either. Likewise `AgentPreset`, `AgentPresetRoster`,
`AgentPresetDocument`, and `AgentPresetComposition` are named as return
types but not expanded here.
