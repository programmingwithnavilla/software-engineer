<div dir="rtl">

# 47 — Data Quality Gate Platform

**پلتفرم کنترل کیفیت داده** — Data contracts, quarantine, quality gates

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

خطوط داده سازمان قبل از انتشار dataset باید completeness، uniqueness و قواعد کسب‌وکار را بسنجند. خروجی نامعتبر نباید به مصرف‌کننده اعلام شود.

### مرز سامانه

خود pipeline transformation و اصلاح دستی داده خام بر عهده Data Producer است.

### نیازمندی‌های عملکردی

- ثبت dataset contract نسخه‌دار و قواعد validation
- اجرای rule روی snapshot مشخص با sample/full scan
- طبقه‌بندی PASS/WARN/QUARANTINE و انتشار نتایج
- بازپردازش پس از اصلاح و audit waiver

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 5,000 dataset runs/day، پیک 100 run/min. ورودی روزانه 40 TB و validation موازی target 5 GB/s. |
| SLO | p95 پذیرش run زیر 300ms. کیفیت داده قبل از publish gate بررسی شود. p95 گزارش validation نمونه تا 2 GB زیر 5min در ظرفیت فرضی. |
| Core Invariant | هیچ manifest مصرف‌پذیر به snapshot قرنطینه‌شده اشاره نکند. waiver تأییدشده نسخه‌دار باشد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Validation Worker`، C4 برای `Quality Gate`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Data Quality Gate Platform](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Data Producer | External System | Submits dataset snapshots |
| Data Steward | Person | Defines rules and waivers |
| Downstream Consumer | External System | Reads approved snapshot |
| Data Quality Gate Platform | Software System | Data contracts, quarantine, quality gates |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Data Producer | Data Quality Gate Platform | Submits snapshot for validation |
| 2 | Data Steward | Data Quality Gate Platform | Manages contracts |
| 3 | Data Quality Gate Platform | Downstream Consumer | Publishes approved manifest |

### C2 — Container Diagram

</div>

![C2 — Data Quality Gate Platform](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Quality API | Spring Boot | Accepts contracts and runs |
| Quality DB | PostgreSQL | Versioned rules and outcomes |
| Validation Queue | Kafka | Partitioned validation tasks |
| Validation Worker | Spark Worker | Evaluates quality rules |
| Dataset Store | Object Storage | Input and report snapshots |
| Manifest Publisher | Java Worker | Releases accepted datasets |

#### تصمیم و مسیر طراحی

- snapshot را با hash و contract pin کنید.
- ruleهای hard و warn جدا تعریف شوند. hard failure انتشار را مسدود کند.
- waiver محدود قبل از publish بازبینی شود و manifest فقط به run پذیرفته ارجاع دهد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Data Producer | Quality API | Submit snapshot / HTTPS |
| 2 | Data Steward | Quality API | Manage contract and waiver / HTTPS |
| 3 | Quality API | Quality DB | Commits run / SQL |
| 4 | Quality DB | Validation Queue | Outbox / CDC |
| 5 | Validation Queue | Validation Worker | Claims rule tasks / Kafka |
| 6 | Validation Worker | Dataset Store | Reads input writes report / HTTPS |
| 7 | Validation Worker | Quality DB | Stores results / SQL |
| 8 | Manifest Publisher | Quality DB | Claims approved result / SQL |
| 9 | Manifest Publisher | Downstream Consumer | Publishes manifest / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Validation Worker`.

</div>

![C3 — Data Quality Gate Platform](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Run Consumer | JVM | Loads rule tasks |
| Snapshot Reader | Spark | Reads pinned input |
| Rule Executor | Spark | Evaluates each metric |
| Quality Gate | JVM | Computes publish verdict |
| Result Repository | JVM / JDBC | Commits rule and run state |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Validation Queue | Run Consumer | Kafka |
| 2 | Run Consumer | Snapshot Reader | Loads snapshot |
| 3 | Snapshot Reader | Dataset Store | HTTPS |
| 4 | Run Consumer | Rule Executor | Runs checks |
| 5 | Rule Executor | Quality Gate | Reports metrics |
| 6 | Quality Gate | Result Repository | Commits verdict |
| 7 | Rule Executor | Result Repository | Stores rule results |
| 8 | Result Repository | Quality DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Quality Gate`. نوع `QualityGate` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Data Quality Gate Platform](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `QualityGate` | class | Combines mandatory and optional rules |
| `ContractVersion` | class | Immutable contract |
| `RuleResult` | class | Measured quality |
| `GateDecision` | class | Publication decision |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `QualityGate` | `ContractVersion` | applies |
| `QualityGate` | `RuleResult` | aggregates |
| `QualityGate` | `GateDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Data Quality Gate Platform](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `DATASET_CONTRACT` | `PK id`, `dataset_id`, `version`, `rule_digest` | Contract version |
| `SNAPSHOT` | `PK id`, `dataset_id`, `input_uri`, `content_hash` | Immutable dataset |
| `VALIDATION_RUN` | `PK id`, `FK contract_id`, `FK snapshot_id`, `state`, `report_uri` | Run outcome |
| `RULE_RESULT` | `PK run_id + rule_id`, `FK run_id`, `observed`, `verdict` | Rule evidence |
| `WAIVER` | `PK id`, `FK run_id`, `actor_id`, `scope`, `expires_at` | Approved exception |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `DATASET_CONTRACT` | `VALIDATION_RUN` | 1 : 0..* |
| `SNAPSHOT` | `VALIDATION_RUN` | 1 : 0..* |
| `VALIDATION_RUN` | `RULE_RESULT` | 1 : 0..* |
| `VALIDATION_RUN` | `WAIVER` | 1 : 0..* |

#### قیود داده و مرز سازگاری

unique روی snapshot_id و contract_id برای اجرای استاندارد. publish با run state معتبر و pointer CAS. waiver با محدوده، دلیل و expiry.

### قراردادهای API و Integration

`POST /contracts/{id}/versions`، `POST /validation-runs`، `GET /validation-runs/{id}`، `POST /validation-runs/{id}/waivers`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر validation worker crash کند، run در state ناقص می‌ماند. ruleهای تکمیل‌نشده retry می‌شوند و manifest مصرف‌پذیر صادر نمی‌شود. |
| Security / Privacy | دسترسی dataset و query sandbox، report بدون داده حساس خام، تأیید مستقل waiver. |
| SLIs & Monitoring | quarantine rate، rule failure distribution، scan bytes، oldest pending run و publish lag. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| missing mandatory field | hard failure هیچ manifest فعال ایجاد نکند. |
| concurrent waiver | waiver خارج از scope مجوز انتشار ندهد. |
| capacity | 40 TB/day در throughput هدف پردازش شود. |

### سؤال دفاع معماری Technical Team Lead

آیا sample 1% برای شرط یکتایی تمام کلیدها کافی است؟

**پاسخ پیشنهادی**

خیر. شرط global uniqueness به بررسی کامل یا index/validation افزایشی با تضمین پوشش نیاز دارد.

### Architecture Decision Record

**تصمیم محوری** — Versioned snapshot validation as publication gate

انتشار قابل اعتماد و بازتولید دلیل تصمیم.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
