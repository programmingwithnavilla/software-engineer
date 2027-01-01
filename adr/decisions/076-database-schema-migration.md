<div dir="rtl">

# ADR-076 — Expand-Contract Database Migration

**مهاجرت Schema بدون توقف و Expand-Contract**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تغییر نام یا حذف ستون/جدول می‌تواند نسخه قدیم برنامه را هنگام rolling deploy بشکند و rollback را ناممکن کند.

## 2. Decision Drivers — معیارهای تصمیم

سازگاری نسخه‌ها، مدت lock، backfill rate، حجم DB، correctness و recoverability.

## 3. Decision — چرا این انتخاب؟

Expand ستون/ساختار جدید سازگار، Backfill نسخه‌دار و کنترل dual-read/write حسب نیاز، سپس Contract پس از اثبات خروج نسخه قبلی انتخاب شود.

## 4. Consequences — مزایا و معایب

### مزایا

- همزیستی نسخه‌ها و rollout تدریجی
- امکان pause و rollback قبل از destructive contract

### معایب و هزینه‌ها

- مدتی schema/logic مضاعف
- backfill، consistency و مراقبت operational هزینه دارند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Migration یک‌مرحله‌ای با downtime | پیاده‌سازی ساده و کوتاه | توقف خدمت و ریسک قفل |
| Copy and Switch | ایزولاسیون ساخت schema جدید | انتقال حجم بالا و cutover ownership |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Migration plan immutable، lock timeout، checkpoint backfill، validation count/checksum و gate صفر dependency نسخه قدیم تعریف شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع Worker بعد از DDL موفق و قبل از ثبت step همراه write concurrent | resume schema را استعلام کند و backfill داده تازه را overwrite نکند. Contract تا تأیید کامل مسدود بماند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

تغییر schema ناسازگار بعد از contract rollback فوری را محدود می‌کند و ممکن است restore/reverse migration لازم باشد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 35 — Fenced expand-contract schema migration](../../c4/examples/35-database-schema-migration-platform/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 25 — Version-guarded indexing and controlled alias swaps](../../system-design/25-enterprise-search-ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[021 — Database per Service](021-database-per-service.md) · [022 — Shared Database / Shared Schema](022-shared-database.md) · [026 — Index Strategy](026-database-indexing.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
