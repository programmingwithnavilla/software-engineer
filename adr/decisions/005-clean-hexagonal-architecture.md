<div dir="rtl">

# ADR-005 — Clean / Hexagonal Architecture

**معماری Clean، Hexagonal و Ports & Adapters**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

منطق رزرو یا محاسبه هزینه مستقیم به ORM، HTTP و سرویس بیرونی وابسته است و تست واحد به محیط واقعی نیاز دارد.

## 2. Decision Drivers — معیارهای تصمیم

تفکیک قواعد دامنه، سادگی، قابلیت جایگزینی adapter و پوشش تست.

## 3. Decision — چرا این انتخاب؟

قواعد اصلی را در application/domain قرار دهید و تعامل بیرونی را از port و adapter عبور دهید. پیچیدگی الگو را متناسب با تغییرپذیری و دامنه نگه دارید.

## 4. Consequences — مزایا و معایب

### مزایا

- تست domain مستقل
- تعویض transport یا storage با اثر محدود

### معایب و هزینه‌ها

- interface و mapping اضافی
- لایه‌گذاری بی‌دلیل برای CRUD ساده هزینه دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Layered Architecture | ساختار ساده و آشنا | در صورت dependency نامناسب دامنه به زیرساخت وابسته می‌شود |
| Vertical Slice | تمرکز بر قابلیت و مسیر کامل | استانداردسازی مشترک و dependency domain نیاز به مراقبت دارد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Port فقط عملیات واقعاً موردنیاز دامنه را تعریف کند. تراکنش و adapter تست یکپارچه داشته باشند و domain از typeهای framework مستقل باشد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| تعویض Adapter پرداخت با Fake و تست تراکنش واقعی | قواعد business بدون شبکه تست شوند و adapter واقعی قرارداد یکسان داشته باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر abstraction صرفاً CRUD را تکرار می‌کند، مرز را ساده کنید. تغییر technology باید هزینه‌ای متناسب با مزیت ایجاد کند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 81 — Atomic Book Lending with a Relational Database](../../c4/examples/81-library/ADR.md)
- [C4 86 — Durable Database Job Queue with Leases](../../c4/examples/86-file-processing/ADR.md)
- [C4 90 — Immutable Inputs and Versioned Reconciliation Runs](../../c4/examples/90-bank-reconciliation/ADR.md)

## تصمیم‌های مرتبط

[002 — Modular Monolith](002-modular-monolith.md) · [004 — DDD and Bounded Context](004-domain-driven-design.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [090 — ORM vs Explicit SQL / Repository](090-orm-vs-sql.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
