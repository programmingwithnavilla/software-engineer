<div dir="rtl">

# 63 — Insurance Claim Adjudication

**سامانه رسیدگی و ارزیابی خسارت بیمه** — Policy version, evidence, staged decision

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

در سناریوی فرضی بیمه، مشتری خسارت ثبت می‌کند. سیستم وضعیت پوشش، مدارک و قواعد را بررسی و پرونده مبهم را به کارشناس ارجاع می‌دهد. پرداخت نیازمند تصمیم تأییدشده است.

### مرز سامانه

تصمیم‌های حقوقی و ضوابط واقعی بیمه در این تمرین با policy فرضی ارائه شده‌اند.

### نیازمندی‌های عملکردی

- ثبت claim و مدارک با policy reference
- بررسی coverage براساس تاریخ رخداد و policy version
- گردش کار بررسی انسانی و decision reason
- صدور دستور پرداخت یا رد و امکان appeal

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 100,000 claim/day، پیک 1,500 claim update/s و 4,000 status query/s. |
| SLO | p95 پذیرش claim زیر 350ms. p95 شروع بررسی خودکار زیر 30s. زمان review انسانی جدا سنجیده شود. |
| Core Invariant | پرداخت بدون تصمیم approved و amount/version معتبر ایجاد نشود. دلیل تصمیم به evidence و policy version وابسته است. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Adjudication Worker`، C4 برای `Coverage Decision Engine`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Insurance Claim Adjudication](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Policyholder | Person | Submits claim and evidence |
| Claims Adjuster | Person | Reviews exception and approves |
| Policy Administration | External System | Supplies historical coverage |
| Payment Service | External System | Pays approved claims |
| Insurance Claim Adjudication | Software System | Policy version, evidence, staged decision |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Policyholder | Insurance Claim Adjudication | Submits and tracks claim |
| 2 | Claims Adjuster | Insurance Claim Adjudication | Reviews and decides |
| 3 | Insurance Claim Adjudication | Policy Administration | Checks historical policy |
| 4 | Insurance Claim Adjudication | Payment Service | Requests approved payout |

### C2 — Container Diagram

</div>

![C2 — Insurance Claim Adjudication](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Claim API | Spring Boot | Case and evidence operations |
| Claim DB | PostgreSQL | Case decisions and payout intents |
| Evidence Store | Object Storage | Versioned evidence |
| Adjudication Worker | Java Worker | Evaluates coverage and review |
| Claim Payment Adapter | Java Worker | Reconciles payout |

#### تصمیم و مسیر طراحی

- coverage snapshot براساس تاریخ رخداد و version ثبت شود.
- نتیجه deny/approve/review با دلیل و evidence digest ذخیره شود. موارد نامطمئن به کارشناس برود.
- payout فقط از تصمیم معتبر با operation ID صادر و نتیجه نامعلوم استعلام شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Policyholder | Claim API | Claim and upload / HTTPS |
| 2 | Claims Adjuster | Claim API | Review / HTTPS |
| 3 | Claim API | Claim DB | Commits case / SQL |
| 4 | Claim API | Evidence Store | Stores evidence / HTTPS |
| 5 | Adjudication Worker | Claim DB | Claims case and records decision / SQL |
| 6 | Adjudication Worker | Policy Administration | Loads policy snapshot / HTTPS |
| 7 | Adjudication Worker | Evidence Store | Reads approved evidence / HTTPS |
| 8 | Claim Payment Adapter | Claim DB | Claims approved payout / SQL |
| 9 | Claim Payment Adapter | Payment Service | Payout and query / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Adjudication Worker`.

</div>

![C3 — Insurance Claim Adjudication](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Case Claimer | Java | Claims pending claim |
| Policy Adapter | HTTP Client | Loads coverage at event date |
| Evidence Loader | Java / S3 SDK | Loads pinned proof |
| Coverage Decision Engine | Java | Evaluates coverage rules |
| Claim Repository | Java / JDBC | Persists decision and review |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Case Claimer | Claim Repository | Claims case |
| 2 | Case Claimer | Policy Adapter | Loads policy |
| 3 | Policy Adapter | Policy Administration | HTTPS |
| 4 | Case Claimer | Evidence Loader | Loads proof |
| 5 | Evidence Loader | Evidence Store | HTTPS |
| 6 | Case Claimer | Coverage Decision Engine | Evaluates claim |
| 7 | Coverage Decision Engine | Claim Repository | Commits decision or review |
| 8 | Claim Repository | Claim DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Coverage Decision Engine`. نوع `CoverageDecisionEngine` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Insurance Claim Adjudication](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CoverageDecisionEngine` | class | Evaluates pinned policy |
| `ClaimFacts` | class | Claim facts |
| `CoverageSnapshot` | class | Historical coverage |
| `ClaimDecision` | class | Reasoned outcome |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `CoverageDecisionEngine` | `ClaimFacts` | checks |
| `CoverageDecisionEngine` | `CoverageSnapshot` | applies |
| `CoverageDecisionEngine` | `ClaimDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Insurance Claim Adjudication](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `CLAIM` | `PK id`, `policy_ref`, `claimant_id`, `event_date`, `state`, `version` | Claim lifecycle |
| `EVIDENCE` | `PK id`, `FK claim_id`, `version`, `object_uri`, `digest` | Evidence history |
| `COVERAGE_DECISION` | `PK id`, `FK claim_id`, `policy_version`, `evidence_hash`, `allowed_minor`, `verdict` | Decision |
| `PAYOUT_INTENT` | `PK operation_id`, `FK decision_id`, `state`, `external_ref` | Financial effect |
| `APPEAL` | `PK id`, `FK decision_id`, `state`, `reason` | Appeal case |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `CLAIM` | `EVIDENCE` | 1 : 0..* |
| `CLAIM` | `COVERAGE_DECISION` | 1 : 0..* |
| `COVERAGE_DECISION` | `PAYOUT_INTENT` | 1 : 0..* |
| `COVERAGE_DECISION` | `APPEAL` | 1 : 0..* |

#### قیود داده و مرز سازگاری

مبلغ واحد خرد و currency. unique payout operation per approved decision/leg. evidence و coverage version immutable. review با CAS claim.

### قراردادهای API و Integration

`POST /claims`، `POST /claims/{id}/evidence`، `POST /claims/{id}/decisions` با If-Match، `GET /claims/{id}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر payout provider timeout کند، پرونده approved باقی می‌ماند اما payout unknown ثبت می‌شود و همان operation استعلام می‌گردد. |
| Security / Privacy | مدارک حساس رمزنگاری و حداقل access، تأیید نقش مستقل، audit تصمیم و پرداخت. |
| SLIs & Monitoring | oldest case، review queue، missing evidence، payout unknown و policy mismatch. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| policy historical | claim با تاریخ قبل از تغییر rate به نسخه درست متصل شود. |
| double approve | payout duplicate ایجاد نشود. |
| provider timeout | state unknown بدون اعلام کاذب موفقیت باقی بماند. |

### سؤال دفاع معماری Technical Team Lead

آیا تصمیم خودکار با مدارک ناقص قابل پرداخت است؟

**پاسخ پیشنهادی**

طبق policy فرضی، شرط evidence و coverage ابتدا بررسی می‌شود. داده نامطمئن به بررسی انسانی می‌رود و payment gate تصمیم قابل دفاع را لازم دارد.

### Architecture Decision Record

**تصمیم محوری** — Versioned adjudication workflow with explicit review and payout gate

تصمیم و پرداخت قابل ردیابی و audit.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
