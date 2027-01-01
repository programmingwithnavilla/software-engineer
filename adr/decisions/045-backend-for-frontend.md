<div dir="rtl">

# ADR-045 — Backend for Frontend (BFF)

**انتخاب BFF برای وب و موبایل**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

موبایل و وب برای یک صفحه نیازهای متفاوت و چند فراخوانی backend دارند. توسعه UI به تغییر همه APIهای دامنه وابسته شده است.

## 2. Decision Drivers — معیارهای تصمیم

تعداد clients، latency، payload، امنیت جلسه و مالکیت aggregation.

## 3. Decision — چرا این انتخاب؟

BFF مختص تجربه کاربری برای ترکیب پاسخ، محدودکردن payload و مدیریت پروتکل کلاینت انتخاب شود. تغییر state تجاری از سرویس مالک و قرارداد پایدار انجام شود.

## 4. Consequences — مزایا و معایب

### مزایا

- UX و API مستقل هر client
- کاهش round-trip و ترجمه پاسخ

### معایب و هزینه‌ها

- تکرار logic میان BFFها
- fan-out و dependency failure پیچیده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Gateway مشترک با API resource | سادگی و policy متمرکز | پاسخ ممکن است برای UIهای مختلف مناسب نباشد |
| GraphQL | انعطاف query بدون endpointهای متعدد | پیچیدگی resolver و ACL |

## 6. Implementation — نحوه اجرا و کنترل ریسک

aggregation مستقل و bounded parallelism، timeout و fallback هر بخش را تعریف کنید. cache شامل scope معتبر باشد.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| یکی از سه API صفحه کند شود و client موبایل payload کم بخواهد | BFF در بودجه پاسخ، بخش optional را طبق قرارداد ناقص و بخش حساس را معتبر برگرداند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تفاوت کلاینت‌ها کوچک یا منطق domain در BFF تکرار می‌شود، یک API عمومی یا GraphQL ارزیابی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 33 — Two-stage retrieval and eligibility-aware ranking](../../c4/examples/33-personalized-recommendation-platform/ADR.md)
- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [System Design 12 — Hybrid fan-out with authorized feed merge](../../system-design/12-news-feed-ADR.md)
- [System Design 15 — Order snapshots and durable kitchen handoff](../../system-design/15-restaurant-ordering-ADR.md)

## تصمیم‌های مرتبط

[041 — REST / HTTP APIs](041-rest-api.md) · [043 — GraphQL](043-graphql.md) · [044 — API Gateway](044-api-gateway.md) · [080 — OAuth 2.0, OpenID Connect and Session](080-oauth-oidc-session.md) · [087 — Micro-frontend vs Modular Frontend](087-micro-frontends.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
