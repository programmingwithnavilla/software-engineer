<div dir="rtl">

# ADR-020 — Graph Database

**انتخاب Graph Database برای روابط**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تحلیل وابستگی سرویس‌ها و lineage نیازمند پیمایش چندمرحله‌ای مسیرهاست و joinهای مکرر SQL پرهزینه‌اند.

## 2. Decision Drivers — معیارهای تصمیم

درجه گره، عمق traversal، نسخه graph، ACL و completeness.

## 3. Decision — چرا این انتخاب؟

اگر پرس‌وجوی اصلی پیمایش روابط چند-hop است، Graph DB یا adjacency index مستقل را ارزیابی کنید. منبع authoritative metadata و snapshot نسخه‌ای روشن بمانند.

## 4. Consequences — مزایا و معایب

### مزایا

- مدل رابطه و traversal طبیعی
- پرس‌وجوی impact و dependency گویا

### معایب و هزینه‌ها

- گره پرتراکم و مسیرهای نمایی
- پیاده‌سازی version و authorization پیچیده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| SQL adjacency table | مدل پایدار با ایندکس دو جهت | پیمایش عمیق نیاز به recursive query یا batch دارد |
| Search Engine | جست‌وجوی متنی و فیلتر سریع | مسیر witness و traversal arbitrary محدود |

## 6. Implementation — نحوه اجرا و کنترل ریسک

حجم edge، budget عمق/یال، visited set، cycle detection و سیاست پاسخ ناقص را تعریف کنید. مسیر غیرمجاز را افشا نکنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| گراف چرخه‌دار و گره با هزاران یال خروجی | پیمایش از budget عبور نکند، complete=false مشخص و مسیر دیدنی قابل توضیح باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر اکثر queryها یک-hop ساده‌اند، SQL adjacency ساده‌تر است. هزینه نگه‌داری graph و freshness را اندازه بگیرید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [C4 79 — پیمایش محدود روی نسخهٔ ثابت با مسیر شاهد و وضعیت پوشش](../../c4/examples/79-column-lineage/ADR.md)
- [System Design 49 — Versioned metadata source and bounded lineage traversal](../../system-design/49-data-governance-and-lineage-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [018 — OpenSearch / Elasticsearch](018-search-engine.md) · [024 — Database Sharding](024-database-sharding.md) · [058 — OLTP vs OLAP / Data Warehouse](058-olap-warehouse.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
