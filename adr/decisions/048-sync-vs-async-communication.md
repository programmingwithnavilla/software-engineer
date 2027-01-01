<div dir="rtl">

# ADR-048 — Synchronous vs Asynchronous Communication

**ارتباط هم‌زمان یا غیرهم‌زمان**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

درخواست API برای نتیجه چند وابستگی کند منتظر است و شکست یکی کل پاسخ را مختل می‌کند. برخی عملیات در لحظه نیاز به تصمیم دارند.

## 2. Decision Drivers — معیارهای تصمیم

نیاز فوری پاسخ، زمان پردازش، failure semantics، user experience و consistency.

## 3. Decision — چرا این انتخاب؟

از synchronous برای query و تصمیمی که قبل از ادامه لازم است و از async durable برای کار طولانی، fan-out یا اثر قابل پیگیری استفاده شود. پذیرش job با نتیجه نهایی جدا است.

## 4. Consequences — مزایا و معایب

### مزایا

- مسیر Sync ساده و پاسخ مستقیم
- Async خرابی و ظرفیت مصرف‌کننده را از پذیرش جدا می‌کند

### معایب و هزینه‌ها

- Sync حساس به tail latency و cascading failure
- Async وضعیت PENDING، retry و lag دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| همه Sync با call chain | اجرای ساده در بار کم | latency و failure chain |
| ترکیب async request/reply | بازیابی و decoupling با correlation | کار با status، timeout و callback نیازمند قرارداد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

API در پذیرش کار async با 202 و job ID پاسخ دهد. deadline end-to-end در sync و TTL/receipt در queue تعریف شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| وابستگی پرداخت timeout و اعلان متوقف شود | عملیات حساس بدون تصمیم معتبر موفق گزارش نشود و پذیرش اعلان durable مستقل از Worker ادامه یابد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مصرف‌کننده نیاز به پاسخ سریع دارد، تغییر Sync به Async باید قرارداد تجربه کاربر و نقطه ACK را صریح تغییر دهد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [C4 15 — Durable Loan Workflow with Versioned Decisions](../../c4/examples/15-loan-origination/ADR.md)
- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)
- [System Design 34 — Versioned fraud decisions with bounded synchronous checks](../../system-design/34-real-time-fraud-detection-ADR.md)

## تصمیم‌های مرتبط

[006 — Event-Driven Architecture](006-event-driven-architecture.md) · [041 — REST / HTTP APIs](041-rest-api.md) · [042 — gRPC / Protocol Buffers](042-grpc.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
