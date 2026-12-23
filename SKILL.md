---
name: impulsemail
description: Operate, integrate, test, and troubleshoot ImpulseMail (SMTP relay + 73-endpoint HTTP REST Email API at https://api.impulsemail.io). Covers sending, batching, Domain Shield (DMARC, Hosted MTA-STS, TLS-RPT), AI Deliverability Advisor (Google Postmaster v2 & Microsoft SNDS), pre-send email validation & hybrid content/seed placement testing, Master Layouts, MJML/Visual compiler, @impulsemail/cli, Preference Center topics, Hosted BIMI, webhooks & replay, reports, credentials, inbound routes, team RBAC, custom tracking domains, @sink.test CI simulation, and all 55 API error codes.
---

# ImpulseMail Agent Skill

> **Official MCP Server, Template CLI & Terraform Provider are live!** Connect AI editors with `npx -y @impulsemail/mcp` (`v1.3.0`, 55 tools, Official MCP Registry `io.github.ImpulseHosting/impulsemail-mcp`), push HTML/MJML/React Email templates & CI placement gates with `npx -y @impulsemail/cli` (`v1.0.1`), or manage resources as code with `ImpulseHosting/impulsemail` (`v1.1.0`, 5 resources on HashiCorp Terraform Registry).
> You can also load `https://api.impulsemail.io/SKILL.md`, `https://api.impulsemail.io/openapi.json`, and `https://api.impulsemail.io/troubleshooting.md` directly into any AI agent.

Operator: **Practical Objects, LLC dba Impulse Hosting**

## 1. Service Endpoints & Machine-Readable Specs

| Resource | URL / Value |
|---|---|
| HTTP REST API Base URL | `https://api.impulsemail.io` (TLS 1.2+, UTF-8 JSON, max body `10 MB`) |
| API Discovery Manifest | `https://api.impulsemail.io/` (JSON; send `Accept: text/markdown` for Markdown) |
| OpenAPI 3.1.0 Spec | `https://api.impulsemail.io/openapi.json` (73 HTTP endpoints across data & control plane) |
| Troubleshooting Runbook | `https://api.impulsemail.io/troubleshooting.md` |
| Agent Skill (this file) | `https://api.impulsemail.io/SKILL.md` |
| Full Docs Corpus (LLMs) | `https://api.impulsemail.io/llms-full.txt` |
| Docs Portal (Humans) | `https://docs.impulsemail.io/` |
| Customer Console | `https://app.impulsemail.io/` (manage domains, API keys, webhooks, billing) |
| ImpulseID Authentication | `https://auth.impulse.host/` (first-party OIDC SSO, social sign-in & passkeys) |
| SMTP Relay Host | `smtp.impulsemail.io` (Dual-stack IPv4 + IPv6 · STARTTLS: `587`, `2525`, `8025`, `8465` · Implicit TLS: `465`) |

## 2. Authentication & Environment Conventions

Never hardcode API keys or webhook secrets in source code, git commits, or terminal logs. Read from environment variables:

```bash
export IMPULSEMAIL_API_KEY="imk_..."               # Created in app.impulsemail.io -> Sending -> SMTP & API Keys
export IMPULSEMAIL_BASE_URL="https://api.impulsemail.io"
export IMPULSEMAIL_WEBHOOK_SECRET="whs_..."        # Optional: for verifying inbound/delivery webhooks
```

- Header format: `Authorization: Bearer $IMPULSEMAIL_API_KEY` (or `X-API-Key: $IMPULSEMAIL_API_KEY`)
- **Scopes:**
  - `send`: permitted ONLY on `POST /v1/send` and `POST /v1/send/batch`.
  - `full`: permitted on ALL 72 authenticated `/v1/*` endpoints (sending, Domain Shield/MTA-STS/TLS-RPT, AI Deliverability Advisor & Postmaster/SNDS, pre-send email validation & placement testing, Master Layouts/compiler/Preference Center, domains, BIMI, webhooks & replay, tracking settings, reports, credentials, inbound routes, team RBAC, messages, resend, scheduled, events, suppressions, templates, DMARC — 73 total including public `GET /healthz`).
- **Tenant resolution:** Derived strictly from the API key. Never send a custom `X-Impulse-Tenant` header.

## 3. Golden Rules for AI Agents (Follow Strictly)

1. **Always smoke-test with `@sink.test` first** before emailing real humans. Addresses `delivered@sink.test`, `bounced@sink.test`, `complained@sink.test`, and `suppressed@sink.test` (plus `+label` subaddressing like `delivered+ci-42@sink.test`) work even in **Sandbox mode**, consume **zero monthly quota** (subject to per-workspace anti-abuse sink rate limits), never touch external MX servers, return HTTP `200` with `"simulated": true` and a `sink_outcomes` recipient map, and emit **real HMAC-signed webhooks**.
2. **Always attach `Idempotency-Key` on retries** (up to 255 chars, deduplicated for 24 hours). Never blindly retry a `503`/`500`/network timeout without the same `Idempotency-Key`.
3. **Choose the right `stream` and `list_unsubscribe` for deliverability:**
   - Auth/security/receipts (password resets, magic links, OTPs, invoices): set `"stream": "transactional"` and `"list_unsubscribe": false`. Never inject bulk unsubscribe headers on critical login emails.
   - Newsletters/announcements: set `"stream": "broadcast"` (enables RFC 8058 one-click unsubscribe).
4. **Always include both `html` and `text`** (or a Template Studio `template_slug`) and a real `reply_to` address for optimal inbox placement across iCloud, Gmail, and Microsoft 365.
5. **Respect suppressions:** Never automatically call `DELETE /v1/suppressions/{email}` on a `complained` or `unsubscribed` address without explicit human confirmation that the recipient re-opted in.
6. **Verify webhooks against the RAW HTTP body bytes** before JSON parsing using `HMAC-SHA256(secret, "<X-Impulse-Timestamp>." + rawBody)` compared in constant time to `X-Impulse-Signature` (`sha256=<hex>`). Reject timestamps older than 300 seconds and deduplicate on `X-Impulse-Delivery`.
7. **Respect rate-limit headers:** On HTTP `429`, wait for `Retry-After` seconds (or until Unix epoch `RateLimit-Reset`) before retrying. Do not retry non-retryable `400`/`401`/`403`/`404`/`413`/`422` responses without fixing the root cause.

## 4. Complete API Action Map (73 Endpoints)

| Task | Method & Path | Scope | Notes |
|---|---|---|---|
| Gateway liveness check | `GET /healthz` | Public | Returns `200 OK` JSON |
| Send single / scheduled email | `POST /v1/send` | `send` / `full` | Returns `202` (`message_uid`) or `200` (`@sink.test`). Optional `Idempotency-Key` header |
| Send batch (1–50 messages) | `POST /v1/send/batch` | `send` / `full` | Independent payloads + optional batch `Idempotency-Key` header & per-item `idempotency_key` |
| Inspect message delivery timeline | `GET /v1/messages/{message_uid}` | `full` | Status, events, tags, optional retained body preview |
| Resend a retained email | `POST /v1/messages/{message_uid}/resend` | `full` | Requires active content retention (metadata-only on Starter; 7–30d encrypted on Growth+, toggleable in Settings -> Limits & Retention) |
| List pending scheduled emails | `GET /v1/scheduled` | `full` | Max 500 queued; `send_at` window `+60s` to `+72h` |
| Cancel scheduled email | `DELETE /v1/messages/{message_uid}/schedule` | `full` | Must cancel before scheduled dispatch time |
| Poll delivery events | `GET /v1/events?cursor=0&limit=50&type=...` | `full` | Cursor-paginated (`delivered`, `bounced`, `complained`, etc.) |
| List / search suppressions | `GET /v1/suppressions?search=...&cursor=0&limit=100` | `full` | Check if a recipient is suppressed and why |
| Add suppression | `POST /v1/suppressions` | `full` | Body: `{"email":"...","reason":"manual_unsubscribe"}` |
| Remove suppression | `DELETE /v1/suppressions/{email}` | `full` | URL-encode `@` as `%40` |
| List templates | `GET /v1/templates` | `full` | Template Studio `{{variable}}` templates |
| Get template by slug | `GET /v1/templates/{slug}` | `full` | Inspect template HTML/text/subject |
| Create or update template | `POST /v1/templates` | `full` | Body: `slug`, `name`, `subject`, `html`, `text` (max 256 KB) |
| Delete template | `DELETE /v1/templates/{slug}` | `full` | Permanently deletes template |
| Query DMARC reports | `GET /v1/dmarc/reports?domain=...&limit=30` | `full` | Parsed SPF/DKIM alignment telemetry |
| List sending domains | `GET /v1/domains` | `full` | Registered sending domains & verification states |
| Register sending domain | `POST /v1/domains` | `full` | Adds domain and returns required TXT/CNAME records |
| Get sending domain details | `GET /v1/domains/{domain}` | `full` | DNS records, DKIM selector, Return-Path & list-unsubscribe mode |
| Update domain settings | `PATCH /v1/domains/{domain}` | `full` | Update `list_unsub_mode` (`off`/`mailto`/`oneclick`) or `is_default` |
| Delete sending domain | `DELETE /v1/domains/{domain}` | `full` | Removes domain from workspace |
| Trigger authoritative DNS verify | `POST /v1/domains/{domain}/verify` | `full` | Queries authoritative nameservers for TXT, DKIM, Return-Path & DMARC (15 req/min) |
| Run live domain readiness audit | `GET /v1/domains/{domain}/audit` | `full` | Live SPF/DKIM/DMARC/BIMI/MTA-STS alignment score & diagnostics (15 req/min) |
| Inspect Hosted BIMI status | `GET /v1/domains/{domain}/bimi` | `full` | SVG Tiny PS URL, VMC/CMC state, and `default._bimi` TXT record |
| Remove Hosted BIMI | `DELETE /v1/domains/{domain}/bimi` | `full` | Removes Hosted BIMI assets & configuration for domain |
| List webhook endpoints | `GET /v1/webhooks` | `full` | Active endpoints, subscribed events & delivery stats |
| Create webhook endpoint | `POST /v1/webhooks` | `full` | Returns signing secret (`whs_...`) once on creation (2–25 endpoints by plan) |
| Get webhook endpoint | `GET /v1/webhooks/{id}` | `full` | Inspect URL, read-only `status`, subscribed events & dead-letter count |
| Update webhook endpoint | `PATCH /v1/webhooks/{id}` | `full` | Accepts `url` and/or `events` (`status` is read-only) |
| Delete webhook endpoint | `DELETE /v1/webhooks/{id}` | `full` | Permanently removes webhook endpoint |
| Send signed test webhook | `POST /v1/webhooks/{id}/test` | `full` | Fires a live signed test delivery (15 req/min) and reports HTTP status/latency |
| List webhook delivery logs | `GET /v1/webhooks/{id}/deliveries` | `full` | Recent attempts, HTTP codes, latencies & error snippets |
| Replay webhook delivery | `POST /v1/webhooks/deliveries/{delivery_id}/replay` | `full` | Re-delivers a failed or dead-lettered attempt with fresh HMAC signature (15 req/min) |
| Replay historical event | `POST /v1/webhooks/{id}/replay-event` | `full` | Body: `{"event_uid":"ev_..."}` — replays a specific event to webhook (15 req/min) |
| Read tracking settings | `GET /v1/settings/tracking` | `full` | Workspace open/click defaults & custom tracking domain TLS state |
| Update tracking settings | `PUT /v1/settings/tracking` (also `PATCH`) | `full` | Toggle open/click tracking & bind custom `tracking_domain` (Growth+) |
| Delivery KPI summary | `GET /v1/reports/summary` | `full` | Delivery/bounce/complaint rates, domain breakdown & quota pacing |
| Time-series report charts | `GET /v1/reports/charts` | `full` | Bucketed delivery/bounce/open/click series (filter by `days`, `domain`, `tag`) |
| Run live testing audit | `POST /v1/testing/audit` (also `GET`) | `full` | Authoritative deliverability & DNS readiness audit for a workspace domain (15 req/min) |
| List SMTP & API credentials | `GET /v1/credentials` | `full` | Credential metadata, scopes, domain limits & CIDR allowlists (no secrets) |
| Create SMTP or API credential | `POST /v1/credentials` | `full` | Mints scoped credential with optional `allowed_domains` / `allowed_ips` (secret shown once) |
| Revoke credential | `DELETE /v1/credentials/{id}` | `full` | Immediately revokes SMTP or HTTP API credential |
| List inbound MX routes | `GET /v1/inbound` | `full` | Configured inbound subdomains and target webhook URLs |
| Configure inbound MX route | `PUT /v1/inbound/{domain}` | `full` | Bind inbound subdomain to signed HTTPS webhook URL |
| Delete inbound MX route | `DELETE /v1/inbound/{domain}` | `full` | Remove inbound email parsing route |
| List team members | `GET /v1/team` | `full` | Workspace team roster & RBAC roles |
| Invite team member | `POST /v1/team` | `full` | Invite teammate with role (`admin`, `developer`, `billing`, `viewer`) |
| Update team member role | `PATCH /v1/team/{id}` | `full` | Change teammate RBAC role |
| Remove team member | `DELETE /v1/team/{id}` | `full` | Remove teammate from workspace |
| Domain Shield summary | `GET /v1/shield/summary` | `full` | Grouped DMARC sources, enforcement readiness, parked lockdown, TLS-RPT & anomalies |
| Get Hosted MTA-STS policy | `GET /v1/domains/{domain}/mtasts` | `full` | Current RFC 8461 policy + copyable MTA-STS / TLS-RPT DNS records |
| Publish Hosted MTA-STS policy | `PUT /v1/domains/{domain}/mtasts` | `full` | Set `mode` (`testing`/`enforce`), `mx_patterns`, `max_age`, rotate `policy_id` |
| Delete Hosted MTA-STS policy | `DELETE /v1/domains/{domain}/mtasts` | `full` | Remove Hosted MTA-STS config for domain |
| Query TLS-RPT reports | `GET /v1/tlsrpt/reports` | `full` | Parsed RFC 8460 TLS delivery success/failure diagnostics |
| AI Deliverability Advisor | `GET /v1/deliverability/advisor` | `full` | 0–100 Health Score, Grade `A+`–`F`, Postmaster/SNDS/DNSBL/DMARC diagnosis & fixes |
| Google Postmaster metrics | `GET /v1/reputation/postmaster` | `full` | Daily Gmail Postmaster Tools API v2 spam rate, auth & TLS ratios |
| Microsoft SNDS snapshots | `GET /v1/reputation/snds` | `full` | Daily Outlook/Hotmail IP filter status (`GREEN`/`YELLOW`/`RED`), traps & blocks |
| Validate single email | `POST /v1/validate` | `full` | RFC 5322 syntax, MX/Null MX, provider, typos, disposable/role, suppression match |
| Batch validate (<=100) | `POST /v1/validate/batch` | `full` | Deduplicated MX batch validation with summary counts |
| Run placement/spam test | `POST /v1/tests/placement` | `full` | 0–100 placement score, 0–10 spam risk, 102 KB Gmail clip check, optional live ISP seeds |
| List placement tests | `GET /v1/tests/placement` | `full` | Recent placement runs and seed pool availability |
| Get placement test detail | `GET /v1/tests/placement/{id}` | `full` | Full rule breakdown and live ISP Inbox vs. Spam verdicts |
| List Master Layouts | `GET /v1/layouts` | `full` | Saved `{{{@content}}}` shells + 3 starter layouts |
| Get Master Layout | `GET /v1/layouts/{slug}` | `full` | Fetch a single Master Layout by slug |
| Save Master Layout | `POST /v1/layouts` | `full` | Create/update Master Layout (requires `{{{@content}}}`) |
| Delete Master Layout | `DELETE /v1/layouts/{slug}` | `full` | Delete Master Layout |
| Compile Blocks / MJML | `POST /v1/templates/compile` | `full` | Compile Visual Blocks JSON or MJML + optional `layout_slug` to HTML + text |
| List preference topics | `GET /v1/topics` | `full` | Preference Center subscription topics + starter definitions |
| Save preference topic | `POST /v1/topics` | `full` | Create/update subscription topic |
| Delete preference topic | `DELETE /v1/topics/{slug}` | `full` | Delete subscription topic |
| Get recipient preferences | `GET /v1/preferences/{email}` | `full` | Per-topic status + signed 90-day HMAC `preference_token` |
| Update recipient preferences | `PUT /v1/preferences/{email}` (also `PATCH`) | `full` | Update per-topic opt-in/opt-out map |

## 5. Copy-Paste Recipes

### A. Safe Smoke Test (Zero Quota, Works in Sandbox)
```bash
curl -sS -X POST "$IMPULSEMAIL_BASE_URL/v1/send" \
  -H "Authorization: Bearer $IMPULSEMAIL_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: agent-smoke-$(date +%s)" \
  -d '{
    "from": "App <hello@yourdomain.com>",
    "to": ["delivered+agent-smoke@sink.test"],
    "subject": "ImpulseMail agent smoke test",
    "text": "Testing API authentication and domain authorization.",
    "stream": "transactional",
    "list_unsubscribe": false
  }'
```
Expect `HTTP 200` with `"simulated": true`, a `message_uid`, and `"sink_outcomes": {"delivered+agent-smoke@sink.test": "delivered"}`.

### B. Send Transactional Email with Attachment or Template
- **Inline HTML + Text:** pass `from`, `to`, `subject`, `html`, `text`, `reply_to`, `stream: "transactional"`, `list_unsubscribe: false`.
- **Template Studio:** pass `template_slug` and `template_vars: {"name":"Alex","url":"..."}` instead of `html`/`text`.
- **Attachments:** up to `10` files, `7 MiB` total decoded base64:
  `"attachments": [{"filename":"invoice.pdf","content_type":"application/pdf","disposition":"attachment","content":"<base64>"}]`
- **Schedule ahead:** pass `"send_at": "2026-12-10T15:00:00Z"` (`+60s` to `+72h`).

### C. Official Zero-Dependency SDKs & CLI (Full 73-Endpoint Parity)
- **Node.js / TypeScript (`v0.3.0`):** `npm install @impulsemail/sdk` (`mail.emails.*`, `mail.domains.*`, `mail.shield.*`, `mail.advisor.*`, `mail.testing.*`, `mail.templates.*`, `mail.webhooks.*`, `mail.reports.*`, `mail.credentials.*`, `mail.inbound.*`, `mail.team.*`, `verifyWebhook(...)`)
- **Template & CI CLI (`v1.0.1`):** `npx -y @impulsemail/cli` (`templates push/pull`, `layouts push/pull`, `validate`, `test placement --min-score 80 --max-spam 3.0`)
- **Python 3.9+:** `pip install impulsemail` (`ImpulseMail(api_key=...)`)
- **PHP 8.1+:** `composer require impulsemail/impulsemail-php` (`new ImpulseMail\Sdk\Client($apiKey)`)
- **Go 1.21+:** `go get github.com/impulsehosting/impulsemail-go@latest` (`impulsemail.NewClient(apiKey, "")`)
- All 4 default `baseUrl` to `https://api.impulsemail.io` automatically. Full SDK reference: `https://docs.impulsemail.io/developers/sdks`

### D. SMTP Relay Quick Config (WordPress, Laravel, Nodemailer, Rails, Postfix)
- **Host:** `smtp.impulsemail.io`
- **Ports:** `587` (STARTTLS, recommended), `465` (Implicit TLS), `2525` / `8025` / `8465` (cloud-firewall-friendly STARTTLS)
- **Username / Password:** Workspace SMTP credential (`im_smtp_...` / `imsp_...`) from `https://app.impulsemail.io` -> **Sending -> SMTP & API Keys**.

## 6. Autonomous Troubleshooting Workflow

When a user reports "email didn't arrive", "API returned an error", "went to spam", or "webhooks aren't firing", run this exact 6-step loop (full details in `https://api.impulsemail.io/troubleshooting.md`):

1. **Check gateway liveness:** `curl -sS https://api.impulsemail.io/healthz`
2. **Test auth & domain via sink:** Send to `delivered+diag@sink.test`. If that fails, look up the exact `error` code in `https://api.impulsemail.io/troubleshooting.md`.
3. **Inspect message timeline (if you have `message_uid`):** `GET /v1/messages/{message_uid}` (requires `full` scope).
4. **Check recent events & suppressions:** `GET /v1/events?limit=25` and `GET /v1/suppressions?search=<recipient>`.
5. **Check DNS & DMARC alignment (or run `GET /v1/domains/{domain}/audit`):**
   ```bash
   dig +short CNAME imbounces.yourdomain.com
   dig +short CNAME im._domainkey.yourdomain.com
   dig +short TXT _dmarc.yourdomain.com
   ```
   (SPF is aligned automatically on `imbounces.yourdomain.com` — root domain SPF does not need an ImpulseMail `include:`.) Pull parsed reports via `GET /v1/dmarc/reports?domain=yourdomain.com`.
6. **Check what remains Console-only (`app.impulsemail.io`):** Domain CRUD/verify/audit/BIMI status, Domain Shield/MTA-STS/TLS-RPT, AI Deliverability Advisor & Postmaster/SNDS, pre-send email validation & placement testing, Master Layouts/compiler/Preference Center, webhook CRUD/test/deliveries/replay, reports & charts, credentials create/list/revoke, inbound routes, team RBAC, templates, suppressions, and tracking settings all work via REST API, SDKs v0.3.0, CLI v1.0.1, MCP v1.3.0 (55 tools), and Terraform. Only 1-click Domain Connect OAuth DNS auto-apply, uploading Hosted BIMI SVG/VMC files, revealing existing credential or webhook secrets after initial `POST`, Dedicated IP upgrades, billing/plan changes, and granting Model A Support Access windows are performed in `https://app.impulsemail.io`.

## 7. Quick Error Code Lookup (Top Failures)

| HTTP | `error` code | Immediate Action |
|---|---|---|
| `401` | `invalid_api_key` / `unauthorized` | Verify `Authorization: Bearer imk_...` and ensure key is active in `app.impulsemail.io`. |
| `403` | `insufficient_scope` | Route requires a `full`-scope key (not `send`-only). |
| `403` | `domain_not_verified` | Complete DKIM + Return-Path DNS setup and call `POST /v1/domains/{domain}/verify` (or click Verify DNS in console). |
| `403` | `recipient_not_authorized` | Account is in Sandbox mode (owner email + `@sink.test` only); verify your domain to graduate to Production. |
| `400` | `all_recipients_suppressed` | Check `GET /v1/suppressions?search=<email>` before taking action. |
| `422` | `validation` | Inspect `detail` field and match schema in `https://api.impulsemail.io/openapi.json`. |
| `429` | `hourly_burst_exceeded` / `warmup_hourly_cap` / `velocity_limit_exceeded` | Back off for `Retry-After` seconds with jitter. |
| `429` | `sending_paused` | Check bounce/complaint spike in `app.impulsemail.io` -> **Monitor -> Activity & Logs** before resuming. |
| `503` | `engine_unavailable` | Safe to retry with exponential backoff using the **same `Idempotency-Key`**. |

For **all 55 error codes**, SMTP diagnostics, spam-folder remediation, and webhook debugging, fetch:
**`https://api.impulsemail.io/troubleshooting.md`**
