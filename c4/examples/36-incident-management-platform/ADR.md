<div dir="rtl">

# ADR-0001 — Durable incident deduplication and escalation

**36 — Incident Management Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Incident Response و Notification (نقش پیشنهادی)
- **Scope** — `Escalation Worker` / `Escalation Policy`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

هشدارهای چند مانیتورینگ باید هم‌بسته شوند، به فرد on-call برسند، escalation داشته باشند و timeline اقدامات حادثه قابل بازسازی بماند.

**مسئله تصمیم** — incident state و escalation job پایدار با generation

## 2. Decision Drivers — معیارهای تصمیم

- Availability دریافت هشدار هدف 99.99%. p95 ack durable زیر 150ms.
- p99 شروع تلاش ارسال هشدار بحرانی زیر 15s. تحویل بیرونی جدا اندازه‌گیری شود.
- یک acknowledgment معتبر باید escalation بعدی غیرفعال‌نشده را قبل از dispatch متوقف کند.
- بار پیک تمرینی 3,600 Read/s برای incident dashboard، schedule و وضعیت و 12,000 Write/s برای هشدار و رخداد timeline/attempt پذیرفته‌شده.

در این تصمیم، صحت رفتار در آزمون «ACK هم‌زمان موعد escalation و retry پیام» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| ارسال مستقیم هر alert | تأخیر کم | طوفان هشدار و عدم مشاهده ACK | بررسی و کنار گذاشته شد |
| Timer در حافظه هر instance | ساده | restart یا رقابت باعث گم‌شدن deadline می‌شود | بررسی و کنار گذاشته شد |
| incident state و escalation job پایدار با generation | dedup و بازیابی برنامه on-call | نیاز به مدیریت fingerprint و نتیجه مبهم provider | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**incident state و escalation job پایدار با generation**

Intake alertها را durable می‌کند. Correlator بر service/fingerprint partition می‌شود و incident state و outbox را ثبت می‌کند. Scheduler براساس schedule نسخه‌دار و escalation deadline کار را claim می‌کند، recheck وضعیت و نسل را قبل از send انجام می‌دهد. Notifier کانال اصلی و fallback را با provider idempotency ممکن مدیریت می‌کند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

شناسه alert و attempt در نسل incident یکتا باشند. قبل از ارسال eligibility در وضعیت تازه بازبینی شود. ack بر attemptهای آینده اثر دارد.

`POST /alerts:ingest`، `POST /incidents/{id}:acknowledge`، `POST /incidents/{id}:resolve`، `GET /incidents?service=...&cursor=...`.

**شرط صحت و مرز پذیرش**

پس از ACK ثبت‌شده job قدیمی ارسال تازه نسازد و اثر ارسال در حال اجرا قابل پیگیری باشد.

**قرارداد اجرایی و مرز سازگاری**

Fingerprint تنها پیشنهاد گروه‌بندی است. generation رخداد پس از بسته‌شدن و بازشدن مجدد باید افزایش یابد. ACK بر نسل همان incident اعمال می‌شود. ارسال بیرونی درحال اجرا نیازمند receipt و reconciliation است.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — dedup و بازیابی برنامه on-call.
- **هزینه و ریسک پذیرفته‌شده** — نیاز به مدیریت fingerprint و نتیجه مبهم provider.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در storm، هشدار تکراری با aggregation جمع شود اما شمارش رخداد حفظ گردد. ack پس از ارسال بیرونی امکان بازگرداندن پیام را ندارد. نسل از ارسال attempt بعدی جلوگیری می‌کند. قطعی کانال به fallback محدود و با audit منجر شود. |
| Security / Privacy | توکن ingest محدود به service، دسترسی on-call به incident مربوط، شماره تماس رمزنگاری‌شده و audit تغییر schedule. |
| Observability / Testing | alert lag، time-to-first-attempt، time-to-ack، duplicate attempt و missed escalation. تست storm، provider قطع و تغییر shift در حین حادثه. |
| Scalability / Trade-off | هم‌بستگی aggressive تعداد page را کم می‌کند اما ممکن است حادثه مستقل پنهان شود. rule با evidence، split دستی و ارزیابی پس از incident لازم است. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| ACK هم‌زمان موعد escalation و retry پیام | پس از ACK ثبت‌شده job قدیمی ارسال تازه نسازد و اثر ارسال در حال اجرا قابل پیگیری باشد |
| Incident بسته شود و alert تازه همان fingerprint آن را باز کند، سپس ACK قدیمی برسد | ACK قبلی نسل جدید را خاموش نکند؛ escalation تازه فقط طبق زمان‌بندی نسل جدید ایجاد شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability دریافت هشدار هدف 99.99%. p95 ack durable زیر 150ms. p99 شروع تلاش ارسال هشدار بحرانی زیر 15s. تحویل بیرونی جدا اندازه‌گیری شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

runbook مالک هر service و مسیر fallback مشخص شود. تست end-to-end اعلان با مقصد آزمایشی و تمرین incident پرترافیک قبل از rollout.

هشدارهای مصنوعی با storm، ACK race و اختلال notifier را در یک تیم on-call شبیه‌سازی کنید. گسترش پس از تأیید عدم هشدار گمشده و تکرار منطقی.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

ارسال جدید را pause، receiptهای باز را تطبیق و زمان‌بندی را از state پایدار ادامه دهید.

## 8. Review Trigger — شرایط بازنگری

رشد false grouping یا هشدارهای overdue. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
