<div dir="rtl">

# ADR-0001 — Two-stage retrieval and eligibility-aware ranking

**33 — Personalized Recommendation Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Recommendation و Product Eligibility (نقش پیشنهادی)
- **Scope** — `Recommendation API` / `Eligibility Filter`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

یک سرویس محتوا یا فروشگاه باید به کاربر فهرست شخصی‌سازی‌شده بدهد، تعاملات را دریافت، ویژگی‌ها را به‌روز و نسخه مدل را قابل مقایسه کند.

**مسئله تصمیم** — candidate retrieval، ranking نسخه‌دار و فیلتر نهایی eligibility

## 2. Decision Drivers — معیارهای تصمیم

- Availability توصیه 99.95%. p95 درخواست top-50 زیر 180ms.
- p99 به‌روزرسانی ویژگی تعاملی زیر 60s. مدل offline با زمان‌بندی مستقل.
- هر توصیه باید پس از فیلتر موجودی، محدودیت دسترسی و سیاست محتوا ارائه شود.
- بار پیک تمرینی 70,000 Read/s برای درخواست recommendation API و 40,000 Write/s برای رویداد تعامل/impression پذیرفته‌شده.

در این تصمیم، صحت رفتار در آزمون «آیتم حذف‌شده در Candidate Index و قطع feature store» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| امتیازدهی به همه آیتم‌ها در هر درخواست | پوشش کامل | هزینه CPU و latency بالا | بررسی و کنار گذاشته شد |
| فقط فهرست محبوب ثابت | سریع | شخصی‌سازی و تازگی محدود | بررسی و کنار گذاشته شد |
| candidate retrieval، ranking نسخه‌دار و فیلتر نهایی eligibility | تعادل ارتباط و هزینه inference | افت recall و وابستگی به feature freshness | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**candidate retrieval، ranking نسخه‌دار و فیلتر نهایی eligibility**

Interaction Intake رویداد را به stream می‌فرستد. Feature Processor وضعیت کاربران را به Online Feature Store و داده آموزش منتقل می‌کند. Recommendation API از Candidate Index و Popularity Store نمونه می‌گیرد، ranker را با feature نسخه درست اجرا و فیلتر eligibility نهایی را اعمال می‌کند. fallback بر آیتم محبوب مجاز است.

**قیدهای داده و قرارداد یکپارچه‌سازی**

event_id یکتا، مدل و feature schema باید سازگار باشند. EXPOSURE و اقلام واقعی served ثبت شوند و زمان ویژگی برای آموزش historical لحاظ شود.

`GET /recommendations?surface=home&limit=50&cursor=...`، `POST /interactions:batch`، `POST /internal/models/{version}:activate`. پاسخ شامل request_id/model_version.

**شرط صحت و مرز پذیرش**

آیتم غیرمجاز هرگز نمایش نیابد و fallback معتبر باشد.

**قرارداد اجرایی و مرز سازگاری**

Eligibility نهایی در مسیر fallback نیز الزامی است و cache نتیجه باید با محدودیت هویت، region و version مجوز سازگار باشد. ثبت exposure فقط بعد از ارائه فهرست واقعی و با شناسه request/context انجام شود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — تعادل ارتباط و هزینه inference.
- **هزینه و ریسک پذیرفته‌شده** — افت recall و وابستگی به feature freshness.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر feature timestamp یا schema ناسازگار است، مدل fallback مشخص انتخاب شود. timeout هر منبع candidate محدود و نتیجه جزئی مجاز باشد. از آینده‌نگری در feature offline با point-in-time join جلوگیری شود. |
| Security / Privacy | شناسه شبه‌ناشناس در feature، دسترسی به تاریخچه تعامل محدود، رعایت visibility در فیلتر نهایی و حذف feature مطابق سیاست. |
| Observability / Testing | p95 ranking، feature freshness، eligible result count، CTR/conversion و معیار کیفیت/پوشش. تست cold start، مدل جدید و قطع feature store. |
| Scalability / Trade-off | ranking سنگین کیفیت احتمالی بیشتری دارد و latency/هزینه CPU/GPU را افزایش می‌دهد. candidate retrieval و محدود کردن تعداد ارزیابی از هزینه می‌کاهد. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| آیتم حذف‌شده در Candidate Index و قطع feature store | آیتم غیرمجاز هرگز نمایش نیابد و fallback معتبر باشد |
| آیتم ممنوع پس از ranking و پیش از ارسال پاسخ به کلاینت تغییر eligibility دهد | فهرست از آخرین gate معتبر عبور کند؛ آیتم حذف شود یا fallback مجاز ارائه گردد. exposure فقط برای فهرست ارسال‌شده ثبت شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability توصیه 99.95%. p95 درخواست top-50 زیر 180ms. p99 به‌روزرسانی ویژگی تعاملی زیر 60s. مدل offline با زمان‌بندی مستقل. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تیم ML مالک model card و metric offline، تیم سرویس مالک latency budget و fallback. انتشار shadow سپس A/B محدود با guardrail.

روی نمونه کاربران مصنوعی، recall رتبه‌بندی، latency و zero ineligible item را با مسیر فعلی مقایسه کنید. shadow ranking بدون exposure واقعی و سپس rollout درصدی.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

وزن ranker قبلی را فعال و fallback محبوب مجاز نگه دارید.

## 8. Review Trigger — شرایط بازنگری

افت recall یا freshness و رشد fallback. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
