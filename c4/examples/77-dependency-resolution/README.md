<div dir="rtl">

# 77 — Package Dependency Resolution

**حل وابستگی بسته‌های نرم‌افزاری** — Constraint solving · Lockfile

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

بستهٔ A به نسخهٔ ۲ یا ۳ از C نیاز دارد و B فقط نسخهٔ ۲ را می‌پذیرد. هنگام حل، نسخهٔ ۴ منتشر می‌شود. چگونه خروجی یکسان و در صورت شکست، توضیح قابل اقدام به توسعه‌دهنده می‌دهید؟

**مرز سامانه** — در هر محیط فقط یک نسخه از هر بسته مجاز است. اجرای اسکریپت نصب و کامپایل خارج از محدوده است.

### نیازمندی‌های عملکردی

- تثبیت نسخهٔ فهرست بسته‌ها
- حل بازه‌ها و وابستگی‌های غیرمستقیم
- ثبت فایل قفل قابل بازتولید
- توضیح زنجیرهٔ ناسازگار یا پایان بودجه

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | ۶۰ درخواست در ثانیه با میانگین ۰٫۴ ثانیه CPU برای هر حل به ۲۴ هستهٔ مشغول نیاز دارد. با هدف بهره‌برداری ۶۰٪، ۴۰ هسته پیش‌بینی می‌شود. |
| هدف خدمت (SLO) | برای گراف‌های تا ۱۰۰۰ بسته در بار طراحی، صدک ۹۵ زیر ۲ ثانیه باشد. جست‌وجوی بیش از ۱۰ ثانیه با وضعیت مستقل پایان یابد. |
| شرط صحت | هر یال فعال باید در مجموعهٔ انتخابی ارضا شود. ورودی، محیط، سیاست، نسخهٔ حل‌کننده و snapshot برابر باید فایل قفل بایت‌به‌بایت برابر بسازند. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Solver Pool` شوید و در C4 ساختار `Constraint Solver` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — جست‌وجوی قطعی با انتشار قید، عقب‌گرد و ورودی ثابت

درخت جست‌وجو ممکن است چند پاسخ معتبر داشته باشد. ترتیب ثابت انتخاب، تفاوت پاسخ‌های معتبر را حذف می‌کند و بازبینی مستقل یال‌ها خطای احتمالی الگوریتم را پیش از انتشار آشکار می‌سازد.

### C1 — System context

</div>

![C1   System context — Package Dependency Resolution](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Developer | Person | Diagnoses version conflicts |
| Build System | External system | Reuses dependency locks |
| Package Index | External system | Supplies version metadata |
| Package Dependency Resolution | Software system | Constraint solving · Lockfile |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Developer | Package Dependency Resolution | Requests a solution |
| 2 | Build System | Package Dependency Resolution | Checks frozen locks |
| 3 | Package Dependency Resolution | Package Index | Reads fixed index revisions |

### C2 — Containers

</div>

![C2   Containers — Package Dependency Resolution](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Resolution API | Go | Normalizes manifests |
| Solver Pool | Rust | Searches compatible versions |
| Resolution Store | PostgreSQL | Persists requests and choices |
| Index Mirror | Object storage | Caches immutable metadata |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Developer | Resolution API | Manifest / HTTPS |
| 2 | Build System | Resolution API | Frozen check / HTTPS |
| 3 | Resolution API | Solver Pool | Solve / gRPC |
| 4 | Solver Pool | Package Index | Pin versions / HTTPS |
| 5 | Solver Pool | Index Mirror | Read metadata / S3 |
| 6 | Solver Pool | Resolution Store | Commit solution / SQL |
| 7 | Resolution API | Resolution Store | Fetch lock / SQL |

#### مسیر اجرای درخواست

1. گراف را از یک snapshot بسازید و نسخه‌های ناسازگار با محیط را حذف کنید. اگر فراداده کامل نیست، درخواست را قابل تکرار اعلام کنید.
2. بسته با کوچک‌ترین دامنه را انتخاب کنید. تساوی با نام و ترتیب نسخه‌ها با اولویت ثابت شکسته شود. محدودیت‌ها را منتشر و در صورت خالی‌شدن دامنه به انتخاب قبلی برگردید.
3. در موفقیت، فهرست مرتب همراه digest ذخیره شود. در شکست قطعی، دو مسیر یا مجموعهٔ قیدهای ناسازگار را گزارش کنید. پایان بودجه دلیل ناسازگاری نیست.

### C3 — Components

نمای داخلی `Solver Pool` در سطح C2.

</div>

![C3   Components — Package Dependency Resolution](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Graph Loader | Pins transitive metadata |
| Domain Builder | Filters versions by platform |
| Constraint Solver | Propagates ranges and backtracks |
| Lock Writer | Validates and sorts choices |
| Conflict Reporter | Traces incompatible parents |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Resolution API | Graph Loader | Manifest / gRPC |
| 2 | Graph Loader | Package Index | Snapshot / HTTPS |
| 3 | Graph Loader | Index Mirror | Metadata / S3 |
| 4 | Graph Loader | Domain Builder | Packages |
| 5 | Domain Builder | Constraint Solver | Candidates |
| 6 | Constraint Solver | Lock Writer | Solution |
| 7 | Constraint Solver | Conflict Reporter | Conflict |
| 8 | Lock Writer | Resolution Store | Save lock / SQL |
| 9 | Conflict Reporter | Resolution Store | Save reasons / SQL |

#### نمونهٔ گام‌به‌گام

دامنهٔ اولیهٔ C مجموعهٔ {۲، ۳} است. ورود قید B اشتراک را به {۲} می‌رساند. اگر نسخهٔ ۲ به بستهٔ حذف‌شدهٔ D وابسته باشد، بررسی یال غیرمستقیم نیز لازم است. تأیید صرفاً روی ریشه‌ها پاسخ اشتباه می‌سازد.

### C4 — Class model

مدل کلاس‌های `Constraint Solver` در سطح C3. عملیات مرکزی در `ConstraintSolver` قرار دارد.

</div>

![C4   Class model — Package Dependency Resolution](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `ConstraintSolver` | `solve(graph, limits) → SolveResult` |
| `PackageGraph` | `ranges: List`، `domains: Map`، `platform: String` |
| `Limits` | `deadline: Instant`، `maxNodes: Int` |
| `SolveResult` | `status: Enum`، `choices: List`، `reasons: List` |
| `Choice` | `package: String`، `version: String`، `digest: String` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| ConstraintSolver | PackageGraph | uses |
| ConstraintSolver | Limits | uses |
| ConstraintSolver | SolveResult | returns |
| SolveResult | Choice | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Package Dependency Resolution](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `INDEX_SNAPSHOT` | `PK snapshot_id`، `manifest_uri` |
| `PACKAGE_VERSION` | `PK version_id`، `FK snapshot_id`، `name`، `version`، `digest`، `UQ snapshot_id + name + version` |
| `REQUIREMENT` | `PK rule_id`، `FK version_id`، `target`، `range`، `platform` |
| `RESOLUTION` | `PK run_id`، `FK snapshot_id`، `input_hash`، `policy`، `solver_rev`، `platform`، `status`، `reason`، `manifest_uri` |
| `CHOICE` | `PK run_id + name`، `FK run_id`، `FK version_id` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| INDEX_SNAPSHOT | PACKAGE_VERSION | 1 : 0..* |
| PACKAGE_VERSION | REQUIREMENT | 1 : 0..* |
| INDEX_SNAPSHOT | RESOLUTION | 1 : 0..* |
| RESOLUTION | CHOICE | 1 : 0..* |
| PACKAGE_VERSION | CHOICE | 1 : 0..* |

#### قیود داده و مرز سازگاری

بررسی نهایی یکسان بودن snapshot، نام بسته و تأمین تمام یال‌ها پیش از ثبت اتمی انتخاب‌ها انجام می‌شود. زمان اجرا و run_id وارد فایل قفل نمی‌شوند.

### قراردادهای API و یکپارچه‌سازی

- `POST /resolutions {manifest,platform,snapshot,policy} → 202 {runId}`
- `GET /resolutions/{id} → SOLVED / UNSAT / BUDGET_EXCEEDED`
- `GET /resolutions/{id}/lock → 200 یا 409 تا وجود پاسخ معتبر`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | پس از مرگ worker همان snapshot به تلاش بعدی داده می‌شود. اگر دیگر در دسترس نبود، وضعیت SNAPSHOT_UNAVAILABLE بدهید و نسخهٔ تازه را خودکار جایگزین نکنید. |
| امنیت و حریم خصوصی | حل در محیط محدود و بدون اجرای کد بسته انجام شود. کلید کش شامل محدودهٔ مخزن خصوصی و سیاست سازمان است. |
| شاخص‌های پایش | زمان CPU، تعداد عقب‌گردها، نسبت پایان بودجه و نرخ اختلاف فایل قفل را برحسب اندازهٔ گراف ثبت کنید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| A مجاز به ۲ یا ۳ و B محدود به ۲ | در ۱۰۰ اجرای مستقل فقط نسخهٔ ۲ انتخاب شود و فایل‌ها برابر باشند. |
| A فقط ۳ و B فقط ۲ | UNSAT با مسیر هر دو قید و بدون فایل قفل برگردد. |
| ۶۰ درخواست بر ثانیه و یک ورودی پرهزینه | صدک ۹۵ نمونه‌های مرجع زیر ۲ ثانیه و وضعیت ورودی متوقف‌شده BUDGET_EXCEEDED باشد. |

### سؤال دفاع معماری Technical Team Lead

**چرا آخرین نسخهٔ سازگار هر بسته را همان ابتدا قطعی نمی‌کنید؟**

نسخهٔ ۳ در قید محلی A جا می‌شود ولی با B نمی‌خواند. نگه داشتن دامنه و امکان عقب‌گرد، پاسخ معتبر ۲ را حفظ می‌کند.

### سند تصمیم معماری

[ADR-0001 — جست‌وجوی قطعی با انتشار قید، عقب‌گرد و ورودی ثابت](ADR.md)

[تمرین 76](../76-device-ota/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 78](../78-transit-fare-capping/README.md)

</div>
