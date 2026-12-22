# Correction Protocol (this core)

Open this file when a verify failure or a defect in already-verified work calls for the Correction Protocol.

## Correction Protocol

The steps are `hedgehog-orchestrating`'s "Correction Protocol". Check
the LSP tool's findReferences/incomingCalls against the symbol before
patching, so a fix to one plugin's shared type doesn't miss a caller in
another. For this core specifically:

- **A correction ripples forward through one plugin's own chain.** A
  wrong `logic` layer for a given plugin ripples through that same
  plugin's `wiring`, `smoke`, and `bundle` — each its own small commit,
  in order, claim → fix → verify at each step. The layer being corrected
  is usually already `complete` by the time the problem surfaces (that's
  the normal way a Correction Protocol pass gets triggered — a later
  layer breaks and traces back to an earlier one that already verified
  clean), so the reopening step is `hedgehog reopen <task-id> --confirm`,
  not `hedgehog retry` — `retry` only returns an already-`blocked` task to
  `planned`; it does nothing for a `complete` one. `reopen` also reopens
  every already-`complete` layer downstream of it in the same plugin's
  chain, in one call, so `wiring`/`smoke`/`bundle` don't need reopening
  individually. If a fix instead lands as a hand-authored commit outside
  `hedgehog verify` (rare — prefer `reopen` first), record it with
  `hedgehog reconcile confirm <task-id> --reason "<why>"`.
- **A correction to one plugin does not ripple to other plugins.**
  Because layers are module-axis (independent per `{module}`), patching
  plugin A's `logic` layer has no effect on plugin B's tasks — don't
  re-verify or re-touch a different plugin's chain just because a
  sibling plugin needed a fix.
- **Unless the correction touches something `join` depends on
  cross-plugin.** If the patch changes a shared type, a workspace-level
  dependency, or anything else `join`'s workspace-wide typecheck could
  catch, `join` re-runs after every affected plugin's own chain is fixed
  — not before. `join` being `once: true` means it only unlocks after
  every plugin's `bundle` is complete in the first place, so a
  correction that reopens `join` is really: fix each affected plugin's
  chain forward to `bundle` again, then let `join` re-claim and re-verify
  once all of them land.

The orchestrating session runs this protocol and owns every commit in
it. `harness-eng` re-runs whichever layer the patch targets — there's no
other agent to hand off to, unlike a core that splits build and review
across agents. Use `conventional-commits` when a correction touches
several layers in one working-tree pass and needs splitting back into
per-layer commits.

### Post-build entry

The procedure is `hedgehog-orchestrating`'s "Post-build entry". This
core routes here when something is wrong in a plugin that's already
shipped past `bundle` (or past `join`).

**New scope on this core isn't a post-build entry.** Another plugin is a
new intent: it goes through this skill's Planning intake above, run again
for that plugin, then `hedgehog plan` compiles its own six-layer chain.
Post-build entry is for fixing something already built.
