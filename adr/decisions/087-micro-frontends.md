<div dir="rtl">

# ADR-087 — Micro-frontend vs Modular Frontend

**انتخاب Micro-frontend یا Frontend ماژولار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند تیم مستقل UI بخش‌های بزرگ محصول را توسعه می‌دهند و deploy مشترک frontend باعث انتظار و coupling شده است.

## 2. Decision Drivers — معیارهای تصمیم

استقلال release، UX consistency، bundle size، shared auth و هزینه integration.

## 3. Decision — چرا این انتخاب؟

ابتدا Frontend ماژولار با route boundaries را ارزیابی کنید. Micro-frontend وقتی cadence مستقل تیم‌ها ارزش قابل اندازه‌گیری دارد و قرارداد composition، مشترکات UX و authorization پایدار آماده‌اند، توجیه دارد.

## 4. Consequences — مزایا و معایب

### مزایا

- انتشار مستقل بخش‌های رابط
- مالکیت نزدیک به قابلیت کسب‌وکار

### معایب و هزینه‌ها

- هزینه runtime composition و dependency duplication
- هماهنگی design system، auth و خطاهای integration

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Single SPA ماژولار | tooling و integration ساده‌تر | release مشترک |
| Multi-page Applications | جداسازی route و deployment طبیعی | جابه‌جایی تجربه و اشتراک session پیچیده |

## 6. Implementation — نحوه اجرا و کنترل ریسک

مرز route، قرارداد shell، design system، auth/session، asset version و error boundary را تعریف کنید. اندازه bundle و عملکرد را بسنجید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| انتشار یک بخش UI ناسازگار با shell و قطع شبکه remote bundle | shell و سایر بخش‌ها پایدار بمانند و rollback بخش خراب بدون از دست دادن session یا navigation معتبر انجام شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مستقل بودن deploy ارزش واقعی ندارد یا bundle/network cost زیاد است، frontend ماژولار گزینه ساده‌تر است.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [C4 59 — Durable incremental answers and atomic submission freeze](../../c4/examples/59-online-examination-grading/ADR.md)
- [System Design 12 — Hybrid fan-out with authorized feed merge](../../system-design/12-news-feed-ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[002 — Modular Monolith](002-modular-monolith.md) · [003 — Microservices Architecture](003-microservices.md) · [044 — API Gateway](044-api-gateway.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [097 — SPA vs SSR vs SSG](097-frontend-spa-ssr-ssg.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
