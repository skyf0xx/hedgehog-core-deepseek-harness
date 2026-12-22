# Correction Protocol (this core)

Open this file when a verify failure or a defect in already-verified work calls for the Correction Protocol.

## Correction Protocol

The steps are `hedgehog-orchestrating`'s "Correction Protocol". Check
the LSP tool's findReferences/incomingCalls against the symbol before
patching, so a fix to one plugin's shared type does not miss a caller in
another. For this core:

- **A correction ripples forward through one plugin's own chain.** A
  wrong `logic` layer ripples through the same plugin's `wiring`,
  `smoke`, and `bundle`, each its own small commit in order. The wrong
  layer is usually `complete` already, so it is `hedgehog reopen
  <task-id> --confirm` that returns it and every `complete` layer
  downstream in that plugin's chain to `planned` in one call.
- **Other plugins are untouched.** Layers are module-axis, so patching
  plugin A's `logic` leaves plugin B's tasks alone.
- **`join` re-runs when the correction touches something it depends on**:
  a shared type, a workspace-level dependency, anything `join`'s
  workspace-wide typecheck could catch. `join` is `once: true`, so fix
  each affected plugin's chain forward to `bundle`, then let `join`
  re-claim and re-verify once.

`harness-eng` re-runs whichever layer the patch targets; no other agent
takes part.

### Post-build entry

The procedure is `hedgehog-orchestrating`'s "Post-build entry". This
core routes here when something is wrong in a plugin already past
`bundle` or `join`. Another plugin is new scope (this skill's Planning
intake), not a post-build entry.
