# Visibility step

Open this file when a plugin's `smoke` task is `complete`.

## Visibility step (advisory, after `smoke` passes)

`smoke`'s automated verify proves the plugin works — it does not show
anyone the plugin working. Once a plugin's `smoke` task is `complete`,
**offer the developer `pnpm dsh web --patch plugins/<plugin-name>/cordis.yml`**
so they can open `127.0.0.1:3080` and see the plugin loaded live in the
browser, actually callable, not just green on a typecheck. This is
manual, human-visible, and purely advisory: it never blocks `bundle` or
any later layer if the developer skips it, and `hedgehog verify` does
not check whether it ran. Offer it every time `smoke` completes, even if
declined before — it's cheap to offer and it's the only point in the
loop where the plugin is actually seen working rather than proven
working by a command's exit code.
