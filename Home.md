# API Key Exposure Auditor

A Manifest V3 Chrome/Edge extension that helps you find API keys accidentally exposed in **your own** web projects, then audit each key's access, billing and restriction posture on demand.

No build step, no backend, no telemetry. All data stays in `chrome.storage.local`.

> **Use on your own projects only.** Passive detection is read-only. The active audit makes live requests to provider APIs using the discovered key and may incur cost. Only audit keys that belong to you or your organization.

## Start here

| I want to... | Go to |
|---|---|
| Install the extension | [Installation](Installation) |
| Learn the popup, dashboard and collection | [Usage](Usage) |
| See which providers and token shapes are detected | [Detection Coverage](Detection-Coverage) |
| See every surface that gets scanned | [Where It Looks](Where-It-Looks) |
| Understand audit classifications and risk badges | [Reading Audit Results](Reading-Audit-Results) |
| Understand the internals | [Architecture](Architecture) |
| Know what each permission is for | [Permissions and Privacy](Permissions-and-Privacy) |
| Fix a problem or answer a common question | [FAQ and Troubleshooting](FAQ-and-Troubleshooting) |
| Contribute | [Contributing](Contributing) |

## Project links

- [Repository](https://github.com/hasif5/api-key-exposure-auditor)
- [Latest release](https://github.com/hasif5/api-key-exposure-auditor/releases/latest)
- [Discussions](https://github.com/hasif5/api-key-exposure-auditor/discussions) for questions and ideas
- [Issues](https://github.com/hasif5/api-key-exposure-auditor/issues) for reproducible bugs
- [SECURITY.md](https://github.com/hasif5/api-key-exposure-auditor/blob/main/SECURITY.md) to report vulnerabilities privately
- [Case study 001: credential exposure across client-side surfaces](https://github.com/hasif5/api-key-exposure-auditor/blob/main/research/001-credential-exposure.md)

The repository README and source are the canonical reference. If this wiki disagrees with the code, the code is right; please open an issue or discussion.
