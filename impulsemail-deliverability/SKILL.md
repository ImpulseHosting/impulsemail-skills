---
name: impulsemail-deliverability
description: Diagnose inbox placement and sender reputation with ImpulseMail's AI Deliverability Advisor (Google Postmaster Tools API v2 + Microsoft SNDS OAuth 2.0), Pre-Send Email Validation (/v1/validate), Hybrid Content/Seed Placement Testing (/v1/tests/placement), and live DNS audits.
---
# ImpulseMail Deliverability & Validation Skill

- **AI Deliverability Advisor:** `GET /v1/deliverability/advisor?domain=<domain>` (0–100 Health Score, Grade `A+`–`F`, prioritized fixes across Postmaster, SNDS, DNSBL/PTR, DMARC, MTA-STS, 30d events)
- **ISP Feeds:** `GET /v1/reputation/postmaster`, `GET /v1/reputation/snds`
- **Pre-Send Validation:** `POST /v1/validate` & `POST /v1/validate/batch` (up to 100 addresses — syntax, live MX/Null MX, provider fingerprint, typo suggestions, disposable/role flags, suppression match)
- **Hybrid Placement Testing:** `POST /v1/tests/placement` (`content_only` or `seed_live` — 0–100 score, spam score, Gmail 102 KB clip check, link safety)
- **Live DNS Audit:** `GET /v1/domains/{domain}/audit`
- **CLI CI Gate:** `impulsemail doctor` & `impulsemail test placement ./emails/welcome.html --min-score 85 --max-spam 2.5`
