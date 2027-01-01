<div dir="rtl">

# ADR-070 — Observability, SLI/SLO and Tracing

**Observability، Tracing و SLI/SLO**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

میانگین latency سالم به نظر می‌رسد ولی کاربران tail latency و failure زنجیره سرویس را تجربه می‌کنند.

## 2. Decision Drivers — معیارهای تصمیم

SLI تجربه کاربر، SLO window، error budget، trace coverage، cardinality و cost.

## 3. Decision — چرا این انتخاب؟

Metric برای روند و alert، Log برای رخداد و Trace برای مشاهده زنجیره درخواست و بررسی علت در مسیر توزیع‌شده استفاده شود. SLO بر outcome و denominator واقعی کاربران محاسبه و alert با burn rate و window معتبر طراحی شود.

### مثال تحلیلی

مثال فرضی: SLO برابر ۹۹٫۹٪ درخواست موفق بر مبنای یک پنجره ۳۰روزه با ۱ میلیون درخواست معتبر، بودجه ۱۰۰۰ درخواست ناموفق دارد. تعریف درخواست معتبر و خطای کاربر باید در denominator روشن باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- تشخیص دقیق bottleneck و failure در مسیر request
- معیار objective برای rollout و incident response

### معایب و هزینه‌ها

- هزینه ingest و trace state
- sampling، high cardinality و alert fatigue

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| فقط زیرساخت CPU/RAM | ساده و ارزان | تجربه واقعی کاربر و dependency نامعلوم |
| لاگ همه درخواست‌ها بدون metric | جزئیات فراوان | هزینه زیاد و alert aggregation دشوار |

## 6. Implementation — نحوه اجرا و کنترل ریسک

SLI موفقیت و latency را از مرز API و dependency جدا کنید. correlation ID، label budget، retention و sampling policy و error budget ثبت شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| خطای کوچک پایدار و p99 کند در یک dependency | burn rate و alert مناسب incident را نشان دهند و trace علت را بدون افشای راز قابل ردیابی کند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر signal به resolution نمی‌انجامد یا هزینه cardinality بالا است، instrumentation و SLO بر جریان کسب‌وکار بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 36 — Durable incident deduplication and escalation](../../c4/examples/36-incident-management-platform/ADR.md)
- [C4 45 — Tail sampling partitioned by trace identity](../../c4/examples/45-distributed-tracing/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [System Design 45 — Cardinality-bounded TSDB and burn-rate alerts](../../system-design/45-slo-metrics-and-alerting-ADR.md)

## تصمیم‌های مرتبط

[019 — TSDB / Time-Series Database](019-time-series-database.md) · [063 — Circuit Breaker](063-circuit-breaker.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [068 — Disaster Recovery and RPO/RTO](068-disaster-recovery.md) · [069 — Centralized Structured Logging](069-centralized-logging.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
