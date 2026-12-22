## Shape 9: Read-oriented plugin services (`ctx.webhookRuntime`, `ctx.sessionQuery`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


Two more confirmed `ctx.*` services, narrower than the shapes above:

**`ctx.webhookRuntime`** (per `docs/subsystems/webhook.md`) turns
authenticated external deliveries into new root Sessions. A plugin
registers a trusted rule:
```ts
export const inject = ['webhookRuntime']
export function apply(ctx: Context) {
  const disposeAsync = ctx.webhookRuntime.register({
    // a unique id, a provider kind, and run(delivery, signal) — exact
    // field names are declared in WebhookRule<K>, not restated in prose
    // by the doc; confirm them in packages/webhook/webhook/src before typing this literally
    async run(delivery, signal) {
      // return null, or one WebhookSessionRequest
      return null
    },
  })
}
```
Confirmed: `register(rule)` returns `() => Promise<void>` — an awaitable
effect disposer that "aborts and drains this rule's active callbacks," per
the generated signature (not a synchronous disposer like Shape 4's
service-registration examples). `dispatch(delivery)` is fire-and-forget
and is the runtime's own entry point (called by a provider adapter like
`dsh-webhook-github`, not typically by a rule-registering plugin). Per the
doc: "The runtime has no queue, retry, deduplication, execution status,
crash replay, ... or completion result" — don't build a plugin that
assumes any of those exist.

**`ctx.sessionQuery`** (per `docs/subsystems/session-query.md`) is a
read-only, live-preferred query service over the session corpus:
`observeSession(sessionId, options)`, `searchSessions(request, exec?)`,
`searchEvents(request, exec?)`, `listSessions(signal?)`,
`readSession(sessionId)`, `filterSessions(filters, signal?)`,
`readTitle(sessionId, signal?)`, `listEvents(sessionId)`. The doc also confirms `readTitleSnapshot(...)` and
`readTitleSnapshots(...)` (title plus source header, and title-folding
across a cancellable multi-session observation), `filterEvents(...)`
(semantic event search with provider-independent filters), `readSurface(...)`
(one session's complete current model surface), `traceSession(...)` and
`traceEvent(...)` (ancestry/descendant and event-replacement tracing), and
`readEvent(...)` (one event plus a bounded raw-log context window), and
`inspectSession<T>(sessionId, read, signal?)` (runs a synchronous,
non-mutating `read(session)` getter against the live or prepared cut
without attaching or resuming a cold Session) — exact parameter shapes for
the rest are not transcribed here.
No mutation methods are documented on this service — treat it as read-only.

**Honesty note:** neither service's full request/filter type
(`SessionSearchRequest`, `SessionResultFilter`, `WebhookSessionRequest`,
`WebhookEventOf<K>`) is transcribed here. Confirm field names against the
linked doc or its source file before constructing one, and log friction
via `hedgehog friction add` if a needed shape isn't covered at the depth
you need.

**Plugin state records, per
`docs/subsystems/session.md`'s "Plugin records" section.** New Session
state-record APIs let an **experimental** plugin write and read its own
append-only records in the Session log, independent of the `SessionEventMap`
declaration-merge path Shape 2 documents for ordinary events. A plugin
declares its payload shape on `PluginRecordMap`, then calls
`appendPluginRecord()` to write and `pluginRecordOf()` to read:

```ts
declare module '@deepseek-ai/dsh' {
  interface PluginRecordMap {
    'plugin:my-plugin/note': { readonly text: string }
  }
}
```

A record's type is a `plugin:`-prefixed string (`PluginRecordType`); the
written event is appended marked `ignorable: true` so it never participates
in derived history or `SurfaceEventType` projection. `pluginRecordOf()`
reads back a `PluginRecord` (`type`, `seq`, `time`, `data: unknown`) for
stored records even when their payload's declaration has since changed —
the record's own owner is responsible for validating `data` before trusting
it, per the doc's own warning that a restored record can carry whatever
JSON an earlier build wrote.

**Honesty note:** this is explicitly an experimental-package mechanism —
the doc defers the caller restriction (which plugins may call
`appendPluginRecord`/`pluginRecordOf`), retention, and read-path specifics
to `packages/core/session/README.md#write-experimental-plugin-records`,
which this pass did not fetch. Don't assume any plugin can call these
unconditionally; re-fetch that README before writing to `PluginRecordMap`,
and log friction via `hedgehog friction add` if it doesn't resolve the
caller-restriction question. `appendPluginRecord`'s and `pluginRecordOf`'s
exact call signatures (which service hosts them, whether they take a
`Session` or an `Agent`) aren't transcribed here either — confirm against
`docs/subsystems/session.md` or its source before writing the call.
