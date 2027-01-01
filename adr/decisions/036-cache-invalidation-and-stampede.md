<div dir="rtl">

# ADR-036 — Cache Invalidation and Stampede Protection

**ابطال کش، TTL، Hot Key و Stampede**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

پس از تغییر داده، fill قدیمی کش را احیا می‌کند و انقضای هم‌زمان هزاران key موجب فشار origin می‌شود.

## 2. Decision Drivers — معیارهای تصمیم

freshness، race write/read، TTL، origin capacity، hot key و recovery.

## 3. Decision — چرا این انتخاب؟

Versioned invalidation یا tombstone همراه TTL با jitter، request coalescing و backpressure برای cache miss به کار رود. stale-while-revalidate تنها برای محتوای مجاز stale.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش stale overwrite
- کاهش موج fill و محافظت origin

### معایب و هزینه‌ها

- metadata نسخه/تومب‌استون اضافه
- coalescing می‌تواند latency یک miss یا failure مشترک بسازد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| TTL کوتاه تنها | ساده | پنجره stale و stampede باقی می‌ماند |
| Invalidate همه keys یا purge سراسری | اجرای سریع remediation | ترافیک origin و دامنه خرابی بالا |

## 6. Implementation — نحوه اجرا و کنترل ریسک

version منبع در fill و event invalidate ثبت شود. tombstone تا پایان بازه replay/late fill باقی بماند و TTLها jitter داشته باشند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| انقضای کلید داغ و update منبع هم‌زمان با fill قبلی | فقط fill معتبر version جدید فعال و تعداد fetch origin در محدوده budget باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر stale داده فراتر از قرارداد است، read معتبر مستقیم یا هماهنگی قوی‌تر برای مسیر حساس لازم می‌شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [C4 55 — Versioned purge with edge-local guard and origin coalescing](../../c4/examples/55-cdn-cache-invalidation/ADR.md)
- [System Design 01 — Unique short codes and cache-aside redirects](../../system-design/01-url-shortener-ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [C4 60 — Short-lived scoped licenses from versioned rights policy](../../c4/examples/60-digital-content-licensing/ADR.md)

## تصمیم‌های مرتبط

[031 — Cache-Aside and Caching](031-cache-aside.md) · [032 — Redis as Shared Cache](032-redis.md) · [033 — Redis Cluster vs Sentinel](033-redis-cluster-vs-sentinel.md) · [034 — Local vs Distributed Cache](034-local-vs-distributed-cache.md) · [035 — Cache-Aside vs Write-Through vs Write-Behind](035-cache-write-policies.md) · [037 — CDN and Edge Caching](037-cdn-edge-caching.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
