<div dir="rtl">

# ADR-063 — Circuit Breaker

**انتخاب Circuit Breaker و Health Gate**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

وابستگی دچار خطا یا کندی شده و هر تلاش جدید منابع worker و صف را اشغال می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

خطا/latency window، blast radius، زمان recovery probe و fallback quality.

## 3. Decision — چرا این انتخاب؟

Circuit Breaker در سطح dependency یا route مناسب با حالت closed/open/half-open و probe محدود اعمال شود. fallback فقط برای داده مجاز stale یا نتیجه خطای صریح استفاده گردد.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش cascading failure و load خراب
- آزمایش بازیابی کنترل‌شده

### معایب و هزینه‌ها

- false open و رد درخواست مجاز
- threshold، health و state چند replica پیچیده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Timeout و Retry تنها | ساده‌تر | در وابستگی خراب فشار تلاش می‌ماند |
| Queue async | جدا شدن شکست زمانی | مناسب همه queryهای هم‌زمان نیست |

## 6. Implementation — نحوه اجرا و کنترل ریسک

failure rate، latency threshold، minimum sample و open duration را از SLO/workload تنظیم کنید. probe half-open محدود و fallback scope معتبر باشد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| وابستگی ۵xx و کند شود و سپس بهبود یابد | پس از threshold درخواست تازه محدود؛ probe کنترل‌شده و بازگشت تدریجی بدون storm، موفقیت کاذب داده نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر circuit مرتب oscillate یا false open می‌دهد، threshold و مدل scope dependency با telemetry بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)
- [System Design 32 — Persistent payment attempts with UNKNOWN reconciliation](../../system-design/32-payment-orchestration-ADR.md)

## تصمیم‌های مرتبط

[038 — Distributed Rate Limiting](038-rate-limiting.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [069 — Centralized Structured Logging](069-centralized-logging.md) · [070 — Observability, SLI/SLO and Tracing](070-observability-sli-slo-tracing.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
