## Shape 4: Protocol-driver / class-form (service) plugin

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that provides a capability *to other plugins*, not to the model
or the user directly — the class form referenced in the three structural
forms above. Extends Cordis's `Service` base class and calls `super(ctx,
serviceName)`:

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    metrics: MetricsService
  }
}

export default class MetricsService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'metrics')
  }

  record(event: string, value: number) { /* ... */ }
}
```

The declaration-merge block on `Context` is what makes `ctx.metrics`
resolve with the right type elsewhere in the workspace — without it,
consumers only get an untyped lookup.

A consuming plugin declares the service as a dependency and then reaches
it directly on `ctx`:
```ts
export const inject = ['tools']
export function apply(ctx: Context) {
  ctx.tools.register(/* ... */)
}
```

Three built-in services ship with the framework and are available to
`inject` without a plugin of your own providing them: `tools`, `llm`,
`agents`.

Dependency handling:
- **Required** — listed in `inject` (or `static inject` in class form);
  the plugin doesn't load until every declared service is ready, and
  disposes automatically if a required service later disappears.
- **Optional** — use `ctx.get('service')` for conditional access instead
  of `inject`, when the plugin should still load without it.
- **Isolation** — the workspace's config file can isolate services per
  plugin group, so two groups can each get their own instance of the
  same service under different configuration.

**Honesty note (correcting an assumption, not the docs):** this shape is
sometimes described as going through a `ctx.provide()` call. That call
does not appear anywhere in DSH's `docs/user/develop/framework/service.md`
at the tag pinned above — the only provisioning mechanism documented
there is extending `Service` and calling `super(ctx, name)`, as shown
above. Don't write `ctx.provide(...)` into a plugin on the assumption
it's the real API; use the `Service` subclass form, and if a future task
genuinely needs a lower-level provisioning call the docs don't cover, log
friction via `hedgehog friction add` rather than guessing at its shape.
