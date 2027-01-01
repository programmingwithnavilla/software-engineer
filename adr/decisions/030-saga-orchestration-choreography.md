<div dir="rtl">

# ADR-030 — Saga: Orchestration vs Choreography

**Saga و جبران تراکنش توزیع‌شده**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

ثبت سفارش نیازمند reserve موجودی و پرداخت در مخازن مستقل است و commit محلی ممکن است قبل از شکست سرویس بعدی انجام شود.

## 2. Decision Drivers — معیارهای تصمیم

مالکیت سرویس‌ها، partial failure، وضعیت قابل پیگیری، قرارداد جبران و consistency تجاری.

## 3. Decision — چرا این انتخاب؟

فرآیند چندمرحله‌ای را با Saga پایدار طراحی کنید. Orchestration برای visibility و ترتیب پیچیده مناسب است؛ Choreography برای جریان کوتاه رویدادی قابل مدیریت ارزیابی شود.

### مثال تحلیلی

مثال: رزرو انبار اول موفق و انبار دوم timeout می‌شود. وضعیت Saga باید PENDING/UNKNOWN باقی بماند تا نتیجه انبار دوم با همان شناسه استعلام شود. آزادسازی یا جبران انبار اول تنها مطابق transition و قرارداد معتبر انجام شود.

## 4. Consequences — مزایا و معایب

### مزایا

- پیشرفت و جبران قابل مشاهده
- استقلال تراکنش محلی و بازیابی شکست

### معایب و هزینه‌ها

- حالت‌های میانی و جبران semantic پیچیده
- اثر قطعی برخی عملیات به سادگی معکوس نمی‌شود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| تراکنش ACID در یک DB | اتمیک و ساده در مرز واحد | برای مالکیت مستقل ممکن است قابل پیاده‌سازی نباشد |
| Choreography | وابستگی مرکزی کمتر و واکنشی | خطر حلقه event و دید ضعیف جریان پیچیده |

## 6. Implementation — نحوه اجرا و کنترل ریسک

هر leg، attempt، state transition و compensation ID پایدار ثبت شود. UNKNOWN ابتدا استعلام و موفقیت فقط پس از تأیید قطعی همه مراحل لازم اعلام شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| A تأیید و B timeout کند سپس شکست قطعی دهد | قبل از تعیین تکلیف B سفارش موفق اعلام نشود و A فقط با جبران معتبر و audit اصلاح شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر invariant نیازمند اتمیک بودن واقعی است و جبران مجاز نیست، مرز ownership و مدل تراکنش دوباره بررسی شوند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 20 — Saga-based Multi-warehouse Reservations](../../c4/examples/20-warehouse-reservation/ADR.md)
- [C4 23 — Pinned FX quote and recoverable remittance saga](../../c4/examples/23-cross-border-remittance/ADR.md)
- [C4 68 — Orchestrated itinerary rebooking with durable seat holds](../../c4/examples/68-airline-irregular-operations/ADR.md)
- [System Design 44 — Reservation saga for multi-warehouse allocation](../../system-design/44-multi-warehouse-allocation-ADR.md)
- [C4 58 — Searchable queue projection with atomic roster claim](../../c4/examples/58-multiplayer-matchmaking/ADR.md)
- [C4 69 — Per-item durable returns workflow with inspection-controlled effects](../../c4/examples/69-reverse-logistics-returns/ADR.md)

## تصمیم‌های مرتبط

[003 — Microservices Architecture](003-microservices.md) · [021 — Database per Service](021-database-per-service.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [089 — Workflow Engine vs Custom State Machine](089-workflow-engine.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
