## Shape 3: UI plugin

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that drives interactive input or contributes to the built-in Web
Client, rather than registering a tool or a passive hook. Per DSH's own
docs, this shape is real but less stable than the tool shape — the docs
at the tag pinned above describe it only at the level below, with no full
worked example:

- Registers on `session/event` the same way a hook plugin does (see
  Shape 2's `ctx.on('session/event', ...)` pattern) to observe turn,
  step, tool-call, and compaction activity as it streams.
- Drives input via `agent.followup()` / `agent.steer()` — named in DSH's
  docs as the mechanism a UI plugin uses to inject or redirect input, but
  no full signature or code example for either call was present at that
  tag.
- Can contribute a `ConversationNodeDefinition` to the built-in Web
  Client — named as a real extension point, but again with no worked
  example at that tag.

**Honesty note:** treat `agent.followup()` and `agent.steer()` as
confirmed to exist by name; their exact signatures are now resolved by
the Agent-passing section below. `ConversationNodeDefinition` does not
appear in `slots.md` —
the real, doc-verified Web Client contribution mechanism
is the general `ctx.slots` registry and, for the right-Sidebar
specifically, `ctx.sidebarRightTabs`, both catalogued in full as Shape
10, below. Use Shape 10 for any new UI-plugin work rather than this
shape's older, thinner description.
