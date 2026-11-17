# Usage

## Workflow

1. **Browse.** Detection runs automatically on every page. The badge counts distinct keys per tab.
2. **Popup.** Click the toolbar icon to see keys found on the current page, their sources and provider.
3. **Audit.** Tick the authorization acknowledgment, then click **Audit key**.
4. **Dashboard.** The full findings view across all origins.
5. **Collection.** Save any key to revisit later.

## Billable probes

The "include billable generation probes" option is **on by default** in the popup, dashboard and collection page. A default audit therefore also runs token-billing inference calls for providers that have them (OpenAI, Anthropic, xAI, Gemini, Vertex). Untick it before auditing to restrict the run to free access checks.

## Dashboard features

- Grouping by domain
- Pagination (25 / 50 / 100 / All)
- Filter by provider, risk and audit status
- Sort by first-seen, last-seen or risk
- Search across key, origin, source and snippet
- Batch audit with a cancel button
- JSON and CSV export, and JSON import

## Collection page

A dedicated persistent page where you can revisit saved keys, annotate them, re-audit and export.

## Good practice

- Only audit keys that belong to you or your organization.
- After confirming a key is live, rotate it at the provider, then add restrictions (HTTP referrer or IP for Google keys) to the replacement. See [Reading Audit Results](Reading-Audit-Results).
- Never post a real key in Issues or Discussions. Redact it (for example `AIza...XXXX`).
- Found a leaked key on a site you do not own? Follow [SECURITY.md](https://github.com/hasif5/api-key-exposure-auditor/blob/main/SECURITY.md) for responsible disclosure.
