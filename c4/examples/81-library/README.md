<div dir="rtl">

# 81 — سامانه امانت کتابخانه

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** مقدماتی · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

یک دانشگاه می‌خواهد سامانه‌ای برای جست‌وجوی کتاب، ثبت امانت و بازگشت کتاب طراحی کند. عضو کتابخانه می‌تواند موجودی کتاب را مشاهده و درخواست امانت ثبت کند. کتابدار تحویل و بازگشت نسخه‌های فیزیکی را ثبت می‌کند. هر نسخه فقط می‌تواند هم‌زمان در اختیار یک عضو باشد.

### نیازمندی‌های عملکردی

- جست‌وجوی کتاب و نسخه‌های موجود
- ثبت امانت و بازگشت و تاریخ سررسید
- بررسی محدودیت تعداد امانت و وضعیت عضویت
- مشاهده امانت‌های فعال و تاریخچه

### نیازمندی‌های غیرعملکردی

- سازگاری موجودی، حتی هنگام درخواست هم‌زمان
- کنترل دسترسی جداگانه عضو و کتابدار

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Library API` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Loan Policy را طراحی کنید.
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
| Library Member | Person | جست‌وجو و درخواست امانت |
| Librarian | Person | ثبت تحویل و بازگشت کتاب |
| Library Lending System | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Library Web App | React SPA | رابط کاربری اعضا و کتابدار |
| Library API | Spring Boot | منطق جست‌وجو و امانت |
| Library Database | PostgreSQL | ذخیره کتاب‌ها، نسخه‌ها و امانت‌ها |

#### تصمیم طراحی

یک Backend و دیتابیس رابطه‌ای برای نیازهای این مسئله کافی است. در زمان امانت، تغییر وضعیت نسخه و ایجاد رکورد امانت در یک تراکنش انجام می‌شود تا دو نفر نتوانند هم‌زمان یک نسخه را امانت بگیرند.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Library Member | Library Web App | Uses / browser |
| 2 | Librarian | Library Web App | Uses / browser |
| 3 | Library Web App | Library API | Search / lend / return / HTTPS |
| 4 | Library API | Library Database | Read and write / SQL |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Library API` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Library Controller | Spring MVC | دریافت درخواست‌ها |
| Catalog Service | Java | جست‌وجوی فهرست |
| Loan Service | Java | مدیریت امانت و بازگشت |
| Loan Policy | Java | کنترل محدودیت امانت |
| Library Repository | Java | خواندن و ثبت داده‌ها |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Library Web App | Library Controller | HTTPS / JSON |
| 2 | Library Controller | Catalog Service | Searches books |
| 3 | Library Controller | Loan Service | Requests loan / return |
| 4 | Loan Service | Loan Policy | Checks lending policy |
| 5 | Catalog Service | Library Repository | Queries catalog |
| 6 | Loan Service | Library Repository | Atomically updates copy and loan |
| 7 | Library Repository | Library Database | SQL |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Loan Policy` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Loan Policy](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `LoanPolicy` | class | اجرای مجموعه قوانین امانت |
| `LoanRule` | interface | قرارداد مشترک قوانین امانت |
| `MembershipRule` | class | بررسی وضعیت فعال عضویت |
| `LoanLimitRule` | class | بررسی سقف تعداد امانت |
| `CopyAvailabilityRule` | class | بررسی قابل امانت بودن نسخه |
| `LoanContext` | class | اطلاعات موردنیاز سیاست امانت |
| `LoanDecision` | class | نتیجه ارزیابی و دلایل رد |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Library Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `BOOK` | مشخصات عنوان کتاب |
| `BOOK_COPY` | نسخه فیزیکی کتاب |
| `MEMBER` | عضو و محدودیت امانت |
| `LOAN` | تاریخچه امانت و بازگشت |

#### قیدهای مهم دیتابیس

- بارکد هر نسخه یکتا است.
- برای یک نسخه حداکثر یک LOAN با returned_at تهی مجاز است. می‌توان از قید یکتا شرطی همراه تراکنش استفاده کرد.
- ثبت امانت و تغییر وضعیت نسخه در یک تراکنش انجام می‌شود.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | قید یکتا برای امانت فعال و ثبت اتمیک نسخه و امانت |
| Concurrency | قفل ردیف نسخه یا تغییر وضعیت شرطی |
| Security | RBAC برای عضو و کتابدار و بررسی مالکیت درخواست |
| Performance | ایندکس ISBN، عنوان و شناسه عضو برای جست‌وجو |
| Reliability | ثبت تاریخچه امانت و تهیه نسخه پشتیبان از دیتابیس |

## نکته امتحانی

عضو و کتابدار Person هستند. Loan Policy داخل Library API اجرا می‌شود و در C3 یک Component است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
