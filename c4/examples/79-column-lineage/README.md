<div dir="rtl">

# 79 — Column Lineage and Impact Analysis

**ردیابی تبار ستون‌ها و تحلیل اثر تغییر** — Versioned graph · Cycle detection

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

پیش از حذف ستون customer_region باید بدانید کدام گزارش‌ها به آن وابسته‌اند. چند مسیر به یک داشبورد می‌رسند و یک زنجیرهٔ تبدیل چرخه دارد. چگونه پاسخ محدود، قابل توضیح و سازگار با نسخهٔ زمان تحلیل می‌سازید؟

**مرز سامانه** — وابستگی‌ها از اجرای تبدیل دریافت می‌شوند. کشف خودکار منطق تابع‌های ناشناخته و اجرای تغییر در پایگاه داده خارج از دامنه است.

### نیازمندی‌های عملکردی

- ثبت یال‌ها با منشأ اجرای تبدیل
- پیمایش بالادست و پایین‌دست
- ارائهٔ نمونه مسیر و شناسایی چرخه
- علامت‌گذاری پوشش ناقص و ادامهٔ جست‌وجو

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | پنج میلیون ستون و ۴۰ میلیون یال با میانگین ۸ یال خروجی داریم. با ۹۶ بایت برای هر یال، یک نسخهٔ خام ۳٫۸۴ GB است. ایندکس معکوس و تاریخچه جدا محاسبه می‌شوند. |
| هدف خدمت (SLO) | در ۱۰۰ جست‌وجو بر ثانیه و حداکثر ۱۰ هزار یال بررسی‌شده، صدک ۹۵ صفحهٔ اول زیر ۷۰۰ ms و تأخیر انتشار تغییر زیر ۵ دقیقه باشد. |
| شرط صحت | تمام مسیرهای پاسخ از یک نسخهٔ منتشرشده‌اند. جست‌وجوی ناقص، فاقد مجوز یا دارای تبدیل ناشناخته هرگز به‌عنوان اثبات بی‌اثری برگردانده نمی‌شود. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Impact API` شوید و در C4 ساختار `Graph Walker` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — پیمایش محدود روی نسخهٔ ثابت با مسیر شاهد و وضعیت پوشش

هزینهٔ پیمایش به رأس‌ها و یال‌های خوانده‌شده وابسته است. سقف تعداد مقصد به‌تنهایی کافی نیست، زیرا یک گرهٔ پرتراکم ممکن است پیش از تولید مقصد بعدی هزاران یال داشته باشد. بودجه باید روی یال‌ها اعمال شود.

### C1 — System context

</div>

![C1   System context — Column Lineage and Impact Analysis](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Pipeline Runner | External system | Emits transformation edges |
| Data Steward | Person | Evaluates schema impact |
| Metadata Catalog | External system | Owns asset IDs and access |
| Column Lineage and Impact Analysis | Software system | Versioned graph · Cycle detection |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Pipeline Runner | Column Lineage and Impact Analysis | Reports lineage |
| 2 | Data Steward | Column Lineage and Impact Analysis | Explores dependencies |
| 3 | Column Lineage and Impact Analysis | Metadata Catalog | Checks assets and permissions |

### C2 — Containers

</div>

![C2   Containers — Column Lineage and Impact Analysis](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Lineage Ingest | Python | Validates run manifests |
| Graph Index | Indexed SQL | Stores forward and reverse edges |
| Impact API | Go | Traverses frozen graph versions |
| Cursor Store | Redis | Retains bounded search state |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Pipeline Runner | Lineage Ingest | Run manifest / HTTPS |
| 2 | Lineage Ingest | Metadata Catalog | Resolve IDs / HTTPS |
| 3 | Lineage Ingest | Graph Index | Publish edges / SQL |
| 4 | Data Steward | Impact API | Impact / HTTPS |
| 5 | Impact API | Metadata Catalog | Check access / RPC |
| 6 | Impact API | Graph Index | Read graph / SQL |
| 7 | Impact API | Cursor Store | Save frontier / RESP |

#### مسیر اجرای درخواست

1. نسخه و محدودهٔ مجاز را تثبیت کنید. برای پاسخ، پیمایش عرضی با ترتیب ثابت همسایه‌ها و نگهداری اولین والد انجام دهید تا یک مسیر کوتاه برای هر مقصد به دست آید.
2. مجموعهٔ بازدید از گسترش دوباره جلوگیری می‌کند. چرخه را با مؤلفه‌های قویاً همبند در زیرگراف پیمایش‌شده یا یال خودارجاع گزارش کنید. رسیدن دوباره از مسیر دیگر به‌تنهایی چرخه نیست.
3. با پایان بودجه، صف، موقعیت آخرین همسایه، والدها و مجموعهٔ بازدید را ۱۰ دقیقه ذخیره کنید. در محدودیت عمق، فقدان پوشش یا عبور از بخش پنهان، دلیل ناقص بودن پاسخ را بدون افشای نام مخفی اعلام کنید.

### C3 — Components

نمای داخلی `Impact API` در سطح C2.

</div>

![C3   Components — Column Lineage and Impact Analysis](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Impact Handler | Validates query bounds |
| Access Filter | Resolves visible subgraph |
| Graph Walker | Visits nodes and traces paths |
| Adjacency Reader | Batches edges by version |
| Cursor Adapter | Stores visited set and frontier |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Data Steward | Impact Handler | Query / HTTPS |
| 2 | Impact Handler | Access Filter | Principal |
| 3 | Access Filter | Metadata Catalog | Authorize / RPC |
| 4 | Access Filter | Graph Walker | Scope |
| 5 | Graph Walker | Adjacency Reader | Expand batch |
| 6 | Adjacency Reader | Graph Index | Read edges / SQL |
| 7 | Graph Walker | Cursor Adapter | Checkpoint |
| 8 | Cursor Adapter | Cursor Store | Resume / RESP |

#### نمونهٔ گام‌به‌گام

در گراف A→B→D و A→C→D هر دو مسیر طول دو دارند. اگر ترتیب ثابت B را زودتر ببیند، مسیر شاهد از B می‌گذرد. اضافه شدن D→B مجموعهٔ {B، D} را چرخه‌ای می‌کند. برای حفظ این شاهد، یال به رأس بازدیدشده هم ثبت می‌شود.

### C4 — Class model

مدل کلاس‌های `Graph Walker` در سطح C3. عملیات مرکزی در `GraphWalker` قرار دارد.

</div>

![C4   Class model — Column Lineage and Impact Analysis](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `GraphWalker` | `walk(frontier, bounds) → ImpactPage` |
| `Frontier` | `queue: List`، `visited: Set`، `parents: Map`، `edges: Set` |
| `Bounds` | `revision: Long`، `maxEdges: Int`، `maxDepth: Int` |
| `ImpactPage` | `complete: Bool`، `paths: List`، `cycles: List`، `reasons: Set` |
| `EvidencePath` | `asset: UUID`، `edgeIds: List` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| GraphWalker | Frontier | uses |
| GraphWalker | Bounds | uses |
| GraphWalker | ImpactPage | returns |
| ImpactPage | EvidencePath | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Column Lineage and Impact Analysis](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `GRAPH_REV` | `PK rev`، `cutoff`، `state` |
| `ASSET` | `PK asset_id`، `namespace`، `column_name` |
| `RUN` | `PK run_id`، `FK rev`، `producer`، `coverage` |
| `EDGE` | `PK edge_id`، `FK run_id`، `FK source_id`، `FK target_id`، `transform` |
| `SEARCH` | `PK search_id`، `FK rev`، `FK root_id`، `scope_hash`، `expires_at`، `cursor_ref` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| GRAPH_REV | RUN | 1 : 0..* |
| RUN | EDGE | 1 : 0..* |
| ASSET | EDGE | 1 : 0..* (source) |
| ASSET | EDGE | 1 : 0..* (target) |
| GRAPH_REV | SEARCH | 1 : 0..* |
| ASSET | SEARCH | 1 : 0..* |

#### قیود داده و مرز سازگاری

دو FK مبدأ و مقصد به ASSET اشاره می‌کنند. ایندکس هر دو جهت با نسخهٔ اجرا قابل جست‌وجو است. هر نسخه تنها پس از ثبت manifest کامل تولیدکنندگان فعال می‌شود و تا انقضای جست‌وجو حذف نمی‌شود.

### قراردادهای API و یکپارچه‌سازی

- `POST /runs/{id}/lineage {revision,edges,coverage} → 202`
- `GET /impact?root=…&direction=down&maxDepth=8 → {rev,paths,complete,reasons,cursor}`
- `GET /impact?cursor=… → 410 در انقضا یا 403 در تغییر دسترسی`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | از دست رفتن cursor باعث 410 می‌شود. اگر نسخه هنوز در دسترس باشد، کاربر می‌تواند جست‌وجو را از ابتدا روی همان نسخه تکرار کند. در خرابی سرویس مجوز، خواندن متوقف می‌شود. |
| امنیت و حریم خصوصی | نشانگر ادامه به هویت، درخواست و نسخهٔ دسترسی متصل است. در هر صفحه مجوز دوباره سنجیده شود. مسیر و شمار دارایی‌های پنهان نمایش داده نشود. |
| شاخص‌های پایش | درصد پاسخ ناقص برحسب دلیل، تعداد یال خوانده‌شده به ازای مقصد، سن آخرین manifest و نرخ انقضای cursor را ثبت کنید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| مسیرهای A→B→D و A→C→D | مقصد D یک بار و بدون تشخیص چرخه نمایش داده شود. |
| افزودن D→B و انتشار نسخهٔ جدید میان دو صفحه | جست‌وجوی قبلی ثابت بماند. جست‌وجوی کامل تازه چرخهٔ B و D را گزارش کند. |
| ۱۰۰ جست‌وجو در ثانیه با محدودیت ۱۰ هزار یال | صدک ۹۵ صفحهٔ اول زیر ۷۰۰ ms و پاسخ ناتمام دارای complete=false باشد. |

### سؤال دفاع معماری Technical Team Lead

**اگر کاربر هیچ مقصدی نبیند، حذف ستون بی‌خطر است؟**

فقط در صورت پوشش کامل و نسخهٔ معتبر می‌توان گفت در گراف ثبت‌شده وابستگی پیدا نشد. حتی آن پاسخ دربارهٔ مصرف‌کنندگان ثبت‌نشده تضمینی نمی‌دهد.

### سند تصمیم معماری

[ADR-0001 — پیمایش محدود روی نسخهٔ ثابت با مسیر شاهد و وضعیت پوشش](ADR.md)

[تمرین 78](../78-transit-fare-capping/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 80](../80-annotation-consensus/README.md)

</div>
