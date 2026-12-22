# Phase Transition Checks

Open this file when a layer is verified and the next phase is about to start.

## Phase Transition Checks

`hedgehog claim` hands out a layer only once its dependency is
`complete`, and `join` only after every plugin's `bundle`; none of that
is re-checked by hand. Two inputs the graph cannot see:

Before claiming `smoke`, confirm the smoke-prompt placeholder at
`.hedgehog/dsh-smoke/<plugin-name>.md` has been replaced with a real
task prompt — a `smoke` task claimed against the generator's original
`TODO: replace...` placeholder will fail `verify` in a way that reads
like a DSH problem when it's actually an unfinished `scaffold` step.
Also confirm `DEEPSEEK_API_KEY` resolves (a `.env` copied from
`.env.example` and filled in is the usual path) — `smoke` is the first
layer that boots a real DSH profile and calls the model, so a missing
key surfaces here as `MISSING_CREDENTIAL`, not as a DSH or plugin bug.
`hedgehog-bootstrap-deepseek-harness-core` raises this once at project
start; re-check it here if that was skipped or the key has expired.
