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
`handle.readerFor(session)`), not by calling `getProjections()` first.
`getProjections(subject, keys?)` is the synchronous hot read of
client-visible values: it returns a `ProjectionSnapshot` (`asOfSeq`,
`values`, `meta` per key folded or decoded with `seq`, `stateVersion`,
`registered`, and `error`, and `error?`) and computes only the keys it
names; `snapshot(session, keys?)` and `snapshotData(data, keys?)` are
deprecated forwards to it, and `cachedSnapshot`, `checkpoint`, `restore`,
`hydrate`, and `evaluateState` do not exist. `getProjectionsFromCache(header,
keys?, { acceptLowerFormatVersion? })` is the zero-I/O read of stored rows.
A unit whose `apply` throws stops for that Session at the prefix it
accepted: `getProjections()` serves that prefix with `meta[key].error` set
and the thrown value as `error` instead of throwing, while
`handle.stateOf(session)` throws it. The registry injects `sessionData`
(which holds the State Map beside the Event Log and advances every
registered state on each committed event, warning once per failed key with
`state "<key>" stopped at seq <n>`) and does not activate without that
provider. `handle.dispose()` (or fiber disposal) releases one reference;
the handle stays readable afterwards, and a released key stays readable at
its frozen `seq` with `registered: false` until it registers again.
`onChanged(listener)` fires per changed key, and `onEventChanged(listener)`
once per driven event after every unit was driven; each change frame
carries the log watermark its values reflect, and a client-visible unit is
published once on its first driven event.

**Honesty note:** the example's Zod import and its `SessionEvent` narrowing
on `event.type` follow the doc's `ProjectionDefinition` (`stateSchema:
ZodType<S>`, `apply(state, event: SessionEvent)`); the published package
that re-exports Zod to plugins, and the legacy synchronous-registration
compatibility rules, are owned by
`packages/session/session-projection/README.md`, which this skill did not
read. Confirm both before relying on them.
