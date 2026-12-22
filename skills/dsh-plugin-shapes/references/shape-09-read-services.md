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
`getListMetadata(session)` (the metadata one live or prepared Session
contributes to a Session list: whether it has no turn, and its latest
human-authored prompt time) — exact parameter shapes for the rest are not
transcribed here. `inspectSession` does not exist: read a projection's wire
value through `using observation = await
ctx.sessionQuery.observeSession(sessionId, { signal })` and
`observation.projections?.values[key]`, which is computed to the end of the
log for live and cold Sessions alike; state without a wire view is private
to its owner's service.
No mutation methods are documented on this service — treat it as read-only.

**Honesty note:** neither service's full request/filter type
(`SessionSearchRequest`, `SessionResultFilter`, `WebhookSessionRequest`,
`WebhookEventOf<K>`) is transcribed here. Confirm field names against the
linked doc or its source file before constructing one, and log friction
via `hedgehog friction add` if a needed shape isn't covered at the depth
you need.

**Plugin state records, per `docs/subsystems/session.md`'s "Plugin
records" section and `packages/core/session-store/README.md#write-experimental-plugin-records`.**
`PluginRecordMap` declares payloads for the experimental `plugin:` record
namespace in the Session log; `appendPluginRecord(session, type, data)`
appends one record marked `ignorable: true`, and `pluginRecordOf(event)`
returns an event as a `PluginRecord` (`type`, `seq`, `time`, `data:
unknown`) or `undefined` for any other event. A `ctx.sessionProjections`
unit that passes each event to `pluginRecordOf` rebuilds plugin state on
resume (Shape 18). Records never enter model-visible history, and
`data` stays `unknown` even when the map declares the name: the owner
validates it, because an earlier build may have written a different
payload.

**The caller restriction is resolved: don't call `appendPluginRecord`
from a plugin you author here.** Only packages under `packages/experimental/`
inside the DSH repository call it (the repository's
`verify-plugin-record-callers` check rejects every other production
caller), and the README states that plugins outside that repository
"must not call it either". Declare nothing in `PluginRecordMap` for a
plugin of this core. `session.md`'s event-types section notes that a
plugin may declaration-merge extra log-only `SessionEventMap` types; read
that section before appending any plugin-owned event, and fold the
events with a Shape 18 projection.
