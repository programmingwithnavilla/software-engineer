<div dir="rtl">

# 48 — Transactional Data Lake Table Catalog

**کاتالوگ جدول تراکنشی در Data Lake** — Snapshot isolation, optimistic commit, orphan GC

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

چند engine تحلیلی هم‌زمان روی جدول داده در object storage می‌نویسند. کاتالوگ باید commit metadata، snapshot history و انتخاب نسخه خواندن را به صورت سازگار کنترل کند.

### مرز سامانه

اجرای SQL تحلیلی و موتور storage فیزیکی جزء قرارداد کاتالوگ نیست.

### نیازمندی‌های عملکردی

- ثبت table و pointer snapshot نسخه‌دار
- commit مجموعه فایل و schema با expected snapshot
- time-travel برای خواندن snapshot ثابت
- compaction و garbage collection با حفاظت snapshotهای فعال

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 20,000 lookup/s و 500 commit/s پیک. 100 TB/day data file توسط engineها منتقل می‌شود و metadata traffic مستقل است. |
| SLO | p99 snapshot lookup زیر 50ms. p95 commit metadata زیر 250ms در نبود conflict. Availability read catalog هدف 99.99%. |
| Core Invariant | یک pointer جدول فقط به manifest کامل و immutable اشاره کند. commit هم‌زمان lost update ایجاد نکند. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Catalog API`، C4 برای `Snapshot Commit Service`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Transactional Data Lake Table Catalog](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Query Engines | External System | Read pinned table snapshots |
| Writer Engines | External System | Commit new data files |
| Lake Operator | Person | Controls retention and GC |
| Transactional Data Lake Table Catalog | Software System | Snapshot isolation, optimistic commit, orphan GC |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Query Engines | Transactional Data Lake Table Catalog | Reads snapshot pointers |
| 2 | Writer Engines | Transactional Data Lake Table Catalog | Commits table revisions |
| 3 | Lake Operator | Transactional Data Lake Table Catalog | Configures retention |

### C2 — Container Diagram

</div>

![C2 — Transactional Data Lake Table Catalog](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Catalog API | Java Service | Resolves snapshots and commits |
| Catalog DB | Consensus SQL | Current pointer and history |
| Data Lake Storage | Object Storage | Immutable data and manifests |
| Lifecycle Worker | Java Worker | Collects unreferenced objects |
| Compaction Coordinator | Java Worker | Plans file rewrite |

#### تصمیم و مسیر طراحی

- engine فایل candidate را ابتدا durable و immutable می‌نویسد.
- catalog manifest و write-set را بررسی و pointer را با CAS در یک تراکنش commit می‌کند.
- در conflict فقط commit compatible rebase شود. عملیات تکراری همان snapshot را برگرداند.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Query Engines | Catalog API | Snapshot lookup / REST |
| 2 | Writer Engines | Catalog API | Commit / REST |
| 3 | Writer Engines | Data Lake Storage | Writes candidate data / HTTPS |
| 4 | Query Engines | Data Lake Storage | Reads pinned data / HTTPS |
| 5 | Catalog API | Catalog DB | CAS pointer / SQL |
| 6 | Catalog API | Data Lake Storage | Checks manifest / HTTPS |
| 7 | Lake Operator | Catalog API | Retention and pins / HTTPS |
| 8 | Lifecycle Worker | Catalog DB | Reads active references / SQL |
| 9 | Lifecycle Worker | Data Lake Storage | Removes safe candidates / HTTPS |
| 10 | Compaction Coordinator | Catalog API | Commits compaction / REST |

### C3 — Component Diagram

Container انتخاب‌شده `Catalog API`.

</div>

![C3 — Transactional Data Lake Table Catalog](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Catalog Controller | Java | Validates operation and table |
| Snapshot Commit Service | Java | Validates optimistic commit |
| Conflict Detector | Java | Detects overlapping write set |
| Manifest Reader | Java / S3 SDK | Verifies immutable candidate |
| Catalog Repository | Java / JDBC | CAS updates pointer |
| Snapshot Pin Manager | Java | Protects active read version |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Query Engines | Catalog Controller | REST |
| 2 | Writer Engines | Catalog Controller | REST |
| 3 | Lake Operator | Catalog Controller | HTTPS |
| 4 | Compaction Coordinator | Catalog Controller | REST |
| 5 | Catalog Controller | Snapshot Commit Service | Commits candidate |
| 6 | Snapshot Commit Service | Manifest Reader | Verifies manifest |
| 7 | Manifest Reader | Data Lake Storage | HTTPS |
| 8 | Snapshot Commit Service | Conflict Detector | Checks base and changes |
| 9 | Conflict Detector | Catalog Repository | Reads committed history |
| 10 | Snapshot Commit Service | Catalog Repository | CAS commits pointer |
| 11 | Catalog Controller | Snapshot Pin Manager | Pins snapshot |
| 12 | Snapshot Pin Manager | Catalog Repository | Persists pin |
| 13 | Catalog Repository | Catalog DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Snapshot Commit Service`. نوع `SnapshotCommitService` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Transactional Data Lake Table Catalog](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SnapshotCommitService` | class | Coordinates optimistic commit |
| `CommitRequest` | class | Writer proposal |
| `ConflictDetector` | interface | Rebase rule |
| `CatalogRepository` | interface | Atomic pointer update |
| `CommitOutcome` | class | Result |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `SnapshotCommitService` | `CommitRequest` | interprets |
| `SnapshotCommitService` | `ConflictDetector` | validates via |
| `SnapshotCommitService` | `CatalogRepository` | commits via |
| `SnapshotCommitService` | `CommitOutcome` | returns |

### ERD — Logical Data Model

</div>

![ERD — Transactional Data Lake Table Catalog](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `TABLE` | `PK id`, `namespace`, `current_snapshot`, `schema_version` | Table pointer |
| `SNAPSHOT` | `PK id`, `FK table_id`, `parent_id`, `manifest_hash`, `committed_at` | Immutable version |
| `FILE_REF` | `PK snapshot_id + file_digest`, `FK snapshot_id`, `object_uri`, `partition_key` | Logical manifest refs |
| `SNAPSHOT_PIN` | `PK id`, `FK snapshot_id`, `owner`, `expires_at` | Retention pin |
| `COMMIT_OPERATION` | `PK operation_id`, `FK table_id`, `result_snapshot`, `request_hash` | Idempotency |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `TABLE` | `SNAPSHOT` | 1 : 0..* |
| `SNAPSHOT` | `FILE_REF` | 1 : 0..* |
| `SNAPSHOT` | `SNAPSHOT_PIN` | 1 : 0..* |
| `TABLE` | `COMMIT_OPERATION` | 1 : 0..* |

#### قیود داده و مرز سازگاری

CAS pointer با base snapshot و commit operation. parent snapshot در همان table. GC پس از grace و بررسی دوباره همه snapshot و pin انجام شود.

### قراردادهای API و Integration

`GET /tables/{id}/snapshot`، `POST /tables/{id}/commits` با base_snapshot و operation_id، `POST /tables/{id}/pins`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر commit response گم شود، operation_id نتیجه snapshot commit شده را بازیابی می‌کند. candidate uncommitted بعد از grace قابل GC است. |
| Security / Privacy | ACL table و signed access محدود، عدم امکان cross-tenant object reference، audit commit/delete. |
| SLIs & Monitoring | commit conflict، orphan object age، manifest mismatch، compaction lag و pin expiration. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| parallel append | دو append سازگار بعد از rebase هر دو دیده شوند. |
| conflicting overwrite | lost update رخ ندهد. |
| GC race | snapshot pinned در زمان compaction قابل خواندن بماند. |

### سؤال دفاع معماری Technical Team Lead

اگر manifest نوشته شد ولی CAS شکست خورد، چه اتفاقی رخ می‌دهد؟

**پاسخ پیشنهادی**

pointer جدول عوض نمی‌شود. manifest candidate با همان operation قابل rebase/ retry است یا طبق grace period به عنوان orphan پاک می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Optimistic snapshot commit with immutable manifests

خواندن نسخه ثابت و commit اتمیک بدون قفل طولانی مدت.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
