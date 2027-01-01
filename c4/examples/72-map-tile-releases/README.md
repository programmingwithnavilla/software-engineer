<div dir="rtl">

# 72 — Map Tile Publishing

**انتشار یکپارچهٔ کاشی‌های نقشه** — Immutable tiles · Atomic cutover

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

یک خیابان در مرز دو کاشی جابه‌جا شده است. کاربر هنگام بزرگ‌نمایی نباید نصف مسیر قدیم و نصف مسیر جدید را ببیند. چگونه بدون تخلیهٔ سراسری کش، نسخهٔ تازه را منتشر می‌کنید؟

**مرز سامانه** — مسیریابی و ویرایش هندسه در سامانه‌های دیگر انجام می‌شوند. یک نشست مشاهده حداکثر ۲۴ ساعت است.

### نیازمندی‌های عملکردی

- ورود تغییرات هندسی نسخه‌دار
- بازسازی کاشی‌های متأثر در همهٔ سطوح
- انتشار هماهنگ سبک، فهرست و هندسه
- بازگرداندن نقشه و حفظ نشست‌های باز

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | از ۲۰ میلیون کاشی، ۲٪ در هر نوبت تغییر می‌کنند. ۴۰۰ هزار کاشی با میانگین ۵۰ kB معادل ۲۰ GB دادهٔ تازه است. در ۱۰ دقیقه حداقل ۶۶۷ کاشی در ثانیه لازم است. |
| هدف خدمت (SLO) | صدک ۹۵ فاصلهٔ دریافت تغییر تا انتشار زیر ۱۰ دقیقه و صدک ۹۹ پاسخ به درخواست فهرست نسخه زیر ۱۵۰ ms در ۲۰۰۰ درخواست بر ثانیه باشد. |
| شرط صحت | هر نمایش از یک release ثابت برای هندسه، سبک و همهٔ zoomها استفاده می‌کند. تنها نسخه‌ای با پوشش کامل قابل فعال‌سازی است. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Atlas Publisher` شوید و در C4 ساختار `Coverage Gate` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — فهرست تغییرناپذیر کاشی‌ها با اشاره‌گر فعال نسخه‌دار

واحد اتمی انتشار یک اشاره‌گر کوچک است. آماده‌سازی ۴۰۰ هزار شیء را می‌توان موازی انجام داد و هزینهٔ تغییر نسخه را به یک تراکنش کوتاه محدود کرد. این طراحی به رعایت پروتکل نسخه در کلاینت وابسته است.

### C1 — System context

</div>

![C1   System context — Map Tile Publishing](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Map Editor | Person | Requests a release |
| Geometry Archive | External system | Provides source snapshots |
| Map Viewer | External system | Renders a viewport |
| Map Tile Publishing | Software system | Immutable tiles · Atomic cutover |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Map Editor | Map Tile Publishing | Publishes changes |
| 2 | Map Tile Publishing | Geometry Archive | Reads feature revisions |
| 3 | Map Viewer | Map Tile Publishing | Requests versioned tiles |

### C2 — Containers

</div>

![C2   Containers — Map Tile Publishing](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Release API | Go | Controls builds and rollback |
| Atlas Publisher | Kotlin | Verifies coverage and promotes |
| Tile Builders | C++ | Render affected coordinates |
| Release Catalog | PostgreSQL | Stores builds and active pointer |
| Tile Origin | Object storage | Serves immutable assets |
| Tile Edge | HTTP cache | Caches by release and coordinate |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Map Editor | Release API | Build / HTTPS |
| 2 | Release API | Atlas Publisher | Promote / gRPC |
| 3 | Atlas Publisher | Tile Builders | Render set / RPC |
| 4 | Tile Builders | Atlas Publisher | Report tiles / RPC |
| 5 | Tile Builders | Geometry Archive | Read features / HTTPS |
| 6 | Tile Builders | Tile Origin | Write tiles / S3 |
| 7 | Atlas Publisher | Release Catalog | Flip pointer / SQL |
| 8 | Atlas Publisher | Tile Origin | Verify assets / S3 |
| 9 | Map Viewer | Tile Edge | Viewport / HTTPS |
| 10 | Tile Edge | Release Catalog | Resolve version / SQL |
| 11 | Tile Edge | Tile Origin | Fetch asset / HTTPS |

#### مسیر اجرای درخواست

1. برای جابه‌جایی عارضه، اجتماع محدودهٔ قدیم و جدید را با حاشیهٔ رندر به کاشی‌های تمام zoomها نگاشت کنید. تغییر سبک مؤثر بر رندر، بازسازی همهٔ کاشی‌های مربوط را لازم می‌کند.
2. برای مختصات دست‌نخورده همان digest قبلی را ارجاع دهید. حتی کاشی خالی باید مرجع صریح داشته باشد تا با شکست ساخت اشتباه نشود.
3. پس از تطبیق مجموعهٔ کلیدها و دسترس‌پذیری اشیا، اشاره‌گر در یک تراکنش عوض می‌شود. کلاینت شناسهٔ release را تا تعویض کامل صحنه ثابت نگه می‌دارد.

### C3 — Components

نمای داخلی `Atlas Publisher` در سطح C2.

</div>

![C3   Components — Map Tile Publishing](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Impact Planner | Plans builds and rollbacks |
| Render Dispatcher | Batches dirty tiles |
| Manifest Builder | Combines old and new references |
| Coverage Gate | Rejects holes and mixed styles |
| Pointer Writer | Checks active revision |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Release API | Impact Planner | Build / gRPC |
| 2 | Impact Planner | Render Dispatcher | Tile set |
| 3 | Render Dispatcher | Tile Builders | Batch / RPC |
| 4 | Tile Builders | Manifest Builder | References / RPC |
| 5 | Manifest Builder | Coverage Gate | Candidate manifest |
| 6 | Impact Planner | Coverage Gate | Expected keys |
| 7 | Coverage Gate | Tile Origin | Check objects / S3 |
| 8 | Coverage Gate | Pointer Writer | Approve |
| 9 | Pointer Writer | Release Catalog | Compare and swap / SQL |

#### نمونهٔ گام‌به‌گام

نشست اول با نسخهٔ ۳۷ آغاز شده است. با انتشار ۳۸، کاشی سمت چپ از کش و سمت راست از مبدأ می‌آید. هر دو درخواست پیشوند ۳۷ دارند. نشست تازه پیشوند ۳۸ را می‌گیرد، حتی اگر محتوای بیشتر کاشی‌ها بین دو نسخه مشترک باشد.

### C4 — Class model

مدل کلاس‌های `Coverage Gate` در سطح C3. عملیات مرکزی در `CoverageGate` قرار دارد.

</div>

![C4   Class model — Map Tile Publishing](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `CoverageGate` | `verify(plan, manifest) → CoverageReport` |
| `BuildPlan` | `base: UUID`، `dirty: Set`، `style: String` |
| `Manifest` | `release: UUID`، `tiles: Map`، `style: String` |
| `CoverageReport` | `complete: Bool`، `missing: List` |
| `TileKey` | `z: Int`، `x: Int`، `y: Int` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| CoverageGate | BuildPlan | uses |
| CoverageGate | Manifest | uses |
| CoverageGate | CoverageReport | returns |
| CoverageReport | TileKey | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Map Tile Publishing](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `ATLAS` | `PK atlas_id`، `region` |
| `RELEASE` | `PK release_id`، `FK atlas_id`، `source_rev`، `style_uri`، `state` |
| `TILE_BLOB` | `PK digest`، `uri`، `bytes` |
| `TILE_REF` | `PK release_id + z + x + y`، `FK release_id`، `FK digest` |
| `ACTIVE_POINTER` | `PK FK atlas_id`، `FK release_id`، `revision` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| ATLAS | RELEASE | 1 : 0..* |
| RELEASE | TILE_REF | 1 : 0..* |
| TILE_BLOB | TILE_REF | 1 : 0..* |
| ATLAS | ACTIVE_POINTER | 1 : 0..1 |
| RELEASE | ACTIVE_POINTER | 1 : 0..1 |

#### قیود داده و مرز سازگاری

کلید خارجی مرکب (atlas_id, release_id) از ارجاع به نقشهٔ دیگر جلوگیری می‌کند. شرط تغییر اشاره‌گر، برابری revision و کامل بودن نسخه است. حذف اشیا فقط پس از پایان عمر همهٔ ارجاع‌ها و نشست‌ها مجاز است.

### قراردادهای API و یکپارچه‌سازی

- `POST /atlases/{id}/builds {sourceRev,base} → 202 {buildId}`
- `PUT /atlases/{id}/active {releaseId} + If-Match → 200 یا 412 در صورت تعارض نسخه`
- `GET /tiles/{release}/{z}/{x}/{y} → 200 یا 404 برای مختصات خارج از پوشش`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | اگر سازنده پیش از ثبت گزارش متوقف شد، همان دسته تکرار می‌شود. در خطای موقت خواندن، لبه برای همان نسخه retry می‌کند و در صورت تداوم خطا 503 می‌دهد. جایگزینی تک‌کاشی با نسخهٔ قبلی مجاز نیست. |
| امنیت و حریم خصوصی | دسترسی انتشار از نوشتن فایل جداست. کلید کش برای نقشه‌های خصوصی شامل محدودهٔ مجوز است و کنترل دسترسی پیش از پاسخ کش انجام می‌شود. |
| شاخص‌های پایش | تعداد حفره‌های فهرست، عمر آخرین انتشار و نرخ خطای origin را بر حسب نسخه پایش کنید. بعد از انتشار، چند viewport مرزی را به شکل مصنوعی بخوانید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| حذف یک کاشی در zoom ۱۴ | نسخه فعال نشود و مختصات دقیق در گزارش پوشش دیده شود. |
| رقابت دو انتشار با revision یکسان | فقط یکی ۲۰۰ بگیرد و دیگری ۴۱۲ دریافت کند. |
| انتشار ۴۰۰ هزار تغییر هنگام پیمایش | صدک ۹۵ زمان انتشار زیر ۱۰ دقیقه و تعداد صحنه‌های چندنسخه‌ای صفر باشد. |

### سؤال دفاع معماری Technical Team Lead

**اگر کش لبه نسخهٔ فعال را دیر ببیند چه می‌شود؟**

نشست تازه ممکن است با نقشهٔ قدیمی آغاز شود. چون درخواست‌های بعدی همان شناسه را دارند، تازگی کمتر می‌شود ولی هندسه در یک صحنه سازگار می‌ماند.

### سند تصمیم معماری

[ADR-0001 — فهرست تغییرناپذیر کاشی‌ها با اشاره‌گر فعال نسخه‌دار](ADR.md)

[تمرین 71](../71-distributed-sql/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 73](../73-offline-field-sync/README.md)

</div>
