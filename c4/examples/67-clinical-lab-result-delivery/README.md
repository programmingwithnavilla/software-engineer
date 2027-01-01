<div dir="rtl">

# 67 — Clinical Laboratory Result Delivery

**سامانه تحویل نتیجه آزمایشگاه** — Result version, clinician release, correction tracking

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

آزمایشگاه نتیجه را از دستگاه/سامانه منبع دریافت می‌کند و بعد از بررسی مسئول مجاز، نتیجه نسخه‌دار را به پزشک یا بیمار مجاز منتشر می‌کند. اصلاح نتیجه باید قابل پیگیری باشد.

### مرز سامانه

تفسیر بالینی نتیجه و تصمیم درمانی خارج از سامانه انتقال نتیجه است.

### نیازمندی‌های عملکردی

- دریافت accession و observation با source event id
- اعتبارسنجی فرمت، واحد، specimen reference و نسخه
- release نتیجه توسط نقش مجاز و مشاهده در portal
- انتشار اصلاحیه با ارجاع به نتیجه پیشین و ثبت delivery receipt

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 500,000 observations/day، پیک 3,000 ingest/s و 8,000 result view/s. |
| SLO | p95 ingest durable زیر 250ms. p99 انتشار نتیجه release شده زیر 30s. Availability مشاهده هدف 99.95%. |
| Core Invariant | نتیجه اولیه/اصلاحی فقط پس از مجوز release با version معتبر نمایش داده شود. نتیجه تاریخی overwrite نشود. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Result Release API`، C4 برای `Release Eligibility Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Clinical Laboratory Result Delivery](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Laboratory System | External System | Sends validated observation data |
| Lab Reviewer | Person | Authorizes release and correction |
| Clinical Portal | External System | Displays authorized results |
| Clinical Laboratory Result Delivery | Software System | Result version, clinician release, correction tracking |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Laboratory System | Clinical Laboratory Result Delivery | Sends observations |
| 2 | Lab Reviewer | Clinical Laboratory Result Delivery | Reviews and releases |
| 3 | Clinical Laboratory Result Delivery | Clinical Portal | Publishes versioned result |

### C2 — Container Diagram

</div>

![C2 — Clinical Laboratory Result Delivery](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Observation Intake | Spring Boot | Durable source ingestion |
| Result Events | Kafka | Observed and released events |
| Result DB | PostgreSQL | Accession result versions and release |
| Result Release API | Spring Boot | Clinical release workflow |
| Delivery Worker | Java Worker | Publishes result updates |

#### تصمیم و مسیر طراحی

- observationهای منبع با event ID dedup و revision جدا ثبت شوند.
- reviewer مجاز نسخه مشخص را release و outbox را commit کند.
- اصلاحیه revision تازه با linkage و delivery event جدید منتشر شود. portal version guard داشته باشد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Laboratory System | Observation Intake | Observation batch / HTTPS |
| 2 | Observation Intake | Result DB | Commits inbox / SQL |
| 3 | Result DB | Result Events | Outbox / CDC |
| 4 | Lab Reviewer | Result Release API | Reviews / HTTPS |
| 5 | Result Release API | Result DB | Commits release / SQL |
| 6 | Result Events | Delivery Worker | Release events / Kafka |
| 7 | Delivery Worker | Result DB | Checks release version / SQL |
| 8 | Delivery Worker | Clinical Portal | Versioned delivery / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Result Release API`.

</div>

![C3 — Clinical Laboratory Result Delivery](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Release Controller | Java | Checks actor and result version |
| Release Service | Java | Coordinates publish workflow |
| Release Eligibility Policy | Java | Checks verified observation and state |
| Correction Planner | Java | Links new revision to previous |
| Result Repository | Java / JDBC | Commits release and outbox |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Lab Reviewer | Release Controller | HTTPS |
| 2 | Release Controller | Release Service | Requests release |
| 3 | Release Service | Release Eligibility Policy | Evaluates evidence and release state |
| 4 | Release Service | Correction Planner | Links correction if needed |
| 5 | Release Service | Result Repository | CAS commits release |
| 6 | Result Repository | Result DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Release Eligibility Policy`. نوع `ReleaseEligibilityPolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Clinical Laboratory Result Delivery](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ReleaseEligibilityPolicy` | class | Validates release scope |
| `ResultRevision` | class | Verified revision |
| `ReviewerContext` | class | Authorized role |
| `ReleaseDecision` | class | Release gate |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `ReleaseEligibilityPolicy` | `ResultRevision` | checks |
| `ReleaseEligibilityPolicy` | `ReviewerContext` | authorizes |
| `ReleaseEligibilityPolicy` | `ReleaseDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Clinical Laboratory Result Delivery](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `ACCESSION` | `PK id`, `patient_ref`, `specimen_ref`, `source_lab` | Lab order |
| `OBSERVATION` | `PK id`, `FK accession_id`, `UQ source_event_id`, `code`, `unit`, `value_ref` | Source fact |
| `RESULT_REVISION` | `PK id`, `FK accession_id`, `version`, `previous_revision_id`, `content_hash`, `state` | Result version |
| `RELEASE_RECORD` | `PK id`, `FK result_revision_id`, `actor_id`, `released_at` | Authorized release |
| `DELIVERY_RECEIPT` | `PK id`, `FK release_id`, `recipient`, `state`, `observed_at` | Delivery audit |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `ACCESSION` | `OBSERVATION` | 1 : 0..* |
| `ACCESSION` | `RESULT_REVISION` | 1 : 0..* |
| `RESULT_REVISION` | `RELEASE_RECORD` | 1 : 0..1 |
| `RELEASE_RECORD` | `DELIVERY_RECEIPT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

unique accession/revision. release و outbox اتمیک با expected version. اصلاحیه revision جدید و previous_revision_id. receiver از version قدیمی عبور نکند.

### قراردادهای API و Integration

`POST /observations:batch`، `POST /results/{id}/releases` با If-Match، `GET /patients/{id}/results`، `POST /results/{id}/corrections`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر portal پس از دریافت release پاسخ ندهد، delivery receipt unknown و همان version retry می‌شود. receiver نسخه قدیمی را کنار می‌گذارد. |
| Security / Privacy | حداقل دسترسی پرونده، کنترل هویت گیرنده، encryption، audit read و عدم PII در log. |
| SLIs & Monitoring | unreleased age، delivery lag، correction acknowledgement، rejected scope و duplicate observations. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| duplicate source observation | رکورد تکراری ایجاد نشود. |
| release vs correction | هر release به نسخه مورد تأیید اشاره کند. |
| late delivery | نسخه قدیمی روی نسخه جدید overwrite نشود. |

### سؤال دفاع معماری Technical Team Lead

اگر نتیجه بعد از انتشار اصلاح شود چه کنیم؟

**پاسخ پیشنهادی**

revision جدید با ارجاع به قبلی و release مجاز ثبت و delivery اصلاحیه ارسال می‌شود. سابقه مشاهده نسخه قبلی باقی می‌ماند.

### Architecture Decision Record

**تصمیم محوری** — Immutable result revisions with authorized release and correction events

رعایت مرز release و audit نتیجه، بدون حذف تاریخچه.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
