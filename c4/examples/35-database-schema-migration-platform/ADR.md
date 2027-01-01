<div dir="rtl">

# ADR-0001 — Fenced expand-contract schema migration

**35 — Database Schema Migration Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Migration Platform و DBA (نقش پیشنهادی)
- **Scope** — `Migration Orchestrator` / `Stage Transition Policy`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

تیم‌های محصول باید تغییر schema پایگاه داده بزرگ را با کمترین اختلال، ردیابی پیشرفت و امکان توقف انجام دهند. بعضی نسخه‌های قدیمی برنامه در زمان migration فعال‌اند.

**مسئله تصمیم** — طرح مرحله‌ای immutable با fencing و backfill مشروط

## 2. Decision Drivers — معیارهای تصمیم

- Availability Control Plane 99.9%. p95 دریافت وضعیت زیر 300ms.
- هدف افزایش p99 latency مسیر اصلی حداکثر 10% نسبت به baseline تحت بار آزمون.
- یک migration ناسازگار در هر target و اجرای contract پس از احراز سازگاری همه clientهای فعال.
- بار پیک تمرینی 1,800 Read/s برای وضعیت plan و پیشرفت target و 360 Write/s برای ثبت checkpoint، مرحله یا تأیید.

در این تصمیم، صحت رفتار در آزمون «backfill هم‌زمان تغییر رکورد و خروج Worker» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| تغییر schema یک‌مرحله‌ای | سرعت تحویل | نسخه قبلی برنامه و DB قفل آسیب می‌بینند | بررسی و کنار گذاشته شد |
| مهاجرت دستی با script آزاد | انعطاف | resume و ترتیب اجرای دو اپراتور مبهم است | بررسی و کنار گذاشته شد |
| طرح مرحله‌ای immutable با fencing و backfill مشروط | همزیستی نسخه‌ها و کنترل بار DB | زمان طولانی dual schema و پیچیدگی gate | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**طرح مرحله‌ای immutable با fencing و backfill مشروط**

Control Plane plan را validate و immutable ذخیره می‌کند. Orchestrator per target lease/fencing می‌گیرد. Schema Adapter مرحله DDL مناسب موتور را انجام می‌دهد. Backfill Worker شرط version/value دارد و checkpoint ثبت می‌کند. Safety Gate از metrics DB و نسخه active app برای ادامه تصمیم می‌گیرد.

**قیدهای داده و قرارداد یکپارچه‌سازی**

unique روی migration_id و target_id و یک migration ناسازگار فعال برای هر target. contract بدون احراز سازگاری و backfill کامل مجاز نیست.

`POST /migrations`، `POST /migrations/{id}:start (Idempotency-Key)`، `POST /migrations/{id}:pause`، `GET /migrations/{id}/targets`.

**شرط صحت و مرز پذیرش**

مقدار تازه overwrite نشود و کار از checkpoint ادامه یابد.

**قرارداد اجرایی و مرز سازگاری**

Backfill باید فقط فیلدهای تحت مالکیت migration را با compare-version اصلاح کند. مرحله contract destructive پس از اثبات صفر وابستگی نسخه قدیم و حفظ snapshot بازیابی آغاز شود. DDL غیرتراکنشی با استعلام وضعیت موتور و checkpoint ادامه یابد.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — همزیستی نسخه‌ها و کنترل بار DB.
- **هزینه و ریسک پذیرفته‌شده** — زمان طولانی dual schema و پیچیدگی gate.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از timeout DDL، وضعیت schema واقعی با plan مقایسه شود. backfill فقط range تأییدنشده و شرط لازم را اعمال کند. در pause بعد از batch جاری checkpoint شود. contract ناسازگار با active client متوقف گردد. |
| Security / Privacy | مجوز موقت target، تأیید مستقل DDL حساس، audit plan digest و ممنوعیت اجرای متن DDL خارج از plan تأییدشده. |
| Observability / Testing | replica lag، lock wait، p99 target، progress و mismatch شمارش/نمونه. تست crash بعد از DDL، schema drift و توقف به‌علت latency. |
| Scalability / Trade-off | dual-write یا read-compatible window سرعت مهاجرت را زیاد می‌کند ولی نگهداری دو representation پیچیده است. contract فقط بعد از پایان backfill و حذف مخاطره client قدیمی. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| backfill هم‌زمان تغییر رکورد و خروج Worker | مقدار تازه overwrite نشود و کار از checkpoint ادامه یابد |
| Crash پس از اجرای DDL موفق پیش از ثبت وضعیت step | resume ابتدا schema موجود را استعلام کند و DDL خطرناک تکراری اجرا نشود. gate مرحله بعد صرفاً پس از اثبات پیش‌شرط‌ها باز شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability Control Plane 99.9%. p95 دریافت وضعیت زیر 300ms. هدف افزایش p99 latency مسیر اصلی حداکثر 10% نسبت به baseline تحت بار آزمون. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ADR برای هر migration حساس و برنامه مسئولیت target. ابتدا canary shard، سپس waves کنترل‌شده با gate خودکار.

در کپی DB با نسخه‌های old/new اپلیکیشن هم‌زمان، expand و backfill تحت بار واقعی نمونه اجرا کنید. contract صرفاً پس از بررسی usage و آزمون restore.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

پیش از contract، برنامه را به نسخه سازگار برگردانید. پس از حذف schema از restore یا migration جبرانی استفاده کنید.

## 8. Review Trigger — شرایط بازنگری

قفل DDL، lag replica یا فقدان سازگاری نسخه فعال. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
