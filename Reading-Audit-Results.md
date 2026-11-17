# Reading Audit Results

## Classification (per probe)

| Classification | Meaning |
|---|---|
| `enabled` | The key worked from a referrer-less, arbitrary-IP request, so it is **not** referrer/IP restricted |
| `restricted-referer` / `restricted-ip` | Rejected due to an HTTP-referrer or IP restriction (properly locked down) |
| `api-not-enabled` | The API or service is not activated for the key's project |
| `invalid-key` | Key string rejected as invalid or expired |
| `over-quota` | Valid but quota or billing exceeded |
| `denied` | Rejected for another reason |
| `inconclusive` | Could not be determined server-side |
| `error` | Network or transport error |

## Risk badge

| Badge | Trigger |
|---|---|
| **CRITICAL** | An unrestricted **billable** service is reachable |
| **UNRESTRICTED** | A service is reachable from anywhere (no referrer/IP lock) |
| **RESTRICTED** | All reachable probes were referrer/IP-locked |
| **UNKNOWN** | Not audited, or nothing reachable |

Bearer-token providers (OpenAI, Anthropic, OpenRouter, xAI) have no restriction mechanism, so any valid key is **critical**.

## Limitations

- The audit reproduces server-side requests. It cannot replay a real browser's runtime referrer check, so a referrer-locked key used only through the Maps JavaScript API may show as `inconclusive` rather than `restricted-referer`.
- Cost figures are indicative, not billing-accurate.
- Heuristic ("Unknown") findings are not validated. Treat them as leads to review manually.

## What to do with a live key

1. Rotate or revoke the key at the provider.
2. For Google keys, restrict the replacement by HTTP referrer or IP and limit it to the APIs it needs.
3. Move secrets that must stay private to a server-side component. Anything shipped to the browser should be assumed public.
4. Check the provider's usage and billing for unexpected activity.
