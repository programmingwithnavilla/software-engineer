<div dir="rtl">

# 01 — API Gateway and Rate Limiting

**درگاه متمرکز API و محدودسازی نرخ** | سطح: Technical Team Lead

## صورت مسئله

چند محصول سازمانی از طریق یک درگاه مشترک به سرویس‌های داخلی دسترسی دارند. هدف این است که احراز هویت، کنترل سهمیه و مسیریابی به‌صورت متمرکز انجام شود تا درخواست‌های غیرمجاز یا بیش از سهمیه، قبل از رسیدن به سرویس مقصد رد شوند.

### نیازمندی‌های عملکردی

- اعتبارسنجی توکن و شناسایی مشتری و API مقصد.
- کنترل تعداد درخواست‌ها به تفکیک مشتری و مسیر.
- ارسال درخواست مجاز به سرویس مقصد و بازگرداندن پاسخ آن.
- مدیریت مسیرها و نسخه‌های سیاست سهمیه توسط مدیر پلتفرم.
- ثبت رخدادها و مشاهده آمار درخواست‌ها.

### نیازمندی‌های غیرعملکردی (NFR)

- توان پردازش هدف: ۳۰٬۰۰۰ درخواست در ثانیه (RPS).
- سربار هدف Gateway در حالت سالم: کمتر از ۲۰ میلی‌ثانیه در صدک ۹۵ (p95)، بدون احتساب زمان پاسخ سرویس مقصد.
- امکان افزایش تعداد نمونه‌های Gateway بدون از دست دادن کنترل مشترک سهمیه.
- تعیین رفتار هر مسیر هنگام خرابی مخزن سهمیه (Fail-open یا Fail-closed).

این اعداد فرض‌های آزمون هستند، نه نتایج اندازه‌گیری‌شده.

**مورد خواسته‌شده:** C1، C2، C3 برای `API Gateway`، Class Diagram برای `Rate Limiter`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** تعیین مرز سیستم و شناسایی کاربران و سیستم‌های بیرونی.

</div>

![C1 — System Context Diagram](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| API Consumers | External System | ارسال درخواست به APIهای محصول |
| Platform Admin | Person | تعریف مسیرها و سیاست سهمیه |
| API Gateway and Rate Limiting | Software System | احراز هویت، کنترل سهمیه و مسیریابی |
| Product APIs | External System | اجرای منطق کسب‌وکار و پاسخ به درخواست‌های مجاز |

منطق کسب‌وکار در Product APIs باقی می‌ماند و Gateway فقط وظایف مشترک دسترسی به API را بر عهده دارد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | API Consumers | API Gateway and Rate Limiting | Calls APIs |
| 2 | Platform Admin | API Gateway and Rate Limiting | Manages policies |
| 3 | API Gateway and Rate Limiting | Product APIs | Routes accepted requests |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده و ارتباط میان آن‌ها.

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| API Gateway | Java / Spring | دریافت، اعتبارسنجی، محدودسازی و ارسال درخواست |
| Admin Console | React SPA | رابط مدیریت مسیر و سهمیه |
| Control Plane API | Spring Boot | ثبت و فعال‌سازی نسخه سیاست‌ها |
| Quota Store | Redis | نگهداری شمارنده‌ها یا Token Bucket و مصرف اتمیک سهمیه |
| Policy Database | PostgreSQL | نگهداری پایدار مسیرها و نسخه‌های سیاست |

معماری به دو بخش منطقی تقسیم می‌شود:

- **Data Plane:** مسیر پرترافیک درخواست‌ها؛ Gateway از سیاست کش‌شده و وضعیت زنده سهمیه در Redis استفاده می‌کند و درخواست پذیرفته‌شده را با HTTPS به مقصد می‌فرستد.
- **Control Plane:** مدیر از طریق Admin Console و Control Plane API سیاست نسخه‌دار را در PostgreSQL ثبت و فعال می‌کند. Gateway نسخه فعال را از دیتابیس می‌خواند و در حافظه کش می‌کند.

جداسازی این دو بخش باعث می‌شود عملیات مدیریتی مستقیماً در مسیر هر درخواست کاربران قرار نگیرد. ارتباط با Redis از طریق RESP و با PostgreSQL از طریق SQL است.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | API Consumers | API Gateway | Calls / HTTPS |
| 2 | Platform Admin | Admin Console | Browser |
| 3 | Admin Console | Control Plane API | Configures / HTTPS |
| 4 | Control Plane API | Policy Database | Writes versions / SQL |
| 5 | API Gateway | Policy Database | Reads active versions / SQL |
| 6 | API Gateway | Quota Store | Checks quota / RESP |
| 7 | API Gateway | Product APIs | Proxies / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش اجزای داخلی Container انتخاب‌شده، یعنی `API Gateway`.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| Component | مسئولیت |
| --- | --- |
| Request Handler | دریافت درخواست و مدیریت پاسخ |
| Token Validator | اعتبارسنجی توکن و استخراج شناسه معتبر مشتری |
| Gateway Orchestrator | هماهنگی انتخاب سیاست، کنترل سهمیه و مسیریابی |
| Policy Loader | بارگذاری و کش نسخه فعال سیاست |
| Rate Limiter | بررسی و مصرف اتمیک سهمیه در Quota Store |
| Upstream Proxy | ارسال درخواست پذیرفته‌شده به API مقصد |

### جریان پردازش یک درخواست

1. Request Handler درخواست HTTPS را دریافت می‌کند.
2. Token Validator هویت مشتری را بررسی می‌کند؛ توکن نامعتبر با HTTP 401 رد می‌شود.
3. Gateway Orchestrator با کمک Policy Loader مسیر و سیاست مربوط به مشتری را تعیین می‌کند.
4. Rate Limiter سهمیه همان مشتری و مسیر را در Redis بررسی و در صورت مجاز بودن مصرف می‌کند.
5. اگر سهمیه تمام شده باشد، پاسخ HTTP 429 (Too Many Requests) بازمی‌گردد و مقصد فراخوانی نمی‌شود.
6. در صورت پذیرش، Upstream Proxy درخواست را به Product API ارسال می‌کند و پاسخ به مصرف‌کننده بازمی‌گردد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | API Consumers | Request Handler | HTTPS |
| 2 | Request Handler | Token Validator | Validates token |
| 3 | Request Handler | Gateway Orchestrator | Handles authorized call |
| 4 | Gateway Orchestrator | Policy Loader | Loads route policy |
| 5 | Gateway Orchestrator | Rate Limiter | Checks quota |
| 6 | Gateway Orchestrator | Upstream Proxy | Proxies if allowed |
| 7 | Policy Loader | Policy Database | SQL |
| 8 | Rate Limiter | Quota Store | Atomic counter / RESP |
| 9 | Upstream Proxy | Product APIs | HTTPS |

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش طراحی داخلی Component انتخاب‌شده، یعنی `Rate Limiter`.

</div>

![C4 — Code Diagram](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | مسئولیت |
| --- | --- |
| `RateLimiter` | اجرای متد `check(key, policy)` و اعمال سیاست خرابی |
| `BucketStore` | رابط `consumeAtomically(key, policy)` برای بررسی و مصرف اتمیک سهمیه |
| `RatePolicy` | نگهداری `limit`، `windowMs` و `failureMode` |
| `RateDecision` | نتیجه تصمیم شامل `allowed`، `remaining` و `retryAfter` |

وابستگی RateLimiter به رابط BucketStore به‌جای پیاده‌سازی مستقیم Redis امکان تست واحد با Mock و تغییر مخزن سهمیه را فراهم می‌کند (Dependency Inversion). اتمیک بودن بررسی و مصرف سهمیه در مخزن، از پذیرش هم‌زمان بیش از ظرفیت مشترک در حالت عادی جلوگیری می‌کند.

## ERD — Entity Relationship Diagram

**هدف:** نمایش مدل داده پایدار سیاست‌ها؛ ERD مکمل مدل C4 است، نه یکی از چهار سطح آن.

</div>

![Database ERD](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `API_CLIENT` | شناسه، نام و وضعیت مشتری |
| `API_ROUTE` | مسیر API و مقصد (Upstream) |
| `POLICY_VERSION` | شماره نسخه و زمان فعال‌سازی سیاست |
| `QUOTA_RULE` | حد سهمیه، بازه زمانی و رفتار خرابی برای یک مشتری، مسیر و نسخه |

- هر مشتری، مسیر و نسخه سیاست می‌تواند صفر تا چند قانون سهمیه داشته باشد (رابطه یک‌به‌چند با `QUOTA_RULE`).
- ترکیب `(client_id, route_id, version_id)` باید یکتا باشد تا دو قانون متعارض در یک نسخه ثبت نشود.
- مقادیر `limit` و `window_ms` برای قانون فعال باید مثبت و `failure_mode` معتبر باشد.
- وضعیت لحظه‌ای مصرف سهمیه در Redis است، نه PostgreSQL. ERD فقط داده‌های پایدار را نمایش می‌دهد.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Performance | کش سیاست فعال و یک عملیات اتمیک Redis در مسیر معمول درخواست |
| Scalability | چند نمونه Gateway پشت Load Balancer و توزیع کلیدهای Redis بین Shardها |
| Consistency | بررسی و مصرف اتمیک سهمیه مشترک برای هر مشتری و مسیر |
| Availability | Timeout کوتاه، سیاست خرابی هر مسیر و Circuit Breaker برای مقصد |
| Security | TLS، اعتبارسنجی توکن و اعتماد نکردن به شناسه مشتری ارسالی در Header |
| Observability | اندازه‌گیری RPS، سربار p95، نرخ پاسخ 429، خطاهای Redis و نسخه سیاست فعال |

### سناریوی خرابی مورد انتظار در آزمون

اگر Redis در مسیر پرداخت پاسخ ندهد، رفتار Fail-closed انتخاب می‌شود: درخواست به سرویس پرداخت ارسال نمی‌شود و Gateway خطای موقت مانند HTTP 503 بازمی‌گرداند. برای مسیرهای کم‌خطر، در صورت مجاز بودن سیاست، سهمیه محلی با سقف و مدت محدود به حفظ دسترس‌پذیری کمک می‌کند؛ این حالت تضمین سهمیه سراسری را تضعیف می‌کند.

### اعتبارسنجی طرح

- Load Test با بار هدف ۳۰٬۰۰۰ RPS و اندازه‌گیری سربار p95 خود Gateway.
- تست درخواست هم‌زمان از چند نمونه Gateway برای یک مشتری و مسیر.
- قطع Redis و بررسی رفتار متفاوت مسیرهای حساس و کم‌خطر.
- فعال‌سازی نسخه جدید سیاست و بررسی انتشار و بازگشت به نسخه پیشین.

## تصمیم معماری (ADR)

جزئیات انتخاب Redis، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Distributed Rate Limiting](ADR.md) مستند شده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
