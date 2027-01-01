<div dir="rtl">

# 11 — Smart Meter Telemetry and Billing

**سامانه اندازه‌گیری هوشمند مصرف و صورتحساب** — IoT و پردازش داده حجیم

## صورت مسئله

یک شرکت خدمات انرژی میلیون‌ها کنتور هوشمند دارد که مقادیر تجمعی مصرف را ارسال می‌کنند. سیستم باید مصرف بازه‌ای را محاسبه کند، داده دیررس را اصلاح کند، قرائت غیرعادی را علامت‌گذاری کند و بر اساس تعرفه نسخه‌دار صورتحساب تولید کند.

### نیازمندی‌های عملکردی

- دریافت قرائت با شناسه دستگاه و sequence
- محاسبه مصرف از اختلاف قرائت‌های معتبر
- مدیریت داده دیررس، تکراری و reset کنتور
- تولید صورتحساب و نگهداری شواهد محاسبه

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۵ میلیون کنتور با ارسال هر ۱۵ دقیقه و پردازش موج ورودی دوره‌ای
- صورتحساب قابل بازتولید با نسخه تعرفه و مجموعه قرائت‌های معتبر باشد

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Reading Processor`، Class Diagram برای `Interval Calculator`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Smart Meter Telemetry and Billing](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Smart Meters | External System | ارسال قرائت |
| Energy Subscriber | Person | بررسی مصرف و قبض |
| Billing Operator | Person | مدیریت تعرفه |
| Smart Meter Telemetry and Billing | Software System | سامانه اندازه‌گیری هوشمند مصرف و صورتحساب |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Smart Meters | Smart Meter Telemetry and Billing | Sends readings |
| 2 | Energy Subscriber | Smart Meter Telemetry and Billing | Views bills |
| 3 | Billing Operator | Smart Meter Telemetry and Billing | Manages tariffs |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Smart Meter Telemetry and Billing](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Meter Ingestion API | Spring Boot | دریافت قرائت |
| Reading Topics | Kafka | جریان قرائت |
| Reading Processor | Stream Worker | محاسبه مصرف بازه‌ای |
| Meter Data Store | Distributed SQL | مخزن مصرف و تعرفه |
| Billing Portal | React SPA | رابط قبض و تعرفه |
| Billing API | Spring Boot | مدیریت قبض |
| Billing Worker | Java Batch | تولید صورتحساب |

**دلیل انتخاب معماری:** Telemetry API قرائت‌ها را به جریان پایدار منتشر می‌کند. Reading Processor بر اساس device_id و زمان رویداد داده را نرمال می‌کند و بازه‌های اصلاحی می‌سازد. Billing Worker دوره صورتحساب را با snapshot مصرف و نسخه تعرفه پردازش می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Smart Meters | Meter Ingestion API | Telemetry / HTTPS |
| 2 | Meter Ingestion API | Reading Topics | Publishes / Kafka |
| 3 | Reading Processor | Reading Topics | Consumes |
| 4 | Reading Processor | Meter Data Store | Writes readings and intervals / SQL |
| 5 | Energy Subscriber | Billing Portal | Browser |
| 6 | Billing Operator | Billing Portal | Browser |
| 7 | Billing Portal | Billing API | Bills and tariffs / HTTPS |
| 8 | Billing API | Meter Data Store | SQL |
| 9 | Billing Worker | Meter Data Store | Claims periods and produces invoices / SQL |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Reading Processor`.

</div>

![C3 — Smart Meter Telemetry and Billing](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Reading Consumer | Kafka Client | مصرف قرائت |
| Reading Coordinator | Java | هماهنگی محاسبه |
| Reading Validator | Java | کنترل ترتیب و reset |
| Interval Calculator | Java | محاسبه مصرف |
| Reading Repository | Java | ثبت قرائت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Reading Consumer | Reading Topics | Consumes |
| 2 | Reading Consumer | Reading Coordinator | Processes reading |
| 3 | Reading Coordinator | Reading Validator | Checks validity |
| 4 | Reading Coordinator | Reading Repository | Loads previous readings |
| 5 | Reading Coordinator | Interval Calculator | Calculates delta |
| 6 | Reading Coordinator | Reading Repository | Persists versioned result |
| 7 | Reading Repository | Meter Data Store | SQL |

### جریان اصلی پردازش

1. Telemetry API قرائت تجمعی کنتور را با device/sequence معتبر دریافت و در جریان پایدار منتشر می‌کند.
2. Reading Processor داده را به تفکیک دستگاه مرتب و deduplicate می‌کند، و Interval Calculator اختلاف قرائت‌های معتبر را محاسبه می‌کند.
3. قرائت دیررس یا reset دستگاه طبق سیاست اعتبارسنجی و اصلاح بازه بررسی می‌شود؛ نسخه محاسبه پیشین حفظ می‌شود.
4. Billing Worker با Snapshot مصرف و تعرفه نسخه‌دار صورتحساب را می‌سازد؛ تغییر پس از صدور با revision جدید ثبت می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Interval Calculator`.

</div>

![C4 — Smart Meter Telemetry and Billing](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IntervalCalculator` | class | محاسبه اختلاف قرائت |
| `Reading` | class | قرائت معتبر |
| `ResetPolicy` | interface | سیاست اصلاح reset |
| `Consumption` | class | مصرف بازه |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Smart Meter Telemetry and Billing](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `METER` | کنتور |
| `METER_READING` | قرائت |
| `CONSUMPTION_INTERVAL` | مصرف بازه نسخه‌دار |
| `TARIFF_VERSION` | نسخه تعرفه |
| `BILLING_INVOICE` | صورتحساب |

**قیدهای مهم داده:** جفت meter_id و sequence یکتا است. مصرف دیررس با revision جدید اصلاح می‌شود و قبض با شناسه منطقی meter/period/revision یکتا است.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | پارتیشن device_id و افزایش Processor مستقل |
| Consistency | کنترل sequence و اصلاح بازه دیررس با نسخه محاسبه |
| Auditability | ثبت ورودی، نسخه تعرفه و خطوط محاسبه |
| Reliability | صف پایدار، replay و صورتحساب idempotent |
| Security | احراز هویت دستگاه و کنترل دسترسی مشترک |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** قرائت دیررس بعد از صدور قبض می‌رسد.
- **تصمیم معماری و trade-off:** مصرف و قبض با revision جدید اصلاح می‌شوند؛ قبض قبلی و نسخه تعرفه برای حسابرسی حفظ می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** رویدادهای تکراری و دیررس، reset کنتور و کنترل بازتولید قبض.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Revisioned Event-time Meter Billing](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
