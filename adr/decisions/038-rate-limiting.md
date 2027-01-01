<div dir="rtl">

# ADR-038 — Distributed Rate Limiting

**محدودسازی نرخ و سهمیه**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کاربر یا tenant پرترافیک می‌تواند ظرفیت API، provider یا بودجه منابع مشترک را از بین ببرد.

## 2. Decision Drivers — معیارهای تصمیم

fairness، burst، سقف سخت یا نرخ میانگین، partition و latency.

## 3. Decision — چرا این انتخاب؟

Token Bucket برای کنترل نرخ متوسط و burst مناسب است. اگر سقف سخت یا quota مالی نیاز است، counter یا reservation اتمیک در مرجع معتبر یا بودجه محدود تقسیم‌شده استفاده شود.

### مثال تحلیلی

مثال: Token Bucket با ظرفیت ۱۰۰ و refill نرخ ۱۰ token/s در حالت پر، اجازه burst صد درخواست می‌دهد و نرخ پایدار بلندمدت ۱۰/s است. این الگوریتم سقف سخت ۱۰۰ درخواست در هر پنجره ثابت یا یک دقیقه را تضمین نمی‌کند.

## 4. Consequences — مزایا و معایب

### مزایا

- حفاظت ظرفیت shared resource
- سهمیه منعطف و امکان Retry-After

### معایب و هزینه‌ها

- state مشترک و hot keys
- در failover ممکن است overshoot یا deny رخ دهد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Fixed/Sliding Window | کنترل شمار رخداد در پنجره | مرز زمانی یا حافظه بیشتر |
| Local limiter | تأخیر کم و استقلال instance | جمع سهمیه کل با تعداد نمونه‌ها تغییر می‌کند |

## 6. Implementation — نحوه اجرا و کنترل ریسک

key از هویت احراز شده و مسیر ساخته شود. الگوریتم، refill clock، burst، HTTP behavior و fail-open محدود یا fail-closed بر حساسیت مسیر ثابت گردد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو replica یک tenant را هم‌زمان نزدیک سقف صدا بزنند و Redis timeout شود | مصرف مطابق الگوریتم و failure policy باشد و مقصد حساس بعد از شکست مجوز quota فراخوانی نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر سقف سخت حتی در partition الزامی است، مخزن یا تقسیم بودجه با proof consistency بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 25 — Versioned entitlements with transactional quotas](../../c4/examples/25-contract-entitlement-service/ADR.md)
- [C4 57 — Deadline-driven parallel bidding with atomic budget holds](../../c4/examples/57-programmatic-ad-auction/ADR.md)
- [System Design 26 — Atomic shared token bucket with bounded regional budgets](../../system-design/26-distributed-rate-limiter-ADR.md)
- [C4 61 — Deterministic rule pricing with transactional redemption hold](../../c4/examples/61-promotion-coupon-redemption/ADR.md)

## تصمیم‌های مرتبط

[032 — Redis as Shared Cache](032-redis.md) · [033 — Redis Cluster vs Sentinel](033-redis-cluster-vs-sentinel.md) · [039 — Distributed Lock, Lease and Fencing](039-distributed-lock-and-fencing.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
