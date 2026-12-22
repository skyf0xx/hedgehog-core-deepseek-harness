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

`harness-eng`'s `scaffold` work is confirming the generator's output
matches the plugin's intent, adjusting what needs a judgment call, and
replacing the smoke-prompt placeholder with a real one-line task prompt
that exercises the plugin end to end once `logic` and `wiring` are done.
`scaffold`'s `verify` (`node tools/generators/verify-scaffold.mjs
{module}`) checks the output is well-formed but not that the smoke prompt
is still the TODO placeholder, so `harness-eng` checks that by
inspection before presenting the layer.
