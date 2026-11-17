# FAQ and Troubleshooting

## Is it safe to run?

Passive detection is read-only. The active audit makes live requests to provider APIs with the key and may incur cost, especially when billable generation probes are enabled (the default). See [Usage](Usage).

## The badge shows nothing on my page

- The domain may be on the built-in ignore list (Google, YouTube, Facebook and similar).
- Reload the page after installing or reloading the extension so content scripts are injected.
- Keys assembled at runtime from fragments, built from character codes, or held only inside a Web Worker are documented misses. See [Detection Coverage](Detection-Coverage).

## A finding is a false positive

Placeholders and examples are filtered, but the case study measured a real false-positive surface (lookalikes such as docs examples and app identifiers). Open a discussion under Q&A with a redacted sample, or an issue if it is reproducible.

## My Google key shows `inconclusive`

The audit replays server-side requests and cannot reproduce a browser's runtime referrer check. A referrer-locked key used only through the Maps JavaScript API can appear as `inconclusive`. See [Reading Audit Results](Reading-Audit-Results).

## I changed the code and nothing happened

Reload the extension from `chrome://extensions`. Content scripts only pick up changes on pages loaded after the reload.

## How do I reset stored findings?

Use **Clear all** in the dashboard.

## Which browsers work?

Chrome and Edge (Manifest V3).

## Where do I ask questions or report problems?

| Topic | Place |
|---|---|
| Usage questions, ideas, show and tell | [Discussions](https://github.com/hasif5/api-key-exposure-auditor/discussions) |
| Reproducible bugs | [Issues](https://github.com/hasif5/api-key-exposure-auditor/issues) |
| Vulnerabilities | [Private advisory](https://github.com/hasif5/api-key-exposure-auditor/security/advisories/new) |

Never paste a real key in a public place.
