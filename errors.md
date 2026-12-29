# Errors

Every error uses the same envelope:

```json
{"success": false, "error": "message"}
```

The HTTP status is not always consistent: the same "not found" reason comes back as `400` on a send and as `404` on a device status call. Branch on `success`, read `error` for the reason, and treat the status code as a hint.

Everything in the "verified" column was captured on 29 December 2026 against `https://whats360.live/api/v1` with a live account. Rows marked "not reproduced" have no verified body yet.

| HTTP | `error` message | When it happens | Verified |
|---|---|---|---|
| 400 | `token is required` | No `token` parameter on the request | yes |
| 400 | `invalid token` | `token` is wrong, revoked or from another account | yes |
| 400 | `instance_id is required` | A device endpoint called without `instance_id` | yes |
| 400 | `instance not found` | A send called with a device id that is not on the token | yes |
| 404 | `instance not found` | `instances/status` or `instances/qr` with an unknown device id | yes |
| 400 | `jid and msg are required` | `send-text` without `jid` or without `msg` | yes |
| 400 | `name is required` | `campaigns/create` without `name` | yes |
| 400 | `Campaign must be in draft, paused, or scheduled state` | `campaigns/start` on a campaign that is not startable | yes |
| 404 | `Campaign not found` | Unknown `campaign_id` | yes |
| 400 | `تم الوصول للحد الأقصى من استدعاءات الـ API (used/max)` | Monthly API quota used up | yes, on a Free plan |
| 403 | limit reached | Plan limit reached | not reproduced |
| 463 | WhatsApp refused the recipient | WhatsApp-side restriction, see below | not reproduced |
| 500 | server error | Unexpected failure on our side | not reproduced |

Example bodies as they arrive:

```json
{"error":"token is required","success":false}
{"error":"invalid token","success":false}
{"error":"instance not found","success":false}
{"error":"jid and msg are required","success":false}
{"error":"Campaign not found","success":false}
```

## An invalid token returns 400, not 401

`401` was documented here before. A wrong token really answers `400` with `{"error":"invalid token","success":false}`. Handle `success: false` and the message, not the status alone.

## Unknown paths return an HTML page, not JSON

A path that does not exist (for example `/api/v1/nope`) returns a `404` HTML error page, not the JSON envelope. A client that always parses JSON will throw on that response, so check the content type before parsing.

## When the monthly API quota is used up

Verified on a Free plan (100 requests/month) on 29 December 2026 by spending the quota and calling again:

```
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"error":"تم الوصول للحد الأقصى من استدعاءات الـ API (100/100)","success":false}
```

- The status is `400`, not `403` or `429`, and no rate-limit header comes back.
- The message is Arabic and carries used/max in parentheses. Match on the message, or on `success: false` plus a `400` after the quota is known to be spent.
- Every endpoint is refused, not only sends: device list, device status, campaign list and sends all answer this body.
- `&sandbox=true` sends are the exception. They still answer `200` with the sandbox body and are not blocked by the quota.
- The quota renews at the start of the calendar month, not 30 days after signup. The dashboard's usage card reads "الاستخدام هذا الشهر — يتجدد أول يناير 2027" and shows `100 / 100` with "موقوف" beside it.
- The token stays valid: a wrong token still answers `invalid token`, so a client can tell a bad token from a spent quota by the message.

## Error 463

WhatsApp refuses the send for that recipient. The dashboard describes 463 as WhatsApp's "security rule" for a number the device has no open chat with, and the campaign form offers "skip unknown numbers" options so a bulk run does not fail on those recipients one by one.

We could not reproduce 463 on demand, so the exact response body is not documented here. Do not message a number just to get around a send error, and only message people who agreed to receive messages from you. If a send returns 463, treat that recipient as not contactable from this device and move on.
