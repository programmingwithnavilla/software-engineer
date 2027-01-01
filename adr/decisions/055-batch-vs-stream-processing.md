<div dir="rtl">

# ADR-055 — Batch vs Stream Processing

**پردازش Batch یا Stream**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پلتفرم داده و تحلیل
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

داشبورد یا صورتحساب حجیم نیاز به تحلیل دارد اما سرعت به‌روزرسانی، هزینه محاسبه و رویداد دیررس متفاوت‌اند.

## 2. Decision Drivers — معیارهای تصمیم

freshness، event time، حجم، cost و replayability.

## 3. Decision — چرا این انتخاب؟

Batch برای محاسبه روی snapshot ثابت و latency ساعتی/روزانه مناسب است. Stream برای تغییرات نزدیک-real-time با state، watermark و checkpoint ارزیابی شود. Hybrid برای اصلاح دیررس یا گزارش نهایی.

## 4. Consequences — مزایا و معایب

### مزایا

- Batch بازتولید آسان و بهره‌وری تجمعی
- Stream پاسخ نزدیک به زمان واقعی

### معایب و هزینه‌ها

- Batch تأخیر تازگی
- Stream هزینه state، late events و recovery

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Batch-only | سادگی و بازتولید | عدم پاسخ به use case لحظه‌ای |
| Stream-only | تازگی دائمی | پیچیدگی correction و historical rebuild |

## 6. Implementation — نحوه اجرا و کنترل ریسک

تعریف event time، پنجره، watermark، late policy و business key sink را ثابت کنید. raw immutable برای replay و batch validation محفوظ بماند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| رویداد دیررس، ترتیب ورود مختلف و Crash پیش از checkpoint | aggregate مطابق تعریف window شود، اثر منطقی تکراری نداشته باشد و freshness و هزینه برابر workload هدف سنجیده شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر SLA تازگی سهل‌گیرانه است، Batch کوچک‌تر می‌تواند مقرون‌به‌صرفه باشد. اگر late data زیاد است correction policy بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 37 — Checkpointed stream state and idempotent sink](../../c4/examples/37-stream-processing-platform/ADR.md)
- [C4 47 — Versioned snapshot validation as publication gate](../../c4/examples/47-data-quality-gate/ADR.md)
- [C4 56 — Reproducible training runs with independent evaluation gate](../../c4/examples/56-ml-training-evaluation/ADR.md)
- [C4 71 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](../../c4/examples/71-distributed-sql/ADR.md)
- [System Design 20 — Event-time rollups with versioned late corrections](../../system-design/20-event-analytics-dashboard-ADR.md)
- [C4 16 — Versioned Event-time AML Scenarios and Alert Deduplication](../../c4/examples/16-aml-monitoring/ADR.md)
- [C4 78 — بازمحاسبهٔ روز مسافر و ثبت اختلاف نسخه‌ها](../../c4/examples/78-transit-fare-capping/ADR.md)
- [C4 89 — Event-time Location Projection and Idempotent Geofence Alerts](../../c4/examples/89-fleet/ADR.md)

## تصمیم‌های مرتبط

[006 — Event-Driven Architecture](006-event-driven-architecture.md) · [019 — TSDB / Time-Series Database](019-time-series-database.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [056 — Change Data Capture (CDC)](056-change-data-capture.md) · [058 — OLTP vs OLAP / Data Warehouse](058-olap-warehouse.md) · [060 — Data Lake / Lakehouse](060-data-lake-and-lakehouse.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
