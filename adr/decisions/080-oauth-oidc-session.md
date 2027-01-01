<div dir="rtl">

# ADR-080 — OAuth 2.0, OpenID Connect and Session

**انتخاب OAuth، OIDC و مدیریت Session**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — امنیت، هویت و جداسازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند محصول به ورود مشترک و دسترسی محدود API نیاز دارند و هر برنامه نمی‌تواند چرخه کامل رمز و identity خود را اداره کند.

## 2. Decision Drivers — معیارهای تصمیم

نوع client، اثبات identity، scope/audience، session/revoke، عمر token و threat model.

## 3. Decision — چرا این انتخاب؟

برای ورود فدره از OIDC و برای واگذاری دسترسی API از OAuth 2.0 استفاده کنید. جریان Authorization Code + PKCE متناسب با client و استانداردهای امنیتی بررسی و token validation در مرز resource انجام شود. ID Token و Access Token کاربرد متفاوت دارند.

## 4. Consequences — مزایا و معایب

### مزایا

- ورود مشترک و سیاست identity مرکزی
- اعطای دسترسی محدود و کنترل scope

### معایب و هزینه‌ها

- وابستگی به Identity Provider و token lifecycle
- ابطال tokenهای خودبسنده تا expiry نیازمند قرارداد جدا است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Session Cookie سروری | کنترل مستقیم session در برنامه واحد | اشتراک identity بین محصولات و API مصرف‌کننده پیچیده |
| API Key | ساده برای machine-to-machine محدود | اگر به هویت/کاربر و delegation نیاز باشد قابلیت کمتر دارد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

issuer، audience، expiry، signature و scope را در resource server کنترل کنید. redirect URI، PKCE، session cookie و refresh token handling مطابق threat model طراحی شوند. [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) و [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html).

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| token منقضی، audience اشتباه و revoke در حضور cache | دسترسی نامعتبر رد و مسیر حساس طبق مهلت revoke/استعلام مصوب عمل کند. token خام در audit ثبت نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر revoke فوری یا عملیات حساس الزام دارد، عمر token، introspection و کنترل authoritative در resource boundary بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 02 — Versioned Tenant Authorization](../../c4/examples/02-tenant-identity/ADR.md)
- [C4 17 — Authoritative Consent Checks for Sensitive Access](../../c4/examples/17-open-banking/ADR.md)
- [C4 51 — JIT privileged access through fenced session proxy](../../c4/examples/51-privileged-access-broker/ADR.md)
- [System Design 38 — Scoped consent checks with short-lived caching](../../system-design/38-open-banking-consent-ADR.md)
- [System Design 42 — Tenant-scoped authorization with immutable policy snapshots](../../system-design/42-multi-tenant-identity-platform-ADR.md)

## تصمیم‌های مرتبط

[044 — API Gateway](044-api-gateway.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [051 — Webhooks and Callback Delivery](051-webhooks.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [079 — Secrets Management, KMS and Rotation](079-secrets-management-and-kms.md) · [081 — RBAC vs ABAC / Authorization Policies](081-rbac-vs-abac.md) · [082 — mTLS and Service Mesh](082-mtls-and-service-mesh.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
