<div dir="rtl">

# 71 — Distributed SQL Execution

**موتور اجرای توزیع‌شدهٔ SQL** — Stage retry · Shuffle commit

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

کارشناس تحلیل یک گزارش تجمیعی سنگین اجرا می‌کند. یک ماشین درست پس از نوشتن خروجی می‌میرد و تلاش دوم هم‌زمان با پیام دیررس تلاش اول تمام می‌شود. چطور جمع فروش را بدون دو بار شمردن یک پارتیشن تحویل می‌دهید؟

**مرز سامانه** — ورودی، یک snapshot تغییرناپذیر است. نوشتن در منبع و توابع دارای اثر جانبی پشتیبانی نمی‌شوند.

### نیازمندی‌های عملکردی

- ساخت DAG از پرس‌وجوی فقط‌خواندنی
- اجرای موازی با سهمیهٔ حافظه و امکان spill
- تکرار پارتیشن خراب و لغو درخواست
- بازیابی صفحه‌های نتیجه از نسخهٔ نهایی

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | ۴۰ گزارش هم‌زمان با ۲۵۶ پارتیشن و خروجی میانی ۱۶ MiB برای هر پارتیشن، در یک مرحله ۱۶۰ GiB می‌خواهند. با سقف دو تلاش هم‌زمان به ازای هر پارتیشن، بودجهٔ موقت ۳۲۰ GiB است. |
| هدف خدمت (SLO) | در همین بار، صدک ۹۹ ثبت برنده زیر ۱۰۰ ms و صدک ۹۵ زمان واگذاری مجدد پس از تشخیص خرابی زیر ۵ ثانیه باشد. |
| شرط صحت | در هر نسل از مرحله، برای هر پارتیشن دقیقاً یک خروجی در فهرست نهایی قرار می‌گیرد. تلاش‌های پذیرفته‌شده پس از ثبت دوباره همان نتیجه را می‌گیرند. مرحلهٔ ناقص قابل خواندن نیست. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Stage Coordinator` شوید و در C4 ساختار `Winner Selector` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن

ترتیب ثبت در دفتر پایدار ملاک انتخاب است. اگر تصمیم را از سرعت پاسخ شبکه استخراج کنیم، گم‌شدن یک پاسخ می‌تواند برندهٔ دیگری بسازد. ثبت تنها ارجاع بلوک، زمان قفل را از حجم داده مستقل نگه می‌دارد.

### C1 — System context

</div>

![C1   System context — Distributed SQL Execution](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Analyst | Person | Runs analytical queries |
| Data Lake | External system | Hosts versioned input |
| Platform Operator | Person | Controls query budgets |
| Distributed SQL Execution | Software system | Stage retry · Shuffle commit |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Analyst | Distributed SQL Execution | Submits SQL and reads results |
| 2 | Distributed SQL Execution | Data Lake | Reads a pinned snapshot |
| 3 | Platform Operator | Distributed SQL Execution | Sets limits and cancels work |

### C2 — Containers

</div>

![C2   Containers — Distributed SQL Execution](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| SQL Gateway | Go | Authenticates and pages results |
| Stage Coordinator | JVM | Plans and seals stages |
| Task Executors | Rust | Scan and aggregate partitions |
| Query Journal | PostgreSQL | Tracks epochs and winners |
| Exchange Store | Object storage | Holds immutable blocks |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Analyst | SQL Gateway | SQL / HTTPS |
| 2 | Platform Operator | SQL Gateway | Limits / HTTPS |
| 3 | SQL Gateway | Stage Coordinator | Plan or cancel / gRPC |
| 4 | Stage Coordinator | Task Executors | Dispatch / gRPC |
| 5 | Task Executors | Stage Coordinator | Report block / gRPC |
| 6 | Stage Coordinator | Query Journal | Commit winner / SQL |
| 7 | Task Executors | Data Lake | Scan / HTTPS |
| 8 | Task Executors | Exchange Store | Read or spill / S3 |
| 9 | SQL Gateway | Exchange Store | Fetch sealed pages / S3 |

#### مسیر اجرای درخواست

1. برنامه‌ریز نسخهٔ داده و تعداد پارتیشن را تثبیت می‌کند. زمان و بذر توابع غیرقطعی در ابتدای اجرا ثابت می‌شوند.
2. هر تلاش خروجی را در مسیری مختص خود می‌نویسد. پس از تأیید کامل بودن شیء، هماهنگ‌کننده فقط اولین گزارش معتبر را برای همان کار ثبت می‌کند.
3. پس از تکمیل همهٔ پارتیشن‌های نسل جاری، وضعیت مرحله به SEALED می‌رسد. مصرف‌کننده فقط برنده‌ها را می‌خواند و پاک‌ساز، بلوک‌های بازنده را پس از پایان مهلت خواندن حذف می‌کند.

### C3 — Components

نمای داخلی `Stage Coordinator` در سطح C2.

</div>

![C3   Components — Distributed SQL Execution](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Plan Builder | Pins splits and budget |
| Attempt Scheduler | Issues fenced attempts |
| Winner Selector | Chooses one output per task |
| Stage Repository | Commits winners atomically |
| Report Handler | Validates block metadata |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | SQL Gateway | Plan Builder | Query / gRPC |
| 2 | Plan Builder | Attempt Scheduler | Stage DAG |
| 3 | Attempt Scheduler | Task Executors | Task / gRPC |
| 4 | Task Executors | Report Handler | Attempt / gRPC |
| 5 | Report Handler | Winner Selector | Candidate |
| 6 | Winner Selector | Stage Repository | Conditional write |
| 7 | Stage Repository | Query Journal | Transaction / SQL |
| 8 | Attempt Scheduler | Stage Repository | Persist lease |

#### نمونهٔ گام‌به‌گام

در مرحلهٔ ۳ از اجرای Q، خروجی کار ۷ با دو نشانی A و B گزارش می‌شود. تراکنش A ابتدا ثبت می‌شود اما پاسخ آن گم می‌شود. B نتیجهٔ LOST می‌گیرد و تکرار A همان WON قبلی را می‌بیند. اگر شمارنده پیش از A برابر ۲۵۵ بود، مقدار نهایی ۲۵۶ می‌ماند.

### C4 — Class model

مدل کلاس‌های `Winner Selector` در سطح C3. عملیات مرکزی در `WinnerSelector` قرار دارد.

</div>

![C4   Class model — Distributed SQL Execution](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `WinnerSelector` | `select(report, stage) → Selection` |
| `BlockReport` | `attempt: UUID`، `epoch: Long`، `part: Int` |
| `StageView` | `epoch: Long`، `expected: Int`، `sealed: Bool`، `winners: Map` |
| `Selection` | `accept: Bool`، `seal: Bool` |
| `BlockRef` | `uri: URI`، `bytes: Long` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| WinnerSelector | BlockReport | uses |
| WinnerSelector | StageView | uses |
| WinnerSelector | Selection | returns |
| Selection | BlockRef | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Distributed SQL Execution](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `QUERY_RUN` | `PK run_id`، `snapshot`، `sql_hash`، `budget`، `status` |
| `STAGE` | `PK stage_id`، `FK run_id`، `epoch`، `expected`، `state`، `completed` |
| `PARTITION_TASK` | `PK task_id`، `FK stage_id`، `epoch`، `part`، `UQ stage_id + epoch + part` |
| `ATTEMPT` | `PK attempt_id`، `FK task_id`، `uri`، `digest`، `status` |
| `WINNER` | `PK FK task_id`، `FK attempt_id`، `UQ attempt_id`، `commit_time` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| QUERY_RUN | STAGE | 1 : 0..* |
| STAGE | PARTITION_TASK | 1 : 0..* |
| PARTITION_TASK | ATTEMPT | 1 : 0..* |
| PARTITION_TASK | WINNER | 1 : 0..1 |
| ATTEMPT | WINNER | 1 : 0..1 |

#### قیود داده و مرز سازگاری

زوج (task_id, attempt_id) باید در ATTEMPT وجود داشته باشد. قفل ردیف مرحله، لغو و مهر نهایی را مرتب می‌کند. ثبت برنده و افزایش شمار تکمیل در یک تراکنش انجام می‌شود. برای آغاز نسل تازه شمارنده صفر می‌شود.

### قراردادهای API و یکپارچه‌سازی

- `POST /queries {sql,snapshot} → 202 {runId}`
- `ReportBlock(taskId,attemptId,epoch,uri,digest) → WON / LOST / STALE`
- `GET /queries/{id}/pages?cursor=… → 200 یا 202 تا تکمیل`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | پس از قطع هماهنگ‌کننده، جانشین وضعیت پایدار و اجاره‌ها را می‌خواند. در صورت گم‌شدن بلوک برنده، مرحله و فرزندان منتشرنشده با نسل تازه محاسبه می‌شوند. نتیجهٔ منتشرشده تا انتهای مهلت صفحه‌بندی نگهداری می‌شود. |
| امنیت و حریم خصوصی | مجوز هر اجرا به snapshot مجاز و پیشوند همان اجرا محدود است. مسیر گزارش‌شده باید با شناسهٔ تلاش تطبیق داده شود. |
| شاخص‌های پایش | نسبت بایت spill به ورودی، تأخیر ثبت برنده و تعداد گزارش‌های STALE را به تفکیک صف بسنجید. افزایش spill همراه با تمرکز بار، نشانهٔ نیاز به تقسیم مجدد است. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| دو گزارش برای پارتیشن ۷ با جمع ۱۲۰ | سهم پارتیشن در نتیجه دقیقاً ۱۲۰ و تعداد برنده‌ها یک باشد. |
| لغو پیش از رسیدن آخرین گزارش | گزارش STALE شود و هیچ صفحهٔ نهایی ساخته نشود. |
| کشتن ۵٪ اجراکننده‌ها در بار طراحی | صدک ۹۵ واگذاری مجدد زیر ۵ ثانیه و خروجی برابر اجرای مرجع باشد. |

### سؤال دفاع معماری Technical Team Lead

**چرا کلید یکتای attempt_id کافی نیست؟**

تلاش‌های موازی شناسه‌های متفاوتی دارند. رقابت اصلی بر سر جایگاه پارتیشن در نسخهٔ مرحله است و کلید یکتا باید همان جایگاه را مشخص کند.

### سند تصمیم معماری

[ADR-0001 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](ADR.md)

[فهرست همه تمرین‌ها](../../README.md) · [تمرین 72](../72-map-tile-releases/README.md)

</div>
