<div dir="rtl">

# 13 — Payment Orchestration Platform

**سامانه هماهنگ‌سازی پرداخت چنددرگاهی** — طراحی تراکنش بین سیستم‌ها

## صورت مسئله

یک کسب‌وکار تراکنش‌های پرداخت را از طریق چند PSP اجرا می‌کند. سامانه باید با توجه به سلامت، هزینه و سیاست پذیرش درگاه مناسب را انتخاب کند. تایم‌اوت درگاه ممکن است نتیجه پرداخت را نامشخص کند و نباید باعث برداشت دوباره شود.

### نیازمندی‌های عملکردی

- ایجاد Payment Intent با کلید یکتا
- انتخاب PSP و شروع پرداخت
- اعتبارسنجی callback و استعلام نتیجه نامشخص
- مدیریت Refund و ثبت تاریخچه اقدام‌ها

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۸٬۰۰۰ درخواست پرداخت در ثانیه با p95 پردازش داخلی کمتر از ۱۰۰ میلی‌ثانیه
- در وضعیت UNKNOWN تا تعیین نتیجه، تغییر درگاه یا آغاز پرداخت تازه بدون بررسی مجاز نیست

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Payment API`، Class Diagram برای `Payment State Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Payment Orchestration Platform](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Merchant System | External System | ثبت پرداخت |
| Payment Operator | Person | بررسی وضعیت |
| Payment Orchestration Platform | Software System | سامانه هماهنگ‌سازی پرداخت چنددرگاهی |
| PSP A | External System | درگاه اول |
| PSP B | External System | درگاه دوم |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Merchant System | Payment Orchestration Platform | Creates and queries payments |
| 2 | Payment Operator | Payment Orchestration Platform | Reviews and resolves payments |
| 3 | Payment Orchestration Platform | PSP A | Initiates verifies refunds |
| 4 | Payment Orchestration Platform | PSP B | Initiates verifies refunds |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Payment Orchestration Platform](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Payment Console | React SPA | رابط اپراتور |
| Payment API | Spring Boot | مدیریت پرداخت |
| Payment Database | Distributed SQL | مخزن پرداخت |
| Recovery Worker | Java Worker | بازیابی پرداخت نامشخص |
| Provider Health Cache | Redis | وضعیت سلامت درگاه |

**دلیل انتخاب معماری:** Payment API چرخه وضعیت Intent را ثبت می‌کند و Routing Policy مقصد را انتخاب می‌کند. Payment Adapter درخواست را با شناسه پایدار می‌فرستد. در timeout، Intent وارد UNKNOWN شده و Reconciliation Worker از PSP نتیجه استعلام می‌کند. Refund شناسه یکتای مستقل دارد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Merchant System | Payment API | Create / query / HTTPS |
| 2 | Payment Operator | Payment Console | Browser |
| 3 | Payment Console | Payment API | Monitor / HTTPS |
| 4 | Payment API | Payment Database | State transitions / SQL |
| 5 | Payment API | Provider Health Cache | Reads health and records outcomes / RESP |
| 6 | Payment API | PSP A | Payment operations / HTTPS |
| 7 | Payment API | PSP B | Payment operations / HTTPS |
| 8 | PSP A | Payment API | Verified callback |
| 9 | PSP B | Payment API | Verified callback |
| 10 | Recovery Worker | Payment Database | Claims unknown attempts / SQL |
| 11 | Recovery Worker | PSP A | Queries result |
| 12 | Recovery Worker | PSP B | Queries result |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Payment API`.

</div>

![C3 — Payment Orchestration Platform](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Payment Controller | Spring MVC | دریافت درخواست |
| Payment Service | Java | هماهنگی وضعیت |
| Provider Routing Policy | Java | انتخاب درگاه |
| Payment State Policy | Java | کنترل چرخه وضعیت |
| Payment Repository | Java | ثبت پرداخت |
| PSP Adapters | HTTP Client | ارتباط درگاه |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Merchant System | Payment Controller | HTTPS |
| 2 | PSP A | Payment Controller | Callback |
| 3 | PSP B | Payment Controller | Callback |
| 4 | Payment Controller | Payment Service | Payment operation |
| 5 | Payment Service | Provider Routing Policy | Selects provider / records outcome |
| 6 | Provider Routing Policy | Provider Health Cache | Reads and updates health |
| 7 | Payment Service | Payment State Policy | Checks transition |
| 8 | Payment Service | Payment Repository | Commits intent/attempt |
| 9 | Payment Service | PSP Adapters | Executes operation |
| 10 | Payment Repository | Payment Database | SQL |
| 11 | PSP Adapters | PSP A | HTTPS |
| 12 | PSP Adapters | PSP B | HTTPS |

### جریان اصلی پردازش

1. Payment API Intent و کلید idempotency پذیرنده را ثبت می‌کند و Routing Policy یک PSP سالم برای پرداخت جدید انتخاب می‌کند.
2. Payment Adapter با operation_id پایدار و وضعیت ثبت‌شده درخواست را به PSP می‌فرستد.
3. Callback معتبر یا پاسخ قطعی با گذار شرطی وضعیت اعمال می‌شود؛ timeout به UNKNOWN می‌انجامد.
4. Reconciliation Worker نتیجه UNKNOWN را از همان PSP استعلام می‌کند. Refund شناسه عملیات جدا و کنترل مبلغ دارد.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Payment State Policy`.

</div>

![C4 — Payment Orchestration Platform](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PaymentStatePolicy` | class | کنترل گذارهای پرداخت |
| `PaymentState` | enum | وضعیت‌های مجاز |
| `PaymentEvent` | class | رخداد پرداخت |
| `TransitionDecision` | class | نتیجه گذار |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Payment Orchestration Platform](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `PAYMENT_INTENT` | پرداخت منطقی |
| `PAYMENT_ATTEMPT` | تلاش پرداخت |
| `PAYMENT_CALLBACK` | رویداد دریافتی |
| `REFUND` | درخواست بازپرداخت |

**قیدهای مهم داده:** جفت merchant_id و idempotency_key یکتا است. operation_id و شناسه معتبر callback یکتا هستند. مجموع Refundهای موفق از مبلغ پرداخت بیش‌تر نمی‌شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Idempotency | کلید منطقی Intent و operation_id پایدار برای PSP |
| Consistency | گذارهای شرطی وضعیت و عدم retry مبهم روی PSP دیگر |
| Reliability | ثبت تلاش، استعلام UNKNOWN و retry قابل کنترل |
| Security | اعتبارسنجی امضای callback، TLS و عدم ذخیره PAN |
| Availability | انتخاب درگاه سالم برای Intentهای جدید و circuit breaker |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** درگاه پس از برداشت وجه، پاسخ timeout داده است.
- **تصمیم معماری و trade-off:** Intent در UNKNOWN قرار می‌گیرد و به درگاه دیگر فرستاده نمی‌شود؛ استعلام و callback نتیجه را مشخص می‌کنند.
- **اعتبارسنجی پیش از بهره‌برداری:** تست callback تکراری، timeout پس از برداشت و refund هم‌زمان.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Idempotent Payment State and Unknown Reconciliation](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
