<div dir="rtl">

# ADR-069 — Centralized Structured Logging

**لاگ متمرکز و Structured Logging**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

در incident یافتن خطا میان nodeها و ارتباط چند request دشوار است و لاگ محلی با restart ممکن است از دسترس خارج شود.

## 2. Decision Drivers — معیارهای تصمیم

volume، retention، query، privacy، cost و latency ingest.

## 3. Decision — چرا این انتخاب؟

Structured Log با correlation/trace ID و pipeline مستقل برای تجمیع و جست‌وجو انتخاب شود. log عملیاتی از audit قانونی یا مرجع مالی جدا بماند و داده حساس کمینه شود.

## 4. Consequences — مزایا و معایب

### مزایا

- جست‌وجوی مشترک و تشخیص خطا
- همبستگی رخدادها با trace و incident

### معایب و هزینه‌ها

- حجم و هزینه index
- نشت داده حساس و log storm در صورت نبود budget

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| لاگ محلی + rotation | سادگی و هزینه کمتر | تشخیص چندسرویسی و بازیابی دشوار |
| Object Archive خام | retention کم‌هزینه | query عملیاتی کندتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

schema ثابت app/time/level/trace_id و redaction قبل از ارسال تعریف کنید. retention hot/cold و pipeline backpressure و رفتار loss متناسب با حساسیت را مشخص کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع log store و موج 5xx در برنامه | لاگ حساس در خروجی نباشد، مسیر اصلی طبق policy ادامه یا خطا دهد و drop/lag لاگ قابل مشاهده باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

افزایش هزینه ingest و query یا نیاز audit سخت، sampling/retention و مخزن audit append-only جدا را توجیه می‌کند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 26 — Sealed append-only audit with derived search](../../c4/examples/26-multi-tenant-audit-log/ADR.md)
- [C4 45 — Tail sampling partitioned by trace identity](../../c4/examples/45-distributed-tracing/ADR.md)
- [C4 91 — OpenSearch-backed Centralized Log Management](../../c4/examples/91-centralized-logging/ADR.md)
- [System Design 45 — Cardinality-bounded TSDB and burn-rate alerts](../../system-design/45-slo-metrics-and-alerting-ADR.md)

## تصمیم‌های مرتبط

[018 — OpenSearch / Elasticsearch](018-search-engine.md) · [019 — TSDB / Time-Series Database](019-time-series-database.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [070 — Observability, SLI/SLO and Tracing](070-observability-sli-slo-tracing.md) · [084 — Encryption, Sensitive Data and Audit](084-data-encryption-and-privacy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
