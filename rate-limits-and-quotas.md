# Rate limits, quotas and webhook signatures

[العربية](rate-limits-and-quotas-ar.md) · [API reference](api-reference.md) · [Webhooks](https://github.com/whats360-api/whats360-webhooks)

Read from the whats360.live product on 29 December 2026: plan limits from `GET https://whats360.live/api/plans`, the webhook signature from a live test delivery, and the delivery rate from the dashboard's webhook panel. A plan edit changes these numbers, so check the dashboard when a plan changes.

## API request limits

- There is no per-minute or per-second limit on the API today. A burst of 40 requests in a row answered normally (`400`, missing token); none returned `429` and no rate-limit headers came back.
- The limit that does apply is the monthly request quota of your plan (API requests/month in the table below). The Developers (API) page and the Subscription page show the counter as used / max.
- When the quota is used up every API call is refused with `400 {"error":"تم الوصول للحد الأقصى من استدعاءات الـ API (used/max)","success":false}`, sandbox sends excepted, until the calendar month turns. See [errors](errors.md).
- Which calls count toward the counter (successful only, or every request) is not documented yet.

## Monthly quotas per plan

WhatsApp plans, in the order the dashboard lists them. Prices are EGP.

| Plan | Monthly / yearly | Devices | Messages/month | Chats | Storage | API requests/month | Webhook | Campaigns/month | Bots | Staff | Contacts | Templates | Phonebook | Auto-rules | Delegations/day |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Free | 0 / 0 | 1 | 100 | 100 | 500 MB | 100 | yes | 15 | 4 | 1 | 100 | 4 | 100 | 4 | unlimited |
| Smart API Sender (10$) | 500 / 5,000 | 10 | 25,000 | not included | 3,000 MB | 25,000 | yes | 1,000 | 10 | 1 | not included | 100 | 20,000 | not available | not included |
| CRM (10$) | 500 / 5,000 | 10 | 50,000 | unlimited | 3,000 MB | not included | no | not included | 50 | 5 | 50,000 | 150 | 500 | 50 | not included |
| One-Box (20$) | 1,000 / 10,000 | 15 | 100,000 | unlimited | 10,000 MB | 100,000 | yes | 2,000 | 1,000 | 15 | 100,000 | 1,000 | 100,000 | 1,000 | unlimited |
| AI Call Center (20$) | 1,000 / 10,000 | 20 | 100,000 | not included | 5,000 MB | 100,000 | yes | 1,000 | 50 | 15 | 100,000 | 1,000 | 100,000 | 1,000 | 30 |
| Super CRM (30$) | 1,500 / 15,000 | 20 | 100,000 | unlimited | 5,000 MB | 100,000 | yes | 1,000 | 100 | 20 | 100,000 | 1,000 | 100,000 | 1,000 | 30 |
| Enterprise (50$) | 2,500 / 25,000 | 50 | unlimited | unlimited | 20,480 MB | unlimited | yes | 3,000 | 2,000 | 100 | 100,000 | 1,000 | 100,000 | 100 | unlimited |

Reading the table:

- **"Unlimited"** means the plan carries no numeric limit on that item. Nothing is published as a cap, so do not build a check against a number.
- **"Not included"** means the plan does not switch that feature on, so there is no limit to quote. The CRM plan, for example, has no API and no webhooks.
- **Free plan chats:** the plan description says 100 chats, so the table says 100. The stored plan data still holds 0 in that field, which conflicts with the description; the description is the published promise and the mismatch is logged for the product team.
- **Smart API Sender auto-rules:** switched on in the plan editor, but the plan does not offer auto-rules, so the table says "not available" rather than a number.
- **HookURL links** (the incoming store links on `/user/hookurl`) are unlimited on every plan.

## Devices per plan, and where the limit is enforced

The device count per plan is the Devices column in the table above.

What enforces it, verified on 29 December 2026:

- **The dashboard enforces it.** On a Free plan (one device), a second device is refused with the message "لقد وصلت للحد الأقصى — قم بترقية خطتك لإضافة أجهزة أخرى" and the device list shows `1 / 1`.
- **`GET /instances/create` does not enforce it.** On a 50-device plan the API accepted 51 devices. Nothing in the response says the plan is exceeded.
- **`GET /instances/connect` does not refuse at that point either.** Connecting a device past the limit answers `{"phone":"","qr":"","status":"qr_pending","success":true}`.
- Not verified: whether the QR scan itself is refused once a device is past the plan limit. That needs a phone to scan, so treat the device count as the number you may use, and do not plan to run more devices than the plan allows.

## Webhook delivery rate and retries

- 60 requests per minute per webhook (dashboard default).
- A failed delivery is retried. Default is 3 attempts, 30 seconds apart; the attempt count is configurable from 1 to 5 per webhook.
- A receiver should answer `200` quickly. The delivery counts as failed when the endpoint answers with an error or times out.

## Webhook signature: `X-Webhook-Signature`

When a Secret is set on a webhook, every outgoing delivery carries:

```
X-Webhook-Signature: sha256=<hex HMAC-SHA256 of the raw request body, keyed with the Secret>
Content-Type: application/json
User-Agent: WhatsApp-Inbox-Webhook/1.0
```

Verified by a live test delivery on 29 December 2026: the header arrived as `sha256=8468b1ee…` and an HMAC-SHA256 computed over the received body with the configured Secret matched it byte for byte.

### Verify it

```js
// Node.js — rawBody must be the exact bytes received, not a re-serialised object
const crypto = require('crypto');

function verifyWhats360(rawBody, header, secret) {
  if (!header || !header.startsWith('sha256=')) return false;
  const expected = 'sha256=' + crypto.createHmac('sha256', secret).update(rawBody).digest('hex');
  const a = Buffer.from(header);
  const b = Buffer.from(expected);
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

```php
<?php // PHP
function verify_whats360(string $rawBody, ?string $header, string $secret): bool {
    if (!$header || !str_starts_with($header, 'sha256=')) return false;
    return hash_equals('sha256=' . hash_hmac('sha256', $rawBody, $secret), $header);
}
```

Rules that matter:

- Compute over the raw bytes exactly as received. Parsing and re-encoding the JSON changes the bytes and the signature will not match.
- Compare in constant time, and reject the request when the header is missing while a Secret is set.
- The signature proves the request came from Whats360 with your Secret. It does not encrypt the body.

### Three different headers, do not mix them

| Header | Direction | What it is |
|---|---|---|
| `X-Webhook-Signature` | Whats360 → your endpoint | Outgoing event webhooks (this page). `sha256=` + hex HMAC of the body, keyed with the webhook Secret. |
| `X-Signature` | Whats360 → your endpoint | Bot delivery webhook. The bot form states `sha256=HMAC` of the request content. Verified only from the dashboard's own text, not by a live delivery. |
| `X-Hook-Secret` | your store → Whats360 | HookURL incoming links. The caller sends the Secret; Whats360 checks it before accepting the request. |

### Test payload shape

The dashboard's test button sends this body (values are placeholders):

```json
{
  "event": "test",
  "instance_id": "DEVICE_ID",
  "message": {
    "chat_jid": "201234567890@s.whatsapp.net",
    "content": "test message",
    "id": "test_00000000-0000-0000-0000-000000000000",
    "is_from_me": false,
    "is_group": false,
    "media_mime": "",
    "media_url": "",
    "sender_jid": "201234567890@s.whatsapp.net",
    "sender_name": "Test User",
    "timestamp": 0,
    "type": "text"
  },
  "timestamp": 0
}
```

The body is compact JSON (no spaces). The signature covers exactly those bytes.

## Still open

- Which requests count toward the API counter.
- Whether a webhook with an empty Secret sends no `X-Webhook-Signature` header at all.
