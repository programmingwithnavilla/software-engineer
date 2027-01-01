<div dir="rtl">

# ADR-017 — Managed Key-Value / DynamoDB

**انتخاب DynamoDB و Key-Value مدیریت‌شده**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سرویس سبد خرید یا session به دسترسی سریع بر کلید و مقیاس خودکار همراه با عملیات کم نیاز دارد.

## 2. Decision Drivers — معیارهای تصمیم

query shape، consistency، هزینه درخواست، hot partition و وابستگی provider.

## 3. Decision — چرا این انتخاب؟

KV مدیریت‌شده برای عملیات مبتنی بر کلید با الگوی مشخص ارزیابی شود. در DynamoDB نمونه، partition key، capacity mode و قرارداد conditional write متناسب با بار انتخاب می‌شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- عملیات مدیریت کمتر و دسترسی بر کلید
- مقیاس افقی workload مناسب

### معایب و هزینه‌ها

- هزینه scan و query غیرهم‌سو با کلید
- وابستگی به provider و محدودیت hot key

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| PostgreSQL | قیدهای رابطه‌ای و SQL | مالک write مرکزی و نگهداری DB |
| Redis به‌عنوان کش | latency پایین برای state مشتق | دوام و persistence باید با نیاز منبع اصلی سازگار باشد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ابتدا access patternها، کلید اصلی، TTL و شرط نوشتن نسخه‌دار را طراحی کنید. هزینه steady و burst را با workload شبیه‌سازی کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو PUT هم‌زمان cart_version و spike روی یک کلید | نسخه نامعتبر رد شود، throttle طبق contract و هزینه پیک ثبت شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر query پیچیده یا یک کلید داغ غیرقابل تقسیم است، مدل کلید/ذخیره جایگزین را بررسی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 03 — Local Flag Evaluation with Versioned Snapshots](../../c4/examples/03-feature-flags/ADR.md)
- [C4 30 — Atomic configuration generations with watch recovery](../../c4/examples/30-distributed-config-service/ADR.md)
- [System Design 09 — Versioned durable cart and idempotent quantity updates](../../system-design/09-shopping-cart-ADR.md)
- [System Design 29 — Device-keyed telemetry and event-time state](../../system-design/29-iot-telemetry-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [016 — Cassandra / Wide-Column Store](016-cassandra.md) · [031 — Cache-Aside and Caching](031-cache-aside.md) · [024 — Database Sharding](024-database-sharding.md) · [099 — Managed Service vs Self-Hosted](099-managed-vs-self-hosted.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
