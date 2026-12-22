## Shape 19: Web search/fetch provider plugin (`ctx.web`)

Pinned DSH tag, the three plugin structural forms, and the shapes this skill does not cover: `../SKILL.md`. "Shape N" and "Agent-passing" references in this file resolve to the other files in this directory (`shape-NN-<name>.md`, `agent-passing.md`).


A plugin that adds a search or fetch backend behind the model-facing
`web_search`/`web_fetch` tools, or calls the web seam directly. Confirmed
against `docs/subsystems/web.md` (`WebRuntime`, package
`@deepseek-ai/dsh-web`) and the provider interfaces in
`packages/web/web/src/types.ts`. Providers register capabilities, not
tools: the tool names, schemas, and presentation stay in `dsh-tool-web`.

```ts
export const inject = ['web']
export function apply(ctx: Context) {
  ctx.web.registerSearchProvider({
    id: 'my-search',
    title: 'My Search',
    available: () => Boolean(process.env.MY_SEARCH_KEY),
    async search(request, signal) {
      // request: { query, maxResults?, llmProvider? }
      const sources = await querySearchBackend(request.query, request.maxResults, signal)
      return { sources, truncated: false }
    },
  })
}
```

`registerSearchProvider(provider)` and `registerFetchProvider(provider)`
return a synchronous `() => void` disposer; registration also ends with
the calling fiber, and each registration or disposal emits the
payload-free `web/providers-changed` event. A duplicate `id` throws
`WebError` `WEB_DUPLICATE_PROVIDER`. A provider has `id`, optional
`title` and localized `description`, `available(): boolean` (a local
check that makes no network calls), an optional
`ready(llmProvider): Promise<boolean>` (configuration-only: whether that
chat route has a credential to send; omitted counts as ready), and
`search(request, signal?)` or `fetch(request, signal?)`.

A search returns `WebSearchResult` — `{ content?, sources, truncated }`,
each source `{ url, title?, snippet?, summary?, publishedAt? }`; the seam
truncates `sources` to `maxResults` and sets `truncated` itself. A fetch
takes `{ url }` and returns `{ url, statusCode, body, truncated }`, where
`body` is `{ kind: 'html' | 'text', content }` and `url` is the final URL
after redirects; a non-2xx response is a result, not a throw. Raise a
failure as a `WebError` with an open-string `code`; consumers tolerate
codes they don't know.

Selection happens at call time: a configured `searchProvider`/
`fetchProvider` id wins. With no search id configured, a search for a
model request on the `deepseek-official` or `deepseek-account` route runs
`deepseek-official`, and on any other route or outside a model request
runs `deepseek-search-api`, when that provider is registered and usable.
Otherwise exactly one usable provider auto-selects, and two or more are
`WEB_PROVIDER_AMBIGUOUS`. A new search provider therefore needs its id
set in `searchProvider` before it runs in place of a usable DeepSeek
provider.

A plugin calling the seam directly uses `ctx.web.search(request,
signal?)`, `ctx.web.fetch(request, signal?)`, `searchReady(llmProvider?)`
and `fetchReady(llmProvider?)`, and the `@Remote` `listProviders()`. Set
`llmProvider` on a search that serves a model request so selection
follows that request's route.

**Honesty note:** the example's `querySearchBackend` is a placeholder for
the plugin's own backend call. `LocalizedText` (the `description` type)
and the `WebError` constructor signature are owned by packages this skill
did not read; confirm them before constructing either.
