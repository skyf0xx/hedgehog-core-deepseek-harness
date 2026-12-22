## Shape 16: Git worktree plugin (`ctx.worktrees`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


**An experimental package** (`packages/experimental/worktree`) — confirmed against
`docs/subsystems/worktrees.md`'s generated Cordis surface. A plugin that
creates a retained Git worktree (a fresh branch and checkout) for an Agent
to work in, then switches that Session's effective directory into it via
Shape 15's `ctx.workingDirectory`:

```ts
export const inject = ['worktrees']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'create-worktree',
    // ...
    async execute(args, exec) {
      if (!exec.agent) throw new Error('needs a calling agent')
      const worktree = await ctx.worktrees.create(exec.agent, {
        name: args.branchName, // optional; omission generates a name
        from: args.revision,   // optional local commit/branch/tag; omission selects HEAD
      }, exec.signal)
      return worktree.path
    },
  }))
}
```

Confirmed methods: `create(agent: Agent, request?: CreateWorktreeRequest,
signal?: AbortSignal, onPhase?: (phase: CreateWorktreePhase) => void):
Promise<CreatedWorktree>` — `onPhase` receives `'prepare'` and `'checkout'`
before each stage and must not throw — pins the requested local
revision before allocating the checkout (never fetches missing objects,
never copies staged/unstaged/untracked/ignored files from the source
checkout), fails if the branch name or checkout path already exists, and
only switches the calling Session's working directory after Git setup
succeeds. `CreatedWorktree` carries `path` (canonical absolute checkout
directory), `branch`, `baseCommit` (the resolved commit object name), and
`repositoryRoot` (the source checkout's canonical root). The calling
Session's existing sandbox policy must already permit writes to the
destination and the shared Git administration directory — this shape
doesn't grant new write permissions, it only requires them to already be
in place.

`restore(agent, request: RestoreWorktreeRequest, signal?, onPhase?):
Promise<RestoredWorktree>` checks a removed worktree out again at its
recorded `path` from its `branch`, or recreates the branch at `baseCommit`
when it's gone (`branchRecreated: true`); uncommitted changes are not
recovered, an existing directory fails, and the calling Session's working
directory doesn't change. The service records each creation in the Session
log and, when the creating Session is archived, removes a clean,
unreferenced checkout (branches and commits remain; its `retainOnArchive`
setting keeps every checkout). `cleanupOf(session, revision)` reads an
archive cleanup's `WorktreeCleanup` (`revision`, `status`: `scheduled`,
`retained`, `removed`, or `failed`), and **`worktree/cleanup`** (emit,
`{ sessionId, path, cleanup }`) fires at admission and at settlement.

**Honesty note:** this package ships switched off by default (loaded
through the optional "Change requests & worktrees" bundle in the GUI plugin
manager, the standalone worktree bundle in other profiles, or an explicit
composition) and the doc itself frames it as experimental —
treat the surface as more likely to shift than Shapes 1-4's, the same
caution Shape 5's Agent Team package gets. Cancellation or failure can
retain partial Git/filesystem artifacts with no automatic cleanup; the
thrown error identifies their location, per the doc, but don't assume a
plugin can clean those up itself without re-reading that section.
