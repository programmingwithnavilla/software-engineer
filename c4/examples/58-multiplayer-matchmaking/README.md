<div dir="rtl">

# 58 — Multiplayer Game Matchmaking

**سامانه همتاسازی بازیکنان چندنفره** — Fairness, queue partition, atomic match claims

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

بازیکنان یا partyها برای بازی آنلاین درخواست match بر اساس مهارت، منطقه و mode می‌دهند. سیستم باید گروه‌های معتبر تشکیل دهد و session server تخصیص دهد.

### مرز سامانه

گیم‌پلی و synchronization دنیای بازی پس از تخصیص server خارج از matchmaker است.

### نیازمندی‌های عملکردی

- ورود یا خروج queue با party و constraints
- جست‌وجوی candidate با skill window و latency region
- claim اتمیک ticketهای match و تخصیص server
- پذیرش بازیکن، timeout و requeue کنترل‌شده

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 300,000 ticket فعال، پیک 15,000 enqueue/cancel/s و 3,000 match proposal/s. |
| SLO | p95 enqueue زیر 100ms. match wait هدف p95 <30s برای modeهای پرجمعیت و کیفیت skill/region طبق policy. |
| Core Invariant | هر ticket فعال حداکثر در یک match قطعی باشد. party نباید نصف شود مگر policy صریح اجازه دهد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Match Worker`، C4 برای `Match Eligibility Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Multiplayer Game Matchmaking](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Player Client | External System | Queues party and accepts match |
| Game Session Allocator | External System | Allocates game server |
| Game Operator | Person | Configures skill and region rules |
| Multiplayer Game Matchmaking | Software System | Fairness, queue partition, atomic match claims |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Player Client | Multiplayer Game Matchmaking | Enqueues and accepts matches |
| 2 | Multiplayer Game Matchmaking | Game Session Allocator | Requests game server |
| 3 | Game Operator | Multiplayer Game Matchmaking | Manages matching policy |

### C2 — Container Diagram

</div>

![C2 — Multiplayer Game Matchmaking](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Match API | Go Service | Queue and acceptance operations |
| Ticket Index | Redis Sorted Sets | Searchable skill region tickets |
| Match Worker | Go Worker | Builds and claims proposals |
| Match State DB | PostgreSQL | Authoritative ticket and match |
| Allocation Worker | Go Worker | Reserves game server |

#### تصمیم و مسیر طراحی

- queue بر mode و region hash و skill range index شود.
- window skill با wait تحت policy افزایش یابد. party به‌عنوان واحد candidate.
- DB همه ticketها را در ترتیب ثابت claim کند. allocation و acceptance با attempt id و expiry کنترل شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Player Client | Match API | Enqueue or accept / HTTPS |
| 2 | Game Operator | Match API | Policy updates / HTTPS |
| 3 | Match API | Match State DB | Commits ticket / SQL |
| 4 | Match API | Ticket Index | Updates projection / RESP |
| 5 | Match Worker | Ticket Index | Searches candidates / RESP |
| 6 | Match Worker | Match State DB | Claims tickets atomically / SQL |
| 7 | Allocation Worker | Match State DB | Claims match / SQL |
| 8 | Allocation Worker | Game Session Allocator | Requests server / gRPC |

### C3 — Component Diagram

Container انتخاب‌شده `Match Worker`.

</div>

![C3 — Multiplayer Game Matchmaking](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Queue Scanner | Go | Selects partition candidates |
| Match Eligibility Policy | Go | Evaluates skill region and party |
| Team Builder | Go | Constructs valid roster |
| Claim Coordinator | Go | Commits all selected tickets |
| Match Repository | Go / SQL | Locks ticket versions |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Queue Scanner | Ticket Index | RESP |
| 2 | Queue Scanner | Match Eligibility Policy | Evaluates candidates |
| 3 | Match Eligibility Policy | Team Builder | Eligible roster set |
| 4 | Team Builder | Claim Coordinator | Proposes match |
| 5 | Claim Coordinator | Match Repository | Atomic claim |
| 6 | Match Repository | Match State DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Match Eligibility Policy`. نوع `MatchEligibilityPolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Multiplayer Game Matchmaking](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `MatchEligibilityPolicy` | class | Evaluates constraints |
| `MatchTicket` | class | Ticket |
| `QueueContext` | class | Policy context |
| `Eligibility` | class | Candidate decision |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `MatchEligibilityPolicy` | `MatchTicket` | evaluates |
| `MatchEligibilityPolicy` | `QueueContext` | applies |
| `MatchEligibilityPolicy` | `Eligibility` | returns |

### ERD — Logical Data Model

</div>

![ERD — Multiplayer Game Matchmaking](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `MATCH_TICKET` | `PK id`, `party_id`, `mode`, `skill`, `region`, `state`, `version` | Queue ticket |
| `MATCH` | `PK id`, `policy_version`, `state`, `server_ref`, `expires_at` | Match proposal |
| `MATCH_MEMBER` | `PK match_id + ticket_id`, `FK match_id`, `FK ticket_id`, `accept_state` | Roster |
| `ALLOC_ATTEMPT` | `PK id`, `FK match_id`, `operation_id`, `state` | Server allocation |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `MATCH` | `MATCH_MEMBER` | 1 : 1..* |
| `MATCH_TICKET` | `MATCH_MEMBER` | 1 : 0..* |
| `MATCH` | `ALLOC_ATTEMPT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

unique match membership فعال برای ticket. claim همه اعضا تحت تراکنش و version. stale index فقط candidate است. requeue بعد از timeout policy.

### قراردادهای API و Integration

`POST /match-tickets`، `POST /match-tickets/{id}:cancel`، `POST /matches/{id}:accept`، `GET /match-tickets/{id}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر server allocation timeout شود، match در pending می‌ماند و operation ID استعلام می‌شود. بعد از رد قطعی یا expiry، ticketها طبق policy requeue می‌شوند. |
| Security / Privacy | player identity و party proof، rate limit enqueue/cancel و محافظت از skill/rank خصوصی. |
| SLIs & Monitoring | queue wait by mode، match quality، claim conflict، allocation timeout و abandoned match. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| cancel vs claim | فقط یک نتیجه transition پذیرفته شود. |
| party atomicity | همه اعضای party در roster معتبر باقی بمانند. |
| peak | 15k enqueue/s و wait p95 در mode پرجمعیت <30s. |

### سؤال دفاع معماری Technical Team Lead

اگر ticket در index هنوز فعال ولی قبلاً cancel شده باشد؟

**پاسخ پیشنهادی**

claim با state و version authoritative رد می‌شود و roster تازه ساخته می‌شود. index تضمین عضویت نیست.

### Architecture Decision Record

**تصمیم محوری** — Searchable queue projection with atomic roster claim

موازنه کیفیت، انتظار و جلوگیری از duplicate match.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
