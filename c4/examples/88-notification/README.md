<div dir="rtl">

# 88 — سامانه ارسال اعلان چندکاناله

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** پیشرفته · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

چندین سامانه سازمانی درخواست ارسال اعلان از طریق SMS و Email را به یک پلتفرم مرکزی می‌فرستند. ارسال باید با محدودیت نرخ، تلاش مجدد و چند ارائه‌دهنده مدیریت شود. اپراتور وضعیت ارسال و خطاها را رصد می‌کند.

### نیازمندی‌های عملکردی

- دریافت درخواست اعلان با شناسه یکتا و کانال
- ارسال غیرهم‌زمان پیام
- مدیریت Retry و Rate Limit
- ثبت وضعیت و تلاش‌ها
- نمایش وضعیت ارسال و خطا به اپراتور

### نیازمندی‌های غیرعملکردی

- پردازش حجم بالا با صف پایدار و Worker قابل افزایش
- حفظ درخواست، مقاومت در برابر پیام تکراری و قطعی ارائه‌دهنده

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Delivery Worker` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Retry & Rate Policy را طراحی کنید.
5. **ERD:** ساختار دیتابیس و قیدهای موردنیاز را طراحی کنید.
6. راهکار نیازمندی‌های غیرعملکردی را توضیح دهید.

## پاسخ نمونه

### سطح ۱: C1 — System Context

**به چه سؤالی پاسخ می‌دهد؟** چه افراد و سیستم‌هایی با سامانه در ارتباط هستند؟

</div>

![C1 — System Context Diagram](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Enterprise Applications | External System | ارسال درخواست اعلان |
| Operations Analyst | Person | پایش وضعیت |
| Multi-channel Notification Platform | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| SMS Provider | External System | ارسال پیامک |
| Email Provider | External System | ارسال ایمیل |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Operations Dashboard | React SPA | نمایش وضعیت و خطا |
| Notification API | Spring Boot | پذیرش و پیگیری اعلان |
| Delivery Database | Distributed SQL | ذخیره درخواست و تلاش |
| Outbox Relay | Java Worker | انتشار رویداد پایدار |
| Notification Queue | Kafka Topics | انتقال پیام‌های آماده |
| Delivery Worker | Java Worker | ارسال چندکاناله |

#### تصمیم طراحی

API درخواست را همراه Outbox ذخیره می‌کند. Relay آن را منتشر و Workerها بر اساس کانال و ظرفیت ارائه‌دهنده پردازش می‌کنند. در خرابی موقت، ارسال با شناسه پایدار و backoff تکرار می‌شود. برای تضمین عدم ارسال تکراری بیرونی، قرارداد Idempotency ارائه‌دهنده نیز لازم است.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Enterprise Apps | Notification API | Submit / HTTPS + JSON |
| 2 | Operations Analyst | Operations Dashboard | Uses / browser |
| 3 | Operations Dashboard | Notification API | Track / HTTPS |
| 4 | Notification API | Delivery Database | Stores request and outbox / SQL |
| 5 | Outbox Relay | Delivery Database | Reads outbox / SQL |
| 6 | Outbox Relay | Notification Queue | Publishes / Kafka |
| 7 | Delivery Worker | Notification Queue | Consumes / Kafka |
| 8 | Delivery Worker | Delivery Database | Records attempts / SQL |
| 9 | Delivery Worker | SMS Provider | Sends SMS / HTTPS |
| 10 | Delivery Worker | Email Provider | Sends email / HTTPS |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Delivery Worker` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Message Consumer | Kafka Client | مصرف پیام |
| Delivery Coordinator | Java | هماهنگی ارسال |
| Retry & Rate Policy | Java | کنترل نرخ و تلاش مجدد |
| Delivery Repository | Java | ثبت تلاش و حذف تکراری |
| Provider Adapters | HTTP Clients | ارتباط با ارائه‌دهندگان |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Message Consumer | Notification Queue | Consumes / Kafka |
| 2 | Message Consumer | Delivery Coordinator | Handles event |
| 3 | Delivery Coordinator | Retry & Rate Policy | Checks rate / retry |
| 4 | Delivery Coordinator | Delivery Repository | Deduplicates and records attempts |
| 5 | Delivery Coordinator | Provider Adapters | Dispatches by channel |
| 6 | Delivery Repository | Delivery Database | SQL |
| 7 | Provider Adapters | SMS Provider | HTTPS |
| 8 | Provider Adapters | Email Provider | HTTPS |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Retry & Rate Policy` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Retry & Rate Policy](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DeliveryPolicy` | class | ترکیب محدودیت نرخ و تلاش مجدد |
| `RetryStrategy` | interface | قرارداد محاسبه زمان تلاش بعدی |
| `ExponentialBackoff` | class | محاسبه Backoff و حد تلاش |
| `RateLimitPolicy` | class | بررسی سهمیه کانال یا ارائه‌دهنده |
| `AttemptContext` | class | داده نتیجه تلاش قبلی |
| `QuotaState` | class | وضعیت سهمیه جاری |
| `DeliveryDecision` | class | تصمیم ارسال، تأخیر یا توقف |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Delivery Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `NOTIFICATION_REQUEST` | درخواست اعلان و زمان تلاش بعدی |
| `DELIVERY_ATTEMPT` | تاریخچه ارسال |
| `PROVIDER` | ارائه‌دهنده کانال |
| `OUTBOX_EVENT` | انتشار پایدار درخواست |
| `RATE_LIMIT_BUCKET` | وضعیت سهمیه در بازه |

#### قیدهای مهم دیتابیس

- idempotency_key برای درخواست و ترکیب request_id و attempt_no برای تلاش یکتا هستند.
- تلاش‌ها و وضعیت ارسال با کلید ثابت ثبت می‌شوند. شمارنده سهمیه ارائه‌دهنده با تغییر اتمیک یا قفل توزیع‌شده هماهنگ می‌شود.
- پیام غیرقابل ارسال پس از تعداد تلاش تعریف‌شده به وضعیت FAILED می‌رسد و قابل بررسی است.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | افزایش Worker و پارتیشن‌بندی پیام‌ها بر اساس کانال یا کلید درخواست |
| Reliability | Transactional Outbox، صف پایدار و Retry با سقف مشخص |
| Rate limiting | کنترل سهمیه سراسری ارائه‌دهنده با شمارنده اتمیک |
| Idempotency | مصرف‌کننده مقاوم در برابر تکرار و کلید idempotency ارائه‌دهنده در صورت پشتیبانی |
| Observability | ثبت هر تلاش، نرخ خطا و زمان تأخیر صف |

## نکته امتحانی

Kafka یک Container انتقال داده است. Retry Policy داخل Worker یک Component است و نمودار C3 فقط یک Worker را باز می‌کند.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
