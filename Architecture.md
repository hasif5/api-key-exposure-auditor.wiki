# Architecture

A vanilla Manifest V3 extension with **no build step, no bundler and no runtime npm dependencies**.

```
content.js --GAKS_FINDINGS / GAKS_SCRIPTS--> background.js (service worker)
   |                                          |- webRequest sniffing (key= params, X-Goog-Api-Key, Authorization, x-api-key)
   |                                          |- fetch and scan linked assets, source maps,
   |                                          |  same-origin asset graph, common config paths
   v                                          v
                lib/store.js (chrome.storage.local)
                          ^
   popup/ (current tab) | dashboard/ (all keys, audit, export) | collection/ (saved keys)
```

## Two JavaScript worlds

Content scripts cannot use ES modules, so detection logic is deliberately duplicated and must be kept in sync.

- **Content world**: `content/patterns.js` (exposes `GAKS`) and `content/content.js` scan the rendered page.
- **MAIN world**: `content/intercept.js` patches `fetch` / XHR / WebSocket / EventSource / `sendBeacon`. Its findings travel through `content/bridge.js` over a private CustomEvent channel (random name, set before page scripts run), not `window.postMessage`, so page scripts cannot read or forge them.
- **Module world**: `background.js` and `lib/*.js`, plus popup, dashboard and collection.

## Key modules

| File | Role |
|---|---|
| `background.js` | Orchestrator: webRequest sniffing, bounded recursive asset crawl, soft-404 guard, source-map following, config-path probing, per-tab badge, message router |
| `lib/providers.js` | Provider registry: detection regex, audit method, risk assessment |
| `lib/audit.js` | Google probes (Maps, Places, Cloud, AI) and shared fetch helpers (retry, backoff, pooling) |
| `lib/store.js` | Normalized, deduplicated findings DB. Identity is the key string; one storage record per finding |
| `lib/ignore.js` | Domain ignore-list |
| `lib/keys.js` | Shared detection helpers for the module world |

## Crawl limits

Recursion depth 3, 4 concurrent script fetches, files up to 16 MB scanned in 1 MB windows.

## Storage model

One record per finding under `gaks_f:<key>`, so a sighting costs one small read and write instead of rewriting a whole database. Writes are serialized through a promise chain so concurrent webRequest and content-script updates do not clobber each other. An unchanged re-sighting skips the write.

## Network behaviour

The extension contacts the network only to fetch a page's own linked assets for scanning, and to reach provider endpoints during an audit you trigger. There is no telemetry and no backend.

For the authoritative description and conventions, read [CLAUDE.md](https://github.com/hasif5/api-key-exposure-auditor/blob/main/CLAUDE.md) and the source.
