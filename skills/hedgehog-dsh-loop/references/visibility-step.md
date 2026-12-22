# Visibility step

Open this file when a plugin's `smoke` task is `complete`.

## Visibility step (advisory, after `smoke` passes)

`smoke`'s automated verify proves the plugin works; it shows no one the
plugin working. Once a plugin's `smoke` task is `complete`, offer the
developer `pnpm dsh web --patch plugins/<plugin-name>/cordis.yml` to open
`127.0.0.1:3080` and call the plugin live. It is manual and advisory,
never blocks `bundle` or any later layer, and `hedgehog verify` does not
check it. Offer it every time `smoke` completes, including after an
earlier decline.
