<div dir="rtl">

# ADR-015 — MongoDB / Document Database

**انتخاب MongoDB و دیتابیس سندی**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

محتوای محصول یا metadata شکل متغیر دارد و معمولاً به‌صورت یک سند کامل خوانده می‌شود.

## 2. Decision Drivers — معیارهای تصمیم

مرز aggregate، access pattern، حجم document، نیاز به رابطه/تراکنش و query index.

## 3. Decision — چرا این انتخاب؟

Document DB را وقتی انتخاب کنید که داده و تغییرات در مرز یک سند طبیعی هستند و queryهای اصلی بر همان ساختار انجام می‌شوند. قیود چندسندی و partition key باید پیش از انتخاب روشن شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- schema انعطاف‌پذیر در تکامل سند
- خواندن و نوشتن aggregate بدون joinهای زیاد

### معایب و هزینه‌ها

- تکرار داده و update چند سند
- query تحلیلی و invariant میان aggregateها هزینه‌بر است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| PostgreSQL با JSON و SQL | تراکنش رابطه‌ای و فیلد انعطاف‌پذیر | نیاز به طراحی hybrid schema/index |
| Cassandra | write توزیع‌شده مناسب access path ثابت | مدل query از پیش مشخص و consistency trade-off |

## 6. Implementation — نحوه اجرا و کنترل ریسک

گونه‌های سند، validation schema، referenceهای مجاز و indexهای واقعی را مشخص کنید. برای write چندسندی، semantics transaction و retry را بر اساس مدل خرابی آزمون کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| ویرایش هم‌زمان دو revision سند و حذف reference | به جای last-write-wins ناخواسته conflict مدیریت و قید domain حفظ شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر join و تراکنش میان aggregateها مسیر غالب است، رابطه‌ای یا تفکیک bounded context بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [System Design 19 — Tenant-aware ACL and versioned search index](../../system-design/19-multi-tenant-knowledge-base-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [016 — Cassandra / Wide-Column Store](016-cassandra.md) · [017 — Managed Key-Value / DynamoDB](017-dynamodb-key-value.md) · [021 — Database per Service](021-database-per-service.md) · [026 — Index Strategy](026-database-indexing.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
