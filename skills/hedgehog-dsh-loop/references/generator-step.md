# The generator step

Open this file when a plugin's `scaffold` task is about to be claimed.

## The generator step (before `scaffold` can be claimed)

`scaffold`'s scope files don't get hand-authored — they get generated.
**Run `pnpm generate:tool <plugin-name>` from the repo root before
claiming a plugin's `scaffold` task.** It produces the plugin's
`package.json` (with the `dsh.bundle.patch` block and pinned deps),
`cordis.patch.yml`, a stub `src/index.ts` that typechecks and boots
(`execute()` throws "not implemented"), `tsconfig.json`, a placeholder
smoke-prompt file at `.hedgehog/dsh-smoke/<plugin-name>.md`, and a
dev-patch `cordis.yml` for the local `pnpm dsh web --patch` launch loop.
It also appends the plugin's bullet to the root `README.md` and installs
the plugin's dependencies, which updates `pnpm-lock.yaml`. `scaffold`'s
scope covers all of these except `cordis.yml`: the generator writes the
checkout's absolute path into it, so it is gitignored and a fresh
checkout recreates it with `pnpm generate:overlay <plugin-name>`.

The generator runs before the claim, so its output is already in the
working tree when `hedgehog claim` snapshots it. `hedgehog verify` then
commits everything inside `scaffold`'s scope, generated files included.

This changes what `harness-eng`'s `scaffold`-layer work actually is: not
writing these files from scratch, but confirming the generator's output
matches the plugin's actual intent and adjusting anything that needs a
judgment call the generator can't make — then filling in the smoke-prompt
placeholder with a real one-line task prompt that will exercise the
plugin end-to-end once `logic` and `wiring` are done. `scaffold`'s own
`verify` (`node tools/generators/verify-scaffold.mjs {module}`) checks
the generator's output is well-formed; it does not check the smoke
prompt is real rather than still the TODO placeholder, so `harness-eng`
confirms that by inspection before presenting the layer.

If `pnpm generate:tool <plugin-name>` hasn't been run yet for a plugin
whose intent already exists, that's the first thing to do — not a build
step to work around by hand-writing the scaffold files.
