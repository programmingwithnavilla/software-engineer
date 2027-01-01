<div dir="rtl">

# 09 — Enterprise Search and Indexing

**سامانه جست‌وجو و نمایه‌سازی سازمانی** — مدل خواندن و سازگاری نهایی

## صورت مسئله

چند سامانه سازمانی اسناد و داده‌های قابل جست‌وجو دارند. سامانه مرکزی باید تغییرات منابع را بگیرد، داده‌ها را نرمال کند، ایندکس بسازد و جست‌وجو با فیلتر Tenant و مجوز ارائه دهد. ایندکس باید بدون قطعی قابل بازسازی باشد.

### نیازمندی‌های عملکردی

- دریافت تغییر یا حذف سند از منابع
- پردازش و نرمال‌سازی محتوا و ACL
- جست‌وجوی متن و فیلتر با کنترل مجوز
- بازسازی ایندکس و انتقال alias به نسخه آماده

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۵۰ میلیون سند و p95 جست‌وجو زیر ۲۵۰ میلی‌ثانیه
- تأخیر نمایه‌سازی تغییر معمول زیر ۳۰ ثانیه؛ حذف مجوز حساس باید طبق سیاست سریع اعمال شود

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Index Worker`، Class Diagram برای `Version Guard`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Enterprise Search and Indexing](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Source Systems | External System | ارسال تغییر سند |
| Search User | Person | جست‌وجوی مجاز |
| Enterprise Search and Indexing | Software System | سامانه جست‌وجو و نمایه‌سازی سازمانی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Source Systems | Enterprise Search and Indexing | Publishes document changes |
| 2 | Search User | Enterprise Search and Indexing | Searches authorized documents |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Enterprise Search and Indexing](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Index Ingestion API | Spring Boot | دریافت تغییر |
| Index Event Queue | Kafka Topics | صف تغییرات |
| Index Worker | Java Worker | پردازش ایندکس |
| Search Index | OpenSearch | ایندکس جست‌وجو |
| Search Portal | React SPA | رابط جست‌وجو |
| Search API | Spring Boot | کنترل مجوز جست‌وجو |
| Index Metadata DB | PostgreSQL | متادیتای ایندکس |

**دلیل انتخاب معماری:** Source Connectors رویداد نسخه‌دار منتشر می‌کنند. Index Worker با کنترل version، upsert یا delete را روی ایندکس اعمال می‌کند. Query API فیلتر Tenant و ACL را اعمال می‌کند. ساخت ایندکس جدید با backfill و replay انجام شده و alias پس از کنترل آمادگی جابه‌جا می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Source Systems | Index Ingestion API | Changes / HTTPS |
| 2 | Index Ingestion API | Index Event Queue | Publishes / Kafka |
| 3 | Index Worker | Index Event Queue | Consumes |
| 4 | Index Worker | Search Index | Bulk upsert / HTTPS |
| 5 | Index Worker | Index Metadata DB | Records sync / SQL |
| 6 | Search User | Search Portal | Browser |
| 7 | Search Portal | Search API | Search / HTTPS |
| 8 | Search API | Search Index | Search with ACL / HTTPS |
| 9 | Search API | Index Metadata DB | Reads active index metadata |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Index Worker`.

</div>

![C3 — Enterprise Search and Indexing](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Index Consumer | Kafka Client | مصرف تغییر |
| Indexing Coordinator | Java | هماهنگی نمایه‌سازی |
| Document Normalizer | Java | نرمال‌سازی سند |
| Version Guard | Java | کنترل نسخه |
| Index Adapter | OpenSearch Client | ثبت ایندکس |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Index Consumer | Index Event Queue | Consumes / Kafka |
| 2 | Index Consumer | Indexing Coordinator | Processes doc change |
| 3 | Indexing Coordinator | Document Normalizer | Builds index document |
| 4 | Indexing Coordinator | Version Guard | Checks version |
| 5 | Indexing Coordinator | Index Adapter | Applies upsert / delete |
| 6 | Index Adapter | Search Index | HTTPS |
| 7 | Index Adapter | Index Metadata DB | SQL |

### جریان اصلی پردازش

1. Source Connector تغییر سند یا حذف آن را همراه شناسه و نسخه منتشر می‌کند.
2. Index Worker داده و ACL را نرمال می‌کند و Version Guard از اعمال نسخه قدیمی جلوگیری می‌کند؛ حذف با Tombstone نسخه‌دار ثبت می‌شود.
3. Query API جست‌وجو در OpenSearch را با فیلتر Tenant و ACL انجام داده و وضعیت حساس دسترسی را طبق قرارداد بررسی می‌کند.
4. برای بازسازی، ایندکس جدید با backfill و replay ساخته و پس از کنترل آمادگی alias به‌صورت اتمیک جابه‌جا می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Version Guard`.

</div>

![C4 — Enterprise Search and Indexing](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `VersionGuard` | class | تصمیم پذیرش تغییر |
| `DocumentEvent` | class | رویداد تغییر نسخه‌دار |
| `IndexState` | class | وضعیت ثبت‌شده |
| `IndexDecision` | class | پذیرش یا رد تغییر |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Enterprise Search and Indexing](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `SOURCE_SYSTEM` | منبع داده |
| `DOCUMENT_MAPPING` | فراداده نسخه سند |
| `INDEX_BUILD` | ساخت نسخه ایندکس |
| `SOURCE_CHECKPOINT` | نقطه پیشرفت |

**قیدهای مهم داده:** جفت source_id و source_key یکتا است. سند حذف‌شده tombstone نسخه‌دار دارد تا رویداد دیررس آن را دوباره ایجاد نکند. متن اسناد در OpenSearch نگهداری می‌شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | version سند و جلوگیری از بازگشت وضعیت با رویداد قدیمی |
| Security | فیلتر ACL اجباری در Query API و کنترل نسخه حذف دسترسی |
| Scalability | شارد جست‌وجو و Worker مستقل |
| Availability | بازسازی blue/green index و تعویض alias اتمیک |
| Performance | cache پرس‌وجوی مجاز، pagination محدود و تنظیم index |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** رویداد حذف سند بعد از یک update قدیمی رسیده و سپس update دوباره تحویل می‌شود.
- **تصمیم معماری و trade-off:** tombstone نسخه‌دار از زنده شدن سند جلوگیری می‌کند. بازسازی ایندکس با replay و تعویض alias انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست رویداد خارج از ترتیب، بازسازی هنگام جست‌وجو و حذف مجوز.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Versioned Search Projection and Blue-Green Reindexing](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
