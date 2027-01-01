<div dir="rtl">

# ADR-029 — Idempotency Keys and Deduplication

**Idempotency و جلوگیری از اثر تکراری**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

پاسخ ایجاد سفارش یا پرداخت در شبکه گم می‌شود و کلاینت یا Worker Retry انجام می‌دهد.

## 2. Decision Drivers — معیارهای تصمیم

مرز اثر، scope کلید، hash محتوا، retention و نتیجه نامعلوم.

## 3. Decision — چرا این انتخاب؟

برای هر عملیات منطقی شناسه پایدار و payload hash ذخیره کنید. بررسی کلید و commit اثر در همان مرز authoritative اتمیک باشند. Retry با payload یکسان همان نتیجه منطقی و متفاوت conflict بگیرد.

### مثال تحلیلی

مثال: `POST /payments` با `Idempotency-Key=K1` برای مبلغ ۱۰۰ ثبت شده است. Retry با K1 و ۱۰۰ باید همان `payment_id` را برگرداند. K1 با مبلغ ۲۰۰ conflict است. receipt provider باید مستقل از HTTP موفق بودن پیگیری شود.

## 4. Consequences — مزایا و معایب

### مزایا

- Retry و replay امن
- کاهش اثر مالی، پیام و سفارش تکراری

### معایب و هزینه‌ها

- ذخیره state و پنجره dedup
- پشتیبانی مقصد خارجی برای تضمین اثر لازم است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| بدون Retry اتوماتیک | احتمال اثر تکراری کمتر | نتیجه نامعلوم و UX ضعیف |
| Dedup در Broker | کنترل پیام‌های مشخص | اثر DB یا API مقصد لزوماً یک‌بار نیست |

## 6. Implementation — نحوه اجرا و کنترل ریسک

دامنه idempotency شامل مالک، نوع عملیات و کلید باشد. TTL از حداکثر پنجره retry کمتر نباشد و UNKNOWN با query همان reference بررسی شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع پاسخ بعد از commit و Retry با همان/مبلغ متفاوت | همان receipt برای محتوای برابر، conflict برای محتوای متفاوت و صفر اثر مالی اضافه ایجاد شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مقصد idempotency یا lookup ندارد، Retry خودکار اثر حساس محدود و نتیجه نامعلوم به بررسی ارجاع شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [C4 32 — Version-checked moderation decisions](../../c4/examples/32-content-moderation-platform/ADR.md)
- [C4 65 — Authoritative balance reservation with durable hold state machine](../../c4/examples/65-card-authorization-holds/ADR.md)
- [System Design 27 — Persistent webhook deliveries and bounded retries](../../system-design/27-webhook-delivery-ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)
- [C4 40 — Versioned tender submissions and authorized award](../../c4/examples/40-supplier-procurement-platform/ADR.md)
- [C4 66 — Durable collection intents gated by current mandate generation](../../c4/examples/66-recurring-direct-debit/ADR.md)
- [C4 78 — بازمحاسبهٔ روز مسافر و ثبت اختلاف نسخه‌ها](../../c4/examples/78-transit-fare-capping/ADR.md)
- [System Design 02 — Transactional bookmark change log and cursor sync](../../system-design/02-bookmark-service-ADR.md)
- [System Design 17 — Unique billing cycles and reconciled charging](../../system-design/17-subscription-billing-ADR.md)

## تصمیم‌های مرتبط

[027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [030 — Saga: Orchestration vs Choreography](030-saga-orchestration-choreography.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
