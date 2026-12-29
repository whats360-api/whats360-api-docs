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
| 403 | limit reached | Monthly quota or plan limit reached | not reproduced |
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

## Error 463

WhatsApp refuses the send for that recipient. The dashboard describes 463 as WhatsApp's "security rule" for a number the device has no open chat with, and the campaign form offers "skip unknown numbers" options so a bulk run does not fail on those recipients one by one.

We could not reproduce 463 on demand, so the exact response body is not documented here. Do not message a number just to get around a send error, and only message people who agreed to receive messages from you. If a send returns 463, treat that recipient as not contactable from this device and move on.
