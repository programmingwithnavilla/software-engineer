<div dir="rtl">

# 80 — Dataset Annotation Consensus

**برچسب‌گذاری چندداوری و کنترل کیفیت داده** — Blind review · Consensus · Adjudication

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

برای آموزش دسته‌بند تصاویر کالا، هر تصویر به سه داور مستقل می‌رسد. یکی برچسب را دوباره ارسال می‌کند و هم‌زمان نسخهٔ راهنمای برچسب‌گذاری تغییر می‌کند. چگونه یک مجموعهٔ آموزشی قابل دفاع منتشر می‌کنید؟

**مرز سامانه** — انتخاب برچسب از فهرست بسته است. آموزش مدل، پرداخت داور و تولید داده خارج از محدوده‌اند.

### نیازمندی‌های عملکردی

- تخصیص کور به سه داور متفاوت
- ثبت رأی با راهنمای ثابت
- ارجاع اختلاف یا نمونهٔ کنترل به داور ارشد
- انتشار نسخهٔ تغییرناپذیر با شواهد

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | روزانه ۱۲۰ هزار تصویر و سه رأی برای هر تصویر، ۳۶۰ هزار رأی است. اگر ۸٪ نیازمند ارجاع باشند، برای ۹۶۰۰ مورد با زمان ۴۵ ثانیه، ۱۲۰ نفرساعت بررسی روزانه لازم است. |
| هدف خدمت (SLO) | در پیک ۲۰۰ رأی بر ثانیه، صدک ۹۹ ثبت رأی زیر ۴۰۰ ms و صدک ۹۵ زمان تعیین مسیر پس از رأی سوم زیر ۲ ثانیه باشد. |
| شرط صحت | هر داور در هر دور فقط یک رأی دارد. خروجی یک تصویر از یک نسخهٔ راهنما و یک تصمیم نهایی دارای شواهد حاصل می‌شود. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Consensus Service` شوید و در C4 ساختار `Consensus Policy` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — اکثریت کور با کنترل نمونه‌ای و داوری مستقل

اگر فقط پرونده‌های دارای اختلاف را بازبینی کنیم، خطاهای مشترک سه داور دیده نمی‌شوند. انتخاب نمونهٔ کنترل پیش از مشاهدهٔ رأی‌ها و جدا کردن آن از صف اختلاف، امکان برآورد کیفیت اکثریت را فراهم می‌کند.

### C1 — System context

</div>

![C1   System context — Dataset Annotation Consensus](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Annotator | Person | Labels assigned images |
| Senior Reviewer | Person | Adjudicates disputed labels |
| Training Catalog | External system | Accepts frozen datasets |
| Dataset Annotation Consensus | Software system | Blind review · Consensus · Adjudication |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Annotator | Dataset Annotation Consensus | Submits independent votes |
| 2 | Senior Reviewer | Dataset Annotation Consensus | Resolves escalations |
| 3 | Dataset Annotation Consensus | Training Catalog | Publishes dataset versions |

### C2 — Containers

</div>

![C2   Containers — Dataset Annotation Consensus](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Review Workspace | Web app | Displays blind assignments |
| Consensus Service | Kotlin | Assigns and resolves rounds |
| Evidence Store | PostgreSQL | Stores ballots and decisions |
| Image Store | Object storage | Serves scoped image links |
| Dataset Exporter | Python | Builds release manifests |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Annotator | Review Workspace | Label / HTTPS |
| 2 | Senior Reviewer | Review Workspace | Adjudicate / HTTPS |
| 3 | Review Workspace | Consensus Service | Submit vote / HTTPS |
| 4 | Review Workspace | Image Store | Read image / HTTPS |
| 5 | Consensus Service | Evidence Store | Record evidence / SQL |
| 6 | Dataset Exporter | Evidence Store | Read final labels / SQL |
| 7 | Dataset Exporter | Training Catalog | Publish / HTTPS |

#### مسیر اجرای درخواست

1. سه جایگاه را به افراد متفاوت بدهید. تا زمان ثبت رأی، تصمیم دیگران را پنهان کنید. نسخهٔ راهنما در آغاز دور ثابت می‌ماند.
2. با سه رأی کامل و حداقل دو رأی یکسان، برچسب اکثریت پذیرفته می‌شود. سه برچسب متفاوت یا نمونهٔ انتخابی کنترل کیفیت به بازبینی مستقل می‌رود.
3. داور ارشد نباید عضو رأی‌دهندگان همان دور باشد. پس از تصمیم، صادرکننده فقط موارد نهایی هم‌نسخه را با شناسهٔ شواهد و digest تصویر در فهرست انتشار قرار می‌دهد.

### C3 — Components

نمای داخلی `Consensus Service` در سطح C2.

</div>

![C3   Components — Dataset Annotation Consensus](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Assignment Handler | Checks role and ownership |
| Ballot Handler | Checks round and rubric |
| Consensus Policy | Counts distinct valid votes |
| Round Repository | Locks rounds and records evidence |
| Adjudication Handler | Checks independent reviewer |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Review Workspace | Assignment Handler | Claim / HTTPS |
| 2 | Review Workspace | Ballot Handler | Vote / HTTPS |
| 3 | Review Workspace | Adjudication Handler | Resolve / HTTPS |
| 4 | Assignment Handler | Round Repository | Reserve slot |
| 5 | Ballot Handler | Consensus Policy | Valid ballot |
| 6 | Consensus Policy | Round Repository | Evaluate under lock |
| 7 | Adjudication Handler | Round Repository | Finalize review |
| 8 | Round Repository | Evidence Store | Transaction / SQL |

#### نمونهٔ گام‌به‌گام

برای تصویر ۴۲، سه رأی به ترتیب «کفش»، «کیف»، «کفش» رسیده است. اگر پرچم کنترل از قبل فعال باشد، با وجود اکثریت، خروجی تا نظر داور ارشد منتشر نمی‌شود. شناسهٔ دور و دلیل تغییر برچسب در شواهد باقی می‌ماند.

### C4 — Class model

مدل کلاس‌های `Consensus Policy` در سطح C3. عملیات مرکزی در `ConsensusPolicy` قرار دارد.

</div>

![C4   Class model — Dataset Annotation Consensus](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `ConsensusPolicy` | `decide(ballots, rubric) → Verdict` |
| `BallotSet` | `round: UUID`، `votes: Map` |
| `Rubric` | `revision: Int`، `allowed: Set`، `audit: Bool` |
| `Verdict` | `state: Enum`، `label: String`، `evidence: List` |
| `VoteRef` | `ballot: UUID`، `revision: Int` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| ConsensusPolicy | BallotSet | uses |
| ConsensusPolicy | Rubric | uses |
| ConsensusPolicy | Verdict | returns |
| Verdict | VoteRef | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Dataset Annotation Consensus](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `ITEM` | `PK item_id`، `image_digest` |
| `RUBRIC` | `PK rubric_id`، `labels`، `version` |
| `ROUND` | `PK round_id`، `FK item_id`، `FK rubric_id`، `state`، `audit_flag`، `revision` |
| `BALLOT` | `PK round_id + voter_id`، `FK round_id`، `slot`، `label`، `submitted_at`، `UQ round_id + slot` |
| `DECISION` | `PK FK round_id`، `label`، `reviewer_id`، `reason`، `evidence_ids` |
| `RELEASE` | `PK release_id`، `FK rubric_id`، `manifest_uri`، `state` |
| `RELEASE_ITEM` | `PK release_id + item_id`، `FK item_id`، `FK round_id`، `FK release_id` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| ITEM | ROUND | 1 : 0..* |
| RUBRIC | ROUND | 1 : 0..* |
| ROUND | BALLOT | 1 : 0..3 |
| ROUND | DECISION | 1 : 0..1 |
| RUBRIC | RELEASE | 1 : 0..* |
| ITEM | RELEASE_ITEM | 1 : 0..* |
| DECISION | RELEASE_ITEM | 1 : 0..* |
| RELEASE | RELEASE_ITEM | 1 : 0..* |

#### قیود داده و مرز سازگاری

جایگاه‌های ۱ تا ۳ با رأی خالی رزرو می‌شوند. زیر قفل دور فقط یک بار می‌توان مقدار را ثبت کرد. درج در RELEASE_ITEM مستلزم وجود DECISION برای همان دور و تطبیق زوج (round_id, item_id) با ROUND است. در هر انتشار فقط یک راهنمای ثابت مجاز است.

### قراردادهای API و یکپارچه‌سازی

- `POST /rounds/{id}/claim → {slot,rubric,imageUrl}`
- `PUT /rounds/{id}/votes/me {label,rubric} → 200 یا 409 در تغییر رأی`
- `POST /rounds/{id}/adjudicate {label,reason,revision} → 201 یا 403 برای داور نامجاز یا 409 برای نسخهٔ قدیمی`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | اگر پاسخ رأی سوم گم شد، تکرار همان مقدار نتیجهٔ ذخیره‌شده را می‌گیرد. تغییر راهنما دور جدید می‌سازد. انتشار ناقص با همان شناسه و فهرست ثابت از سر گرفته می‌شود. |
| امنیت و حریم خصوصی | لینک تصویر کوتاه‌عمر و محدود به مأموریت است. داور به شناسهٔ همکاران دسترسی ندارد. صادرکننده فقط شناسهٔ شواهد را به کاتالوگ می‌دهد. |
| شاخص‌های پایش | توافق داوران، نرخ نقض اکثریت در نمونهٔ کنترل و سن صف بازبینی را برای هر دسته ثبت کنید. افزایش توافق همراه افت کیفیت نمونهٔ کنترل را جدا بررسی کنید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| رأی‌های A و A و B و ارسال مجدد رأی سوم | برای نمونهٔ عادی دقیقاً یک تصمیم A و سه رأی متمایز باقی بماند. |
| سه رأی متفاوت و تلاش یکی از همان افراد برای داوری نهایی | وضعیت REVIEW حفظ و درخواست با 403 رد شود. |
| تغییر راهنما هنگام ۲۰۰ رأی در ثانیه | صدک ۹۹ ثبت زیر ۴۰۰ ms باشد و هیچ نسخهٔ مخلوطی منتشر نشود. |

### سؤال دفاع معماری Technical Team Lead

**اگر هر سه نفر اشتباه مشابه داشته باشند چه می‌شود؟**

اجماع فقط توافق را نشان می‌دهد. نمونه‌گیری تصادفی از پرونده‌های متفق و مقایسه با برچسب مرجع، خطای مشترک ناشی از ابهام راهنما را آشکار می‌کند.

### سند تصمیم معماری

[ADR-0001 — اکثریت کور با کنترل نمونه‌ای و داوری مستقل](ADR.md)

[تمرین 79](../79-column-lineage/README.md) · [فهرست همه تمرین‌ها](../../README.md)

</div>
