<div dir="rtl">

# 37 — Stream Processing Platform

**پلتفرم پردازش جریان رویداد** — Event time، checkpoint، replay و اثر نهایی یکتا

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

چند تیم می‌خواهند pipelineهای رویدادی stateful بسازند، join و window اجرا کنند و خروجی قابل بازیابی به دیتابیس یا stream دیگر بنویسند. تکرار و دیررسیدن داده عادی است.

**نیازمندی‌های عملکردی**

- ثبت job، source/sink، schema و نسخه کد و پیکربندی.
- پردازش partitioned با window، watermark، state و checkpoint.
- pause/resume، افزایش parallelism و replay از offset مشخص.
- DLQ همراه دلیل و redrive کنترل‌شده. مانیتورینگ lag و هزینه هر job.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability Control Plane هدف 99.9%. پردازش job مستقر در قطع Control Plane ادامه یابد.
- p99 پردازش event تا sink در steady state کمتر از 5s برای job بدون window انتظار. پنجره event-time زمان جدا دارد.
- پس از خرابی و بازیابی، نتیجه sink طبق semantics اعلام‌شده (idempotent یا transactional) معتبر باشد.
- بار پیک تمرینی 1,500 استعلام کنترل و 500,000 رخداد data plane در ثانیه. اندازه‌گیری ظرفیت این دو مسیر مستقل است.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Stateful Worker`، نمودار Class برای `Window State Engine`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Stream Processing Platform](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Pipeline Owner | Person | Deploys and monitors stream jobs |
| Event Producers | External System | Write source streams |
| Sink Systems | External System | Receive result effects |
| Stream Processing Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Pipeline Owner | Stream Processing Platform | Deploys and restores job |
| 2 | Event Producers | Stream Processing Platform | Publishes stream records |
| 3 | Stream Processing Platform | Sink Systems | Writes result with declared guarantees |

## C2 — Container

</div>

![C2 — Stream Processing Platform](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Job Control API | Spring Boot | Versioned graph and job lifecycle |
| Job Metadata DB | PostgreSQL | Deployments and checkpoint catalog |
| Source Stream | Kafka | Durable partitioned events |
| Job Scheduler | Java Worker | Deploys and adjusts workers |
| Stateful Worker | Java Stream Runtime | Processes state and offsets |
| Checkpoint Store | Object Storage | Durable state snapshots |
| Sink Adapter | Java Worker | Commits idempotent output |

**دلیل انتخاب معماری**

Control Plane job graph و resource quota را ثبت می‌کند. Scheduler workerها را deploy می‌کند. Source Reader offsetها را با checkpoint هماهنگ می‌کند. پردازش partition بر key، state محلی و checkpoint در Object Store دارد. Sink Writer از transaction مربوط به checkpoint یا upsert با کلید business استفاده می‌کند. Watermark محدوده lateness را تعیین می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Pipeline Owner | Job Control API | Job operations / HTTPS |
| 2 | Job Control API | Job Metadata DB | Persists deployment / SQL |
| 3 | Job Scheduler | Job Metadata DB | Claims job / SQL |
| 4 | Job Scheduler | Stateful Worker | Controls workers / gRPC |
| 5 | Event Producers | Source Stream | Produces / Kafka |
| 6 | Source Stream | Stateful Worker | Consumes / Kafka |
| 7 | Stateful Worker | Checkpoint Store | Saves state / HTTPS |
| 8 | Stateful Worker | Job Metadata DB | Commits checkpoint catalog / SQL |
| 9 | Stateful Worker | Sink Adapter | Result records / gRPC |
| 10 | Sink Adapter | Sink Systems | Transactional or idempotent effect / HTTPS |

## C3 — Component

Container انتخاب‌شده `Stateful Worker`.

</div>

![C3 — Stream Processing Platform](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Source Reader | Kafka Client | Reads and tracks offset |
| Operator Runner | Java | Processes graph operators |
| Window State Engine | Java | Event-time windows and watermark |
| Checkpoint Coordinator | Java | Coordinates state/offset barrier |
| State Backend | Java / Object SDK | Snapshots state |
| Result Emitter | gRPC Client | Emits result with key |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Source Stream | Source Reader | Consumes |
| 2 | Source Reader | Operator Runner | Passes records |
| 3 | Operator Runner | Window State Engine | Processes event time |
| 4 | Operator Runner | Checkpoint Coordinator | Reports barrier |
| 5 | Checkpoint Coordinator | State Backend | Saves consistent state |
| 6 | State Backend | Checkpoint Store | HTTPS |
| 7 | Checkpoint Coordinator | Job Metadata DB | Commits checkpoint metadata |
| 8 | Operator Runner | Result Emitter | Emits output |
| 9 | Result Emitter | Sink Adapter | gRPC |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Window State Engine`. کلاس `WindowStateEngine` مسئول رفتار اصلی آن است.

</div>

![C4 — Stream Processing Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `WindowStateEngine` | class | Applies event-time policy |
| `EventRecord` | class | Versioned event |
| `WindowState` | class | State per key/window |
| `WindowUpdate` | class | Emit, late or update |

## طراحی دیتابیس — ERD

</div>

![ERD — Stream Processing Platform](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `JOB` | Job definition |
| `DEPLOYMENT` | Running generation |
| `CHECKPOINT` | Committed snapshot |
| `SINK_COMMIT` | Sink commit metadata |

**قیدهای مهم داده**

checkpoint شامل offset و snapshot consistent است. sink effect فقط در محدوده قرارداد idempotent/transactional تضمین می‌شود. نسل deployment و commit_ref از اعمال دوباره غیرمجاز جلوگیری می‌کنند.

**API پیشنهادی**

`POST /jobs`، `POST /jobs/{id}:deploy`، `POST /jobs/{id}:savepoint`، `POST /jobs/{id}:restore`، `GET /jobs/{id}/metrics`.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر sink غیرتراکنشی پیش از checkpoint اثر گذاشت، replay می‌تواند duplicate تولید کند. sink باید کلید یکتا یا سازوکار reconciliation داشته باشد. داده دیررس به window اصلاحی یا DLQ طبق قرارداد ارسال شود. restart از checkpoint کامل انجام شود. |
| Security / Privacy | service identity per job، credential کوتاه‌عمر source/sink، ACL topic و quota پردازش. جداسازی داده و state بین tenantها. |
| Observability / Testing | source lag، watermark lag، checkpoint duration/failure، backpressure و sink duplicate. تست kill worker وسط checkpoint، rescale و skew کلید. |
| Scalability / Trade-off | checkpoint کوتاه RPO پردازشی و replay را کم می‌کند اما I/O بیشتری دارد. فاصله checkpoint براساس اندازه state و سرعت recovery تنظیم شود. |

## سؤال تکمیلی Technical Team Lead

آیا تضمین exactly-once موتور برای API خارجی بدون idempotency کافی است؟

**پاسخ پیشنهادی**

خیر. checkpoint داخلی نمی‌تواند اثر بیرونی تکرارناپذیر را اتمیک کند. باید idempotency business، sink تراکنشی یا reconcile اثر بیرونی طراحی شود.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم platform template و semantics sink را مستند کند. تیم job مالک schema، lateness و invariant خروجی باشد. rollout با replay shadow و مقایسه خروجی قبل از تعویض.

[بازگشت به فهرست](../../README.md)

</div>
