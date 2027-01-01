<div dir="rtl">

# ADR-092 — Java / Spring Boot

**انتخاب Java و Spring Boot**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سامانه enterprise با منطق دامنه پیچیده، integration پیام‌رسان و transaction framework آشنا نیاز به نگه‌داری بلندمدت دارد.

## 2. Decision Drivers — معیارهای تصمیم

مهارت JVM، ecosystem، throughput، memory و بهره‌برداری.

## 3. Decision — چرا این انتخاب؟

Java/Spring Boot برای سرویس سازمانی با کتابخانه و تجربه تیم مناسب ارزیابی شود. انتخاب execution model، ORM، asynchronous processing و نسخه JVM بر اساس بار و قابلیت پشتیبانی باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- اکوسیستم تراکنش، امنیت و integration گسترده
- ابزار profiling و مهندسی domain بالغ

### معایب و هزینه‌ها

- مصرف پایه memory و startup بسته به runtime/framework
- آزمایش query، thread pool و dependencyها ضروری است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| .NET/ASP.NET Core | typed و اکوسیستم enterprise | تفاوت مهارت، stack و deployment |
| Go | runtime و concurrency متفاوت برای سرویس کوچک | کتابخانه‌ها و الگوهای سازمانی باید مقایسه شوند |

## 6. Implementation — نحوه اجرا و کنترل ریسک

runtime پشتیبانی‌شده، محدودیت thread/pool، transaction boundary، readiness و GC metrics را مشخص کنید. از ORM هنگامی که query plan مهم است بازبینی واقعی انجام دهید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| موج request با ۲۰٪ dependency کند و transaction DB | tail latency، pool saturation، memory و صحت commit در بار POC مقایسه شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر startup/memory یا ابزار پشتیبانی برای workload مشکل است، تنظیم JVM، framework سبک‌تر یا technology دیگر ارزیابی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 02 — Versioned Tenant Authorization](../../c4/examples/02-tenant-identity/ADR.md)
- [C4 04 — Durable Job Execution with Leases and Fencing](../../c4/examples/04-job-scheduler/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [C4 62 — Versioned subscription timeline with immutable period invoices](../../c4/examples/62-subscription-billing-proration/ADR.md)
- [System Design 32 — Persistent payment attempts with UNKNOWN reconciliation](../../system-design/32-payment-orchestration-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [012 — Oracle Database](012-oracle-database.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [090 — ORM vs Explicit SQL / Repository](090-orm-vs-sql.md) · [091 — .NET / ASP.NET Core](091-dotnet-aspnet-core.md) · [095 — Go / Golang Services](095-go-services.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
