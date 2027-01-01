<div dir="rtl">

# 85 — سامانه رزرو صندلی و فروش بلیت

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** متوسط · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

سامانه فروش بلیت رویدادها باید صندلی‌های شماره‌دار را نمایش دهد. خریدار صندلی را حداکثر برای پنج دقیقه موقتاً رزرو می‌کند و پس از پرداخت، بلیت قطعی می‌شود. برگزارکننده ظرفیت و قیمت رویداد را مدیریت می‌کند.

### نیازمندی‌های عملکردی

- نمایش صندلی‌های آزاد و قیمت
- رزرو موقت با زمان انقضا
- صدور بلیت پس از پرداخت معتبر
- آزادسازی رزرو منقضی‌شده
- مدیریت رویداد توسط برگزارکننده

### نیازمندی‌های غیرعملکردی

- جلوگیری از فروش هم‌زمان یک صندلی
- تعیین تکلیف رقابت انقضا و تأیید پرداخت

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Reservation API` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Seat Hold Policy را طراحی کنید.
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
| Ticket Buyer | Person | رزرو و خرید بلیت |
| Event Organizer | Person | مدیریت رویداد |
| Seat Reservation and Ticketing | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| Payment Gateway | External System | پردازش پرداخت |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Ticket Web App | React SPA | رابط انتخاب صندلی |
| Reservation API | Spring Boot | منطق رزرو و صدور بلیت |
| Reservation DB | PostgreSQL | ذخیره صندلی و رزرو |
| Expiry Worker | Java Worker | آزادسازی رزرو منقضی |

#### تصمیم طراحی

برای هر صندلی وضعیت AVAILABLE، HELD یا SOLD نگه می‌داریم. Worker فقط رزروی را آزاد می‌کند که هنوز HELD و منقضی شده باشد. تأیید پرداخت و انقضا با قفل یا تغییر شرطی وضعیت رقابت نمی‌کنند. پرداخت دیررس باید طبق قرارداد بازپرداخت یا بررسی شود.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Ticket Buyer | Ticket Web App | Uses / browser |
| 2 | Event Organizer | Ticket Web App | Uses / browser |
| 3 | Ticket Web App | Reservation API | Reserve / purchase / HTTPS |
| 4 | Reservation API | Reservation DB | Atomically holds seats / SQL |
| 5 | Reservation API | Payment Gateway | Initiate / verify / HTTPS |
| 6 | Payment Gateway | Reservation API | Payment callback / HTTPS |
| 7 | Expiry Worker | Reservation DB | Expires holds / SQL |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Reservation API` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Reservation Controller | Spring MVC | دریافت درخواست |
| Reservation Service | Java | مدیریت رزرو و فروش |
| Seat Hold Policy | Java | بررسی زمان و وضعیت رزرو |
| Reservation Repository | Java | ثبت اتمیک صندلی |
| Payment Adapter | Java HTTP Client | تأیید پرداخت |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Ticket Web App | Reservation Controller | HTTPS / JSON |
| 2 | Payment Gateway | Reservation Controller | Payment callback |
| 3 | Reservation Controller | Reservation Service | Reserve / confirm |
| 4 | Reservation Service | Seat Hold Policy | Checks seat and expiry |
| 5 | Reservation Service | Reservation Repository | Atomically changes seat state |
| 6 | Reservation Service | Payment Adapter | Verifies payment |
| 7 | Reservation Repository | Reservation DB | SQL |
| 8 | Payment Adapter | Payment Gateway | HTTPS |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Seat Hold Policy` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Seat Hold Policy](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SeatHoldPolicy` | class | تصمیم درباره امکان رزرو یا تأیید |
| `SeatState` | class | وضعیت فعلی صندلی |
| `SeatStatus` | enum | حالت‌های مجاز صندلی |
| `SeatHold` | class | رزرو موقت و زمان انقضا |
| `HoldDecision` | class | نتیجه بررسی رزرو یا تأیید |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Reservation Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `EVENT` | اطلاعات رویداد |
| `SEAT` | صندلی شماره‌دار |
| `BUYER` | خریدار بلیت |
| `RESERVATION` | رزرو موقت یا قطعی |
| `PAYMENT` | پرداخت رزرو |
| `TICKET` | بلیت نهایی |

#### قیدهای مهم دیتابیس

- جفت event_id و seat_number یکتا است. هر صندلی حداکثر یک رزرو فعال یا فروخته‌شده دارد.
- expires_at در هنگام رزرو تعیین می‌شود. تأیید پرداخت و انقضا با تغییر وضعیت شرطی یا قفل یک رکورد هماهنگ می‌شوند.
- ticket_code و reservation_id در TICKET یکتا هستند تا صدور تکراری بلیت ممکن نباشد.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | قید یکتا و گذار اتمیک AVAILABLE، HELD و SOLD |
| Concurrency | قفل یا compare-and-set وضعیت رزرو در رقابت پرداخت و انقضا |
| Idempotency | مرجع پرداخت و شناسه بلیت یکتا |
| Reliability | رسیدگی به پرداخت دیررس طبق قرارداد و ثبت تاریخچه |
| Performance | ایندکس event_id، status و expires_at برای نمایش و Worker |

## نکته امتحانی

Expiry Worker چون مستقل اجرا می‌شود Container است. Seat Hold Policy یک Component درون Reservation API است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
