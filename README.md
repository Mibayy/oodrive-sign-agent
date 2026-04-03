# oodrive-sign-agent

A complete Oodrive Sign API v4 integration skill for AI agents (Claude, GPT, etc).

Drop `SKILL.md` into your agent's skill library and it can integrate Oodrive Sign from scratch — without reading the documentation.

---

## What's inside

The skill covers the full integration lifecycle:

- **Authentication** — API key setup, sandbox vs production environments
- **Contract creation** — one-shot (`/contracts/allinone`) and step-by-step flows
- **Recipients** — create, update, attach to contracts, sequential signing
- **Smart fields** — position widgets on PDF (`draw_smartfields`), coordinate system, field types
- **Gather** — collect data from signatories at signature time (checkboxes, text, files)
- **Transaction lifecycle** — start, status polling, close, cancel, download signed PDF
- **Webhooks** — contract events, per-signatory events, replay, incoming payload handler
- **Signature link** — generate one-time signing URLs, iframe embedding
- **Smartroles** — auto-fill recipient info from PDF template tags
- **Signing book** — sign multiple contracts at once (experimental)
- **Auto chase-up** — automatic reminder rules
- **Perimeters** — access control
- **TypeScript helpers** — ready-to-use `ooRequest`, `createAndSendContract`, `getContractStatus`, `downloadSignedContract`
- **Webhook handler** — Next.js / Express example
- **17 pitfalls** — hard-won lessons from production use
- **Go-live checklist**

---

## Quick start

### For AI agents

Copy `SKILL.md` to your agent's skill directory. The agent will automatically load it when working on Oodrive Sign tasks.

For [claude-code](https://github.com/NousResearch/claude-code) / Hermes:
```bash
cp SKILL.md ~/.hermes/skills/development/oodrive-sign-integration/SKILL.md
```

### For humans

Read `SKILL.md` — it's structured as a reference doc with cURL examples for every endpoint.

---

## API reference

| Resource | Base URL |
|---|---|
| Production | `https://api.sign.oodrive.com/api/v4` |
| OUTSCALE SNC | `https://api.ota.sign.oodrive.eu/api/v4` |
| Swagger UI | https://api.sign.oodrive.com/api-explorer/public/# |
| Developer docs | https://developers.oodrive-sign.com/ |
| OpenAPI spec | `GET /api/v4/specs` |

Authentication: `j_token: YOUR-API-KEY` header on every request.

---

## Key concepts at a glance

**Contract lifecycle:**
```
Draft → OPEN → SIGNED → CLOSED → ARCHIVED
              ↘ ABANDONED / CANCELED
```

**Most common signature modes:**
```
11  Email + OTP                  ← standard
12  Email + OTP + Gathering      ← use when collecting smart fields
15  Approval                     ← no OTP, just click
```

**Gather = collect data from the signatory at signing time** (checkboxes, text fields, file uploads).  
Requires `signature_mode: 12` on the recipient and `transport_mode: 3` (email + SMS).

---

## Key pitfalls

- `required: true` + `to_fill_by_user: true` on gather fields → `412 SIGNATURE_REQUIREMENT_MISSING` at transaction start. Always use `required: false`.
- Duplicate `fieldName` in `draw_smartfields` → Oodrive silently ignores all but the first.
- Field positioned inside a signature widget box → hidden by the signature overlay.
- `auto_close: 0` requires manual `POST /transaction/close` before downloading the signed PDF.
- PDF coordinates: y origin is **bottom-left**. For A4: `oo_y = 841.89 - y_from_top`.

Full list of 17 pitfalls in `SKILL.md`.

---

## Sandbox

Oodrive provides a free, unlimited sandbox for development. Request one at https://www.oodrive-sign.com — no credit card required.

Sandbox and production are completely isolated (separate API keys, separate data).

---

## License

MIT
