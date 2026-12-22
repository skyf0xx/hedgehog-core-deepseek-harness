## Shape 14: PTC provider / sandbox-confinement plugin (`ctx.ptcRuntime`, `ctx.sandbox`, `ctx.sandboxPolicy`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


Three abstract-seam
services, confirmed against `docs/subsystems/ptc-runtime.md` and
`docs/subsystems/sandbox.md` — the same class-form pattern as Shape 4,
applied to PTC execution and process confinement. A custom PTC composition
requires the `sandbox` and `sandboxPolicy` services, not just `ptcRuntime`, so a plugin
providing its own PTC backend declares all three as class-form services (or
`inject`s the other two if it only consumes them):

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

export default class MyPtcRuntime extends Service {
  static inject = ['sandbox', 'sandboxPolicy']

  constructor(ctx: Context) {
    super(ctx, 'ptcRuntime')
  }

  resolve(request /* : PtcRunRequest */) {
    // validate supported options, apply deployment defaults, return a PtcRunSpec
  }

  async run(spec /* : PtcRunSpec */) {
    // execute; program/budget/substrate failures resolve in PtcRunResult,
    // only Service Definition contract misuse rejects
  }
}
```

Confirmed `ctx.ptcRuntime` methods (both abstract — a provider implements
them): `resolve(request: PtcRunRequest): PtcRunSpec`, `run(spec:
PtcRunSpec): Promise<PtcRunResult>`. Confirmed `ctx.sandbox` method:
`confine(argv, policy, signal?): Promise<ConfinedArgv>` — wraps an argv
(never a shell string — a shell-shaped caller passes `['bash', '-c',
command]`) so it executes confined under `policy`; silent unconfined
passthrough is forbidden, so a provider must fail closed rather than return
the original argv when it cannot enforce. Confirmed `ctx.sandboxPolicy`
methods: `resolve(request?: SandboxPolicyRequest): SandboxExecutionPolicy`
(the complete per-call policy — an approved explicit mode outranks the
session's last `sandbox/mode` event, which outranks the deployment
default; throws `SandboxInvalidRootError` (`SANDBOX_INVALID_ROOT`) for a
relative or NUL-containing recorded cwd), `overrideOf(session): SandboxMode
| undefined` (the session's logged override alone, without the deployment
default applied), and `registerWritableRoot(session, directory): () =>
void` (permit writes under one absolute directory in that Session's future
`workspace-write` operations; the calling context owns the effect, grants
are runtime-only and must be registered again after resume or fork, and on
Windows only the harness file tools honor them). `confine` can also reject
with `SandboxPreparationError` (`SANDBOX_PREPARATION_FAILED`,
`SANDBOX_INVALID_TEMP_ROOT`) when the provider cannot prepare host state
for the mode.

**In-memory state (`dsh-v0.2.1-alpha.3`).** `PtcRunRequest` takes an
optional `stateOwner?: object`: omission requests a fresh one-shot
environment, and a consumer passing an owner must `await
runtime.release(owner)` when that owner ends (cleanup failures reject that
call). Stateless providers ignore it, and retained state is never durable or
part of the Session format. A provider's `programFormat`
(`PtcProgramFormat`) is `'function-body'` (top-level `await`/`return`),
`'repl'`, `'scoped-repl'`, or `'script'` (the last three: top-level
declarations, `await`, and a final expression whose value is the completion
value, without top-level `return`); a retained `repl` shares one scope,
while each `scoped-repl` call starts with copies of the top-level bindings
earlier calls left, so it can declare those names again. `retainsState`
reports memory retention independently of the source form. The shipped
Node provider (`packages/ptc-runtime/ptc-runtime-node/README.md`) defaults
to `executionMode: persistent-in-memory` running the scoped REPL (`replScoped`
defaults to `true` with it); `per-call` and `vm-script` are the other modes.

**Run output and bindings (`ptc-runtime.md`).** `PtcRunResult` carries
`output: PtcOutput[]` (text and image entries in emission order,
`{ type: 'text', text }` or `{ type: 'image', attachment }`; concatenate
adjacent text without separators) and an optional `outputTruncated`, in
place of a log-string array. `PtcRunRequest` takes an optional
`discardCompletion?: boolean` that omits the completion value without JSON
validation. A binding function is `(args, signal?: AbortSignal) =>
Promise<PtcJsonValue>`; `args` must be lossless JSON, and a resolution may
also be a host-issued `PtcImage` (`new PtcImage(path, attachment)`) or a
`PtcInspectableValue` (`new PtcInspectableValue(value, text)`, JSON data
delivered unchanged whose host text is shown only when the unchanged value
is inspected directly); both classes export from
`@deepseek-ai/dsh-ptc-runtime`. Program-side `inspect(...values)` displays
text, objects, and `Image` values. A binding namespace's `global` matches
`[A-Za-z_$][A-Za-z0-9_$]*`, excludes ECMAScript keywords and strict-mode
names (`RESERVED_BINDING_WORDS`), and refuses `console`, `inspect`, and
`Image` (`RESERVED_BINDING_GLOBALS`). Contract misuse rejects with
`PtcRuntimeError`. The `'output-limit'` failure now means the required
completion value exceeded the configured cap; captured-output overflow is
reported as `outputTruncated`. A custom Node bootstrap configured through
`launch.bootstrapPath` speaks protocol 6, and a custom persistent provider
reports state loss to preserve the model's reminder after a host reset
(`upgrade-guide/v0.2.3-alpha.3/ptc-state-loss`,
`v0.2.3-alpha.4/ptc-bootstrap-protocol`).

**`ctx.sandbox.describe(signal?)`** reports the built-in runner a provider
already selected (`SandboxBackendDescription`: `runner`, `enforcement`)
without wrapping argv, preparing state, or probing; it resolves `undefined`
while the choice is unknown, when the chain is unavailable, or for an
operator-supplied runner. `ctx.sandboxPolicy.resolve` derives the
`workspace-write` boundary from the calling Session's current working
directory, so a Host move of the Session moves the boundary.

**Honesty note:** `PtcRunRequest`, `PtcRunSpec`, `PtcRunResult`,
`SandboxPolicy`, `SandboxExecutionPolicy`, `SandboxPolicyRequest`, and
`ConfinedArgv`'s exact fields are substantial doc-given types not fully
transcribed here — read `docs/subsystems/ptc-runtime.md`'s "The run:
request in, result out" / "Captured output and the failure taxonomy"
sections and `docs/subsystems/sandbox.md`'s "Per-call policy" / "Wrapped
argv and classification dialects" sections before constructing one. Only
the first two sandbox modes can be sent to a provider — a
`danger-full-access` consumer spawns its original argv and never calls
`ctx.sandbox` at all; don't route that mode through `confine`. Treat this
shape as more likely to move between tags than Shapes 1-4, the same
caution Shapes 7/8's abstract-seam framing gets.
