# Where It Looks

Detection runs across every surface a key can hide in.

| Surface | How |
|---|---|
| DOM and inline scripts | Full page HTML plus open and closed shadow-DOM markup |
| JavaScript bundles | All `<script src>`, preloads and modulepreloads are fetched and scanned |
| Source maps | `sourceMappingURL` comments (JS and CSS), the `SourceMap` response header, inline `data:` maps, and a `<file>.map` guess when the reference was stripped. Original un-minified source is scanned |
| Recursive asset graph | Referenced chunks, JSON and CSS followed up to 3 levels deep (same-origin), plus assets the page actually loaded, paths named in inline scripts, and build manifests (`asset-manifest.json`, Next `_buildManifest.js`, Vite manifest). Files up to 16 MB are scanned in full |
| Common config paths | `/.env`, `/config.json`, `/firebase-config.json`, runtime env files, and exposed dumps (`/.git/config`, `/wp-config.php.bak`, `/actuator/env`, `/phpinfo.php`), probed once per origin. A single-page-app fallback served for a missing path is recognised and ignored |
| Web storage | `localStorage` and `sessionStorage` |
| IndexedDB and Cache Storage | The origin's IndexedDB object stores and Service Worker `caches` entries (bounded) |
| Runtime globals | The page's own `window.*` properties, `window.name` and `history.state`, scanned in the MAIN world |
| `<template>` contents | Inert fragments that never appear in the serialized DOM |
| Page URL | Query string and `#fragment` (catches OAuth-style tokens) |
| Decode-and-rescan | Base64 / base64url blobs, percent-encoding, JS string escapes and HTML entities are decoded and re-scanned |
| Network traffic | Live interception of `fetch()`, `XMLHttpRequest`, `WebSocket`, `EventSource` and `sendBeacon` bodies, headers and URLs |
| webRequest | Request URLs and headers on every host for the validated providers. Covers Web/Service Worker requests and `<img>` / `<script>` tags |
| Response headers and cookies | Top-level response header values and the origin's cookies |
| Resource timing | URLs from `performance.getEntriesByType('resource')` |

A key is logged **once** and enriched with every origin, page and source it is seen on.

## Domains that are skipped

A built-in ignore list (Google, YouTube, Facebook and similar) avoids scanning large third-party sites. You can extend it in the extension.
