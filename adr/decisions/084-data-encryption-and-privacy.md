<div dir="rtl">

# ADR-084 — Encryption, Sensitive Data and Audit

**رمزنگاری، داده حساس و Audit**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — امنیت، هویت و جداسازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

مدارک، شناسه‌ها یا credentialها در دیتابیس، backup، log و جریان شبکه منتشر می‌شوند و سطح دسترسی بیش از نیاز خطر افشا ایجاد می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

data classification، threat model، access scope، key ownership، retention و auditability.

## 3. Decision — چرا این انتخاب؟

رمزنگاری انتقال و ذخیره مناسب threat model همراه مدیریت کلید مستقل و کمینه‌سازی داده انتخاب شود. برای فیلد حساس encryption/tokenization بر اساس کاربرد و query requirements ارزیابی شود. audit با داده حداقلی و حفاظت مستقل داشته باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش سطح افشا در ذخیره و انتقال
- دسترسی قابل پیگیری و retention کنترل‌شده

### معایب و هزینه‌ها

- هزینه rotation و latency/CPU رمزنگاری
- جست‌وجو و حذف داده نسخه‌دار دشوارتر، encryption جای authorization را نمی‌گیرد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| رمزنگاری دیسک تنها | عملیات ساده‌تر | اپلیکیشن دارای دسترسی می‌تواند متن را بخواند |
| Field-level encryption/tokenization | کاهش دسترسی به مقدار کامل | فیلتر، ایندکس، backup و کلید پیچیده‌تر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

data inventory، طبقه‌بندی فیلد، مسیر least privilege و redaction را مشخص کنید. کلید backup قابل بازیابی در failure domain لازم حفظ شود و حذف داده در replay/restore لحاظ گردد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دسترسی غیرمجاز به فایل backup/log و بازیابی پس از revoke key | داده خارج از scope خوانده نشود، audit plaintext نداشته باشد و بازیابی مجاز با کلید معتبر آزموده شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر طبقه‌بندی، retention یا risk سازمان تغییر کند، سیاست key lifecycle و access boundary را با مالک امنیت بازنگری کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 22 — Versioned KYC evidence and durable review](../../c4/examples/22-kyc-case-management/ADR.md)
- [C4 26 — Sealed append-only audit with derived search](../../c4/examples/26-multi-tenant-audit-log/ADR.md)
- [C4 27 — Inventory-driven erasure with explicit completion](../../c4/examples/27-privacy-erasure-orchestration/ADR.md)
- [C4 51 — JIT privileged access through fenced session proxy](../../c4/examples/51-privileged-access-broker/ADR.md)
- [C4 67 — Immutable result revisions with authorized release and correction events](../../c4/examples/67-clinical-lab-result-delivery/ADR.md)
- [System Design 38 — Scoped consent checks with short-lived caching](../../system-design/38-open-banking-consent-ADR.md)
- [System Design 08 — Quarantined uploads and short-lived authorized download](../../system-design/08-document-sharing-ADR.md)

## تصمیم‌های مرتبط

[067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md) · [069 — Centralized Structured Logging](069-centralized-logging.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md) · [079 — Secrets Management, KMS and Rotation](079-secrets-management-and-kms.md) · [080 — OAuth 2.0, OpenID Connect and Session](080-oauth-oidc-session.md) · [081 — RBAC vs ABAC / Authorization Policies](081-rbac-vs-abac.md) · [083 — Multi-Tenant Data Isolation](083-multi-tenant-isolation.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
