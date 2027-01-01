<div dir="rtl">

# 86 — سامانه پردازش و تبدیل فایل

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** متوسط · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

کاربران فایل‌های حجیم را بارگذاری می‌کنند. سیستم باید فایل را در صف پردازش قرار دهد، آن را به فرمت خروجی تبدیل کند، وضعیت کار را نمایش دهد و در پایان لینک دریافت نتیجه و اعلان ارسال کند.

### نیازمندی‌های عملکردی

- بارگذاری و اعتبارسنجی فایل
- ایجاد Job و نمایش وضعیت
- پردازش غیرهم‌زمان فایل
- ذخیره فایل ورودی و خروجی
- ارسال اعلان پایان یا شکست

### نیازمندی‌های غیرعملکردی

- مقیاس‌پذیری مستقل Workerها
- پردازش قابل تکرار Job و عدم گم‌شدن کار پذیرفته‌شده

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Conversion Worker` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به File Converter را طراحی کنید.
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
| User | Person | بارگذاری و دریافت نتیجه |
| Asynchronous File Conversion | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| Email Service | External System | ارسال اعلان |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Conversion Portal | React SPA | رابط بارگذاری و وضعیت |
| Job API | Spring Boot | مدیریت Job |
| Job Database | PostgreSQL | ذخیره وضعیت Job، lease و نتیجه |
| File Store | S3-compatible | ذخیره فایل‌ها |
| Conversion Worker | Java Worker | پردازش و تبدیل غیرهم‌زمان |

#### تصمیم طراحی

در این راه‌حل ساده از دیتابیس به‌عنوان صف Job پایدار استفاده می‌کنیم. Worker کار را با lease دریافت می‌کند و پس از خرابی، کار قابل برداشت مجدد است. کلید خروجی بر اساس شناسه Job تعیین می‌شود تا پردازش مجدد فایل اضافی ایجاد نکند.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | User | Conversion Portal | Uploads / browser |
| 2 | Conversion Portal | Job API | Submit / status / HTTPS |
| 3 | Job API | Job Database | Records pending job / SQL |
| 4 | Job API | File Store | Writes inputs / HTTPS |
| 5 | Conversion Worker | Job Database | Claims jobs / updates / SQL |
| 6 | Conversion Worker | File Store | Reads and writes files / HTTPS |
| 7 | Conversion Worker | Email Service | Sends notification / HTTPS |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Conversion Worker` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Job Poller | Java | برداشتن Job با lease |
| Conversion Service | Java | هماهنگی تبدیل فایل |
| File Converter | Java | منطق تبدیل فرمت |
| Storage Adapter | S3 SDK | ارتباط با فایل‌استور |
| Job Repository | Java | ثبت وضعیت و تلاش‌ها |
| Email Adapter | HTTP Client | ارسال اعلان |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Job Poller | Job Repository | Claims due job |
| 2 | Job Poller | Conversion Service | Starts processing |
| 3 | Conversion Service | File Converter | Converts file |
| 4 | Conversion Service | Storage Adapter | Reads input / saves output |
| 5 | Conversion Service | Job Repository | Records result / retry |
| 6 | Conversion Service | Email Adapter | Sends notice after success |
| 7 | Job Repository | Job Database | SQL |
| 8 | Storage Adapter | File Store | Object API / HTTPS |
| 9 | Email Adapter | Email Service | HTTPS |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `File Converter` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of File Converter](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `FileConverter` | class | انتخاب راهبرد و اجرای تبدیل |
| `FormatConverter` | interface | قرارداد قالب‌های پشتیبانی‌شده |
| `PdfConverter` | class | نمونه راهبرد تولید PDF برای ورودی پشتیبانی‌شده |
| `ImageConverter` | class | نمونه راهبرد تبدیل تصویر |
| `ConversionRequest` | class | اطلاعات ورودی و فرمت مقصد |
| `ConversionResult` | class | نتیجه و مرجع فایل خروجی |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Job Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `APP_USER` | کاربر مالک فایل |
| `FILE_OBJECT` | متادیتا و کلید فایل در Object Storage |
| `CONVERSION_JOB` | کار تبدیل و مرجع خروجی |
| `JOB_ATTEMPT` | تلاش‌های پردازش |
| `NOTIFICATION` | وضعیت اعلان نتیجه |

#### قیدهای مهم دیتابیس

- FILE_OBJECT تنها متادیتا و کلید فایل را نگه می‌دارد. محتوای فایل در File Store ذخیره می‌شود.
- هر Job یک ورودی دارد و output_file_id تا موفقیت می‌تواند تهی باشد. خروجی با کلید پایدار شناسه Job ثبت می‌شود.
- Job با lease و تغییر وضعیت شرطی به Worker اختصاص می‌یابد. کار ناموفق قابل تلاش مجدد است.
- برای خروجی نهایی قید یکتا روی output_file_id در جدول Job قرار می‌گیرد.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | افزایش Workerها بر اساس تعداد Jobهای آماده |
| Reliability | صف پایدار در جدول Job، lease و تلاش مجدد |
| Idempotency | کلید پایدار خروجی بر مبنای شناسه Job |
| Performance | ذخیره فایل حجیم در Object Storage و پردازش streaming |
| Security | کنترل مالکیت فایل، محدودیت حجم و اعتبارسنجی فرمت |

## نکته امتحانی

فایل‌های حجیم در Object Storage نگهداری می‌شوند و وضعیت Job در دیتابیس. C3 فقط اجزای Conversion Worker را باز می‌کند.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
