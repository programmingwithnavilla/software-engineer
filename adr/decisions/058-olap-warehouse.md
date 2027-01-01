<div dir="rtl">

# ADR-058 — OLTP vs OLAP / Data Warehouse

**انتخاب دیتابیس تحلیلی و OLAP**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پلتفرم داده و تحلیل
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

گزارش روی میلیاردها ردیف باعث scan سنگین و contention در DB عملیاتی شده است.

## 2. Decision Drivers — معیارهای تصمیم

الگوی read/write، scan/aggregation، freshness، query concurrency و هزینه storage.

## 3. Decision — چرا این انتخاب؟

برای queryهای تحلیلی حجیم، columnar warehouse/OLAP مستقل مانند ClickHouse یا سرویس مدیریت‌شده ارزیابی شود. ingest نسخه‌دار و مرز freshness projection روشن باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- aggregation و scan ستونی مناسب workload تحلیلی
- جدایی بار تحلیل از OLTP حساس

### معایب و هزینه‌ها

- lag و دو مدل داده
- هزینه pipeline و تکامل Schema

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| SQL OLTP با index/materialized view | سادگی در حجم کم | scan بزرگ latency عملیاتی را تحت فشار می‌گذارد |
| Object Store + Query Engine | ذخیره ارزان و query انعطاف‌پذیر | latency و partition layout وابسته به workload |

## 6. Implementation — نحوه اجرا و کنترل ریسک

مدل fact/dimension، partition key، rollup و source-of-truth تعیین شود. late event و revision گزارش را قابل trace نگه دارید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| گزارش سنگین هم‌زمان با write OLTP و ورود داده دیررس | latency OLTP در بودجه بماند، aggregate OLAP پس از catch-up با محاسبه مرجع برابر شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر گزارش محدود است یا تازگی قوی نیاز دارد، view SQL یا read replica ممکن است مناسب‌تر باشد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 26 — Sealed append-only audit with derived search](../../c4/examples/26-multi-tenant-audit-log/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [C4 71 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](../../c4/examples/71-distributed-sql/ADR.md)
- [C4 74 — بازمحاسبهٔ سهم کاربر و انتشار گزارش نسخه‌دار](../../c4/examples/74-experiment-attribution/ADR.md)
- [System Design 20 — Event-time rollups with versioned late corrections](../../system-design/20-event-analytics-dashboard-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [019 — TSDB / Time-Series Database](019-time-series-database.md) · [020 — Graph Database](020-graph-database.md) · [055 — Batch vs Stream Processing](055-batch-vs-stream-processing.md) · [056 — Change Data Capture (CDC)](056-change-data-capture.md) · [060 — Data Lake / Lakehouse](060-data-lake-and-lakehouse.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
