<div dir="rtl">

# 54 — Tenant Data Residency Migration

**مهاجرت داده Tenant میان مناطق** — Backfill, change catch-up, cutover fencing

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

یک SaaS باید tenant مشخص را از region A به B منتقل کند. کاربران باید کمترین وقفه را تجربه کنند و داده و write در زمان cutover گم نشود.

### مرز سامانه

جابجایی زیرساخت shared یا tenantهایی که در plan نیستند خارج از scope است.

### نیازمندی‌های عملکردی

- ثبت migration plan و policy region مقصد
- snapshot backfill و replay changes تا watermark
- validation شمارش/checksum و cutover tenant routing
- rollback تعریف‌شده و پاکسازی منبع بعد از grace مجاز

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | tenant بزرگ 8 TB داده و 2,000 write/s پیک. با backfill 200 MB/s زمان خام حدود 11.1h، catch-up جدا. |
| SLO | p95 کنترل وضعیت زیر 300ms. downtime cutover هدف کمتر از 60s. RPO برای write پذیرفته‌شده صفر در cutover موفق. |
| Core Invariant | فقط یک region در هر route epoch حق write authoritative دارد. cutover بدون validation و catch-up مجاز نیست. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Migration Orchestrator`، C4 برای `Cutover Gate`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Tenant Data Residency Migration](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Tenant Administrator | Person | Requests region migration |
| Source Region | External System | Owns source data and changes |
| Target Region | External System | Receives migrated data |
| Tenant Routing Directory | External System | Routes authoritative write traffic |
| Tenant Data Residency Migration | Software System | Backfill, change catch-up, cutover fencing |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Tenant Administrator | Tenant Data Residency Migration | Requests and tracks migration |
| 2 | Tenant Data Residency Migration | Source Region | Reads snapshot and fences writes |
| 3 | Tenant Data Residency Migration | Target Region | Backfills and validates |
| 4 | Tenant Data Residency Migration | Tenant Routing Directory | Changes routing epoch |

### C2 — Container Diagram

</div>

![C2 — Tenant Data Residency Migration](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Migration API | Spring Boot | Accepts plan and approvals |
| Migration DB | PostgreSQL | Progress checkpoints and state |
| Migration Orchestrator | Java Worker | Controls cutover state |
| Backfill Worker | Java Worker | Copies snapshot ranges |
| Change Replay Worker | Java Worker | Applies source changes |
| Validation Worker | Java Worker | Compares source and target |

#### تصمیم و مسیر طراحی

- snapshot در watermark معلوم تهیه و rangeها idempotent copy شوند.
- CDC تا نزدیک current اجرا، سپس source fence و آخرین watermark reconcile شود.
- بعد از proof و target ready، route epoch تحت CAS تغییر کند. source تا grace فقط در scope مجاز نگه‌داری شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Tenant Administrator | Migration API | Request or cancel / HTTPS |
| 2 | Migration API | Migration DB | Commits plan / SQL |
| 3 | Migration Orchestrator | Migration DB | Claims plan / SQL |
| 4 | Migration Orchestrator | Backfill Worker | Starts ranges / gRPC |
| 5 | Backfill Worker | Source Region | Reads snapshot / TLS |
| 6 | Backfill Worker | Target Region | Writes idempotent ranges / TLS |
| 7 | Migration Orchestrator | Change Replay Worker | Starts replay / gRPC |
| 8 | Change Replay Worker | Source Region | Reads CDC / TLS |
| 9 | Change Replay Worker | Target Region | Applies versions / TLS |
| 10 | Migration Orchestrator | Validation Worker | Requests validation / gRPC |
| 11 | Validation Worker | Source Region | Reads evidence / TLS |
| 12 | Validation Worker | Target Region | Reads evidence / TLS |
| 13 | Migration Orchestrator | Source Region | Fences source / TLS |
| 14 | Migration Orchestrator | Tenant Routing Directory | CAS switches route / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Migration Orchestrator`.

</div>

![C3 — Tenant Data Residency Migration](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Plan Claimer | Java | Claims migration generation |
| Migration Coordinator | Java | Runs state transitions |
| Cutover Gate | Java | Checks validation and lag |
| Backfill Client | gRPC Client | Starts and tracks ranges |
| Change Replay Client | gRPC Client | Tracks watermark |
| Routing Adapter | HTTP Client | Fences and switches route |
| Migration Repository | Java / JDBC | Commits stage and checkpoints |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Plan Claimer | Migration Repository | Claims plan |
| 2 | Plan Claimer | Migration Coordinator | Drives workflow |
| 3 | Migration Coordinator | Backfill Client | Starts ranges |
| 4 | Backfill Client | Backfill Worker | gRPC |
| 5 | Migration Coordinator | Change Replay Client | Tracks replay |
| 6 | Change Replay Client | Change Replay Worker | gRPC |
| 7 | Migration Coordinator | Cutover Gate | Checks readiness |
| 8 | Cutover Gate | Validation Worker | gRPC |
| 9 | Migration Coordinator | Routing Adapter | Runs cutover |
| 10 | Routing Adapter | Source Region | Fences source / TLS |
| 11 | Routing Adapter | Tenant Routing Directory | Switches epoch / HTTPS |
| 12 | Migration Coordinator | Migration Repository | Persists stage |
| 13 | Migration Repository | Migration DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Cutover Gate`. نوع `CutoverGate` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Tenant Data Residency Migration](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CutoverGate` | class | Checks migration safety |
| `CopyProgress` | class | Catch-up state |
| `ValidationProof` | class | Validation result |
| `FenceState` | class | Write barrier |
| `CutoverDecision` | class | Proceed or pause |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `CutoverGate` | `CopyProgress` | checks |
| `CutoverGate` | `ValidationProof` | checks |
| `CutoverGate` | `FenceState` | requires |
| `CutoverGate` | `CutoverDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Tenant Data Residency Migration](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `MIGRATION` | `PK id`, `tenant_id`, `source_region`, `target_region`, `state`, `generation` | Plan |
| `COPY_RANGE` | `PK migration_id + range_id`, `FK migration_id`, `checkpoint`, `state` | Snapshot copy |
| `REPLAY_CURSOR` | `PK migration_id + partition`, `FK migration_id`, `source_offset`, `target_offset` | CDC progress |
| `VALIDATION_PROOF` | `PK id`, `FK migration_id`, `digest`, `result`, `observed_at` | Evidence |
| `ROUTE_TRANSITION` | `PK id`, `FK migration_id`, `from_epoch`, `to_epoch`, `state` | Cutover attempt |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `MIGRATION` | `COPY_RANGE` | 1 : 0..* |
| `MIGRATION` | `REPLAY_CURSOR` | 1 : 0..* |
| `MIGRATION` | `VALIDATION_PROOF` | 1 : 0..* |
| `MIGRATION` | `ROUTE_TRANSITION` | 1 : 0..* |

#### قیود داده و مرز سازگاری

unique migration فعال هر tenant. fence source قبل از final watermark و validation. rollback بعد از write مقصد نیازمند reverse replay و epoch تازه است.

### قراردادهای API و Integration

`POST /tenant-migrations`، `POST /tenant-migrations/{id}:cutover`، `POST /tenant-migrations/{id}:abort`، `GET /tenant-migrations/{id}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر بعد از fence و قبل از switch crash رخ دهد، orchestrator route epoch را می‌خواند. source فقط پس از abort معتبر reopen یا switch به target انجام می‌شود. |
| Security / Privacy | data locality policy منطقه مقصد قبل از copy، TLS cross-region، credential scope tenant و audit پاکسازی. |
| SLIs & Monitoring | copy throughput، replay lag، mismatch، fence duration و route epoch conflicts. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| write during copy | تغییر source در target پس از replay موجود باشد. |
| crash at cutover | دو region هم‌زمان write نپذیرند. |
| cutover budget | downtime <60s و RPO صفر برای نمونه موفق. |

### سؤال دفاع معماری Technical Team Lead

بعد از انتقال، با درخواست cache شده به source چه کنیم؟

**پاسخ پیشنهادی**

source route epoch قدیمی را رد می‌کند و client route تازه را resolve می‌کند. stale writer حق ثبت authoritative ندارد.

### Architecture Decision Record

**تصمیم محوری** — Online snapshot and CDC migration with fenced cutover

انتقال بزرگ با توقف کوتاه و مرز write مشخص.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
