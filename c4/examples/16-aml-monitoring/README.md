<div dir="rtl">

# 16 — Anti Money Laundering Monitoring

**سامانه پایش تراکنش و کشف الگوهای پول‌شویی** — پردازش جریان و بررسی پرونده

## صورت مسئله

بانک می‌خواهد الگوهای مشکوک را در مجموعه تراکنش‌های مشتری در بازه‌های زمانی طولانی تشخیص دهد. برخلاف بررسی لحظه‌ای یک تراکنش، این سامانه الگوهایی مانند خردکردن مبالغ، شبکه حساب‌ها و گردش غیرمعمول را پس از پردازش داده ارزیابی می‌کند و پرونده قابل بررسی تولید می‌کند.

### نیازمندی‌های عملکردی

- دریافت تاریخچه و تغییرات تراکنش از بانک
- محاسبه ویژگی پنجره زمانی و اجرای سناریوهای نسخه‌دار
- تجمیع هشدارهای مرتبط در پرونده
- بررسی کارشناس و ثبت دلایل تصمیم

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۳۰ میلیون تراکنش روزانه و پایش نزدیک به زمان واقعی زیر ۵ دقیقه
- بازپردازش یک بازه نباید هشدار منطقی تکراری بسازد

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Scenario Worker`، Class Diagram برای `Scenario Engine`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Anti Money Laundering Monitoring](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Core Banking System | External System | ارسال تراکنش |
| AML Analyst | Person | بررسی الگو |
| Compliance Admin | Person | مدیریت سناریو |
| Anti Money Laundering Monitoring | Software System | سامانه پایش تراکنش و کشف الگوهای پول‌شویی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Core Banking System | Anti Money Laundering Monitoring | Supplies transaction events |
| 2 | AML Analyst | Anti Money Laundering Monitoring | Investigates cases |
| 3 | Compliance Admin | Anti Money Laundering Monitoring | Configures scenarios |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Anti Money Laundering Monitoring](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| AML Ingestion API | Spring Boot | دریافت تراکنش |
| Transaction Topics | Kafka | جریان تراکنش |
| Scenario Worker | Stream Worker | تحلیل سناریو |
| AML Database | Distributed SQL | ذخیره نتایج |
| AML Console | React SPA | رابط بررسی |
| Case Management API | Spring Boot | مدیریت پرونده |

**دلیل انتخاب معماری:** رویدادها از بانک وارد Kafka می‌شوند. Scenario Worker بر اساس شناسه مشتری پنجره زمانی و ویژگی‌ها را محاسبه و سناریوهای نسخه‌دار را اجرا می‌کند. هشدارها با کلید مشتری، سناریو، پنجره و نسخه جداسازی می‌شوند. Case API بررسی انسانی را با تاریخچه جدا مدیریت می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Core Banking System | AML Ingestion API | Transactions / HTTPS |
| 2 | AML Ingestion API | Transaction Topics | Publishes / Kafka |
| 3 | Scenario Worker | Transaction Topics | Consumes |
| 4 | Scenario Worker | AML Database | Stores features and alerts / SQL |
| 5 | AML Analyst | AML Console | Browser |
| 6 | Compliance Admin | AML Console | Browser |
| 7 | AML Console | Case Management API | Cases and scenarios / HTTPS |
| 8 | Case Management API | AML Database | SQL |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Scenario Worker`.

</div>

![C3 — Anti Money Laundering Monitoring](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Transaction Consumer | Kafka Client | مصرف تراکنش |
| Scenario Coordinator | Java | هماهنگی پایش |
| Window Feature Builder | Java | محاسبه ویژگی |
| Scenario Engine | Java | اجرای سناریو |
| Alert Repository | Java | ثبت هشدار و شواهد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Transaction Consumer | Transaction Topics | Consumes |
| 2 | Transaction Consumer | Scenario Coordinator | Processes event |
| 3 | Scenario Coordinator | Window Feature Builder | Builds rolling features |
| 4 | Scenario Coordinator | Scenario Engine | Runs scenarios |
| 5 | Scenario Coordinator | Alert Repository | Stores alert and evidence |
| 6 | Alert Repository | AML Database | SQL |

### جریان اصلی پردازش

1. رویدادهای تراکنش از منبع بانکی در Kafka به تفکیک شناسه مشتری وارد می‌شوند.
2. Scenario Worker ویژگی‌های پنجره زمانی را محاسبه و Scenario Engine قواعد نسخه‌دار را ارزیابی می‌کند.
3. نتیجه با کلید منطقی مشتری، سناریو، نسخه و پنجره در Alert ثبت می‌شود؛ داده دیررس revision نتیجه را اصلاح می‌کند.
4. Case API هشدارهای مرتبط را در پرونده بررسی کارشناسی تجمیع می‌کند و شواهد و تصمیم‌ها را حفظ می‌کند.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Scenario Engine`.

</div>

![C4 — Anti Money Laundering Monitoring](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ScenarioEngine` | class | ارزیابی الگو |
| `Scenario` | interface | قرارداد سناریو |
| `StructuringRule` | class | تشخیص الگویی از خردکردن |
| `ScenarioResult` | class | نتیجه مستند |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Anti Money Laundering Monitoring](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `BANK_TRANSACTION` | تراکنش ورودی |
| `SCENARIO_VERSION` | نسخه سناریو |
| `AML_ALERT` | هشدار منطقی |
| `ALERT_EVIDENCE` | شواهد تراکنش |
| `AML_CASE` | پرونده بررسی |
| `CASE_ALERT` | ارتباط چند هشدار با پرونده |
| `CASE_REVIEW` | تاریخچه بررسی و تصمیم کارشناس |

**قیدهای مهم داده:** کلید مشتری، سناریو، نسخه و پنجره هشدار یکتا است. برای مثال، قاعده AML فرض آزمون است و معیار واقعی باید از سیاست معتبر بانک استخراج شود. alert_id در CASE_ALERT یکتا است تا هر هشدار فقط به یک پرونده فعال مرتبط شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | تقسیم رویداد بر مشتری و پردازش پنجره‌ها |
| Consistency | watermark و اصلاح داده دیررس با نسخه نتیجه |
| Auditability | ثبت نسخه سناریو و شناسه تراکنش‌های شاهد |
| Idempotency | کلید منطقی هشدار و replay ایمن |
| Security | کنترل دسترسی کارشناس و حداقل افشای داده مالی |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** داده یک تراکنش قدیمی بعد از ایجاد هشدار می‌رسد.
- **تصمیم معماری و trade-off:** پنجره اصلاحی و کلید منطقی هشدار اجازه به‌روزرسانی نتیجه را می‌دهند؛ نسخه سناریو و شواهد قبلی حفظ می‌شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** replay بازه، داده دیررس و بررسی عدم تولید پرونده تکراری.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Versioned Event-time AML Scenarios and Alert Deduplication](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
