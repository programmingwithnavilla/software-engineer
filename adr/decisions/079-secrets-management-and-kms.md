<div dir="rtl">

# ADR-079 — Secrets Management, KMS and Rotation

**مدیریت Secret، KMS و چرخش کلید**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — امنیت، هویت و جداسازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کلیدها و رمز DB در config یا کد ثابت پخش شده‌اند و revoke یا rotation دشوار است.

## 2. Decision Drivers — معیارهای تصمیم

scope، workload identity، TTL، audit بدون plaintext، rotation overlap و recovery.

## 3. Decision — چرا این انتخاب؟

Secret store همراه KMS/HSM برای کنترل کلید و workload identity انتخاب شود. credential در صورت پشتیبانی کوتاه‌عمر، نسخه‌دار و با rotation/revocation قابل ردیابی باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش راز بلندمدت و کنترل متمرکز مجوز
- audit و rotation قابل پیگیری

### معایب و هزینه‌ها

- وابستگی به store/KMS و latency دریافت
- هماهنگی مصرف‌کنندگان هنگام rotation و revoke پیچیده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Environment secret ثابت در runtime | شروع ساده و مناسب محیط محدود | چرخش و انتشار به همه workloadها دشوار |
| File encrypted دستی | فایل در حالت ذخیره امن‌تر | مدیریت کلید و audit پراکنده |

## 6. Implementation — نحوه اجرا و کنترل ریسک

راز plaintext را در log، trace یا artifact ثبت نکنید. دسترسی را scoped و renewal را قبل از expiry تعریف کنید. rotation credential قدیم فقط پس از grace/migration معتبر revoke شود و نسخه compromise بازنگردد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع KMS و crash پس از صدور credential جدید | رفتار اعتبار موجود طبق policy، استعلام credential نامعلوم و عدم ایجاد یتیم بلندعمر. plaintext در خروجی ثبت نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر revoke target از مهلت قرارداد فراتر رود، lease کوتاه‌تر، migration credentials یا route اضطراری مجاز بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 38 — Workload-bound issuance and overlapping trust rotation](../../c4/examples/38-certificate-lifecycle-platform/ADR.md)
- [C4 49 — Dynamic credentials with durable lease lifecycle](../../c4/examples/49-dynamic-secret-leasing/ADR.md)
- [C4 51 — JIT privileged access through fenced session proxy](../../c4/examples/51-privileged-access-broker/ADR.md)
- [System Design 47 — Workload identity and staged secret rotation](../../system-design/47-secrets-management-and-rotation-ADR.md)

## تصمیم‌های مرتبط

[065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [077 — Distributed Configuration Management](077-distributed-configuration.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md) · [080 — OAuth 2.0, OpenID Connect and Session](080-oauth-oidc-session.md) · [082 — mTLS and Service Mesh](082-mtls-and-service-mesh.md) · [084 — Encryption, Sensitive Data and Audit](084-data-encryption-and-privacy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
