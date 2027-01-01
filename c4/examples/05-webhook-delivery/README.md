<div dir="rtl">

# 05 — Reliable Webhook Delivery

**پلتفرم انتشار Webhook قابل اعتماد** — یکپارچه‌سازی غیرهم‌زمان

## صورت مسئله

چند سامانه سازمانی رویدادهای کسب‌وکار را برای ارسال به شرکای بیرونی ثبت می‌کنند. هر شریک endpoint و انواع رویداد موردنیاز را تنظیم می‌کند. ارسال باید امضاشده، قابل تلاش مجدد و قابل ردیابی باشد و خرابی یک شریک روی سایر شرکا اثر نگذارد.

### نیازمندی‌های عملکردی

- ثبت endpoint، اشتراک و secret reference
- پذیرش رویداد و تعیین مقصدهای مشترک
- ارسال HTTP با امضا و شناسه تحویل
- Retry و dead-letter و نمایش وضعیت تحویل

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۵٬۰۰۰ رویداد ورودی در ثانیه با چند مقصد برای هر رویداد
- خرابی مقصد طی ۲۴ ساعت نباید پذیرش سایر رویدادها را متوقف کند

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Webhook Worker`، Class Diagram برای `Signature Service`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Reliable Webhook Delivery](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Event Producers | External System | ارسال رویداد |
| Partner Admin | Person | تنظیم مقصدها |
| Reliable Webhook Delivery | Software System | پلتفرم انتشار Webhook قابل اعتماد |
| Partner Endpoints | External System | دریافت Webhook |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Event Producers | Reliable Webhook Delivery | Publishes events |
| 2 | Partner Admin | Reliable Webhook Delivery | Manages subscriptions |
| 3 | Reliable Webhook Delivery | Partner Endpoints | Delivers signed webhook |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Reliable Webhook Delivery](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Integration Portal | React SPA | رابط یکپارچه‌سازی |
| Webhook API | Spring Boot | دریافت رویداد |
| Webhook Database | PostgreSQL | ذخیره وضعیت |
| Outbox Relay | Java Worker | انتشار تحویل |
| Delivery Queue | Kafka Topics | صف ارسال |
| Webhook Worker | Java Worker | امضا و ارسال |

**دلیل انتخاب معماری:** مسیریابی اشتراک‌ها رویداد را به Deliveryهای مستقل تبدیل می‌کند. ثبت Delivery و Outbox به‌صورت اتمیک است. Workerها سهمیه مستقل هر مقصد دارند؛ از امضای HMAC روی بدنه و زمان ارسال استفاده می‌شود و کلید پایدار delivery_id به مقصد امکان حذف تکراری می‌دهد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Event Producers | Webhook API | Submit / HTTPS |
| 2 | Partner Admin | Integration Portal | Browser |
| 3 | Integration Portal | Webhook API | Manages / HTTPS |
| 4 | Webhook API | Webhook Database | Atomic delivery / SQL |
| 5 | Outbox Relay | Webhook Database | Reads outbox / SQL |
| 6 | Outbox Relay | Delivery Queue | Publishes / Kafka |
| 7 | Webhook Worker | Delivery Queue | Consumes / Kafka |
| 8 | Webhook Worker | Webhook Database | Tracks attempts / SQL |
| 9 | Webhook Worker | Partner Endpoints | Signed HTTP |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Webhook Worker`.

</div>

![C3 — Reliable Webhook Delivery](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Delivery Consumer | Kafka Client | مصرف پیام |
| Webhook Coordinator | Java | هماهنگی ارسال |
| Signature Service | Java | امضای پیام |
| Delivery Repository | Java | ثبت تلاش |
| Webhook Client | HTTP Client | ارسال و بررسی پاسخ |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Delivery Consumer | Delivery Queue | Consumes / Kafka |
| 2 | Delivery Consumer | Webhook Coordinator | Handles delivery |
| 3 | Webhook Coordinator | Signature Service | Signs request |
| 4 | Webhook Coordinator | Delivery Repository | Checks and records attempt |
| 5 | Webhook Coordinator | Webhook Client | Sends webhook |
| 6 | Delivery Repository | Webhook Database | SQL |
| 7 | Webhook Client | Partner Endpoints | HTTPS |

### جریان اصلی پردازش

1. سرویس منبع رخداد را ثبت می‌کند و سیستم بر اساس اشتراک‌ها برای هر endpoint یک Delivery مستقل می‌سازد.
2. Delivery و Outbox اتمیک ثبت شده و Worker وظیفه ارسال را دریافت می‌کند.
3. Signature Service با secret reference معتبر امضا را تولید می‌کند و Worker درخواست HTTPS با delivery_id ثابت می‌فرستد.
4. نتیجه هر تلاش ثبت می‌شود؛ timeout یا خطای قابل Retry به backoff محدود و پس از سقف تلاش به dead-letter می‌انجامد.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Signature Service`.

</div>

![C4 — Reliable Webhook Delivery](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SignatureService` | class | امضای بدنه و زمان |
| `SecretReader` | interface | دریافت کلید از مرجع امن |
| `HmacSigner` | class | محاسبه HMAC |
| `Signature` | class | هدر امضا |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Reliable Webhook Delivery](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `ENDPOINT` | مقصد شریک |
| `SUBSCRIPTION` | اشتراک رویداد |
| `BUSINESS_EVENT` | رویداد ورودی |
| `DELIVERY` | تحویل منطقی به مقصد |
| `DELIVERY_ATTEMPT` | تلاش‌های ارسال |

**قیدهای مهم داده:** جفت event_id و endpoint_id یکتا است. secret_ref به مخزن راز سازمانی اشاره دارد. Outbox عملیاتی با delivery_id در همان تراکنش ثبت می‌شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | Outbox، تحویل حداقل یک‌بار و ثبت attempts |
| Isolation | صف یا ظرفیت مستقل بر اساس endpoint و circuit breaker |
| Security | HMAC، HTTPS، اعتبارسنجی URL و جلوگیری از SSRF |
| Idempotency | شناسه Delivery ثابت در تمام تلاش‌ها |
| Observability | نرخ شکست، تأخیر تحویل و وضعیت dead-letter |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** شریک ۲۴ ساعت خطای 5xx می‌دهد و مقصد دیگر سالم است.
- **تصمیم معماری و trade-off:** ظرفیت و retry هر endpoint جداست؛ پیام‌های ناموفق با backoff محدود و وضعیت dead-letter نگه داشته می‌شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** تزریق timeout و 5xx برای یک شریک، بررسی امضا و جلوگیری از SSRF.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Durable Webhook Delivery and Endpoint Isolation](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
