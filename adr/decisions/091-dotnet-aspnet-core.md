<div dir="rtl">

# ADR-091 — .NET / ASP.NET Core

**انتخاب .NET و ASP.NET Core**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تیم backend سازمانی به سرویس typed، API، async I/O، integration دیتابیس و ابزار پشتیبانی نیاز دارد.

## 2. Decision Drivers — معیارهای تصمیم

مهارت C#، ecosystem، deployment target، کتابخانه domain و هزینه نگه‌داری.

## 3. Decision — چرا این انتخاب؟

.NET/ASP.NET Core برای workload سازمانی وقتی تیم و integrationهای واقعی آن را پشتیبانی می‌کنند مناسب است. انتخاب با PoC HTTP، ORM/SQL و profiling بر بار هدف انجام شود.

## 4. Consequences — مزایا و معایب

### مزایا

- Type system و ابزار توسعه/observability قوی
- پشتیبانی async و اکوسیستم API و DB

### معایب و هزینه‌ها

- هزینه یادگیری در تیم متفاوت
- انتخاب مدل hosting، GC و query ناشی از کتابخانه روی latency اثر دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Java/Spring | اکوسیستم enterprise وسیع و JVM | تفاوت مهارت/هزینه migration |
| Go یا Node.js | مدل توسعه متفاوت برای سرویس I/O | قابلیت‌های domain و پشتیبانی سازمان باید مقایسه شود |

## 6. Implementation — نحوه اجرا و کنترل ریسک

نسخه runtime پشتیبانی‌شده، dependency DI، CancellationToken، connection pool و خطاهای async را مشخص کنید. benchmark release build روی workload حقیقی اجرا شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| API پرترافیک با I/O کند و cancellation هم‌زمان | p95/p99، throughput، مصرف حافظه و error budget با baseline فناوری‌ها مقایسه شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر runtime/کتابخانه لازم یا مهارت و هزینه عملیات برآورده نمی‌شود، migration یا polyglot محدود بر اساس مالکیت بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 83 — Conditional Workflow with Idempotent Reimbursement](../../c4/examples/83-expense/ADR.md)
- [C4 87 — Atomic Double-entry Ledger for Wallet Transfers](../../c4/examples/87-wallet/ADR.md)
- [System Design 04 — Ticket state machine with optimistic concurrency](../../system-design/04-help-desk-ticketing-ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [012 — Oracle Database](012-oracle-database.md) · [013 — Microsoft SQL Server](013-sql-server.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [090 — ORM vs Explicit SQL / Repository](090-orm-vs-sql.md) · [092 — Java / Spring Boot](092-java-spring-boot.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
