<div dir="rtl">

# ADR-031 — Cache-Aside and Caching

**استفاده از Cache و الگوی Cache-Aside**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

خواندن مکرر داده نسبتاً ثابت، فشار DB و latency را افزایش داده است و نتیجه ممکن است چند ثانیه stale قابل قبول باشد.

## 2. Decision Drivers — معیارهای تصمیم

نسبت read/write، تغییرپذیری، TTL، حساسیت freshness و هزینه hit/miss.

## 3. Decision — چرا این انتخاب؟

در مسیر خواندن پراهمیت و stale-tolerant کش مشتق به‌صورت Cache-Aside انتخاب شود. DB مرجع اصلی است و Cache Miss از منبع معتبر خوانده و با version/TTL ذخیره می‌شود.

### مثال تحلیلی

مثال فرضی: با ۱۰ هزار query خواندن در ثانیه و hit ratio برابر ۹۵٪، مسیر miss حدود ۵۰۰ query/s به منبع می‌فرستد. عملیات invalidation، refresh، خطای cache و trafficهای غیرقابل کش جدا از این تخمین هستند.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش بار DB و latency hit
- قابلیت حذف و rebuild کش بدون از دست دادن داده authoritative

### معایب و هزینه‌ها

- stale data و race invalidation/fill
- cache stampede، memory و hot key

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| خواندن مستقیم DB با index | تازگی و سادگی | بار بالا در query تکراری |
| Read Replica | افزایش ظرفیت read | lag و هزینه ذخیره replica |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ابتدا hot query را اندازه بگیرید. کلید شامل tenant/schema/params، TTL با jitter، coalescing و حذف نسخه‌دار بعد از commit تعریف شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| هم‌زمان با تغییر مقدار، cache miss قدیمی تکمیل شود و کلید محبوب expire گردد. | نسخه قدیمی پس از invalidation فعال نشود، تعداد fetch منبع محدود و hit ratio و p95 مقایسه شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر نتیجه باید فوری authoritative باشد یا hit ratio پایین است، هزینه کش را با query بهینه و read replica مقایسه کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [C4 09 — Versioned Search Projection and Blue-Green Reindexing](../../c4/examples/09-search-index/ADR.md)
- [System Design 01 — Unique short codes and cache-aside redirects](../../system-design/01-url-shortener-ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [System Design 03 — Object-backed expiring paste with authorized metadata](../../system-design/03-paste-service-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [032 — Redis as Shared Cache](032-redis.md) · [034 — Local vs Distributed Cache](034-local-vs-distributed-cache.md) · [035 — Cache-Aside vs Write-Through vs Write-Behind](035-cache-write-policies.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
