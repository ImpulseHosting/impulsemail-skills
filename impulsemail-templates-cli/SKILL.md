---
name: impulsemail-templates-cli
description: Manage ImpulseMail Master Layouts ({{{@content}}}), MJML/Visual Block/React Email templates, local template validation & preview, Preference Center topics, @impulsemail/cli workflows, and Hosted OAuth 2.1 MCP.
---
# ImpulseMail Templates, CLI & MCP Skill

- **CLI (`@impulsemail/cli` / `brew install ImpulseHosting/tap/impulsemail`):**
  - `impulsemail doctor` — Verify API key, `/healthz`, domains, Domain Shield & Advisor
  - `impulsemail templates validate ./emails/welcome.html --vars '{"name":"Alex"}'` — Local Mustache extraction, `suggested_template_model`, `<script>` check & Gmail 102 KB clip check
  - `impulsemail templates preview ./emails/welcome.html --port 4173` — Local browser live preview with Dark Chrome toggle
  - `impulsemail templates push ./emails --layout brand-card` / `impulsemail templates pull ./emails`
  - `impulsemail layouts push ./layouts` / `impulsemail layouts pull ./layouts`
- **REST Endpoints:** `POST /v1/templates/compile` (MJML / Visual Blocks / Master Layout merge), `/v1/layouts`, `/v1/templates`, `/v1/topics`, `/v1/preferences/{email}`
- **Hosted Remote OAuth 2.1 MCP:** `https://mcp.impulsemail.io/mcp` (55 tools, Streamable HTTP + OAuth 2.1 PKCE)
