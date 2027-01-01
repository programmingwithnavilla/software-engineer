<div dir="rtl">

# ADR-043 — GraphQL

**انتخاب GraphQL**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

رابط‌های مختلف به ترکیب فیلدهای متفاوت نیاز دارند و چند REST call باعث over/under-fetching شده است.

## 2. Decision Drivers — معیارهای تصمیم

انعطاف انتخاب فیلد، query depth/complexity، latency resolve، ACL و cache.

## 3. Decision — چرا این انتخاب؟

GraphQL برای سطح query چندکلاینتی انتخاب شود وقتی schema و resolver ownership روشن است. mutationها همچنان invariant و idempotency معتبر داشته باشند.

### مثال تحلیلی

مثال: یک صفحه Dashboard به customer name، سه سفارش و فقط total هر سفارش نیاز دارد. GraphQL ممکن است payload را محدود کند. باید تعداد resolver callها، N+1، depth و زمان پاسخ با BFF/REST نمونه مقایسه شود.

## 4. Consequences — مزایا و معایب

### مزایا

- یک schema و query متناسب UI
- کاهش round-trip یا over-fetch برای نیازهای متفاوت

### معایب و هزینه‌ها

- N+1 و query پرعمق/هزینه‌بر
- مجوز فیلدی و caching پیچیده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| REST + BFF | endpoint متناسب تجربه کاربری و cache ساده‌تر | APIهای بیشتر برای کلاینت‌ها |
| gRPC داخلی | typed و سریع برای backend | انعطاف انتخاب فیلد UI کمتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

depth/complexity budget، DataLoader یا batch resolve، authorization در field/resource و persisted query را طبق نیاز تعریف کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| query چند لایه شامل فیلد غیرمجاز و hot resolver | داده غیرمجاز برنگردد و query از بودجه منابع عبور نکند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر UI نیاز query متنوع ندارد و caching به سادگی REST مهم است، API ثابت مناسب‌تر است.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 33 — Two-stage retrieval and eligibility-aware ranking](../../c4/examples/33-personalized-recommendation-platform/ADR.md)
- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [System Design 12 — Hybrid fan-out with authorized feed merge](../../system-design/12-news-feed-ADR.md)
- [System Design 19 — Tenant-aware ACL and versioned search index](../../system-design/19-multi-tenant-knowledge-base-ADR.md)

## تصمیم‌های مرتبط

[041 — REST / HTTP APIs](041-rest-api.md) · [042 — gRPC / Protocol Buffers](042-grpc.md) · [044 — API Gateway](044-api-gateway.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
