<div dir="rtl">

# 57 — Programmatic Advertising Auction

**حراج لحظه‌ای تبلیغات دیجیتال** — Deadline bidding, budget authorization, attribution

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

برای نمایش تبلیغ، چند bidder باید در مهلت کوتاه bid برگردانند. سرویس حراج بر اساس policy و اولویت قیمت برنده را انتخاب و مصرف بودجه را قابل ردیابی کند.

### مرز سامانه

نمایش creative و قرارداد تجاری تبلیغ‌دهنده خارج از auction engine است.

### نیازمندی‌های عملکردی

- دریافت auction request با context مجاز
- fan-out محدود به bidderهای واجدشرایط و deadline کوتاه
- انتخاب winner deterministic و reserve spend cap
- ثبت impression/click و settlement attribution با event_id

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 100,000 auction/s پیک و fan-out میانگین 5 bidder، حدود 500,000 outbound bid/s. |
| SLO | p95 auction زیر 80ms و hard deadline 120ms. Availability پاسخ معتبر یا no-bid هدف 99.99%. |
| Core Invariant | bid خارج deadline یا خارج policy وارد winner نشود. مصرف بودجه بیش از سقف authoritative مجاز نیست. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Auction API`، C4 برای `Winner Selector`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Programmatic Advertising Auction](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Publisher | External System | Requests ad decision |
| Advertiser Bidder | External System | Returns priced bid |
| Campaign Operator | Person | Manages campaign rules |
| Programmatic Advertising Auction | Software System | Deadline bidding, budget authorization, attribution |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Publisher | Programmatic Advertising Auction | Requests ad auction and reports display |
| 2 | Programmatic Advertising Auction | Advertiser Bidder | Requests eligible bids |
| 3 | Campaign Operator | Programmatic Advertising Auction | Manages campaign budget |

### C2 — Container Diagram

</div>

![C2 — Programmatic Advertising Auction](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Auction API | Go Service | Real-time fan-out and winner |
| Campaign API | Spring Boot | Campaign policy and limits |
| Eligibility Cache | Redis | Versioned campaign snapshot |
| Budget Service | Go Service | Atomic reservations |
| Campaign DB | PostgreSQL | Budget and charge state |
| Impression Stream | Kafka | Durable impression events |
| Attribution Worker | Java Worker | Finalizes charges |
| Attribution Intake | Go Service | Authenticates and accepts impression events |

#### تصمیم و مسیر طراحی

- deadline از ابتدای request ثابت باشد و هر bidder timeout محدود داشته باشد.
- رتبه‌بندی قواعد floor و tie-break را deterministic اعمال کند. candidate بعدی فقط در بودجه زمانی در دسترس.
- رزرو atomic budget قبل از پاسخ winner. impression یک بار commit و hold منقضی آزاد شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Publisher | Auction API | Auction / HTTPS |
| 2 | Auction API | Eligibility Cache | Loads eligibility / RESP |
| 3 | Auction API | Advertiser Bidder | Bid requests / HTTPS |
| 4 | Auction API | Budget Service | Reserves winner spend / gRPC |
| 5 | Budget Service | Campaign DB | Atomic reservation / SQL |
| 6 | Campaign Operator | Campaign API | Changes campaign / HTTPS |
| 7 | Campaign API | Campaign DB | Commits campaign / SQL |
| 8 | Campaign API | Eligibility Cache | Publishes policy / RESP |
| 9 | Publisher | Attribution Intake | Impressions and clicks / HTTPS |
| 10 | Attribution Intake | Impression Stream | Appends validated events / Kafka |
| 11 | Impression Stream | Attribution Worker | Consumes / Kafka |
| 12 | Attribution Worker | Campaign DB | Finalizes or releases / SQL |

### C3 — Component Diagram

Container انتخاب‌شده `Auction API`.

</div>

![C3 — Programmatic Advertising Auction](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Auction Handler | Go | Validates context and deadline |
| Bidder Selector | Go | Filters eligible bidders |
| Bid Fanout | Go / HTTP | Parallel calls with deadline |
| Winner Selector | Go | Deterministic ranking |
| Budget Client | gRPC Client | Reserves charge for winner |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Publisher | Auction Handler | HTTPS |
| 2 | Auction Handler | Bidder Selector | Selects eligible bidders |
| 3 | Bidder Selector | Eligibility Cache | RESP |
| 4 | Auction Handler | Bid Fanout | Collects within deadline |
| 5 | Bid Fanout | Advertiser Bidder | HTTPS |
| 6 | Auction Handler | Winner Selector | Ranks valid bids |
| 7 | Auction Handler | Budget Client | Attempts selected reservation |
| 8 | Budget Client | Budget Service | gRPC |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Winner Selector`. نوع `WinnerSelector` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Programmatic Advertising Auction](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `WinnerSelector` | class | Deterministic selection |
| `Bid` | class | Candidate |
| `AuctionContext` | class | Auction rules |
| `WinnerCandidate` | class | Ranked outcome |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `WinnerSelector` | `Bid` | filters and ranks |
| `WinnerSelector` | `AuctionContext` | applies |
| `WinnerSelector` | `WinnerCandidate` | returns |

### ERD — Logical Data Model

</div>

![ERD — Programmatic Advertising Auction](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `CAMPAIGN` | `PK id`, `policy_version`, `budget_minor`, `currency`, `state` | Campaign |
| `BUDGET_BUCKET` | `PK campaign_id + period`, `FK campaign_id`, `reserved_minor`, `used_minor`, `limit_minor` | Spend cap |
| `AUCTION` | `PK id`, `winner_campaign`, `policy_version`, `deadline`, `state` | Decision metadata |
| `SPEND_RESERVATION` | `PK id`, `FK campaign_id + period`, `FK auction_id`, `amount_minor`, `state`, `expires_at` | Spend hold |
| `IMPRESSION` | `PK event_id`, `FK auction_id`, `observed_at`, `state` | Attribution |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `CAMPAIGN` | `BUDGET_BUCKET` | 1 : 0..* |
| `BUDGET_BUCKET` | `SPEND_RESERVATION` | 1 : 0..* |
| `AUCTION` | `SPEND_RESERVATION` | 1 : 0..* |
| `AUCTION` | `IMPRESSION` | 1 : 0..* |

#### قیود داده و مرز سازگاری

winner فقط بعد از budget reserve معتبر. اگر impression نیامد TTL release. event_id و reservation id یکتا. قواعد قیمت و tie-break ثابت.

### قراردادهای API و Integration

`POST /auctions`، `POST /impressions`، `POST /clicks`، `GET /campaigns/{id}/spend`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر بودجه winner timeout دهد، نتیجه unknown استعلام می‌شود. تا تعیین تکلیف و وجود زمان، candidate بعدی بدون double reserve انتخاب نمی‌شود. |
| Security / Privacy | حداقل context مجاز، bidder identity، creative eligibility، محدودیت نرخ و عدم افشای داده شخصی خام. |
| SLIs & Monitoring | auction deadline miss، no-bid rate، fan-out latency، reserve rejects، duplicate impression و spend invariant. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| late bid | بعد از deadline برنده نشود. |
| last budget | دو auction هم‌زمان از سقف عبور نکنند. |
| load | 100k auction/s با p95 ≤80ms و no runaway fanout. |

### سؤال دفاع معماری Technical Team Lead

اگر bidder بالاترین قیمت را بعد از deadline بدهد، چه می‌شود؟

**پاسخ پیشنهادی**

حراج بسته شده است. bid دیررس فقط برای پایش ثبت می‌شود و نتیجه قبلی را تغییر نمی‌دهد.

### Architecture Decision Record

**تصمیم محوری** — Deadline-driven parallel bidding with atomic budget holds

پاسخ سریع و مصرف بودجه قابل حسابرسی.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
