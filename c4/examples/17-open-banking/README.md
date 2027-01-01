<div dir="rtl">

# 17 — Open Banking Consent Platform

**سامانه مدیریت رضایت و دسترسی Open Banking** — امنیت، رضایت و کنترل دسترسی

## صورت مسئله

مشتری بانک می‌تواند به یک ارائه‌دهنده خدمات ثالث اجازه دهد برای مدت محدود به اطلاعات مشخص حساب دسترسی داشته باشد. مشتری می‌تواند رضایت را لغو کند. درخواست سرویس ثالث باید بر اساس دامنه مجوز، مالک حساب، زمان و وضعیت رضایت کنترل شود.

### نیازمندی‌های عملکردی

- ثبت درخواست رضایت و تأیید مشتری
- صدور مرجع یا توکن محدود به scope و حساب
- بررسی رضایت و فراخوانی API بانک
- لغو رضایت، انقضا و ثبت حسابرسی

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۱۰٬۰۰۰ درخواست اطلاعات حساب در ثانیه
- لغو رضایت برای عملیات حساس باید بدون اتکا به کش منقضی‌نشده اثر کند

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Access Gateway`، Class Diagram برای `Consent Evaluator`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Open Banking Consent Platform](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Bank Customer | Person | تأیید و لغو رضایت |
| Third Party Provider | External System | درخواست داده حساب |
| Open Banking Consent Platform | Software System | سامانه مدیریت رضایت و دسترسی Open Banking |
| Bank Account API | External System | ارائه اطلاعات حساب |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Bank Customer | Open Banking Consent Platform | Grants or revokes consent |
| 2 | Third Party Provider | Open Banking Consent Platform | Requests scoped data |
| 3 | Open Banking Consent Platform | Bank Account API | Queries consented accounts |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Open Banking Consent Platform](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Consent Portal | React SPA | رابط مشتری |
| Consent API | Spring Boot | مدیریت رضایت |
| Consent Database | PostgreSQL | ذخیره رضایت |
| Access Gateway | Spring Boot | کنترل دسترسی |

**دلیل انتخاب معماری:** Consent API چرخه رضایت را مدیریت می‌کند. Access Gateway درخواست سیستم ثالث را به دامنه و حساب‌های مجاز محدود می‌کند و سپس API حساب بانک را فراخوانی می‌کند. نسخه رضایت و وضعیت لغو در مخزن پایدار authoritative است و داده حساب خارج از سامانه رضایت باقی می‌ماند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Bank Customer | Consent Portal | Browser |
| 2 | Consent Portal | Consent API | Grant / revoke / HTTPS |
| 3 | Consent API | Consent Database | Stores consent / SQL |
| 4 | Third Party Provider | Access Gateway | Scoped request / HTTPS |
| 5 | Access Gateway | Consent Database | Checks current consent / SQL |
| 6 | Access Gateway | Bank Account API | Account data / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Access Gateway`.

</div>

![C3 — Open Banking Consent Platform](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Access Controller | Spring MVC | دریافت درخواست |
| Access Coordinator | Java | هماهنگی کنترل |
| Consent Evaluator | Java | ارزیابی رضایت |
| Consent Repository | Java | دسترسی به رضایت |
| Bank API Adapter | HTTP Client | ارتباط بانک |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Third Party Provider | Access Controller | HTTPS |
| 2 | Access Controller | Access Coordinator | Checks request |
| 3 | Access Coordinator | Consent Repository | Reads current version |
| 4 | Access Coordinator | Consent Evaluator | Evaluates scope and ownership |
| 5 | Access Coordinator | Bank API Adapter | Queries approved account |
| 6 | Consent Repository | Consent Database | SQL |
| 7 | Bank API Adapter | Bank Account API | HTTPS |

### جریان اصلی پردازش

1. مشتری بانک از طریق Consent API رضایت محدود به TPP، حساب‌ها، scope و زمان را ثبت و تأیید می‌کند.
2. TPP درخواست دسترسی را با هویت و مرجع یا توکن رضایت به Access Gateway می‌فرستد.
3. Consent Evaluator مالکیت، scope، انقضا، وضعیت لغو و نسخه رضایت را طبق سیاست معتبر بررسی می‌کند.
4. فقط درخواست پذیرفته‌شده به API حساب بانک ارسال می‌شود؛ تصمیم و رویداد لغو ثبت حسابرسی می‌شوند.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Consent Evaluator`.

</div>

![C4 — Open Banking Consent Platform](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ConsentEvaluator` | class | ارزیابی رضایت |
| `ConsentSnapshot` | class | رضایت نسخه‌دار |
| `AccessRequest` | class | درخواست محدودشده |
| `AccessDecision` | class | نتیجه دسترسی |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Open Banking Consent Platform](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `THIRD_PARTY_PROVIDER` | ارائه‌دهنده ثالث |
| `CONSENT` | رضایت |
| `CONSENT_ACCOUNT` | حساب و scope مجاز |
| `CONSENT_AUDIT` | تاریخچه رضایت |

**قیدهای مهم داده:** پایان اعتبار و وضعیت لغو به‌صورت authoritative بررسی می‌شوند. این طرح نمونه معماری است و الزامات حقوقی رضایت باید بر اساس قرارداد و مقررات مربوط تعیین شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Security | احراز هویت مشتری و TPP، scope محدود و بررسی مالکیت حساب |
| Consistency | کنترل نسخه فعلی و وضعیت revocation در مسیر دسترسی حساس |
| Privacy | عدم نگهداری غیرضروری داده حساب در سامانه رضایت |
| Auditability | ثبت درخواست، رضایت، scope و actor |
| Reliability | timeout مقصد و منع دسترسی وقتی رضایت نامعتبر است |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** مشتری رضایت را لغو کرده ولی TPP توکن قبلی را ارسال می‌کند.
- **تصمیم معماری و trade-off:** توکن به‌تنهایی مجوز کافی نیست؛ وضعیت رضایت authoritative در مسیر حساس بررسی می‌شود و درخواست لغوشده رد می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست revocation race، scope نادرست و دسترسی حساب متعلق به مشتری دیگر.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Authoritative Consent Checks for Sensitive Access](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
