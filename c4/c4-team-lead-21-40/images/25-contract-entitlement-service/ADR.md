<div dir="rtl">

# ADR-0001 — Versioned entitlements with transactional quotas

**25 — Contract Entitlement Service**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Decision owner** — تیم مالک سرویس و معمار فنی دامنه (نقش پیشنهادی)
- **Scope** — `Quota Service` / `Quota Guard`
- **Related design** — [صورت مسئله و پاسخ معماری](../../README.md#25-contract-entitlement-service)

## 1. Context — زمینه و مسئله

محصول SaaS باید تعیین کند هر مشتری براساس قرارداد چه قابلیت‌ها و محدودیت‌هایی دارد و مصرف را ثبت کند. تغییر طرح و لغو قرارداد باید در سیاست دسترسی اثر داشته باشند.

**مسئله تصمیم** — snapshot قرارداد و رزرو تراکنشی used+reserved

## 2. Decision Drivers — معیارهای تصمیم

- Availability تصمیم دسترسی 99.99%. p95 تصمیم آنلاین زیر 40ms.
- p99 انتشار تغییر عادی قرارداد زیر 10s. لغو حساس در مسیر authoritative بررسی شود.
- hard quota در حضور درخواست‌های هم‌زمان دقیق بماند.
- بار پیک تمرینی 125,000 Read/s برای استعلام entitlement از سرویس و 12,500 Write/s برای رزرو یا ثبت رخداد مصرف.

در این تصمیم، صحت رفتار در آزمون «دو رزرو هم‌زمان آخرین واحد و رقابت confirm با expiry» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| سهمیه از cache محلی | تأخیر کم | مصرف هم‌زمان از چند instance سقف را می‌شکند | بررسی و کنار گذاشته شد |
| استعلام Billing در هر درخواست | تازگی مستقیم | مسیر تصمیم به تأخیر و availability Billing وابسته است | بررسی و کنار گذاشته شد |
| snapshot قرارداد و رزرو تراکنشی used+reserved | خواندن سریع entitlement و کنترل سخت مصرف | Hot bucket و نیاز به expiry امن | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**snapshot قرارداد و رزرو تراکنشی used+reserved**

Contract Service snapshot نسخه‌دار را در cache منتشر می‌کند. Decision API برای بررسی entitlement عمومی از snapshot استفاده می‌کند. Quota Service رزرو و جمع used+reserved را در تراکنش روی bucket کنترل می‌کند. Worker رزروهای منقضی را release و CDC گزارش مصرف را تغذیه می‌کند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

used + reserved نباید از hard quota فراتر رود. reserve، commit و release تحت lock/version یک bucket انجام می‌شوند. مصرف تکراری با operation_key رد یا بازیابی می‌شود.

`POST /entitlements:check`، `POST /quotas:reserve (Idempotency-Key)`، `POST /reservations/{id}:commit`، `GET /customers/{id}/usage?period=...`.

**شرط صحت و مرز پذیرش**

جمع used+reserved از سقف تجاوز نکند و آزادسازی دوباره رخ ندهد.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — خواندن سریع entitlement و کنترل سخت مصرف.
- **هزینه و ریسک پذیرفته‌شده** — Hot bucket و نیاز به expiry امن.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر commit پس از انقضای رزرو برسد، انتقال وضعیت CAS مانع محاسبه دوگانه می‌شود. در قطعی quota DB برای hard limit مجوز جدید صادر نشود. retry با همان شناسه. |
| Security / Privacy | توکن سرویس با scope مشتری/feature، اعتبارسنجی units مثبت، audit override و تفکیک طرح از داده شخصی. |
| Observability / Testing | quota invariant، contention bucket، age نسخه cache و رزروهای منقضی. آزمون concurrency در quota، اصلاح قرارداد و failover. |
| Scalability / Trade-off | برای حساب‌های بزرگ می‌توان quota را به escrowهای دارای سقف تقسیم کرد. هزینه پیچیدگی توزیع و بازپس‌گیری سهم باید با کاهش contention توجیه شود. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| دو رزرو هم‌زمان آخرین واحد و رقابت confirm با expiry | جمع used+reserved از سقف تجاوز نکند و آزادسازی دوباره رخ ندهد |
| Recovery test | همان سناریو را با قطع فرآیند در مرز ثبت نتیجه و سپس بازیابی اجرا کنید. شرط صحت بخش ۴ باید پس از بازیابی نیز برقرار باشد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability تصمیم دسترسی 99.99%. p95 تصمیم آنلاین زیر 40ms. p99 انتشار تغییر عادی قرارداد زیر 10s. لغو حساس در مسیر authoritative بررسی شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تیم billing قرارداد و policy schema را نسخه‌دار کند. تیم platform API رزرو را با contract و load test به مصرف‌کنندگان معرفی کند.

ورود ترافیک واقعی با یک گروه محدود و پس از موفقیت آزمون «دو رزرو هم‌زمان آخرین واحد و رقابت confirm با expiry» انجام شود. معیارهای بخش ۲ در هر مرحله سنجیده شوند و در صورت نقض شرط صحت، گسترش انتشار متوقف شود.

**Rollback / Recovery**

نسخه سیاست قبلی را فعال و رزروهای باز را با شناسه اصلی نهایی یا آزاد کنید.

## 8. Review Trigger — شرایط بازنگری

افزایش contention bucket یا نقض freshness ابطال مجوز. در بازنگری، مالک تصمیم شاخص‌های بخش ۲ و نتایج جدید آزمون‌های بخش ۶ را بررسی کند.

[بازگشت به صورت مسئله و پاسخ](../../README.md#25-contract-entitlement-service)

</div>
