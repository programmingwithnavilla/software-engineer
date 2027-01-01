<div dir="rtl">

# ADR-026 — Index Strategy

**انتخاب Index و بهینه‌سازی Query**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

query با فیلتر و مرتب‌سازی روی جدول رشد یافته scan کامل انجام می‌دهد و latency p95 افزایش یافته است.

## 2. Decision Drivers — معیارهای تصمیم

query pattern واقعی، cardinality، selectivity، ترتیب ستون‌ها، هزینه write و فضای دیسک.

## 3. Decision — چرا این انتخاب؟

Index هدفمند بر فیلتر/ترتیب queryهای پرهزینه پس از مشاهده execution plan اضافه شود. انتخاب composite یا full-text با benchmark انجام شود.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش I/O و scan در query مناسب
- امکان constraint unique و lookup سریع

### معایب و هزینه‌ها

- write amplification و فضای اضافی
- index نامناسب یا آمار قدیمی ممکن است استفاده نشود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| اصلاح query/schema | کاهش هزینه بدون index اضافه | نیاز به تغییر کد یا migration |
| Cache یا Read Model | latency پایین و query آماده | stale data و نگهداری projection |

## 6. Implementation — نحوه اجرا و کنترل ریسک

slow query و plan را جمع کنید، index را ابتدا روی کپی با حجم نمونه بسازید. اثر write latency، lock و disk را قبل از deployment آنلاین بررسی کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Query پرترافیک قبل و بعد index با بار نوشتن ترکیبی | plan مناسب و p95 خواندن بهبود یابد، write و فضای ذخیره از بودجه تعریف‌شده تجاوز نکنند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

indexهای کم‌استفاده یا write amplification بالا، بازنگری یا حذف مرحله‌ای پس از بررسی وابستگی می‌خواهند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 91 — OpenSearch-backed Centralized Log Management](../../c4/examples/91-centralized-logging/ADR.md)
- [C4 90 — Immutable Inputs and Versioned Reconciliation Runs](../../c4/examples/90-bank-reconciliation/ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [System Design 11 — Transactional stock reservation and expiration](../../system-design/11-product-inventory-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [018 — OpenSearch / Elasticsearch](018-search-engine.md) · [025 — Table Partitioning](025-table-partitioning.md) · [090 — ORM vs Explicit SQL / Repository](090-orm-vs-sql.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
