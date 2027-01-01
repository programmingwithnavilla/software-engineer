<div dir="rtl">

# ADR-006 — Event-Driven Architecture

**معماری رویدادمحور**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

ثبت سفارش باید گزارش، اعلان و تحلیل را فعال کند اما وابستگی هم‌زمان به همه مصرف‌کننده‌ها پاسخ را کند می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

تأخیر پاسخ، fan-out، replay، مالکیت event و سازگاری نهایی.

## 3. Decision — چرا این انتخاب؟

رویداد business پس از تغییر معتبر و با contract نسخه‌دار منتشر شود. مصرف‌کننده‌ها مستقل، idempotent و دارای observable lag باشند.

## 4. Consequences — مزایا و معایب

### مزایا

- جدا شدن cadence و خرابی مصرف‌کننده
- امکان افزودن projection و پردازش غیرهم‌زمان

### معایب و هزینه‌ها

- سازگاری نهایی و ترتیب محدود
- ردیابی علت/اثر و schema evolution دشوارتر

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| فراخوانی مستقیم API | پاسخ فوری و جریان ساده | coupling زمانی و fan-out هم‌زمان |
| Polling منبع | بدون broker و ساده در بار کم | تأخیر و بار اضافی و کشف حذف دشوار |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Event ID، aggregate ID/version، occurred_at و correlation ID را ثبت کنید. برای حفظ اثر commit از Outbox و replay سیاست‌دار استفاده شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Consumer در زمان تولید event قطع و سپس reconnect شود | پذیرش عملیات منبع ادامه داشته باشد و projection پس از catch-up بدون اثر جدید همگرا شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مصرف‌کننده نیازمند پاسخ فوری authoritative است، آن بخش از قرارداد به مسیر هم‌زمان یا خواندن معتبر تبدیل شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 10 — Replayable CDC with Versioned Schema](../../c4/examples/10-cdc-pipeline/ADR.md)
- [C4 37 — Checkpointed stream state and idempotent sink](../../c4/examples/37-stream-processing-platform/ADR.md)
- [System Design 20 — Event-time rollups with versioned late corrections](../../system-design/20-event-analytics-dashboard-ADR.md)
- [C4 16 — Versioned Event-time AML Scenarios and Alert Deduplication](../../c4/examples/16-aml-monitoring/ADR.md)

## تصمیم‌های مرتبط

[003 — Microservices Architecture](003-microservices.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [053 — Schema Registry and Compatibility](053-schema-registry.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
