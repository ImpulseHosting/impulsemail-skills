---
name: impulsemail-sending
description: Send transactional and broadcast email via ImpulseMail's HTTP REST API (/v1/send, /v1/send/batch) or 5-port SMTP relay (smtp.impulsemail.io), verify HMAC-SHA256 webhooks, and run deterministic @sink.test CI tests.
---
# ImpulseMail Sending & Webhooks Skill

- **API Base:** `https://api.impulsemail.io` (`Authorization: Bearer $IMPULSEMAIL_API_KEY`)
- **SMTP Relay:** `smtp.impulsemail.io` (STARTTLS ports `587`, `2525`, `8025`, `8465`; Implicit TLS `465`)
- **Single Send:** `POST /v1/send` (supports `from`, `to`, `subject`, `html`, `text`, `template_slug`, `template_vars`, `stream`, `send_at`, `tags`, `Idempotency-Key`, `list_unsubscribe`)
- **Batch Send:** `POST /v1/send/batch` (up to 50 messages/request)
- **Deterministic CI Sink:** Send to `delivered@sink.test`, `bounced@sink.test`, `complained@sink.test`, or `suppressed@sink.test` (zero quota consumed, triggers real signed webhooks)
- **Webhook Verification:** Verify `X-Impulse-Signature` (HMAC-SHA256) using the official zero-dependency SDKs (`@impulsemail/sdk`, `impulsemail` PyPI, `impulsemail/impulsemail-php`, `impulsemail-go`)
- **OpenAPI Spec:** https://api.impulsemail.io/openapi.json
