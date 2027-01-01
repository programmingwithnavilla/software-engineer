<div dir="rtl">

# ADR-066 — Multi-Region Active-Passive vs Active-Active

**معماری چندمنطقه‌ای و مالکیت نوشتن**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کاربران جهانی به latency محلی و سازمان به تاب‌آوری خرابی منطقه‌ای یا الزام جابه‌جایی داده نیاز دارند.

## 2. Decision Drivers — معیارهای تصمیم

RPO/RTO، فاصله شبکه، residency، conflict semantics و هزینه cross-region.

## 3. Decision — چرا این انتخاب؟

برای داده حساس با مالک single-writer از active-passive یا ownership per key استفاده کنید. active-active تنها برای داده با semantics merge یا coordination قوی مناسب است. data residency با سیاست سازمان هماهنگ شود.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش latency query محلی و تاب‌آوری منطقه‌ای
- انتخاب مالک write شفاف

### معایب و هزینه‌ها

- replication lag و cross-region latency
- cutover و reverse replication پیچیده و هزینه بالاتر

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Single Region + Backup DR | هزینه و consistency ساده‌تر | RTO در خرابی منطقه بیشتر |
| Active-Active کامل | write محلی بیشتر | conflict resolution و تضمین invariant سخت |

## 6. Implementation — نحوه اجرا و کنترل ریسک

route map نسل‌دار، replication watermark، fence و مانور failover را مستند کنید. قبل از write مقصد، ownership و data readiness تأیید شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| partition بین regionها و اولین write پس از cutover | source قدیمی write نگیرد، مقصد همه ACKهای قبلی طبق RPO داشته باشد و rollback فقط پس از تطبیق مسیر بازگشت. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر latency یا هزینه cross-region از ارزش کسب‌وکار بیشتر است، مدل read-local/write-owner یا active-passive مناسب‌تر می‌شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 19 — Verified Immutable Multi-region Backups](../../c4/examples/19-backup-recovery/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [C4 55 — Versioned purge with edge-local guard and origin coalescing](../../c4/examples/55-cdn-cache-invalidation/ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)
- [System Design 46 — Immutable remote backups and verified restoration](../../system-design/46-backup-and-disaster-recovery-ADR.md)

## تصمیم‌های مرتبط

[023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [024 — Database Sharding](024-database-sharding.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md) · [068 — Disaster Recovery and RPO/RTO](068-disaster-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
