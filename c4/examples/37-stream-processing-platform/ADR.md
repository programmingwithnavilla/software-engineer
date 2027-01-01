<div dir="rtl">

# ADR-0001 — Checkpointed stream state and idempotent sink

**37 — Stream Processing Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Stream Runtime و مالکان Sink (نقش پیشنهادی)
- **Scope** — `Stateful Worker` / `Window State Engine`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

چند تیم می‌خواهند pipelineهای رویدادی stateful بسازند، join و window اجرا کنند و خروجی قابل بازیابی به دیتابیس یا stream دیگر بنویسند. تکرار و دیررسیدن داده عادی است.

**مسئله تصمیم** — checkpoint هماهنگ state و offset با sink تراکنشی یا business key

## 2. Decision Drivers — معیارهای تصمیم

- Availability Control Plane هدف 99.9%. پردازش job مستقر در قطع Control Plane ادامه یابد.
- p99 پردازش event تا sink در steady state کمتر از 5s برای job بدون window انتظار. پنجره event-time زمان جدا دارد.
- پس از خرابی و بازیابی، نتیجه sink طبق semantics اعلام‌شده (idempotent یا transactional) معتبر باشد.
- بار پیک تمرینی 1,500 استعلام کنترل و 500,000 رخداد data plane در ثانیه. اندازه‌گیری ظرفیت این دو مسیر مستقل است.

در این تصمیم، صحت رفتار در آزمون «قطع Worker میان sink commit و checkpoint و رخداد دیررس» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| ذخیره offset پیش از sink | replay کم | خرابی باعث از دست رفتن اثر می‌شود | بررسی و کنار گذاشته شد |
| تکرار همه پیام‌ها بدون کلید sink | بازیابی ساده | جمع و خروجی تکراری می‌شوند | بررسی و کنار گذاشته شد |
| checkpoint هماهنگ state و offset با sink تراکنشی یا business key | نتیجه قابل بازسازی با event time | هزینه snapshot و محدودیت sink | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**checkpoint هماهنگ state و offset با sink تراکنشی یا business key**

Control Plane job graph و resource quota را ثبت می‌کند. Scheduler workerها را deploy می‌کند. Source Reader offsetها را با checkpoint هماهنگ می‌کند. پردازش partition بر key، state محلی و checkpoint در Object Store دارد. Sink Writer از transaction مربوط به checkpoint یا upsert با کلید business استفاده می‌کند. Watermark محدوده lateness را تعیین می‌کند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

checkpoint شامل offset و snapshot consistent است. sink effect فقط در محدوده قرارداد idempotent/transactional تضمین می‌شود. نسل deployment و commit_ref از اعمال دوباره غیرمجاز جلوگیری می‌کنند.

`POST /jobs`، `POST /jobs/{id}:deploy`، `POST /jobs/{id}:savepoint`، `POST /jobs/{id}:restore`، `GET /jobs/{id}/metrics`.

**شرط صحت و مرز پذیرش**

پس از replay اثر یکتا و نتیجه پنجره صحیح باشد.

**قرارداد اجرایی و مرز سازگاری**

Checkpoint موفق باید state، offset و مصوبه sink همان epoch را به‌طور سازگار پیوند دهد. Sink فاقد transaction یا idempotent key فقط تضمین at-least-once دارد. watermark قبل از تکمیل ورودی‌های مرتبط جلو نرود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — نتیجه قابل بازسازی با event time.
- **هزینه و ریسک پذیرفته‌شده** — هزینه snapshot و محدودیت sink.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر sink غیرتراکنشی پیش از checkpoint اثر گذاشت، replay می‌تواند duplicate تولید کند. sink باید کلید یکتا یا سازوکار reconciliation داشته باشد. داده دیررس به window اصلاحی یا DLQ طبق قرارداد ارسال شود. restart از checkpoint کامل انجام شود. |
| Security / Privacy | service identity per job، credential کوتاه‌عمر source/sink، ACL topic و quota پردازش. جداسازی داده و state بین tenantها. |
| Observability / Testing | source lag، watermark lag، checkpoint duration/failure، backpressure و sink duplicate. تست kill worker وسط checkpoint، rescale و skew کلید. |
| Scalability / Trade-off | checkpoint کوتاه RPO پردازشی و replay را کم می‌کند اما I/O بیشتری دارد. فاصله checkpoint براساس اندازه state و سرعت recovery تنظیم شود. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| قطع Worker میان sink commit و checkpoint و رخداد دیررس | پس از replay اثر یکتا و نتیجه پنجره صحیح باشد |
| Sink commit شود اما Coordinator پیش از ثبت checkpoint بمیرد | replay از checkpoint قبلی همان business key یا commit reference را به کار برد؛ aggregate پس از replay با مرجع برابر باشد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability Control Plane هدف 99.9%. پردازش job مستقر در قطع Control Plane ادامه یابد. p99 پردازش event تا sink در steady state کمتر از 5s برای job بدون window انتظار. پنجره event-time زمان جدا دارد. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تیم platform template و semantics sink را مستند کند. تیم job مالک schema، lateness و invariant خروجی باشد. rollout با replay shadow و مقایسه خروجی قبل از تعویض.

یک job نمایشی با sink idempotent، داده دیررس و crash coordinator را از چند checkpoint بازپخش کنید. rollout job دارای اثر واقعی پس از تأیید semantics sink.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

توقف کنترل‌شده و بازگردانی checkpoint سازگار با نسخه state، همراه reconcile sink.

## 8. Review Trigger — شرایط بازنگری

checkpoint duration یا late event rate از بودجه بگذرد. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
