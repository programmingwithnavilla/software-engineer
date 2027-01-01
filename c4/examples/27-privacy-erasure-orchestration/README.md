<div dir="rtl">

# 27 — Privacy Erasure Orchestration

**هماهنگ‌سازی حذف داده شخصی** — Data inventory، حذف توزیع‌شده و اثبات تکمیل

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

کاربر مجاز درخواست حذف داده شخصی می‌دهد. سامانه باید داده مربوط را در چند سرویس پیدا و طبق سیاست تمرینی حذف یا محدود کند، وضعیت قابل پیگیری و شواهد نتیجه داشته باشد.

**نیازمندی‌های عملکردی**

- ایجاد درخواست، بررسی مالکیت و شناسایی subject identifiers.
- تعیین پوشش سرویس‌ها و نسخه policy شامل موارد استثنا و نگهداری مجاز.
- ارسال فرمان حذف idempotent، پیگیری نتیجه و مدیریت موارد دستی.
- ثبت نتیجه، گزارش موارد اجرا نشده و جلوگیری از بازورود ناخواسته داده.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability API درخواست 99.9%. p95 پذیرش زیر 400ms.
- p95 رسیدن فرمان به سرویس‌ها زیر 10min. تکمیل هدف تمرینی 7 روز در موارد قابل خودکارسازی.
- در صورت پاسخ نامعلوم سرویس، درخواست complete نشود.
- بار پیک تمرینی 1,200 Read/s برای وضعیت درخواست و گزارش عملیات و 300 Write/s برای رخداد workflow شامل acknowledgment هر سرویس.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Erasure Planner`، نمودار Class برای `Erasure Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Privacy Erasure Orchestration](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Data Subject | Person | Requests erasure and tracks status |
| Privacy Operator | Person | Reviews exceptions |
| Data Owner Services | External System | Execute erasure tasks |
| Privacy Erasure Orchestration | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Data Subject | Privacy Erasure Orchestration | Submits verified request |
| 2 | Privacy Operator | Privacy Erasure Orchestration | Reviews policy exceptions |
| 3 | Privacy Erasure Orchestration | Data Owner Services | Dispatches deletion tasks |
| 4 | Data Owner Services | Privacy Erasure Orchestration | Returns proof and state |

## C2 — Container

</div>

![C2 — Privacy Erasure Orchestration](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Privacy API | Spring Boot | Verifies and accepts requests |
| Erasure Planner | Java Worker | Resolves datasets and policies |
| Task Dispatcher | Java Worker | Dispatches and reconciles work |
| Privacy DB | PostgreSQL | Requests, inventory, proofs |
| Task Queue | Kafka | Per service commands |
| Result API | Spring Boot | Accepts evidence of completion |

**دلیل انتخاب معماری**

API پس از تأیید هویت، workflow را ثبت می‌کند. Planner از inventory و policy نسخه‌دار فهرست مقصد می‌سازد. Command Dispatcher taskهای پایدار را به سرویس‌های مالک داده می‌دهد. هر سرویس نتیجه و شواهد حداقلی را ثبت می‌کند. Coordinator فقط با تکمیل همه taskهای الزامی و ثبت exception تأییدشده وضعیت را نهایی می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Data Subject | Privacy API | Requests / HTTPS |
| 2 | Privacy Operator | Privacy API | Exception review / HTTPS |
| 3 | Privacy API | Privacy DB | Commits verified request / SQL |
| 4 | Erasure Planner | Privacy DB | Reads inventory and creates tasks / SQL |
| 5 | Privacy DB | Task Queue | Publishes tasks / CDC |
| 6 | Task Queue | Task Dispatcher | Consumes / Kafka |
| 7 | Task Dispatcher | Data Owner Services | Erase task / HTTPS |
| 8 | Data Owner Services | Result API | Task result / HTTPS |
| 9 | Result API | Privacy DB | Records proof / SQL |
| 10 | Task Dispatcher | Privacy DB | Tracks attempts / SQL |

## C3 — Component

Container انتخاب‌شده `Erasure Planner`.

</div>

![C3 — Privacy Erasure Orchestration](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Request Poller | Java | Claims verified request |
| Planning Service | Java | Builds task plan |
| Inventory Resolver | Java | Finds required data owners |
| Erasure Policy | Java | Applies exceptions with reasons |
| Task Repository | Java / JDBC | Commits immutable plan |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Request Poller | Privacy DB | Claims pending request / SQL |
| 2 | Request Poller | Planning Service | Plans |
| 3 | Planning Service | Inventory Resolver | Resolves datasets |
| 4 | Inventory Resolver | Privacy DB | Reads inventory / SQL |
| 5 | Planning Service | Erasure Policy | Evaluates scope |
| 6 | Planning Service | Task Repository | Writes tasks and snapshot |
| 7 | Task Repository | Privacy DB | SQL |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Erasure Policy`. کلاس `ErasurePolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Privacy Erasure Orchestration](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ErasurePolicy` | class | Determines allowed action |
| `Dataset` | class | Inventory item |
| `VerifiedRequest` | class | Verified subject scope |
| `ErasureDecision` | class | Recordable action |

## طراحی دیتابیس — ERD

</div>

![ERD — Privacy Erasure Orchestration](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `ERASURE_REQUEST` | Request aggregate |
| `DATA_INVENTORY` | Service coverage |
| `SERVICE_TASK` | Erasure task |
| `TOMBSTONE` | Replay suppression |

**قیدهای مهم داده**

unique روی request_id و dataset_id اعمال شود. complete فقط بعد از نتیجه همه taskهای الزامی و استثنای تأییدشده مجاز است. Tombstone باید هنگام restore/replay اعمال شود.

**API پیشنهادی**

`POST /privacy/requests (Idempotency-Key)`، `GET /privacy/requests/{id}`، `POST /internal/erasure-tasks/{id}/results`. API داخلی با service identity و attempt token.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | فرمان حذف تکراری باید نتیجه پایدار بدهد. Restore backup قبل از بازگشایی سرویس، tombstoneهای معتبر را اعمال کند. task ناموفق با backoff، deadline و escalation انسانی مدیریت شود. |
| Security / Privacy | اثبات مالکیت قبل از حذف، محدودیت عملیات سرویس‌ها، audit دسترسی و نگهداری حداقل شناسه در شواهد. سیاست حذف backup و استثنا با مالک داده توافق شود. |
| Observability / Testing | oldest request، task coverage، درصد exception و restore replay gap. تست سرویس آفلاین، شناسه‌های alias و بازیابی backup قدیمی. |
| Scalability / Trade-off | فرمان‌های مالک‌محور دانش داده را در سرویس صاحب آن نگه می‌دارند. inventory ناقص ریسک فراموش شدن مقصد را بالا می‌برد. |

## سؤال تکمیلی Technical Team Lead

اگر بعد از حذف، event قدیمی دوباره داده کاربر را ایجاد کند چه کنیم؟

**پاسخ پیشنهادی**

مصرف‌کننده replay باید tombstone/version معتبر را بررسی کند و ایجاد را منع کند. در restore یا migration، اعمال tombstone بخشی از gate بازگشایی است.

**برنامه اجرا و مسئولیت تیم‌ها**

مالک و قرارداد حذف هر dataset تعیین شود. قبل از فعال‌سازی، dry-run پوشش و زمان پاسخ سرویس‌ها با داده آزمایشی.

[بازگشت به فهرست](../../README.md)

</div>
