<div dir="rtl">

# ADR-047 — RabbitMQ / Work Queue

**انتخاب RabbitMQ و صف کار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کارهایی مانند ارسال اعلان و پردازش فایل نیاز به routing، ack و retry دارند و مصرف‌کننده باید پس از تکمیل کار پیام را تعیین تکلیف کند.

## 2. Decision Drivers — معیارهای تصمیم

routing، durability، acknowledgement، backpressure، توان تحویل و نیاز replay.

## 3. Decision — چرا این انتخاب؟

RabbitMQ برای work queue و routing پیام ارزیابی شود. برای داده حساس publisher confirm و consumer manual ACK پس از اثر معتبر، queue durability و replication متناسب با مدل خرابی طراحی شوند.

### مثال تحلیلی

مثال: Worker ارسال ایمیل پیام را دریافت می‌کند، effect را با delivery_id ثبت و سپس ACK می‌دهد. در Crash پیش از ACK ممکن است پیام بازتحویل شود. Publisher Confirm فقط پذیرش مطابق قرارداد broker را پوشش می‌دهد و موفقیت ارسال ایمیل را اثبات نمی‌کند.

## 4. Consequences — مزایا و معایب

### مزایا

- routing منعطف و مدل task delivery
- کنترل prefetch و retry مناسب Worker

### معایب و هزینه‌ها

- redelivery ممکن است رخ دهد و handler باید idempotent باشد
- نگهداری backlog طولانی و replay تحلیل نیازمند سیاست متفاوت است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Kafka | retention و replay برای چند گروه | پیچیدگی offset و log برای task ساده |
| جدول Job پایدار در DB | عملیات کمتر در حجم کم | polling و lock contention با رشد بار |

## 6. Implementation — نحوه اجرا و کنترل ریسک

به تفاوت تایید publisher و consumer توجه کنید. DLQ، محدودیت retry و backpressure مشخص باشند. برای queue replicated از failure model و quorum مطابق مستندات استفاده شود. [Publisher Confirms](https://www.rabbitmq.com/docs/confirms)

برای queueهای replicated، [RabbitMQ Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) توضیح مربوط به دوام و مدل خرابی را ارائه می‌کند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Consumer پس از اثر بیرونی و پیش از ACK crash کند و broker replica از دست برود | پیام طبق durability contract بازیابی و با همان delivery identity تعیین تکلیف شود و مقصد idempotent اثر واحد داشته باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر replay تاریخی و چند consumer group با retention زیاد ضروری است، log stream مانند Kafka مناسب‌تر می‌شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 18 — Immutable Document Versions and Hash-bound Signing](../../c4/examples/18-digital-signature/ADR.md)
- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)
- [System Design 27 — Persistent webhook deliveries and bounded retries](../../system-design/27-webhook-delivery-ADR.md)

## تصمیم‌های مرتبط

[046 — Apache Kafka / Partitioned Log](046-kafka.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md) · [088 — Job Scheduler and Background Workers](088-job-scheduler.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
