<div dir="rtl">

# 50 — Service Mesh Control Plane

**کنترل‌پلین Service Mesh** — xDS snapshots, traffic policies, independent data plane

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

سرویس‌های زیاد به policy مسیریابی، timeout، circuit breaking و identity سرویس نیاز دارند. کنترل‌پلین باید snapshot سازگار منتشر کند و data plane در قطعی کنترل‌پلین سالم بماند.

### مرز سامانه

تولید قابلیت application و autoscaling compute در scope service mesh نیست.

### نیازمندی‌های عملکردی

- ثبت Service و contract endpoint و policy routing
- ترکیب policy با registry و ساخت snapshot versioned
- انتشار incremental/full snapshot و ack/nack proxy
- canary policy و rollback generation قبلی با version جدید

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 150,000 اتصال watch proxy و 2,000 تغییر endpoint/s. هر update متوسط 1 KB برای 10,000 subscriber حدود 10 MB fan-out. |
| SLO | Availability control snapshot هدف 99.95%. p99 انتشار تغییر سالم زیر 5s. قطع Control Plane درخواست proxyهای دارای snapshot معتبر را متوقف نکند. |
| Core Invariant | proxy فقط snapshot کامل و سازگار را atomically activate کند. سیاست دسترسی tenant cross-boundary غیرمجاز منتشر نشود. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Policy Compiler`، C4 برای `Policy Validator`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Service Mesh Control Plane](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Service Registry | External System | Publishes endpoint changes |
| Mesh Proxy | External System | Receives and applies config |
| Platform Operator | Person | Manages routing policy |
| Service Mesh Control Plane | Software System | xDS snapshots, traffic policies, independent data plane |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Service Registry | Service Mesh Control Plane | Publishes service endpoints |
| 2 | Mesh Proxy | Service Mesh Control Plane | Watches configuration |
| 3 | Platform Operator | Service Mesh Control Plane | Manages policy |

### C2 — Container Diagram

</div>

![C2 — Service Mesh Control Plane](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Mesh Admin API | Go Service | Policy authoring and approvals |
| Policy Compiler | Go Worker | Builds consistent snapshot |
| Mesh State DB | PostgreSQL | Policies and endpoints |
| Snapshot Store | Object Storage | Immutable compiled state |
| Discovery Server | Go Service | xDS distribution and ack |

#### تصمیم و مسیر طراحی

- desired state نسخه‌دار را از registry و policy compile کنید.
- snapshot تنها پس از validation reference و authorization فعال شود.
- proxy ACK/NACK داشته باشد و آخرین snapshot مجاز را نگه دارد. rollback generation جدید منتشر کند.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Service Registry | Mesh Admin API | Endpoint changes / gRPC |
| 2 | Platform Operator | Mesh Admin API | Policy change / HTTPS |
| 3 | Mesh Admin API | Mesh State DB | Commits desired state / SQL |
| 4 | Policy Compiler | Mesh State DB | Reads and activates version / SQL |
| 5 | Policy Compiler | Snapshot Store | Writes snapshot / HTTPS |
| 6 | Discovery Server | Mesh State DB | Resolves active generation / SQL |
| 7 | Discovery Server | Snapshot Store | Loads compiled snapshot / HTTPS |
| 8 | Mesh Proxy | Discovery Server | Watch and ack / gRPC |

### C3 — Component Diagram

Container انتخاب‌شده `Policy Compiler`.

</div>

![C3 — Service Mesh Control Plane](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Compilation Poller | Go | Claims desired generation |
| Desired State Loader | Go | Loads policies and endpoints |
| Policy Validator | Go | Checks route and auth invariants |
| Snapshot Builder | Go | Compiles consistent resource set |
| Generation Publisher | Go | Writes and activates snapshot |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Compilation Poller | Desired State Loader | Loads state |
| 2 | Desired State Loader | Mesh State DB | SQL |
| 3 | Compilation Poller | Policy Validator | Checks desired graph |
| 4 | Policy Validator | Snapshot Builder | Validated model |
| 5 | Snapshot Builder | Generation Publisher | Emits immutable snapshot |
| 6 | Generation Publisher | Snapshot Store | HTTPS |
| 7 | Generation Publisher | Mesh State DB | Commits generation / SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Policy Validator`. نوع `PolicyValidator` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Service Mesh Control Plane](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PolicyValidator` | class | Checks cluster route and identity |
| `MeshGraph` | class | Desired graph |
| `RouteRule` | class | Routing rule |
| `ValidationReport` | class | Diagnostics |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `PolicyValidator` | `MeshGraph` | checks |
| `MeshGraph` | `RouteRule` | contains |
| `PolicyValidator` | `ValidationReport` | returns |

### ERD — Logical Data Model

</div>

![ERD — Service Mesh Control Plane](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `SERVICE` | `PK id`, `tenant_id`, `namespace`, `name` | Mesh service |
| `ENDPOINT` | `PK id`, `FK service_id`, `address`, `health`, `revision` | Endpoint identity |
| `MESH_POLICY` | `PK id`, `FK service_id`, `version`, `rule_ref` | Policy version |
| `SNAPSHOT` | `PK generation`, `digest`, `object_uri`, `state` | Compiled snapshot |
| `PROXY_ACK` | `PK proxy_id + generation`, `FK generation`, `nonce`, `status` | Observed distribution |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `SERVICE` | `ENDPOINT` | 1 : 0..* |
| `SERVICE` | `MESH_POLICY` | 1 : 0..* |
| `SNAPSHOT` | `PROXY_ACK` | 1 : 0..* |

#### قیود داده و مرز سازگاری

endpoint/policy graph از revision مشخص، generation افزایشی. NACK snapshot قدیمی را فعال نگه دارد. nonce به version/policy scope مرتبط است.

### قراردادهای API و Integration

`POST /mesh/policies`، `GET /mesh/snapshots/{version}`، xDS `DiscoveryRequest` و `DiscoveryResponse` با nonce/ack.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر proxy snapshot تازه را NACK کند، آخرین snapshot سالم را نگه می‌دارد. controller خطا را ثبت و rollout cohort را pause می‌کند. |
| Security / Privacy | mTLS control channel، ACL service identity، عدم قراردادن credential بلندمدت در snapshot و audit انتشار. |
| SLIs & Monitoring | ACK lag، NACK reason، stale proxy count، compile latency و rollout error rate. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| invalid cluster | proxy NACK بدهد و snapshot جاری باقی بماند. |
| control outage | request path سالم با snapshot معتبر ادامه یابد. |
| fan-out | 150k watch با p99 update ≤5s. |

### سؤال دفاع معماری Technical Team Lead

آیا فقط تغییر route کافی است وقتی destination cluster حذف شده؟

**پاسخ پیشنهادی**

route و cluster reference باید در یک snapshot سازگار باشند. ترتیب منابع یا atomic activation از ارجاع خراب جلوگیری می‌کند.

### Architecture Decision Record

**تصمیم محوری** — Versioned control-plane snapshots with autonomous proxies

استقلال مسیر سرویس از Control Plane و rollout قابل مشاهده.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
