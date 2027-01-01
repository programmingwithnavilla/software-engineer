<div dir="rtl">

# ADR-077 — Distributed Configuration Management

**مدیریت Configuration نسخه‌دار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند نمونه برنامه تنظیمات متفاوت دارند و تغییر دستی config موجب drift و مشکل rollback می‌شود.

## 2. Decision Drivers — معیارهای تصمیم

freshness، validation، secret separation، rollout cohort و version integrity.

## 3. Decision — چرا این انتخاب؟

Configuration Control Plane با snapshot immutable و generation انتشار افزایشی، validation schema و atomically applied cache در client طراحی شود. secretها با مرجع جدا مدیریت شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- پایش نسخه فعال و کاهش drift
- انتشار کنترل‌شده و بازگشت محتوا

### معایب و هزینه‌ها

- وابستگی control plane و staleness client
- نیاز به schema، validation و مدیریت توافق نسخه‌ها

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Environment Variables ثابت در deploy | سادگی و isolation per-release | تغییر نیازمند rollout برنامه |
| استعلام DB در هر request | تازگی بالنسبه بالا | latency و availability وابسته به config DB |

## 6. Implementation — نحوه اجرا و کنترل ریسک

scope namespace/environment، generation و content digest تعریف و rollback نسخه جدید با محتوای سالم قبلی ایجاد کنید. default ایمن برای config حساس لازم است.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| گم‌شدن delta و دریافت generation قدیمی پس از جدید | Client rollback عددی نکند، snapshot کامل معتبر بگیرد و stale config حساس از مهلت مجاز عبور نکند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تنظیم مربوط به داده حساس نیاز به بررسی قطعی هر عملیات دارد، مسیر authoritative جدا از cache config ارزیابی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 03 — Local Flag Evaluation with Versioned Snapshots](../../c4/examples/03-feature-flags/ADR.md)
- [C4 30 — Atomic configuration generations with watch recovery](../../c4/examples/30-distributed-config-service/ADR.md)
- [C4 50 — Versioned control-plane snapshots with autonomous proxies](../../c4/examples/50-service-mesh-control-plane/ADR.md)
- [C4 76 — توقف خودکار هر موج بر اساس سلامت مدل و بازگشت محلی](../../c4/examples/76-device-ota/ADR.md)
- [C4 39 — Versioned DNS zones and atomic edge snapshots](../../c4/examples/39-managed-dns-platform/ADR.md)
- [System Design 10 — Bounded recurrence expansion and versioned reminders](../../system-design/10-personal-calendar-ADR.md)

## تصمیم‌های مرتبط

[034 — Local vs Distributed Cache](034-local-vs-distributed-cache.md) · [036 — Cache Invalidation and Stampede Protection](036-cache-invalidation-and-stampede.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [075 — Feature Flags and Progressive Delivery](075-feature-flags.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md) · [079 — Secrets Management, KMS and Rotation](079-secrets-management-and-kms.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
