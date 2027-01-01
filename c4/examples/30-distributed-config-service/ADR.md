<div dir="rtl">

# ADR-0001 — Atomic configuration generations with watch recovery

**30 — Distributed Configuration Service**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Configuration Platform و SDK (نقش پیشنهادی)
- **Scope** — `Regional Distributor` / `Generation Resolver`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

هزاران instance برنامه تنظیمات غیرمحرمانه خود را از سرویس مرکزی دریافت می‌کنند. تغییر باید validate، مرحله‌ای منتشر و در صورت خطا rollback شود.

**مسئله تصمیم** — snapshot تغییرناپذیر، generation و swap اتمیک SDK

## 2. Decision Drivers — معیارهای تصمیم

- Availability خواندن snapshot 99.99%. p95 زیر 150ms.
- p99 انتشار تغییر هدف 5s برای client متصل در steady state.
- client قطع‌شده از آخرین snapshot معتبر با سقف staleness تعریف‌شده استفاده کند.
- بار پیک تمرینی 48,000 Read/s برای دریافت snapshot یا polling وضعیت و 240 Write/s برای ثبت تغییر و رخداد انتشار.

در این تصمیم، صحت رفتار در آزمون «قطع watch در میان دو delta و دریافت نسخه عقب‌تر» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| استعلام DB به‌ازای هر تصمیم SDK | سیاست جاری | availability اجرای سرویس به شبکه وابسته می‌شود | بررسی و کنار گذاشته شد |
| ارسال delta بدون base revision | ترافیک کم | گم‌شدن یک پیام snapshot ناسازگار می‌سازد | بررسی و کنار گذاشته شد |
| snapshot تغییرناپذیر، generation و swap اتمیک SDK | ارزیابی محلی و بازیابی با snapshot | توزیع نسخه و بودجه stale در قطعی | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**snapshot تغییرناپذیر، generation و swap اتمیک SDK**

Control Plane revision را در DB و snapshot content-addressed ذخیره می‌کند. Release Controller نسل انتشار متناسب با cohort را انتخاب می‌کند. Regional Distributor cache نسخه و watch دارد. SDK ابتدا snapshot معتبر می‌گیرد و سپس تغییر را با cursor دریافت و به‌شکل اتمیک در حافظه swap می‌کند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

revision محتوایی ثابت است و generation انتشار تنها صعودی است. rollback یک generation جدید به محتوای نسخه قبلی می‌سازد. FK revision شامل namespace است.

`PUT /namespaces/{id}/revisions (If-Match)`، `POST /namespaces/{id}/releases`، `GET /config/{namespace}?revision=...`، `GET /watch?cursor=...`.

**شرط صحت و مرز پذیرش**

SDK از snapshot معتبر و نسل غیرکاهشی استفاده کند.

**قرارداد اجرایی و مرز سازگاری**

Snapshot باید namespace، generation، digest و نسخه schema مورد حمایت SDK را bind کند. delta فقط روی base revision درست اعمال و سپس digest تأیید شود. در قطع distributor، مهلت حداکثر staleness و default هر تنظیم حساس تعریف شود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — ارزیابی محلی و بازیابی با snapshot.
- **هزینه و ریسک پذیرفته‌شده** — توزیع نسخه و بودجه stale در قطعی.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | شکاف revision یا cursor قدیمی با full snapshot بازیابی شود. reconnect با jitter. هنگام rollback نسل جدید با محتوای قبلی منتشر شود تا cache از ترتیب خارج نشود. |
| Security / Privacy | RBAC namespace/environment، audit approval و validate digest. secrets از مسیر مدیریت راز جدا دریافت شوند. |
| Observability / Testing | generation skew، oldest disconnected client، reconnect rate و watch fan-out latency. تست قطعی منطقه و تغییر schema ناسازگار. |
| Scalability / Trade-off | watch latency انتشار را کم می‌کند. polling ساده‌تر اما بار و زمان انتشار با تعداد instance افزایش می‌یابد. cache منطقه‌ای هزینه اتصال را کاهش می‌دهد. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| قطع watch در میان دو delta و دریافت نسخه عقب‌تر | SDK از snapshot معتبر و نسل غیرکاهشی استفاده کند |
| قطع watch پس از دریافت نیمی از delta و تغییر generation | SDK نسخه ناقص را فعال نکند. پس از بازیابی snapshot کامل معتبر جایگزین شود و generation هرگز کاهش نیابد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability خواندن snapshot 99.99%. p95 زیر 150ms. p99 انتشار تغییر هدف 5s برای client متصل در steady state. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

SDK و schema contract مالک مشخص داشته باشند. ابتدا محیط آزمایشی، سپس cohort کوچک تولید و gate بر سلامت سرویس مصرف‌کننده.

نسخه‌های SDK را با snapshot/delta و حالت خروج از شبکه آزمایش کنید. canary namespace تا پوشش ACK و freshness مورد انتظار توسعه یابد.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

محتوای نسخه سالم را با generation تازه منتشر و cohort معیوب را خارج کنید.

## 8. Review Trigger — شرایط بازنگری

افزایش age تنظیمات یا تعداد resync. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
