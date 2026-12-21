# Host compatibility: DSH 0.2.2-rc.1 → 0.3.0-rc.4 (2026-12-18 fork)

Fork 2.1.0 extends the upstream compatibility declaration from
`>=0.1.7-rc.2 <0.3.0-0` to `>=0.1.7-rc.2 <0.4.0-0` so the plugin loads on
DeepSeek Harness 0.3.

## Verified on this machine

- Host: `@deepseek-ai/dsh` **0.3.0-rc.4**, Linux x64, Node 24.22.3 (desktop
  runtime package `dsh-desktop-linux 0.3.0rc4-1`).
- Profile composition with the fork linked as `dsh-plugin-rea`: no
  compatibility refusal; the composed tree contains `mcp-rea` and `rea-guide`.
- Booted the 0.3.0-rc.4 web profile: `GET /dsh-plugin-rea/guide-state` answered
  `200` with `pluginVersion: "2.1.0"`, `installedRea: "6.8.0"`, `state: "ok"`.
- The MCP row launched `<DSH_HOME>/plugins/rea-bundle/bin/rea-shim.mjs mcp`
  and the shim started the vendored REA CLI; no MCP startup error appeared in
  the host log.
- `node scripts/setup.mjs --reuse --offline` reused the existing bundle
  (Node, JDK 25, Ghidra 12.2 via the existing gate override, apktool, jadx,
  REA 6.8.0), rewrote `bundle.json` and `mirror.json` to the fork root, and
  completed the probe/smoke/shim steps.

## Surface check

The DSH upgrade guides from `v0.2.3-alpha.4` through `v0.3.0-rc.2` do not
rename or remove the surfaces this plugin depends on:

- Loader patch dialect (`insert`, `id`, `!!js` expressions) — unchanged.
- MCP row schema (`serverName`, `transport`, `command`, `args`, `env`,
  `failOnStartupError`) — unchanged in `@deepseek-ai/dsh-mcp-client`.
- Host plugin API (`export const name`, `apply(ctx)`, `ctx.inject`,
  `ctx.effect`, `webServer.register({kind:'exact', path, handler})`) — unchanged.
- Client bundle contract (`window.__ModuleLoader__.load({id, factory})`,
  `inject = ['slots']`, `ctx.slots.inject('shell.overlay', ...)`,
  `ctx.slots.register({name, id, order}, component)`) — unchanged; the
  `shell.overlay` slot is present in 0.3.0.
- `engines.dsh` matching — verified by the 0.3.0 host accepting the widened
  range and composing the bundle.

`@deepseek-ai/dsh-client-runtime` is still absent from the 0.3.0 installation;
as before, the client module loader ignores a missing `dsh.client.inject`
target, so the stale entry is harmless.
