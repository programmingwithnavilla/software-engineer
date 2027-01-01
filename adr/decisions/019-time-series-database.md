<div dir="rtl">

# ADR-019 — TSDB / Time-Series Database

**انتخاب پایگاه سری‌زمانی**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

نمونه‌های Metric و تله‌متری با timestamp زیاد وارد می‌شوند و query اغلب پنجره زمانی و rollup است.

## 2. Decision Drivers — معیارهای تصمیم

ingest rate، active series cardinality، late samples، retention و query range.

## 3. Decision — چرا این انتخاب؟

TSDB شاردشده مناسب query زمان‌محور و فشرده‌سازی الگوهای سری زمانی است. شناسه series، سیاست late sample و retention tier باید مشخص شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- query زمانی و downsample کارآمد
- تفکیک حجم raw از aggregate

### معایب و هزینه‌ها

- cardinality انفجاری و هزینه index
- rollup نامعتبر ممکن است SLI را تحریف کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| PostgreSQL partitioned | SQL و عملیات آشنا | حجم write/scan بسیار زیاد می‌تواند محدود باشد |
| Object Store + Batch Analytics | نگهداری خام کم‌هزینه | latency query و هشدار بالاتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

label whitelist و budget tenant، dedup نمونه به کلید series/time، و rollup با sum/count یا histogram سازگار اجرا کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| label burst و query بازه بلند هم‌زمان با ingest | سهمیه tenant متجاوز اعمال و aggregate با raw تطبیق یابد. p95 query و ACK جداگانه اندازه‌گیری شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

وقتی cardinality یا query طولانی بودجه را می‌شکند، tiered storage، rollup یا اصلاح مدل label بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [C4 11 — Revisioned Event-time Meter Billing](../../c4/examples/11-smart-meter/ADR.md)
- [System Design 29 — Device-keyed telemetry and event-time state](../../system-design/29-iot-telemetry-ADR.md)
- [System Design 45 — Cardinality-bounded TSDB and burn-rate alerts](../../system-design/45-slo-metrics-and-alerting-ADR.md)
- [C4 89 — Event-time Location Projection and Idempotent Geofence Alerts](../../c4/examples/89-fleet/ADR.md)

## تصمیم‌های مرتبط

[016 — Cassandra / Wide-Column Store](016-cassandra.md) · [018 — OpenSearch / Elasticsearch](018-search-engine.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [055 — Batch vs Stream Processing](055-batch-vs-stream-processing.md) · [070 — Observability, SLI/SLO and Tracing](070-observability-sli-slo-tracing.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
