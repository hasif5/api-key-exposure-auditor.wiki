# Contributing

See [CONTRIBUTING.md](https://github.com/hasif5/api-key-exposure-auditor/blob/main/CONTRIBUTING.md) for the authoritative guide. Summary:

## Scope

The project helps developers find and fix keys exposed in **their own** projects. Proposals outside that scope will be declined.

## Run it

Load the repo folder unpacked at `chrome://extensions` (Developer mode, **Load unpacked**). Reload from that page to pick up changes.

## Checks before a PR

```bash
# Syntax checks (mirror the CI release workflow)
node --check content/patterns.js content/content.js
node --input-type=module --check < lib/audit.js
```

- Load the extension and manually verify your change.
- If you touch `manifest.json`, keep `description` at 132 characters or fewer.
- Fill out the PR checklist.

## Detection changes: keep three copies in sync

If you touch a detection regex, heuristic filter, decode layer or the provider list, change it in all of:

1. `content/patterns.js`
2. `content/intercept.js`
3. `lib/providers.js`

Patterns use lookbehind and lookahead boundary guards so a key must be a complete token. Order matters: Anthropic (`sk-ant-`) is tested before OpenAI's generic `sk-`. Add regression cases, including false-positive guards, when loosening a pattern.

## Conventions

- Vanilla JS only. No frameworks, bundlers or runtime npm dependencies.
- Everything stays on-device: no telemetry, and no network calls beyond the page's own assets and the user-triggered audit.
- Match the surrounding style.

## Where to talk

- Not sure an idea fits? Start a thread in [Discussions](https://github.com/hasif5/api-key-exposure-auditor/discussions).
- Looking for a first task? See issues labelled [good first issue](https://github.com/hasif5/api-key-exposure-auditor/labels/good%20first%20issue) or [help wanted](https://github.com/hasif5/api-key-exposure-auditor/labels/help%20wanted).
- Security issues: [SECURITY.md](https://github.com/hasif5/api-key-exposure-auditor/blob/main/SECURITY.md).
