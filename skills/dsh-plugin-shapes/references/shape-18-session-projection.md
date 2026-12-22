## Shape 18: Session projection plugin (`ctx.sessionProjections`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that derives
per-Session state from the Session log — a counter, a status the Web
Client shows, a fold another service reads — as a pure, synchronous unit
the framework drives on every committed event. Confirmed against
`docs/subsystems/session-projection.md` (`SessionProjectionRegistry`,
package `@deepseek-ai/dsh-session-projection`).

```ts
export const inject = ['sessionProjections', 'tools']
export async function apply(ctx: Context) {
  const handle = await ctx.sessionProjections.register({
    key: 'myPlugin.toolCalls',
    stateSchema: z.object({ count: z.number() }),
    stateVersion: 1,
    init: () => ({ count: 0 }),
    apply: (state, event) => event.type === 'tool/call' ? { count: state.count + 1 } : state,
  })
  ctx.tools.register(defineTool({
    name: 'tool-call-count',
    // ...
    async execute(_args, exec) {
      if (!exec.agent) throw new Error('tool-call-count needs a calling agent')
      return String(handle.stateOf(exec.agent.session).count)
    },
  }))
}
```

`register(definition)` is asynchronous and returns a `ProjectionHandle<S>`:
**await it in an asynchronous `apply()` (or a class-form service's
`[Service.init]()`) before publishing any consumer**, and retain the handle
(`docs/upgrade-guide/v0.2.1-rc.2/session-projection-handles/guide.md`).
A unit's `init(header, inheritedEventCount)` and `apply(state,
event)` must be synchronous and pure, `state` must be plain JSON validated
by a Zod `stateSchema`, and `apply` returns the same reference for an event
it ignores. Bump `stateVersion` when state fields or fold semantics change.
A unit without `wire` is host-only; a client-visible unit declares its key
on `SessionProjectionMap` and supplies `wire: { viewSchema, view, summary? }`.
Read your own unit's state with `handle.stateOf(session)` (or a bound
`handle.readerFor(session)`), not by calling `snapshot()` first —
`snapshot(session, keys?)` computes only the units it returns, and the
registry's `cachedSnapshot` is deprecated. `handle.dispose()` (or fiber
disposal) releases one reference; the handle stays readable afterwards, and
`checkpoint(session)` keeps a released unit's last row for existing
Sessions. `onChanged(listener)` fires per changed key, and
`onEventChanged(listener)` once per committed event after every unit was
driven.

**Honesty note:** the example's Zod import and its `SessionEvent` narrowing
on `event.type` follow the doc's `ProjectionDefinition` (`stateSchema:
ZodType<S>`, `apply(state, event: SessionEvent)`); the published package
that re-exports Zod to plugins, and the legacy synchronous-registration
compatibility rules, are owned by
`packages/session/session-projection/README.md`, which this skill did not
read. Confirm both before relying on them.
