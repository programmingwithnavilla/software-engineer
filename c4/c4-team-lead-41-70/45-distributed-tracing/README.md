<div dir="rtl">

# 45 — Distributed Trace Collection

**پلتفرم رهگیری توزیع‌شده Trace** — Trace ID, tail sampling, out-of-order spans

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

صدها سرویس spanهای درخواست را ارسال می‌کنند. تیم عملیات باید traceهای چندسرویسی را با ترتیب علت و معلولی، جست‌وجو و sampling معنادار مشاهده کند.

### مرز سامانه

تحلیل متن log و alert remediation خارج از محدوده جمع‌آوری span است.

### نیازمندی‌های عملکردی

- دریافت span batch با trace_id/span_id و اعتبارسنجی
- هم‌بندی trace بر اساس trace_id و نگهداری تا پنجره تصمیم sampling
- انتخاب tail sampling برای خطا/latency و نمونه عادی
- جست‌وجو span و trace با محدودیت tenant

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 200,000 span/s در پیک با 600 B حدود 120 MB/s ingest خام. sampling 10% حجم بلندمدت span را تقریباً 12 MB/s می‌کند. |
| SLO | Availability ingest هدف 99.95%. p95 ack زیر 100ms. p99 trace انتخاب‌شده حداکثر 30s پس از پنجره sampling قابل جست‌وجو. |
| Core Invariant | یک span تکراری با trace_id/span_id نتیجه trace را چندبار محاسبه نکند. تشخیص sampling از نسخه policy همان trace استفاده کند. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Tail Sampling Worker`، C4 برای `Tail Sampling Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Distributed Trace Collection](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Application SDKs | External System | Export spans with trace context |
| SRE Engineer | Person | Searches and analyzes traces |
| Distributed Trace Collection | Software System | Trace ID, tail sampling, out-of-order spans |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Application SDKs | Distributed Trace Collection | Exports spans |
| 2 | SRE Engineer | Distributed Trace Collection | Searches trace and controls sampling |

### C2 — Container Diagram

</div>

![C2 — Distributed Trace Collection](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Trace Collector | Go Service | Authenticates and accepts batches |
| Span Stream | Kafka | Partitions by trace identifier |
| Tail Sampling Worker | Go Worker | Buffers and decides per trace |
| Trace State Store | RocksDB | Temporary spans and deadlines |
| Trace Store | Object Storage | Durable selected traces |
| Trace Search Index | Columnar DB | Searchable span summaries |
| Trace Query API | Go Service | Serves authorized queries |

#### تصمیم و مسیر طراحی

- تمام spanهای معتبر بر trace_id به یک logical partition route شوند.
- Worker window و state محدود tenant نگه دارد و decision در policy version ثبت کند.
- مقدار عادی با stable hash انتخاب و trace خطا براساس rule نگهداری شود. late span semantics مشخص باشد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Application SDKs | Trace Collector | OTLP / gRPC |
| 2 | Trace Collector | Span Stream | Appends / Kafka |
| 3 | Span Stream | Tail Sampling Worker | Span batches / Kafka |
| 4 | Tail Sampling Worker | Trace State Store | State and dedup / local KV |
| 5 | Tail Sampling Worker | Trace Store | Writes selected trace / HTTPS |
| 6 | Tail Sampling Worker | Trace Search Index | Publishes searchable metadata / SQL |
| 7 | SRE Engineer | Trace Query API | Search / HTTPS |
| 8 | Trace Query API | Trace Search Index | Filters / SQL |
| 9 | Trace Query API | Trace Store | Loads trace / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Tail Sampling Worker`.

</div>

![C3 — Distributed Trace Collection](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Span Consumer | Go | Reads assigned trace partition |
| Trace Assembler | Go | Builds trace causal graph |
| Tail Sampling Policy | Go | Evaluates error and duration |
| Trace State Repository | Go / KV | Stores span and decision |
| Deadline Timer | Go | Finalizes sampling window |
| Trace Publisher | Go | Persists selected trace |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Span Stream | Span Consumer | Consumes |
| 2 | Span Consumer | Trace Assembler | Adds span |
| 3 | Trace Assembler | Trace State Repository | Deduplicates and tracks |
| 4 | Trace State Repository | Trace State Store | Local KV |
| 5 | Deadline Timer | Trace State Repository | Loads expired trace |
| 6 | Deadline Timer | Tail Sampling Policy | Evaluates snapshot |
| 7 | Tail Sampling Policy | Trace State Repository | Persists decision |
| 8 | Deadline Timer | Trace Publisher | Publishes selected trace |
| 9 | Trace Publisher | Trace Store | HTTPS |
| 10 | Trace Publisher | Trace Search Index | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Tail Sampling Policy`. نوع `TailSamplingPolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Distributed Trace Collection](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `TailSamplingPolicy` | class | Versioned sampling decision |
| `TraceSummary` | class | Assembled metadata |
| `SamplingRule` | class | Policy |
| `SampleDecision` | class | Deterministic choice |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `TailSamplingPolicy` | `TraceSummary` | evaluates |
| `TailSamplingPolicy` | `SamplingRule` | applies |
| `TailSamplingPolicy` | `SampleDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Distributed Trace Collection](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `TRACE` | `PK tenant_id + trace_id`, `FK tenant_id + policy_version`, `decision`, `start_at`, `object_uri` | Trace envelope |
| `SPAN` | `PK tenant_id + trace_id + span_id`, `FK tenant_id + trace_id`, `parent_span_id`, `service`, `start_at`, `duration`, `status` | Logical span |
| `SAMPLING_POLICY` | `PK tenant_id + version`, `rule_ref`, `effective_at` | Pinned policy |
| `TRACE_INDEX` | `PK tenant_id + trace_id`, `FK tenant_id + trace_id`, `service`, `duration`, `error` | Search projection |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `TRACE` | `SPAN` | 1 : 0..* |
| `TRACE` | `TRACE_INDEX` | 1 : 0..1 |
| `SAMPLING_POLICY` | `TRACE` | 1 : 0..* |

#### قیود داده و مرز سازگاری

span_id در حوزه tenant و trace یکتا است. late span بعد از deadline با policy مکمل به trace قابل انتشار اضافه شود یا به عنوان دیررس شمارش شود.

### قراردادهای API و Integration

OTLP `ExportTraceServiceRequest`، `GET /traces/{trace_id}`، `POST /trace-search`، `PUT /sampling-policies/{tenant}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر state node از بین برود، checkpoint و offset stream بازیابی می‌شود. decision ثابت trace dedup و sink دوباره قابل اجرا است. |
| Security / Privacy | اجتناب از token و PII در attributes، tenant quota و ACL جست‌وجو و retention. |
| SLIs & Monitoring | ingest lag، incomplete trace rate، sampling decision rate، state size، rejected span و query p95. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| late root span | trace بر اساس پنجره تعریف‌شده و policy version تصمیم بگیرد. |
| duplicate span | span تکراری cardinality و duration را تغییر ندهد. |
| load | 200k span/s با state budget و p95 ack ≤100ms. |

### سؤال دفاع معماری Technical Team Lead

چرا نمی‌توان بعد از دیدن span اول تصمیم نهایی همه خطاهای trace را گرفت؟

**پاسخ پیشنهادی**

خطای child ممکن است بعداً برسد. tail sampling تا پنجره تعریف‌شده trace state را جمع می‌کند و سپس با معیار مشخص تصمیم می‌گیرد.

### Architecture Decision Record

**تصمیم محوری** — Tail sampling partitioned by trace identity

توان مشاهده traceهای خطا و کند همراه کنترل حجم archive.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
