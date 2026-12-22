---
name: dsh-pin-upgrade
description: Use when a new DeepSeek Harness (DSH) release appears and this repo's pin (workspace/package.json's @deepseek-ai/dsh and @deepseek-ai/dsh-tools) may need bumping to it. Triggers on "new DSH release", "deepseek-harness released", "check for a DSH update", "bump the DSH pin", or a deepseek-ai/deepseek-harness release URL. Covers this core package's own upgrade to feature parity with upstream — not something a consuming project or harness-eng runs.
---

# DSH Pin Upgrade

This upgrades **this repo**, the core package, and never a project built
with it. `harness-eng` and the other shipped skills do not invoke it; it
is excluded from the published package's `files` and from
`hedgehog-core.yaml`.

**The goal is feature parity with the tag being adopted.** A bump that
only confirms nothing broke is incomplete: a capability the new tag
documents and `dsh-plugin-shapes` does not yet catalog (a new confirmed
event, a `ctx.*` service, a subsystem doc that went from thin to
worked-example-complete) gets cataloged in step 4, on every bump.

`workspace/package.json` pins `@deepseek-ai/dsh` and
`@deepseek-ai/dsh-tools` to an exact tag (`ARCHITECTURE.md`'s "Working on
this core" owns the policy). `dsh-plugin-shapes/SKILL.md` guarantees its
catalog only as of the tag in its "Verified against" line, so re-verify
that file before bumping the pin.

## Steps

1. **Confirm a newer tag exists.** Read the current pin from
   `workspace/package.json`. For a linked release URL with an `#anchor`
   (it 404s as a fetch target), fetch
   `https://github.com/deepseek-ai/deepseek-harness/releases` and read the
   entry off that page.

2. **Read the release notes for every version between the pin and the
   target**, since a skipped intermediate alpha can carry a change the
   latest notes omit. Weigh both directions equally: removals, renames,
   and breaking shifts, and new features, sections, services, or a thin
   doc becoming complete enough to catalog.

   Each item you find (a `ctx.something` added or removed, a type demoted
   from class to interface, a renamed method, a new event, a new
   subsystem, an "Out of scope" item in `dsh-plugin-shapes/SKILL.md` that
   a doc now resolves) needs its owning subsystem doc identified. Add
   that doc to step 4's fetch list when `dsh-plugin-shapes/SKILL.md` does
   not cite it, and fetch it before calling the item resolved (added,
   corrected, or left out with a reason). A release-note symbol change no
   subsystem doc confirms goes to `hedgehog friction add`.

3. **Grep this repo for anything a removed or renamed feature touches.**
   An empty grep means no code fix is needed. The grep covers existing
   code only: a new `ctx.*` service or event never appears in it, because
   nothing here uses it yet, and that absence is the parity gap. Every
   new-feature item goes to step 4. A catalog claim about a symbol the new
   tag has falsified ("doesn't exist", "confirmed") is also step 4's, even
   when nothing here calls the symbol.

4. **Re-verify `dsh-plugin-shapes` against the new tag's docs.** Open
   `dsh-plugin-shapes/SKILL.md` and every file under its `references/`,
   and read the "Verified against DSH tag" statement and each file's doc
   citations. They name the doc set the catalog draws from, and the
   fetch list derives from them on every run. Add to it any doc step 2
   identified, and the new tag's release notes. Fetch the set at the new
   tag and diff each doc claim by claim against the catalog (event names,
   service and method signatures, "doesn't exist" and "was removed"
   claims) and against sections of a cited doc the catalog lacks. Both
   outcomes are mandatory:
   - **Corrections**: a catalog claim now wrong (renamed, removed,
     signature changed).
   - **Parity additions**: a confirmed event, service, method, or shape
     the docs support and the catalog lacks, including a "Not covered"
     subsystem whose blocker (a thin doc, a missing example) the new tag
     resolved. Add it as a new shape or extend one, with the same
     doc-verified code and honesty-note treatment as the rest.

   Update the catalog and its "Verified against" section (the exact doc
   set this check used) before touching the pin line, even when nothing
   needs correcting or adding. A new `ctx.*` service in a "Not covered"
   subsystem moves it into scope as a new shape.

5. **Bump the pin.** Update `@deepseek-ai/dsh` and `@deepseek-ai/dsh-tools`
   in `workspace/package.json` and in the generator's
   `template.package.json.tmpl` (its `engines.dsh` range and `dsh-tools`
   pin), and match `@deepseek-ai/cordis` to the version the new `dsh`
   package's peer range names (`npm view @deepseek-ai/dsh@<tag>
   peerDependencies`). Keep the root and workspace `package.json`
   `engines.node` equal to the new `dsh` package's. Delete
   `workspace/pnpm-lock.yaml` and `workspace/node_modules`, then run
   `pnpm install` inside `workspace/` on that Node version: an existing
   lockfile keeps stale resolutions of peer packages that older `latest`
   dist-tags pointed to, and DSH then fails at startup with `does not
   provide an export named …`. Confirm every `@deepseek-ai/dsh-*` lockfile
   entry resolves to the pinned tag, apart from the few shared libraries
   with their own versions. The dependency review fails a lockfile that
   resolves a package with a high-severity advisory; pin a patched
   transitive version through `pnpm.overrides` in `workspace/package.json`
   (the `@modelcontextprotocol/*` entries are one such set). Removal of
   importers for `plugins/*` directories absent from disk is expected pnpm
   pruning.

   Verify against the new pin before merging: scaffold a plugin with
   `pnpm run generate:tool <name>`, run `verify-scaffold.mjs`, `pnpm
   --filter <name> exec tsc --noEmit`, `NODE_OPTIONS=--experimental-strip-types
   pnpm dsh --profile headless --patch plugins/<name>/cordis.yml
   --dump-config`, and `pnpm --filter <name> build` plus `pnpm --filter
   <name> pack`. Then start the headless profile once without a key and
   confirm it stops at `MISSING_CREDENTIAL` rather than a plugin import
   failure. Afterwards delete the scaffolded plugin, `workspace/.hedgehog/`,
   and the generator's `README.md` link.

6. **Bump this package's version**: `npm version <patch|minor> -m "chore:
   bump version to %s" --no-git-tag-version` in the repo root (the
   `release` script, run manually so the bump commit batches with the pin
   change). A new DSH minor line, or a catalog that gains shapes, is a
   minor bump.

7. **PR and merge** per `ARCHITECTURE.md`'s "Working on this core". The
   repo disables GitHub squash-merge, so use `gh pr merge --rebase`, after
   CI passes.

## Scope

- Only the plugin-authoring surface is in scope: the doc set
  `dsh-plugin-shapes/SKILL.md` currently cites, the generator, and the
  bundle/manifest shape. An app-runtime change (UI behavior, performance,
  a removed persistence backend this repo never references) does not hold
  a bump. The doc set grows with `dsh-plugin-shapes`, so read it fresh
  each run.
- Do not add this skill to `hedgehog-core.yaml`.
