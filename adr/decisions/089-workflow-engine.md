<div dir="rtl">

# ADR-089 — Workflow Engine vs Custom State Machine

**انتخاب Workflow Engine یا State Machine**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

فرایند چندمرحله‌ای مانند وام، حذف داده یا تسویه ممکن است چند روز طول بکشد و استعلام، Retry و تایید انسانی داشته باشد.

## 2. Decision Drivers — معیارهای تصمیم

دیرپایی state، تعداد مرحله، timer، human review، قابلیت audit و versioning.

## 3. Decision — چرا این انتخاب؟

برای فرایند طولانی با retry، timer و recoverability زیاد، موتور workflow پایدار ارزیابی شود. برای state machine محدود و مشخص، persistence و transition شرطی در DB ممکن است ساده‌تر باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- مدیریت retry/timer و state پایدار
- دید عملیاتی مراحل و شکست جزئی

### معایب و هزینه‌ها

- پیچیدگی نسخه workflow، replay و adapterهای اثر بیرونی
- هزینه runtime جدید و وابستگی platform

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| State Machine سفارشی در DB | کنترل و استقرار ساده در مراحل کم | رشد timer/retry/versioning هزینه نگهداری را بالا می‌برد |
| Event Choreography | وابستگی کمتر به orchestrator | دید end-to-end دشوارتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

workflow identity، نسخه تعریف، activity ID و non-deterministic task contract را مشخص کنید. اثرهای بیرونی idempotent و نتیجه Unknown قابل استعلام باشند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Crash پس از انجام activity خارجی و قبل از ثبت workflow state، سپس migration نسخه | activity با ID ثابت تعیین تکلیف شود، state قدیمی قابل ادامه و transition نامعتبر رد گردد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مراحل کم و پایدارند، هزینه موتور workflow را با DB state machine و Outbox مقایسه کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 15 — Durable Loan Workflow with Versioned Decisions](../../c4/examples/15-loan-origination/ADR.md)
- [C4 21 — Durable dispute lifecycle and idempotent adjustments](../../c4/examples/21-chargeback-dispute-management/ADR.md)
- [C4 27 — Inventory-driven erasure with explicit completion](../../c4/examples/27-privacy-erasure-orchestration/ADR.md)
- [C4 35 — Fenced expand-contract schema migration](../../c4/examples/35-database-schema-migration-platform/ADR.md)
- [C4 63 — Versioned adjudication workflow with explicit review and payout gate](../../c4/examples/63-insurance-claim-adjudication/ADR.md)
- [System Design 37 — Durable loan workflow with frozen decision evidence](../../system-design/37-loan-origination-ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)
- [C4 40 — Versioned tender submissions and authorized award](../../c4/examples/40-supplier-procurement-platform/ADR.md)

## تصمیم‌های مرتبط

[004 — DDD and Bounded Context](004-domain-driven-design.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [030 — Saga: Orchestration vs Choreography](030-saga-orchestration-choreography.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [088 — Job Scheduler and Background Workers](088-job-scheduler.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
