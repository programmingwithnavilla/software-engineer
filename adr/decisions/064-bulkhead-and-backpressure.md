<div dir="rtl">

# ADR-064 — Bulkhead, Backpressure and Bounded Queues

**جداسازی منابع و Backpressure**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

tenant یا provider کند تمام thread pool، memory یا صف را اشغال و سایر workloadها را مختل می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

capacity budget، fairness، queue age، admission control و latency.

## 3. Decision — چرا این انتخاب؟

برای وابستگی/channel/tenant سقف concurrency و صف محدود و در مرز پذیرش backpressure اعمال شود. اولویت و رفتار رد یا تعویق با قرارداد هر workload روشن باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- محدودسازی خرابی و tenant isolation
- کنترل queue و جلوگیری از memory runaway

### معایب و هزینه‌ها

- ظرفیت رزرو شده شاید کمتر استفاده شود
- رد یا delay نیاز به سیاست fairness دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Thread pool و queue مشترک | ساده و مصرف حداکثری ظرفیت | گلوگاه مشترک و head-of-line blocking |
| Auto Scaling تنها | افزایش ظرفیت محاسبه | کندی downstream یا resource سقف‌دار را حل نمی‌کند |

## 6. Implementation — نحوه اجرا و کنترل ریسک

budget هر pool، حداکثر queue/age و admission status تعریف کنید. telemetry saturation و load shedding در مسیر مناسب فعال شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| یک provider کند شود در حالیکه سایر کانال‌ها بار طبیعی دارند | queue آن در سقف محدود و سایر کانال‌ها در SLO بمانند؛ پیام پذیرفته‌شده durable از دست نرود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تخصیص ثابت باعث idle زیاد یا نابرابری می‌شود، quota پویا و priority policy بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [C4 37 — Checkpointed stream state and idempotent sink](../../c4/examples/37-stream-processing-platform/ADR.md)
- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [C4 57 — Deadline-driven parallel bidding with atomic budget holds](../../c4/examples/57-programmatic-ad-auction/ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)

## تصمیم‌های مرتبط

[038 — Distributed Rate Limiting](038-rate-limiting.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md) · [063 — Circuit Breaker](063-circuit-breaker.md) · [072 — Kubernetes vs Simpler Orchestration](072-kubernetes-or-alternatives.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
