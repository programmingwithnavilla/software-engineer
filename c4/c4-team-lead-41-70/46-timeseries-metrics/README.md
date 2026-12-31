<div dir="rtl">

# 46 — Multi-tenant Time-series Metrics

**پلتفرم ذخیره و پرس‌وجوی Metric چندمستاجری** — Cardinality, TSDB, downsampling

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

تیم‌ها سری زمانی Metric را با labelهای متفاوت ارسال می‌کنند. سیستم باید ingest حجیم، query بازه زمانی، aggregation و نگهداری داده را با کنترل cardinality ارائه کند.

### مرز سامانه

تعریف alert escalation و incident پاسخ‌گویی خارج از scope ذخیره و query metric است.

### نیازمندی‌های عملکردی

- دریافت remote-write batch با timestamp و labels
- ایجاد series بر fingerprint label canonical
- پرس‌وجوی range و aggregate با بودجه query
- rollup و tiering داده قدیمی همراه retention tenant

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 2,000,000 samples/s پیک و 8,000 query/s. با 16 B/sample حدود 32 MB/s نمونه خام، labels و index جدا. |
| SLO | p95 ACK زیر 150ms در ظرفیت پذیرش. p95 query محدود 1h زیر 700ms. Availability ingest هدف 99.95%. |
| Core Invariant | نمونه یک series/timestamp با مقدار متفاوت طبق policy conflict ثبت شود. cardinality هر tenant سقف داشته باشد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Metric Ingest API`، C4 برای `Cardinality Guard`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Multi-tenant Time-series Metrics](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Monitoring Agents | External System | Send metric samples |
| SRE Analyst | Person | Queries and explores metrics |
| Multi-tenant Time-series Metrics | Software System | Cardinality, TSDB, downsampling |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Monitoring Agents | Multi-tenant Time-series Metrics | Writes metric batches |
| 2 | SRE Analyst | Multi-tenant Time-series Metrics | Runs time-series queries |

### C2 — Container Diagram

</div>

![C2 — Multi-tenant Time-series Metrics](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Metric Ingest API | Go Service | Validates batches and cardinality |
| Sample Stream | Kafka | Durable sample partition |
| TSDB Writer | Go Worker | Builds time blocks |
| Hot TSDB | Time-series DB | Recent samples and series index |
| Cold Block Store | Object Storage | Sealed and rolled-up blocks |
| Query API | Go Service | Plans bounded queries |
| Compaction Worker | Go Worker | Compacts and downsamples |

#### تصمیم و مسیر طراحی

- ابتدا series identity با quota اتمیک پذیرفته شود. رزرو identity idempotent باشد و رزرو بدون نمونه با grace قابل reclaim باشد.
- نمونه‌ها بر tenant و fingerprint تقسیم و با timestamp در block ذخیره شوند.
- metadata sealed و checksum قبل از lifecycle انتقال ثبت شود. query از tier مناسب resolution بخواند.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Monitoring Agents | Metric Ingest API | Remote write / HTTPS |
| 2 | Metric Ingest API | Sample Stream | Appends accepted batch / Kafka |
| 3 | Metric Ingest API | Hot TSDB | Reserves series identity / RPC |
| 4 | Sample Stream | TSDB Writer | Consumes / Kafka |
| 5 | TSDB Writer | Hot TSDB | Persists samples / RPC |
| 6 | Compaction Worker | Hot TSDB | Reads sealed blocks / RPC |
| 7 | Compaction Worker | Cold Block Store | Publishes rollups / HTTPS |
| 8 | SRE Analyst | Query API | Range query / HTTPS |
| 9 | Query API | Hot TSDB | Reads recent data / RPC |
| 10 | Query API | Cold Block Store | Reads historical blocks / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Metric Ingest API`.

</div>

![C3 — Multi-tenant Time-series Metrics](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Remote Write Handler | Go | Parses compressed batches |
| Label Canonicalizer | Go | Builds stable series identity |
| Cardinality Guard | Go | Approves new series |
| Series Registry Client | Go | Atomic namespace reservation |
| Sample Publisher | Go | Appends accepted samples |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Monitoring Agents | Remote Write Handler | HTTPS |
| 2 | Remote Write Handler | Label Canonicalizer | Canonicalizes labels |
| 3 | Remote Write Handler | Cardinality Guard | Checks new series |
| 4 | Cardinality Guard | Series Registry Client | Reserves identity |
| 5 | Series Registry Client | Hot TSDB | RPC |
| 6 | Remote Write Handler | Sample Publisher | Publishes accepted batch |
| 7 | Sample Publisher | Sample Stream | Kafka |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Cardinality Guard`. نوع `CardinalityGuard` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Multi-tenant Time-series Metrics](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CardinalityGuard` | class | Evaluates series admission |
| `LabelSet` | class | Canonical labels |
| `TenantLimit` | class | Quota snapshot |
| `SeriesRegistry` | interface | Atomic reservation |
| `AdmissionDecision` | class | Result |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `CardinalityGuard` | `LabelSet` | uses |
| `CardinalityGuard` | `TenantLimit` | checks |
| `CardinalityGuard` | `SeriesRegistry` | reserves via |
| `CardinalityGuard` | `AdmissionDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Multi-tenant Time-series Metrics](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `TENANT` | `PK id`, `max_series`, `retention_days` | Quota |
| `SERIES` | `PK tenant_id + fingerprint`, `FK tenant_id`, `labels_ref`, `created_at` | Logical series |
| `SAMPLE` | `PK tenant_id + fingerprint + ts`, `FK tenant_id + fingerprint`, `value`, `revision` | Time sample |
| `BLOCK_MANIFEST` | `PK id`, `FK tenant_id`, `from_ts`, `to_ts`, `object_uri`, `resolution` | Sealed block |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `TENANT` | `SERIES` | 1 : 0..* |
| `SERIES` | `SAMPLE` | 1 : 0..* |
| `TENANT` | `BLOCK_MANIFEST` | 1 : 0..* |

#### قیود داده و مرز سازگاری

series fingerprint از labelهای canonical. conflict timestamp به صورت deterministic. block revision و manifest commit قبل از حذف source.

### قراردادهای API و Integration

`POST /api/v1/write`، `GET /api/v1/query_range`، `PUT /tenants/{id}/limits`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | در فشار cardinality، series جدید tenant متجاوز رد می‌شود. نمونه series موجود طبق quota ادامه می‌یابد. writer از offset replay می‌کند. |
| Security / Privacy | ACL tenant، حذف label محرمانه، محدودیت طول label و query scan budget. |
| SLIs & Monitoring | active series، cardinality rejection، ingest lag، out-of-order samples و query scanned bytes. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| cardinality burst | tenant متجاوز باعث اختلال tenant دیگر نشود. |
| late sample | conflict با policy مشخص و replay بی‌اثر باشد. |
| load | 2M sample/s با p95 ACK ≤150ms. |

### سؤال دفاع معماری Technical Team Lead

چرا user_id به عنوان label مشکل‌ساز است؟

**پاسخ پیشنهادی**

هر شناسه سری جدید می‌سازد و حافظه index و هزینه query را افزایش می‌دهد. user_id به log/trace یا aggregation کم‌کاردینال منتقل شود.

### Architecture Decision Record

**تصمیم محوری** — Time partitioned TSDB with tenant cardinality admission

کنترل هزینه cardinality و مقیاس تاریخچه.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
