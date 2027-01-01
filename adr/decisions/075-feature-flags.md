<div dir="rtl">

# ADR-075 — Feature Flags and Progressive Delivery

**Feature Flag و انتشار تدریجی قابلیت**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

قابلیت تازه می‌خواهد مستقل از deploy کد برای گروهی از کاربران فعال و در صورت خطا سریع متوقف شود.

## 2. Decision Drivers — معیارهای تصمیم

latency ارزیابی، cohort stability، policy freshness، audit و cleanup flag.

## 3. Decision — چرا این انتخاب؟

Control Plane نسخه‌دار و SDK ارزیابی محلی با stable hash برای rollout و آزمایش انتخاب شود. Kill switch حساس default و سقف staleness مشخص داشته باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- جدایی deploy از release
- کنترل cohort و rollback سریع rule

### معایب و هزینه‌ها

- انباشت flag debt و تست ترکیب قواعد
- نسخه stale، تخصیص متغیر یا policy misconfiguration

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Deploy نسخه جدا | state ساده و همه قابلیت هم‌نسخه | rollback کل release و سرعت کمتر کنترل واحد |
| Remote Evaluation در هر call | تازگی authoritative | latency و dependency در مسیر درخواست |

## 6. Implementation — نحوه اجرا و کنترل ریسک

owner، expiry flag، version، environment، hash salt و آمار exposure تعریف شود. flag قدیمی بعد از تکمیل rollout حذف گردد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| SDK آفلاین و kill switch حساس تغییر کند | در پایان TTL، default امن اعمال و rollback rules با generation تازه ارزیابی شود. cohort ثابت از یک policy تکراری نتیجه یکسان بگیرد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

وقتی flag نیازمند ابطال قطعی هم‌زمان است، evaluation authoritative برای همان مسیر ارزیابی شود؛ تعداد flagهای قدیمی پایش گردد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 03 — Local Flag Evaluation with Versioned Snapshots](../../c4/examples/03-feature-flags/ADR.md)
- [C4 30 — Atomic configuration generations with watch recovery](../../c4/examples/30-distributed-config-service/ADR.md)
- [C4 74 — بازمحاسبهٔ سهم کاربر و انتشار گزارش نسخه‌دار](../../c4/examples/74-experiment-attribution/ADR.md)
- [System Design 43 — Stable local feature evaluation and versioned releases](../../system-design/43-feature-flags-and-experimentation-ADR.md)

## تصمیم‌های مرتبط

[034 — Local vs Distributed Cache](034-local-vs-distributed-cache.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [070 — Observability, SLI/SLO and Tracing](070-observability-sli-slo-tracing.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md) · [077 — Distributed Configuration Management](077-distributed-configuration.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
