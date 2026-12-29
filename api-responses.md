# Response fields per endpoint

[العربية](api-responses-ar.md) · [API reference](api-reference.md) · [Errors](errors.md)

Every call answers with the same envelope:

```json
{"success": true, "message": "…", "response": { … }}
```

`success` is the only field you can rely on for control flow. `message` is a human-readable sentence that can change wording at any time. Everything specific to the call is inside `response`, and this page lists what is in it for each endpoint.

All examples below were captured on 29 December 2026 from a live account at `https://whats360.live/api/v1`. IDs, numbers and message bodies are real shapes with values replaced by placeholders. Endpoints marked "not captured" have no verified example yet.

## Send a message

`GET /send-text`, `/send-image`, `/send-video`, `/send-audio`, `/send-doc` — all five answer with the same shape.

```json
{
  "message": "Message sent successfully!",
  "response": {
    "id": "3EB083AB567FF086F1207D",
    "chat_jid": "201154257224@s.whatsapp.net",
    "sender_jid": "201154257224:1@s.whatsapp.net",
    "sender_name": "egx2go.online",
    "content": "Whats360 API docs check - ignore",
    "type": "text",
    "timestamp": "2026-12-29T05:29:19Z",
    "is_from_me": true,
    "is_group": false,
    "media_available": false,
    "is_forwarded": false,
    "is_read": false,
    "is_starred": false,
    "is_edited": false,
    "sent_by_staff": "api:v1"
  },
  "success": true
}
```

| Field | Type | Meaning |
|---|---|---|
| `response.id` | string | WhatsApp message id. Use it to match a webhook event to the send that caused it. |
| `response.chat_jid` | string | Chat the message landed in: `<number>@s.whatsapp.net`, a `@lid`, or a group `@g.us`. |
| `response.sender_jid` | string | The device's own JID. A `:1` suffix marks the device's own session. |
| `response.sender_name` | string | The WhatsApp profile name of the sending device. |
| `response.content` | string | The text that was sent (or the caption for media). |
| `response.type` | string | `text` for `/send-text`. The media endpoints report their own kind; the exact value for each is not verified here. |
| `response.timestamp` | string | ISO 8601 UTC, for example `2026-12-29T05:29:19Z`. Not a Unix number. |
| `response.is_from_me` | boolean | `true` for everything the API sends. |
| `response.is_group` | boolean | `true` when the chat is a group. |
| `response.media_available` | boolean | `true` when the message carries media. |
| `response.is_forwarded`, `is_read`, `is_starred`, `is_edited` | boolean | Message flags at the time of the send. |
| `response.sent_by_staff` | string | Who sent it. `api:v1` for a call to this API. |

### Sandbox mode

Add `&sandbox=true` to any send to check the request without delivering anything:

```json
{
  "message": "Sandbox mode — message NOT actually sent",
  "response": {"id": "sandbox_1798522144145859766", "timestamp": 1798522144},
  "sandbox": true,
  "success": true
}
```

In sandbox the `response` object is smaller: `id` is a `sandbox_` id that matches nothing, and `timestamp` is a Unix number, not an ISO string. Do not use a sandbox response as proof that a device or a number works: it answers `success: true` even for a device id that does not exist.

## Devices

### `GET /instances` — list devices

```json
{
  "count": 1,
  "instances": [{
    "id": "whats360user",
    "name": "01154257224",
    "channel": "whatsapp",
    "status": "connected",
    "phone": "201154257224",
    "auto_connect": true,
    "created_at": 1796549764,
    "unread_chats": 8,
    "unread_msgs": 19
  }],
  "success": true
}
```

| Field | Type | Meaning |
|---|---|---|
| `count` | number | Number of devices on the account. |
| `instances[].id` | string | Device id. This is the `instance_id` every other call needs. |
| `instances[].name` | string | The label you gave the device. |
| `instances[].channel` | string | `whatsapp` today. |
| `instances[].status` | string | `connected`, `disconnected`, or `qr_pending`. |
| `instances[].phone` | string | The linked number in international format, without `+`. |
| `instances[].auto_connect` | boolean | Whether the device reconnects by itself. |
| `instances[].created_at` | number | Unix seconds. |
| `instances[].unread_chats`, `unread_msgs` | number | Unread counters for the device. |

### `GET /instances/status` — one device

```json
{
  "connected": true,
  "id": "whats360user",
  "logged_in": true,
  "name": "01154257224",
  "phone": "201154257224",
  "push_name": "egx2go.online",
  "status": "connected",
  "success": true
}
```

`connected` alone is not enough. A device that is waiting for a QR scan answers:

```json
{"connected": true, "id": "docscheck02", "logged_in": false, "name": "DocsCheck2", "phone": "", "push_name": "", "status": "qr_pending", "success": true}
```

Check `logged_in: true` **and** `status: "connected"` before you send. `push_name` is the WhatsApp profile name and is empty until the device is linked.

### `GET /instances/qr` — QR for linking

```json
{"qr": null, "status": "connected", "success": true}
```

`qr` is `null` while the device is already connected. It is also `null` for a device that was just created and never connected:

```json
{"qr": null, "status": "disconnected", "success": true}
```

Call `/instances/connect` first, then poll `/instances/qr` until a QR string appears. `qr-page` opens the same QR as a page you can scan.

### `GET /instances/create` — add a device

```json
{"instance": {"id": "docscheck01", "name": "DocsCheck", "status": "disconnected"}, "success": true}
```

A new device starts `disconnected` and needs `/instances/connect` plus a QR scan before it can send.

### `GET /instances/delete` — remove a device

```json
{"message": "Instance deleted", "success": true}
```

### `GET /instances/connect` — start a session

```json
{"phone": "", "qr": "", "status": "qr_pending", "success": true}
```

The device moves to `qr_pending`. `qr` can come back empty on this call; poll `/instances/qr` for the code to scan.

### `GET /instances/disconnect` — end a session

```json
{"message": "Instance disconnected", "success": true}
```

## Campaigns

### `GET /campaigns` — list one device's campaigns

```json
{
  "campaigns": [{
    "id": "f9a70794-4f3c-4ae2-ab17-823508e85322",
    "user_id": "b42b6db0-aea5-4bdf-979a-096c30d0a65d",
    "instance_id": "whats360user",
    "name": "TZ valid test",
    "status": "draft",
    "message_content": "TZ valid test message",
    "media_type": "",
    "media_url": "",
    "variables": "{}",
    "total": 0, "sent": 0, "failed": 0, "skipped": 0,
    "daily_limit": 500,
    "min_delay_ms": 3000,
    "max_delay_ms": 7000,
    "batch_size": 20,
    "batch_pause_min": 120,
    "batch_pause_max": 300,
    "send_hour_start": 8,
    "send_hour_end": 22,
    "created_at": 1796846891,
    "started_at": 0,
    "completed_at": 0,
    "error": "",
    "scheduled_at": 1796854080,
    "timezone": "+00:00",
    "instance_ids": "[]"
  }],
  "success": true
}
```

The campaign object is the same everywhere it appears (list, create, status). Field notes:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Campaign id for every later call. |
| `status` | string | `draft` on a new campaign. The control endpoints report `paused`, `stopped` and `completed`. |
| `total`, `sent`, `failed`, `skipped` | number | Recipient counters. They count recipients, not messages. |
| `daily_limit` | number | Cap per day. Default 500. |
| `min_delay_ms`, `max_delay_ms` | number | Gap between two messages, in milliseconds. Defaults 3000 and 7000. |
| `batch_size` | number | Messages per batch. Default 20. |
| `batch_pause_min`, `batch_pause_max` | number | Rest between batches, in **seconds** despite the field name. Defaults 120 and 300. |
| `send_hour_start`, `send_hour_end` | number | Sending window, 0–23. Default 8–22. |
| `rate_limit_global`, `rate_limit_per_device` | number | Messages per minute for the whole campaign and per device. Defaults 15 and 10. |
| `save_to_inbox` | boolean | Whether campaign messages appear in the shared inbox. |
| `campaign_type` | string | `promotional` or `transactional`. |
| `content_variants`, `variables`, `exclusions`, `instance_ids` | string | JSON stored as a string. Parse before use. |
| `created_at`, `started_at`, `completed_at`, `scheduled_at` | number | Unix seconds. `0` means it did not happen yet. |
| `timezone` | string | Offset used for the sending window, for example `+00:00`. |
| `error` | string | Last campaign-level error, empty when there is none. |

### `POST /campaigns/create` — create

```json
{"campaign": { …same object as above… }, "success": true}
```

Only `name` and `message_content` are required. Everything else falls back to the defaults in the table.

### `POST /campaigns/recipients` — add recipients

```json
{"added": 1, "success": true}
```

`added` is how many recipients that call accepted. The request body takes `{"recipients":[{"phone":"…","name":"…"}]}`; see [campaigns.md](campaigns.md). The maximum number of recipients per call is still not documented.

### `GET /campaigns/status` — counters for one campaign

```json
{
  "campaign": {
    "id": "29f04d64-7017-4dca-8983-005e5508542c",
    "name": "docs-check-temp",
    "status": "draft",
    "total": 1, "sent": 0, "failed": 0, "skipped": 0,
    "created_at": 1798522159,
    "started_at": 0,
    "completed_at": 0,
    "error": ""
  },
  "success": true
}
```

A smaller projection of the same campaign object: counters plus timestamps. Poll this while a campaign runs.

### `POST /campaigns/start`, `/pause`, `/resume`, `/stop`, `/delete`

```json
{"message": "Campaign paused", "success": true}
{"message": "No pending recipients — campaign completed", "pending": 0, "success": true}
{"message": "Campaign stopped", "success": true}
{"message": "Campaign deleted", "success": true}
```

`resume` adds `pending` when it has something to report. `start` was not run against a campaign with recipients for this page, because starting a campaign sends real messages; on a campaign that is not startable it answers `400 {"error":"Campaign must be in draft, paused, or scheduled state","success":false}`.

## What is still missing

- `campaigns/start` on a campaign with recipients.
- The maximum number of recipients per `campaigns/recipients` call.
