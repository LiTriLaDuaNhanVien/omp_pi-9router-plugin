# Pi extension: startup and model cache

## Problem

Pi loads extensions one after the other and waits for each factory. The
factory in `pi/index.ts` waited for `GET /v1/models` (2.6–4 s for 875 models,
8 s timeout). Every Pi start was 5–11 s slower.

`refreshModels` also ignored `context.allowNetwork`. Pi calls `refreshModels`
with `allowNetwork: false` after each `registerProvider` and before each
network refresh. Each of these calls sent a request. One `pi --help` sent
8 requests to 9Router, also with `--offline`.

## Behavior

1. The factory registers each profile with the cached models and returns
   at once. It does no network request.
2. `refreshModels` returns the in-memory list (`known`) when
   `context.allowNetwork` is false or Pi is offline. It must not return an
   empty list in this phase: Pi applies the result, and an empty list deletes
   the catalog.
3. Offline detection: `PI_OFFLINE` is `1`, `true` or `yes`, as in Pi core.
   Pi sets `PI_OFFLINE=1` for `--offline` before it loads extensions.
4. When the network is allowed, `refreshModels` fetches `/v1/models` with the
   credential that Pi gives in `context.credential` (else the stored or
   environment key). It writes the result to the cache only when the list
   changed. Pi applies the returned list to the live session.
5. Pi starts the network refresh in the background in interactive mode
   (after the TUI starts) and in RPC mode. Print mode, `--list-models` and
   `pi update models` do not refresh extension providers, so they show the
   cache only.
6. If only `NINEROUTER_API_KEY` is set (no `/login`), the default profile
   registers `apiKey: "$NINEROUTER_API_KEY"`. Without it Pi finds no
   credential and skips the network refresh.

## Cache

The cache is the `modelCache` key in `<agentDir>/9router.json`, the file that
already stores the endpoints:

```json
{ "modelCache": { "<alias>": { "baseUrl": "<endpoint>", "models": [] } } }
```

The extension uses an entry only when `baseUrl` is the current endpoint of
the profile. Removing a profile removes its entry. Pi's own
`models-store.json` is not used: Pi persists only what a provider sends in
`context.publish({ persist })`, and it expects full `Model` objects there,
not `ProviderModelConfig`.

## Measured (pi 1.7.0, all user packages loaded)

| Command | Before | After |
| --- | --- | --- |
| `pi --help --offline` | 6.6–13.3 s | 1.8–2.4 s |
| `pi --help` | 6.5–7.6 s | 1.8–2.0 s |
| Interactive start (`PI_STARTUP_BENCHMARK=1`), wall | 6.7–10.5 s | 2.1–2.5 s |
| Interactive start (`PI_STARTUP_BENCHMARK=1`), Pi `TOTAL` | 3.3–5.2 s | 1.0–1.1 s |
| 9Router requests during `pi --help` | 8 | 0 |
