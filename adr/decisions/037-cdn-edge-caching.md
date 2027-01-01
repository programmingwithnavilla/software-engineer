<div dir="rtl">

# ADR-037 — CDN and Edge Caching

**استفاده از CDN و کش لبه**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کاربران چند منطقه فایل و محتوای پرتکرار را از origin دوردست می‌گیرند و latency و bandwidth بالا است.

## 2. Decision Drivers — معیارهای تصمیم

cacheability، region، private content، purge freshness و هزینه ترافیک origin.

## 3. Decision — چرا این انتخاب؟

CDN برای فایل immutable یا محتوای قابل کش انتخاب شود. key باید variant، authorization لازم و content version را پوشش دهد. محتوای خصوصی بر اساس قرارداد مجاز cache شود.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش latency جغرافیایی و بار origin
- تحمل burst خواندن

### معایب و هزینه‌ها

- stale edge، purge غیرهم‌زمان و هزینه ترافیک
- cache key اشتباه ممکن است داده خصوصی افشا کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Origin مستقیم + Load Balancer | کنترل کامل access | تأخیر شبکه و bandwidth بیشتر |
| Regional Cache داخلی | تنظیم کامل و نزدیک منطقه | هزینه نگهداری و پوشش کمتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

URL فایل immutable را version کنید. policy TTL/Cache-Control و purge scoped، authentication و origin budget تعریف شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| انتشار manifest تازه در حالی که edge جدا شده نسخه قبلی دارد | خواندن فقط از release pin شده و private scope مجاز باشد. purge و origin surge طبق SLO کنترل شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر محتوای highly personalized قابل اشتراک نیست، CDN فقط static/data plane عمومی را پوشش دهد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 08 — Asynchronous Transcoding with Atomic Manifest Publication](../../c4/examples/08-video-streaming/ADR.md)
- [C4 55 — Versioned purge with edge-local guard and origin coalescing](../../c4/examples/55-cdn-cache-invalidation/ADR.md)
- [C4 72 — فهرست تغییرناپذیر کاشی‌ها با اشاره‌گر فعال نسخه‌دار](../../c4/examples/72-map-tile-releases/ADR.md)
- [System Design 24 — Immutable video renditions and manifest publication](../../system-design/24-video-streaming-ADR.md)

## تصمیم‌های مرتبط

[031 — Cache-Aside and Caching](031-cache-aside.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md) · [050 — Delivery Semantics and DLQ](050-delivery-semantics-dlq.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md) · [082 — mTLS and Service Mesh](082-mtls-and-service-mesh.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
