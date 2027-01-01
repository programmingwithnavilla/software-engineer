<div dir="rtl">

# ADR-007 — CQRS

**تفکیک مدل خواندن و نوشتن (CQRS)**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

مدل تراکنشی برای گزارش و فیلتر پیچیده بار زیادی تحمل می‌کند و latency نوشتن را مختل می‌سازد.

## 2. Decision Drivers — معیارهای تصمیم

نسبت خواندن به نوشتن، تازگی، query shape و هزینه projection.

## 3. Decision — چرا این انتخاب؟

Commandها در مدل authoritative قواعد را اجرا کنند و read model مشتق برای الگوی query بهینه شود. مصرف‌کننده رویداد و قابلیت rebuild تعریف شود.

## 4. Consequences — مزایا و معایب

### مزایا

- خواندن سریع‌تر و scaling مستقل
- مدل نوشتن و invariant ساده‌تر

### معایب و هزینه‌ها

- lag و احتمال stale read
- هزینه rebuild، ذخیره مضاعف و دو مدل داده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| یک مدل SQL با index مناسب | سادگی و تازگی | در بار گزارش سنگین ممکن است گلوگاه شود |
| Read Replica | تفکیک بار query با schema مشترک | lag و محدودیت تغییر مدل خواندن |

## 6. Implementation — نحوه اجرا و کنترل ریسک

رویداد commit با نسخه ثبت شود و projection با version guard اعمال شود. برای عملیات حساس read-your-writes را با version token یا query authoritative تأمین کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Crash بعد از commit و قبل از update projection | نوشته پذیرفته گم نشود و replay مدل خواندن دقیقاً به وضعیت مرجع برسد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

با queryهای کم و بدون رشد بار، projection جدا را توجیه نکنید. freshness نقض‌شده نیازمند تغییر قرارداد است.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 09 — Versioned Search Projection and Blue-Green Reindexing](../../c4/examples/09-search-index/ADR.md)
- [C4 26 — Sealed append-only audit with derived search](../../c4/examples/26-multi-tenant-audit-log/ADR.md)
- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [System Design 28 — Replayable scoring log and sorted-set read view](../../system-design/28-real-time-leaderboard-ADR.md)
- [System Design 07 — Unique votes and idempotent count projection](../../system-design/07-poll-and-voting-ADR.md)
- [System Design 13 — Versioned review changes and reversible rating aggregation](../../system-design/13-reviews-and-ratings-ADR.md)

## تصمیم‌های مرتبط

[006 — Event-Driven Architecture](006-event-driven-architecture.md) · [008 — Event Sourcing](008-event-sourcing.md) · [018 — OpenSearch / Elasticsearch](018-search-engine.md) · [031 — Cache-Aside and Caching](031-cache-aside.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
