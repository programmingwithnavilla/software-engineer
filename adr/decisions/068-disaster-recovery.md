<div dir="rtl">

# ADR-068 — Disaster Recovery and RPO/RTO

**برنامه Disaster Recovery**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پایداری، مقیاس و Observability
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

خرابی ناحیه، از دست رفتن کنترل‌پلین یا کلیدهای داده نیاز به بازیابی کل سرویس و وابستگی‌های آن دارد.

## 2. Decision Drivers — معیارهای تصمیم

RPO داده، RTO کسب‌وکار، ترتیب وابستگی‌ها، failure domain و هزینه محیط standby.

## 3. Decision — چرا این انتخاب؟

سطح DR با اهداف واقعی RPO/RTO انتخاب شود: Backup/Restore، Pilot Light، Warm Standby یا Hot Standby. فرآیند بازیابی identity، DNS، keys و داده با failover و fallback تمرین شود.

## 4. Consequences — مزایا و معایب

### مزایا

- برنامه عملیاتی و اولویت‌بندی منابع
- قابلیت سنجش زمان بازیابی

### معایب و هزینه‌ها

- هزینه آمادگی و drift محیط standby
- اجرای drill و هماهنگی چند تیم دشوار

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Backup/Restore | هزینه کمتر | زمان بازسازی طولانی‌تر |
| Hot Standby | RTO پایین‌تر در مدل مناسب | هزینه ظرفیت دائمی و سازگاری بیشتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

فهرست وابستگی و owner، RTO/RPO هر resource، credentials مستقل، route switch و کنترل write ownership در runbook ثبت شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع کامل region یا منع دسترسی primary در drill | سرویس مستقل به readiness کاربردی برسد، RTO/RPO واقعی اندازه‌گیری و اثر منبع old fenced باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

با تغییر اهمیت سرویس، شکست drill یا افزایش RPO/RTO، tier DR و runbook بازنگری شوند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 19 — Verified Immutable Multi-region Backups](../../c4/examples/19-backup-recovery/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 46 — Immutable remote backups and verified restoration](../../system-design/46-backup-and-disaster-recovery-ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)

## تصمیم‌های مرتبط

[065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [066 — Multi-Region Active-Passive vs Active-Active](066-multi-region-architecture.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
