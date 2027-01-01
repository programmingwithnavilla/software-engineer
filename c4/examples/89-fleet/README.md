<div dir="rtl">

# 89 — سامانه رهگیری لحظه‌ای ناوگان

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** پیشرفته · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

هزاران دستگاه GPS در خودروهای یک ناوگان به‌صورت پیوسته موقعیت ارسال می‌کنند. سامانه باید موقعیت لحظه‌ای خودروها، مسیر تاریخی و هشدار خروج از محدوده مجاز را به مدیر ناوگان نمایش دهد. داده‌های دیررس یا تکراری هم باید قابل مدیریت باشند.

### نیازمندی‌های عملکردی

- دریافت پیام GPS با شناسه و زمان رویداد
- نمایش آخرین موقعیت هر خودرو و مسیر تاریخی
- شناسایی عبور از محدوده جغرافیایی
- ارسال هشدار به مدیر ناوگان
- مدیریت پیام‌های تکراری و خارج از ترتیب

### نیازمندی‌های غیرعملکردی

- پردازش پیوسته حجم بالا و افقی‌سازی پردازشگر
- عدم عقب‌گرد آخرین موقعیت به دلیل پیام دیررس

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Location Processor` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Geofence Evaluator را طراحی کنید.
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
| Vehicle GPS Devices | External System | ارسال موقعیت |
| Fleet Dispatcher | Person | پایش ناوگان |
| Real-time Fleet Tracking | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| Map Provider | External System | نمایش نقشه پایه |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Telemetry API | Spring Boot | دریافت رویداد مکان |
| Telemetry Topics | Kafka | جریان رویداد |
| Location Processor | Java Worker | پردازش موقعیت و محدوده |
| Location Database | Distributed SQL / time partitions | ذخیره موقعیت و هشدار |
| Fleet Dashboard | React SPA | رابط نقشه و هشدار |
| Fleet Query API | Spring Boot | ارائه اطلاعات ناوگان |

#### تصمیم طراحی

رویدادها با کلید vehicle_id پارتیشن‌بندی می‌شوند. شناسه یکتای رویداد جلوی تکرار را می‌گیرد. موقعیت فعلی فقط وقتی به‌روزرسانی می‌شود که زمان/ترتیب پیام جدید معتبرتر باشد. تاریخچه جدا از نمای آخرین موقعیت در همان مخزن نگهداری می‌شود.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Vehicle GPS Devices | Telemetry API | Publishes telemetry / HTTPS |
| 2 | Telemetry API | Telemetry Topics | Publish / Kafka |
| 3 | Location Processor | Telemetry Topics | Consume / Kafka |
| 4 | Location Processor | Location Database | Updates history and alerts / SQL |
| 5 | Fleet Dispatcher | Fleet Dashboard | Uses / browser |
| 6 | Fleet Dashboard | Fleet Query API | Reads fleet status / HTTPS |
| 7 | Fleet Query API | Location Database | Read latest / history / SQL |
| 8 | Fleet Dashboard | Map Provider | Map tiles / HTTPS |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Location Processor` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Telemetry Consumer | Kafka Client | مصرف رویداد |
| Location Service | Java | هماهنگی پردازش |
| Telemetry Validator | Java | اعتبارسنجی موقعیت |
| Geofence Evaluator | Java | بررسی محدوده مجاز |
| Location Repository | Java | حذف تکراری و ثبت موقعیت |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Telemetry Consumer | Telemetry Topics | Consumes / Kafka |
| 2 | Telemetry Consumer | Location Service | Processes GPS event |
| 3 | Location Service | Telemetry Validator | Validates telemetry |
| 4 | Location Service | Geofence Evaluator | Checks boundary transition |
| 5 | Location Service | Location Repository | Reads state / stores position and alert |
| 6 | Location Repository | Location Database | SQL transaction |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Geofence Evaluator` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Geofence Evaluator](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `GeofenceEvaluator` | class | مقایسه وضعیت قبلی و جدید خودرو |
| `GeofenceRule` | interface | قرارداد بررسی قرارگیری نقطه در محدوده |
| `CircleGeofence` | class | محدوده دایره‌ای |
| `PolygonGeofence` | class | محدوده چندضلعی |
| `GeoPoint` | class | مختصات جغرافیایی |
| `FenceState` | enum | وضعیت قبلی یا اولیه محدوده |
| `Transition` | enum | نوع تغییر وضعیت |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Location Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `VEHICLE` | خودروی ناوگان |
| `POSITION_EVENT` | تاریخچه پیام‌های موقعیت |
| `LATEST_LOCATION` | مرجع آخرین موقعیت معتبر |
| `GEOFENCE` | تعریف محدوده مکانی |
| `VEHICLE_GEOFENCE` | وضعیت عضویت خودرو در محدوده |
| `GEOFENCE_ALERT` | هشدار ورود یا خروج |

#### قیدهای مهم دیتابیس

- شناسه پیام GPS یکتا است. نمای LATEST_LOCATION تنها با پیام جدیدتر تغییر می‌کند و به همان پیام معتبر اشاره می‌کند.
- جفت vehicle_id و geofence_id در VEHICLE_GEOFENCE یکتا است.
- هشدار با قید یکتا روی event_id، geofence_id و transition از ایجاد دوباره جلوگیری می‌کند.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | پارتیشن‌بندی Kafka بر اساس vehicle_id و تکثیر Processor |
| Consistency | به‌روزرسانی شرطی موقعیت جدیدتر و وضعیت محدوده در تراکنش |
| Idempotency | شناسه یکتای رویداد و یکتایی هشدار |
| Performance | ایندکس زمانی و شناسه خودرو برای جست‌وجوی مسیر و نمای آخرین موقعیت |
| Reliability | ثبت پیام در Kafka و امکان بازپردازش پس از خرابی |

## نکته امتحانی

Kafka و Location Processor Container هستند. Geofence Evaluator داخل پردازشگر قرار دارد.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
