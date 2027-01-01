<div dir="rtl">

# 03 — Feature Flag Control Plane

**سامانه Feature Flag و انتشار تدریجی قابلیت** — معماری قابلیت و انتشار

## صورت مسئله

یک سازمان ده‌ها سرویس دارد و می‌خواهد بدون استقرار مجدد، قابلیت‌ها را بر اساس محیط، مشتری، درصد کاربران و گروه آزمایشی فعال کند. تیم‌ها باید بتوانند انتشار را متوقف و نسخه سیاست را بازگردانند. SDK سرویس‌ها باید در خرابی شبکه همچنان تصمیم معتبر اخیر را استفاده کند.

### نیازمندی‌های عملکردی

- تعریف Flag و قوانین هدف‌گیری نسخه‌دار
- انتشار درصدی پایدار بر اساس شناسه کاربر
- فعال‌سازی، rollback و مشاهده آمار
- توزیع snapshot به SDK و ثبت تغییرات

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۵۰٬۰۰۰ ارزیابی محلی در ثانیه در محصولات و انتشار تغییر به p95 زیر ۳ ثانیه
- در قطعی Control Plane، SDK از snapshot معتبر اخیر یا مقدار پیش‌فرض استفاده کند

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Flag Control API`، Class Diagram برای `Version Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Feature Flag Control Plane](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Product Engineer | Person | مدیریت Flag |
| Product Applications | External System | ارزیابی قابلیت |
| Feature Flag Control Plane | Software System | سامانه Feature Flag و انتشار تدریجی قابلیت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Product Engineer | Feature Flag Control Plane | Publishes and rolls back policy |
| 2 | Product Applications | Feature Flag Control Plane | Fetches flag snapshots |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Feature Flag Control Plane](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Flag Console | React SPA | رابط مدیریت |
| Flag Control API | Spring Boot | مدیریت نسخه‌ها |
| Flag Database | PostgreSQL | ذخیره قواعد |
| Distribution API | Spring Boot | توزیع snapshot |
| Snapshot Cache | Redis | کش نسخه فعال |

**دلیل انتخاب معماری:** مسیر تصمیم Flag در SDK برنامه مصرف‌کننده اجرا می‌شود. سامانه مرکزی Control Plane نسخه‌های سیاست را مدیریت می‌کند و Distribution API نسخه فعال را به SDK تحویل می‌دهد. برای rollout درصدی، هش پایدار flag key و subject ID استفاده می‌شود تا تصمیم کاربر در یک نسخه ثابت بماند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Product Engineer | Flag Console | Browser |
| 2 | Flag Console | Flag Control API | Publishes / HTTPS |
| 3 | Flag Control API | Flag Database | Writes policy version / SQL |
| 4 | Distribution API | Flag Database | Reads active version / SQL |
| 5 | Distribution API | Snapshot Cache | Caches snapshot / RESP |
| 6 | Product Applications | Distribution API | Fetch / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Flag Control API`.

</div>

![C3 — Feature Flag Control Plane](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Flag Controller | Spring MVC | دریافت تغییر |
| Flag Publishing Service | Java | هماهنگی انتشار |
| Targeting Validator | Java | اعتبارسنجی قوانین |
| Version Policy | Java | قواعد نسخه |
| Flag Repository | Java | ثبت تغییرات |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Flag Console | Flag Controller | HTTPS |
| 2 | Flag Controller | Flag Publishing Service | Publishes changes |
| 3 | Flag Publishing Service | Targeting Validator | Validates rules |
| 4 | Flag Publishing Service | Version Policy | Determines next version |
| 5 | Flag Publishing Service | Flag Repository | Commits snapshot and audit |
| 6 | Flag Repository | Flag Database | SQL |

### جریان اصلی پردازش

1. تیم محصول Flag و قواعد هدف‌گیری را در Control Plane تعریف می‌کند.
2. Flag Control API نسخه را اعتبارسنجی و فعال می‌کند و Distribution API Snapshot را به SDK تحویل می‌دهد.
3. SDK با Snapshot معتبر، محیط و subject ID تصمیم Flag را محلی محاسبه می‌کند؛ برای انتشار درصدی از هش پایدار استفاده می‌شود.
4. در زمان قطع ارتباط، SDK بر اساس عمر Snapshot و default تعریف‌شده تصمیم می‌گیرد و پس از اتصال مجدد نسخه کامل را دریافت می‌کند.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Version Policy`.

</div>

![C4 — Feature Flag Control Plane](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `VersionPolicy` | class | ایجاد نسخه انتشار یا بازگشت |
| `FlagVersion` | class | نسخه ثابت سیاست |
| `PublishCommand` | class | اطلاعات و نسخه مورد انتظار |
| `VersionDecision` | class | نتیجه بررسی نسخه |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Feature Flag Control Plane](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `ENVIRONMENT` | محیط محصول |
| `FEATURE_FLAG` | قابلیت |
| `FLAG_VERSION` | نسخه immutable |
| `TARGETING_RULE` | قانون هدف‌گیری |

**قیدهای مهم داده:** کلید Flag در هر محیط یکتا است. نسخه فعال با compare-and-set تغییر می‌کند و rollback نسخه قبلی را به‌عنوان نسخه انتشار جدید فعال می‌کند.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Latency | ارزیابی محلی بدون RPC در مسیر کسب‌وکار |
| Availability | snapshot معتبر اخیر و default تعریف‌شده برای Flag |
| Consistency | نسخه ترتیبی، دریافت کامل در شکاف نسخه و rollback به نسخه جدید |
| Security | کلید SDK محدود به محیط و عدم افشای قواعد حساس |
| Auditability | ثبت نسخه، تغییر‌دهنده و زمان فعال‌سازی |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** SDK چند دقیقه به Control Plane دسترسی ندارد.
- **تصمیم معماری و trade-off:** ارزیابی SDK از snapshot معتبر اخیر یا default استفاده می‌کند. کنترل سریع قابلیت حساس به سیاست انقضای snapshot وابسته است.
- **اعتبارسنجی پیش از بهره‌برداری:** تست rollout پایدار یک کاربر، rollback، قطع شبکه و دریافت کامل پس از شکاف نسخه.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Local Flag Evaluation with Versioned Snapshots](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
