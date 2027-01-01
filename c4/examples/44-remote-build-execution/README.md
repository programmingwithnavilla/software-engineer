<div dir="rtl">

# 44 — Remote Build Execution

**پلتفرم اجرای Build توزیع‌شده** — Hermetic build, content-addressed cache, sandbox

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

صدها تیم برای CI نیاز دارند actionهای build قابل تکرار را روی workerهای remote اجرا کنند و از cache نتیجه استفاده کنند. سامانه باید input digest و ابزار نسخه‌دار را pin کند.

### مرز سامانه

سازگاری خروجی با compiler غیردترمینیستیک و release artifact نهایی خارج از قرارداد cache عمومی است.

### نیازمندی‌های عملکردی

- ثبت action graph و محاسبه digest از input و toolchain
- lookup نتیجه cache بر action digest
- اجرای isolated sandbox با lease و محدودیت CPU/RAM
- ثبت نتیجه و log، لغو job و مشاهده queue

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | روزانه 2M action، پیک 10,000 lookup/s و 600 اجرای جدید/s. اگر میانگین اجرا 20s باشد، در پیک steady به تقریب 12,000 slot فعال نیاز است. |
| SLO | Availability lookup هدف 99.95%. p95 cache lookup زیر 80ms. p95 شروع action در صف کم‌بار زیر 5s. |
| Core Invariant | cache hit فقط برای input/toolchain digest و policy سازگار معتبر است. worker stale نمی‌تواند نتیجه موفق ثبت کند. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Build Worker`، C4 برای `Output Verifier`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Remote Build Execution](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| CI Client | External System | Submits build actions |
| Build Engineer | Person | Observes executions |
| Artifact Registry | External System | Receives approved build output |
| Remote Build Execution | Software System | Hermetic build, content-addressed cache, sandbox |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | CI Client | Remote Build Execution | Submits actions and inputs |
| 2 | Build Engineer | Remote Build Execution | Inspects build results |
| 3 | Remote Build Execution | Artifact Registry | Publishes approved artifact |

### C2 — Container Diagram

</div>

![C2 — Remote Build Execution](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Execution API | Go Service | Accepts action manifests |
| Build Scheduler | Go Service | Allocates execution slots |
| Build Worker | Rust Worker | Runs fenced sandbox |
| Content Store | Object Storage | Immutable input and output blobs |
| Action Cache DB | Distributed KV | Action digest result manifest |
| Execution DB | PostgreSQL | Jobs leases and statuses |

#### تصمیم و مسیر طراحی

- فقط ورودی‌های اعلام‌شده و toolchain pinned وارد digest شوند.
- Worker نتیجه را به CAS می‌فرستد و lease epoch را هنگام commit کنترل می‌کند.
- نتیجه non-cacheable و کار حاوی secret با scope جدا اجرا می‌شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | CI Client | Execution API | Submit and lookup / gRPC |
| 2 | Build Engineer | Execution API | Inspect / HTTPS |
| 3 | Execution API | Content Store | Validates input digests / HTTPS |
| 4 | Execution API | Action Cache DB | Looks up action result / gRPC |
| 5 | Execution API | Execution DB | Persists execution / SQL |
| 6 | Build Scheduler | Execution DB | Claims jobs and leases / SQL |
| 7 | Build Scheduler | Build Worker | Assigns execution / gRPC |
| 8 | Build Worker | Content Store | Reads inputs writes outputs / HTTPS |
| 9 | Build Worker | Execution DB | Reports fenced outcome / SQL |
| 10 | Build Worker | Action Cache DB | Publishes validated result / gRPC |
| 11 | Build Worker | Artifact Registry | Exports approved output / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Build Worker`.

</div>

![C3 — Remote Build Execution](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Execution Receiver | Rust | Verifies attempt lease |
| Input Materializer | Rust | Loads pinned digest set |
| Sandbox Runner | Rust | Executes with resource limits |
| Output Verifier | Rust | Validates output and provenance |
| Result Publisher | Rust | Commits fenced result |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Build Scheduler | Execution Receiver | gRPC |
| 2 | Execution Receiver | Input Materializer | Materializes inputs |
| 3 | Input Materializer | Content Store | HTTPS |
| 4 | Execution Receiver | Sandbox Runner | Runs hermetic command |
| 5 | Sandbox Runner | Output Verifier | Provides exit and outputs |
| 6 | Output Verifier | Content Store | Checks and uploads digests |
| 7 | Output Verifier | Result Publisher | Validated result |
| 8 | Result Publisher | Execution DB | Fenced commit / SQL |
| 9 | Result Publisher | Action Cache DB | Publishes result / gRPC |
| 10 | Result Publisher | Artifact Registry | Approved export / HTTPS |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Output Verifier`. نوع `OutputVerifier` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Remote Build Execution](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `OutputVerifier` | class | Binds outputs to declared inputs |
| `ActionManifest` | class | Immutable action |
| `SandboxResult` | class | Execution result |
| `VerifiedOutput` | class | Cacheable result |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `OutputVerifier` | `ActionManifest` | validates |
| `OutputVerifier` | `SandboxResult` | checks |
| `OutputVerifier` | `VerifiedOutput` | returns |

### ERD — Logical Data Model

</div>

![ERD — Remote Build Execution](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `ACTION` | `PK digest`, `toolchain_digest`, `input_root`, `command_ref` | Immutable build action |
| `EXECUTION` | `PK id`, `FK action_digest`, `state`, `lease_epoch`, `worker_id` | Attempt state |
| `ACTION_RESULT` | `PK action_digest`, `FK action_digest`, `output_manifest`, `provenance_ref` | Cache result |
| `OUTPUT_BLOB` | `PK digest`, `size`, `object_key` | Content address |
| `RESULT_BLOB` | `PK action_digest + blob_digest`, `FK action_digest`, `FK blob_digest` | Output links |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `ACTION` | `EXECUTION` | 1 : 0..* |
| `ACTION` | `ACTION_RESULT` | 1 : 0..1 |
| `ACTION_RESULT` | `RESULT_BLOB` | 1 : 1..* |
| `OUTPUT_BLOB` | `RESULT_BLOB` | 1 : 0..* |

#### قیود داده و مرز سازگاری

Action digest شامل command، input root، toolchain، env declared و platform است. cache publish فقط پس از verify و fencing execution معتبر.

### قراردادهای API و Integration

`POST /actions:execute`، `GET /actions/{digest}/result`، `POST /executions/{id}:cancel`، `POST /workers/{id}/heartbeat`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | Worker قطع می‌شود. Scheduler پس از lease timeout attempt تازه می‌دهد. خروجی attempt قدیمی با fencing رد و blob orphan بعد از grace پاک می‌شود. |
| Security / Privacy | sandbox network deny-by-default مگر dependency مجاز، secret عدم اشتراک با cache، ACL project و provenance. |
| SLIs & Monitoring | cache hit cost، queue age، slot utilization، digest mismatch، non-hermetic rate و stale lease. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| digest change | تغییر compiler یا input باعث miss شود. |
| stale worker | نتیجه attempt پس از واگذاری lease cache نشود. |
| load | 600 action/s در workload تعریف‌شده بدون queue runaway. |

### سؤال دفاع معماری Technical Team Lead

دو build با source یکسان و compiler متفاوت نتیجه cache یکسان دارند؟

**پاسخ پیشنهادی**

خیر. toolchain و platform بخشی از action digest هستند. اشتراک result فقط با ورودی و policy دقیقاً سازگار انجام می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Hermetic action execution with content-addressed result reuse

افزایش reuse بدون نسبت‌دادن خروجی به action متفاوت و ظرفیت مشترک.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
