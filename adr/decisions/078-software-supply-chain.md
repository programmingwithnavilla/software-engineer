<div dir="rtl">

# ADR-078 — Supply Chain Security and Dependency Management

**مدیریت وابستگی و زنجیره تأمین نرم‌افزار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

نسخه کتابخانه یا image mutable و provenance نامعتبر می‌تواند build و deployment را غیرقابل بازتولید یا ناامن کند.

## 2. Decision Drivers — معیارهای تصمیم

artifact integrity، dependency pinning، vulnerability policy، provenance و امکان به‌روزرسانی سریع.

## 3. Decision — چرا این انتخاب؟

Dependencyها با lockfile و Artifact با digest ثابت و evidence ساخت انتخاب شوند. SBOM و policy gate برای ارزیابی ریسک و signer معتبر استفاده و استثنای محدود ثبت شود.

## 4. Consequences — مزایا و معایب

### مزایا

- build قابل تکرار و ردیابی ریسک
- شناسایی ورودی ناسازگار قبل از انتشار

### معایب و هزینه‌ها

- هزینه نگه‌داری scan/metadata و نیاز به rotation
- pinning بدون فرآیند patch می‌تواند نسخه قدیمی خطرناک نگه دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| استفاده latest tag | به‌روزرسانی سریع ظاهری | تغییر غیرقابل پیش‌بینی و rollback مبهم |
| Vendoring همه dependencyها | کنترل روی ورودی | هزینه patch و نگهداری بالا |

## 6. Implementation — نحوه اجرا و کنترل ریسک

lockfile review، digest verification، SBOM، provenance و gate policy را در CI و admission تعریف کنید. vulnerability یافته باید route remediation و استثنا زمان‌دار داشته باشد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Tag پس از تائید به digest دیگر اشاره کند و dependency ناسازگار وارد build شود | deployment از digest متفاوت بدون assessment معتبر رد شود و build lockfile نتیجه deterministic دهد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مدت patch طولانی یا policy false-denial بالاست، SLA remediation و معیار استثنا با تیم امنیت بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 29 — Content-addressed artifacts with guarded garbage collection](../../c4/examples/29-software-artifact-registry/ADR.md)
- [C4 44 — Hermetic action execution with content-addressed result reuse](../../c4/examples/44-remote-build-execution/ADR.md)
- [C4 53 — Digest-bound offline assessment with fresh admission checks](../../c4/examples/53-supply-chain-attestation/ADR.md)
- [C4 77 — جست‌وجوی قطعی با انتشار قید، عقب‌گرد و ورودی ثابت](../../c4/examples/77-dependency-resolution/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[071 — Containers vs Virtual Machines](071-containers-vs-vms.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md) · [079 — Secrets Management, KMS and Rotation](079-secrets-management-and-kms.md) · [084 — Encryption, Sensitive Data and Audit](084-data-encryption-and-privacy.md) · [090 — ORM vs Explicit SQL / Repository](090-orm-vs-sql.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
