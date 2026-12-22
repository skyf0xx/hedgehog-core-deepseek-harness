## Shape 1: Tool plugin

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


The most common and cleanest shape — a plugin that gives the model a new
callable capability. Registers via `ctx.tools.register(defineTool({...}))`
from `@deepseek-ai/dsh-tools`, inside function-form `apply`:

```ts
import { defineTool } from '@deepseek-ai/dsh-tools'

export const inject = ['tools']

export function apply(ctx) {
  ctx.tools.register(defineTool({
    name: 'greet',
    description: 'Greet someone by name.',
    parameters: {
      name: { type: 'string', required: true, description: 'The name to greet' },
    },
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    async execute(args) {
      return `Hello, ${args.name}!`
    },
  }))
}
```

`ctx.tools` is itself an injected service — `inject = ['tools']` is required, not
optional, or the plugin throws `cannot get property "tools" without inject` at
load time.

`defineTool` infers and validates `args` from `parameters`. `execute`
returns the canonical value declared by `output.schema`; `output.render`
converts that value into model-facing content blocks. This is the shape
`pnpm generate:tool <name>` scaffolds — reach for the generator first for
this shape, and use this snippet only to extend or hand-check generated
output, not to hand-roll a tool plugin from scratch.

**Registering a tool mid-session** (a `ctx.tools.register` call after
agents already exist, which fires `tools/change`) is recorded in the
Session log as a developer-role `ToolAdditionBlock`/`ToolRemovalBlock`,
per `docs/subsystems/llm-streaming.md`. A model route whose resolved
model info declares `toolUpdate` receives those incremental tool updates
instead of a re-sent complete tool list, which keeps the provider's KV
cache prefix intact; a route without `toolUpdate` still declares the
complete list on every request. Nothing in the tool plugin's own body
changes either way — don't try to opt into or detect this from the
plugin; it's the adapter's and Session's concern.

**Per-Agent tool availability (`tools.md`'s "Tool registries, roots, and
model steps", `packages/core/tools/README.md`).** `ctx.tools.register(
definition)` takes the definition only; there is no `when` option, no
`resolve()`/`executable()`, and no `TOOL_ACTIVATION_FAILED`. A tool that
only some Agents should see lives in an `AgentToolRegistry` (exported with
`NativeToolRegistry` and `ToolStep` from `@deepseek-ai/dsh-tools/pipeline`)
that the plugin includes in `ctx.tools`; `set(agent, names)` replaces the
registered tool names that Agent sees (an empty list hides every tool,
an unregistered name throws). Call it when the Agent is created or
resumed, at load for `ctx.agents.list()`, when the state the condition
reads changes, and on `agent-preset/selected`. Each model step captures
`ctx.tools.getAll(agent)` as a `ToolStep` before it starts, so a change
applies from the next step:

```ts
import { defineTool } from '@deepseek-ai/dsh-tools'
import { AgentToolRegistry } from '@deepseek-ai/dsh-tools/pipeline'

export const inject = ['tools', 'agents']

export function apply(ctx: Context) {
  const registry = new AgentToolRegistry()
  ctx.effect(() => registry.register(defineTool({ /* ... */ })), 'my-tool')
  ctx.tools.include(registry)
  const sync = (agent: Agent) => {
    registry.set(agent, agent.model.current()?.provider === 'deepseek-official' ? ['my-tool'] : [])
  }
  for (const agent of ctx.agents.list()) sync(agent)
  ctx.on('agent/created', ({ agent }) => { sync(agent) })
}
```

The unscoped view (no Agent) lists every registered tool, and a call
without an Agent reaches the tool body, which checks `exec.agent` when it
needs one. `ctx.tools.restrict({ deny })` accepts a name nothing offers
yet. Registration rules: a duplicate name in one scope, a name an
inclusion in the scope already offers, and the reserved `run_code` name
fail (`ToolCompositionError`, `INVALID_TOOL_COMPOSITION`). A root registry
that is unloaded fails lookups as `ToolRegistryUnavailableError`
(`TOOL_REGISTRY_UNAVAILABLE`). `ToolDefinition` also carries an optional
`host` mode (`'bound'`, `'explicit'`, `'independent'`; omitted means the
tool runs only on the local host and a call targeting another host fails
as `HOST_UNSUPPORTED`) and a `guidance` system-prompt section that
`tools.md` marks discouraged for new tools: describe a new tool in its
schema and parameter descriptions instead.

A tool body
whose composition or call lacks a required Agent, service, or open turn
throws `ToolContextUnavailableError` (`TOOL_CONTEXT_UNAVAILABLE`); a thrown
`HarnessError` records its `name` and `code` as the result's structured
`error`.
