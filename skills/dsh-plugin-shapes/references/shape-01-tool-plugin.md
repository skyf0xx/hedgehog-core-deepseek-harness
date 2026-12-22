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

**Conditional activation (`dsh-v0.2.2-rc.3`, `tools.md`'s "Conditional
activation").** `ctx.tools` is `ToolsService`, and `register(definition,
options?)` takes an optional `ToolRegistrationOptions` whose `when(context)`
decides, once per proposed step, whether the tool is declared to the model
and callable in that step's batch (PTC subcalls included). `context` is a
`ToolActivationContext`: `agent`, the step's captured `modelSelection`
(`provider`, `model`, optional `reasoningEffort`), and a `signal` an async
condition must observe. Omitting `when` enables the tool; returning `false`
hides it from declarations and dispatch; a rejection fails step
preparation, recorded on the turn as `TOOL_ACTIVATION_FAILED`. A condition
must not mutate registrations or start tool work:

```ts
ctx.tools.register(defineTool({ /* ... */ }), {
  when: ({ modelSelection }) => modelSelection.provider === 'deepseek-official',
})
```

A call outside a model step (no `ResolvedToolSet`) cannot reach a
conditional registration — `ctx.tools.executable()` excludes it — so keep a
tool unconditional when other plugins call it programmatically. A tool body
whose composition or call lacks a required Agent, service, or open turn
throws `ToolContextUnavailableError` (`TOOL_CONTEXT_UNAVAILABLE`); a thrown
`HarnessError` records its `name` and `code` as the result's structured
`error`.
