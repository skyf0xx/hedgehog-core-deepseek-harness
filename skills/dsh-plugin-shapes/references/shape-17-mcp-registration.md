## Shape 17: MCP server registration plugin (`ctx.mcpManager`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that brings its own
MCP server — the server's tools then reach the model through the ordinary
MCP client path — without asking the user to configure it in Settings.
Confirmed against `docs/subsystems/mcp.md`'s generated Cordis surface
(`McpServerManager`, package `packages/mcp/mcp-manager`). The Web and
Desktop profiles mount the manager once; in any other profile, reach it
with `ctx.get('mcpManager')` (Shape 4's optional-dependency pattern) rather
than `inject`.

```ts
export const inject = ['mcpManager']
export function apply(ctx: Context) {
  ctx.mcpManager.register('acme-docs', {
    /* transport, endpoint, budgets — McpServerRegistration, validated like a configured entry */
  })
}
```

`register(name, entry)` contributes one server for the calling plugin's
lifetime and returns an idempotent disposer; `name` is the server key and
tool namespace, unique across configured and registered servers, and the
call throws when the name is taken, the entry is invalid, or the manager is
disposed. A registered entry is enabled while registered, and its removal
awaits the instance's unmount, so plugin disposal withdraws the server's
tools before settling. The other confirmed methods: `list()` (configured,
then registered, then retained records, without mounting or probing),
`probe(name, options?)` (connect, list tools, and close without touching
the live instance), and the `@Remote` management surface `watch`,
`restart`, and `probeFromClient` the Settings page calls. A plugin that
reacts to server health listens for **`mcp-manager/status`** (parallel,
`(name, status)`; lifecycle operations don't wait for listeners).

**Honesty note:** `McpServerRegistration`, `McpManagedServerView`,
`McpManagedServerStatus`, `McpProbeOptions`, and `McpProbeResult`'s fields
are owned by `packages/mcp/mcp-manager/README.md` and its `src/types.ts`,
which this skill did not read. Read them before constructing an entry, and
log friction via `hedgehog friction add` if they don't resolve the shape.
`ctx.mcpManager` is distinct from configuring one `@deepseek-ai/dsh-mcp-client`
row per server in `cordis.patch.yml`, which is bundle composition.
