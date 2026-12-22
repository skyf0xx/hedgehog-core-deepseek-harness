# Planning intake (Phase 0)

Open this file when a new plugin starts, before its `scaffold` task can be claimed.

## Planning intake (Phase 0, before any build layer)

Run once per new plugin, before that plugin's `scaffold` task can be
claimed. Always surface this as an explicit question to the user, even
when confident which answer fits — never infer the answer from the
plugin's apparent complexity and proceed without asking: mechanical
intake (name + goal + outcome, fast) or the full BMAD shelf
(brainstorming → brief → PRD → UX spec, the same procedure
`full-stack-app`/`pwa-app` run, archived to `.hedgehog/BMAD/`)? A trivial
single-tool plugin usually wants mechanical; a plugin with real ambiguity
in its hook, UI, or protocol-driver shape can genuinely benefit from
BMAD's elicitation — that's context for how to phrase the question and
state a recommendation ("this sounds trivial enough for mechanical
intake — sound right, or do you want the full BMAD pass?"), not a license
to skip asking it. The choice is the user's, not fixed by this core.

Ask it as its own distinct, dedicated prompt — a yes/no or
multiple-choice tool call, not folded into the same turn as any other
question (e.g. confirming the plugin's name, the mechanical path's next
step). End the turn there and wait for the user's actual answer before
starting either path; do not proceed to any step of either path in the
same response that states the question.

**Anti-pattern:** stating a recommendation and continuing in the same
turn — "Let's do mechanical intake since this is trivial — now, what
should we call the plugin?" — does not satisfy "surfacing it as an
explicit question," even though it names both options and states a
recommendation. Mentioning the choice is not the same as asking it: the
turn must end on the question alone, with intake work starting only
after the user replies.

**Mechanical path:**

1. **Confirm the plugin's name and goal with the user** — the plugin
   name becomes `{module}` everywhere in the compiled graph (directory
   name under `plugins/`, commit scopes), so confirm it matches the generator's naming rule (lowercase,
   starts with a letter, letters/digits/hyphens only) before adding the
   intent. State the goal (what the plugin does) and outcome (what
   "done" looks like — usually: boots under DSH, completes the smoke
   task, bundles cleanly) in plain terms and get explicit go-ahead before
   writing anything to the build graph.
2. **Add the intent**: `hedgehog intent add --id <plugin-name> --goal
   "<what this plugin does>" --outcome "<what done looks like>"` — one
   call per plugin, no BMAD archive, no mined brief. Run `hedgehog plan`
   next to compile it against this core's `core.yaml` into the
   six per-plugin layer tasks, then `hedgehog status` to show the
   compiled chain.
3. **Commit planning intake's output as one commit**,
   `chore(planning): intake` — the committed intent
   (`.hedgehog/intents/<plugin-name>.json`) and root `CLAUDE.md`'s filled
   placeholders, if this is the project's first intent.
   `.hedgehog/hedgehog.db` is gitignored and derived — `hedgehog plan`
   compiles it from the committed intent, and `hedgehog db rebuild`
   re-derives it from that same intent plus git history.
4. **Hand off to `bootstrap`** (first plugin) or straight into The Loop
   (an additional plugin in an already-bootstrapped project) once the
   commit lands.

**BMAD path:**

1. **Run `hedgehog-planning-intake`'s Phase 0 in full**, the same shared
   shelf `full-stack-app`/`pwa-app` run: state the BMAD attribution, then
   `bmad-forge-idea` → `bmad-brainstorming` → `bmad-product-brief` →
   `bmad-prfaq` → `bmad-prd` → `bmad-ux` → `bmad-deep-recon`, archived to
   `.hedgehog/BMAD/` with that skill's fixed layout. This plugin's own
   name, goal, and shape (tool, hook, UI, or protocol-driver — see
   `dsh-plugin-shapes/SKILL.md`) should fall out of the PRD and UX spec by
   the end of this pass.
2. **Mine `.hedgehog/BMAD/04-prd.md` into one intent**: the plugin name
   (matching the generator's naming rule, same constraint as the
   mechanical path's step 1), goal, and outcome, drawn from the PRD's
   Features/FRs rather than typed fresh — this core still has one intent
   per plugin, so mining collapses the PRD to that single call rather
   than one intent per Feature the way `full-stack-app` does. Confirm the
   mined name/goal/outcome with the user before writing anything, the
   same go-ahead the mechanical path's step 1 gets.
3. **Add the intent and continue exactly as the mechanical path's steps
   2–4**: `hedgehog intent add`, `hedgehog plan`, `hedgehog status`, the
   `chore(planning): intake` commit (this path's commit also includes
   `.hedgehog/BMAD/`, archival and immutable from here), then hand off to
   `bootstrap` or The Loop.

`planner` decides when this section first runs. Every additional plugin
in an already-built project runs this section again, from the top, as
its own intake (see Stop Condition below).
