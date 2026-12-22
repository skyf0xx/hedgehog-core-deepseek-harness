---
name: hedgehog-bootstrap-deepseek-harness-core
description: Use once, at the start of a new Hedgehog project on the deepseek-harness core, to land the pre-verified DSH/Cordis plugin workspace and verify it's green. Runs as the only move of the `bootstrap` agent on this core — there are no add-on steps, unlike full-stack-app. Invoked automatically by `planner` after Confirm & Lock.
---

# Hedgehog Bootstrap — deepseek-harness Core

Lands a `deepseek-harness` project's whole workspace by copying this
package's pre-built, pre-verified `workspace/` instead of generating it
live. The output is deterministic, so it is committed once upstream: the
pnpm workspace pinned to exact DeepSeek Harness (DSH) and Cordis
versions, the six-layer `core.yaml`, and the tool-plugin generator under
`tools/generators/`. There are no add-on steps and no per-project
decisions.

`plugins/` starts empty (a `.gitkeep`). A plugin is created later by
`pnpm generate:tool <name>`, and `harness-eng` takes it from there.
Bootstrap lands the toolchain, proves it is wired correctly, and stops.

## What lands

Everything under `workspace/`, copied to the repo root:

- `core.yaml` — the six-layer sequence every plugin intent runs through.
- `package.json` — pinned dependencies. `@deepseek-ai/dsh` and
  `@deepseek-ai/dsh-tools` share one pin; `@deepseek-ai/cordis` is pinned
  independently of DSH's `rc` cadence. A later bump keeps them separate.
  `workspace/package.json` holds the exact versions.
- `pnpm-workspace.yaml` — `packages: ["plugins/*"]`.
- `plugins/` — empty except for `.gitkeep`.
- `tools/generators/` — `cli.mjs` (entry point), `tool/generate.mjs` with
  its `template.*.tmpl` files, and `verify-scaffold.mjs` (the `scaffold`
  verify command, a structural check; `logic`'s `tsc --noEmit` checks the
  code).
- `.env.example` — documents `DEEPSEEK_API_KEY`, which DSH's
  `dsh-credentials-local` provider reads from a project-root `.env`.
- `README.md` — an index with a `## Plugins` section. `pnpm generate:tool`
  appends one bullet after the `<!-- plugin-readme-links -->` marker.

`pnpm install` regenerates `node_modules` from the committed
`pnpm-lock.yaml`.

## Steps

### 1. Confirm this hasn't already run

`core.yaml` at the repo root, or a prior `chore: workspace` commit
(`git log --grep="^chore: workspace"`), means the core landed; stop. On a
`hedgehog init --deepseek-harness` install, `workspace/` sits inside the
first commit (`chore: install Hedgehog`), so `core.yaml`'s presence is
the only signal. On a plain `init` where `planner` picked this core at
Phase 0, `workspace/` lands mid-history with its own `chore: workspace`
commit (step 7). A fault in the landed core is a Correction Protocol case
(`hedgehog-dsh-loop`): patch the file at its source.

### 2. Land this package's `workspace/`

On a flagged install the files are already present (same check as step
1). On a plain `init`, copy `workspace/`'s contents to the repo root and
merge this package's `CLAUDE.core.md` into root `CLAUDE.md`, filling the
`{{CORE_SECTION}}` placeholder a deferred install leaves unfilled (skip
when filled). Every file under "What lands" is on disk afterward.

### 3. Confirm Node and `pnpm`

`node -v` must satisfy `engines.node` in the workspace `package.json`
(the pinned DSH refuses older runtimes); when it does not, stop and name
the Node version to install. `pnpm` must be on `PATH` for step 5. `dsh`
ships inside `@deepseek-ai/dsh` and is reachable after step 5 as `pnpm
dsh`, so check `pnpm dsh --version` once install finishes.

### 4. Set up the DeepSeek API credential

`scaffold`, `logic`, and `wiring` are typecheck and structural checks.
`smoke` and `dsh web` boot a real profile and call the model, so they
need `DEEPSEEK_API_KEY`. Copy `.env.example` to `.env` yourself with
`DEEPSEEK_API_KEY=` blank, and tell the user the file exists and that
they fill the value in directly in their editor or filesystem; a live
credential stays out of chat history and logs. Raise this now so it does
not surface as a failure three layers in. `.env` is gitignored.

### 5. Install

```bash
pnpm install
```

It resolves against the committed `pnpm-lock.yaml` with no lockfile
changes. A lockfile diff means the shipped `pnpm-lock.yaml` does not
match `package.json`, a packaging bug (see **If verification fails**).

### 6. Verify

```bash
pnpm -r exec tsc --noEmit
```

This is the `join` layer's verify command, run against an empty
`plugins/`. It passes trivially, and that pass proves the toolchain
wiring. An actual TypeScript or resolution error (not "no packages
found") means the shipped toolchain config is broken.

### 7. Commit

```
chore: workspace
```

One commit for the verified copy, on a project that ran plain `init`. On
a flagged install `workspace/` is already inside `chore: install
Hedgehog`, `git status` is clean, and this step is a no-op. `core.yaml`
at the repo root is the durable record that the core landed.

## If verification fails

A clean copy of `workspace/` that fails `pnpm install` (lockfile drift)
or the `join` verify command means the shipped template is broken. Stop
and report exactly what failed. The fix is to update `workspace/` in this
package and ship a new version; a consuming project's copy stays as
shipped.

## Constraints

- Runs once per project, as the `bootstrap` agent's only move on this
  core.
- A variation that needs an add-on is a new core decision for `planner`'s
  Phase 0.
- Generating a plugin (`pnpm generate:tool`) or writing `plugins/*`
  content is `harness-eng`'s work, per plugin intent, after bootstrap.
