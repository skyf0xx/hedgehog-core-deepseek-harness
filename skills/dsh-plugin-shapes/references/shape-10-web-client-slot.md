## Shape 10: Web Client slot/panel plugin (`ctx.slots`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that contributes UI into the built-in Web Client — a sidebar
panel, a conversation header action, a right-Sidebar tab type — rather
than registering a tool, hook, or backend service. Confirmed against
`docs/subsystems/slots.md`'s generated Client surface. This is a real,
doc-verified, `ctx.*`-backed extension point, not an app-runtime-only
feature.

`ctx.slots` is the Web Client's typed React composition registry. A
feature plugin contributes a component into a named slot with
`ctx.slots.register()`, and — when contributing into a slot it doesn't
itself own — waits for the owning declaration's lifetime with
`ctx.slots.inject(key, callback)` first:

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-client-ui-conversation/client'
import type {} from '@deepseek-ai/dsh-client-ui-session/client'
import type { PropsRuntime } from '@deepseek-ai/dsh-client-ui-slots/client'

type HeaderActionProps = PropsRuntime<'conversation.session.header.actions'>

function HeaderAction({ useSession }: HeaderActionProps) {
  const running = useSession(snapshot => snapshot.running)
  return <button disabled={running}>Review</button>
}

export const inject = ['slots']

export function apply(ctx: Context): void {
  ctx.slots.inject('conversation.session.header.actions', () =>
    ctx.slots.register({
      name: 'conversation.session.header.actions',
      id: 'review',
      order: 100,
    }, HeaderAction))
}
```

**Cardinality** (fixed per slot by its declaration): `single` (one cell,
priority winner renders), `list` (cells addressed by required `id`,
ordered by `order` then registration order), `keyed` (the owner dispatches
an `entryKey`; the matching cell renders), `chain` (each entry supplies
`select(owner)`; the first non-null result in priority order renders),
`hoc` (layers addressed by required `id` and optional `key` nest around the
owner's content, lowest `order` outermost; each receives the owner props
plus the next inner layer as `children` and renders it at most once — a
layer that omits it replaces everything inside, including the children
outlet. A layer without `key` is a wildcard; one with `key` applies only
when the owner dispatches that `entryKey`. The renderer wraps the inner
content of a layer that renders `children` in one
`[data-slot-children="<slot>"]` outlet, even when it is empty, and the
owner's content sits directly inside `[data-slot="<slot>"]` when no layer
applies. Both outlets are `div`s (`span`s for `inline: true`) with
`display: contents`, so child and sibling selectors still see them. A layer
that wraps `children` must not create a box of its own; a crashed layer
reports its error and renders its `children`; see `slots.md`'s "Hoc
layers"). A `list` outlet has one direct `[data-slot-item]` child per
selected `id`'s winning registration, even under `only`; a winner that
returns `null` leaves an empty item, and an unmatched `only` renders the
owner's `fallback` directly in the outlet. A registered Component Factory
adds a `[data-slot-factory]` root (and `[data-slot-factory-children]` for a
caller-selected local), and `data-plugin` names the package supplying the
rendered content (`slots.md`'s "Which package supplies the rendered
content?"). Count these attributes' elements, not DOM depth, in selectors.

**Scope** (also fixed per slot): `root` (one instance), `session-maybe`
(inherits the surrounding Provider binding but stays renderable without
one; Session values optional), `session` (requires a resolved surrounding
Provider binding, receiving definite Session values). `priority` is a
shadowing rank for `single`/`list`/`keyed`/`hoc` and an election order for
`chain` — lower values run or render first. An additive contribution picks
a fresh list or hoc `id`, or an unoccupied keyed `key`; reusing a shipped
cell replaces its presentation.

A registered component receives: owner values and standard scope values
(`PropsRuntime<K>`), authorized child renderers for any slot it declares
itself (`PropsRenderSlots<S>`), a selector hook and mutations for a
declared `store` (`PropsStore<H>`), private data/callbacks from a
registration-level `inject` factory (`InjectFace<I>`), a localized `t`
from a declared `locale` namespace, and — for a `chain` slot — the elected
`matched` value. Components never receive `ctx` directly; services and
model objects stay in the `apply` closure and are projected into
callbacks or observable sources passed through `inject`. Framework-wide
standard props available by scope include `useSessions`,
`useSessionStatus` (from `ui-session-status`), `useSessionRetainInfo`,
`useSessionAccess`, `useDocumentPortal` and `useDocumentViewport` (every
mounted scope), `useMediaQuery(query)` and `useMobile()` (every scope; a
plugin whose components read either injects `uiResponsive`), `useTheme(selector)`
(every scope; a plugin whose components read it injects `theme`, drops any
private theme source, and branches on `active.colorScheme`),
`useWorkspaces`, `useWorkspaceAccess`, `useRemoteAccess` (the `global`
resource), `usePanelInfo` (every scope), and — for `session`/`session-maybe` — `sessionId`,
`useSession`, `useProjection`, `useAccess` (the bound Session's answer), `useConversation`, `useInput`,
`inputActions`.

**The shipped Conversation hierarchy** (per `slots.md`'s "Conversation
hierarchy", which lists only the Conversation
paths — "unrelated shell positions are omitted") is the authoritative list
of registrable Conversation slot keys — a plugin registers only into a key
that appears here or in the generated catalog; guessing a plausible-sounding
key is the same mistake Shape 2's honesty note warns against for event names.
Bracketed names are the default React components; `Factory:` roots are
reusable definitions that several entries call, not new Slot declarations:

```text
root [AppFrame]
└─ main[key=conversation] [ConversationPanel]
   └─ main.conversation [ConversationRoot / ConversationMainPanel]
      ├─ conversation.header [ConversationHeader]
      │  ├─ conversation.header.leading
      │  └─ conversation.session.header [ConversationSessionHeader]
      │     ├─ conversation.session.header.lineage
      │     ├─ conversation.session.header.actions
      │     ├─ conversation.session.header.utilities
      │     │  └─ id=session-panel [SessionPanelToggle]
      │     │     └─ conversation.session.panel.activity.icon [keyed, inline]
      │     ├─ conversation.session.header.views.actions
      │     └─ conversation.session.header.corner
      └─ calls Factory: conversation.content

Factory: conversation.content [ConversationContent]
├─ conversation.session [ConversationSession / DefaultConversationViews]
│  └─ conversation.view
│     ├─ id=chat [ChatView]
│     │  ├─ conversation.chat.text-interaction [keyed]
│     │  │  └─ key=quote [QuoteSelectionAction]
│     │  │     └─ conversation.chat.selection-actions [list]
│     │  ├─ conversation.chat.markdown.fence [hoc, keyed by fence language]
│     │  ├─ conversation.chat.aside [SessionPanel]
│     │  │  ├─ conversation.session.panel.section [list]
│     │  │  │  └─ id=environment [EnvironmentSection]
│     │  │  │     └─ conversation.session.panel.environment.row [list]
│     │  │  ├─ conversation.session.panel.section.actions [keyed]
│     │  │  ├─ conversation.session.panel.activity.item.status [keyed, inline]
│     │  │  ├─ conversation.session.panel.activity.item.details [keyed]
│     │  │  ├─ conversation.session.panel.activity.item.content [keyed]
│     │  │  └─ conversation.session.panel.activity.item.actions [keyed, inline]
│     │  └─ conversation.chat.flow [ChatFlow]
│     │     └─ conversation.chat.node [ChatNodeSeat dispatch]
│     │        ├─ key=user [UserMessageNodeView]
│     │        │  ├─ conversation.chat.user.before [chain]
│     │        │  ├─ conversation.chat.user-actions [list]
│     │        │  └─ calls Factory: conversation.chat.user.content
│     │        ├─ key=steering [UserMessageNodeView]
│     │        │  └─ calls Factory: conversation.chat.user.content
│     │        ├─ key=assistant-step [AssistantNodeView / AssistantMarkdown]
│     │        │  ├─ conversation.chat.message.images [MessageImages]
│     │        │  └─ conversation.chat.reasoning.body [DefaultReasoningBody]
│     │        │     └─ calls Factory: conversation.chat.reasoning.content
│     │        ├─ key=tool-call [ToolCallTree]
│     │        │  └─ tool.call.toolview
│     │        │     └─ key=read_image [ReadImageRow / ToolRow]
│     │        │        └─ tool.call.images [MessageImages]
│     │        ├─ key=command-input [GoalCommandInputView]
│     │        │  └─ calls Factory: conversation.user.text
│     │        ├─ key=command [CommandNodeView]
│     │        │  └─ conversation.chat.commandview
│     │        └─ key=turn-tail [TurnTailNodeView]
│     │           ├─ conversation.chat.turnTail
│     │           └─ conversation.chat.assistant-actions
│     └─ id=trajectory [TrajectoryView / TrajectoryTable]
│        └─ conversation.trajectory.images [MessageImages]
├─ conversation.composer
│  ├─ conversation.approval.detail
│  └─ conversation.plan-review.actions
├─ conversation.composer.bar [InputBar]
│  ├─ conversation.input.attachments
│  ├─ conversation.input.placeholder
│  ├─ conversation.input.permission
│  ├─ conversation.input.plan
│  ├─ conversation.input.model
│  │  └─ conversation.input.model.label
│  ├─ conversation.input.overlay
│  ├─ conversation.composer.dock
│  ├─ conversation.input.left
│  └─ conversation.input.right
├─ conversation.input.dock
│  └─ id=queue [QueueDock]
│     └─ calls Factory: conversation.user.text
├─ conversation.hero.frame [hoc]
│  └─ id=pixel-whale [PixelWhale]
├─ conversation.hero.brand.mark
├─ conversation.hero.workspace
│  └─ conversation.hero.workspace.directoryFlow
├─ conversation.hero.agentPreset
└─ conversation.hero.options

Factory: conversation.chat.user.content [UserContent]
├─ conversation.chat.user.images [MessageImages]
└─ calls Factory: conversation.user.text

Factory: conversation.user.text [UserText]
└─ conversation.user.text.node [keyed, inline]

Factory: conversation.images.content [MessageImagesContent / ImageGallery]
Factory: conversation.chat.reasoning.content [ReasoningContent / MarkdownText]
```

**Chat extension slots (`dsh-v0.2.2-rc.3`).** The tree above adds
`conversation.chat.markdown.fence` (a `hoc` slot keyed by fenced code-block
language — a layer registered with `key: '<language>'` wraps only that
language's code blocks, and a block with no matching layer renders as an
ordinary code block), `conversation.chat.text-interaction` (now a `keyed` slot whose `key=quote` entry owns the `conversation.chat.selection-actions` list), and
`conversation.chat.user.before` (a `chain` under the `key=user` node, which
is now dispatched separately from `key=steering`); `conversation.hero.frame`
is a `hoc` around the empty-Session hero. Each key's owner props are in the
generated catalog, not `slots.md` — read them there before registering.

**More-menu action lists (`dsh-v0.2.1-rc.3`).** `slots.md` documents three
root-scoped `list` slots that supply the rows of the Web Client's More menus:
`sidebar.panellist.actions` (after the panel rows),
`conversation.session.header.views.actions` (after the View tabs), and
`sidebar.right.tab.guide.actions` (after the right-sidebar guide cards). A
region draws its More button and menu only while its list has registrations,
and passes each customizable entry its pin state, `onOpen`, `onPinnedChange`,
and `onDismiss`; Panel and View entries also carry an optional `active` flag
for the current selection, independent of pin state. The doc also lists
`plugins.add.actions` (root-scoped `MenuItemButton` rows in the Add plugin
menu; the owner supplies `onDismiss()`). The shipped rows come from
`packages/client/ui-entry-customization/README.md`, which this skill did not
read; read it before relying on an entry's exact field shape.

**Panel icons, settings icons, and context menus (`dsh-v0.2.2-rc.3`).**
The root-scoped `sidebar.panel.icon` Factory owns the `sidebar.panellist`
list and renders each registered panel icon by `id`, `size`, and `active`
for both sidebar rows and More entries. Settings pages can supply their own
navigation icons; the extension points are owned by
`packages/client/ui-settings/README.md#filling-the-settings-slots`, which
this skill did not read. The context-menu plugin
(`@deepseek-ai/dsh-client-ui-context-menu`) contributes `useContextMenu`
to every scope. Its target type is `ContextMenuTarget` (`MenuTarget` has no
alias), workspace and sidebar injections are `contextMenuTarget` /
`useContextMenuTarget`, and an action icon is `{ key, src? }` rendered
through the root-scoped keyed `contextMenu.icon` Slot — register the icon
component under that key with `ctx.slots.inject('contextMenu.icon', ...)`
and `ctx.slots.register()`. Custom Web compositions that need Session
header menu actions mount the context-menu plugin.

**Client UI primitives (`dsh-v0.2.2-alpha.2`/`alpha.3`).**
`@deepseek-ai/dsh-client-ui-primitives` has no `useAnchoredPosition` or
`AnchoredPositionOptions`: a custom panel anchors through CSS Anchor
Positioning (a unique `anchor-name` on the trigger, the same
`position-anchor` on the panel), and `Menu` takes `anchorRef` (an external
trigger element) or `anchorPoint` (`{ x, y }` in client-viewport
coordinates) instead of `getAnchorRect`. `ProcessActivity` from
`@deepseek-ai/dsh-client-ui-chat/client` has a `context` member, and
`ProcessActivitySummary.running` is `RunningProcessActivity` (which
excludes it) — an exhaustive `switch` or `Record<ProcessActivity, …>` needs
a `context` branch. On macOS Desktop, a custom overlay covering a draggable
header declares its region (`data-window-drag-exclude` on its visible
viewport, or `data-window-drag-controls` on a control container); interactive
controls elsewhere do not get `no-drag` automatically.

**Session panel, General Settings groups, and other extension points
(`slots.md`, `ui-settings/README.md`).** The Session panel's extension
positions are in the hierarchy above (`conversation.session.panel.section`
list, `conversation.session.panel.activity.*` keyed slots, and the keyed
`conversation.session.panel.activity.icon` under the panel toggle);
`packages/client/ui-session-panel/README.md#contribute-a-section` owns
them. There is no `conversation.session.panel.indicator` slot: running work
reaches the toggle through `ctx.sessionPanelActivities.register(activity)`
(`id`, `title()`, `observe(sessionId)`, and optional fields), whose
16px glyph registers under `conversation.session.panel.activity.icon` with
`key: <source id>`. General Settings declares the root-scoped
`settings.general.group` list (registration options `id`, localized
`label`, `order`); each group owns the child list
`settings.general.group.<id>.item`, a custom group declaration-merges its
exact child key into `SlotMap`, and the default Preferences group keeps
`settings.general.item`. A replacement of a built-in General Settings row
targets that row's group item slot, selected by slot name and not by a
`groupId` property. A plugin's own settings page registers a
`settings.section` entry. A `conversation.hero.brand.mark` occupant
receives only `{ size }` and the `contextMenu.button` Factory takes
`size?: 'sm' | 'row'`; neither accepts a `className`. A
`conversation.chat.node` renderer reads `usePresentation` from its props,
and `ConversationViewRequest.focus` is a kind-tagged `ConversationFocus`
(`{ kind: 'tool-call', callId }` or `{ kind: 'request', turn, step }`)
that a View Definition lists in `accepts`.

**Reasoning body text fields (`dsh-v0.2.1-rc.4`).** A contribution to
`conversation.chat.reasoning.body` receives the model output in `rawText`;
`text` now carries Chat's prepared display text, and `running` is unchanged.
Keep reading `text` for ordinary rendering and translation, read `rawText`
only when the full model output is needed, and pass the selected `text` (or
its translation) to the `conversation.chat.reasoning.content` Factory without
repeating Chat's display processing. The Factory still accepts `text`,
`running`, and optional `labels`.

The sidebar, settings, plugin-page, right-sidebar, and `shell.*` branches
(`sidebar.panellist`,
`sidebar.workspaces.*`, `settings.*`, `plugins.*`, `rightbar.session`,
`sidebar.right.pane.tab`, `shell.bottom`/`shell.leading`/`shell.overlay`)
are not enumerated in `slots.md`; the generated Client inspect catalog
"covers all shell branches" and is the only exhaustive source for them.
Treat a key from those branches as unconfirmed until `cordis_inspect
what:"client"` or `pnpm run gen-client-catalog` shows it.

Global panels register through `sidebar.panellist` and `main` (the
`conversation` slot is the `conversation` key under `main`);
`slots.md` shows `root [AppFrame]` →
`main[key=conversation]` → `main.conversation` as the Conversation path's
start and defers every other branch to the generated catalog. Run
`pnpm run gen-client-catalog`'s generated Client inspect catalog (or
`cordis_inspect what:"client"` against a running instance) for the
exhaustive, current contract of any key — cardinality, scope, owner props,
current occupants, declaration owner, replacement risk. The Conversation tree
above is transcribed from `slots.md` at the pinned tag; the generated
catalog remains the authority for each key's contract. All four image Slots
default to `MessageImages`, and the `conversation.user.text` Factory is
shared by user content, Queue, and Goal (its `inline: true` keyed Slot
renders span anchors, not block wrappers).

**Right-Sidebar tab types** are a further, more specific registration on
top of the general slot system, confirmed against
`docs/subsystems/sidebar-right.md`: `ctx.sidebarRightTabs.register(definition)`
registers a tab-type implementation (an `id`, a `kind`, optional resource-
address `patterns`, a `priority` band of `extension`/`builtin`/`fallback`,
optional `canOpen(address)` veto, `title(address)`, optional `guide` entry
metadata), and the tab's body/title are separately registered into the
keyed `sidebar.right.pane.tab` / `sidebar.right.pane.tab.title` slots
under that same `id`:

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-client-ui-sidebar-right/client'

export const inject = ['sidebarRightTabs', 'slots']

export function apply(ctx: Context): void {
  ctx.effect(() => ctx.sidebarRightTabs.register({
    id: '@acme/dsh-client-ui-image',
    kind: 'image',
    patterns: ['*.png', '*.jpg', '*.gif', '*.svg'],
    canOpen: address => address.startsWith('dsh-resource://file/'),
    title: address => address.slice(address.lastIndexOf('/') + 1),
  }), 'image type')
  ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register(
    { name: 'sidebar.right.pane.tab', key: '@acme/dsh-client-ui-image' },
    ImageBody,
  )), 'image body')
}
```

`ctx.sidebarRight` is the navigation controller a plugin's own UI code
calls to open content: `openResource(address, options?)` for a
`dsh-resource://` address, `openTab(kind, options?)` for a page tab; both
throw for an address/kind nothing claims (a wiring mistake, not a user
error). `openResource` also takes a `destination` option (`'sidebar'` or
`'float'`) that settles the resource in the active docked pane or a new
floating panel, revealing or moving an existing copy. `openContent(kind, content, options?)` opens transient viewer input in a
registered tab kind (an optional key identifies the content in that Session
and a destination selects the sidebar or a float; Session switches retain
the body, and layout recovery closes tabs whose content cannot be
reconstructed after a reload). `close`, `hide`
(close a floating tab or collapse its docked column), `active`,
`isExpanded`, `toggleExpanded`, `isFullscreen`, `enterFullscreen`,
`exitFullscreen`, `focus`, `split`, `float`, and `dock` are
the other confirmed methods, all requiring a mounted Session surface for
writes. Layouts are saved per Session in browser-local state.

For an action that must run against the page the user was looking at —
a keyboard command, a deferred menu action — capture the target first and
check it before executing: `focusedTarget(element?)` captures the visible
page under live DOM focus (including an embedding iframe; outside or stale
sidebar markup yields no target), `commandTarget(element?)` additionally
permits the mounted Session's active dock pane for an action initiated
outside the sidebar, and `isTargetCurrent(target)` confirms the captured
`SidebarRightTarget` (Session, pane, host, tab occurrence, navigation
revision) still identifies that page. Reopening or navigating the record
invalidates a captured target; it never retargets to another page.

A tab body can contribute commands for its mounted lifetime through
`useTabInfo()`'s `tab.actions.bindCommands(commands)`:
`SidebarRightTabCommands` is currently an optional `refresh` callback, the
returned disposer releases the registration without removing a newer
body's commands, and the tab lifetime also releases it.
`tab.refreshShortcut` (optional) supplies the effective refresh
shortcut-catalog entry for page controls.

`useTabInfo()`'s `panel` carries `id` and the required `isFloating:
boolean`; both update when a tab moves between hosts, while `tab.id` stays
the same.

**Honesty note:** the tab-type `definition`'s exact TypeScript shape
beyond the fields listed above, the full `SidebarRightResourceParamsMap`/
`SidebarRightTabParamsMap` merge-extensible param types, and
`useTabInfo()`'s complete return shape are not transcribed here — see
`sidebar-right.md`'s "Tab-type registration" and "Slots and owner props"
sections directly before constructing a definition object.

**`ctx.resources` — the client resource model, confirmed as of
`dsh-v0.1.7-rc.1` per `docs/subsystems/client-resources.md`.** Turns an
address (`dsh-resource://<protocol>/…`) into live data for any Web Client
component, independent of registering a Sidebar tab type. The owner of a
protocol declares its value type on `ResourceProtocolMap` and registers
one provider inside its own `ctx.effect` — a protocol has exactly one
provider; a second registration throws:

```ts
import type { Context } from '@deepseek-ai/cordis'
import type { RemoteResult } from '@deepseek-ai/dsh-typert-protocol'
import type {} from '@deepseek-ai/dsh-client-resources/client'

interface NoteView { readonly title: string; readonly updatedAt: string }

declare module '@deepseek-ai/dsh-client-ui-slots/client' {
  interface ResourceProtocolMap { note: NoteView }
}

export const inject = ['resources', 'remote']

export function apply(ctx: Context): void {
  ctx.effect(() => ctx.resources.register<'note'>({
    protocol: 'note',
    async *open(address, { signal }): AsyncIterable<RemoteResult<NoteView>> {
      const id = new URL(address).pathname.slice(1)
      yield await ctx.remote.notes.read(id, signal)
      for await (const change of ctx.remote.notes.follow(id, signal)) yield change
    },
  }), 'my-notes: note resource provider')
}
```

`open(address, { signal })` returns a stream of `RemoteResult` frames —
the current state first, then one frame per change — and must stop when
`signal` aborts; a failure is an `ok: false` frame carrying a
`RemoteFailure`, and a throw inside the stream is a programming error, not
caught by the model. Confirmed methods beyond `register(provider)`:
`ctx.resources.pin(address, signal)` (keeps a resource open without
subscribing, until `signal` aborts — an already-aborted signal pins
nothing) and `ctx.resources.source(address)` (the bare, reference-stable
observable behind the read-side hook below, for callers outside React;
reading its snapshot does not hold the resource).

Every slot component receives `useResource` in its standard props
regardless of scope: `useResource<P>(address)` names the protocol as a
type argument and returns the address's current snapshot — `status: 'none'
| 'loading' | 'live' | 'failed'`, `value` (the latest `ok` value, kept
across a failure), and `failure` (the `RemoteFailure`, only set when
`status` is `'failed'`). Subscribing is what holds the resource open; a
component that mounts while another holder keeps it alive reads the
latest value at once without reopening the stream.

**Honesty note:** `ResourceProtocolMap`'s built-in protocol entries beyond
the doc's own `file`/`subagentchat` examples, and the exact
`RemoteFailure`/`RemoteResult` type shapes, aren't transcribed here —
confirm them against `client-resources.md` or
`packages/client/resources/README.md` before depending on a specific
provider's value shape.
