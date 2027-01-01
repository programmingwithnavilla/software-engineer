<div dir="rtl">

# ADR-039 — Distributed Lock, Lease and Fencing

**قفل توزیع‌شده، Lease و Fencing Token**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند Worker باید مالک یک resource شوند و Worker قدیمی پس از pause/expiry ممکن است دوباره بنویسد.

## 2. Decision Drivers — معیارهای تصمیم

مدل clock/partition، مرز اثر، lease overhead و قابلیت اعتبارسنجی token در مقصد.

## 3. Decision — چرا این انتخاب؟

برای تراکنش محلی قفل DB کافی است. برای مالکیت بین پردازش‌ها consensus-backed lease و fencing token افزایشی در مقصد انتخاب شود. lease expiry تنها proof توقف اثر خارجی نیست.

## 4. Consequences — مزایا و معایب

### مزایا

- واگذاری قابل بازیابی در مدل خرابی تعریف‌شده
- رد writeهای مالک قدیمی پس از انتقال fence

### معایب و هزینه‌ها

- کاهش availability بدون quorum
- همکاری مقصد و طراحی زمان/renew لازم است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Redis SET NX با TTL | ساده و سریع | در failover و pause به‌تنهایی مانع اثر قدیمی نیست |
| Idempotent workload بدون lock | هماهنگی کمتر | فقط اگر اثر تکراری و invariant قابل مدیریت باشد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Token را با operation و resource bind کنید. مقصد به‌صورت اتمیک token قدیمی را رد کند و lease expiry برای منع فوری اثر با قرارداد مجزا معتبرسازی شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| مالک A مکث کند، B token بالاتر را در مقصد نصب و سپس A resume شود | write با token قدیمی رد و نتیجه معتبر B حفظ شود. در نبود quorum مالک تازه بدون proof صادر نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مقصد fencing/idempotency نمی‌پذیرد، قفل توزیع‌شده تضمین کافی نیست و مرز اثر باید دوباره طراحی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 04 — Durable Job Execution with Leases and Fencing](../../c4/examples/04-job-scheduler/ADR.md)
- [C4 31 — Quorum leases and resource-side fencing](../../c4/examples/31-distributed-lock-coordination/ADR.md)
- [C4 35 — Fenced expand-contract schema migration](../../c4/examples/35-database-schema-migration-platform/ADR.md)
- [C4 70 — Durable charging session with fenced connector and versioned metering](../../c4/examples/70-ev-charging-orchestration/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)
- [System Design 39 — Single-writer order book with deterministic replay](../../system-design/39-exchange-order-matching-ADR.md)

## تصمیم‌های مرتبط

[027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [028 — Optimistic vs Pessimistic Locking](028-optimistic-vs-pessimistic-locking.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [088 — Job Scheduler and Background Workers](088-job-scheduler.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
