# حقول الرد لكل endpoint

[English](api-responses.md) · [مرجع الـAPI](api-reference.md) · [الأخطاء](errors-ar.md)

كل نداء بيرجع بنفس المظروف:

```json
{"success": true, "message": "…", "response": { … }}
```

`success` هو الحقل الوحيد اللي تتحكم بيه في المسار. `message` جملة للبشر وممكن صياغتها تتغير في أي وقت. كل اللي يخص النداء جوه `response`، والصفحة دي بتفصّل اللي جواه لكل endpoint.

كل الأمثلة تحت اتسجلت بتاريخ 29 ديسمبر 2026 من حساب حقيقي على `https://whats360.live/api/v1`. المعرّفات والأرقام ونصوص الرسايل شكلها حقيقي والقيم متبدلة بأمثلة. الـendpoints المكتوب عنها «متسجلش» لسه مفيش مثال موثق ليها.

## إرسال رسالة

`GET /send-text` و`/send-image` و`/send-video` و`/send-audio` و`/send-doc` — الخمسة بيرجعوا نفس الشكل.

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

| الحقل | النوع | المعنى |
|---|---|---|
| `response.id` | string | معرّف الرسالة عند واتساب. استخدمه لمطابقة حدث الويب هوك بالإرسال اللي سببه. |
| `response.chat_jid` | string | المحادثة اللي الرسالة نزلت فيها: `<number>@s.whatsapp.net` أو `@lid` أو جروب `@g.us`. |
| `response.sender_jid` | string | JID الجهاز نفسه. اللاحقة `:1` معناها جلسة الجهاز. |
| `response.sender_name` | string | اسم بروفايل واتساب للجهاز المرسل. |
| `response.content` | string | النص اللي اتبعت (أو الكابشن في الوسائط). |
| `response.type` | string | `text` في `/send-text`. باقي الـendpoints بترجع نوع الوسيط؛ القيمة بالظبط لكل نوع لسه متأكدش منها هنا. |
| `response.timestamp` | string | ISO 8601 بتوقيت UTC، مثل `2026-12-29T05:29:19Z`. مش رقم Unix. |
| `response.is_from_me` | boolean | `true` في كل اللي بيتبعت من الـAPI. |
| `response.is_group` | boolean | `true` لو المحادثة جروب. |
| `response.media_available` | boolean | `true` لو الرسالة فيها وسائط. |
| `response.is_forwarded` و`is_read` و`is_starred` و`is_edited` | boolean | أعلام الرسالة وقت الإرسال. |
| `response.sent_by_staff` | string | مين بعت. `api:v1` لأي نداء على الـAPI. |

### وضع الاختبار (sandbox)

ضيف `&sandbox=true` لأي إرسال عشان تختبر الطلب من غير ما تبعت حاجة:

```json
{
  "message": "Sandbox mode — message NOT actually sent",
  "response": {"id": "sandbox_1798522144145859766", "timestamp": 1798522144},
  "sandbox": true,
  "success": true
}
```

في وضع الاختبار `response` أصغر: `id` بيبدأ بـ`sandbox_` ومش بيطابق حاجة، و`timestamp` رقم Unix مش نص ISO. ومتعتبرش رد الاختبار دليل إن الجهاز أو الرقم شغال: بيرجع `success: true` حتى لو `instance_id` مش موجود أصلًا.

## الأجهزة

### `GET /instances` — قائمة الأجهزة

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

| الحقل | النوع | المعنى |
|---|---|---|
| `count` | number | عدد الأجهزة في الحساب. |
| `instances[].id` | string | معرّف الجهاز، وهو نفسه `instance_id` اللي كل نداء تاني محتاجه. |
| `instances[].name` | string | الاسم اللي انت مسميه للجهاز. |
| `instances[].channel` | string | `whatsapp` حاليًا. |
| `instances[].status` | string | `connected` أو `disconnected` أو `qr_pending`. |
| `instances[].phone` | string | الرقم المرتبط بصيغة دولية من غير `+`. |
| `instances[].auto_connect` | boolean | هل الجهاز بيعيد الاتصال لوحده. |
| `instances[].created_at` | number | ثواني Unix. |
| `instances[].unread_chats` و`unread_msgs` | number | عدادات غير المقروء للجهاز. |

### `GET /instances/status` — جهاز واحد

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

`connected` لوحدها مش كفاية. الجهاز اللي مستني مسح QR بيرد:

```json
{"connected": true, "id": "docscheck02", "logged_in": false, "name": "DocsCheck2", "phone": "", "push_name": "", "status": "qr_pending", "success": true}
```

افحص `logged_in: true` **و** `status: "connected"` قبل الإرسال. و`push_name` اسم بروفايل واتساب وبيكون فاضي لحد ما الجهاز يتربط.

### `GET /instances/qr` — كود الربط

```json
{"qr": null, "status": "connected", "success": true}
```

`qr` بيكون `null` والجهاز متصل. وكمان بيكون `null` لجهاز لسه متعمل ومتصلش:

```json
{"qr": null, "status": "disconnected", "success": true}
```

نادي `/instances/connect` الأول، وبعدين اسأل `/instances/qr` لحد ما يرجع كود. و`qr-page` بتفتح نفس الكود كصفحة تتسكان.

### `GET /instances/create` — إضافة جهاز

```json
{"instance": {"id": "docscheck01", "name": "DocsCheck", "status": "disconnected"}, "success": true}
```

الجهاز الجديد بيبدأ `disconnected` ومحتاج `/instances/connect` ومسح QR قبل ما يبعت.

### `GET /instances/delete` — حذف جهاز

```json
{"message": "Instance deleted", "success": true}
```

### `GET /instances/connect` — بدء جلسة

```json
{"phone": "", "qr": "", "status": "qr_pending", "success": true}
```

الجهاز بيروح لـ`qr_pending`. و`qr` ممكن يرجع فاضي في النداء ده؛ اسأل `/instances/qr` على الكود اللي يتسكان.

### `GET /instances/disconnect` — إنهاء جلسة

```json
{"message": "Instance disconnected", "success": true}
```

## الحملات

### `GET /campaigns` — حملات جهاز واحد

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

كائن الحملة هو نفسه في كل مكان بيظهر فيه (القائمة، الإنشاء، الحالة). ملاحظات الحقول:

| الحقل | النوع | المعنى |
|---|---|---|
| `id` | string | معرّف الحملة لكل نداء بعد كده. |
| `status` | string | `draft` للحملة الجديدة. ونداءات التحكم بترجع `paused` و`stopped` و`completed`. |
| `total` و`sent` و`failed` و`skipped` | number | عدادات المستلمين، مش الرسايل. |
| `daily_limit` | number | الحد اليومي. الافتراضي 500. |
| `min_delay_ms` و`max_delay_ms` | number | الفاصل بين رسالتين بالمللي ثانية. الافتراضي 3000 و7000. |
| `batch_size` | number | عدد الرسايل في الدفعة. الافتراضي 20. |
| `batch_pause_min` و`batch_pause_max` | number | الراحة بين الدفعات **بالثواني** رغم اسم الحقل. الافتراضي 120 و300. |
| `send_hour_start` و`send_hour_end` | number | نافذة الإرسال من 0 لـ23. الافتراضي 8–22. |
| `rate_limit_global` و`rate_limit_per_device` | number | رسايل في الدقيقة للحملة كلها وللجهاز. الافتراضي 15 و10. |
| `save_to_inbox` | boolean | هل رسايل الحملة تظهر في الصندوق المشترك. |
| `campaign_type` | string | `promotional` أو `transactional`. |
| `content_variants` و`variables` و`exclusions` و`instance_ids` | string | JSON مخزّن كنص. فكّه قبل الاستخدام. |
| `created_at` و`started_at` و`completed_at` و`scheduled_at` | number | ثواني Unix. القيمة `0` معناها لسه محصلش. |
| `timezone` | string | إزاحة نافذة الإرسال، مثل `+00:00`. |
| `error` | string | آخر خطأ على مستوى الحملة، فاضي لو مفيش. |

### `POST /campaigns/create` — إنشاء

```json
{"campaign": { …نفس الكائن فوق… }, "success": true}
```

المطلوب بس `name` و`message_content`. أي حقل تاني بيرجع للافتراضي اللي في الجدول.

### `POST /campaigns/recipients` — إضافة مستلمين

```json
{"added": 1, "success": true}
```

`added` هو عدد المستلمين اللي النداء قبلهم. جسم الطلب بياخد `{"recipients":[{"phone":"…","name":"…"}]}`؛ التفاصيل في [campaigns.md](campaigns.md). أقصى عدد مستلمين في النداء الواحد لسه غير موثق.

### `GET /campaigns/status` — عدادات حملة واحدة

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

نسخة أصغر من نفس كائن الحملة: عدادات وتوقيتات. اسأله وانت بتتابع حملة شغالة.

### `POST /campaigns/start` و`/pause` و`/resume` و`/stop` و`/delete`

```json
{"message": "Campaign paused", "success": true}
{"message": "No pending recipients — campaign completed", "pending": 0, "success": true}
{"message": "Campaign stopped", "success": true}
{"message": "Campaign deleted", "success": true}
```

`resume` بيضيف `pending` لما يكون فيه حاجة يقولها. `start` مجرّبناهوش على حملة فيها مستلمين في الصفحة دي، لأن بدء الحملة بيبعت رسايل حقيقية؛ وعلى حملة مش قابلة للبدء بيرد `400 {"error":"Campaign must be in draft, paused, or scheduled state","success":false}`.

## اللي لسه ناقص

- `campaigns/start` على حملة فيها مستلمين.
- أقصى عدد مستلمين في نداء `campaigns/recipients`.
