<div dir="rtl">

# 69 — Reverse Logistics and Return Management

**سامانه مرجوعی و لجستیک معکوس** — Return lifecycle, inspection, refund and restock

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

فروشگاه باید مرجوعی کالا را از درخواست مشتری تا دریافت انبار، بررسی وضعیت، refund و بازگرداندن موجودی هماهنگ کند.

### مرز سامانه

تفویض سیاست کیفیت کالا و شرایط واقعی refund به مالک Commerce domain واگذار شده است.

### نیازمندی‌های عملکردی

- ایجاد return authorization با policy سفارش
- تولید برچسب ارسال و رهگیری مرجوعی
- ثبت دریافت و inspection نسخه‌دار و تعیین disposition
- refund یا مرجوع به مشتری، restock مجاز و reconciliation

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 200,000 return requests/day، پیک 4,000 وضعیت رویداد/s و 10,000 query/s. |
| SLO | p95 ایجاد RMA زیر 300ms. p99 sync رویداد carrier زیر 60s. عملیات مالی و موجودی هر item یکتا. |
| Core Invariant | refunded quantity از مقدار خرید مجاز بیشتر نشود. restock فقط پس از inspection تأییدشده و stock update unique. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Return Workflow`، C4 برای `Disposition Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Reverse Logistics and Return Management](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Customer | Person | Requests return and tracks status |
| Warehouse Inspector | Person | Records condition and disposition |
| Carrier | External System | Transports return parcel |
| Order and Payment System | External System | Verifies order and refunds |
| Inventory System | External System | Restocks approved items |
| Reverse Logistics and Return Management | Software System | Return lifecycle, inspection, refund and restock |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Customer | Reverse Logistics and Return Management | Requests and tracks return |
| 2 | Warehouse Inspector | Reverse Logistics and Return Management | Records inspection |
| 3 | Reverse Logistics and Return Management | Carrier | Creates and tracks return label |
| 4 | Reverse Logistics and Return Management | Order and Payment System | Checks eligibility and refunds |
| 5 | Reverse Logistics and Return Management | Inventory System | Restocks approved items |

### C2 — Container Diagram

</div>

![C2 — Reverse Logistics and Return Management](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Return API | Spring Boot | RMA and inspection endpoints |
| Return DB | PostgreSQL | Item state and operations |
| Return Event Stream | Kafka | Durable carrier and inspection events |
| Return Workflow | Java Worker | Coordinates refund and restock |
| Carrier Adapter | Java Worker | Creates label and receives status |

#### تصمیم و مسیر طراحی

- eligibility و مقدار return در order line reserve شود. return item state مستقل باشد.
- پس از receipt و inspection نسخه‌دار، disposition policy محاسبه شود.
- refund/restock با operation ID و نتیجه قطعی ثبت شوند. unknown query و reconciliation.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Customer | Return API | RMA and status / HTTPS |
| 2 | Warehouse Inspector | Return API | Inspection / HTTPS |
| 3 | Return API | Return DB | Commits request / SQL |
| 4 | Return API | Order and Payment System | Order eligibility / HTTPS |
| 5 | Carrier Adapter | Return DB | Claims label and tracking / SQL |
| 6 | Carrier Adapter | Carrier | Creates and checks label / HTTPS |
| 7 | Return DB | Return Event Stream | Outbox / CDC |
| 8 | Return Event Stream | Return Workflow | Consumes / Kafka |
| 9 | Return Workflow | Return DB | Records item transition / SQL |
| 10 | Return Workflow | Order and Payment System | Refund and status / HTTPS |
| 11 | Return Workflow | Inventory System | Restock operation / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Return Workflow`.

</div>

![C3 — Reverse Logistics and Return Management](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Return Event Handler | Java | Consumes item change |
| Return Coordinator | Java | Runs item lifecycle |
| Disposition Policy | Java | Chooses refund and restock action |
| Refund Adapter | HTTP Client | Submits idempotent refund |
| Inventory Adapter | HTTP Client | Submits idempotent restock |
| Return Repository | Java / JDBC | CAS updates state and effects |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Return Event Stream | Return Event Handler | Kafka |
| 2 | Return Event Handler | Return Coordinator | Handles event |
| 3 | Return Coordinator | Disposition Policy | Evaluates inspection |
| 4 | Return Coordinator | Refund Adapter | Refunds eligible amount |
| 5 | Refund Adapter | Order and Payment System | HTTPS |
| 6 | Return Coordinator | Inventory Adapter | Restocks eligible item |
| 7 | Inventory Adapter | Inventory System | HTTPS |
| 8 | Return Coordinator | Return Repository | Commits transition |
| 9 | Return Repository | Return DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Disposition Policy`. نوع `DispositionPolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Reverse Logistics and Return Management](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DispositionPolicy` | class | Evaluates inspection and contract |
| `ReturnItem` | class | Return item |
| `InspectionResult` | class | Evidence |
| `ItemDisposition` | class | Actions |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `DispositionPolicy` | `ReturnItem` | checks |
| `DispositionPolicy` | `InspectionResult` | applies |
| `DispositionPolicy` | `ItemDisposition` | returns |

### ERD — Logical Data Model

</div>

![ERD — Reverse Logistics and Return Management](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `RETURN_CASE` | `PK id`, `order_id`, `customer_ref`, `state`, `version` | RMA |
| `RETURN_ITEM` | `PK id`, `FK return_id`, `order_line_id`, `quantity`, `state` | Item aggregate |
| `INSPECTION` | `PK id`, `FK return_item_id`, `revision`, `condition`, `received_qty` | Evidence |
| `RETURN_EFFECT` | `PK operation_id`, `FK return_item_id`, `kind`, `quantity`, `state`, `external_ref` | Refund or restock |
| `RETURN_LABEL` | `PK id`, `FK return_id`, `carrier_ref`, `state` | Parcel label |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `RETURN_CASE` | `RETURN_ITEM` | 1 : 1..* |
| `RETURN_CASE` | `RETURN_LABEL` | 1 : 0..* |
| `RETURN_ITEM` | `INSPECTION` | 1 : 0..* |
| `RETURN_ITEM` | `RETURN_EFFECT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

سقف return/refund در سطح order line authoritative. operation ID per item/action/revision. refund و restock مستقل و قابل reconcile.

### قراردادهای API و Integration

`POST /returns`، `POST /returns/{id}/inspections`، `POST /returns/{id}:approve-refund`، `GET /returns/{id}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر carrier یک parcel را دو بار گزارش کند، event ID تکراری رد می‌شود. inspection و اثرهای مالی per item با operation ثابت reconcile می‌شوند. |
| Security / Privacy | ownership سفارش، نقش inspector، کنترل tamper و audit disposition، tokenized payment ref. |
| SLIs & Monitoring | RMA age، received not inspected، refund unknown، restock mismatch و return cap conflict. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| partial received | فقط تعداد تأییدشده refund/restock شود. |
| refund timeout | همان operation بازیابی شود. |
| repeat inspection | revision قدیمی effect جدید تولید نکند. |

### سؤال دفاع معماری Technical Team Lead

شکست restock بعد از refund موفق چه می‌شود؟

**پاسخ پیشنهادی**

refund معتبر به‌صورت مستقل حفظ و restock با همان operation retry/reconcile می‌شود. وضعیت پرونده تا تعیین تکلیف کامل به اپراتور نمایش داده می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Per-item durable returns workflow with inspection-controlled effects

کنترل جزئیات مرجوعی و جلوگیری duplicate اثر مالی/موجودی.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
