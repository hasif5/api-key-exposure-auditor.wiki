# Permissions and Privacy

## Permissions

Declared in `manifest.json`:

| Permission | Why |
|---|---|
| `<all_urls>` host access | Read page DOM and network on any site and fetch its scripts for scanning |
| `webRequest` | Observe `key=` params and API-key headers on requests |
| `cookies` | Read the current origin's cookies to scan their values for keys |
| `storage` | Persist findings locally |
| `unlimitedStorage` | Lift the default storage quota so the local findings database can grow |
| `scripting`, `tabs` | Per-tab badge and content coordination |
| `downloads` | Export findings as JSON or CSV |

## Privacy

- Everything runs on your device. No backend, no analytics, no telemetry.
- Findings are stored in `chrome.storage.local`. Use the dashboard's **Clear all** to wipe them.
- The only network activity is (a) fetching a page's own linked scripts for scanning and (b) provider requests during an audit you trigger.
- Exported JSON/CSV files contain the discovered keys. Store and share them accordingly.

Full policy: [PRIVACY.md](https://github.com/hasif5/api-key-exposure-auditor/blob/main/PRIVACY.md).

## Responsible use

The audit uses discovered keys against live provider APIs and may incur cost. Audit only keys you own. See [SECURITY.md](https://github.com/hasif5/api-key-exposure-auditor/blob/main/SECURITY.md) for how to handle a key you discover.
