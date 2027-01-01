<div dir="rtl">

# 56 — ML Training and Evaluation Platform

**پلتفرم آموزش و ارزیابی مدل ML** — Reproducibility, evaluation gates, GPU scheduling

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

تیم‌های ML باید داده آموزشی نسخه‌دار، اجرای GPU و نتایج ارزیابی را مدیریت کنند و تنها مدل تأییدشده را برای deployment معرفی کنند.

### مرز سامانه

طراحی الگوریتم یادگیری و تصمیم انتخاب کسب‌وکار model owner خارج از orchestration است.

### نیازمندی‌های عملکردی

- ثبت training run با data/code/config digest
- تخصیص resource و checkpoint اجرای GPU
- محاسبه معیارهای evaluation روی split ثابت و ثبت گزارش
- تأیید model candidate، ثبت lineage و انتقال به registry

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 1,000 training runs/day و 4,000 GPU slot هم‌زمان. checkpoint متوسط 5 GB هر 10min برای 1,000 run هم‌زمان حدود 8.33 GB/s. |
| SLO | p95 پذیرش job زیر 400ms. p95 شروع job با quota و resource آزاد زیر 60s. مدل بدون evaluation pass منتشر نشود. |
| Core Invariant | model candidate به run، dataset snapshot، code digest و evaluation report ثابت ارجاع دهد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Evaluation Worker`، C4 برای `Release Gate`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — ML Training and Evaluation Platform](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| ML Engineer | Person | Submits versioned experiment |
| Dataset Catalog | External System | Provides pinned dataset snapshot |
| Model Registry | External System | Receives approved model |
| ML Training and Evaluation Platform | Software System | Reproducibility, evaluation gates, GPU scheduling |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | ML Engineer | ML Training and Evaluation Platform | Submits and reviews run |
| 2 | ML Training and Evaluation Platform | Dataset Catalog | Reads training snapshot |
| 3 | ML Training and Evaluation Platform | Model Registry | Registers approved model |

### C2 — Container Diagram

</div>

![C2 — ML Training and Evaluation Platform](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Training API | Python Service | Experiment metadata and approvals |
| Run DB | PostgreSQL | Runs attempts and evaluation |
| GPU Scheduler | Go Service | Allocates fenced GPU task |
| Training Worker | Python Worker | Runs pinned training code |
| Experiment Object Store | Object Storage | Checkpoints and artifacts |
| Evaluation Worker | Python Worker | Evaluates and approves candidate |

#### تصمیم و مسیر طراحی

- داده، کد و config قبل از اجرا با digest ثابت شوند.
- checkpoint دوره‌ای و fenced attempt از overwrite جلوگیری کند.
- evaluation مستقل با split ثابت و معیارهای baseline ثبت شود. فقط gate مصوب candidate را publish کند.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | ML Engineer | Training API | Run submission / HTTPS |
| 2 | Training API | Run DB | Commits run / SQL |
| 3 | GPU Scheduler | Run DB | Claims work / SQL |
| 4 | GPU Scheduler | Training Worker | Assigns resource / gRPC |
| 5 | Training Worker | Dataset Catalog | Reads snapshot / HTTPS |
| 6 | Training Worker | Experiment Object Store | Persists checkpoints / HTTPS |
| 7 | Training Worker | Run DB | Records outcome / SQL |
| 8 | Evaluation Worker | Run DB | Claims candidate / SQL |
| 9 | Evaluation Worker | Experiment Object Store | Loads model / HTTPS |
| 10 | Evaluation Worker | Dataset Catalog | Reads evaluation split / HTTPS |
| 11 | Evaluation Worker | Model Registry | Registers approved candidate / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Evaluation Worker`.

</div>

![C3 — ML Training and Evaluation Platform](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Evaluation Claimer | Python | Claims candidate |
| Artifact Loader | Python | Loads digest model and test split |
| Metric Evaluator | Python | Computes versioned metrics |
| Release Gate | Python | Checks threshold and regression |
| Evaluation Repository | Python / SQL | Commits report and decision |
| Registry Publisher | HTTP Client | Registers approved artifact |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Evaluation Claimer | Evaluation Repository | Claims candidate |
| 2 | Evaluation Claimer | Artifact Loader | Loads inputs |
| 3 | Artifact Loader | Experiment Object Store | HTTPS |
| 4 | Artifact Loader | Dataset Catalog | HTTPS |
| 5 | Evaluation Claimer | Metric Evaluator | Evaluates |
| 6 | Metric Evaluator | Release Gate | Reports metrics |
| 7 | Release Gate | Evaluation Repository | Persists decision |
| 8 | Release Gate | Registry Publisher | Publishes approved candidate |
| 9 | Registry Publisher | Model Registry | HTTPS |
| 10 | Evaluation Repository | Run DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Release Gate`. نوع `ReleaseGate` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — ML Training and Evaluation Platform](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ReleaseGate` | class | Checks quality and regressions |
| `EvaluationMetrics` | class | Evidence |
| `GatePolicy` | class | Release criteria |
| `GateDecision` | class | Gate decision |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `ReleaseGate` | `EvaluationMetrics` | checks |
| `ReleaseGate` | `GatePolicy` | applies |
| `ReleaseGate` | `GateDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — ML Training and Evaluation Platform](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `TRAINING_RUN` | `PK id`, `dataset_digest`, `code_digest`, `config_digest`, `state` | Experiment |
| `RUN_ATTEMPT` | `PK id`, `FK run_id`, `lease_epoch`, `worker_id`, `state` | Execution |
| `CHECKPOINT` | `PK id`, `FK attempt_id`, `step`, `object_uri`, `digest` | Recovery data |
| `MODEL_CANDIDATE` | `PK id`, `FK run_id`, `model_digest`, `state` | Candidate |
| `EVALUATION_REPORT` | `PK id`, `FK candidate_id`, `split_digest`, `policy_version`, `metrics_ref`, `verdict` | Gate evidence |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `TRAINING_RUN` | `RUN_ATTEMPT` | 1 : 0..* |
| `RUN_ATTEMPT` | `CHECKPOINT` | 1 : 0..* |
| `TRAINING_RUN` | `MODEL_CANDIDATE` | 1 : 0..* |
| `MODEL_CANDIDATE` | `EVALUATION_REPORT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

checkpoint به attempt epoch مرتبط است. run immutable params و candidate digest. evaluation split از train جدا و pinned باشد.

### قراردادهای API و Integration

`POST /training-runs`، `POST /training-runs/{id}:cancel`، `GET /training-runs/{id}`، `POST /models/{id}:approve`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | Worker GPU crash می‌کند. run checkpoint معتبر قبلی و config digest را resume می‌کند، attempt epoch افزایشی و artifact ناقص quarantine می‌شود. |
| Security / Privacy | sandbox training، ACL dataset، credential موقت GPU job، عدم export raw sensitive training data. |
| SLIs & Monitoring | GPU utilization، queue starvation، checkpoint throughput، reproducibility mismatch و gate failure mix. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| run replay | lineage و config یکسان قابل بازیابی باشد. |
| worker kill | restart از checkpoint معتبر و attempt تازه باشد. |
| quality regression | مدل دارای افت بیش از threshold به registry approved منتقل نشود. |

### سؤال دفاع معماری Technical Team Lead

آیا training loss پایین برای تأیید مدل کافی است؟

**پاسخ پیشنهادی**

خیر. gate باید معیارهای dataset مستقل، regression، هزینه و محدودیت کاربرد انتخاب‌شده را ارزیابی کند.

### Architecture Decision Record

**تصمیم محوری** — Reproducible training runs with independent evaluation gate

قابلیت بازتولید مدل و کاهش انتشار regression.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
