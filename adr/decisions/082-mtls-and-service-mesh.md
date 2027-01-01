<div dir="rtl">

# ADR-082 — mTLS and Service Mesh

**mTLS و Service Mesh**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — امنیت، هویت و جداسازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

ده‌ها سرویس داخلی به identity سرویس، رمزنگاری در مسیر و policy ترافیک مشترک نیاز دارند ولی تنظیم دستی پراکنده است.

## 2. Decision Drivers — معیارهای تصمیم

workload identity، trust rotation، latency overhead، scale و پیچیدگی control plane.

## 3. Decision — چرا این انتخاب؟

mTLS برای احراز دوطرفه workload و حفاظت ترافیک داخلی در threat model مناسب انتخاب شود. Service Mesh زمانی توجیه دارد که سیاست traffic/identity مشترک برای سرویس‌های متعدد باید یکپارچه شود.

## 4. Consequences — مزایا و معایب

### مزایا

- حفاظت و identity یکنواخت سرویس‌ها
- مدیریت traffic policy و observability مشترک

### معایب و هزینه‌ها

- هزینه proxy و control plane
- rotation trust و خطای config می‌تواند outage گسترده ایجاد کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| TLS + Auth سمت برنامه | وابستگی زیرساخت کمتر | تنظیم تکراری و چرخش certificate پیچیده |
| Gateway-only Security | کنترل ingress ساده | حفاظت شرق-غرب و identity workload نیاز مستقل دارد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Trust bundle نسخه‌دار، certificate کوتاه‌عمر، SAN/identity allowlist و policy ارتباط را طراحی کنید. mTLS جایگزین بررسی مجوز business در resource نیست.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| در زمان rotation CA برخی workloadها bundle تازه را نگرفته باشند | ارتباط مجاز طبق overlap کنترل‌شده ادامه یابد و workload فاقد هویت/مجوز رد شود. p99 overhead اندازه‌گیری گردد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر سرویس‌ها کم‌اند یا سربار و عملیات mesh غیرمتناسب است، mTLS مستقیم و کتابخانه سیاست مشترک را بررسی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 38 — Workload-bound issuance and overlapping trust rotation](../../c4/examples/38-certificate-lifecycle-platform/ADR.md)
- [C4 50 — Versioned control-plane snapshots with autonomous proxies](../../c4/examples/50-service-mesh-control-plane/ADR.md)
- [C4 51 — JIT privileged access through fenced session proxy](../../c4/examples/51-privileged-access-broker/ADR.md)
- [System Design 42 — Tenant-scoped authorization with immutable policy snapshots](../../system-design/42-multi-tenant-identity-platform-ADR.md)

## تصمیم‌های مرتبط

[003 — Microservices Architecture](003-microservices.md) · [044 — API Gateway](044-api-gateway.md) · [079 — Secrets Management, KMS and Rotation](079-secrets-management-and-kms.md) · [080 — OAuth 2.0, OpenID Connect and Session](080-oauth-oidc-session.md) · [081 — RBAC vs ABAC / Authorization Policies](081-rbac-vs-abac.md) · [084 — Encryption, Sensitive Data and Audit](084-data-encryption-and-privacy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
