## Shape 15: Session working-directory plugin (`ctx.workingDirectory`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that reads or
changes a Session's active working directory — the `working_directory`
tool's own backing service, confirmed against
`docs/subsystems/working-directory.md`'s generated Cordis surface. A
directory change is local to one Session: it affects relative filesystem
operations, newly started processes, instruction discovery, skills, and
file completion, but not existing terminals or persistent shells, and
never moves the Session's sandbox writable root or project membership.

```ts
export const inject = ['workingDirectory']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'cd-and-report',
    // ...
    async execute(args, exec) {
      if (!exec.agent) throw new Error('needs a calling agent')
      const dir = await ctx.workingDirectory.set(exec.agent, args.path, exec.signal)
      return dir
    },
  }))
}
```

Confirmed methods: `get(session: Session): string` (reads the logged value
without filesystem I/O), `ensure(agent: Agent, signal?): Promise<string>`
(validates the current directory and restores the original project if it
disappeared), `set(agent: Agent, path: string, signal?): Promise<string>`
(validates and durably records a requested change — `path` may be absolute
or relative to the current directory; rejects when the target isn't an
existing directory). Each committed change attempts to queue a model-facing
notice through the ordinary Agent inbox (Shape 2's inbox events); a notice
failure is only warned, never rolled back — the directory change itself
stays committed, and the next admitted request receives the current value
regardless. Directory context never enters the system prompt.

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
