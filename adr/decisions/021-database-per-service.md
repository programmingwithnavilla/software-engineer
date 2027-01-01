<div dir="rtl">

# ADR-021 — Database per Service

**مالکیت دیتابیس مستقل برای هر سرویس**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تیم سفارش و پرداخت باید schema و انتشار مستقل داشته باشند ولی query مستقیم روی جداول یکدیگر coupling ایجاد کرده است.

## 2. Decision Drivers — معیارهای تصمیم

مالکیت داده، استقلال deploy، مرز invariant، joinهای بین سرویس و هزینه eventual consistency.

## 3. Decision — چرا این انتخاب؟

برای سرویس‌های مستقل یک مالک authoritative برای هر داده تعریف کنید. Database per Service یعنی جداسازی دسترسی و مالکیت، که در بار مناسب می‌تواند schema مستقل روی یک cluster یا دیتابیس فیزیکی جدا باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- مهاجرت schema مستقل
- کاهش دسترسی ناخواسته به جداول و توان scaling متفاوت

### معایب و هزینه‌ها

- join و تراکنش میان سرویس‌ها پیچیده‌تر
- هزینه عملیات چند datastore و replica

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Shared Database با قرارداد مالکیت | تراکنش ساده و عملیات کمتر | coupling schema و دامنه خرابی مشترک |
| Modular Monolith | ACID محلی با مرز ماژول | استقلال deploy کمتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

قرارداد API/Event، write ownership و read model مصرف‌کننده تعیین شود. تغییر یک جدول از API مالک انجام گیرد و وابستگی replica بیرونی حذف شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| تغییر schema پرداخت هم‌زمان با سفارش و failure پرداخت | سرویس سفارش به جدول خصوصی پرداخت وابسته نباشد و workflow نتیجه قابل پیگیری داشته باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تغییرات به تراکنش قوی مکرر میان سرویس‌ها نیاز دارد، مرز دامنه یا ادغام سرویس بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 20 — Saga-based Multi-warehouse Reservations](../../c4/examples/20-warehouse-reservation/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)
- [System Design 44 — Reservation saga for multi-warehouse allocation](../../system-design/44-multi-warehouse-allocation-ADR.md)

## تصمیم‌های مرتبط

[003 — Microservices Architecture](003-microservices.md) · [004 — DDD and Bounded Context](004-domain-driven-design.md) · [022 — Shared Database / Shared Schema](022-shared-database.md) · [030 — Saga: Orchestration vs Choreography](030-saga-orchestration-choreography.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
