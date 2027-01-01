<div dir="rtl">

# ADR-022 — Shared Database / Shared Schema

**انتخاب دیتابیس مشترک**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند ماژول یا سرویس Legacy روی داده مرتبط عملیات اتمیک دارند و مهاجرت فوری به مالکیت فیزیکی جدا هزینه زیادی ایجاد می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

مرز consistency، schema ownership، cadence deployment و امنیت دسترسی.

## 3. Decision — چرا این انتخاب؟

دیتابیس مشترک در برنامه واحد یا مرحله گذار مجاز است وقتی تراکنش محلی ارزش دارد. مالک schema/table، نقش دسترسی و قرارداد تغییر migration مشخص شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- join و ACID ساده‌تر
- عملیات کمتر و کاهش هزینه زیرساخت

### معایب و هزینه‌ها

- coupling schema و contention مشترک
- خرابی DB چند ماژول را متأثر می‌کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Database per Service | مقیاس و deploy مستقل | مدل consistency بین سرویس نیاز دارد |
| Schema per Module | ایزولاسیون منطقی روی یک instance | مرز خرابی و ظرفیت هنوز مشترک است |

## 6. Implementation — نحوه اجرا و کنترل ریسک

برای هر جدول مالک، migration و سطح دسترسی تعیین کنید. query گزارش روی projection یا replica برود و تغییر چرخه deploy سازگار باشد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| migration ماژول A تحت بار ماژول B | رد شدن دسترسی مستقیم غیرمجاز، سازگاری نسخه‌ها و زمان قفل در بودجه رعایت شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

با رشد تعداد تیم‌ها و تغییر هم‌زمان schema، ابتدا schema ownership و سپس تفکیک فیزیکی را بررسی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 81 — Atomic Book Lending with a Relational Database](../../c4/examples/81-library/ADR.md)
- [C4 84 — Atomic Stock Reservation and Transactional Outbox](../../c4/examples/84-ecommerce/ADR.md)
- [C4 87 — Atomic Double-entry Ledger for Wallet Transfers](../../c4/examples/87-wallet/ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)

## تصمیم‌های مرتبط

[001 — Monolith](001-monolith.md) · [002 — Modular Monolith](002-modular-monolith.md) · [021 — Database per Service](021-database-per-service.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [030 — Saga: Orchestration vs Choreography](030-saga-orchestration-choreography.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
