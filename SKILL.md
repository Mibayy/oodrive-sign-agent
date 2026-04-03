---
name: oodrive-sign-integration
description: Complete integration guide for Oodrive Sign API v4 — license setup, contract creation (one-shot and step-by-step), smart fields, gather, webhooks, transaction lifecycle, signature links, and production go-live. Generic skill for any project.
triggers:
  - "oodrive"
  - "signature électronique"
  - "e-signature"
  - "sign api"
  - "contrat oodrive"
---

# Oodrive Sign API v4 — Complete Integration Guide

OpenAPI spec: https://api.sign.oodrive.com/api/v4/specs
Swagger UI: https://api.sign.oodrive.com/api-explorer/public/#
Developer docs: https://developers.oodrive-sign.com/
Postman collection: https://www.postman.com/collections/17614357-fbf0f7fa-6442-4cd1-be65-414e3270be0c-UUxzB7ou

---

## 1. Setup & Authentication

### Base URLs
```
Production:  https://api.sign.oodrive.com/api/v4
OUTSCALE SNC: https://api.ota.sign.oodrive.eu/api/v4
```
Both sandbox and production use the same base URL — only the API key differs.

### Authentication
All requests require the API key in the `j_token` header:
```
j_token: YOUR-API-KEY
```

### License setup checklist
1. Request sandbox account from Oodrive sales (free, unlimited)
2. Get API key from delivery team
3. Note your `contract_definition_id` (license variable — ask Oodrive support)
4. Sandbox and production are completely isolated — separate API keys, separate data

---

## 2. Core Concepts

### Contract lifecycle
```
Draft (no transaction) → OPEN (transaction started, signatories notified)
                       → SIGNED (all signed)
                       → CLOSED (countersigned/validated — required before download unless auto_close=1)
                       → ARCHIVED (auto after close)
                       → ABANDONED / CANCELED (terminal error states)
```

### Status values (GET /contracts/{id}/transaction/status)
```
OPEN      — transaction started, awaiting signatures
SIGNED    — all signatories have signed
CLOSED    — contract validated (countersigned)
PENDING   — internal processing
ARCHIVED  — final state after close
ABANDONED — abandoned by signatories
```

### signature_mode values
```
7   CC Recipient             (copy only, no signature)
8   Pre-validation
9   Instant OTP
10  Instant PAD2
11  Email + OTP              ← standard, most used
12  Email + OTP + Gathering  ← use when collecting smart fields from signatory
13  Dialog signature via SMS
14  Dialog signature via SMS + Gathering
15  Approval
16  Approval + Gathering
18  AES - Instant RIDP OTP
19  AES - RIDP Email + OTP
20  AES - RIDP Email + OTP + Gathering
23  USB Dongle
25  QES - Qualified RIDP
26  QES - Qualified RIDP + Gathering
27  QES - Instant Qualified RIDP OTP
```

### transport_mode values
```
1  Email only (default)
2  SMS only
3  Email + SMS
```

### pvid_identity_level (for AES/QES only)
```
1  AES 1 - Identity document checking
2  AES 2 - Original identity document checking
3  AES 3 - Original identity document checking in person
4  QES - Qualified signature + strengthened identity checking
```
Use level 4 for QES (modes 25/26/27), level 2 or 3 for AES (modes 18/19/20).

---

## 3. Method A — One-step contract creation (recommended)

`POST /contracts/allinone` — creates contract, recipients, uploads PDF, optionally starts transaction.

```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/allinone?start=true" \
  -H "j_token: YOUR-API-KEY" \
  -F 'contract={"name":"contract.pdf","contract_definition_id":1,"vendor_email":"admin@company.com","message_title":"Your contract","message_body":"Please sign.","auto_close":1,"perimeters":["pilote"]};type=application/json' \
  -F 'recipients={"data":[{"civility":"MONSIEUR","firstname":"Jean","lastname":"Dupont","email":"jean.dupont@example.com","cell_phone":"0612345678","signature_mode":11,"transport_mode":3}]};type=application/json' \
  -F 'pdfparts=@/path/to/contract.pdf;type=application/pdf'
```

Query params:
- `start=true` — immediately send for signature
- `start=false` — create only, call transaction/start later
- `transaction_with_webhook=true` — async transaction opening via webhook (use only if start=true)

Response includes: `contract.contract_id`, `recipientForcontract[].recipient_for_contract_id`, transaction info.

---

## 4. Method B — Step-by-step creation

```
① POST /contracts            → create contract, get contract_id
② POST /contracts/recipients → attach recipients, get cfc_id per recipient
③ POST /contracts/documents  → upload PDF
④ POST /contracts/{id}/draw_smartfields  → position signature widgets (optional)
⑤ POST /contracts/{id}/gather/smartfields → mark fields to be filled by signatory (optional)
⑥ POST /contracts/{id}/transaction/start → send for signature
```

### ① Create contract
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "contract.pdf",
    "contract_definition_id": 1,
    "vendor_email": "admin@company.com",
    "message_title": "Please sign your contract",
    "message_body": "We are pleased to send you your contract ...",
    "auto_close": 1,
    "sequential": false,
    "contract_properties": [
      { "key": "field_name", "placeholder": "Enter value", "field_type": "TEXT", "used_by_contract": true }
    ]
  }'
```

### ② Attach recipients
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/recipients" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '[
    { "recipient_id": 61, "signature_mode": 12, "transport_mode": 3, "rank": 1 },
    { "recipient_id": 13, "signature_mode": 11, "smartrole": "pilot" }
  ]'
```
Note: `rank` and `smartrole` are mutually exclusive.

### ③ Upload PDF
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/documents" \
  -H "j_token: YOUR-API-KEY" \
  -F "file=@/path/to/contract.pdf;type=application/pdf" \
  -F "contractId=CONTRACT_ID"
```

### ④ Draw smartfields (position widgets on PDF)
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{id}/draw_smartfields" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fieldsDef": [
      { "fieldName": "signature_field_name", "x": 300, "y": 400, "w": 200, "h": 50, "pageNumber": 1 },
      { "fieldName": "checkbox_field",       "x": 71,  "y": 520, "w": 20,  "h": 12, "pageNumber": 1 }
    ],
    "fieldsStyle": {
      "font": "HELVETICA",
      "fontSize": 10,
      "fontColor": "#000000",
      "fontWeight": "REGULAR"
    }
  }'
```

Coordinate system:
- Origin: bottom-left of page (PDF coordinates)
- y = 841.89 - y_from_top (for A4 pages)
- fieldName must match a contract_property key or a signature widget name
- font: HELVETICA | TIMES | COURIER
- fontWeight: REGULAR | BOLD | ITALIC | BOLD_ITALIC
- silent_mode: true = skip size/position validation

**CRITICAL**: Each fieldName in draw_smartfields must be unique. Oodrive ignores duplicate fieldNames — only the first is processed.
**CRITICAL**: Never place fields inside a signature widget bounding box — they will be hidden by the signature.

### ⑤ Configure gather (collect values from signatory at signature time)
Requires at least one recipient with `signature_mode: 12` (Email + OTP + Gathering).

Single field:
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{id}/gather/smartfield" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "field_key",
    "placeholder": "Label shown to signatory",
    "field_type": "TEXT",
    "to_fill_by_user": true,
    "required": false
  }'
```

Multiple fields at once:
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{id}/gather/smartfields" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '[
    { "key": "lu_approuve",      "placeholder": "Lu et approuvé",  "field_type": "SWITCH", "to_fill_by_user": true, "required": false },
    { "key": "engagement_cgv",   "placeholder": "J'\''accepte les CGV", "field_type": "SWITCH", "to_fill_by_user": true, "required": false },
    { "key": "registration_num", "placeholder": "N° SIRET",         "field_type": "TEXT",   "to_fill_by_user": true, "required": false }
  ]'
```

field_type values:
```
TEXT, TEXTAREA, NUMBER, DATE
SINGLE         — dropdown with choices (set choices in input_filter: '["choice1","choice2"]')
SWITCH         — boolean checkbox
IMAGE          — file attachment (set input_filter: '{"filetype":"*","size":"100","nbfile":1}')
NUM_SECU, IBAN, BIC, MAIL, PHONE
OPEN_CHIPS, MULTIPLE_DROPDOWN, DROPDOWN, MULTI
```

### ⑥ Start transaction
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{id}/transaction/start" \
  -H "j_token: YOUR-API-KEY"
```

---

## 5. Managing Recipients

### Create or update recipient
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/recipients" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "civility": "MONSIEUR",
    "firstname": "Jean",
    "lastname": "Dupont",
    "email": "jean.dupont@example.com",
    "cell_phone": "0612345678",
    "address_1": "12 Rue de la Paix",
    "postal_code": "75001",
    "city": "Paris",
    "country": "FR"
  }'
```
POST is upsert: updates if recipient already exists (matched by email), creates otherwise.
Response 206 = RECIPIENT_PARTIALLY_CREATED (created but some fields rejected).

### List recipients
```bash
curl "https://api.sign.oodrive.com/api/v4/recipients?size=20&offset=0" \
  -H "j_token: YOUR-API-KEY"
```

---

## 6. Transaction Lifecycle

### Check status
```bash
curl "https://api.sign.oodrive.com/api/v4/contracts/{id}/transaction/status" \
  -H "j_token: YOUR-API-KEY"
# Returns: { transaction_id, contract_name, is_closed, status: OPEN|SIGNED|CLOSED|ARCHIVED|ABANDONED }
```

### Close transaction (required before download unless auto_close=1)
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{id}/transaction/close" \
  -H "j_token: YOUR-API-KEY"
```

### Cancel transaction
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{id}/transaction/cancel" \
  -H "j_token: YOUR-API-KEY"
```

### Download signed contract
```bash
curl "https://api.sign.oodrive.com/api/v4/contracts/{id}/documentresult" \
  -H "j_token: YOUR-API-KEY" \
  -H "Accept: application/pdf" \
  -o signed_contract.pdf
```
Only available after CLOSED status. With auto_close=1 this happens automatically after SIGNED.

---

## 7. Webhooks

### Contract webhook (any contract on the license)
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/webhook/contract" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Notify when contract is signed or closed",
    "events": ["SIGNED", "CLOSED"],
    "endpoint": {
      "url": "https://yourapp.com/api/webhooks/oodrive",
      "headers": [
        { "key": "x-webhook-secret", "value": "YOUR_SECRET" }
      ]
    },
    "filter": {
      "contractDefinition": [1],
      "perimeter": [1, 3]
    }
  }'
```

### Contract webhook for a specific contract
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/webhook/contract/{contract_id}" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Per-contract webhook",
    "events": ["SIGNED", "CLOSED", "ARCHIVED", "CANCELED"],
    "endpoint": { "url": "https://yourapp.com/api/webhooks/oodrive" }
  }'
```

### Signature webhook (per-signatory events)
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/webhook/signature" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Track individual signatures",
    "events": ["SENT", "SIGNED", "REFUSED"],
    "endpoint": { "url": "https://yourapp.com/api/webhooks/oodrive/signature" }
  }'
```

### Contract events: OPENED | SIGNED | CLOSED | ARCHIVED | CANCELED
### Signature events: SENT | SIGNED | REFUSED

### List webhooks
```bash
curl "https://api.sign.oodrive.com/api/v4/webhook" -H "j_token: YOUR-API-KEY"
```

### Delete webhook
```bash
curl -X DELETE "https://api.sign.oodrive.com/api/v4/webhook/{id}" -H "j_token: YOUR-API-KEY"
```

### Replay webhook (resend missed events)
```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/webhook/replay/contract" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{ "contract_ids": [123, 456] }'
```

### Webhook payload (incoming POST to your endpoint)
```json
{
  "contract_id": 1234,
  "event": "SIGNED",
  "status": "SIGNED",
  "transaction_id": "signparty:34876",
  "contract_name": "my_contract.pdf"
}
```
Verify authenticity using a secret in the endpoint headers.

---

## 8. Signature Link (embed signing page)

Generate a one-time link to redirect a signatory to the Oodrive signing page:

```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{id}/signaturelink" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "cfc_id": 1234,
    "options": {
      "duration_in_minutes": 5,
      "enable_iframe": false,
      "hide_header": false,
      "lang": "fr"
    },
    "webhook_urls": {
      "success": "https://yourapp.com/signature/success",
      "failure": "https://yourapp.com/signature/error"
    }
  }'
```
Response: `{ "signature_link": "https://...", "success": true }`
Link expires after `duration_in_minutes`. Use `enable_iframe: true` to embed in your page.

---

## 9. Smartroles (auto-fill recipient info in PDF)

When attaching a recipient, set `smartrole: "pilot"`. Then in your PDF template, use tags:
```
[sc_sign.pilot.nom/]
[sc_sign.pilot.prenom/]
[sc_sign.pilot.adresse1/]
[sc_sign.pilot.cp/]
[sc_sign.pilot.ville/]
[sc_sign.pilot.signature/]
```
These are auto-replaced with the recipient's data at signing time.

---

## 10. Signing Book (sign multiple contracts at once — EXPERIMENTAL)

```bash
# Create signing book
curl -X POST "https://api.sign.oodrive.com/api/v4/signingbook" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "PREPARE_AND_SEND",
    "signer": { "recipient_id": 123, "signature_mode": 11, "transport_mode": 3 },
    "contracts": [123, 456, 789],
    "signature_link_options": { "duration_in_minutes": 60, "lang": "fr" }
  }'
# action: PREPARE | SEND | PREPARE_AND_SEND | REPLACE
```

---

## 11. Auto Chase-up (automatic reminders)

```bash
curl -X POST "https://api.sign.oodrive.com/api/v4/contracts/{cfc_id}/recipients/{cfc_id}/autochaseuprules" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '[{ "delay_in_days": 3, "max_chaseup": 5 }]'
```

---

## 12. Perimeters (access control)

Perimeters restrict who can access contracts. Assign perimeter keys when creating contracts.

```bash
# List perimeters
curl "https://api.sign.oodrive.com/api/v4/perimeters" -H "j_token: YOUR-API-KEY"

# Create perimeter
curl -X POST "https://api.sign.oodrive.com/api/v4/perimeters" \
  -H "j_token: YOUR-API-KEY" \
  -H "Content-Type: application/json" \
  -d '{ "key": "department_rh", "label": "RH contracts" }'
```

---

## 13. TypeScript/Node.js helper

```typescript
const BASE = 'https://api.sign.oodrive.com/api/v4'
const HEADERS = { 'j_token': process.env.OODRIVE_API_KEY!, 'Content-Type': 'application/json' }

async function ooRequest(method: string, path: string, body?: unknown) {
  const res = await fetch(`${BASE}${path}`, {
    method,
    headers: HEADERS,
    ...(body ? { body: JSON.stringify(body) } : {}),
  })
  if (!res.ok) throw new Error(`Oodrive ${method} ${path}: ${res.status} ${await res.text()}`)
  if (res.status === 204) return null
  return res.json()
}

// Create contract + send in one call
async function createAndSendContract(pdfBuffer: Buffer, recipient: {
  firstname: string, lastname: string, email: string, cell_phone: string
}, contractName: string) {
  const form = new FormData()
  form.append('contract', JSON.stringify({
    name: contractName,
    contract_definition_id: Number(process.env.OODRIVE_CONTRACT_DEFINITION_ID),
    vendor_email: process.env.OODRIVE_VENDOR_EMAIL,
    message_title: 'Votre contrat',
    message_body: 'Merci de signer votre contrat.',
    auto_close: 1,
  }), { type: 'application/json' })
  form.append('recipients', JSON.stringify({ data: [{
    ...recipient,
    civility: 'MONSIEUR',
    signature_mode: 11,
    transport_mode: 3,
  }]}), { type: 'application/json' })
  form.append('pdfparts', pdfBuffer, { filename: contractName, type: 'application/pdf' })

  const res = await fetch(`${BASE}/contracts/allinone?start=true`, {
    method: 'POST',
    headers: { 'j_token': process.env.OODRIVE_API_KEY! },
    body: form,
  })
  if (!res.ok) throw new Error(`allinone: ${res.status} ${await res.text()}`)
  return res.json()
}

// Poll status
async function getContractStatus(contractId: number) {
  return ooRequest('GET', `/contracts/${contractId}/transaction/status`)
  // Returns: { status: 'OPEN'|'SIGNED'|'CLOSED'|'ARCHIVED'|'ABANDONED' }
}

// Download signed PDF
async function downloadSignedContract(contractId: number): Promise<Buffer> {
  const res = await fetch(`${BASE}/contracts/${contractId}/documentresult`, {
    headers: { 'j_token': process.env.OODRIVE_API_KEY!, 'Accept': 'application/pdf' },
  })
  if (!res.ok) throw new Error(`download: ${res.status}`)
  return Buffer.from(await res.arrayBuffer())
}
```

---

## 14. Webhook handler (Next.js/Express)

```typescript
// POST /api/webhooks/oodrive
export async function POST(req: Request) {
  // Verify secret (from headers set during webhook creation)
  const secret = req.headers.get('x-webhook-secret')
  if (secret !== process.env.OODRIVE_WEBHOOK_SECRET) {
    return new Response('Unauthorized', { status: 401 })
  }

  const body = await req.json()
  const { contract_id, event, status } = body

  if (event === 'SIGNED' || status === 'SIGNED') {
    // Download signed PDF and update DB
    const pdf = await downloadSignedContract(contract_id)
    await db.contracts.update({ where: { oodrive_id: contract_id }, data: { status: 'signed', signed_at: new Date() } })
    // Store PDF in storage...
  }

  return new Response('OK', { status: 200 })
}
```

---

## 15. Error codes reference

```
121   J_TOKEN_REQUIRED          — missing/invalid API key
106   ACCESS_DENIED              — forbidden (wrong perimeter or role)
402   8100                       — license/quota error
7405  RECIPIENT_NOT_FOUND
7407  RECIPIENT_PARTIALLY_CREATED
7235  CONTRACT_ACCESS_DENIED
20003 CONTRACT_PROPERTY_NOT_FOUND
20007 CONTRACT_DEFINITION_NOT_REACHABLE
20009 PERIMETER_NOT_REACHABLE
20010 MALFORMED_WEBHOOK_URL
2005  CONTRACT_WITHOUT_PARTS     — no document attached
9301  USER_NOT_FOUND
```

---

## 16. Pitfalls & gotchas

- `required: true` on gather fields + `to_fill_by_user: true` → 412 SIGNATURE_REQUIREMENT_MISSING at transaction/start. Always use `required: false`.
- Duplicate `fieldName` in draw_smartfields → Oodrive silently ignores all but the first. Each fieldName must be unique.
- Field positioned inside a signature widget bounding box → hidden by the signature overlay. Place fields outside all signature rectangles.
- `signature_mode: 12` (Gathering) requires `transport_mode: 3` (email+SMS) — SMS is mandatory for gather flows.
- `used_by_contract: false` on contract_properties → draw_smartfields ignores it. Set `used_by_contract: true` for PDF-positioned fields.
- `gather/smartfield` returns 404 if the field key doesn't exist in contract_properties — declare first, then mark gatherable.
- `auto_close: 0` requires manual `POST /transaction/close` before downloading signed contract.
- PDF coordinates: y origin is bottom-left. For A4: `oo_y = 841.89 - y_from_top_in_pdf`. Measure with PyMuPDF: `page.get_text('dict')` and `page.get_drawings()`.
- Sandbox and production are isolated — test webhook URLs must be publicly accessible (use ngrok or a staging server).
- `transaction_with_webhook=true` on allinone returns response WITHOUT transaction info — you must listen to the OPENED webhook event to get the transaction_id.
- Sequential signing: set `sequential: true` on contract, then `rank: 1, 2, ...` on recipients. Each signatory is notified only after the previous has signed.

---

## 17. Go-live checklist

1. Replace sandbox API key with production key
2. Update base URL if on OUTSCALE SNC instance
3. Verify production contract_definition_id (different from sandbox)
4. Update webhook endpoint URLs to production URLs
5. Ensure webhook endpoint is HTTPS and publicly reachable
6. Test with a real signatory email before launch
7. Set up webhook replay logic for missed events (network failures)
