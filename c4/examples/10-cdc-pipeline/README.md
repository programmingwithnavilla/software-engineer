<div dir="rtl">

# 10 — Change Data Capture Pipeline

**خط لوله تغییرات داده و CDC سازمانی** — پردازش جریان و تکامل Schema

## صورت مسئله

سازمان می‌خواهد پایگاه‌های داده عملیاتی چند سرویس را به مخزن تحلیلی منتقل کند. تغییرات ایجاد، ویرایش و حذف باید با حفظ ترتیب هر کلید و امکان replay به مقصد برسند. Schema منابع ممکن است تغییر کند.

### نیازمندی‌های عملکردی

- دریافت اولیه snapshot و تغییرات CDC
- نرمال‌سازی و اعتبارسنجی Schema نسخه‌دار
- ثبت داده تحلیلی با upsert/delete
- مدیریت checkpoint، replay و dead-letter

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۱۰۰٬۰۰۰ رویداد CDC در ثانیه و تأخیر p95 کمتر از یک دقیقه
- وقفه مقصد یا تغییر ناسازگار Schema باعث گم‌شدن رویداد نشود

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Change Processor`، Class Diagram برای `Schema Validator`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Change Data Capture Pipeline](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Operational Databases | External System | منابع عملیاتی |
| Data Engineer | Person | مدیریت خط لوله |
| Change Data Capture Pipeline | Software System | خط لوله تغییرات داده و CDC سازمانی |
| Analytics Warehouse | External System | مخزن تحلیلی مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Operational Databases | Change Data Capture Pipeline | Supplies database changes |
| 2 | Data Engineer | Change Data Capture Pipeline | Configures and monitors |
| 3 | Change Data Capture Pipeline | Analytics Warehouse | Writes transformed records |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Change Data Capture Pipeline](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| CDC Connector | Debezium-compatible | دریافت تغییر منبع |
| CDC Topics | Kafka | جریان تغییرات |
| Change Processor | Stream Worker | پردازش جریان |
| Schema Registry | Schema API / PostgreSQL | مدیریت Schema |
| Pipeline Console | React SPA | رابط مدیریت |
| Pipeline API | Spring Boot | مدیریت پیشرفت |
| Pipeline Database | PostgreSQL | متادیتای خط لوله |

**دلیل انتخاب معماری:** Connector تغییرات منبع را با offset پایدار می‌گیرد و در Kafka با کلید رکورد منتشر می‌کند. پردازشگر قبل از ذخیره مقصد نسخه Schema را کنترل می‌کند. مقصد از کلید و نسخه/offset برای عملیات idempotent استفاده می‌کند. checkpoint پس از اعمال موفق داده جلو می‌رود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | CDC Connector | Operational Databases | Reads snapshot / log protocol |
| 2 | CDC Connector | CDC Topics | Publishes changes / Kafka |
| 3 | Change Processor | CDC Topics | Consumes |
| 4 | Change Processor | Schema Registry | Reads schema / HTTPS |
| 5 | Change Processor | Analytics Warehouse | Upserts / SQL or API |
| 6 | Change Processor | Pipeline Database | Records checkpoint / SQL |
| 7 | Data Engineer | Pipeline Console | Browser |
| 8 | Pipeline Console | Pipeline API | Configures / HTTPS |
| 9 | Pipeline API | Pipeline Database | SQL |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Change Processor`.

</div>

![C3 — Change Data Capture Pipeline](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| CDC Consumer | Kafka Client | مصرف تغییر |
| Change Coordinator | Java | هماهنگی پردازش |
| Schema Validator | Java | کنترل Schema |
| Target Writer | SQL Adapter | ثبت مقصد |
| Checkpoint Manager | Java | ثبت نقطه پیشرفت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | CDC Consumer | CDC Topics | Consumes |
| 2 | CDC Consumer | Change Coordinator | Handles change |
| 3 | Change Coordinator | Schema Validator | Checks schema |
| 4 | Schema Validator | Schema Registry | Loads version / HTTPS |
| 5 | Change Coordinator | Target Writer | Applies insert / update / delete |
| 6 | Target Writer | Analytics Warehouse | SQL / target API |
| 7 | Change Coordinator | Checkpoint Manager | Commits successful offset |
| 8 | Checkpoint Manager | Pipeline Database | SQL |

### جریان اصلی پردازش

1. CDC Connector ابتدا Snapshot و سپس تغییرات منبع را از offset پایدار می‌گیرد و در Kafka با کلید رکورد منتشر می‌کند.
2. Change Processor Schema نسخه رویداد را بررسی و داده را نرمال می‌کند؛ رویداد ناسازگار به قرنطینه پایدار منتقل می‌شود.
3. تغییر معتبر با upsert/delete نسخه‌دار و idempotent در مقصد اعمال می‌شود.
4. Checkpoint فقط پس از تعیین تکلیف پایدار رویداد جلو می‌رود؛ پس از خطا، replay از checkpoint بازیابی می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Schema Validator`.

</div>

![C4 — Change Data Capture Pipeline](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SchemaValidator` | class | اعتبارسنجی رویداد |
| `SchemaReader` | interface | دسترسی به Schema |
| `ChangeEvent` | class | رویداد تغییر |
| `ValidationResult` | class | نتیجه اعتبارسنجی |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Change Data Capture Pipeline](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `PIPELINE` | تعریف مسیر داده |
| `SCHEMA_VERSION` | نسخه Schema |
| `PARTITION_CHECKPOINT` | نقطه پیشرفت |
| `QUARANTINED_EVENT` | رویداد ناسازگار |

**قیدهای مهم داده:** جفت pipeline_id و partition_no یکتا است و offset فقط پس از موفقیت مقصد پیش می‌رود. Schema Registry می‌تواند الگوی داده جداگانه داشته باشد.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | نگهداری offset و replay از صف پایدار |
| Consistency | ترتیب هر کلید، upsert نسخه‌دار و tombstone حذف |
| Schema evolution | نسخه Schema و قرنطینه تغییر ناسازگار |
| Scalability | پارتیشن‌بندی Kafka و افزایش پردازشگر |
| Observability | میزان lag، خطای Schema و نرخ replay |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** Schema منبع ناسازگار تغییر کرده و مقصد قطع است.
- **تصمیم معماری و trade-off:** رویداد ناسازگار قرنطینه و offset بر اساس سیاست ثبت می‌شود. مقصد باید idempotent باشد تا replay بعد از بازیابی مجاز شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست schema evolution، قطع مقصد و replay از checkpoint.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Replayable CDC with Versioned Schema](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
