## Shape 15: Session working-directory plugin (`ctx.workingDirectory`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that reads a Session's directory or, as a Host operation, moves
it — confirmed against `docs/subsystems/working-directory.md`'s generated
Cordis surface. A Session works in one directory: relative paths resolve
from it, and it is the workspace root that the `workspace-write` boundary,
the Files tree, directory listings, change summaries, instruction
discovery, skills, and file completion follow. Existing terminals and
persistent shells keep their own directories, and project membership stays
anchored to the original project. The model has no tool that moves the
directory (there is no `working_directory` tool), and the `set` caller is a
Host operation that chose the directory — worktree creation, the forge
panel, an SDK request — because a model-supplied path would move the
write boundary with it. A plugin that exposes a tool should read, not set:

```ts
export const inject = ['workingDirectory']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'report-directory',
    // ...
    async execute(args, exec) {
      if (!exec.agent) throw new Error('needs a calling agent')
      return ctx.workingDirectory.get(exec.agent.session)
    },
  }))
}
```

Confirmed methods: `get(session: Session): string` (the committed
directory without filesystem I/O: the directory of the last Host move, the
original project before any, or the deployment default),
`host(session: Session): { id, cwd } | undefined` (the execution host the
last `workspace-root/change` selected, or `undefined` while the local host
is selected; plugins that must read the files the Agent's tool calls touch,
such as project instruction and skill discovery, take the checkout from
it), `ensure(agent: Agent, signal?): Promise<string>` (validates the
current directory and restores the original project if it disappeared), and
`set(agent: Agent, path: string, signal?): Promise<string>` (validates and
durably records a move — `path` may be absolute or relative to the current
directory; rejects when the target isn't an existing directory). Every
recorded change is a `workspace-root/change` event; the `working-directory/change`
events of an older log are ignored. Each committed change attempts to queue
a model-facing notice through the ordinary Agent inbox (Shape 2's inbox
events); a notice failure is only warned, never rolled back. The separate
`dsh-working-directory-context` plugin validates the directory through
`ensure` before each prompt assembly and shows it to the model in
user-context snapshots (naming the selected execution host's directory when
the model cannot switch hosts); the service itself adds no directory line to
requests. Directory context never enters the system prompt.

Failures are `WorkingDirectoryError`s: `ensure` throws
`WORKING_DIRECTORY_UNAVAILABLE` when the original project is also gone or
the service is disposed; `set` throws `WORKING_DIRECTORY_INVALID` for an
empty path and `WORKING_DIRECTORY_NOT_FOUND` for a path that isn't an
existing directory. A plugin that runs a resource operation on a directory
(removing a checkout, say) coordinates with validation through the
**`working-directory/access`** waterfall — `(request: { agent, path:
string | null, signal }, next) => Promise<string>`: a listener that must
wait awaits its operation, then calls `next()`; every other listener calls
`next()` at once; a rejection fails that access and leaves the recorded
directory unchanged.
