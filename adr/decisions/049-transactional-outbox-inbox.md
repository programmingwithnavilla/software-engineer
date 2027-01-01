<div dir="rtl">

# ADR-049 — Transactional Outbox / Inbox

**Outbox و Inbox تراکنشی**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

نوشتن DB موفق و publish پیام ناموفق می‌شود یا consumer پیام تکراری دریافت می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

atomicity تغییر و intent انتشار، delivery semantics، replay و dedup.

## 3. Decision — چرا این انتخاب؟

Business state و Outbox را در یک تراکنش محلی ثبت کنید. Relay بر اساس retry و receipt پیام را ارسال کند. Consumer با Inbox یا business key و اثر محلی در مرز سازگار dedup شود.

## 4. Consequences — مزایا و معایب

### مزایا

- جلوگیری از شکاف ثبت DB و publish
- پذیرش replay و audit شناسه event

### معایب و هزینه‌ها

- هزینه جدول Outbox/Inbox و Relay
- تحویل می‌تواند تکراری و مصرف‌کننده دچار lag شود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Dual Write مستقیم DB و Broker | پیاده‌سازی کوتاه | خرابی میان دو write وضعیت واگرا ایجاد می‌کند |
| CDC از DB Log | انتشار تغییر بدون dispatcher صریح | معنای event و schema evolution باید تعریف شوند |

## 6. Implementation — نحوه اجرا و کنترل ریسک

event_id ثابت، payload version، وضعیت publish، backoff و retention تعریف شوند. جدول Outbox پس از publish هنوز برای dedup/trace طبق سیاست حفظ شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Crash بعد از commit Outbox یا بعد از broker confirm پیش از mark منتشرشده | event از دست نرود و replay با همان ID تنها یک اثر منطقی در consumer سازگار داشته باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر payload یا بار Relay DB را اشباع کند، partition/CDC Outbox بررسی شود. Inbox بدون commit اتمیک اثر کافی نیست.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 04 — Durable Job Execution with Leases and Fencing](../../c4/examples/04-job-scheduler/ADR.md)
- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 21 — Durable dispute lifecycle and idempotent adjustments](../../c4/examples/21-chargeback-dispute-management/ADR.md)
- [C4 26 — Sealed append-only audit with derived search](../../c4/examples/26-multi-tenant-audit-log/ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)
- [System Design 33 — Durable interbank transfer with stable network reference](../../system-design/33-interbank-transfer-network-ADR.md)
- [C4 69 — Per-item durable returns workflow with inspection-controlled effects](../../c4/examples/69-reverse-logistics-returns/ADR.md)
- [System Design 13 — Versioned review changes and reversible rating aggregation](../../system-design/13-reviews-and-ratings-ADR.md)

## تصمیم‌های مرتبط

[006 — Event-Driven Architecture](006-event-driven-architecture.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [030 — Saga: Orchestration vs Choreography](030-saga-orchestration-choreography.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
