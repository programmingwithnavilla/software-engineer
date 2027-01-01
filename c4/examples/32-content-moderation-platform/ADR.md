<div dir="rtl">

# ADR-0001 — Version-checked moderation decisions

**32 — Content Moderation Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Moderation Workflow و Safety Policy (نقش پیشنهادی)
- **Scope** — `Policy Worker` / `Decision Policy`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

یک سرویس محتوای تولیدشده کاربران باید متن، تصویر و ویدئو را طبق سیاست فرضی بررسی، تصمیم publish/restrict/review بگیرد و امکان اعتراض داشته باشد.

**مسئله تصمیم** — سیاست نسخه‌دار با ارجاع ابهام و action مشروط به content version

## 2. Decision Drivers — معیارهای تصمیم

- Availability ingest هدف 99.99%. p95 ثبت زیر 150ms.
- p95 بررسی متن زیر 2s و تصویر زیر 10s، ویدئو برحسب مدت جدا اندازه‌گیری شود.
- هیچ تصمیمی برای نسخه قبلی محتوا visibility نسخه جدید را تغییر ندهد.
- بار پیک تمرینی 6,000 Read/s برای وضعیت محتوا و صف بررسی و 20,000 Write/s برای رخداد ingest/decision/review ثبت‌شده.

در این تصمیم، صحت رفتار در آزمون «محتوا پس از classification و قبل از action ویرایش شود» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| فقط classifier آنلاین | پاسخ سریع | ابهام و تغییر مدل خطای قابل بررسی ایجاد می‌کند | بررسی و کنار گذاشته شد |
| صف بررسی انسانی برای همه | کنترل مستقیم | ظرفیت انسانی و تأخیر بالا | بررسی و کنار گذاشته شد |
| سیاست نسخه‌دار با ارجاع ابهام و action مشروط به content version | تصمیم قابل پیگیری و کنترل race ویرایش | مدیریت backlog و drift مدل | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**سیاست نسخه‌دار با ارجاع ابهام و action مشروط به content version**

Intake stream را با partition محتوا تغذیه می‌کند. Classifierهای متن و تصویر نتایج را ثبت می‌کنند. Policy Engine با نسخه همان محتوا تصمیم می‌سازد. موارد ابهام به priority queue می‌روند. Action Adapter فرمان visibility را با expected content version به سرویس محتوا می‌فرستد.

**قیدهای داده و قرارداد یکپارچه‌سازی**

فرمان visibility با content_id و expected version ارسال می‌شود. decision و review دارای revision مستقل هستند. تصمیم نسخه قدیمی حق تغییر نسخه تازه را ندارد.

`POST /moderation/events:batch`، `GET /moderation/items/{id}?version=...`، `POST /reviews/{id}/decision (If-Match)`، `POST /appeals`.

**شرط صحت و مرز پذیرش**

action برای نسخه قدیم رد و نسخه تازه بررسی شود.

**قرارداد اجرایی و مرز سازگاری**

فرمان action علاوه بر content version باید decision revision و کلید منطقی داشته باشد. نتیجه appeal یا ممیزی جدید در همان content version نیز با revision بالاتر اعمال شود تا action قدیمی بازبینی جدید را برنگرداند.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — تصمیم قابل پیگیری و کنترل race ویرایش.
- **هزینه و ریسک پذیرفته‌شده** — مدیریت backlog و drift مدل.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | تاخیر یا شکست مدل برای دسته‌های ریسک بالا طبق سیاست به pending/review منجر شود. command دیررس با expected version رد و moderation نسخه جدید آغاز شود. |
| Security / Privacy | مدرک فقط برای بازبین مجاز و مدت محدود. redaction داده هویتی و audit تصمیم مدیر. دسترسی cross-tenant مسدود شود. |
| Observability / Testing | نرخ false positive/negative روی sample برچسب‌خورده، oldest review به تفکیک اولویت، stale command و drift مدل. تست اعتراض و تغییر محتوا. |
| Scalability / Trade-off | بررسی قبل از انتشار برای دسته پرخطر اثر انتشار نامطلوب را کاهش می‌دهد و latency کاربر را افزایش می‌دهد. بررسی بعد از انتشار فقط برای سطح ریسک پذیرفته‌شده. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| محتوا پس از classification و قبل از action ویرایش شود | action برای نسخه قدیم رد و نسخه تازه بررسی شود |
| بازبینی انسانی ALLOW شود و callback action خودکار قدیمی BLOCK دیر برسد | revision بالاتر غالب بماند. فرمان قدیمی اثر جدید نداشته باشد و گزارش audit نسخه تصمیم حفظ گردد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability ingest هدف 99.99%. p95 ثبت زیر 150ms. p95 بررسی متن زیر 2s و تصویر زیر 10s، ویدئو برحسب مدت جدا اندازه‌گیری شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تیم policy و مدل معیار دسته‌های حساس را تعیین کنند. ابتدا shadow mode و نمونه‌گیری مستقل برای اندازه‌گیری کیفیت، سپس rollout مرحله‌ای.

policy جدید را در سایه با نمونه برچسب‌خورده و appealهای مصنوعی بسنجید. ابتدا cohort کم‌ریسک را با مانیتور precision و صف بررسی فعال کنید.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

سیاست سالم را برای تصمیم تازه فعال و actionهای باز را با نسخه محتوا تطبیق دهید.

## 8. Review Trigger — شرایط بازنگری

افزایش نرخ appeal موفق یا lag صف. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
