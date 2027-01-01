<div dir="rtl">

# ADR-035 — Cache-Aside vs Write-Through vs Write-Behind

**سیاست نوشتن کش**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

نوشتن مکرر به داده کش‌شده ممکن است read-after-write را خراب کند یا فشار زیادی روی DB ایجاد کند.

## 2. Decision Drivers — معیارهای تصمیم

دوام، freshness، الگوی write، نحوه شکست جزئی و امکان بازسازی.

## 3. Decision — چرا این انتخاب؟

Cache-Aside با تغییر DB سپس invalidation برای مقادیر قابل بازسازی گزینه پایه است. Write-Through وقتی مسیر واحد می‌تواند اثر DB و کش را هماهنگ کند، و Write-Behind فقط برای داده‌ای با log پایدار و قرارداد ACK روشن یا تحمل صریح loss ارزیابی شود.

## 4. Consequences — مزایا و معایب

### مزایا

- Cache-aside مرجع روشن و cache failure قابل تحمل
- Write-behind می‌تواند burst write را جذب کند

### معایب و هزینه‌ها

- دوگانگی write و پنجره stale
- write-behind بدون log/ACK مناسب خطر فقدان update دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Write-Through | کش سریع بعد از write | تعهد هم‌زمان دو مخزن و failure جزئی |
| Write-Behind | کاهش فشار write مقصد | تأخیر persistence، ترتیب و recovery پیچیده |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ACK را به commit مرجع یا log durable وابسته کنید. version guard و Outbox در صورت نیاز از invalidation گم‌شده جلوگیری کنند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Crash بعد از ACK قبل از write DB در سیاست Write-Behind و update cache ناموفق | هیچ موفقیت کاذب خارج از durability contract اعلام نشود. replay log فقط یک اثر ایجاد کند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر state مالی یا داده با loss غیرقابل قبول است، Write-Behind بدون persistence معتبر رد و DB authoritative اولویت دارد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [System Design 09 — Versioned durable cart and idempotent quantity updates](../../system-design/09-shopping-cart-ADR.md)

## تصمیم‌های مرتبط

[031 — Cache-Aside and Caching](031-cache-aside.md) · [032 — Redis as Shared Cache](032-redis.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
