<div dir="rtl">

# ADR-046 — Apache Kafka / Partitioned Log

**انتخاب Kafka برای رویداد و Stream**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

رویداد حجم بالا باید برای چند مصرف‌کننده مستقل با ترتیب per-key، retention و replay قابل استفاده باشد.

## 2. Decision Drivers — معیارهای تصمیم

throughput، partition ordering، consumer lag، schema، دوام ACK و هزینه retention.

## 3. Decision — چرا این انتخاب؟

Kafka برای stream پایدار partitioned با consumer groups مستقل مناسب است. ترتیب در هر partition است و تضمین exactly-once فقط در مرزهای پشتیبانی‌شده قرارداد جریان اعتبار دارد. اثر API بیرونی به idempotency/تراکنش مقصد نیاز دارد.

### مثال تحلیلی

مثال فرضی: ۱۰۰ هزار event/s با payload میانگین ۱ KB تقریباً ۱۰۰ MB/s ورودی خام و در بار ثابت ۸٫۶۴ TB/day تولید می‌کند. با replication سه‌نسخه‌ای، حجم نوشتن منطقی شامل نسخه‌ها حدود ۳۰۰ MB/s پیش از سربار است. Retention، compression و مصرف گروه‌ها جدا محاسبه شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- replay و fan-out منطقی گروه مصرف‌کننده
- throughput مناسب با partition و batching

### معایب و هزینه‌ها

- operation و rebalance و نگهداری log پیچیده
- کلید داغ و ordering cross-partition محدود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| RabbitMQ | مناسب routing و task queue | replay تاریخی و log طولانی هدف متفاوتی دارد |
| HTTP/Webhook | مسیر ساده و ارتباط مستقیم | coupling زمانی و نبود buffer مشترک |

## 6. Implementation — نحوه اجرا و کنترل ریسک

partition key، producer ack config و replication، retention و contract version را از نیاز خرابی استخراج کنید. consumer offset پس از اثر معتبر و با dedup ثبت شود. [Kafka Design](https://kafka.apache.org/11/design/design/)

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| پردازش event موفق و commit offset گم شود سپس rebalance رخ دهد | replay business effect جدید ایجاد نکند و lag بعد از بازیابی به سطح هدف برسد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر فقط چند task ساده با صف کوتاه دارید، هزینه Kafka را با queue دیگر مقایسه کنید. رشد partition بدون تغییر hot key مشکل ordering را حل نمی‌کند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 10 — Replayable CDC with Versioned Schema](../../c4/examples/10-cdc-pipeline/ADR.md)
- [C4 37 — Checkpointed stream state and idempotent sink](../../c4/examples/37-stream-processing-platform/ADR.md)
- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 45 — Tail sampling partitioned by trace identity](../../c4/examples/45-distributed-tracing/ADR.md)
- [System Design 20 — Event-time rollups with versioned late corrections](../../system-design/20-event-analytics-dashboard-ADR.md)
- [System Design 30 — Source-offset CDC with versioned sink writes](../../system-design/30-cdc-data-pipeline-ADR.md)
- [C4 88 — Durable Notification Delivery with Outbox and Rate Limits](../../c4/examples/88-notification/ADR.md)

## تصمیم‌های مرتبط

[006 — Event-Driven Architecture](006-event-driven-architecture.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [053 — Schema Registry and Compatibility](053-schema-registry.md) · [055 — Batch vs Stream Processing](055-batch-vs-stream-processing.md) · [056 — Change Data Capture (CDC)](056-change-data-capture.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
