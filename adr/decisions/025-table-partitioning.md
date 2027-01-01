<div dir="rtl">

# ADR-025 — Table Partitioning

**پارتیشن‌بندی جدول**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

جدول رخداد حجیم روزانه رشد می‌کند و پاک‌سازی تاریخچه و query بازه زمانی روی کل جدول هزینه زیادی دارد.

## 2. Decision Drivers — معیارهای تصمیم

partition key، pruning، retention، unique constraints و lifecycle index.

## 3. Decision — چرا این انتخاب؟

پارتیشن‌بندی زمانی یا کلیدمحور در موتور داده موجود برای نگهداری و queryهای قابل pruning انتخاب شود. پارتیشن‌بندی منطقی از شاردینگ nodeهای جدا متمایز است.

## 4. Consequences — مزایا و معایب

### مزایا

- حذف/آرشیو بازه‌های قدیمی و query محدود سریع‌تر
- مدیریت index و فضای هر پارتیشن

### معایب و هزینه‌ها

- query فاقد کلید می‌تواند همه پارتیشن‌ها را بخواند
- تعداد زیاد پارتیشن و قیود uniqueness نیازمند طراحی است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Index بدون partition | سادگی و query هدفمند | عملیات retention حجیم سخت‌تر |
| Sharding | توزیع ظرفیت بین nodeها | مهاجرت و query توزیع‌شده پیچیده |

## 6. Implementation — نحوه اجرا و کنترل ریسک

اندازه بازه پارتیشن را از حجم و query range انتخاب کنید. index و unique constraint میان پارتیشن‌ها مطابق موتور و invariant بررسی شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| ورود داده دیررس به پارتیشن قدیمی هم‌زمان با drop retention | مطابق سیاست دیرکرد رد/آرشیو شود و query معتبر با pruning در هدف latency بماند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

وقتی workload فاقد فیلتر partition key است یا بازه‌های بسیار کوچک ساخت metadata را سنگین می‌کنند، طرح partition بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 11 — Revisioned Event-time Meter Billing](../../c4/examples/11-smart-meter/ADR.md)
- [C4 26 — Sealed append-only audit with derived search](../../c4/examples/26-multi-tenant-audit-log/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [System Design 20 — Event-time rollups with versioned late corrections](../../system-design/20-event-analytics-dashboard-ADR.md)
- [System Design 29 — Device-keyed telemetry and event-time state](../../system-design/29-iot-telemetry-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [024 — Database Sharding](024-database-sharding.md) · [026 — Index Strategy](026-database-indexing.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
