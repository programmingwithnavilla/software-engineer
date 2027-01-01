<div dir="rtl">

# ADR-034 — Local vs Distributed Cache

**کش محلی، توزیع‌شده و Hybrid**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سرویس پرترافیک برای config و داده مرجع lookup زیاد دارد و Redis hop یا ناسازگاری cache محلی مشکل‌ساز است.

## 2. Decision Drivers — معیارهای تصمیم

freshness، اندازه working set، replica count، latency و هزینه invalidation.

## 3. Decision — چرا این انتخاب؟

Local cache برای داده کوچک نسخه‌دار و per-instance با latency کم انتخاب شود. distributed cache برای state مشتق مشترک یا working set بزرگ و L1+L2 فقط در صورت سود قابل اندازه‌گیری.

## 4. Consequences — مزایا و معایب

### مزایا

- L1 بدون round-trip شبکه
- L2 اشتراک داده و کاهش تکرار fill

### معایب و هزینه‌ها

- L1 stale و مصرف RAM با تعداد replica
- L2 وابستگی شبکه و پیچیدگی invalidation دو سطحی

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| No Cache | تازگی و سادگی | بار بیشتر منبع |
| Distributed-only Redis | کنترل متمرکز و sharing | latency شبکه در هر hit |

## 6. Implementation — نحوه اجرا و کنترل ریسک

سیاست TTL و version هر لایه را ثبت کنید. در invalidate، stale L1 باید با version fence یا عمر مشخص رد شود و حساسیت داده در fallback لحاظ گردد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| update config در زمان قطع ارتباط یک instance از L2 | L1 پس از مهلت مجاز default امن/refresh داشته باشد و نسخه قدیمی در مسیر حساس استفاده نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر freshness سخت است یا working set بسیار کوچک، معماری ساده‌تر یا کنترل authoritative را ترجیح دهید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 03 — Local Flag Evaluation with Versioned Snapshots](../../c4/examples/03-feature-flags/ADR.md)
- [C4 30 — Atomic configuration generations with watch recovery](../../c4/examples/30-distributed-config-service/ADR.md)
- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [System Design 43 — Stable local feature evaluation and versioned releases](../../system-design/43-feature-flags-and-experimentation-ADR.md)

## تصمیم‌های مرتبط

[031 — Cache-Aside and Caching](031-cache-aside.md) · [032 — Redis as Shared Cache](032-redis.md) · [033 — Redis Cluster vs Sentinel](033-redis-cluster-vs-sentinel.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md) · [077 — Distributed Configuration Management](077-distributed-configuration.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
