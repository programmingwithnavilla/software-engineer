<div dir="rtl">

# ADR-009 — Strangler Fig Modernization

**مهاجرت تدریجی از Legacy**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

بازنویسی یک سامانه قدیمی بزرگ ریسک توقف و شکست گسترده دارد و چند قابلیت روزانه تغییر می‌کنند.

## 2. Decision Drivers — معیارهای تصمیم

سازگاری قرارداد قدیمی، migration data ownership، امکان rollback و اندازه اثر.

## 3. Decision — چرا این انتخاب؟

مسیرهای مستقل را پشت facade یا routing استخراج کنید و cutover هر قابلیت با مالک write واحد و مقایسه shadow انجام شود.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش دامنه ریسک مهاجرت
- امکان ارزش‌دهی و rollback تدریجی

### معایب و هزینه‌ها

- مدتی دو مسیر و هزینه نگه‌داری
- همگام‌سازی داده و تغییر مالکیت پیچیده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Big Bang Rewrite | تکامل به معماری تازه بدون دوره ابزار دوگانه | ریسک بالا و rollback دشوار |
| اصلاح درجا Legacy | کمترین تغییر عملیاتی | ممکن است محدودیت ساختاری باقی بماند |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ابتدا contract façade، مرز داده و معیار baseline را تعریف کنید. بعد از catch-up، writer قدیمی fenced و route نسل‌دار تغییر کند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| شکست در cutover پس از اولین write مسیر جدید | هیچ دو writer فعال نباشند و بازگشت تنها با تطبیق state یا reverse replay انجام شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر داده و رفتار قابل تفکیک نیستند، ابتدا ماژولار کردن کد و اصلاح ظرفیت Legacy انجام شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 35 — Fenced expand-contract schema migration](../../c4/examples/35-database-schema-migration-platform/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[002 — Modular Monolith](002-modular-monolith.md) · [003 — Microservices Architecture](003-microservices.md) · [021 — Database per Service](021-database-per-service.md) · [076 — Expand-Contract Database Migration](076-database-schema-migration.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
