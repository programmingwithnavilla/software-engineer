<div dir="rtl">

# 87 — سامانه کیف پول و انتقال وجه

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** متوسط · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

کاربر می‌تواند کیف پول دیجیتال خود را با پرداخت از طریق درگاه شارژ کند، موجودی را مشاهده کند و مبلغی به کیف پول کاربر دیگر انتقال دهد. اپراتور پشتیبانی تاریخچه را بررسی می‌کند. انتقال باید اتمیک باشد و برداشت بیشتر از موجودی امکان‌پذیر نباشد.

### نیازمندی‌های عملکردی

- شارژ کیف پول پس از تأیید پرداخت
- انتقال وجه بین دو کیف پول
- مشاهده موجودی و تاریخچه
- بررسی سوابق توسط پشتیبانی
- شناسه یکتا برای هر عملیات مالی

### نیازمندی‌های غیرعملکردی

- سازگاری قوی حساب‌ها و Idempotency
- حسابرسی و عدم از دست رفتن عملیات ثبت‌شده

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Wallet API` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Transfer Service را طراحی کنید.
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
| Wallet User | Person | شارژ و انتقال |
| Support Operator | Person | بررسی سوابق |
| Digital Wallet System | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| Payment Gateway | External System | پرداخت شارژ |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Wallet Portal | React SPA | رابط کاربران و پشتیبانی |
| Wallet API | Spring Boot | منطق عملیات مالی |
| Ledger Database | PostgreSQL | دفتر کل و کلید یکتا |

#### تصمیم طراحی

انتقال با دو ثبت مرتبط بدهکار و بستانکار در یک تراکنش پایگاه داده انجام می‌شود. کنترل هم‌زمانی از برداشت بیش از موجودی جلوگیری می‌کند. برای شارژ، تنها یک ثبت مالی به ازای شناسه پرداخت معتبر مجاز است.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Wallet User | Wallet Portal | Uses / browser |
| 2 | Support Operator | Wallet Portal | Uses / browser |
| 3 | Wallet Portal | Wallet API | Wallet operations / HTTPS |
| 4 | Wallet API | Ledger Database | Atomic ledger writes / SQL |
| 5 | Wallet API | Payment Gateway | Initiates / verifies / HTTPS |
| 6 | Payment Gateway | Wallet API | Top-up callback / HTTPS |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Wallet API` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Wallet Controller | Spring MVC | دریافت درخواست |
| Transfer Service | Java | انتقال بین حساب‌ها |
| Top-up Service | Java | شارژ تأییدشده |
| Balance Policy | Java | بررسی کفایت موجودی |
| Ledger Repository | Java | ثبت اتمیک بدهکار و بستانکار |
| Payment Adapter | Java HTTP Client | تأیید پرداخت شارژ |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Wallet Portal | Wallet Controller | HTTPS / JSON |
| 2 | Payment Gateway | Wallet Controller | Top-up callback |
| 3 | Wallet Controller | Transfer Service | Transfers funds |
| 4 | Wallet Controller | Top-up Service | Requests top-up |
| 5 | Transfer Service | Balance Policy | Checks balance |
| 6 | Transfer Service | Ledger Repository | Debits and credits atomically |
| 7 | Top-up Service | Payment Adapter | Verifies payment |
| 8 | Top-up Service | Ledger Repository | Credits confirmed top-up |
| 9 | Ledger Repository | Ledger Database | SQL transaction |
| 10 | Payment Adapter | Payment Gateway | HTTPS |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Transfer Service` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Transfer Service](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `TransferService` | class | هماهنگی انتقال با ثبت اتمیک دفتر کل |
| `TransferCommand` | class | درخواست انتقال و کلید یکتا |
| `BalancePolicyPort` | interface | قرارداد ارتباط با سیاست موجودی |
| `TransferPlan` | class | برنامه ثبت متوازن دفتر کل |
| `LedgerEntry` | class | یک ثبت بدهکار یا بستانکار |
| `LedgerPort` | interface | قرارداد ثبت اتمیک توسط Repository |
| `TransferResult` | class | نتیجه انتقال |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Ledger Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `WALLET` | کیف پول کاربر یا حساب تسویه |
| `LEDGER_ENTRY` | ثبت مالی بدهکار یا بستانکار |
| `LEDGER_TRANSACTION` | عملیات مالی و کلید یکتا |
| `TOPUP_PAYMENT` | ثبت تلاش شارژ و مرجع پرداخت |

#### قیدهای مهم دیتابیس

- idempotency_key در LEDGER_TRANSACTION یکتا است. gateway_ref نیز برای پرداخت تأییدشده یکتا است.
- هر ثبت مالی حداقل دو قلم دارد و جمع بدهکار و بستانکار در یک ارز باید برابر باشد. شارژ می‌تواند با حساب تسویه متناظر ثبت شود.
- موجودی ذخیره‌شده همراه ثبت دفتر کل در یک تراکنش به‌روزرسانی می‌شود. کنترل کفایت موجودی در مرز همان ثبت انجام می‌شود.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | دفتر کل دوطرفه، تراکنش اتمیک و کنترل موجودی |
| Concurrency | قفل حساب‌ها به ترتیب ثابت یا کنترل نسخه در تراکنش |
| Idempotency | کلید یکتای انتقال و مرجع پرداخت شارژ |
| Auditability | ثبت تغییرناپذیر اقلام دفتر کل و تاریخچه عملیات |
| Security | احراز هویت، کنترل مالکیت کیف پول و TLS |

## نکته امتحانی

دفتر کل Ledger یک مخزن داده در C2 است. Balance Policy یک Component داخلی است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
