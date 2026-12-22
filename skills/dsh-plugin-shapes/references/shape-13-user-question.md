## Shape 13: User-question plugin (`ctx.userQuestions`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that needs a human answer before an agent continues — a
permission gate, a plan-review step, a clarifying choice inside a tool —
or that supplies an alternative answering surface. Confirmed against
`docs/subsystems/user-questions.md`'s generated Cordis surface
(`UserQuestionService`, package `@deepseek-ai/dsh-user-questions`).

**Asking** — `ask(request)` runs the scoped answerer waterfall and waits
for the answer; `askTimed(request, callId, timeoutMs)` waits for a bounded
foreground window and then returns `{ pending: true, callId }` so the
agent can continue independent work (the question stays answerable, and a
late reply arrives as a new user message):

```ts
export const inject = ['userQuestions']
export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'pick-target',
    // ...
    async execute(args, exec) {
      const { answers } = await ctx.userQuestions.ask({
        agent: exec.agent,
        signal: exec.signal,
        questions: [{
          id: 'env',
          question: 'Which environment should this deploy to?',
          options: [{ label: 'staging' }, { label: 'production' }],
        }],
      })
      const env = answers.find(a => a.id === 'env')
      return env?.custom ?? env?.selected[0] ?? 'staging'
    },
  }))
}
```

Confirmed request shape: `AskUserQuestionRequest` carries `questions:
AskUserQuestionItem[]`, optional `agent`, optional `signal`, and at most
one of `wait: { callId, timed? }` (card-keying for Client answerers) or
`timeoutMs` (a blocking request with a Host deadline, an integer from 1 to
2,147,483,647; the two are mutually exclusive, and without either the
request waits indefinitely). Each item
is `{ id, question, detail?, header?, options?: { label, description? }[],
multiSelect?, intent? }`. `intent` changes presentation only and is one of
`{ kind: 'plan-review', approve: <option label>, callId? }` (requires
`detail`) or `{ kind: 'approval', approve, reject, remember?, subject?,
display? }` — a blocking permission decision that requires one question
with `detail` and option labels covering exactly `reject` and `approve`
plus the optional `remember` pair (`{ approve, reject }`, persistent
choices behind a remember toggle, absent when the caller cannot save
decisions); it rejects multi-select and timed waits. `subject`
(`{ name, icon? }`) is recognition metadata, never an authorization
identity. The answer is `{ answers: { id, selected:
string[], custom?: string }[] }` — for single-select, `custom` overrides
and `selected` is empty; an item with empty `selected` and no `custom` is
a skipped question. A blocking deadline is forwarded to answerers as
`timeout: { id }`; only the owner observes the remaining time through the
`@Remote` `watchTimeout` stream or permanently disables expiry through
`holdTimeout`, and at expiry the Host cancels the request and `ask()`
rejects with `ASK_TIMED_OUT` while the Turn stays active.

**Who may ask:** when `agent` is supplied it must be the registry's exact
live instance of an **ordinary Session** — an agent with subagent origin
has no human answerer and is rejected with `DELEGATED_CALLER`; a stale
instance with `CALLER_NOT_LIVE`; an aborted signal with `ASK_ABORTED`. `askTimed`
rejects a non-integer, non-positive, or oversized wait with
`BAD_TIMEOUT`. `UserQuestionError` extends `HarnessError`, so a tool that
lets it propagate surfaces `{ name, code }` to the model. An answerer failure that is not a
`HarnessError` becomes `PROVIDER_ERROR` with the original message and the
original as `cause`; a `HarnessError` from an answerer keeps its own `name`
and `code`.

**Answering** — a plugin providing its own answer surface listens on the
**`user-questions/request`** waterfall (agent-scoped): return an
`AskUserQuestionAnswer` to claim the request, or `next()` to delegate to
the next answerer:

```ts
ctx.on('user-questions/request', async (request, next) => {
  if (!canAnswerHere(request)) return next()
  return { answers: await collectAnswers(request.questions, request.signal) }
})
```

A timed request arrives with `wait: { callId, timed: true }`; a UI
answerer claims the foreground wait through the `@Remote` `attachWait`
stream before starting its own countdown. `answer(agent, callId,
answer)` (also `@Remote`) is the late-reply path for a `continued`
question — Web app surface, not something a plugin normally calls.

**Honesty note:** the experimental asynchronous question mode
(`dsh-v0.2.0-rc.2`) needs manual configuration to enable, and its config
key isn't named in `user-questions.md` — don't assume `askTimed` is what
the shipped `ask_user_question` tool uses by default. The
`UserQuestionProjectionView` Session projection (active/settled timed
questions) is Client read surface, not transcribed here beyond its name.
