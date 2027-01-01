<div dir="rtl">

# ADR-050 — Delivery Semantics and DLQ

**At-least-once، Retry و Dead Letter Queue**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

پیام ناسازگار یا provider خراب باعث Retry نامحدود و عقب‌ماندگی کل صف شده است.

## 2. Decision Drivers — معیارهای تصمیم

تحمل duplicate و loss، retry budget، ordering، poison message و قابلیت replay.

## 3. Decision — چرا این انتخاب؟

تحویل حداقل یک‌بار برای کار حساس با handler idempotent و retry محدود انتخاب شود. خطای transient از permanent تفکیک و DLQ با evidence و فرآیند redrive کنترل‌شده داشته باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- بازیابی شکست موقت
- محدودسازی poison message و امکان پیگیری

### معایب و هزینه‌ها

- DLQ نیاز به owner و backlog budget دارد
- ترتیب رویدادهای وابسته ممکن است با جدا کردن پیام شکسته شود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| At-most-once | duplicate کمتر | فقدان پیام ممکن است غیرقابل قبول باشد |
| Exactly-once در مرز پشتیبانی‌شده | اثر منطقی یکتا در محدوده قرارداد | مقصد خارجی هنوز به مهار تکرار نیاز دارد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

attempt count، backoff/jitter، max age، correlation ID و دستورالعمل redrive با همان business key ثبت شوند. پیام‌های وابسته یک کلید بدون رفع شکاف ادامه ندهند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| یک payload ناسازگار و قطع Worker در صف مشترک | کارهای سالم پیش بروند، پیام خراب با دلیل و ID ثابت به DLQ برسد و redrive اثر تکراری نسازد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

افزایش سن DLQ، retry storm یا شکاف ordering، نیاز به اصلاح قرارداد/سهمیه و ظرفیت مصرف‌کننده دارد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 04 — Durable Job Execution with Leases and Fencing](../../c4/examples/04-job-scheduler/ADR.md)
- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)
- [System Design 27 — Persistent webhook deliveries and bounded retries](../../system-design/27-webhook-delivery-ADR.md)
- [C4 88 — Durable Notification Delivery with Outbox and Rate Limits](../../c4/examples/88-notification/ADR.md)

## تصمیم‌های مرتبط

[029 — Idempotency Keys and Deduplication](029-idempotency.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
