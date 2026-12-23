---
name: impulsemail-domain-shield
description: Protect sending, corporate Google Workspace/Microsoft 365, and parked brand domains with ImpulseMail Domain Shield (DMARC RUA fingerprinting, Smart Live-DNS Merge, 1-click Hosted MTA-STS over Auto-DV Edge HTTPS, RFC 8460 TLS-RPT, and SIEM alerting).
---
# ImpulseMail Domain Shield Skill

- **Endpoints:**
  - `GET /v1/shield/summary?domain=<domain>` — 26+ sender fingerprints, enforcement readiness, parked lockdown status, anomalies
  - `GET /v1/domains/{domain}/mtasts` — Hosted MTA-STS policy, live Cloudflare for SaaS `hostname_status` & `ssl_status`, copyable DNS records
  - `PUT /v1/domains/{domain}/mtasts` — Save `mode` (`testing`|`enforce`|`none`), `mx_patterns`, `max_age`, auto-rotate `policy_id`
  - `DELETE /v1/domains/{domain}/mtasts` — Remove Hosted MTA-STS policy and custom hostname
  - `GET /v1/tlsrpt/reports?domain=<domain>&limit=30` — Parsed RFC 8460 SMTP TLS-RPT reports
- **DNS Rules:**
  - Never create duplicate `_dmarc`, `_mta-sts`, or `_smtp._tls` TXT records — edit in place and preserve existing `p=reject`/`p=quarantine` policies.
  - Hosted MTA-STS CNAME target: `mta-sts.<domain> CNAME api.impulsemail.io` (set to **DNS only / gray cloud** on Cloudflare DNS for automatic Edge DV HTTPS).
  - Parked domains (no MX): publish Null MX (`0 .`), `v=spf1 -all`, and `v=DMARC1; p=reject; sp=reject; rua=...` (MTA-STS is N/A).
- **MCP / CLI:** `impulsemail shield summary`, `impulsemail shield mtasts-set`, or Hosted MCP (`https://mcp.impulsemail.io/mcp`).
