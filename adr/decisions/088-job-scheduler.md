<div dir="rtl">

# ADR-088 — Job Scheduler and Background Workers

**زمان‌بند، Background Job و اجرای پایدار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کار دوره‌ای، پردازش فایل یا اعلان باید با crash Worker بازیابی شود و cron تکراری روی replicaها اجرای مضاعف می‌سازد.

## 2. Decision Drivers — معیارهای تصمیم

موعد، lease، concurrency، retry، اثر جانبی و scheduling lag.

## 3. Decision — چرا این انتخاب؟

در بار کوچک، DB job table با claim شرطی و unique business key مناسب است. در بار بالاتر، scheduler پایدار و queue worker مستقل با lease/fencing و idempotency انتخاب شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- پذیرش پایدار و بازیابی job بعد از crash
- مقیاس مستقل Worker و مشاهده backlog

### معایب و هزینه‌ها

- نیاز به مدیریت clock، lease و duplicate effect
- polling یا queue عملیات اضافی ایجاد می‌کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Cron مستقل هر instance | پیاده‌سازی ساده | تکرار اجرا و lost schedule در crash |
| Managed Scheduler/Workflow | عملیات کمتر و قابلیت مدیریت | هزینه و وابستگی platform |

## 6. Implementation — نحوه اجرا و کنترل ریسک

تعریف job، calendar/timezone، scheduled_at، run_id، attempt، timeout و retry budget را ثبت کنید. اثر مقصد با شناسه ثابت یا receipt معتبر تعیین تکلیف شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو Scheduler موعد یکسان را claim و Worker پس از اثر قبل از ACK متوقف شود | فقط یک Run منطقی و یک اثر مقصد سازگار ایجاد شود. موعد/خطا و زمان بازیابی قابل پیگیری باشند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر workflow چندمرحله‌ای و نیازمند pause طولانی است، موتور workflow پایدار را جداگانه ارزیابی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 04 — Durable Job Execution with Leases and Fencing](../../c4/examples/04-job-scheduler/ADR.md)
- [C4 86 — Durable Database Job Queue with Leases](../../c4/examples/86-file-processing/ADR.md)
- [System Design 21 — Durable job claims and recoverable execution](../../system-design/21-distributed-job-scheduler-ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)
- [C4 66 — Durable collection intents gated by current mandate generation](../../c4/examples/66-recurring-direct-debit/ADR.md)
- [System Design 10 — Bounded recurrence expansion and versioned reminders](../../system-design/10-personal-calendar-ADR.md)
- [System Design 17 — Unique billing cycles and reconciled charging](../../system-design/17-subscription-billing-ADR.md)

## تصمیم‌های مرتبط

[029 — Idempotency Keys and Deduplication](029-idempotency.md) · [039 — Distributed Lock, Lease and Fencing](039-distributed-lock-and-fencing.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [089 — Workflow Engine vs Custom State Machine](089-workflow-engine.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
