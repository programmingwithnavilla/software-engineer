<div dir="rtl">

# ADR-083 — Multi-Tenant Data Isolation

**جداسازی داده در سامانه چندمستاجری**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — امنیت، هویت و جداسازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

SaaS برای چند سازمان مشترک اجرا می‌شود و query، cache و backup ممکن است داده یک Tenant را به دیگری نشان دهد.

## 2. Decision Drivers — معیارهای تصمیم

isolation، blast radius، noisy neighbor، residency، هزینه و restore per tenant.

## 3. Decision — چرا این انتخاب؟

جداسازی tenant به‌صورت shared schema با tenant key، schema per tenant یا DB/instance مستقل بر اساس ریسک، مقیاس و الزامات قراردادی انتخاب شود. tenant در auth context و کلیدهای storage/cache/index یکسان enforce گردد.

## 4. Consequences — مزایا و معایب

### مزایا

- تخصیص ظرفیت و isolation متناسب با مشتری
- کنترل ownership و قابلیت مدیریت tenant

### معایب و هزینه‌ها

- shared schema خطای فیلتر یا backup سخت‌تر
- DB جدا هزینه عملیات و migration بیشتر دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Shared schema با tenant_id | هزینه و provisioning کمتر | نیاز به دفاع چندلایه isolation و quota |
| DB per tenant | مرز storage و restore مستقل‌تر | هزینه نگه‌داری، pool و تعداد migration |

## 6. Implementation — نحوه اجرا و کنترل ریسک

tenant context معتبر، قید مرکب و فیلتر اجباری، scoped cache key، quota/budget و تست cross-tenant را تعریف کنید. migration tenant با route epoch انجام شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو tenant دارای شناسه رکورد یکسان، query و cache هم‌زمان و revoke دسترسی | هیچ داده یا snippet cross-tenant دیده نشود و tenant بزرگ budget دیگری را اشغال نکند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

تغییر ریسک داده، residency، tenant size یا نیاز restore مستقل می‌تواند جداسازی فیزیکی را توجیه کند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 02 — Versioned Tenant Authorization](../../c4/examples/02-tenant-identity/ADR.md)
- [C4 26 — Sealed append-only audit with derived search](../../c4/examples/26-multi-tenant-audit-log/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 19 — Tenant-aware ACL and versioned search index](../../system-design/19-multi-tenant-knowledge-base-ADR.md)
- [System Design 42 — Tenant-scoped authorization with immutable policy snapshots](../../system-design/42-multi-tenant-identity-platform-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [021 — Database per Service](021-database-per-service.md) · [022 — Shared Database / Shared Schema](022-shared-database.md) · [032 — Redis as Shared Cache](032-redis.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [081 — RBAC vs ABAC / Authorization Policies](081-rbac-vs-abac.md) · [084 — Encryption, Sensitive Data and Audit](084-data-encryption-and-privacy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
