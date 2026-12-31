<div dir="rtl">

# 70 — EV Charging Session Orchestration

**سامانه مدیریت نشست شارژ خودروی برقی** — Connector ownership, offline meter, charge settlement

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

اپراتور ایستگاه شارژ باید connector قابل استفاده را به کاربر تخصیص دهد، آغاز/پایان شارژ را از دستگاه پیگیری و بر اساس داده کنتور و تعرفه نسخه‌دار محاسبه کند.

### مرز سامانه

کنترل سخت‌افزار شارژ، ایمنی برق و تعرفه واقعی ارائه‌دهنده خارج از کنترل نرم‌افزار نشست است.

### نیازمندی‌های عملکردی

- مشاهده connector status و درخواست start با شناسه یکتا
- رزرو/تأیید session با دستگاه و تشخیص offline
- دریافت meter readings با sequence و ثبت stop/final reading
- محاسبه تعرفه pinned و صدور charge قابل reconciliation

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 100,000 connector فعال با reading هر 15s تقریباً 6,667 sample/s متوسط. reconnect پیک 40,000 reading/s. |
| SLO | p95 پذیرش start زیر 250ms. p95 وضعیت device متصل زیر 5s. زمان پاسخ دستگاه و تکمیل پرداخت جدا اندازه‌گیری شود. |
| Core Invariant | یک connector حداکثر یک session active دارد. مبلغ بر reading معتبر و tariff version همان نشست محاسبه شود. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Session Worker`، C4 برای `Session Transition Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — EV Charging Session Orchestration](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Driver App | External System | Starts and tracks charging |
| Charging Station | External System | Controls connector and emits meter |
| Payment System | External System | Collects finalized charge |
| Station Operator | Person | Reviews station issues |
| EV Charging Session Orchestration | Software System | Connector ownership, offline meter, charge settlement |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Driver App | EV Charging Session Orchestration | Starts or stops charging |
| 2 | Charging Station | EV Charging Session Orchestration | Reports station and meter events |
| 3 | EV Charging Session Orchestration | Charging Station | Commands start and stop |
| 4 | EV Charging Session Orchestration | Payment System | Requests final charge |
| 5 | Station Operator | EV Charging Session Orchestration | Reviews session exceptions |

### C2 — Container Diagram

</div>

![C2 — EV Charging Session Orchestration](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Charging API | Spring Boot | Session and driver operations |
| Station Gateway | Go Service | Maintains device protocol connection |
| Meter Event Stream | Kafka | Durable meter and status events |
| Session Worker | Java Worker | Coordinates charging lifecycle |
| Charging DB | PostgreSQL | Sessions tariff and settlement |
| Meter Store | Time-series DB | Ordered measurement history |
| Billing Worker | Java Worker | Finalizes charge after meter validation |

#### تصمیم و مسیر طراحی

- connector تحت CAS lease/epoch و session_id reserve شود.
- دستگاه command id ثابت دریافت کند. نتیجه timeout در UNKNOWN و استعلام device باشد.
- meter sequence و final reading بررسی شود. billing با tariff pinned و operation id واحد اثر بگذارد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Driver App | Charging API | Start stop status / HTTPS |
| 2 | Station Operator | Charging API | Review / HTTPS |
| 3 | Charging API | Charging DB | Commits session intent / SQL |
| 4 | Charging Station | Station Gateway | Device event / TLS WebSocket |
| 5 | Station Gateway | Meter Event Stream | Appends events / Kafka |
| 6 | Meter Event Stream | Session Worker | Consumes / Kafka |
| 7 | Session Worker | Charging DB | CAS session transition / SQL |
| 8 | Session Worker | Station Gateway | Sends command / gRPC |
| 9 | Station Gateway | Charging Station | Start or stop command / TLS WebSocket |
| 10 | Session Worker | Meter Store | Stores readings / RPC |
| 11 | Billing Worker | Charging DB | Claims closed session / SQL |
| 12 | Billing Worker | Meter Store | Reads meter range / RPC |
| 13 | Billing Worker | Payment System | Idempotent charge / HTTPS |
| 14 | Charging DB | Meter Event Stream | Session command outbox / CDC |

### C3 — Component Diagram

Container انتخاب‌شده `Session Worker`.

</div>

![C3 — EV Charging Session Orchestration](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Station Event Handler | Java | Consumes meter and result event |
| Charging Coordinator | Java | Runs session state machine |
| Session Transition Policy | Java | Checks connector epoch and sequence |
| Station Command Adapter | gRPC Client | Issues unique command |
| Meter Repository | Java / TSDB Client | Deduplicates measurements |
| Session Repository | Java / JDBC | CAS persists state |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Meter Event Stream | Station Event Handler | Kafka |
| 2 | Station Event Handler | Charging Coordinator | Handles event |
| 3 | Charging Coordinator | Session Transition Policy | Evaluates session state |
| 4 | Charging Coordinator | Station Command Adapter | Sends fenced command |
| 5 | Station Command Adapter | Station Gateway | gRPC |
| 6 | Charging Coordinator | Meter Repository | Records reading |
| 7 | Meter Repository | Meter Store | RPC |
| 8 | Charging Coordinator | Session Repository | Commits transition |
| 9 | Session Repository | Charging DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Session Transition Policy`. نوع `SessionTransitionPolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — EV Charging Session Orchestration](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SessionTransitionPolicy` | class | Checks station event sequence |
| `ChargingState` | class | Active session |
| `StationEvent` | class | Device event |
| `Transition` | class | Next state |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `SessionTransitionPolicy` | `ChargingState` | checks |
| `SessionTransitionPolicy` | `StationEvent` | validates |
| `SessionTransitionPolicy` | `Transition` | returns |

### ERD — Logical Data Model

</div>

![ERD — EV Charging Session Orchestration](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `CONNECTOR` | `PK id`, `station_id`, `state`, `active_session_id`, `epoch` | Connector authority |
| `TARIFF_VERSION` | `PK id`, `station_group`, `rate_ref`, `currency`, `effective_at` | Pinned tariff |
| `CHARGING_SESSION` | `PK id`, `FK connector_id`, `FK tariff_id`, `driver_ref`, `state`, `epoch`, `start_at`, `stop_at` | Charging lifecycle |
| `METER_READING` | `PK session_id + sequence`, `FK session_id`, `energy_wh`, `observed_at` | Logical reading |
| `CHARGE_INTENT` | `PK operation_id`, `FK session_id`, `amount_minor`, `state` | Final monetary effect |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `CONNECTOR` | `CHARGING_SESSION` | 1 : 0..* |
| `TARIFF_VERSION` | `CHARGING_SESSION` | 1 : 0..* |
| `CHARGING_SESSION` | `METER_READING` | 1 : 0..* |
| `CHARGING_SESSION` | `CHARGE_INTENT` | 1 : 0..1 |

#### قیود داده و مرز سازگاری

unique active session per connector. meter sequence per session/device generation. charge فقط پس از stop و reading معتبر. reset یا missing meter به exception.

### قراردادهای API و Integration

`POST /charging-sessions`، `POST /charging-sessions/{id}:stop`، `POST /stations/{id}/meter-events:batch`، `GET /charging-sessions/{id}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | قطع شبکه ایستگاه در شارژ، session active/unknown می‌ماند. بعد از reconnect، event generation و reading gap بررسی و settlement فقط با evidence معتبر نهایی می‌شود. |
| Security / Privacy | device identity و TLS، scoped driver session، audit فرمان، عدم ذخیره اطلاعات پرداخت کامل. |
| SLIs & Monitoring | offline station، start unknown، meter gap، running session age، billing discrepancy و connector overlap. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| double start | فقط یک session connector فعال شود. |
| reconnect duplicate | sample تکراری انرژی را دو برابر نکند. |
| missing final reading | charge بدون valid proof نهایی نشود. |

### سؤال دفاع معماری Technical Team Lead

اگر ایستگاه stop را تأیید کند ولی آخرین meter reading نرسد چه می‌شود؟

**پاسخ پیشنهادی**

session وارد حالت settlement pending یا review می‌شود. مبلغ نهایی پس از reading معتبر یا تصمیم اصلاحی مجاز ثبت می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Durable charging session with fenced connector and versioned metering

جلوگیری از overlap و صورتحساب قابل بازتولید.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
