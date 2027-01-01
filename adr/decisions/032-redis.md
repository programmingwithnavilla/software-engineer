<div dir="rtl">

# ADR-032 — Redis as Shared Cache

**انتخاب Redis به‌عنوان کش مشترک**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند نمونه سرویس به وضعیت مشتق مشترک، شمارنده یا lookup سریع نیاز دارند و حافظه محلی هر نمونه ممکن است متفاوت باشد.

## 2. Decision Drivers — معیارهای تصمیم

latency، working set، عملیات اتمیک تک کلید، دوام موردنیاز، هزینه حافظه و failure behavior.

## 3. Decision — چرا این انتخاب؟

Redis برای کش توزیع‌شده و ساختارهای داده سریع مناسب است وقتی state قابل rebuild یا قرارداد دوام و failover صریح دارد. منبع durable برای داده حساس مستقل تعریف شود.

### مثال تحلیلی

مثال: اگر ۵۰ instance برنامه هرکدام ۲۰ MB داده مرجع مشابه در حافظه نگه دارند، مجموع کپی L1 حدود یک GB است. L2 مشترک مصرف داده تکراری را کاهش می‌دهد اما hop شبکه دارد. با benchmark نسبت payload، hit ratio و p99 تصمیم بگیرید.

## 4. Consequences — مزایا و معایب

### مزایا

- ساختارهای داده و عملیات اتمیک مناسب lookup/counter
- کاهش latency خواندن مشترک

### معایب و هزینه‌ها

- قیمت RAM و eviction/hot key
- replication ناهمگام می‌تواند در failover مصرف یا داده اخیر را از دست بدهد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Local Cache | بدون فراخوانی شبکه | نسخه مستقل به ازای instance |
| Memcached | کش ساده key/value برای داده مشتق | فاقد مجموعه قابلیت‌های ساختاری/دوام مورد استفاده این تصمیم |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Memory budget و eviction policy را تعیین، observability hit/miss و latency اضافه کنید. عملیات حساس به loss از مخزن authoritative یا پروتکل دوام مناسب استفاده کنند.

Replication ناهمگام Redis و محدودیت تضمین write در failover را طبق [مستندات Replication](https://redis.io/docs/latest/manual/replication/) بررسی کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع primary Redis پس از مصرف سهمیه و cache miss حجیم | رفتار route حساس طبق policy و loss budget تعیین شود. درخواست‌ها از ظرفیت origin تجاوز نکنند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر state نیاز به دوام سخت مالی یا RPO صفر دارد، Redis را صرفاً با پیکربندی replication به مرجع قطعی تبدیل نکنید و گزینه transactional بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 03 — Local Flag Evaluation with Versioned Snapshots](../../c4/examples/03-feature-flags/ADR.md)
- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [System Design 26 — Atomic shared token bucket with bounded regional budgets](../../system-design/26-distributed-rate-limiter-ADR.md)
- [System Design 28 — Replayable scoring log and sorted-set read view](../../system-design/28-real-time-leaderboard-ADR.md)

## تصمیم‌های مرتبط

[031 — Cache-Aside and Caching](031-cache-aside.md) · [033 — Redis Cluster vs Sentinel](033-redis-cluster-vs-sentinel.md) · [034 — Local vs Distributed Cache](034-local-vs-distributed-cache.md) · [035 — Cache-Aside vs Write-Through vs Write-Behind](035-cache-write-policies.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md) · [038 — Distributed Rate Limiting](038-rate-limiting.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
