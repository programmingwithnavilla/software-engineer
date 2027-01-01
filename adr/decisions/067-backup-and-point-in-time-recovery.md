<div dir="rtl">

# ADR-067 — Backup, PITR and Restore Verification

**Backup و Point-in-Time Recovery**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

replica خطای حذف داده یا corruption منطقی را هم بازتولید می‌کند و بازیابی نیاز به نسخه تاریخی قابل اعتماد دارد.

## 2. Decision Drivers — معیارهای تصمیم

RPO، RTO، retention، consistency snapshot، دسترسی کلید و هزینه restore.

## 3. Decision — چرا این انتخاب؟

Backup دوره‌ای کامل/افزایشی همراه log برای PITR متناسب با موتور انتخاب شود. نسخه immutable دور از failure domain و restore drill دوره‌ای لازم است.

### مثال تحلیلی

مثال: Snapshot در ساعت ۰۰:۰۰ و WAL/log پیوسته تا ۱۰:۳۵ ثبت شده است. حذف داده در ۱۰:۳۰ رخ دهد، بازیابی آزمایشی به ۱۰:۲۹ و بررسی سلامت برنامه نقطه قابل قبول را مشخص می‌کند.

## 4. Consequences — مزایا و معایب

### مزایا

- بازیابی خطای منطقی و نسخه تاریخی
- امکان سنجش RPO/RTO واقعی

### معایب و هزینه‌ها

- هزینه نگهداری و انتقال
- زنجیره incremental و کلید گم‌شده می‌توانند restore را ناممکن کنند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Snapshot تنها | بازیابی ساده در زمان ثبت | RPO محدود به دوره snapshot |
| Replication تنها | failover سریع node | حذف ورودی اشتباه ممکن است تکثیر شود |

## 6. Implementation — نحوه اجرا و کنترل ریسک

backup manifest، consistency point، checksum، dependency chain و کلید بازیابی مستقل ثبت شوند. restore در محیط ایزوله و با آزمون کاربردی سنجیده شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| حذف عمدی رکورد آزمایشی و خرابی copy آخر | بازیابی به نقطه زمانی قبل از خطا از زنجیره کامل، RPO/RTO و صحت قیدها اندازه‌گیری شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

شکست drill، سن backup معتبر یا تغییر retention منجر به بازنگری policy شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 19 — Verified Immutable Multi-region Backups](../../c4/examples/19-backup-recovery/ADR.md)
- [C4 35 — Fenced expand-contract schema migration](../../c4/examples/35-database-schema-migration-platform/ADR.md)
- [C4 48 — Optimistic snapshot commit with immutable manifests](../../c4/examples/48-transactional-data-lake-catalog/ADR.md)
- [System Design 46 — Immutable remote backups and verified restoration](../../system-design/46-backup-and-disaster-recovery-ADR.md)

## تصمیم‌های مرتبط

[023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [024 — Database Sharding](024-database-sharding.md) · [025 — Table Partitioning](025-table-partitioning.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [066 — Multi-Region Active-Passive vs Active-Active](066-multi-region-architecture.md) · [068 — Disaster Recovery and RPO/RTO](068-disaster-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
