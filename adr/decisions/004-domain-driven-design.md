<div dir="rtl">

# ADR-004 — DDD and Bounded Context

**DDD و تعیین مرز دامنه**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تیم‌های وام، پرداخت و حسابداری معنای متفاوتی از Customer و Status دارند و یک مدل مشترک همه را درگیر می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

زبان مشترک دامنه، مرز invariant، مالکیت و میزان تغییر هم‌زمان.

## 3. Decision — چرا این انتخاب؟

Bounded Context را حول زبان و قواعد کسب‌وکار تعیین کنید. مدل هر Context و قرارداد ترجمه بین آن‌ها صریح باشد. Aggregate مرز قواعدی است که باید اتمیک بمانند.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش وابستگی مدل‌ها
- امکان استخراج سرویس هم‌راستا با مسئولیت دامنه

### معایب و هزینه‌ها

- هزینه تحلیل و هماهنگی با متخصص دامنه
- تبدیل مدل میان Contextها نیازمند قرارداد است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| تقسیم فنی بر Frontend/Database | ساده برای برنامه کوچک | تغییر هر قابلیت از چند مرز فنی عبور می‌کند |
| مدل داده مشترک همه تیم‌ها | ابتدا query ساده | تعارض معنا و coupling تغییر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Event storming و نقشه Context تهیه و owner هر اصطلاح و داده تعیین شود. Event بیرونی از entity داخلی جدا و contract versioned باشد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| تغییر مفهوم وضعیت پرداخت در یک Context | سایر Contextها با مترجم یا قرارداد سازگار و بدون تغییر مدل داخلی ادامه دهند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

وقتی مرزهای موجود هر تغییر مهم را بین تیم‌ها پخش می‌کنند، Context Map و مرز Aggregate بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 15 — Durable Loan Workflow with Versioned Decisions](../../c4/examples/15-loan-origination/ADR.md)
- [C4 20 — Saga-based Multi-warehouse Reservations](../../c4/examples/20-warehouse-reservation/ADR.md)
- [C4 63 — Versioned adjudication workflow with explicit review and payout gate](../../c4/examples/63-insurance-claim-adjudication/ADR.md)
- [System Design 37 — Durable loan workflow with frozen decision evidence](../../system-design/37-loan-origination-ADR.md)

## تصمیم‌های مرتبط

[002 — Modular Monolith](002-modular-monolith.md) · [003 — Microservices Architecture](003-microservices.md) · [021 — Database per Service](021-database-per-service.md) · [086 — Service Ownership and Team Topology](086-team-ownership-service-boundaries.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
