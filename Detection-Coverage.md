# Detection Coverage

## Live-validated providers

| Provider | Key format | Audit |
|---|---|---|
| **Google** | `AIza...` (legacy) / `AQ....` (newer) | Maps, Places, Routes, Gemini, Vertex AI, Cloud AI/ML, Firebase, YouTube |
| **OpenAI** | `sk-...` / `sk-proj-...` / `sk-svcacct-...` | Models list + optional chat completion |
| **Anthropic** | `sk-ant-...` | Models list + optional messages |
| **OpenRouter** | `sk-or-...` | Key info + optional chat completion |
| **xAI** | `xai-...` | Models list + optional chat completion |
| **Twilio** | `AC...` SID + 32-hex Auth Token | Account validation via Basic Auth |
| **AWS** | `AKIA...` / `ASIA...` Access Key ID + 40-char Secret Access Key | Pair validated via SigV4 `sts:GetCallerIdentity` (free, read-only) |
| **GitHub** | `ghp_` / `gho_` / `ghu_` / `ghs_` / `ghr_` and `github_pat_...` | Free `GET /user` |
| **GitLab** | `glpat-...` | Free `GET /api/v4/user` |
| **Slack** | `xoxb-` / `xoxp-` / `xoxa-` / `xoxr-` / `xoxs-...` | Free `auth.test` |
| **Stripe** | `sk_live_` / `sk_test_` / `rk_live_` / `rk_test_...` | `GET /v1/account` (live keys flagged distinctly) |

Bearer-token providers (OpenAI, Anthropic, OpenRouter, xAI) have no IP or referrer restriction mechanism, so any valid key is unconditionally **critical**. Twilio needs an `AC...` SID with a nearby 32-hex Auth Token to count as a pair.

## Heuristic ("Unknown") findings

Flagged for manual review, not auto-validated. Each records which pattern matched and which surface it came from.

- Other vendor token shapes (SendGrid, npm, Shopify, Mailgun, HuggingFace, Replicate, Groq, DigitalOcean, Notion, Linear, Telegram, Discord, Mailchimp, Slack webhooks, JWT, and more)
- Connection strings with embedded credentials (`postgres://`, `mongodb+srv://`, `redis://`, ...)
- Full private-key blocks, including GCP service-account keys
- Hard-coded `Bearer` / `Basic` authorization values
- High-entropy assignments to names containing `secret`, `token`, `apiKey` or `password`, including prefixed names such as `REACT_APP_API_KEY` and unquoted `.env` lines

## Deliberately not reported

- Format-valid placeholders (`sk-xxxx...`, anything containing `EXAMPLE`)
- References and identifiers assigned to a key name (`process.env.X`, reverse-DNS IDs)
- Expired JWTs
- Supabase `anon` JWTs and Sentry DSNs (public by design)
- AWS IAM entity IDs (`AIDA...`, `AROA...`), which are not credentials

A Supabase `service_role` JWT is reported and labelled as such.

## Known misses

The research case study documents shapes the extension misses by design: keys split across fragments, character-code assembly, and keys that exist only inside a Web Worker. See the [case study](https://github.com/hasif5/api-key-exposure-auditor/blob/main/research/001-credential-exposure.md) for measured results and limitations. Its corpus is small and synthetic, so the figures are not real-world rates.

## Requesting a new provider

Open an idea in [Discussions](https://github.com/hasif5/api-key-exposure-auditor/discussions). Provider detection lives in `lib/providers.js` and must be mirrored in `content/patterns.js` and `content/intercept.js`; see [Contributing](Contributing).
