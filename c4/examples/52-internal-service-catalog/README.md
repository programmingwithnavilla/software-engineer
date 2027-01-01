<div dir="rtl">

# 52 — Internal Developer Service Catalog

**کاتالوگ سرویس و پورتال توسعه‌دهنده** — Ownership graph, discovery, lifecycle

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

صدها تیم سرویس‌های خود را با مالک، repository، API contract، dependency و runbook ثبت می‌کنند. توسعه‌دهنده باید مالک هر سرویس و وضعیت lifecycle را پیدا کند.

### مرز سامانه

Deployment و provisioning واقعی منابع داخل catalog انجام نمی‌شود.

### نیازمندی‌های عملکردی

- ثبت descriptor نسخه‌دار از repository و تأیید مالکیت
- ایجاد گراف dependency و جست‌وجوی سرویس
- گزارش کیفیت metadata و ownership gap
- ثبت deprecation، انتقال مالکیت و audit

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 80,000 service و 1M dependency edge. پیک 3,000 search/s و 200 ingestion/s. |
| SLO | p95 جست‌وجو زیر 300ms. p99 freshness descriptor پس از merge زیر 2min. Availability read هدف 99.95%. |
| Core Invariant | مالکیت authoritative از descriptor تأییدشده و identity map انتخاب شود. index stale نمی‌تواند mutation مالکیت ایجاد کند. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Descriptor Worker`، C4 برای `Ownership Resolver`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Internal Developer Service Catalog](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Developer | Person | Finds service and owner |
| Source Control | External System | Publishes descriptor changes |
| Identity Directory | External System | Provides team identities |
| Internal Developer Service Catalog | Software System | Ownership graph, discovery, lifecycle |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Developer | Internal Developer Service Catalog | Searches and maintains catalog |
| 2 | Source Control | Internal Developer Service Catalog | Publishes descriptors |
| 3 | Internal Developer Service Catalog | Identity Directory | Resolves owning team |

### C2 — Container Diagram

</div>

![C2 — Internal Developer Service Catalog](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Catalog Portal | React SPA | Search and service detail |
| Catalog API | Spring Boot | Queries and ownership workflows |
| Descriptor Worker | Java Worker | Validates and ingests changes |
| Catalog DB | PostgreSQL | Versioned entities and edges |
| Search Index | OpenSearch | Derived search projection |
| Descriptor Events | Kafka | Durable repository changes |

#### تصمیم و مسیر طراحی

- descriptor در repo با version و مالکیت مستند باشد.
- ingestion identity و revision را validate کند و graph اتمیک ذخیره شود.
- search index از DB بازسازی‌پذیر باشد. تغییر مالکیت workflow مستقل approval داشته باشد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Developer | Catalog Portal | Browser / HTTPS |
| 2 | Catalog Portal | Catalog API | Search details / HTTPS |
| 3 | Source Control | Descriptor Events | Repository events / Kafka |
| 4 | Descriptor Events | Descriptor Worker | Consumes / Kafka |
| 5 | Descriptor Worker | Identity Directory | Resolves team / HTTPS |
| 6 | Descriptor Worker | Catalog DB | Commits descriptor / SQL |
| 7 | Catalog API | Catalog DB | Reads and updates ownership / SQL |
| 8 | Catalog DB | Search Index | Projects revisions / CDC |
| 9 | Catalog API | Search Index | Search / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Descriptor Worker`.

</div>

![C3 — Internal Developer Service Catalog](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Descriptor Consumer | Java | Consumes repository version |
| Descriptor Parser | Java | Validates schema |
| Ownership Resolver | Java | Checks team and repository proof |
| Dependency Mapper | Java | Builds versioned edge list |
| Catalog Repository | Java / JDBC | Commits entity and edges |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Descriptor Events | Descriptor Consumer | Kafka |
| 2 | Descriptor Consumer | Descriptor Parser | Parses descriptor |
| 3 | Descriptor Consumer | Ownership Resolver | Resolves ownership |
| 4 | Ownership Resolver | Identity Directory | HTTPS |
| 5 | Descriptor Consumer | Dependency Mapper | Maps dependencies |
| 6 | Descriptor Consumer | Catalog Repository | Commits revision |
| 7 | Catalog Repository | Catalog DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Ownership Resolver`. نوع `OwnershipResolver` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Internal Developer Service Catalog](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `OwnershipResolver` | class | Resolves owner with evidence |
| `ServiceDescriptor` | class | Source descriptor |
| `DirectorySnapshot` | class | Verified identity |
| `OwnershipDecision` | class | Owner resolution |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `OwnershipResolver` | `ServiceDescriptor` | validates |
| `OwnershipResolver` | `DirectorySnapshot` | resolves |
| `OwnershipResolver` | `OwnershipDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Internal Developer Service Catalog](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `SERVICE` | `PK id`, `UQ service_key`, `current_revision`, `owner_team` | Catalog entity |
| `DESCRIPTOR_REVISION` | `PK id`, `FK service_id`, `repo_commit`, `digest`, `state` | Source version |
| `DEPENDENCY` | `PK revision_id + target_service_id`, `FK revision_id`, `FK target_service_id`, `kind` | Versioned relation |
| `OWNERSHIP_TRANSFER` | `PK id`, `FK service_id`, `from_team`, `to_team`, `state` | Ownership audit |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `SERVICE` | `DESCRIPTOR_REVISION` | 1 : 0..* |
| `DESCRIPTOR_REVISION` | `DEPENDENCY` | 1 : 0..* |
| `SERVICE` | `DEPENDENCY` | 1 : 0..* |
| `SERVICE` | `OWNERSHIP_TRANSFER` | 1 : 0..* |

#### قیود داده و مرز سازگاری

service_key یکتا. فقط revision جدیدتر و معتبر active pointer را تغییر دهد. gapped dependency به UNKNOWN با evidence ثبت شود.

### قراردادهای API و Integration

`POST /descriptors:ingest`، `GET /services/{id}`، `GET /services/{id}/dependencies`، `POST /services/{id}/ownership-transfers`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر index خراب شود، API detail از DB authoritative می‌خواند و index از revisionها rebuild می‌شود. search freshness آشکار است. |
| Security / Privacy | repository write proof، ACL تغییر مالکیت، اطلاعات داخلی API و runbook با scope مناسب. |
| SLIs & Monitoring | descriptor lag، orphan service، unresolved team، index freshness و transfer pending. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| out-of-order merge | revision قدیمی مالک جدید را overwrite نکند. |
| owner inactive | descriptor با وضعیت review ثبت شود. |
| load | 3k search/s با p95 ≤300ms. |

### سؤال دفاع معماری Technical Team Lead

اگر تیم از directory حذف شد، مالکیت سرویس پاک شود؟

**پاسخ پیشنهادی**

وضعیت owner unresolved با آخرین evidence حفظ شود و workflow انتقال ایجاد شود. گزارش عملیات نباید مالک جعلی تعیین کند.

### Architecture Decision Record

**تصمیم محوری** — Repository-backed descriptors with derived catalog index

مسئولیت سرویس و dependency قابل ردیابی و جست‌وجوی سریع.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
