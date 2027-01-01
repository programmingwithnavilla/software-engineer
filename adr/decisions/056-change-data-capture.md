<div dir="rtl">

# ADR-056 — Change Data Capture (CDC)

**CDC و انتقال تغییرات دیتابیس**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پلتفرم داده و تحلیل
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

داده DB اصلی باید به جست‌وجو، انبار داده یا مقصد مهاجرت منتقل شود و polling updated_at حذف‌ها و وضعیت هم‌زمان را دقیق پوشش نمی‌دهد.

## 2. Decision Drivers — معیارهای تصمیم

ordering، offset پایدار، snapshot boundary، schema compatibility و retention log.

## 3. Decision — چرا این انتخاب؟

CDC مبتنی بر transaction log برای replay تغییرات DB انتخاب شود. snapshot و log offset باید مرز مشترک معتبر داشته باشند و sink با key/version و checkpoint هماهنگ شود.

## 4. Consequences — مزایا و معایب

### مزایا

- کشف insert/update/delete و lag کم
- عدم نیاز به scan مکرر منبع

### معایب و هزینه‌ها

- نگه‌داری log و schema change پیچیده
- semantics business event از تغییر ردیف همیشه قابل استخراج نیست

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Polling updated_at | ساده و بدون connector تخصصی | حذف‌ها و clock/race ممکن است گم شوند |
| Outbox business events | قرارداد business شفاف | تغییر کد منبع و publish relay لازم |

## 6. Implementation — نحوه اجرا و کنترل ریسک

snapshot consistent، position منبع، key ordering و replay retention را ثبت کنید. در schema ناسازگار قرنطینه و blocking وابستگی کلید تعریف شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Crash بعد از commit مقصد و پیش از offset و حذف رکورد در زمان snapshot | replay اثر مضاعف نسازد، snapshot+delta مقصد را همگرا کند و delete گم نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر lag به retention log نزدیک شود یا schema drift زیاد شود، backpressure، resnapshot و قرارداد evolution بازنگری گردد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 10 — Replayable CDC with Versioned Schema](../../c4/examples/10-cdc-pipeline/ADR.md)
- [C4 35 — Fenced expand-contract schema migration](../../c4/examples/35-database-schema-migration-platform/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 30 — Source-offset CDC with versioned sink writes](../../system-design/30-cdc-data-pipeline-ADR.md)

## تصمیم‌های مرتبط

[046 — Apache Kafka / Partitioned Log](046-kafka.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [053 — Schema Registry and Compatibility](053-schema-registry.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [055 — Batch vs Stream Processing](055-batch-vs-stream-processing.md) · [076 — Expand-Contract Database Migration](076-database-schema-migration.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
