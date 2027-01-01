<div dir="rtl">

# ADR-0001 — Versioned DNS zones and atomic edge snapshots

**39 — Managed DNS Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم DNS Platform و Network Operations (نقش پیشنهادی)
- **Scope** — `Zone Publisher` / `Record Set Validator`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

مدیران محصول می‌خواهند دامنه و zone رکوردهای DNS را مدیریت کنند و تغییرات معتبر با تأخیر کم به authoritative DNS nodeهای چند منطقه منتشر شوند. Resolverهای بیرونی cache دارند.

**مسئله تصمیم** — snapshot zone با serial افزایشی و swap اتمیک

## 2. Decision Drivers — معیارهای تصمیم

- Availability مسیر DNS authoritative هدف 99.99% و p95 پاسخ از node سالم زیر 25ms.
- p99 انتشار snapshot در node متصل زیر 10s. cache resolver تابع TTL و جداگانه اندازه‌گیری شود.
- رکوردهای نامعتبر و CNAME conflict نباید publish شوند.
- بار پیک تمرینی 250,000 Query/s در Data Plane و 200 تغییر zone در ثانیه در Control Plane.

در این تصمیم، صحت رفتار در آزمون «قطع edge میان update و فعال‌سازی serial» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| تغییر تک‌رکورد مستقیم در همه edgeها | انتشار جزئی سریع | پاسخ‌های ناسازگار و rollback دشوار | بررسی و کنار گذاشته شد |
| query مستقیم به control DB | خواندن آخرین وضعیت | وابستگی شبکه در مسیر DNS | بررسی و کنار گذاشته شد |
| snapshot zone با serial افزایشی و swap اتمیک | پاسخ لبه مستقل و انتشار قابل مشاهده | staleness و TTL resolver خارج کنترل مستقیم | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**snapshot zone با serial افزایشی و swap اتمیک**

Zone API نسخه رکوردها را ثبت و Validator قواعد zone را کنترل می‌کند. Publisher snapshot و serial افزایشی ایجاد می‌کند. Edge DNS Nodes نسخه را تأیید و به صورت اتمیک در حافظه swap می‌کنند. query مسیر Control Plane را فراخوانی نمی‌کند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

serial انتشار برای zone افزایشی است. مجموعه رکورد با owner/type در revision یکتا است. conflict CNAME در validation بررسی و pointer فقط پس از ایجاد snapshot فعال می‌شود.

`PUT /zones/{id}/revisions (If-Match)`، `POST /zones/{id}/revisions/{serial}:publish`، `GET /zones/{id}/status` و پروتکل DNS برای Query.

**شرط صحت و مرز پذیرش**

edge فقط zone کامل معتبر پاسخ دهد و serial عقب نرود.

**قرارداد اجرایی و مرز سازگاری**

Serial DNS باید مطابق مقایسه serial پروتکل در wrap-around طراحی شود و revision داخلی عدد غیرکاهشی جدا داشته باشد. edgeهای جداشده حداکثر عمر snapshot و health policy تعریف‌شده داشته باشند. TTL resolver خارج کنترل مستقیم انتشار است.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — پاسخ لبه مستقل و انتشار قابل مشاهده.
- **هزینه و ریسک پذیرفته‌شده** — staleness و TTL resolver خارج کنترل مستقیم.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در قطعی publisher node آخرین snapshot معتبر را تا حد سیاست ارائه می‌دهد. شکست apply نسخه جدید نباید نسخه جاری را حذف کند. rollback snapshot قبلی با serial بالاتر منتشر شود. |
| Security / Privacy | تأیید کنترل دامنه و zone ACL، محدودیت تغییر حساس، rate limiting query و محافظت کلید امضا در صورت فعال بودن DNSSEC. |
| Observability / Testing | serial skew، query latency، NXDOMAIN rate و publish failure. تست تغییر TTL، قطع node region و پاسخ zone ناسازگار. |
| Scalability / Trade-off | snapshot مستقل availability data plane را بالا می‌برد، اما انتشار تغییر و cache resolver eventual است. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| قطع edge میان update و فعال‌سازی serial | edge فقط zone کامل معتبر پاسخ دهد و serial عقب نرود |
| Publish serial جدید هنگام partition edge و برگشت یک snapshot قدیمی | edge نسخه کامل قبلی را فقط در مهلت policy سرو کند و نسخه قدیمی بعد از دریافت جدید فعال نشود. وضعیت propagation گزارش شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability مسیر DNS authoritative هدف 99.99% و p95 پاسخ از node سالم زیر 25ms. p99 انتشار snapshot در node متصل زیر 10s. cache resolver تابع TTL و جداگانه اندازه‌گیری شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تیم شبکه مسئول سرویس DNS، تیم Control Plane مسئول validation و rollout. ابتدا shadow validation و سپس انتشار برای zone کم‌ریسک.

Zone آزمایشی با چند resolver، TTL متفاوت و cutover serial را بسنجید. انتشار production با یک zone کم‌خطر شروع شود.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

محتوای zone سالم را با serial تازه منتشر و زمان TTL مؤثر را گزارش کنید.

## 8. Review Trigger — شرایط بازنگری

lag توزیع یا خطاهای validate zone. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
