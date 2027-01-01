<div dir="rtl">

# ADR-023 — Replication and Read Replicas

**Replication و Read Replica**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

خواندن پرترافیک primary را اشباع کرده یا خرابی یک node دسترس‌پذیری DB را کاهش می‌دهد.

## 2. Decision Drivers — معیارهای تصمیم

Read/write ratio، staleness، مدل دوام، RPO/RTO و failover.

## 3. Decision — چرا این انتخاب؟

Primary با replica همگام یا ناهمگام مطابق failure model طراحی شود. خواندن stale-tolerant به replica و خواندن حساس به primary یا proof freshness هدایت شود.

### مثال تحلیلی

مثال فرضی: در ۱۰ هزار درخواست در ثانیه و نسبت ۹۰٪ read، اگر ۸۰٪ خواندن‌ها stale-tolerant باشند، ۷۲۰۰ read/s قابلیت هدایت به replica دارند. بار primary هنوز شامل ۱۸۰۰ read/s و ۱۰۰۰ write/s و overhead replication خواهد بود.

## 4. Consequences — مزایا و معایب

### مزایا

- توزیع بار خواندن
- آمادگی failover و کاهش downtime

### معایب و هزینه‌ها

- replication lag و read-after-write race
- sync replication می‌تواند latency یا availability write را محدود کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| کش مشتق | کاهش بار read با latency پایین | داده stale و invalidation |
| Sharding | افزایش ظرفیت write و فضای داده | مرز تراکنش و عملیات پیچیده‌تر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ACK semantics، read routing، fenced failover، lag alert و backup مستقل تعریف شوند. synchronous/async بر اساس RPO و latency آزموده شوند.

در نمونه PostgreSQL، نحوه انتقال لاگ و synchronous replication بر زمان ACK و سناریوی فقدان داده اثر دارد. [مستندات Standby و Replication](https://www.postgresql.org/docs/current/warm-standby.html).

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| commit write سپس خواندن فوری و قطع primary | مسیر حساس داده معتبر نشان دهد و فقدان ACKشده طبق مدل خرابی و RPO پذیرفته شده اندازه‌گیری شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر write primary اشباع است، read replica درمان مستقیم نیست و partitioning/sharding باید جدا بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 19 — Verified Immutable Multi-region Backups](../../c4/examples/19-backup-recovery/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)
- [System Design 46 — Immutable remote backups and verified restoration](../../system-design/46-backup-and-disaster-recovery-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [012 — Oracle Database](012-oracle-database.md) · [024 — Database Sharding](024-database-sharding.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
