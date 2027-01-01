<div dir="rtl">

# 12 — Real Time Ride Dispatch

**سامانه تخصیص لحظه‌ای سفر و راننده** — پردازش مکانی و هم‌زمانی

## صورت مسئله

مسافر درخواست سفر می‌دهد و سیستم باید راننده نزدیک را مطابق منطقه، وضعیت و ظرفیت انتخاب کند. رانندگان موقعیت زنده ارسال می‌کنند و پیشنهاد سفر را می‌پذیرند یا رد می‌کنند. هیچ راننده‌ای نباید هم‌زمان به دو سفر تخصیص یابد.

### نیازمندی‌های عملکردی

- دریافت درخواست سفر و موقعیت رانندگان
- جست‌وجوی مکانی راننده‌های در دسترس
- ارسال پیشنهاد با زمان انقضا
- تأیید تخصیص اتمیک و نمایش وضعیت سفر

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۱۰۰٬۰۰۰ راننده متصل و ۲٬۰۰۰ درخواست سفر در ثانیه
- پیشنهاد اولیه p95 کمتر از یک ثانیه و جلوگیری از تخصیص دوگانه

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Matching Worker`، Class Diagram برای `Candidate Ranker`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Real Time Ride Dispatch](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Rider | Person | درخواست سفر |
| Driver | Person | موقعیت و پذیرش پیشنهاد |
| Real Time Ride Dispatch | Software System | سامانه تخصیص لحظه‌ای سفر و راننده |
| Routing Provider | External System | برآورد زمان مسیر |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Rider | Real Time Ride Dispatch | Requests rides |
| 2 | Driver | Real Time Ride Dispatch | Sends GPS and accepts offers |
| 3 | Real Time Ride Dispatch | Routing Provider | Estimates ETA |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Real Time Ride Dispatch](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Rider and Driver App | Mobile App | رابط سفر و راننده |
| Ride API | Spring Boot | مدیریت سفر |
| Dispatch Database | PostgreSQL | ذخیره سفر |
| Location API | Spring Boot | مدیریت موقعیت زنده |
| Geo Store | Redis GEO | مخزن مکانی |
| Matching Worker | Java Worker | تخصیص راننده |

**دلیل انتخاب معماری:** موقعیت زنده در مخزن مکانی Redis نگهداری می‌شود و داده سفر در دیتابیس رابطه‌ای پایدار ثبت می‌شود. Matching Worker رانندگان نزدیک را رتبه‌بندی و پیشنهاد را با شناسه یکتا ثبت می‌کند. پذیرش راننده فقط از طریق update شرطی وضعیت سفر و راننده معتبر می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Rider | Rider and Driver App | Uses app |
| 2 | Driver | Rider and Driver App | Uses app |
| 3 | Rider and Driver App | Ride API | Ride operations / HTTPS |
| 4 | Rider and Driver App | Location API | GPS / HTTPS |
| 5 | Ride API | Dispatch Database | Trip and acceptance / SQL |
| 6 | Location API | Geo Store | Updates location / RESP |
| 7 | Matching Worker | Geo Store | Finds nearby candidates |
| 8 | Matching Worker | Dispatch Database | Claims trip and writes offer / SQL |
| 9 | Matching Worker | Routing Provider | ETA / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Matching Worker`.

</div>

![C3 — Real Time Ride Dispatch](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Pending Ride Poller | Java | دریافت سفر آماده |
| Matching Coordinator | Java | هماهنگی تطبیق |
| Candidate Finder | Java | جست‌وجوی نامزد |
| Candidate Ranker | Java | رتبه‌بندی راننده |
| Offer Repository | Java | ثبت پیشنهاد موقت |
| ETA Adapter | HTTP Client | برآورد زمان |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Pending Ride Poller | Matching Coordinator | Starts match |
| 2 | Matching Coordinator | Candidate Finder | Finds candidates |
| 3 | Candidate Finder | Geo Store | Geo query |
| 4 | Matching Coordinator | ETA Adapter | Gets ETA |
| 5 | ETA Adapter | Routing Provider | HTTPS |
| 6 | Matching Coordinator | Candidate Ranker | Ranks candidates |
| 7 | Matching Coordinator | Offer Repository | Stores offer |
| 8 | Offer Repository | Dispatch Database | SQL |

### جریان اصلی پردازش

1. موقعیت زنده راننده در نمای مکانی Redis به‌روزرسانی می‌شود و درخواست سفر در دیتابیس پایدار ثبت می‌شود.
2. Matching Worker از نمای مکانی نامزدها را می‌گیرد؛ Candidate Ranker رانندگان مناسب را رتبه‌بندی و Offer با زمان انقضا تولید می‌کند.
3. پذیرش Offer از طریق به‌روزرسانی شرطی وضعیت سفر و راننده در دیتابیس authoritative بررسی می‌شود.
4. Offer ردشده یا منقضی با وضعیت پایدار بازیابی می‌شود و در صورت نیاز نامزد بعدی انتخاب می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Candidate Ranker`.

</div>

![C4 — Real Time Ride Dispatch](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CandidateRanker` | class | مرتب‌سازی نامزدها |
| `RankingRule` | interface | قرارداد امتیازدهی |
| `EtaRule` | class | امتیاز زمان رسیدن |
| `Candidate` | class | اطلاعات راننده نامزد |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Real Time Ride Dispatch](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `RIDE_REQUEST` | درخواست سفر |
| `DRIVER` | وضعیت راننده |
| `RIDE_OFFER` | پیشنهاد سفر |
| `ASSIGNMENT` | تخصیص قطعی |

**قیدهای مهم داده:** برای هر سفر و هر راننده صرفاً یک تخصیص فعال مجاز است. پذیرش offer منقضی یا راننده غیرآزاد در تراکنش رد می‌شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Performance | جست‌وجوی مکانی محدود به منطقه و cache موقعیت |
| Consistency | تخصیص اتمیک راننده و سفر و بررسی انقضای offer |
| Scalability | تقسیم کار بر اساس شهر یا منطقه |
| Reliability | Outbox یا صف پایدار و بازیابی پیشنهاد منقضی |
| Security | اعتبارسنجی هویت راننده و مسافر و محدودیت داده مکانی |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** دو مسافر هم‌زمان یک راننده را انتخاب کرده‌اند.
- **تصمیم معماری و trade-off:** نمای مکان فقط برای انتخاب نامزد است؛ تخصیص نهایی با شرط یکتا و تراکنش روی وضعیت authoritative انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** رقابت پذیرش offer، انقضای هم‌زمان و قطع موقعیت زنده.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Transactional Ride Assignment with Geo Projection](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
