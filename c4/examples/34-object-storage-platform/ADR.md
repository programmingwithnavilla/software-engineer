<div dir="rtl">

# ADR-0001 — Durable multipart completion with immutable manifests

**34 — Distributed Object Storage Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Object Storage و Metadata (نقش پیشنهادی)
- **Scope** — `Metadata Service` / `Durability Guard`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

سرویس عمومی ذخیره‌سازی فایل باید objectهای بزرگ را به‌صورت multipart دریافت و دانلود، نسخه‌گذاری و lifecycle را پشتیبانی کند. شکست node نباید object تأییدشده را غیرقابل بازخوانی کند.

**مسئله تصمیم** — تأیید replica مستقل و commit اتمیک manifest

## 2. Decision Drivers — معیارهای تصمیم

- Availability GET هدف 99.99% و PUT هدف 99.95%. p95 پاسخ metadata زیر 100ms.
- read-after-write برای version تأییدشده. اهداف دوام بر پایه failure model و تست repair تعیین شوند.
- هیچ complete موفق قبل از تحقق سیاست durability و commit metadata صادر نشود.
- بار پیک تمرینی 50,000 Read/s برای HEAD/LIST محدود یا آغاز GET و 7,500 Write/s برای رخدادهای متادیتا PUT/delete/multipart.

در این تصمیم، صحت رفتار در آزمون «قطع یک domain در مرحله complete و retry مجدد» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| ACK پس از نوشتن یک replica | تأخیر کم | خرابی همان domain داده تأییدشده را از دست می‌دهد | بررسی و کنار گذاشته شد |
| overwrite مستقیم object فعال | مسیر ساده | خواننده محتوای نیمه‌نوشته می‌بیند | بررسی و کنار گذاشته شد |
| تأیید replica مستقل و commit اتمیک manifest | دوام تعریف‌شده و نسخه قابل بازیابی | write amplification و repair هزینه‌بر | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**تأیید replica مستقل و commit اتمیک manifest**

Gateway مجوز را بررسی و metadata partition بر bucket/key را پیدا می‌کند. Storage Coordinator parts را روی failure domainهای مستقل می‌نویسد و checksum ثبت می‌کند. Complete پس از تأیید تعداد replica لازم، manifest immutable و pointer نسخه را تراکنشی commit می‌کند. Repairer و lifecycle worker جدا هستند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

مدل منطقی KV با تراکنش metadata. تنها پس از کافی بودن placementها manifest commit می‌شود. object pointer معتبر باید به manifest آماده ارجاع دهد.

`POST /buckets/{bucket}/uploads`، `PUT /uploads/{id}/parts/{n}`، `POST /uploads/{id}:complete`، `GET /buckets/{bucket}/objects/{key}` با `Range` و `version_id`.

**شرط صحت و مرز پذیرش**

تا تحقق durability هیچ نسخه‌ای فعال نشود و retry همان نسخه را برگرداند.

**قرارداد اجرایی و مرز سازگاری**

Commit manifest باید وضعیت همه partها، size، checksum و placementهای لازم را در یک generation اعتبارسنجی کند. complete منطقی با همان upload_id و پارامترهای ثابت تکرارپذیر است. حذف نسخه باید pointer و lease خواننده را محترم بشمارد.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — دوام تعریف‌شده و نسخه قابل بازیابی.
- **هزینه و ریسک پذیرفته‌شده** — write amplification و repair هزینه‌بر.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از crash در complete، request ID نتیجه commit یا وضعیت upload را بازیابی کند. metadata pointer فقط به manifest آماده اشاره کند. حذف فیزیکی بعد از tombstone، کنترل reference نسخه و grace period انجام شود. |
| Security / Privacy | policy bucket، credential محدود، TLS و رمزنگاری object. tenant isolation در مسیر metadata و placement. signed URL محدود به عملیات و key. |
| Observability / Testing | replica/fragment کمبود، checksum mismatch، repair backlog، metadata latency و range throughput. تست از دست‌رفتن disk/zone، multipart ناقص و bit corruption. |
| Scalability / Trade-off | سه replica هزینه و تعمیر ساده‌تری دارد. erasure coding فضای کمتر اما CPU، read amplification و repair پیچیده‌تر دارد. انتخاب بر workload و failure domain است. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| قطع یک domain در مرحله complete و retry مجدد | تا تحقق durability هیچ نسخه‌ای فعال نشود و retry همان نسخه را برگرداند |
| Crash بعد از commit manifest و قبل از پاسخ Complete و retry با manifest متفاوت | همان نتیجه برای ورودی برابر بازگردد و ورودی متعارض رد شود؛ object pointer فقط یک بار برای همان upload تغییر کند. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability GET هدف 99.99% و PUT هدف 99.95%. p95 پاسخ metadata زیر 100ms. read-after-write برای version تأییدشده. اهداف دوام بر پایه failure model و تست repair تعیین شوند. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا نسخه ساده با replication و chaos test. بعد از اثبات repair و benchmark، erasure coding برای داده سرد با مهاجرت مرحله‌ای.

namespace آزمایشی را با خرابی domain، repair و verify checksum ارزیابی کنید. بعد از صفر manifest ناقص و تست restore، rollout ظرفیت ثبت نسخه انجام شود.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

complete جدید را موقتاً متوقف و خواندن نسخه موجود را حفظ کنید. متادیتای commit‌شده را برنگردانید.

## 8. Review Trigger — شرایط بازنگری

کاهش replica سلامت یا افزایش backlog repair. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
