<div dir="rtl">

# 90 — سامانه تطبیق تراکنش‌های بانکی

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** پیشرفته · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

بانک روزانه تراکنش‌های ثبت‌شده در سامانه داخلی را با گزارش شبکه پرداخت تطبیق می‌دهد. رکوردهای هر دو منبع وارد سامانه می‌شوند و موارد همسان، نامطابق یا فاقد رکورد متناظر مشخص می‌شوند. کارشناس مغایرت‌ها را بررسی و نتیجه را تأیید می‌کند.

### نیازمندی‌های عملکردی

- دریافت فایل یا داده تراکنش از دو منبع
- نرمال‌سازی و تطبیق بر اساس شناسه و معیارهای مشخص
- ثبت اختلاف مبلغ، رکورد گمشده و وضعیت مبهم
- بررسی دستی مغایرت‌ها و گزارش نهایی
- امکان اجرای مجدد بازه بدون ایجاد رکورد تکراری

### نیازمندی‌های غیرعملکردی

- قابلیت پردازش دسته‌ای حجم بالا
- حسابرسی، تکرارپذیری و ثبت نسخه معیار تطبیق

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Reconciliation Worker` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Match Engine را طراحی کنید.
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
| Core Banking System | External System | ارسال تراکنش‌های داخلی |
| Payment Network | External System | ارسال گزارش تسویه |
| Reconciliation Analyst | Person | بررسی مغایرت |
| Bank Transaction Reconciliation | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Import API | Spring Boot | دریافت داده منابع |
| Raw Data Store | S3-compatible | ذخیره داده خام |
| Reconciliation Worker | Java Batch Worker | تطبیق دسته‌ای |
| Reconciliation DB | PostgreSQL | ذخیره نتایج و پرونده |
| Review Dashboard | React SPA | رابط بررسی |
| Review API | Spring Boot | مدیریت مغایرت و گزارش |

#### تصمیم طراحی

ورودی خام تغییرناپذیر باقی می‌ماند و هر اجرای تطبیق با شناسه بازه، checksum ورودی و نسخه قانون شناسایی می‌شود. Worker نتیجه همسان، فاقد متناظر یا مبهم را ثبت می‌کند. اجرای دوباره نباید پرونده مشابه را تکرار کند.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Core Banking System | Import API | Uploads records / HTTPS |
| 2 | Payment Network | Import API | Uploads reports / HTTPS |
| 3 | Import API | Raw Data Store | Stores immutable files / HTTPS |
| 4 | Import API | Reconciliation DB | Registers import / SQL |
| 5 | Reconciliation Worker | Raw Data Store | Reads input files / HTTPS |
| 6 | Reconciliation Worker | Reconciliation DB | Claims run / saves matches / SQL |
| 7 | Reconciliation Analyst | Review Dashboard | Uses / browser |
| 8 | Review Dashboard | Review API | Review / report / HTTPS |
| 9 | Review API | Reconciliation DB | Reads and updates cases / SQL |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Reconciliation Worker` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Source Reader | Java / S3 SDK | خواندن فایل ورودی |
| Reconciliation Service | Java | هماهنگی اجرای تطبیق |
| Record Normalizer | Java | یکسان‌سازی فیلدها |
| Match Engine | Java | تطبیق رکوردها |
| Discrepancy Policy | Java | طبقه‌بندی مغایرت |
| Result Repository | Java | ثبت اجرا و شواهد |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Source Reader | Raw Data Store | Reads files / HTTPS |
| 2 | Reconciliation Service | Source Reader | Loads inputs |
| 3 | Reconciliation Service | Record Normalizer | Normalizes records |
| 4 | Reconciliation Service | Match Engine | Matches candidates |
| 5 | Reconciliation Service | Discrepancy Policy | Classifies exceptions |
| 6 | Reconciliation Service | Result Repository | Claims run / stores results |
| 7 | Result Repository | Reconciliation DB | SQL |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Match Engine` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Match Engine](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `MatchEngine` | class | هماهنگی انتخاب راهبرد و تشخیص نتیجه تطبیق |
| `MatchStrategy` | interface | قرارداد جست‌وجوی رکورد متناظر |
| `ReferenceMatch` | class | تطبیق بر اساس شناسه مرجع معتبر |
| `CompositeMatch` | class | تطبیق با معیار ترکیبی و تشخیص ابهام |
| `NormalizedRecord` | class | نمای استاندارد رکورد ورودی |
| `MatchResult` | class | نتیجه و شواهد تطبیق |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Result Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `IMPORT_FILE` | منبع خام بانک یا شبکه پرداخت |
| `NORMALIZED_RECORD` | رکورد نرمال‌شده ورودی |
| `RECON_RUN` | اجرای تطبیق با نسخه معیار |
| `MATCH_RESULT` | نتیجه تطبیق و دلیل مغایرت |
| `DISCREPANCY_CASE` | پرونده مغایرت |
| `CASE_REVIEW` | تاریخچه بررسی کارشناس |

#### قیدهای مهم دیتابیس

- اجرای منطقی تطبیق با دو شناسه فایل، checksum داده و نسخه قانون شناسایی می‌شود. فایل خام تغییرناپذیر نگه داشته می‌شود.
- برای هر MATCH_RESULT حداقل یکی از bank_record_id یا network_record_id باید مقدار داشته باشد. در رکورد گمشده سمت مقابل تهی است.
- نتیجه و پرونده در اجرای مجدد با کلید منطقی یکتا ثبت یا بازیابی می‌شوند. موارد مبهم با دلیل و نامزدهای تطبیق نگهداری می‌شوند.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | پردازش دسته‌ای موازی بر اساس بازه یا پارتیشن تراکنش |
| Idempotency | شناسه اجرای منطقی، نسخه معیار و قید یکتای نتیجه |
| Auditability | نسخه قانون، ورودی خام تغییرناپذیر و تاریخچه بررسی |
| Reliability | ثبت وضعیت run، نقطه پیشرفت و امکان اجرای مجدد |
| Security | TLS، کنترل دسترسی کارشناس و رمزنگاری داده‌های حساس |

## نکته امتحانی

سامانه بانکی و شبکه پرداخت External System هستند. Match Engine یک Component است و Worker اجرای دسته‌ای یک Container است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
