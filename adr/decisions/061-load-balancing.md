<div dir="rtl">

# ADR-061 — Load Balancing and Service Discovery

**Load Balancer و توزیع بار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند instance خدمت‌رسان هستند و توزیع نامتوازن یا ارسال درخواست به node خراب latency و خطا را افزایش می‌دهد.

## 2. Decision Drivers — معیارهای تصمیم

تقسیم connection/request، health، session affinity، locality و failure domain.

## 3. Decision — چرا این انتخاب؟

L7 balancing برای HTTP routing و policy، L4 برای مسیر transport و connectionهای طولانی ارزیابی شوند. instanceهای stateless با discovery و health/readiness معتبر مسیریابی شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- توزیع ظرفیت و خارج کردن instance ناسالم
- استقلال کلاینت از آدرس instance

### معایب و هزینه‌ها

- health false-positive و connection draining پیچیده
- affinity ممکن است skew و bottleneck ایجاد کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| DNS Round Robin | پیاده‌سازی ساده و نزدیک لایه naming | TTL و cache DNS واکنش خرابی را محدود می‌کنند |
| Client-side Load Balancing | کنترل در کتابخانه client و mesh | وابستگی به discovery، metadata و SDK |

## 6. Implementation — نحوه اجرا و کنترل ریسک

readiness از liveness جدا باشد. draining و timeout اتصال، load algorithm و محدودیت sticky session را مشخص کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع node با connection فعال و ایجاد موج traffic به node جدید | درخواست تازه به node ناسالم نرود، draining طبق contract انجام شود و skew/p99 سنجیده شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر توزیع بار بین region یا stateful shard است، routing مالکیت state و locality از balancing عمومی جدا طراحی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 50 — Versioned control-plane snapshots with autonomous proxies](../../c4/examples/50-service-mesh-control-plane/ADR.md)
- [C4 75 — ارسال انتخابی لایه‌ها در SFU با بودجهٔ مستقل گیرنده](../../c4/examples/75-live-conferencing-sfu/ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)
- [C4 39 — Versioned DNS zones and atomic edge snapshots](../../c4/examples/39-managed-dns-platform/ADR.md)

## تصمیم‌های مرتبط

[023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [037 — CDN and Edge Caching](037-cdn-edge-caching.md) · [044 — API Gateway](044-api-gateway.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [072 — Kubernetes vs Simpler Orchestration](072-kubernetes-or-alternatives.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
