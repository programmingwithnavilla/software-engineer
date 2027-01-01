<div dir="rtl">

# 62 — Subscription Billing and Proration

**سامانه صورتحساب اشتراک و محاسبه تناسبی** — Billing periods, plan change, immutable charge

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

سرویس SaaS با طرح ماهانه/سالانه باید ارتقا، تنزل، لغو، تمدید و مصرف را محاسبه کند. مبلغ تغییر میان‌دوره باید بر زمان و نسخه قیمت قابل بازتولید باشد.

### مرز سامانه

نرخ‌گذاری تجاری plan و امضای قرارداد مالی خارج از engine billing است.

### نیازمندی‌های عملکردی

- ثبت subscription و plan price version با effective time
- محاسبه proration برای تغییر plan و credit/debit دوره
- ایجاد invoice دوره با billing run یکتا
- ارسال charge به پرداخت و reconciliation وضعیت نامعلوم

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 5M subscription فعال، پیک 1,000 plan-change/s و 10,000 billing item/s در موج پایان ماه. |
| SLO | p95 تغییر plan زیر 250ms. batch ماهانه برای 5M اشتراک زیر 4h در ظرفیت تمرینی. duplicate invoice صفر. |
| Core Invariant | هر subscription/period/charge-kind یک اثر مالی قطعی داشته باشد. invoice صادره immutable و rounding deterministic است. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Billing Worker`، C4 برای `Proration Calculator`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Subscription Billing and Proration](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Subscriber | Person | Changes plan and views invoice |
| Finance Operator | Person | Manages billing cycles |
| Payment Service | External System | Collects invoice payment |
| Subscription Billing and Proration | Software System | Billing periods, plan change, immutable charge |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Subscriber | Subscription Billing and Proration | Manages subscription |
| 2 | Finance Operator | Subscription Billing and Proration | Runs and audits billing |
| 3 | Subscription Billing and Proration | Payment Service | Requests invoice charge |

### C2 — Container Diagram

</div>

![C2 — Subscription Billing and Proration](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Subscription API | Spring Boot | Subscription and plan transitions |
| Billing DB | PostgreSQL | Plans subscriptions invoices |
| Billing Worker | Java Worker | Calculates charges and invoices |
| Billing Queue | Kafka | Durable scheduled items |
| Payment Adapter | Java Worker | Collects or reconciles charge |

#### تصمیم و مسیر طراحی

- هر plan change effective time و old/new price id داشته باشد.
- proration بر interval باقی‌مانده و policy rounding محاسبه و lineهای credit/debit ذخیره شوند.
- Invoice unique operation و charge idempotent. payment unknown با استعلام حل شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Subscriber | Subscription API | Change plan and invoice / HTTPS |
| 2 | Finance Operator | Subscription API | Runs billing / HTTPS |
| 3 | Subscription API | Billing DB | Commits subscription changes / SQL |
| 4 | Billing DB | Billing Queue | Outbox / CDC |
| 5 | Billing Queue | Billing Worker | Billing items / Kafka |
| 6 | Billing Worker | Billing DB | Commits invoice and lines / SQL |
| 7 | Payment Adapter | Billing DB | Claims invoice charge / SQL |
| 8 | Payment Adapter | Payment Service | Collects and queries / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Billing Worker`.

</div>

![C3 — Subscription Billing and Proration](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Billing Item Handler | Java | Consumes subscription period |
| Invoice Service | Java | Coordinates invoice assembly |
| Proration Calculator | Java | Computes interval-weighted adjustment |
| Price Resolver | Java | Loads pinned price timeline |
| Invoice Repository | Java / JDBC | Commits immutable invoice |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Billing Queue | Billing Item Handler | Kafka |
| 2 | Billing Item Handler | Invoice Service | Runs billing item |
| 3 | Invoice Service | Price Resolver | Loads plan intervals |
| 4 | Price Resolver | Invoice Repository | Reads prices |
| 5 | Invoice Service | Proration Calculator | Computes prorated lines |
| 6 | Invoice Service | Invoice Repository | Commits invoice and effect |
| 7 | Invoice Repository | Billing DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Proration Calculator`. نوع `ProrationCalculator` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Subscription Billing and Proration](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ProrationCalculator` | class | Computes exact interval adjustments |
| `PlanChange` | class | Change snapshot |
| `BillingPeriod` | class | Period semantics |
| `ProrationResult` | class | Balanced lines |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `ProrationCalculator` | `PlanChange` | uses |
| `ProrationCalculator` | `BillingPeriod` | allocates |
| `ProrationCalculator` | `ProrationResult` | returns |

### ERD — Logical Data Model

</div>

![ERD — Subscription Billing and Proration](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `PLAN_PRICE` | `PK id`, `plan_id`, `version`, `amount_minor`, `currency`, `effective_at` | Immutable price |
| `SUBSCRIPTION` | `PK id`, `customer_id`, `state`, `current_price_id`, `version` | Subscription |
| `PLAN_CHANGE` | `PK id`, `FK subscription_id`, `FK old_price_id`, `FK new_price_id`, `effective_at` | Change timeline |
| `INVOICE` | `PK id`, `FK subscription_id`, `billing_period`, `kind`, `UQ operation_id`, `total_minor`, `state` | Issued invoice |
| `INVOICE_LINE` | `PK invoice_id + line_no`, `FK invoice_id`, `FK price_id`, `amount_minor` | Charge evidence |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `PLAN_PRICE` | `SUBSCRIPTION` | 1 : 0..* |
| `SUBSCRIPTION` | `PLAN_CHANGE` | 1 : 0..* |
| `SUBSCRIPTION` | `INVOICE` | 1 : 0..* |
| `INVOICE` | `INVOICE_LINE` | 1 : 1..* |
| `PLAN_PRICE` | `INVOICE_LINE` | 1 : 0..* |

#### قیود داده و مرز سازگاری

unique subscription_id/period/kind طبق semantics. interval UTC یا billing timezone قرارداد و سیاست rounding مشخص. تغییر مالی با adjustment line.

### قراردادهای API و Integration

`POST /subscriptions`، `POST /subscriptions/{id}:change-plan`، `POST /billing-runs`، `GET /invoices/{id}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر payment پس از dispatch timeout کند، invoice در pending collection است و worker همان reference را استعلام می‌کند. retry تازه اثر تازه نیست. |
| Security / Privacy | کنترل مالکیت subscription، تفکیک تغییر قیمت و تأیید، secret پرداخت محدود و audit. |
| SLIs & Monitoring | invoice duplicate invariant، billing lag، proration mismatch، unknown payment، retry queue. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| mid-period upgrade | credit و debit با expected golden data برابر باشند. |
| retry billing | invoice/charge جدید ساخته نشود. |
| capacity | 5M subscriptions در 4h پردازش شود. |

### سؤال دفاع معماری Technical Team Lead

اگر کاربران در همان ثانیه چند بار plan را تغییر دهند، چگونه نرخ محاسبه می‌شود؟

**پاسخ پیشنهادی**

انتقال‌ها با ترتیب state version و effective time ثبت می‌شوند. timeline deterministic و duplicate operation کنترل می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Versioned subscription timeline with immutable period invoices

تاریخچه مالی و قابلیت اجرای مجدد batch.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
