---
name: hedgehog-dsh-loop
description: Use for every unit of work on the deepseek-harness core, from planning intake through the six-layer scaffold → logic → wiring → smoke → bundle → join build, gated by `hedgehog verify` and committed one layer at a time. Triggers on "next step", "next phase", "what's next", or the start of any work session on a bootstrapped deepseek-harness project. Also covers this core's own planning intake and Correction Protocol.
---

# Hedgehog DSH Loop

The loop for a bootstrapped `deepseek-harness` project. The cycle (claim,
dispatch, verify, repeat), debt and decisions, the test-depth and review
rule, the Friction log, the Correction Protocol, and the Stop Condition
are `hedgehog-orchestrating`'s; this skill supplies what is specific to
DSH. `hedgehog core show` prints the six layers (`scaffold` → `logic` →
`wiring` → `smoke` → `bundle` → `join`).

`{module}` is a plugin name, and a project builds one intent per plugin.
`core.yaml` declares `pattern: vertical-slice`, so one `hedgehog claim`
call can return several ready tasks at once (`logic` for one plugin,
`scaffold` for another); read every packet returned. Two plugins'
`scaffold` tasks serialize, because both scopes include the shared
`README.md` and `pnpm-lock.yaml`.

`harness-eng` builds every layer of every plugin; there is no per-layer
agent handoff. `join` is `once: true` and `exclusive: true`: it runs after
every plugin's `bundle` is complete, typechecks the whole workspace, and
is the cross-plugin check the per-plugin layers cannot be. It is the layer
where the test bar and the `reviewer` pass belong.

## Planning intake (Phase 0, before any build layer)

Read [Planning intake (Phase 0)](references/planning-intake.md) when a new plugin starts, before its `scaffold` task can be claimed.

## The generator step (before `scaffold` can be claimed)

Read [The generator step](references/generator-step.md) when a plugin's `scaffold` task is about to be claimed.

## This core's loop

Dispatch each packet to `harness-eng` per `hedgehog-orchestrating`'s
cycle. Per layer, `harness-eng` does this:

- `scaffold` confirms or adjusts generator output and fills the smoke
  prompt.
- `logic` implements `execute()` and supporting code in `src/`.
- `wiring` fills in `cordis.patch.yml` and the `package.json` wiring that
  loads the plugin under a real DSH profile.
- `smoke` confirms the smoke prompt exercises the plugin; the layer's own
  `verify` proves it end to end.
- `bundle` confirms the package is pack-ready.
- `join` resolves cross-plugin typecheck breaks.

Before dispatching `scaffold`, confirm `plugins/<plugin-name>/` exists
from `pnpm generate:tool`; when it does not, run the generator now (the
`README.md` and `pnpm-lock.yaml` it touches are in `scaffold`'s scope).
Packets for different plugins are independent and can be worked in any
order, unless a Correction Protocol patch links them.

After `smoke` verifies clean for a plugin (`NODE_OPTIONS=--experimental-strip-types
dsh --profile headless --patch plugins/{module}/cordis.yml "<task>"` exits
0, proving the plugin boots under the builtin `headless` profile and
completes a real task), run the Visibility step before `bundle`.

## Visibility step (advisory, after `smoke` passes)

Read [Visibility step](references/visibility-step.md) when a plugin's `smoke` task is `complete`.

## Friction on this core

DSH is pre-1.0, so friction is frequent here. `hedgehog friction add
"<note>" [--task <task-id>]` the moment a DSH breaking change,
undocumented CLI or manifest behavior, or a shifted manifest shape
appears: a `--dump-config` flag behaving differently than the last
plugin's `wiring` found it, a `headless` exit code with a new meaning, a
renamed `cordis.patch.yml` field, a pin in `package.json` that no longer
means what it meant. Log it mid-layer, before working around it.

## Correction Protocol

Read [Correction Protocol (this core)](references/correction-protocol.md) when a verify failure or a defect in already-verified work calls for the Correction Protocol.

## Phase Transition Checks

Read [Phase Transition Checks](references/phase-transition-checks.md) when a layer is verified and the next phase is about to start.

## Rules

- Run `pnpm generate:tool` before claiming `scaffold`; the generator
  writes the repeatable 80% of a new plugin, so scaffold files stay
  generated.
- The Visibility step never blocks: skipping it never stops `bundle`.
- A correction to one plugin stays scoped to that plugin, except where it
  touches something `join` depends on (see the Correction Protocol
  reference).

## Stop Condition

This core ships no Polish Loop; `smoke`'s verify and the advisory
Visibility step are the verification past `join`. The stop is
`hedgehog-orchestrating`'s "Stop Condition", reached either when every
plugin's six-layer chain is complete and `join` has landed, or when one
plugin's chain is complete and no other intent is queued.

At completion, before naming the two ways forward, offer to launch each
built plugin live with `pnpm dsh web --patch plugins/<plugin-name>/cordis.yml`
(`127.0.0.1:3080`), so the user can use what was built before deciding
whether to tweak or add scope.

New scope on this core is another plugin: this skill's Planning intake
runs again for it, `hedgehog plan` compiles its own six-layer chain, and
the loop resumes. A new plugin is independent of every plugin already
built, save for whatever `join` catches once its own `bundle` lands.
