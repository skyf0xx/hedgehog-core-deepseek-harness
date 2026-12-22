---
name: dsh-plugin-shapes
description: Use whenever `harness-eng` is writing a DSH plugin's own TypeScript — deciding whether it's a tool, hook, UI/slot, protocol-driver/service, agent-team, subagent, job, workflow, webhook, session-query, Web Client slot/panel, client-resource-provider, agent-preset, scheduled-reminder, user-question, PTC-provider/sandbox, working-directory, Git-worktree, MCP-server-registration, Session-projection, or web search/fetch provider shape, or filling in that shape's DSL. Also the reference for the Agent-passing pattern (there is no `ctx.agent`) and the `agent.inbox` API (there is no `Inbox` runtime class), for spawning or resuming an agent via `ctx.agents`/`ctx.agentLoop`, for the unified `ctx.subagents.startActivation` delegation API and subagent names, for per-Session model selection through `agent.model`, for per-Agent tool availability (`AgentToolRegistry`), and for experimental plugin-owned Session state records (`appendPluginRecord`/`pluginRecordOf`). Trigger on "write the plugin", "register a tool", "hook into tools/pre-execute", "wire a service", "class-form plugin", "ctx.on", "ctx.tools.register", "ctx.agent", "agent.inbox", "agent/created", "spawn a subagent", "ctx.subagents", "startActivation", "ctx.agentTeams", "ctx.jobs", "ctx.workflowEngine", "ctx.webhookRuntime", "ctx.sessionQuery", "ctx.slots", "ctx.sidebarRightTabs", "ctx.sidebarRight", "ctx.resources", "ctx.agentPresets", "ctx.agents.create", "ctx.agentLoop", "ctx.agentDefaultModel", "agent preset", "tools/pre-execute", "tools/post-execute", "ctx.schedule", "reminder", "ctx.userQuestions", "ask the user", "user-questions/request", "sidebar panel", "Web Client slot", "resource provider", "ctx.ptcRuntime", "ctx.sandbox", "ctx.sandboxPolicy", "PTC provider", "ctx.workingDirectory", "workspace-root/change", "ctx.worktrees", "git worktree plugin", "appendPluginRecord", "pluginRecordOf", "PluginRecordMap", "agent.model", "model selection", "ctx.mcpManager", "register an MCP server", "ctx.sessionProjections", "session projection", "LlmRequestPurposeMap", "ctx.web", "registerSearchProvider", "search provider", "AgentToolRegistry", "ctx.tools.setRoot", "ctx.schedule.submit", or any `plugins/*/src/*.ts` edit. Catalogs the plugin-facing shapes DSH supports with real, doc-verified code — so the plugin body comes from a confirmed DSL instead of a guessed or half-remembered one.
---

# DSH Plugin Shapes

`harness-eng` decides *which* shape a given plugin intent needs — that
judgment call belongs to the task, not to this skill. This skill covers
*how* to write each shape once chosen: the plugin's own TypeScript body,
catalogued against DSH's docs. It doesn't cover the bundle/manifest
wrapper (`package.json`'s `dsh.bundle`, `cordis.patch.yml`) that every
shape shares regardless of which one it implements — that's the
tool-plugin generator's concern, not this skill's.

**Verified against DSH tag `dsh-v0.3.0-rc.4`**, the tag `package.json` pins
`@deepseek-ai/dsh` and `@deepseek-ai/dsh-tools` to. Each shape cites the
`docs/` files it was checked against.

A subset of `docs/` ships inside the pinned package at
`node_modules/@deepseek-ai/dsh/docs/` after `pnpm install`
(`subsystems/tools.md`, `slots.md`, `session-projection.md`, and
`user/develop/framework/events.md` among them; `subsystems/mcp.md` is not).
Read a cited doc there first; read one missing there from the pinned tag on
GitHub. This is the one owning statement of which DSH
revision this skill's catalog was checked against — every confirmed-event,
confirmed-signature, and "doesn't exist" claim below is only guaranteed
true as of that tag. A re-pin to a newer `rc` or stable tag needs this
skill's claims re-checked against the new tag's own docs — for both
corrections and feature parity — before the
pin line above is updated to match; don't bump the pin in
`package.json` without also re-verifying this file.

## Not covered

This skill catalogs plugin-facing `ctx.*` shapes only. Each item below
has no shape, for the blocker named. A plugin that needs one reads that
subsystem's own doc or package README first and logs friction via
`hedgehog friction add` if the shape still does not resolve.

- Bundle and profile composition (`cordis.patch.yml`, `dsh plugin
  --profile`, default tool sets): the generator's concern, not a `ctx.*`
  service.
- Plugin Manager and plugin market (`ctx.pluginMarket`): Web app
  install/enable surface and `@Remote` calls, not plugin-authored DSL.
- `ctx.otel`: telemetry infrastructure whose option shapes live in its
  package README, which this skill has not read.
- `ctx.credentials`, `ctx.credentialsController`, `ctx.deepseekAccount`:
  Host seams with no doc-given pattern for a feature plugin
  (`account.md`'s `resolveRequestCredential(url)` is Host-only).
- `ctx.execHosts` and `ctx.toolExecHosts` (`exec-host.md`): an
  experimental registry of provider-contributed execution hosts; a plugin
  contributes a transport and connection configuration, which is
  provider authoring rather than a feature-plugin shape.
- `ctx.im`, `ctx.imConnector`, `ctx.imConnectorController` (`im.md`):
  the experimental instant-messaging service, a large surface (admission
  rules, session hosting, outbound publication) this skill has not
  catalogued; read `im.md` first.
- `ctx.textToSpeech` and `ctx.readAloud` (`read-aloud.md`): experimental
  synthesis-provider routing and a Remote consumer for the browser.
- `ctx.sharedTexture` (`shared-texture.md`): a graphics seam between the
  Host process and the presentation document.
- `ctx.scope`: an internal primitive with no Cordis service of its own.
- `ctx.actionCards`: its kind fields are owned by a package README this
  skill has not read.
- `ctx.jobController`: a `@Remote` read/kill surface for the Web app; a
  plugin uses `ctx.jobs` (Shape 7).
- `ctx.sessionLogDeepSeek`: governs telemetry upload eligibility, not
  plugin behavior.
- LLM adapter authoring: its own practice guide and abstract class.
- MCP client internals: internal to `dsh-mcp-client`, not a `ctx.*`
  surface.

## v0.1 generator coverage: tool shape only

`pnpm generate:tool <name>` scaffolds the **tool** shape only. Hook, UI,
and protocol-driver/service plugins have no generator yet in this core —
they're hand-authored using this skill as reference. This is deliberate,
not an oversight: DSH's extension-point vocabulary for hooks and UI
plugins is less stable right now than the tool-registration API, so
building a generator against it wouldn't pay back the investment yet. If
that changes, a generator for one of these shapes is a `planner`
Phase-0-scoped addition to this core, not something to improvise inline.

Every DSH plugin, regardless of shape, is a TypeScript module exporting
`name` and `apply(ctx: Context)`, in one of three structural forms:

**Function form** (most common):
```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'my-plugin'

export function apply(ctx: Context) {
  // Register capabilities here.
}
```

**Object form** (function form plus metadata properties in one literal):
```ts
import type { Context } from '@deepseek-ai/cordis'

export default {
  name: 'my-plugin',
  inject: ['tools'],
  apply(ctx: Context) {
    // ...
  },
}
```

**Class form** (for a plugin that provides a service to other plugins —
see Shape 4, below):
```ts
import { Service, type Context } from '@deepseek-ai/cordis'

export default class MyService extends Service {
  static inject = ['tools']

  constructor(ctx: Context) {
    super(ctx, 'myService')
    // Perform synchronous initialization in the constructor.
  }
}
```

Optional `export const inject = [...]` (function/object form) or `static
inject = [...]` (class form) declares which services the plugin consumes.
The framework loads and readies every declared dependency before the
plugin initializes; a required dependency that later disappears while the
app is running causes dependent plugins to dispose automatically.

DSH's own docs put it plainly: "Function form is sufficient in most
cases. Use class form when the plugin provides a service to other
plugins."

The shapes below are matches of an *intent* — what the plugin is
for — onto these structural forms, not additional structural options
beyond the three above.

## Shape and section reference

Each shape and the Agent-passing section live in their own file under `references/`. Open only the file the plugin at hand needs.

- Shape 1: Tool plugin: `references/shape-01-tool-plugin.md`
- Shape 2: Hook plugin: `references/shape-02-hook-plugin.md`
- Shape 3: UI plugin: `references/shape-03-ui-plugin.md`
- Shape 4: Protocol-driver / class-form (service) plugin: `references/shape-04-service-plugin.md`
- Agent-passing and `agent.inbox`: `references/agent-passing.md`
- Shape 5: Agent Team task-board plugin (`ctx.agentTeams`): `references/shape-05-agent-team.md`
- Shape 6: Subagent-spawning plugin (`ctx.subagents`): `references/shape-06-subagent.md`
- Shape 7: Background job plugin (`ctx.jobs`): `references/shape-07-background-job.md`
- Shape 8: Workflow-scripting plugin (`ctx.workflowEngine`): `references/shape-08-workflow.md`
- Shape 9: Read-oriented plugin services (`ctx.webhookRuntime`, `ctx.sessionQuery`): `references/shape-09-read-services.md`
- Shape 10: Web Client slot/panel plugin (`ctx.slots`): `references/shape-10-web-client-slot.md`
- Shape 11: Agent preset plugin (`ctx.agentPresets`): `references/shape-11-agent-preset.md`
- Shape 12: Scheduled-task plugin (`ctx.schedule`): `references/shape-12-scheduled-task.md`
- Shape 13: User-question plugin (`ctx.userQuestions`): `references/shape-13-user-question.md`
- Shape 14: PTC provider / sandbox-confinement plugin (`ctx.ptcRuntime`, `ctx.sandbox`, `ctx.sandboxPolicy`): `references/shape-14-ptc-sandbox.md`
- Shape 15: Session working-directory plugin (`ctx.workingDirectory`): `references/shape-15-working-directory.md`
- Shape 16: Git worktree plugin (`ctx.worktrees`): `references/shape-16-git-worktree.md`
- Shape 17: MCP server registration plugin (`ctx.mcpManager`): `references/shape-17-mcp-registration.md`
- Shape 18: Session projection plugin (`ctx.sessionProjections`): `references/shape-18-session-projection.md`
- Shape 19: Web search/fetch provider plugin (`ctx.web`): `references/shape-19-web-search-provider.md`

## Constraints

- This skill catalogs shape and DSL only — it doesn't judge which shape
  fits a given plugin intent. That call belongs to `harness-eng`,
  informed by the task at hand.
- **`ctx.agent` does not exist at the pinned tag.** A plugin body that
  reads `ctx.agent` was written from memory of an older rc — pass the `Agent` explicitly instead, or use
  `ctx.agents.currentInitiator()`/`requireInitiator()`. See "Agent-passing
  and `agent.inbox`" above before touching any call that assumes
  `ctx.agent`.
- **Don't switch models from `agent/request`.** The hook is deprecated;
  record a Session selection with `agent.model.select(...)` instead (see
  the Agent-passing section).
- **`Inbox` is not an importable runtime class.** Access pending inbox
  state through `agent.inbox` (the confirmed `nextTurn`/`nextStep`/
  `clear`/`append`/`prepend`/`replace`/`remove`/`splice` surface); don't
  call `agent.inbox.hasPending()` or `agent.inbox.claim()` — neither is
  public at this tag.
- Don't invoke an extension-point name (a `ctx.on` event string, a
  service name, a method like `agent.followup()`, or a slot key) that
  isn't confirmed in this file or in a doc you've just re-fetched. A
  plausible-sounding name is still an invented one. This includes literal
  field names on a request object this skill left as a placeholder
  comment (Shapes 5, 6, 9, 10, 14, 17) — confirm those against the cited source
  file, don't guess them from the prose description. For Shape 10
  specifically, a slot key must appear in `slots.md`'s "Conversation
  hierarchy" or the generated Client inspect catalog — don't register
  into a key invented from what "feels like" it should exist.
- Where this skill flags a doc as thin or a signature as unconfirmed
  (Shape 4's `ctx.provide()` correction, the Agent/Inbox section's
  import-specifier gap, Shapes 5/6/7/8/9/10/12/14/17/18's unrestated request-type
  fields), stay
  thin rather than filling the gap — re-fetch DSH's docs for the specific
  call, and log friction via `hedgehog friction add` if the docs still
  don't cover it, instead of shipping a plugin against a guessed API.
- Tool-shape plugins go through `pnpm generate:tool <name>` first; this
  skill's Shape 1 snippet is for extending or hand-checking generated
  output, not for hand-authoring a tool plugin from scratch.
- Stability varies by shape. Shapes 1-4 are the most settled. Shape 5
  (Agent Team), Shape 6's tree and naming model, Shapes 7 (Jobs) and 8
  (Workflow, abstract seams by the docs' own description), Shape 12
  (Schedule) and Shape 13's timed questions (behind an experimental,
  manually enabled mode) are more likely to move between tags. Shape 10
  (Web Client slots) has a large surface: the `client-resources.md`
  provider contract is confirmed, but the full owner-props table per slot
  key is not exhaustively transcribed. Shape 11 (Agent presets) leaves
  `PresetDefinition`'s field shape unresolved. The `ctx.agents.create`/
  `resume` and `ctx.agentLoop` surface leaves `CreateAgentOptions`/
  `ResumeAgentOptions`/`AgentHandle`/`AgentFactory` unresolved beyond
  their method signatures. Shape 14 (PTC provider / sandbox) leaves its
  request/result/policy types unresolved beyond method signatures. Shape
  15 (Working directory) is thin beyond its four confirmed methods.
  Shape 16 (Git worktrees) sits on an experimental package shipped off by
  default. The Plugin state records note records that `appendPluginRecord` is
  reserved for DSH's own experimental packages. Shape 17 leaves
  `McpServerRegistration` unresolved, and Shape 18's unit contract is
  confirmed but its package README is unread. Shape 19 leaves
  `LocalizedText` and the `WebError` constructor unresolved. Treat every gap as a gap,
  not as settled.
- Doesn't cover the bundle/manifest wrapper (`package.json`'s `dsh.bundle`
  block, `files`, `cordis.patch.yml`'s `insert` entry) — that wrapper is
  the same across every shape and is the generator's concern, not this
  skill's.
