<div dir="rtl">

# ADR-097 — SPA vs SSR vs SSG

**انتخاب SPA، Server-Side Rendering و SSG**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

وب عمومی نیاز به SEO و بارگذاری اولیه سریع دارد، اما پنل داخلی تعامل پیچیده و state کلاینت می‌خواهد.

## 2. Decision Drivers — معیارهای تصمیم

زمان اولین محتوا، SEO، personalization، cacheability، هزینه server render و مهارت تیم.

## 3. Decision — چرا این انتخاب؟

SPA برای تجربه interactive داخلی، SSR برای محتوای پویا با نیاز initial render و SSG/CDN برای محتوای عمدتاً ثابت ارزیابی شود. انتخاب React/Angular/Vue یا framework منتخب بر استاندارد تیم و نیاز واقعی استوار باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- SSR/SSG تجربه اولیه و قابلیت index شدن مناسب
- SPA تعامل غنی و کاهش درخواست صفحه کامل

### معایب و هزینه‌ها

- SSR به ظرفیت سرور و hydration نیاز دارد
- SPA bundle بزرگ و data fetching اولیه ممکن است کند باشد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| MPA سنتی | سادگی server render و navigation | تعامل غنی به درخواست‌های بیشتر یا JS نیاز دارد |
| Hybrid Rendering | انتخاب strategy بر route | پیچیدگی caching، build و hydration بیشتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

هر route را براساس public/private، freshness و rendering budget دسته‌بندی کنید. cache key personalization و حالت fallback server را تعریف کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| بازدید صفحه عمومی روی شبکه کند و تغییر داده خصوصی SSR | زمان بارگیری اولیه و query cost اندازه‌گیری شود و هیچ محتوای خصوصی وارد cache مشترک نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر نیاز محتوای عمومی و SEO کم است، SSR ممکن است هزینه اضافی داشته باشد. metric واقعی را ملاک قرار دهید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 33 — Two-stage retrieval and eligibility-aware ranking](../../c4/examples/33-personalized-recommendation-platform/ADR.md)
- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [C4 59 — Durable incremental answers and atomic submission freeze](../../c4/examples/59-online-examination-grading/ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [System Design 12 — Hybrid fan-out with authorized feed merge](../../system-design/12-news-feed-ADR.md)

## تصمیم‌های مرتبط

[037 — CDN and Edge Caching](037-cdn-edge-caching.md) · [041 — REST / HTTP APIs](041-rest-api.md) · [043 — GraphQL](043-graphql.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [087 — Micro-frontend vs Modular Frontend](087-micro-frontends.md) · [093 — Node.js / TypeScript](093-nodejs-typescript.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
