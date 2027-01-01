<div dir="rtl">

# ADR-065 — High Availability and Fenced Failover

**HA و Failover بدون Split-Brain**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

از دسترس خارج شدن node نباید عملیات پذیرفته‌شده را به وضعیت دو مالک یا از دست رفتن غیرمجاز داده تبدیل کند.

## 2. Decision Drivers — معیارهای تصمیم

RPO/RTO، failure domain، health/quorum، fencing و هزینه replica.

## 3. Decision — چرا این انتخاب؟

HA برای failure model مشخص طراحی شود. replica در failure domainهای جدا و leader election/quorum یا کنترل مالکیت معتبر، همراه fencing مسیر write و health واقعی لازم‌اند.

### مثال تحلیلی

مثال فرضی: SLO دوام برابر RPO حداکثر ۵ ثانیه و RTO زیر ۱ دقیقه است. هر مانور باید فاصله آخرین commit قابل بازیابی تا خرابی و زمان از تشخیص تا بازگشت readiness معتبر را ثبت کند؛ این اعداد از نوع replica به‌تنهایی تضمین نمی‌شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش downtime و بازیابی کنترل‌شده
- محدودسازی خرابی single-node

### معایب و هزینه‌ها

- هزینه ظرفیت اضافه و replication
- false failover و خطر split-brain یا loss write در مدل async

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Manual Failover ساده | کنترل انسانی و عملیات کمتر | RTO طولانی‌تر و وابستگی به اپراتور |
| Multi-Region Active-Active | latency محلی و تحمل برخی خرابی منطقه‌ای | conflict resolution و هزینه زیاد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

مرز ACK، مدل از کار افتادن تعداد node، مالک epoch و نگه‌داری replica را ثبت کنید. failover drill با قطع شبکه و writer stale انجام شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Primary پس از آخرین write ACKشده قطع و سپس node قدیمی reconnect شود | تنها مالک معتبر write کند و RPO/RTO واقعی طبق مدل خرابی ثبت شوند. از دست رفتن write بیش از بودجه مجاز رخ ندهد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

تغییر مدل خرابی یا سخت‌تر شدن RPO/RTO، replication/topology و رویه promotion را بازنگری می‌خواهد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 19 — Verified Immutable Multi-region Backups](../../c4/examples/19-backup-recovery/ADR.md)
- [C4 31 — Quorum leases and resource-side fencing](../../c4/examples/31-distributed-lock-coordination/ADR.md)
- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 46 — Immutable remote backups and verified restoration](../../system-design/46-backup-and-disaster-recovery-ADR.md)

## تصمیم‌های مرتبط

[023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [039 — Distributed Lock, Lease and Fencing](039-distributed-lock-and-fencing.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md) · [066 — Multi-Region Active-Passive vs Active-Active](066-multi-region-architecture.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md) · [068 — Disaster Recovery and RPO/RTO](068-disaster-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
