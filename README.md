# ImpulseMail Agent Skills (`impulsemail-skills`)

Official AI coding agent skills for [ImpulseMail](https://impulsemail.io) — compatible with Claude Code, Antigravity, Codex, Cursor, Windsurf, and OpenClaw.

## Included Skills

| Skill | Path | Coverage |
| --- | --- | --- |
| **Complete ImpulseMail Skill** | `SKILL.md` | Full 73-endpoint REST API, 5-port SMTP relay, `@sink.test` CI testing, and error runbook |
| **Transactional & Broadcast Sending** | `impulsemail-sending/SKILL.md` | `/v1/send`, `/v1/send/batch`, idempotency, scheduled sends, webhooks & HMAC verification |
| **Domain Shield (DMARC, MTA-STS, TLS-RPT)** | `impulsemail-domain-shield/SKILL.md` | Monitor-only root/parked domains, Smart Live-DNS Merge, Hosted MTA-STS (`api.impulsemail.io` Auto-DV HTTPS), TLS-RPT & SIEM alerts |
| **Deliverability Advisor & Pre-Send Validation** | `impulsemail-deliverability/SKILL.md` | Google Postmaster v2, Microsoft SNDS, 0–100 Health Score, `/v1/validate`, Hybrid Placement Testing & live DNS audits |
| **Templates, Master Layouts & CLI/MCP** | `impulsemail-templates-cli/SKILL.md` | Visual/MJML/React Email workflows, `{{{@content}}}` Master Layouts, `@impulsemail/cli`, and Hosted OAuth 2.1 MCP (`https://mcp.impulsemail.io/mcp`) |

## Connect Live Tools via MCP

- **Hosted Remote OAuth 2.1 MCP (zero static keys):** `https://mcp.impulsemail.io/mcp`
- **Local stdio / Streamable HTTP:** `npx -y @impulsemail/mcp`
