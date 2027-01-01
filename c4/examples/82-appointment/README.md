<div dir="rtl">

# 82 — سامانه نوبت‌دهی درمانگاه

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** مقدماتی · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

یک درمانگاه به سامانه‌ای نیاز دارد که بیمار نوبت‌های خالی پزشکان را ببیند، نوبت بگیرد یا لغو کند. پذیرش و پزشک می‌توانند برنامه ساعات کاری را مدیریت کنند. پس از ثبت نوبت پیامک اطلاع‌رسانی ارسال شود.

### نیازمندی‌های عملکردی

- نمایش زمان‌های آزاد پزشک
- رزرو یا لغو نوبت بدون رزرو دوباره یک بازه
- مدیریت برنامه زمانی توسط پذیرش و پزشک
- ارسال پیامک تأیید

### نیازمندی‌های غیرعملکردی

- سازگاری رزرو، کنترل دسترسی و زمان پاسخ مناسب
- خرابی ارسال پیامک نباید رزرو ثبت‌شده را از بین ببرد

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Appointment API` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Availability Policy را طراحی کنید.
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
| Patient | Person | رزرو یا لغو نوبت |
| Clinic Staff | Person | مدیریت برنامه پزشکان |
| Clinic Appointment System | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| SMS Gateway | External System | ارسال پیامک |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Booking Web App | React SPA | رابط رزرو و مدیریت |
| Appointment API | Spring Boot | منطق رزرو و لغو |
| Appointment DB | PostgreSQL | ذخیره نوبت و برنامه |

#### تصمیم طراحی

قید یکتا یا قفل روی بازه نوبت از رزرو هم‌زمان جلوگیری می‌کند. پیامک پس از commit ارسال می‌شود. در صورت شکست ارسال، وضعیت ارسال ناموفق ثبت می‌شود تا بتوان دوباره تلاش کرد.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Patient | Booking Web App | Uses / browser |
| 2 | Clinic Staff | Booking Web App | Uses / browser |
| 3 | Booking Web App | Appointment API | Books / manages / HTTPS |
| 4 | Appointment API | Appointment DB | Reserves slots / SQL transaction |
| 5 | Appointment API | SMS Gateway | Sends confirmation / HTTPS |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Appointment API` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Booking Controller | Spring MVC | دریافت درخواست |
| Appointment Service | Java | مدیریت رزرو و لغو |
| Availability Policy | Java | بررسی زمان آزاد |
| Appointment Repository | Java | ثبت اتمیک نوبت |
| SMS Adapter | Java HTTP Client | ارسال تأیید پس از ثبت |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Booking Web App | Booking Controller | HTTPS / JSON |
| 2 | Booking Controller | Appointment Service | Books / cancels |
| 3 | Appointment Service | Availability Policy | Checks availability |
| 4 | Appointment Service | Appointment Repository | Reserves or releases |
| 5 | Appointment Service | SMS Adapter | Requests confirmation |
| 6 | Appointment Repository | Appointment DB | SQL |
| 7 | SMS Adapter | SMS Gateway | HTTPS |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Availability Policy` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Availability Policy](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `AvailabilityPolicy` | class | اجرای بررسی‌های آزاد بودن بازه |
| `SlotRule` | interface | قرارداد بررسی شرایط رزرو |
| `WorkingHoursRule` | class | بررسی ساعات کاری |
| `UnreservedSlotRule` | class | بررسی وضعیت رزرو |
| `FutureSlotRule` | class | بررسی اینکه نوبت در گذشته نباشد |
| `SlotContext` | class | وضعیت بازه زمانی هنگام بررسی |
| `BookingDecision` | class | نتیجه پذیرش یا رد رزرو |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Appointment Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `DOCTOR` | پزشک و مشخصات او |
| `TIME_SLOT` | بازه قابل رزرو پزشک |
| `PATIENT` | مشخصات بیمار |
| `APPOINTMENT` | رزرو و وضعیت نوبت |
| `NOTIFICATION` | وضعیت ارسال پیامک |

#### قیدهای مهم دیتابیس

- هر بازه متعلق به یک پزشک است و start_at باید کوچک‌تر از end_at باشد.
- در هر زمان فقط یک APPOINTMENT فعال برای slot_id مجاز است. بازه لغوشده می‌تواند مجدداً رزرو شود.
- وضعیت ارسال پیامک مستقل از وضعیت نوبت ثبت و دوباره تلاش می‌شود.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | ثبت رزرو در تراکنش و قید یکتای نوبت فعال |
| Concurrency | قفل بازه یا تغییر شرطی AVAILABLE به RESERVED |
| Reliability | ثبت وضعیت ناموفق ارسال و امکان تلاش مجدد پس از commit |
| Security | محدودکردن دسترسی بیمار به نوبت‌های خود و دسترسی پذیرش |
| Performance | ایندکس doctor_id و start_at |

## نکته امتحانی

در C1 سامانه پیامک بیرونی است. SMS Adapter در C3 بخش داخلی ارتباط با سامانه پیامک محسوب می‌شود.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
