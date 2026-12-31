<div dir="rtl">

# 66 — Recurring Direct Debit Collection

**سامانه وصول دوره‌ای برداشت مستقیم** — Mandate version, scheduled collection, unknown result

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

سازمان از مشتری مجوز برداشت دوره‌ای دریافت می‌کند و بر اساس برنامه سررسید، مبلغ مشخص را از شبکه مالی وصول می‌کند. لغو مجوز و پاسخ غیرقطعی باید درست مدیریت شوند.

### مرز سامانه

شرایط حقوقی برداشت مستقیم و قرارداد شبکه در تمرین به عنوان policy فرضی لحاظ شده است.

### نیازمندی‌های عملکردی

- ثبت mandate با نسخه، scope، سقف و تاریخ اعتبار
- ساخت collection intent در دوره با business key یکتا
- ارسال به provider با correlation ID و پیگیری نتیجه
- لغو mandate، retry کنترل‌شده و reconciliation

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 3M mandate فعال و 1M collection/day، پیک 5,000 intent/s در batch سررسید. |
| SLO | p95 ثبت mandate زیر 300ms. p99 ارسال intent آماده زیر 10min. نتیجه شبکه برحسب provider جداگانه. |
| Core Invariant | intent پس از revoke قطعی mandate برای برداشت تازه ارسال نشود. اثر مالی هر سررسید حداکثر یک‌بار. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Collection Worker`، C4 برای `Mandate Guard`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Recurring Direct Debit Collection](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Merchant System | External System | Creates mandate and collection |
| Payer | Person | Approves or revokes mandate |
| Debit Network | External System | Executes collection and returns outcome |
| Recurring Direct Debit Collection | Software System | Mandate version, scheduled collection, unknown result |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Merchant System | Recurring Direct Debit Collection | Creates collections |
| 2 | Payer | Recurring Direct Debit Collection | Manages authorization |
| 3 | Recurring Direct Debit Collection | Debit Network | Submits and reconciles debit |
| 4 | Debit Network | Recurring Direct Debit Collection | Returns outcome |

### C2 — Container Diagram

</div>

![C2 — Recurring Direct Debit Collection](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Mandate API | Spring Boot | Manages mandates and callbacks |
| Collection DB | PostgreSQL | Mandate epochs and intents |
| Due Scheduler | Java Worker | Creates collection intents |
| Collection Stream | Kafka | Durable intent and result events |
| Collection Worker | Java Worker | Validates mandate and calls provider |

#### تصمیم و مسیر طراحی

- due scheduler intent یکتا و outbox در تراکنش ثبت کند.
- dispatch claim با mandate active و version معتبر انجام شود. revoke مرز claim بعدی را ببندد.
- unknown provider با همان reference استعلام شود. retry بعد از نتیجه قطعی طبق policy.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Merchant System | Mandate API | Creates mandate and collection / HTTPS |
| 2 | Payer | Mandate API | Approve or revoke / HTTPS |
| 3 | Debit Network | Mandate API | Callback / HTTPS |
| 4 | Mandate API | Collection DB | Commits mandate or inbox / SQL |
| 5 | Due Scheduler | Collection DB | Creates due intent / SQL |
| 6 | Collection DB | Collection Stream | Outbox / CDC |
| 7 | Collection Stream | Collection Worker | Consumes intent and result / Kafka |
| 8 | Collection Worker | Collection DB | Claims and records attempts / SQL |
| 9 | Collection Worker | Debit Network | Submits or queries / TLS |

### C3 — Component Diagram

Container انتخاب‌شده `Collection Worker`.

</div>

![C3 — Recurring Direct Debit Collection](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Collection Listener | Java | Consumes due intent |
| Collection Service | Java | Runs send and result workflow |
| Mandate Guard | Java | Checks active scope and version |
| Debit Network Adapter | HTTP Client | Submits and queries same reference |
| Collection Repository | Java / JDBC | Persists attempt and outcome |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Collection Stream | Collection Listener | Kafka |
| 2 | Collection Listener | Collection Service | Processes intent or callback |
| 3 | Collection Service | Mandate Guard | Validates current authorization |
| 4 | Mandate Guard | Collection Repository | Reads mandate version |
| 5 | Collection Service | Debit Network Adapter | Sends with operation reference |
| 6 | Debit Network Adapter | Debit Network | TLS |
| 7 | Collection Service | Collection Repository | Commits state |
| 8 | Collection Repository | Collection DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Mandate Guard`. نوع `MandateGuard` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Recurring Direct Debit Collection](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `MandateGuard` | class | Checks mandate before dispatch |
| `MandateState` | class | Authority |
| `CollectionIntent` | class | Due payment |
| `DebitDecision` | class | Dispatch decision |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `MandateGuard` | `MandateState` | checks |
| `MandateGuard` | `CollectionIntent` | validates |
| `MandateGuard` | `DebitDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Recurring Direct Debit Collection](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `MANDATE` | `PK id`, `payer_ref`, `merchant_ref`, `version`, `max_amount_minor`, `valid_until`, `state` | Scope |
| `COLLECTION_INTENT` | `PK id`, `FK mandate_id`, `UQ business_key`, `mandate_version`, `due_at`, `amount_minor`, `state` | Due collection |
| `DEBIT_ATTEMPT` | `PK id`, `FK intent_id`, `UQ provider_ref`, `attempt`, `state` | Network effect |
| `PROVIDER_EVENT` | `PK event_id`, `FK intent_id`, `payload_hash`, `observed_at` | Callback |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `MANDATE` | `COLLECTION_INTENT` | 1 : 0..* |
| `COLLECTION_INTENT` | `DEBIT_ATTEMPT` | 1 : 0..* |
| `COLLECTION_INTENT` | `PROVIDER_EVENT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

business key per mandate/period/charge مرجع. revoke و claim به صورت serialized. ارسال که قبل از revoke claim شده ممکن است برگشت شبکه جدا لازم داشته باشد.

### قراردادهای API و Integration

`POST /mandates`، `POST /mandates/{id}:revoke`، `POST /collections`، `GET /collections/{id}`، `POST /provider-callbacks`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر ارسال collection قبل از revoke claim شده باشد، نتیجه شبکه با operation ID پیگیری می‌شود. عملیات جدید بعد از revoke claim نمی‌شود. |
| Security / Privacy | اثبات consent، tokenization حساب، TLS، scope merchant و audit تغییر mandate. |
| SLIs & Monitoring | due backlog، revoked dispatch rejects، unknown provider، duplicate effect و collection success. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| duplicate schedule | یک intent برای business key ایجاد شود. |
| revoke before dispatch | attempt تازه claim نشود. |
| network timeout | ارسال جدید با reference تازه انجام نشود. |

### سؤال دفاع معماری Technical Team Lead

اگر mandate بین زمان schedule و اجرای worker لغو شود چه می‌شود؟

**پاسخ پیشنهادی**

guard آخرین state و version را هنگام claim می‌خواند. intent لغوشده به state terminal می‌رود و عملیات تازه ارسال نمی‌شود.

### Architecture Decision Record

**تصمیم محوری** — Durable collection intents gated by current mandate generation

دوباره‌کاری مالی محدود و پردازش سررسید قابل رهگیری.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
