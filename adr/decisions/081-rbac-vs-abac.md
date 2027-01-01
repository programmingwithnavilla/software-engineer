<div dir="rtl">

# ADR-081 — RBAC vs ABAC / Authorization Policies

**انتخاب RBAC، ABAC و سیاست مجوز**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — امنیت، هویت و جداسازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

نقش‌ها، tenant و محدودیت‌های مالکیت منابع زیاد شده‌اند و بررسی پراکنده در controller باعث نشت دسترسی می‌شود.

## 2. Decision Drivers — معیارهای تصمیم

least privilege، tenant scope، پیچیدگی policy، explainability، freshness و audit.

## 3. Decision — چرا این انتخاب؟

RBAC برای نقش‌های پایدار و ABAC برای تصمیم مشروط به ویژگی subject/resource/environment انتخاب شود. policy نسخه‌دار با deny پیش‌فرض و کنترل resource authorization در مرز اثر اعمال شود.

## 4. Consequences — مزایا و معایب

### مزایا

- سیاست متمرکز و قابل توضیح
- مدیریت مجوز با role یا context مناسب

### معایب و هزینه‌ها

- role explosion در RBAC
- ABAC ارزیابی و تست rule interaction پیچیده دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| ACL per-resource | کنترل مستقیم مالکیت هر object | حجم grant و invalidation زیاد |
| Hard-coded authorization در هر handler | ساده در سطح کوچک | ناهمگونی و خطای دسترسی در رشد محصول |

## 6. Implementation — نحوه اجرا و کنترل ریسک

tenant از context معتبر استخراج شود. policy revision، subject، action و resource bind و audit بدون اطلاعات غیرضروری حفظ شود. مسیر حساس freshness مجوز را بررسی کند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو tenant با resource ID مشابه و role ابطال‌شده | هیچ cross-tenant allow و دسترسی حساسِ لغوشده بعد از مرز معتبر رخ ندهد. علت deny قابل audit باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

رشد role و rule conflict یا تأخیر revoke نیاز به اصلاح policy model و cache دارد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 02 — Versioned Tenant Authorization](../../c4/examples/02-tenant-identity/ADR.md)
- [C4 17 — Authoritative Consent Checks for Sensitive Access](../../c4/examples/17-open-banking/ADR.md)
- [C4 25 — Versioned entitlements with transactional quotas](../../c4/examples/25-contract-entitlement-service/ADR.md)
- [C4 51 — JIT privileged access through fenced session proxy](../../c4/examples/51-privileged-access-broker/ADR.md)
- [System Design 42 — Tenant-scoped authorization with immutable policy snapshots](../../system-design/42-multi-tenant-identity-platform-ADR.md)
- [C4 60 — Short-lived scoped licenses from versioned rights policy](../../c4/examples/60-digital-content-licensing/ADR.md)

## تصمیم‌های مرتبط

[004 — DDD and Bounded Context](004-domain-driven-design.md) · [021 — Database per Service](021-database-per-service.md) · [044 — API Gateway](044-api-gateway.md) · [079 — Secrets Management, KMS and Rotation](079-secrets-management-and-kms.md) · [080 — OAuth 2.0, OpenID Connect and Session](080-oauth-oidc-session.md) · [083 — Multi-Tenant Data Isolation](083-multi-tenant-isolation.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
