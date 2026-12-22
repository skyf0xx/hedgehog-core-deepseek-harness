---
name: hedgehog-dsh-loop
description: Use for every unit of work on the deepseek-harness core, from planning intake through the six-layer scaffold → logic → wiring → smoke → bundle → join build, gated by `hedgehog verify` and committed one layer at a time. Triggers on "next step", "next phase", "what's next", or the start of any work session on a bootstrapped deepseek-harness project. Also covers this core's own planning intake and Correction Protocol.
---

# Hedgehog DSH Loop

The operating loop for a bootstrapped `deepseek-harness` project:
`hedgehog claim --owner <owner> --count <n>` emits the packet for every
ready layer, run each through `harness-eng`, `hedgehog verify` gates and
commits it. The build graph (`.hedgehog/hedgehog.db`) is the live list —
query it via `hedgehog status`/`hedgehog ready`, never re-derive state
from prose. This core's `core.yaml`, already the source of
truth, defines the six compiled layers and this core's module axis:
`{module}` is a plugin name, and a project builds one intent per plugin
it wants to add to the workspace. This is the same module-axis mechanism
`full-stack-app` uses per domain module — not the linear, single-module
degenerate case `landing-page`'s loop implements — which is why
`core.yaml` declares `pattern: vertical-slice`. Because layers vary
independently per plugin, a single `hedgehog claim` call can return
**multiple** ready tasks at once (e.g. `logic` for one plugin and
`scaffold` for another, claimed together) — never assume `--count N`
returns exactly one task the way a linear chain's loop would. Two
plugins' `scaffold` tasks are never claimed together: both scopes include
the shared `README.md` and `pnpm-lock.yaml`, so they serialize.

One agent, `harness-eng`, builds every layer for every plugin — there is
no per-layer or per-stage agent handoff the way other cores split
build vs. copy vs. review work. `join` is the one layer that is
`once: true` and `exclusive: true`: it runs after every plugin's
`bundle` layer is complete, typechecks the whole workspace together, and
is the cross-plugin integration check the per-plugin layers can't be.

## Planning intake (Phase 0, before any build layer)

Read [Planning intake (Phase 0)](references/planning-intake.md) when a new plugin starts, before its `scaffold` task can be claimed.

## The generator step (before `scaffold` can be claimed)

Read [The generator step](references/generator-step.md) when a plugin's `scaffold` task is about to be claimed.

## The Loop (every unit of work)

1. **Run `hedgehog claim --owner <owner> --count <n>`.** `<owner>` is
   this session (a stable id — session id or equivalent). It emits one
   task packet per ready layer (STATUS/INTENT/RELEVANT RULES/INHERITED
   DEBT/WHY NOW/BLOCKED DOWNSTREAM/ALLOWED SCOPE/VERIFICATION) — trust
   it: `hedgehog claim` never hands out a layer whose dependency isn't
   `complete`, so there's no separate gate check to run by hand. With
   multiple plugins in flight, or independent layers ready across
   plugins, **this can return more than one task** — read every packet
   returned, don't assume the first is the only one. `hedgehog ready`
   previews the same decision without claiming anything.
2. **For each claimed packet, confirm its layer's prerequisites**: for
   `scaffold`, confirm `plugins/<plugin-name>/` exists from `pnpm
   generate:tool` (see above). If it does not, run the generator now:
   the root `README.md` and `pnpm-lock.yaml` it touches are inside
   `scaffold`'s scope. For every other layer, the packet's ALLOWED SCOPE
   and the prior layer's landed commit are the only inputs needed.
3. **Delegate the packet to `harness-eng`**, which does the layer's
   actual work against that plugin: `scaffold` confirms/adjusts generator
   output and fills the smoke prompt; `logic` implements `execute()` (and
   any supporting code) in `src/index.ts` and the rest of `src/`;
   `wiring` fills in `cordis.patch.yml` and any `package.json` wiring
   needed for the plugin to load under a real DSH profile; `smoke`
   confirms the filled-in smoke prompt actually exercises the plugin,
   then relies on the layer's own `verify` command to prove it end to
   end; `bundle` confirms the package is pack-ready; `join` (once, after
   every plugin's `bundle` is complete) resolves any cross-plugin
   typecheck break the per-plugin layers couldn't see in isolation. Every
   layer before `join` has its verify radius equal to its own scope —
   internally-consistent-only; `join`'s `exclusive: true` is what marks it
   as the layer where the real test bar and the `reviewer` pass belong
   (`hedgehog-orchestrating`'s "Test-depth and review rule" states the
   full rule).
   Multiple claimed packets for different plugins can be worked in
   whatever order is convenient — they're independent unless a Correction
   Protocol patch links them (see below). If a dispatch by name reports
   `harness-eng` as not found — expected right after `init`/`update`
   installed it this same session — see root CLAUDE.md's "Delegating on
   this host" note rather than treating it as fatal.
4. **`harness-eng` runs its own self-test** for the layer before
   presenting its work — necessary, not sufficient. This is a sanity
   check the agent does for itself; it does not move the task and does
   not commit its own work. Committing is always the orchestrating
   session's act via `hedgehog verify`, regardless of which layer
   produced the change.
5. **Hit a DSH breaking change, undocumented CLI/manifest behavior, or a
   manifest shape that shifted mid-build? Log it immediately** — `hedgehog
   friction add "<note>" [--task <task-id>]` — before doing anything else
   to work around it. See Friction log below; this is not optional
   housekeeping saved for later, it's the next action the moment the
   surprise happens.
6. Once `harness-eng`'s work for a claimed layer is presented and (for
   `scaffold`) any judgment-call adjustments are settled, **run `hedgehog
   verify <task-id> --owner <owner>`.** It checks the touched files
   against that packet's ALLOWED SCOPE, runs the layer's `VERIFICATION`
   command, and on a pass writes the commit (the exact Conventional
   Commit message from `core.yaml`, e.g. `feat({module}):
   logic`) and unlocks the next layer for that plugin. On a scope
   violation or a failing check, the task moves to `blocked` with a
   `blocked_reason` of `scope_violation` or `verification_failed`, and
   nothing downstream for that plugin unlocks. Fix the work, then run
   `hedgehog retry <task-id>` to return the task to `planned`, claim it
   again by task id, and verify again — `hedgehog verify` only accepts a
   task currently held in `building`, so a blocked task has to go back
   through `retry` and `claim` first. Don't hand-commit around it.

   A `blocked` task anywhere in the graph makes `hedgehog claim --count
   <n>` refuse to hand out anything at all, with a non-zero exit naming
   the blocked task(s). Fix and `retry` it before claiming more. A
   **targeted** `hedgehog claim <task-id> --owner <owner>` is exempt —
   that's how the just-retried task gets reclaimed above. A lease the
   same `claim` call reaps for having just expired is exempt too: that
   call still claims whatever else is ready, and the reaped task lands in
   NEEDS ATTENTION for the next `claim` call to stop on.
7. **After `smoke` verifies clean** for a plugin
   (`NODE_OPTIONS=--experimental-strip-types dsh --profile headless
   --patch plugins/{module}/cordis.yml "<task>"` exits 0, proving the
   plugin boots under DSH's builtin `headless` profile and completes one
   real task, no human required) — see Visibility step below before
   moving on to `bundle`.
8. **Repeat** — `hedgehog claim --owner <owner> --count <n>` again for
   whatever layers are ready next, across every plugin in flight.

Each `hedgehog verify` call commits exactly one plugin's one layer; a
wrong layer is fixed forward later via the Correction Protocol.

## Visibility step (advisory, after `smoke` passes)

Read [Visibility step](references/visibility-step.md) when a plugin's `smoke` task is `complete`.

## Friction log

Given DSH's pace of change (root `CLAUDE.md`'s constants section), this is
one of the most frequently invoked instructions in this file, not a
footnote: **call
`hedgehog friction add "<note>" [--task <task-id>]` on any DSH breaking
change, undocumented CLI or manifest behavior, or a manifest shape that
shifted from what an earlier layer assumed** — a `--dump-config` flag
behaving differently than the last plugin's `wiring` layer found it, a
`headless` exit code meaning something new, a `cordis.patch.yml` field
that got renamed, anything where the pin in `package.json`
turns out to not mean what it meant last time. Log it the moment it's
hit, mid-layer, not after the fact from memory. The rest of the friction
procedure (what a good note carries, what `tweaker` does with it) is
`hedgehog-orchestrating`'s "Friction log".

## Correction Protocol

Read [Correction Protocol (this core)](references/correction-protocol.md) when a verify failure or a defect in already-verified work calls for the Correction Protocol.

## Phase Transition Checks

Read [Phase Transition Checks](references/phase-transition-checks.md) when a layer is verified and the next phase is about to start.

## Rules

- **`harness-eng` builds every layer for every plugin.** There is no
  per-stage agent split — one agent's judgment carries the whole plugin
  from scaffold confirmation through bundle.
- **The generator runs before `scaffold` is claimed, always.** Don't
  hand-author scaffold-layer files to route around running `pnpm
  generate:tool` — that defeats the point of having a generator for the
  repeatable 80% of a new plugin.
- **Friction logging is not optional and not deferred.** Any DSH
  surprise — breaking change, undocumented behavior, shifted manifest
  shape — gets `hedgehog friction add`'d the moment it's hit. Given
  DSH's pre-1.0 cadence, treat this as a default reflex during every
  layer, not a step reserved for something dramatic.
- **The Visibility step never blocks.** Offering `pnpm dsh web --patch
  ...` after `smoke` passes is advisory every time — skipping it never
  stops `bundle` from being claimed or verified.
- **A correction to one plugin stays scoped to that plugin**, except
  where it touches something `join` depends on cross-plugin — see
  Correction Protocol above for exactly when `join` re-runs.
- **A wrong layer is fixed at its source** — the Correction Protocol,
  not a downstream workaround (e.g. don't patch `bundle` to route around
  a `logic` bug that belongs in `logic`).

## Stop Condition

No Polish Loop on this core — v0.1 ships no visual/UI review agents;
`smoke`'s automated verify plus the advisory Visibility step are the
whole verification story past `join`. Offer the fresh-context handoff
once every claimed task shows `complete` per `hedgehog status` — in
practice, either every plugin's full six-layer chain is complete and
`join` has landed (the natural unit when the project's whole intent set
is done), or a single plugin's own six-layer chain is complete and no
other intent is queued (the natural unit for one plugin at a time). Use
judgment for which framing fits the moment, the same way `hedgehog
boundary`'s check applies regardless of which framing prompted the ask.

Confirm it with `hedgehog boundary` before offering the handoff: it
exits 0 only when nothing is in flight, the working tree is clean, and
the last closed task completed its intent, and names which of the three
failed otherwise. No layer's `ALLOWED SCOPE` covers `.hedgehog/friction/log.md`,
so friction entries logged mid-build never ride along with a layer's own
verify-commit — if it shows uncommitted at this point, commit it
standalone first (`git add .hedgehog/friction/log.md && git commit -m
"chore: friction log"`) before running `hedgehog boundary`, or its
clean-tree check fails on a path no layer was ever going to commit.
`hedgehog quiesce` answers only the in-flight third —
the right check while waiting out a correction, not the one for clearing
context. The same command is what decides any mid-build `/clear` too,
and `hedgehog boundary --handoff` prints the block the next session
opens with: where the build is, what's next and why, and what's blocked.

Tell the user plainly that the build is complete and that clearing
context now costs nothing — the build graph, the friction log, and the
commit log hold everything a fresh session needs. Before naming the two
ways forward, **offer to launch the built plugin(s) live**:
`pnpm dsh web --patch plugins/<plugin-name>/cordis.yml` for each plugin
in the build, opening `127.0.0.1:3080` with it loaded, so the user can
see and use what was just built before deciding whether to tweak it or
add more scope — the same offer the Visibility step makes per-plugin
after `smoke`, re-surfaced here at whole-build completion.

Then name **both** ways forward (the shape follows `hedgehog-orchestrating`'s
"Stop Condition"):

- **Adjustments to what's built** — a `tweaker` session, in a *new* chat
  window, not a subagent call inside this one. Tell the user plainly:
  close this chat window and open a new one, then paste this to start
  it:

  > (Paste this in a **new** chat window/session — not this one:)
  >
  > The build is complete — `harness-eng` built every plugin's six
  > layers through `join`. Use the tweaker agent: first review the
  > friction log and ask me for feedback on the build, then take my
  > tweak requests one at a time.

- **New scope** — another plugin. This skill's Planning intake runs
  again for that plugin, `hedgehog plan` compiles its own six-layer
  chain, and The Loop resumes exactly as it did for the first plugin. A
  new plugin is additive by construction, independent of every other
  plugin already built, save for whatever `join` catches once its own
  `bundle` lands.

Don't start making tweaks or planning a new plugin in the current,
already-large context; that's what the fresh session is for.
