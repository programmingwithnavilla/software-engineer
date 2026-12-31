<div dir="rtl">

# 42 — Schema Registry and Compatibility

**سامانه ثبت Schema و سازگاری رویداد** — Schema evolution, compatibility, governance

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

تیم‌های مستقل رویدادهای دارای schema تولید می‌کنند. تغییر schema باید با قرارداد مصرف‌کنندگان موجود سازگار باشد و schema هر پیام با شناسه immutable قابل بازیابی باشد.

### مرز سامانه

Serialization کتابخانه هر زبان و اصلاح schemaهای breaking در برنامه مصرف‌کننده خارج از محدوده است.

### نیازمندی‌های عملکردی

- ثبت subject و schema نسخه‌دار همراه fingerprint
- بررسی backward/forward/full compatibility و policy subject
- دریافت schema با ID و cache محلی SDK
- ثبت dependency schema و audit تغییر policy

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 80,000 resolve/s و 40 ثبت schema/s در پیک. SDK cache hit هدف 99% برای IDهای تکراری. |
| SLO | Availability resolve هدف 99.99%. p99 resolve cache گرم زیر 15ms. p95 validation schema زیر 500ms برای schema تا 100 KB. |
| Core Invariant | Schema ID هرگز به محتوای دیگری تخصیص نیابد. compatibility policy منتشرشده روی همه نسخه‌های لازم اجرا شود. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Registry API`، C4 برای `Compatibility Engine`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Schema Registry and Compatibility](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Producer CI | External System | Registers schema before deployment |
| Consumer SDK | External System | Resolves schema IDs |
| Data Steward | Person | Controls compatibility policy |
| Schema Registry and Compatibility | Software System | Schema evolution, compatibility, governance |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Producer CI | Schema Registry and Compatibility | Registers and validates schemas |
| 2 | Consumer SDK | Schema Registry and Compatibility | Resolves immutable schema |
| 3 | Data Steward | Schema Registry and Compatibility | Configures subject policy |

### C2 — Container Diagram

</div>

![C2 — Schema Registry and Compatibility](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Registry API | Spring Boot | Registration and resolution |
| Read Cache | Redis | Immutable schema by ID |
| Registry DB | PostgreSQL | Schemas versions dependencies |
| Schema Event Stream | Kafka | Policy and version events |
| Dependency Indexer | Java Worker | Builds dependency view |

#### تصمیم و مسیر طراحی

- canonical fingerprint یکتا و ID ثابت صادر شود. payload شامل schema_id باشد.
- ثبت version با lock subject و بررسی mode و history کامل در یک مرز سازگاری انجام شود.
- SDK schema ID ثابت را cache کند. نبود ID معتبر خطای decode است و به DLQ قابل پیگیری برود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Producer CI | Registry API | Registers / HTTPS |
| 2 | Consumer SDK | Registry API | Resolves / HTTPS |
| 3 | Data Steward | Registry API | Changes policy / HTTPS |
| 4 | Registry API | Read Cache | Reads and caches ID / RESP |
| 5 | Registry API | Registry DB | Commits compatible version / SQL |
| 6 | Registry DB | Schema Event Stream | Publishes outbox / CDC |
| 7 | Schema Event Stream | Dependency Indexer | Consumes events / Kafka |
| 8 | Dependency Indexer | Registry DB | Maintains dependency projection / SQL |

### C3 — Component Diagram

Container انتخاب‌شده `Registry API`.

</div>

![C3 — Schema Registry and Compatibility](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Registry Controller | Java | Validates subject and request |
| Registration Service | Java | Serializes subject updates |
| Compatibility Engine | Java | Checks format-specific rules |
| Reference Resolver | Java | Loads dependent schemas |
| Schema Repository | Java / JDBC | Commits IDs versions and policy |
| Schema Lookup | Java | Caches immutable schema IDs |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Producer CI | Registry Controller | HTTPS |
| 2 | Consumer SDK | Registry Controller | HTTPS |
| 3 | Data Steward | Registry Controller | HTTPS |
| 4 | Registry Controller | Registration Service | Registers version |
| 5 | Registration Service | Reference Resolver | Resolves references |
| 6 | Registration Service | Compatibility Engine | Checks compatibility |
| 7 | Registration Service | Schema Repository | Commits version |
| 8 | Reference Resolver | Schema Repository | Loads versions |
| 9 | Registry Controller | Schema Lookup | Resolves ID |
| 10 | Schema Lookup | Read Cache | RESP |
| 11 | Schema Repository | Registry DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Compatibility Engine`. نوع `CompatibilityEngine` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Schema Registry and Compatibility](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CompatibilityEngine` | class | Orchestrates compatibility |
| `FormatRuleSet` | interface | Format rules |
| `Schema` | class | Canonical definition |
| `CompatibilityReport` | class | Actionable report |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `CompatibilityEngine` | `FormatRuleSet` | delegates |
| `CompatibilityEngine` | `Schema` | checks |
| `CompatibilityEngine` | `CompatibilityReport` | returns |

### ERD — Logical Data Model

</div>

![ERD — Schema Registry and Compatibility](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `SUBJECT` | `PK id`, `tenant_id`, `name`, `policy`, `version` | Schema namespace |
| `SCHEMA` | `PK schema_id`, `UQ fingerprint`, `format`, `body_ref` | Immutable schema record |
| `SUBJECT_VERSION` | `PK subject_id + version`, `FK subject_id`, `FK schema_id`, `created_at` | Subject history |
| `SCHEMA_REFERENCE` | `PK schema_id + referenced_id`, `FK schema_id`, `FK referenced_id` | Pinned dependency |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `SUBJECT` | `SUBJECT_VERSION` | 1 : 0..* |
| `SCHEMA` | `SUBJECT_VERSION` | 1 : 0..* |
| `SCHEMA` | `SCHEMA_REFERENCE` | 1 : 0..* |

#### قیود داده و مرز سازگاری

همه writer/readerهای مشمول policy با تاریخچه بررسی شوند. درج version جدید و خواندن policy تحت قفل/CAS subject انجام شود. ID فقط به fingerprint ثابت اشاره دارد.

### قراردادهای API و Integration

`POST /subjects/{subject}/versions`، `POST /compatibility/{subject}`، `GET /schemas/{id}`، `PUT /subjects/{subject}/policy` با ETag.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر Registry هنگام decode قطع باشد، SDK ID شناخته‌شده را از cache immutable می‌خواند. ID ناشناخته به retry/DLQ می‌رود و حدس schema مجاز نیست. |
| Security / Privacy | مالکیت subject، approval policy تغییر ناسازگار، محدودیت recursion و اندازه schema، audit ثبت. |
| SLIs & Monitoring | validation latency، خطای compatibility، cache hit، dependency cycle و orphan reference. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| historical replay | رویداد نسخه 1 با ID ثابت پس از نسخه 12 decode شود. |
| concurrent register | دو تغییر ناسازگار تحت یک policy هم‌زمان پذیرفته نشوند. |
| load | 80k resolve/s و p99 ≤15ms با cache گرم. |

### سؤال دفاع معماری Technical Team Lead

اگر producer یک فیلد mandatory بدون default اضافه کند، چه کنیم؟

**پاسخ پیشنهادی**

قابل پذیرش بودن به writer/reader و format بستگی دارد. در policy backward متناسب، داده قبلی باید با reader جدید خوانده شود. نقض سازگاری قبل از انتشار گزارش و رد می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Immutable IDs with transactional compatibility gate

استقلال deploy سازگار producer و consumer و replay پیام تاریخی.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
