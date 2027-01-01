<div dir="rtl">

# 20 — Multi Warehouse Inventory Reservation

**سامانه رزرو موجودی چندانباره و تخصیص کالا** — تراکنش توزیع‌شده و جبران خطا

## صورت مسئله

چند کانال فروش درخواست رزرو کالا می‌فرستند. سیستم باید سفارش را از انبار مناسب یا چند انبار تأمین کند، موجودی را برای مدت محدود رزرو کند و پس از تأیید خرید قطعی یا آزاد کند. عملیات انبارها مستقل و ممکن است موقتاً قطع باشند.

### نیازمندی‌های عملکردی

- دریافت درخواست چند قلم با کلید یکتا
- تعیین انبارها بر اساس موجودی و موقعیت
- رزرو موقت در یک یا چند انبار
- تأیید یا آزادسازی همه رزروها و جبران شکست جزئی

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۱۰٬۰۰۰ رزرو در ثانیه و جلوگیری از overselling در هر انبار
- اگر یکی از انبارها رزرو را رد کرد یا نتیجه مبهم شد، سفارش نباید به‌صورت کاذب کامل شود

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Allocation Worker`، Class Diagram برای `Allocation Planner`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Multi Warehouse Inventory Reservation](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Sales Channels | External System | درخواست رزرو |
| Inventory Operator | Person | بررسی خطا |
| Multi Warehouse Inventory Reservation | Software System | سامانه رزرو موجودی چندانباره و تخصیص کالا |
| Warehouse Inventory APIs | External System | مالک موجودی انبار |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Sales Channels | Multi Warehouse Inventory Reservation | Requests reservation |
| 2 | Inventory Operator | Multi Warehouse Inventory Reservation | Reviews exceptions |
| 3 | Multi Warehouse Inventory Reservation | Warehouse Inventory APIs | Reserves confirms or releases stock |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Multi Warehouse Inventory Reservation](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Inventory Console | React SPA | رابط پایش |
| Reservation API | Spring Boot | پذیرش رزرو |
| Reservation Database | PostgreSQL | ذخیره فرایند |
| Stock Projection | Redis | نمای تقریبی موجودی |
| Allocation Worker | Java Worker | هماهنگی رزرو انبار |

**دلیل انتخاب معماری:** Reservation API رزرو منطقی را ثبت و Allocation Worker برنامه تأمین را می‌سازد. درخواست رزرو به Inventory Service انبار با کلید پایدار ارسال می‌شود و هر انبار موجودی خودش را اتمیک کنترل می‌کند. Orchestrator وضعیت Saga را نگه می‌دارد و شکست جزئی را با آزادسازی رزروهای موفق جبران می‌کند. نتیجه نامشخص باید استعلام شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Sales Channels | Reservation API | Reserve / confirm / HTTPS |
| 2 | Inventory Operator | Inventory Console | Browser |
| 3 | Inventory Console | Reservation API | Status / HTTPS |
| 4 | Reservation API | Reservation Database | Stores reservation / SQL |
| 5 | Allocation Worker | Reservation Database | Claims saga and records legs |
| 6 | Allocation Worker | Stock Projection | Reads stock projection |
| 7 | Allocation Worker | Warehouse Inventory APIs | Reserve / confirm / release / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Allocation Worker`.

</div>

![C3 — Multi Warehouse Inventory Reservation](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Saga Poller | Java | برداشت کار |
| Allocation Coordinator | Java | هماهنگی فرایند |
| Allocation Planner | Java | تعیین انبار |
| Saga Repository | Java | ثبت وضعیت Saga |
| Warehouse Adapter | HTTP Client | ارتباط انبار |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Saga Poller | Allocation Coordinator | Starts saga |
| 2 | Allocation Coordinator | Allocation Planner | Builds allocation plan |
| 3 | Allocation Planner | Stock Projection | Reads candidate stock |
| 4 | Allocation Coordinator | Saga Repository | Records leg and saga state |
| 5 | Allocation Coordinator | Warehouse Adapter | Reserves / compensates |
| 6 | Saga Repository | Reservation Database | SQL |
| 7 | Warehouse Adapter | Warehouse Inventory APIs | HTTPS |

### جریان اصلی پردازش

1. Reservation API درخواست چند قلم را با کلید یکتا ثبت می‌کند.
2. Allocation Worker از Stock Projection نمای تقریبی موجودی را می‌خواند و Allocation Planner برنامه تخصیص چندانباره می‌سازد.
3. Coordinator هر Leg را با شناسه پایدار به Inventory API انبار می‌فرستد؛ انبار مالک موجودی و مسئول رزرو اتمیک محلی است.
4. پس از موفقیت همه Legها، عملیات تأیید طبق قرارداد انجام می‌شود؛ در شکست قطعی، رزروهای موفق آزاد و Leg مبهم ابتدا استعلام می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Allocation Planner`.

</div>

![C4 — Multi Warehouse Inventory Reservation](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `AllocationPlanner` | class | تعیین برنامه تأمین |
| `Demand` | class | درخواست قلم |
| `WarehouseStock` | class | نمای موجودی |
| `AllocationPlan` | class | برنامه تخصیص |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Multi Warehouse Inventory Reservation](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `RESERVATION_REQUEST` | درخواست رزرو |
| `REQUEST_ITEM` | قلم سفارش |
| `ALLOCATION_LEG` | بخش تخصیص یک انبار |
| `SAGA_ACTION` | اقدام رزرو یا جبران |

**قیدهای مهم داده:** idempotency_key در کانال فروش یکتا است. هر leg و اقدام جبرانی شناسه پایدار دارد؛ موجودی authoritative در پایگاه داده انبارها قرار دارد.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | رزرو اتمیک هر انبار و Saga برای رزرو چندانباره |
| Idempotency | کلید یکتای درخواست و leg_id برای هر انبار |
| Reliability | ثبت وضعیت Saga و جبران قابل تکرار |
| Scalability | تقسیم بر warehouse_id و Worker مستقل |
| Safety | انقضای رزرو، استعلام وضعیت مبهم و جلوگیری از تأیید ناقص |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** انبار اول رزرو موفق و انبار دوم پاسخ timeout داده است.
- **تصمیم معماری و trade-off:** وضعیت شاخه دوم نامشخص ثبت می‌شود و استعلام انجام می‌شود. در شکست قطعی، رزروهای موفق با جبران idempotent آزاد می‌شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** تست شکست جزئی، replay جبران، رزرو هم‌زمان و عدم تأیید ناقص.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Saga-based Multi-warehouse Reservations](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
