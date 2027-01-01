<div dir="rtl">

# ADR-062 — Timeout, Retry and Deadline Budget

**Timeout، Retry، Backoff و Jitter**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

عدم پاسخ سرویس بیرونی requestها را معلق کرده و Retry هم‌زمان از چند لایه فشار مضاعف می‌سازد.

## 2. Decision Drivers — معیارهای تصمیم

end-to-end deadline، cost عملیات، idempotency، retry amplification و transient failure.

## 3. Decision — چرا این انتخاب؟

برای هر call deadline محدود تعیین و budget باقی‌مانده را به dependency منتقل کنید. Retry فقط خطای قابل تکرار و عملیات idempotent یا دارای reference پایدار، با backoff/jitter و سقف تلاش انجام شود.

### مثال تحلیلی

مثال: بودجه endpoint برابر ۵۰۰ ms است. اگر اعتبارسنجی و DB تاکنون ۱۵۰ ms مصرف کرده‌اند، برای downstream و ارسال پاسخ کمتر از ۳۵۰ ms باقی می‌ماند. Retry ثابت ۳ بار با timeout ۲۰۰ ms امکان رعایت این budget را ندارد.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش hang و بازیابی خطای موقت
- کنترل retry storm و حفاظت ظرفیت

### معایب و هزینه‌ها

- timeout می‌تواند نتیجه خارجی نامعلوم ایجاد کند
- retry و wait latency و هزینه اضافی دارند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| عدم Retry خودکار | کمترین بار اضافه | خطای موقت بیشتر به کاربر منتقل می‌شود |
| Retry نامحدود | تلاش بیشتر برای موفقیت | خطر storm و duplicate effect |

## 6. Implementation — نحوه اجرا و کنترل ریسک

timeout زیر سقف کل request باشد. مالک Retry را یک لایه مشخص و 429/Retry-After و circuit breaker را در policy لحاظ کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| PSP اثر را انجام دهد اما پاسخ پس از deadline برسد | عملیات UNKNOWN به استعلام همان شناسه برود؛ retry با کلید جدید انجام نشود و فشار کل از retry budget عبور نکند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

ریسک duplicate، افزایش tail latency و retry amplification نشان می‌دهد timeout و idempotency contract باید اصلاح شوند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [C4 31 — Quorum leases and resource-side fencing](../../c4/examples/31-distributed-lock-coordination/ADR.md)
- [C4 57 — Deadline-driven parallel bidding with atomic budget holds](../../c4/examples/57-programmatic-ad-auction/ADR.md)
- [System Design 27 — Persistent webhook deliveries and bounded retries](../../system-design/27-webhook-delivery-ADR.md)

## تصمیم‌های مرتبط

[029 — Idempotency Keys and Deduplication](029-idempotency.md) · [038 — Distributed Rate Limiting](038-rate-limiting.md) · [044 — API Gateway](044-api-gateway.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [063 — Circuit Breaker](063-circuit-breaker.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
