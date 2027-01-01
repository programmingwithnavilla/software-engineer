<div dir="rtl">

# 65 — Card Authorization and Holds

**سامانه مجوز کارت و رزرو مبلغ** — Available balance, partial capture, expiry

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

پرداخت کارت ابتدا authorization و hold مبلغ ایجاد می‌کند. پذیرنده ممکن است بعداً capture کامل/جزئی یا reversal انجام دهد. موجودی قابل مصرف و اثر ledger باید درست باقی بماند.

### مرز سامانه

قواعد interchange، قرارداد شبکه کارت و clearing واقعی در این تمرین فرضی است.

### نیازمندی‌های عملکردی

- پذیرش authorization با reference و مبلغ
- کنترل spendable balance و reserve اتمیک
- partial/multiple capture طبق قرارداد، reversal و expiry
- برگشت نتیجه قبلی برای پیام‌های تکراری و reconciliation شبکه

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 40,000 authorization/s و 10,000 capture/reversal/s پیک. بار کارت‌های داغ skew دارد. |
| SLO | p99 authorization داخلی زیر 100ms. Availability هدف 99.99%. هیچ reserve بیش از available مجاز صادر نشود. |
| Core Invariant | hold amount = remaining + captured + released طبق وضعیت. مجموع مصرف و hold از limit مجاز تجاوز نکند. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Authorization API`، C4 برای `Hold Transition Guard`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Card Authorization and Holds](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Card Network | External System | Sends authorization and clearing |
| Account Ledger | External System | Posts authoritative monetary effects |
| Card Operations | Person | Reviews unknown and expiry |
| Card Authorization and Holds | Software System | Available balance, partial capture, expiry |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Card Network | Card Authorization and Holds | Requests authorization and capture |
| 2 | Card Authorization and Holds | Account Ledger | Reserves and posts monetary effects |
| 3 | Card Operations | Card Authorization and Holds | Tracks exceptions |

### C2 — Container Diagram

</div>

![C2 — Card Authorization and Holds](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Authorization API | Java Service | Accepts card operations |
| Authorization DB | PostgreSQL | Holds and operations |
| Balance Authority Adapter | Java Service | Atomically reserves or posts funds |
| Hold Expiry Worker | Java Worker | Releases eligible holds |
| Reconciliation Worker | Java Worker | Resolves network differences |

#### تصمیم و مسیر طراحی

- operation ID ثابت پیش از درخواست ledger ذخیره شود.
- ledger رزرو و available را اتمیک کنترل کند. capture/reverse به همان hold و remaining معتبر وابسته باشد.
- timeout unknown با query همان effect حل شود. expiry در ledger تحت انتقال معتبر release گردد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Card Network | Authorization API | Authorize capture reverse / TLS |
| 2 | Card Operations | Authorization API | Case review / HTTPS |
| 3 | Authorization API | Authorization DB | Commits intent and state / SQL |
| 4 | Authorization API | Balance Authority Adapter | Reserve or capture / gRPC |
| 5 | Balance Authority Adapter | Account Ledger | Idempotent atomic operation / TLS |
| 6 | Hold Expiry Worker | Authorization DB | Claims expiry / SQL |
| 7 | Hold Expiry Worker | Balance Authority Adapter | Releases hold / gRPC |
| 8 | Reconciliation Worker | Authorization DB | Loads unknown / SQL |
| 9 | Reconciliation Worker | Card Network | Queries network / TLS |
| 10 | Reconciliation Worker | Balance Authority Adapter | Checks effect / gRPC |

### C3 — Component Diagram

Container انتخاب‌شده `Authorization API`.

</div>

![C3 — Card Authorization and Holds](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Authorization Handler | Java | Validates message reference |
| Hold Service | Java | Coordinates durable operation |
| Hold Transition Guard | Java | Checks remaining and state |
| Balance Adapter Client | gRPC Client | Executes atomic money effect |
| Hold Repository | Java / JDBC | CAS persists operation |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Card Network | Authorization Handler | TLS |
| 2 | Card Operations | Authorization Handler | HTTPS |
| 3 | Authorization Handler | Hold Service | Handles money operation |
| 4 | Hold Service | Hold Transition Guard | Checks state and amount |
| 5 | Hold Service | Balance Adapter Client | Requests unique effect |
| 6 | Balance Adapter Client | Balance Authority Adapter | gRPC |
| 7 | Hold Service | Hold Repository | Persists outcome |
| 8 | Hold Repository | Authorization DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Hold Transition Guard`. نوع `HoldTransitionGuard` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Card Authorization and Holds](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `HoldTransitionGuard` | class | Protects remaining authorization |
| `HoldState` | class | Current hold |
| `CardOperation` | class | Requested effect |
| `TransitionDecision` | class | Validated transition |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `HoldTransitionGuard` | `HoldState` | checks |
| `HoldTransitionGuard` | `CardOperation` | validates |
| `HoldTransitionGuard` | `TransitionDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Card Authorization and Holds](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `AUTHORIZATION` | `PK id`, `UQ network_ref`, `account_ref`, `currency`, `authorized_minor`, `remaining_minor`, `state`, `version` | Hold lifecycle |
| `CARD_OPERATION` | `PK operation_id`, `FK authorization_id`, `UQ network_operation_ref`, `kind`, `amount_minor`, `state` | Capture/reversal intent |
| `LEDGER_EFFECT` | `PK effect_id`, `FK operation_id`, `ledger_ref`, `state` | Idempotent monetary effect |
| `NETWORK_EVENT` | `PK event_id`, `FK authorization_id`, `event_kind`, `payload_hash` | Incoming evidence |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `AUTHORIZATION` | `CARD_OPERATION` | 1 : 0..* |
| `CARD_OPERATION` | `LEDGER_EFFECT` | 1 : 0..* |
| `AUTHORIZATION` | `NETWORK_EVENT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

authoritative spendable balance در Ledger تحت عملیات اتمیک. state local پس از قطعی outcome reconcile شود. partial capture مجموع از authorized amount بیشتر نشود.

### قراردادهای API و Integration

`POST /authorizations`، `POST /authorizations/{id}/captures`، `POST /authorizations/{id}:reverse`، `GET /accounts/{id}/available`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر ledger hold موفق شود و پاسخ timeout گردد، operation unknown است. authorization تازه با شناسه قبلی query می‌شود و نتیجه قطعی بازگردانده می‌شود. |
| Security / Privacy | tokenized card reference، TLS و کنترل نقش مالی، log بدون PAN/secret، replay protection. |
| SLIs & Monitoring | authorization latency، available invariant، late capture، unknown ledger effects و expiry lag. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| concurrent auth | available کمتر از صفر نشود. |
| partial capture duplicate | اثر مالی دوباره ایجاد نشود. |
| expiry vs capture | state one-winner و reconcile deterministic باشد. |

### سؤال دفاع معماری Technical Team Lead

بعد از expiry آیا capture دیررس را روی hold قبلی اعمال کنیم؟

**پاسخ پیشنهادی**

به قرارداد شبکه و سیاست دامنه بستگی دارد. hold منقضی مستقیماً احیا نشود. late capture مسیر reconciliation یا عملیات مجاز مستقل دارد.

### Architecture Decision Record

**تصمیم محوری** — Authoritative balance reservation with durable hold state machine

کنترل spendable balance و idempotency مالی.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
