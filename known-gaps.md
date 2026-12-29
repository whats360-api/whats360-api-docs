# Known gaps

Current as of 29 December 2026. Resolved items are marked instead of deleted, so the record stays honest. Items marked "verified" were checked against the live API from a real account on that date; items marked "from notes" still come from user-supplied notes and have not been independently checked.

- RESOLVED 29 Dec 2026: rate limits and monthly quotas per plan are documented in [rate-limits-and-quotas.md](rate-limits-and-quotas.md) with the webhook signature. Limits come from `GET https://whats360.live/api/plans`; the signature was captured from a live test delivery.
- RESOLVED 29 Dec 2026: per-endpoint response fields are documented in [api-responses.md](api-responses.md), captured from live calls.
- RESOLVED 29 Dec 2026: error codes and bodies are documented in [errors.md](errors.md). An invalid token answers `400`, not `401`, and unknown paths answer an HTML page rather than the JSON envelope.
- DOCUMENTED FROM NOTES (unverified): request body for `POST /campaigns/recipients`. Written up in [campaigns.md](campaigns.md) and as the `CampaignRecipients` schema in [openapi.yaml](openapi.yaml), from the user-supplied notes. The maximum number of recipients per request is still not documented.
- The campaign object itself is verified: see the field table in [api-responses.md](api-responses.md), including `batch_pause_min` and `batch_pause_max`, which are measured in **seconds** despite the field name.
- Create-campaign body: only `name` and `message_content` are required. The other fields in [campaigns.md](campaigns.md) are documented from notes; the defaults shown in [api-responses.md](api-responses.md) were read from a live campaign object.
- Sandbox mode: verified. `&sandbox=true` on any send answers `success: true` with a `sandbox_` message id and does not deliver anything. It also succeeds for a device id that does not exist, so it is not a test of the device.
- An unknown `instance_id` is rejected: a send answers `400 {"error":"instance not found"}` and `instances/status` answers `404` with the same message. Nothing falls back to another device.
- The page https://whats360.live/developers is the dashboard sign-in, not public documentation. This repository is not an official reference.
- RESOLVED 29 Dec 2026: the monthly API quota exhaustion response is documented in [errors.md](errors.md). Verified on a Free plan: `400` with an Arabic message carrying used/max, every endpoint refused, sandbox sends excepted, quota renewing on the first day of the calendar month.
- Not yet verified: the `403` (plan limit), `463` (WhatsApp refused the recipient) and `500` error bodies, and `campaigns/start` on a campaign with recipients.
