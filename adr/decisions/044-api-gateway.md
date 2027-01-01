<div dir="rtl">

# ADR-044 — API Gateway

**درگاه API و Gateway Pattern**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند API عمومی نیاز به احراز هویت، مسیریابی، rate limit و مشاهده‌پذیری مشترک دارند.

## 2. Decision Drivers — معیارهای تصمیم

latency افزوده، availability gateway، امنیت، سیاست مشترک و ownership.

## 3. Decision — چرا این انتخاب؟

یک API Gateway برای نگرانی‌های مشترک ورودی مانند routing، validation identity و quota انتخاب شود. منطق کسب‌وکار و authorization منبع در سرویس مالک باقی بمانند.

## 4. Consequences — مزایا و معایب

### مزایا

- استانداردسازی ingress و سیاست‌های مشترک
- محافظت از مقصد و visibility ترافیک

### معایب و هزینه‌ها

- گلوگاه و دامنه خرابی gateway
- ریسک تبدیل به مونولیت orchestration

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| دسترسی مستقیم سرویس‌ها | مسیر کوتاه و مالکیت کامل | policy تکراری و exposure بیشتر |
| BFF جدا برای هر client | پاسخ تطبیق‌یافته با UX | نیاز به policy مشترک gateway یا کتابخانه |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Gateway stateless مقیاس‌پذیر با timeout، rate limit و versioned routes باشد. downstream هویت/مجوز منبع را کنترل کند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع Redis quota و کندی یک API مقصد در پیک | مسیر حساس policy شکست مصوب و سرویس‌های سالم ادامه دهند؛ overhead gateway در SLO بماند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر فقط یک API ساده وجود دارد یا gateway منطق domain را متمرکز کرده، مسیر و مسئولیت‌ها بازنگری شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 02 — Versioned Tenant Authorization](../../c4/examples/02-tenant-identity/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [System Design 26 — Atomic shared token bucket with bounded regional budgets](../../system-design/26-distributed-rate-limiter-ADR.md)

## تصمیم‌های مرتبط

[003 — Microservices Architecture](003-microservices.md) · [038 — Distributed Rate Limiting](038-rate-limiting.md) · [041 — REST / HTTP APIs](041-rest-api.md) · [042 — gRPC / Protocol Buffers](042-grpc.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [080 — OAuth 2.0, OpenID Connect and Session](080-oauth-oidc-session.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
