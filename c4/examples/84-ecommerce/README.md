<div dir="rtl">

# 84 — سامانه ثبت سفارش فروشگاه آنلاین

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** متوسط · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

فروشگاه آنلاین می‌خواهد سفارش ثبت کند، موجودی کالا را رزرو کند، پرداخت را از طریق درگاه بیرونی انجام دهد و سفارش پرداخت‌شده را برای ارسال به شرکت حمل‌ونقل ثبت کند. اپراتور انبار وضعیت آماده‌سازی سفارش را تغییر می‌دهد.

### نیازمندی‌های عملکردی

- سبد خرید و ثبت سفارش
- رزرو موجودی با کنترل هم‌زمانی
- تأیید پرداخت از طریق Callback معتبر
- ثبت فرایند ارسال پس از آماده‌سازی انبار
- مشاهده وضعیت سفارش

### نیازمندی‌های غیرعملکردی

- Idempotency پرداخت و ثبت سفارش
- عدم فروش بیش از موجودی و پردازش قابل تکرار رویدادها

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Order API` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Inventory Service را طراحی کنید.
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
| Customer | Person | خرید و پیگیری سفارش |
| Warehouse Operator | Person | آماده‌سازی سفارش |
| E-commerce Order System | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| Payment Gateway | External System | پردازش پرداخت |
| Shipping Provider | External System | ایجاد مرسوله |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Storefront & Portal | React SPA | رابط مشتری و انبار |
| Order API | Spring Boot | مدیریت سفارش و موجودی |
| Order Database | PostgreSQL | ذخیره سفارش، موجودی و Outbox |
| Fulfillment Worker | Java Worker | پردازش رویداد ارسال |

#### تصمیم طراحی

رزرو موجودی و ثبت سفارش در یک تراکنش انجام می‌شوند. نتیجه پرداخت فقط بعد از بررسی Callback درگاه ثبت می‌شود. رویداد آماده‌شدن سفارش همراه وضعیت در Outbox ذخیره شده تا Worker بتواند ارسال را با کلید یکتا انجام دهد.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Customer | Storefront & Portal | Uses / browser |
| 2 | Warehouse Operator | Storefront & Portal | Uses / browser |
| 3 | Storefront & Portal | Order API | Order operations / HTTPS |
| 4 | Order API | Order Database | Reserve stock / persist / SQL |
| 5 | Order API | Payment Gateway | Initiate / verify / HTTPS |
| 6 | Payment Gateway | Order API | Payment callback / HTTPS |
| 7 | Fulfillment Worker | Order Database | Read outbox / update / SQL |
| 8 | Fulfillment Worker | Shipping Provider | Create shipment / HTTPS |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Order API` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Order Controller | Spring MVC | دریافت درخواست |
| Order Service | Java | مدیریت سفارش |
| Inventory Service | Java | رزرو و آزادسازی موجودی |
| Order Repository | Java | ثبت سفارش و رویداد |
| Payment Adapter | Java HTTP Client | ارتباط با درگاه |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Storefront & Portal | Order Controller | HTTPS / JSON |
| 2 | Payment Gateway | Order Controller | Payment callback / HTTPS |
| 3 | Order Controller | Order Service | Checkout / process callback |
| 4 | Order Service | Inventory Service | Reserves / releases items |
| 5 | Inventory Service | Order Repository | Updates stock atomically |
| 6 | Order Service | Order Repository | Persists order and outbox |
| 7 | Order Service | Payment Adapter | Checks payment result |
| 8 | Order Repository | Order Database | SQL |
| 9 | Payment Adapter | Payment Gateway | Initiate / verify / HTTPS |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Inventory Service` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Inventory Service](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `InventoryService` | class | هماهنگی رزرو و آزادسازی |
| `InventoryStorePort` | interface | درگاه دسترسی به ثبت اتمیک موجودی، توسط Repository پیاده می‌شود |
| `ReservationRequest` | class | داده درخواست موجودی |
| `StockItem` | class | وضعیت و قواعد موجودی کالا |
| `StockReservation` | class | نتیجه رزرو و چرخه وضعیت |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Order Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `CUSTOMER` | مشتری فروشگاه |
| `ORDER` | سفارش و وضعیت |
| `PAYMENT` | تلاش‌های پرداخت |
| `PRODUCT_STOCK` | موجودی کالا |
| `ORDER_ITEM` | اقلام و وضعیت رزرو |
| `SHIPMENT` | مرسوله سفارش |
| `OUTBOX_EVENT` | رویداد پایدار سفارش |

#### قیدهای مهم دیتابیس

- موجودی آزاد و رزروشده نباید منفی شود. رزرو هر قلم با تغییر شرطی موجودی در تراکنش سفارش انجام می‌شود.
- شناسه `StockReservation` در طراحی کد، شناسه `ORDER_ITEM` در مدل داده است و وضعیت رزرو همان قلم سفارش را نشان می‌دهد.
- gateway_ref برای پرداخت ثبت‌شده یکتا است و Callback معتبر تکراری حالت سفارش را دوباره تغییر نمی‌دهد.
- در این مثال برای هر سفارش یک مرسوله در نظر گرفته‌ایم. رویداد آماده‌شدن سفارش همراه وضعیت ثبت می‌شود.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | رزرو موجودی و ایجاد سفارش با تراکنش پایگاه داده |
| Idempotency | کلید یکتای سفارش، مرجع درگاه و شناسه ارسال |
| Reliability | ثبت رویداد Outbox همراه تغییر وضعیت و بازیابی Worker |
| Scalability | افزایش نمونه‌های API و Fulfillment Worker به‌صورت مستقل |
| Security | اعتبارسنجی Callback درگاه، TLS و کنترل دسترسی انبار |

## نکته امتحانی

پرداخت بیرون مرز فروشگاه است. Fulfillment Worker در C2 مستقل اجرا می‌شود، اما Inventory Service در این فرض داخل Order API یک Component است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
