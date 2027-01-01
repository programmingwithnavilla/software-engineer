<div dir="rtl">

# ADR-033 — Redis Cluster vs Sentinel

**انتخاب Cache Cluster، Redis Cluster یا Sentinel**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

working set یا throughput از ظرفیت Primary Redis عبور می‌کند یا تیم به failover خودکار نیاز دارد. نیاز HA و نیاز شاردینگ یکسان نیستند.

## 2. Decision Drivers — معیارهای تصمیم

اندازه RAM، نرخ درخواست، hot key، cross-slot operations، RPO کش/شمارنده و عملیات cluster.

## 3. Decision — چرا این انتخاب؟

اگر یک Primary از نظر RAM و throughput کافی است، Sentinel با replication برای HA غیرشاردشده بررسی شود. اگر داده و write به چند مالک نیاز دارند، Redis Cluster با hash slot و Replica برای shardها انتخاب شود.

### مثال تحلیلی

مثال فرضی: working set برابر ۶۰ GB است و ظرفیت امن قابل استفاده هر Primary طبق benchmark برابر ۲۰ GB است. حداقل ۳ Primary لازم می‌شود. با یک Replica برای هر shard، ۶ node و حداقل حدود ۱۲۰ GB ظرفیت داده خام در مجموع پیش‌بینی می‌شود. سربار allocator، fragmentation، persistence، rebalancing، skew و spare capacity جدا محاسبه شوند. اگر working set فقط ۱۰ GB و یک Primary از نظر write کافی است، Sentinel برای نیاز HA ساده‌تر است.

## 4. Consequences — مزایا و معایب

### مزایا

- Cluster ظرفیت حافظه و write را میان shardها پخش می‌کند
- Replica و failover دسترس‌پذیری را طبق مدل خرابی بهبود می‌دهند

### معایب و هزینه‌ها

- multi-key operation به هم‌مکانی کلیدها وابسته است و hot key یک shard داغ می‌ماند
- rebalance و failover و replication lag پیچیدگی و احتمال فقدان write دارند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Sentinel + Primary/Replica | HA ساده برای dataset یک Primary | افزایش write و ظرفیت dataset از یک Primary حاصل نمی‌شود |
| Client-side sharding یا چند instance مستقل | کنترل تقسیم بار کاربردی | جابجایی و failover مسئولیت برنامه یا کنترلر است |
| یک Primary بدون Replica | هزینه و عملیات کمتر برای کش توسعه/قابل بازسازی | قطع node به cold cache یا خطا می‌انجامد و HA ندارد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Redis Cluster فضای کلید را به 16384 hash slot تقسیم می‌کند و مالکیت slotها را به Primaryها واگذار می‌کند. کلاینت باید cluster-aware و قادر به مدیریت redirect و جابه‌جایی slot باشد. shard key یا hash tag را فقط برای کلیدهایی که اتمیک باید هم‌مکان باشند انتخاب کنید. بودجه حافظه، Replica جدا از failure domain و مسیر failover client آزموده شود. Sentinel شارد ایجاد نمی‌کند. [مستندات Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) و [Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/).

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع Primary یک shard و انتقال slot هنگام بار ترکیبی | کلاینت route تازه را بازیابی کند، عملیات cross-slot طبق قرارداد مدیریت، p99 و فقدان write/counter اندازه‌گیری و بودجه origin رعایت شود. |
| یک hot key چند برابر بقیه بار داشته باشد | ظرفیت همان shard، hit ratio و p99 اندازه‌گیری شود. افزایش shard تنها وقتی پذیرفته شود که کمی‌سازی بار نشان دهد کلیدها واقعاً قابل توزیع‌اند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مشکل صرفاً HA است و ظرفیت یک Primary کافی است، هزینه Cluster را توجیه کنید. اگر hot key واحد گلوگاه است، شارد بیشتر لزوماً آن را حل نمی‌کند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [C4 55 — Versioned purge with edge-local guard and origin coalescing](../../c4/examples/55-cdn-cache-invalidation/ADR.md)
- [System Design 26 — Atomic shared token bucket with bounded regional budgets](../../system-design/26-distributed-rate-limiter-ADR.md)

## تصمیم‌های مرتبط

[024 — Database Sharding](024-database-sharding.md) · [031 — Cache-Aside and Caching](031-cache-aside.md) · [032 — Redis as Shared Cache](032-redis.md) · [034 — Local vs Distributed Cache](034-local-vs-distributed-cache.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
