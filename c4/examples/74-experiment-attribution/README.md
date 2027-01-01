<div dir="rtl">

# 74 — Online Experiment Attribution

**انتساب نتایج آزمایش‌های A/B** — Exposure deduplication · Late events

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

کاربری به گروه B تخصیص یافته ولی شاید صفحه را ندیده باشد. رویداد خرید زودتر از پیام نمایش می‌رسد. سامانه چگونه اثر آزمایش را با مخرج شفاف و گزارش قابل بازتولید منتشر می‌کند؟

**مرز سامانه** — تخصیص گروه در بیرون سامانه و بر اساس کاربر ثابت است. هدف محاسبهٔ نرخ تبدیل است. استنباط آماری به تحلیلگر واگذار می‌شود.

### نیازمندی‌های عملکردی

- ورود تخصیص، نمایش و تبدیل
- جداسازی افراد تخصیص‌یافته از مشاهده‌کنندگان
- پذیرش رویداد دیررس و حذف تکرار
- انتشار نسخهٔ قابل بازسازی

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | روزانه ۸۰ میلیون پیام ۲۵۰ بایتی یعنی ۲۰ GB خام. نگهداری ۱۴روزه پیش از سربار و تکثیر ۲۸۰ GB می‌خواهد. |
| هدف خدمت (SLO) | در پیک ۱۵ هزار پیام بر ثانیه، صدک ۹۵ تأخیر گزارش اولیه کمتر از ۵ دقیقه و آماده‌سازی نسخهٔ نهایی حداکثر ۳۰ دقیقه پس از بسته‌شدن ورودی باشد. |
| شرط صحت | در هر نسخهٔ آزمایش هر کاربر فقط در یک گروه و حداکثر یک بار در صورت و مخرج هر نرخ شمرده شود. تبدیل منتسب به نمایش باید پس از آن رخ داده باشد. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Attribution Worker` شوید و در C4 ساختار `Window Evaluator` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — بازمحاسبهٔ سهم کاربر و انتشار گزارش نسخه‌دار

تعریف نرخ بخشی از قرارداد داده است. تغییر مخرج در همان شمارهٔ گزارش، مقایسهٔ دو خروجی را نامعتبر می‌کند. نگهداری سهم کاربر هزینهٔ اصلاح را به کاربران متأثر محدود می‌کند.

### C1 — System context

</div>

![C1   System context — Online Experiment Attribution](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Event SDK | External system | Emits product events |
| Product Analyst | Person | Compares experiment variants |
| Assignment Service | External system | Owns experiment membership |
| Online Experiment Attribution | Software system | Exposure deduplication · Late events |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Event SDK | Online Experiment Attribution | Sends views and purchases |
| 2 | Product Analyst | Online Experiment Attribution | Reads cohort reports |
| 3 | Online Experiment Attribution | Assignment Service | Reads assignment snapshots |

### C2 — Containers

</div>

![C2   Containers — Online Experiment Attribution](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Event Intake | Go | Validates event identity |
| Event Stream | Kafka | Buffers keyed observations |
| Attribution Worker | JVM | Builds user cohorts |
| Cohort Store | Partitioned SQL | Stores facts and report versions |
| Analytics API | Python | Returns versioned rates |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Event SDK | Event Intake | Events / HTTPS |
| 2 | Event Intake | Event Stream | Append / Kafka |
| 3 | Attribution Worker | Event Stream | Consume / Kafka |
| 4 | Attribution Worker | Assignment Service | Membership / HTTPS |
| 5 | Attribution Worker | Cohort Store | Merge facts / SQL |
| 6 | Product Analyst | Analytics API | Rates / HTTPS |
| 7 | Analytics API | Cohort Store | Read report / SQL |

#### مسیر اجرای درخواست

1. فهرست تخصیص را کامل وارد کنید تا کاربران بدون رویداد نیز در مخرج اصلی باشند. تغییر گروه در همان نسخه انتشار را تا رفع مغایرت متوقف می‌کند.
2. نرخ اصلی، تعداد خریداران پس از تخصیص تا پایان آزمایش تقسیم بر تعداد کل افراد تخصیص‌یافته است. برای گزارش مکمل، از اولین نمایش معتبر تا ۲۴ ساعت بعد یا پایان آزمایش، هرکدام زودتر است، حداکثر یک خریدار به ازای هر کاربر بشمارید. مخرج نرخ مکمل، تعداد کاربران دارای نمایش معتبر است.
3. تا ۴۸ ساعت پس از پایان، با هر رویداد دیررس سهم کاربر را دوباره محاسبه کنید. در پایان، مرز خواندن هر پارتیشن و نسخهٔ تعریف را ثبت کنید. اصلاح بعدی گزارش تازه می‌سازد.

### C3 — Components

نمای داخلی `Attribution Worker` در سطح C2.

</div>

![C3   Components — Online Experiment Attribution](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Event Reader | Deduplicates source IDs |
| Cohort Loader | Resolves assignment snapshot |
| Window Evaluator | Orders views and conversions |
| Fact Writer | Upserts user facts |
| Report Sealer | Publishes a fixed cutoff |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Event Reader | Event Stream | Poll / Kafka |
| 2 | Event Reader | Cohort Loader | Unit key |
| 3 | Cohort Loader | Assignment Service | Fetch / HTTPS |
| 4 | Cohort Loader | Window Evaluator | Assignment and events |
| 5 | Window Evaluator | Fact Writer | Contribution |
| 6 | Fact Writer | Cohort Store | Upsert / SQL |
| 7 | Report Sealer | Fact Writer | Freeze inputs |
| 8 | Report Sealer | Cohort Store | Publish / SQL |

#### نمونهٔ گام‌به‌گام

خرید ساعت ۱۰:۰۵ پیش از نمایش ساعت ۱۰ وارد صف شده است. در نسخهٔ اولیه فقط نرخ اصلی تغییر می‌کند. با ورود نمایش در مهلت مجاز، سهم کاربر در نرخ مکمل اصلاح می‌شود. زمان دریافت پیام تعیین‌کنندهٔ ترتیب خرید و مشاهده نیست.

### C4 — Class model

مدل کلاس‌های `Window Evaluator` در سطح C3. عملیات مرکزی در `WindowEvaluator` قرار دارد.

</div>

![C4   Class model — Online Experiment Attribution](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `WindowEvaluator` | `evaluate(events, cohort) → Contribution` |
| `EventSet` | `unit: String`، `events: List` |
| `Cohort` | `arm: String`، `start: Instant`، `end: Instant`، `assignedAt: Instant` |
| `Contribution` | `assigned: Bool`، `exposed: Bool`، `matches: List` |
| `Match` | `viewId: UUID`، `orderId: UUID` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| WindowEvaluator | EventSet | uses |
| WindowEvaluator | Cohort | uses |
| WindowEvaluator | Contribution | returns |
| Contribution | Match | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Online Experiment Attribution](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `EXPERIMENT` | `PK version`، `start_at`، `end_at`، `definition`، `assignment_snapshot` |
| `ASSIGNMENT` | `PK version + unit`، `FK version`، `arm`، `assigned_at` |
| `OBSERVATION` | `PK source + event_id`، `FK version + unit`، `kind`، `event_at`، `received_at` |
| `REPORT` | `PK report_id`، `FK version`، `cutoff`، `offsets`، `revision`، `UQ version + revision` |
| `ARM_TOTAL` | `PK report_id + arm`، `FK report_id`، `assigned`، `exposed`، `buyers`، `exposed_buyers` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| EXPERIMENT | ASSIGNMENT | 1 : 0..* |
| ASSIGNMENT | OBSERVATION | 1 : 0..* |
| EXPERIMENT | REPORT | 1 : 0..* |
| REPORT | ARM_TOTAL | 1 : 0..* |

#### قیود داده و مرز سازگاری

ایندکس (version, unit, event_at) بازسازی یک کاربر را محدود می‌کند. کلید تکرار در هر منبع ثابت است. صورت هر نرخ از مخرج همان نرخ تجاوز نمی‌کند. دادهٔ بدون تخصیص تا تطبیق در صف می‌ماند.

### قراردادهای API و یکپارچه‌سازی

- `POST /events {source,eventId,unit,version,kind,eventAt} → 202`
- `GET /experiments/{version}/reports/{revision} → {cutoff,arms,definition}`
- `POST /experiments/{version}/revisions {reason} → 202`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | پس از وقفه، پیام‌ها از آخرین offset ثبت‌شده بازخوانی می‌شوند. قبل از بستن گزارش باید همهٔ پارتیشن‌ها به مرز تعیین‌شده برسند. رکود یک پارتیشن گزارش را در وضعیت اولیه نگه می‌دارد. |
| امنیت و حریم خصوصی | شناسهٔ مستعار مخصوص آزمایش و حداقل اندازهٔ گروه برای نمایش گزارش به کار رود. فقط تیم تحلیل به ردیف کاربر دسترسی دارد. |
| شاخص‌های پایش | نرخ رویداد بی‌تخصیص، فاصلهٔ نسبت گروه‌ها از برنامه، سن داده و شمار کاربران دوگروهی را پایش کنید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| ۱۰۰ تخصیص، ۶۰ نمایش، ۱۲ خریدار و ۹ خرید منتسب | نرخ اصلی ۱۲٪ و نرخ مکمل ۱۵٪ باشد. |
| ورود خرید پیش از پیام نمایش و دو بار تکرار | اگر زمان خرید داخل پنجره است فقط یک کاربر خریدار ثبت شود. |
| ۱۵ هزار پیام در ثانیه و توقف یک پارتیشن | در حالت سالم تأخیر صدک ۹۵ زیر ۵ دقیقه باشد. هنگام توقف نسخهٔ نهایی زودرس منتشر نشود. |

### سؤال دفاع معماری Technical Team Lead

**چرا نرخ بین مشاهده‌کنندگان را معیار اصلی نمی‌گیرید؟**

خود تغییر محصول ممکن است احتمال نمایش را عوض کند. حذف کاربران بدون نمایش ترکیب گروه‌ها را تغییر می‌دهد. نرخ دوم برای تشخیص مسیر اثر مفید است.

### سند تصمیم معماری

[ADR-0001 — بازمحاسبهٔ سهم کاربر و انتشار گزارش نسخه‌دار](ADR.md)

[تمرین 73](../73-offline-field-sync/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 75](../75-live-conferencing-sfu/README.md)

</div>
