## This project's core: deepseek-harness

Builds DeepSeek Harness (DSH) plugins: TypeScript modules that extend
DSH's Cordis-based plugin kernel with new tools, hooks, UI behavior, or
services other plugins can consume. One intent per plugin — the module
axis this core builds along — so a project with several plugins runs
several independent six-layer chains through the same fixed sequence.
Scaffolding is automatic (`pnpm generate:tool`), real generators produce
the repeatable structure rather than an agent freehand-authoring
boilerplate, and a real DSH boot (`headless`, then optionally the Web UI)
proves a plugin works rather than trusting a typecheck alone.

DSH is pre-1.0 and its docs warn of breaking changes between `rc` tags.
This core treats that churn as the expected cost of building early:
friction gets logged with `hedgehog friction add` and fixed forward.

### The skills

- **`hedgehog-dsh-loop`** — every unit of work once bootstrapped:
  `hedgehog claim` emits the packet for each ready layer across every
  plugin in flight, `harness-eng` builds it, `hedgehog verify` gates and
  commits it. Also covers this core's planning intake (adding a plugin
  intent), the generator-before-scaffold step, the advisory `dsh web`
  visibility step after `smoke` passes, and the Correction Protocol for
  fixing a wrong upstream layer. Invoke it at the start of any build
  session and for "what's next".
<!-- hedgehog:bootstrap-only start -->
- **`hedgehog-bootstrap-deepseek-harness-core`** — run **once**, at
  project start, to land the pinned pnpm workspace and generator
  tooling. Skip if `core.yaml` already exists at the repo root.
<!-- hedgehog:bootstrap-only end -->
- **`dsh-plugin-shapes`** — the plugin-body construction library: the
  four DSH plugin shapes (tool, hook, UI, protocol-driver/service) with
  real, doc-verified DSL. `harness-eng` consults it at the `logic` layer
  instead of re-deriving DSH's API from memory.
- **`conventional-commits`** — when a change spans several layers in one
  working-tree pass and needs splitting back into per-layer commits
  (mainly Correction Protocol cleanups).

### The agents

- **`harness-eng`** — builds every layer for every plugin, one
  continuous engineering role per plugin with no build/review split.

## The constants

### Stack (locked — manual re-pin only, no add-ons on this core)

**`@deepseek-ai/dsh`** and **`@deepseek-ai/dsh-tools`**, pinned to an
exact `rc` tag (not a caret range — pre-1.0 semver isn't trustworthy yet)
· **`@deepseek-ai/cordis`**, the plugin kernel DSH is built on, pinned to
its own exact stable version — Cordis is versioned independently of
DSH's `rc` cadence, so its pin is not the same string as the other two ·
**pnpm workspace** rooted at the repo root, one package per plugin under
`plugins/*` · **TypeScript**, `tsc --noEmit` as the `logic` and `join`
layers' gate. See `package.json` for the exact pinned versions
currently in effect.

The pin moves only when a human re-pins it by hand after evaluating what
broke, then regenerates and re-verifies the whole workspace. A task that
needs something the pinned version lacks is logged with `hedgehog
friction add` and reported.

### Layout

```text
core.yaml                the six-layer sequence: scaffold, logic, wiring, smoke, bundle, join
package.json             pnpm workspace root, pinned dsh/cordis/dsh-tools versions
pnpm-workspace.yaml      packages: ["plugins/*"]
pnpm-lock.yaml           lockfile; each generated plugin adds an importer
README.md                index of plugins; the generator appends one bullet per plugin
plugins/
  <plugin-name>/
    package.json         dsh.bundle.patch block, this plugin's own pinned deps
    cordis.patch.yml     the patch row that loads this plugin into a profile
    cordis.yml           dev-patch overlay for `pnpm dsh web --patch`; holds an absolute path, so it is gitignored
    tsconfig.json
    src/index.ts         the plugin's own TypeScript: name, apply(ctx), the chosen shape's DSL
tools/generators/
  cli.mjs                entrypoint: `tool <name>` (the generator) and `overlay <name>` (rewrites a plugin's cordis.yml)
  tool/generate.mjs      the tool-plugin generator
  tool/template.*.tmpl   package.json, cordis.patch.yml, and plugin-body templates
  verify-scaffold.mjs    the scaffold layer's structural verify command
.hedgehog/
  hedgehog.db            the build graph (gitignored): one intent per plugin, its six compiled tasks per intent
  dsh-smoke/
    <plugin-name>.md     the real task prompt the smoke layer runs headless against
```

### Core rules

- **Scaffolding is generated.** `pnpm generate:tool <name>` produces a
  plugin's manifest, patch row, and a typechecking stub; `harness-eng`
  confirms and adjusts that output.
- **One generator: tool plugins.** Hook, UI, and protocol-driver plugins
  are hand-authored against `dsh-plugin-shapes`, because their
  extension-point vocabulary is less stable. Extending generator coverage
  is a `planner` Phase-0-scoped decision for this core package, not a
  build task.
- **Visibility is split from verification.** `smoke`'s headless run alone
  gates the commit. `pnpm dsh web --patch ...`, offered after `smoke`
  passes (live at `127.0.0.1:3080`), is advisory.
- **A plugin's shape is a judgment call; its DSL is not.** `harness-eng`
  picks tool, hook, UI, or protocol-driver; `dsh-plugin-shapes` supplies
  the confirmed DSL and owns the rule against inventing extension-point
  names.
- **A correction stays scoped to its own plugin**, except where it
  touches what `join`'s workspace-wide typecheck depends on
  (`hedgehog-dsh-loop`'s Correction Protocol).
