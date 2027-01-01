<div dir="rtl">

# ADR-051 — Webhooks and Callback Delivery

**انتخاب Webhook و Callback**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

شریک بیرونی نیاز دارد از تغییر وضعیت پرداخت یا سفارش مطلع شود و polling زیاد منابع را مصرف می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

پذیرش مقصد، Authentication/Signature، retry، delivery ID و محدودیت egress.

## 3. Decision — چرا این انتخاب؟

Webhook برای اعلان تغییر بیرونی با delivery پایدار، امضای بدنه و timestamp و قرارداد retry انتخاب شود. پذیرش callback به احراز هویت و تطبیق state وابسته است.

## 4. Consequences — مزایا و معایب

### مزایا

- اطلاع‌رسانی بدون polling مداوم
- استقلال سرویس‌ها و latency مناسب در حالت سالم

### معایب و هزینه‌ها

- endpoint ممکن است در دسترس نباشد
- duplicate، timeout و تغییر URL نیازمند کنترل

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Polling API | ساده برای client و recoverable | تأخیر و ترافیک تکراری |
| Message broker مشترک | durable stream و replay | برای شریک خارج سازمان نیاز به قرارداد عملیاتی مشترک |

## 6. Implementation — نحوه اجرا و کنترل ریسک

delivery_id ثابت، HMAC/کلید، محدودیت مقصد خروجی، backoff و receipt ثبت شوند. در صورت timeout مقصد باید با ID dedup/lookup کند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| مقصد پاسخ 2xx را پس از اثر گم کند یا URL خصوصی نامعتبر ثبت شود | Retry با همان delivery_id بدون اثر تکراری در مقصد سازگار، و مقصد غیرمجاز پیش از egress رد شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر partner توان endpoint دائمی ندارد، polling با cursor/status API یا queue مدیریت‌شده مناسب‌تر است.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [System Design 27 — Persistent webhook deliveries and bounded retries](../../system-design/27-webhook-delivery-ADR.md)
- [System Design 32 — Persistent payment attempts with UNKNOWN reconciliation](../../system-design/32-payment-orchestration-ADR.md)

## تصمیم‌های مرتبط

[029 — Idempotency Keys and Deduplication](029-idempotency.md) · [044 — API Gateway](044-api-gateway.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [080 — OAuth 2.0, OpenID Connect and Session](080-oauth-oidc-session.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
