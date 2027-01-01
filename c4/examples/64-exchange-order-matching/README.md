<div dir="rtl">

# 64 — Exchange Order Matching Engine

**موتور تطبیق سفارش بازار** — Price-time priority, single sequencer, deterministic replay

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

یک بازار فرضی باید سفارش limit و market را دریافت، به ترتیب معتبر تطبیق و trade event قابل حسابرسی بسازد. قیمت و حجم book باید deterministic باشد.

### مرز سامانه

قیمت بازار، تطبیق خارج از instrument و post-trade settlement خارج از core matching است.

### نیازمندی‌های عملکردی

- پذیرش new/cancel order با request id و اعتبارسنجی
- تخصیص sequence per instrument
- matching بر price-time priority و تولید trade
- نمای order book و بازیابی state از log/snapshot

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | پیک 100,000 order/cancel/s در کل بازار، instrument داغ 20,000 command/s. trade fan-out مستقل. |
| SLO | p99 matching روی shard سالم زیر 2ms به‌جز API/network. p99 ack durable زیر 15ms. RPO صفر برای command ack شده در failure model تمرینی. |
| Core Invariant | sequence هر instrument یکتا، volume معامله از remaining order تجاوز نکند و replay همان trade IDs را بسازد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Instrument Matching Engine`، C4 برای `Price Time Matcher`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Exchange Order Matching Engine](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Trading Client | External System | Sends new and cancel orders |
| Market Data Subscriber | External System | Reads book and trade events |
| Risk Gateway | External System | Validates trading authorization |
| Exchange Order Matching Engine | Software System | Price-time priority, single sequencer, deterministic replay |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Trading Client | Exchange Order Matching Engine | Submits orders |
| 2 | Exchange Order Matching Engine | Risk Gateway | Checks pretrade permission |
| 3 | Exchange Order Matching Engine | Market Data Subscriber | Publishes market data |

### C2 — Container Diagram

</div>

![C2 — Exchange Order Matching Engine](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Order Gateway | Go Service | Validates and deduplicates commands |
| Instrument Matching Engine | Rust Service | Sequences and matches order book |
| Replicated Command Log | Durable Log | Committed command and effects |
| Book Snapshot Store | Object Storage | Recoverable engine snapshots |
| Market Data Publisher | Go Worker | Publishes ordered events |

#### تصمیم و مسیر طراحی

- هر command در instrument shard sequence ثابت دریافت کند.
- matcher deterministic بر price/time و quantity عمل کند. اثر trade با ID پایدار در journal commit شود. state و feed تنها تا committed watermark قابل مشاهده باشند.
- ack پس از durability. snapshot فقط از committed watermark. recovery replay از snapshot و log.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Trading Client | Order Gateway | New or cancel / FIX-like TCP |
| 2 | Order Gateway | Risk Gateway | Pretrade check / gRPC |
| 3 | Order Gateway | Instrument Matching Engine | Authorized command / RPC |
| 4 | Instrument Matching Engine | Replicated Command Log | Appends committed sequence / TCP |
| 5 | Instrument Matching Engine | Book Snapshot Store | Writes snapshot / HTTPS |
| 6 | Replicated Command Log | Market Data Publisher | Reads committed events / TCP |
| 7 | Market Data Publisher | Market Data Subscriber | Market data / stream |

### C3 — Component Diagram

Container انتخاب‌شده `Instrument Matching Engine`.

</div>

![C3 — Exchange Order Matching Engine](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Order Command Handler | Rust | Validates command id |
| Instrument Sequencer | Rust | Allocates monotonic sequence |
| Order Book State | Rust | Maintains bids and asks |
| Price Time Matcher | Rust | Applies matching rules |
| Journal Adapter | Rust | Commits ordered command and trades |
| Book Snapshotter | Rust | Persists recoverable state |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Order Gateway | Order Command Handler | RPC |
| 2 | Order Command Handler | Instrument Sequencer | Sequences command |
| 3 | Instrument Sequencer | Price Time Matcher | Applies command |
| 4 | Price Time Matcher | Order Book State | Reads and changes book |
| 5 | Price Time Matcher | Journal Adapter | Records effects before ack |
| 6 | Journal Adapter | Replicated Command Log | TCP |
| 7 | Book Snapshotter | Order Book State | Reads committed state |
| 8 | Book Snapshotter | Book Snapshot Store | HTTPS |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Price Time Matcher`. نوع `PriceTimeMatcher` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Exchange Order Matching Engine](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PriceTimeMatcher` | class | Matches by price and sequence |
| `OrderCommand` | class | Ordered input |
| `OrderBook` | class | Instrument state |
| `Trade` | class | Deterministic effect |
| `MatchResult` | class | State result |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `PriceTimeMatcher` | `OrderCommand` | applies |
| `PriceTimeMatcher` | `OrderBook` | mutates |
| `PriceTimeMatcher` | `MatchResult` | returns |
| `MatchResult` | `Trade` | contains |

### ERD — Logical Data Model

</div>

![ERD — Exchange Order Matching Engine](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `INSTRUMENT` | `PK id`, `tick_size`, `lot_size`, `state` | Trading partition |
| `ORDER_COMMAND` | `PK instrument_id + sequence`, `FK instrument_id`, `UQ client_id + client_command_id`, `client_order_id`, `command_kind`, `payload_hash` | Ordered log |
| `ORDER_STATE` | `PK order_id`, `FK instrument_id`, `side`, `price_ticks`, `remaining`, `status` | Book projection |
| `TRADE` | `PK trade_id`, `FK instrument_id`, `FK maker_order_id`, `FK taker_order_id`, `quantity`, `price_ticks`, `sequence` | Match effect |
| `BOOK_SNAPSHOT` | `PK instrument_id + sequence`, `FK instrument_id`, `object_uri`, `digest` | Checkpoint |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `INSTRUMENT` | `ORDER_COMMAND` | 1 : 0..* |
| `INSTRUMENT` | `ORDER_STATE` | 1 : 0..* |
| `INSTRUMENT` | `TRADE` | 1 : 0..* |
| `ORDER_STATE` | `TRADE` | 1 : 0..* |
| `INSTRUMENT` | `BOOK_SNAPSHOT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

قیمت بر tick و حجم بر lot یا integer. trade ID از instrument/sequence/match-index. log و state replay consistent. maker/taker FK جدا.

### قراردادهای API و Integration

`NewOrder(clientOrderId,instrument,side,quantity,price)`، `CancelOrder`، `GetBook(instrument)` و stream market data.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | Crash میان append و ack با query command_id و replay committed journal حل شود. اثر uncommitted منتشر نشود و engine fence تازه دریافت کند. |
| Security / Privacy | authenticated trading session، pretrade limits، anti-replay، audit immutable و کنترل دسترسی feed. |
| SLIs & Monitoring | sequence gap، order-book invariant، journal commit latency، hot instrument throughput و market feed lag. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| same price orders | sequence کوچک‌تر اول match شود. |
| crash after commit | replay trade ID و remaining یکسان بسازد. |
| load | 20k command/s hot shard با p99 match≤2ms. |

### سؤال دفاع معماری Technical Team Lead

دو سفارش با قیمت یکسان و timestamp برابر چطور اولویت می‌گیرند؟

**پاسخ پیشنهادی**

sequence معتبر به‌ازای instrument ترتیب قطعی ایجاد می‌کند. timestamp client مبنای نهایی priority نیست.

### Architecture Decision Record

**تصمیم محوری** — Single sequencer per instrument with deterministic matching and durable journal

حفظ اولویت زمانی و replay یکسان.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
