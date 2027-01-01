<div dir="rtl">

# 21 — Chargeback and Dispute Management

**مدیریت اعتراض و بازگشت اجباری وجه** — چرخه پرونده، مهلت پاسخ و ثبت مالی

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

پذیرندگان باید اعتراض به پرداخت را دریافت، شواهد ارسال و نتیجه را پیگیری کنند. رویدادهای شبکه پرداخت ممکن است تکراری، دیرهنگام یا خارج از ترتیب باشند.

**نیازمندی‌های عملکردی**

- دریافت dispute، reason code، مبلغ و مهلت پاسخ از چند پردازشگر.
- جمع‌آوری شواهد، کنترل نسخه، ارسال قبل از deadline و نمایش timeline.
- مدیریت وضعیت از OPEN تا WON/LOST/EXPIRED و ثبت اصلاح مالی از طریق دفتر کل.
- صف کار برای اپراتور و گزارش ریسک و مهلت‌های نزدیک.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability دریافت رویداد 99.99%. p95 ثبت durable رویداد زیر 250ms.
- p99 اعلان پرونده جدید زیر 60s و هشدار مهلت حداقل 24h پیش از موعد در پرونده‌های دارای زمان کافی.
- اثر مالی هر تصمیم با business key یکتا اعمال شود.
- بار پیک تمرینی 3,600 Read/s برای پرونده، timeline و صف اپراتور و 1,200 Write/s برای رویداد پردازشگر یا رخداد گردش کار.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Dispute Worker`، نمودار Class برای `Transition Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Chargeback and Dispute Management](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Merchant Analyst | Person | Reviews disputes and evidence |
| Payment Processor | External System | Sends dispute lifecycle events |
| Ledger | External System | Posts financial adjustments |
| Notification Service | External System | Delivers dispute deadline reminders |
| Chargeback and Dispute Management | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Merchant Analyst | Chargeback and Dispute Management | Reviews and submits evidence |
| 2 | Payment Processor | Chargeback and Dispute Management | Delivers dispute events |
| 3 | Chargeback and Dispute Management | Payment Processor | Submits evidence and checks status |
| 4 | Chargeback and Dispute Management | Ledger | Posts unique adjustments |
| 5 | Chargeback and Dispute Management | Notification Service | Requests deadline reminders |

## C2 — Container

</div>

![C2 — Chargeback and Dispute Management](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Dispute API | Spring Boot | Case and evidence endpoints |
| Event Intake | Spring Boot | Durable event inbox |
| Dispute Worker | Java Worker | Applies lifecycle events |
| Dispute DB | PostgreSQL | Cases, inbox, outbox |
| Evidence Store | Object Storage | Versioned evidence |
| Event Stream | Kafka | Partitioned case events |

**دلیل انتخاب معماری**

Webhook Intake ابتدا inbox و outbox را در یک تراکنش ثبت و پاسخ موفق می‌دهد. Queue بر اساس dispute_id ترتیب رویدادهای قابل ترتیب را حفظ می‌کند. State Machine نسخه و قوانین شبکه را بررسی می‌کند. Deadline Scheduler در Dispute Worker پرونده‌ها را از ایندکس state/due_at پیدا می‌کند. Ledger Adapter دستور مالی idempotent ارسال می‌کند و نتیجه را reconcile می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Merchant Analyst | Dispute API | Case operations / HTTPS |
| 2 | Payment Processor | Event Intake | Signed callback / HTTPS |
| 3 | Event Intake | Dispute DB | Commits inbox and outbox / SQL |
| 4 | Dispute DB | Event Stream | Publishes outbox / CDC |
| 5 | Event Stream | Dispute Worker | Dispute event / Kafka |
| 6 | Dispute Worker | Dispute DB | Updates lifecycle / SQL |
| 7 | Dispute API | Dispute DB | Reads and records review / SQL |
| 8 | Dispute API | Evidence Store | Stores evidence / HTTPS |
| 9 | Dispute Worker | Payment Processor | Submits and reconciles / HTTPS |
| 10 | Dispute Worker | Ledger | Adjustment / HTTPS |
| 11 | Dispute Worker | Notification Service | Requests reminder / HTTPS |

## C3 — Component

Container انتخاب‌شده `Dispute Worker`.

</div>

![C3 — Chargeback and Dispute Management](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Event Handler | Java | Consumes durable case event |
| Dispute Service | Java | Coordinates transition and effect |
| Transition Policy | Java | Checks version and allowed state |
| Dispute Repository | Java / JDBC | Loads and commits case |
| Ledger Adapter | HTTP Client | Idempotent adjustment |
| Processor Adapter | HTTP Client | Submits evidence and checks receipt |
| Deadline Scheduler | Java | Finds approaching case deadlines |
| Notification Adapter | HTTP Client | Delivers unique reminder |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Event Stream | Event Handler | Consumes event |
| 2 | Event Handler | Dispute Service | Handles event |
| 3 | Dispute Service | Transition Policy | Evaluates transition |
| 4 | Dispute Service | Dispute Repository | Commits transition + outbox |
| 5 | Dispute Repository | Dispute DB | SQL |
| 6 | Dispute Service | Ledger Adapter | Posts committed operation |
| 7 | Dispute Service | Processor Adapter | Checks external status |
| 8 | Ledger Adapter | Ledger | HTTPS |
| 9 | Processor Adapter | Payment Processor | HTTPS |
| 10 | Deadline Scheduler | Dispute Repository | Queries due cases |
| 11 | Deadline Scheduler | Notification Adapter | Requests unique reminder |
| 12 | Notification Adapter | Notification Service | HTTPS |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Transition Policy`. کلاس `TransitionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Chargeback and Dispute Management](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `TransitionPolicy` | class | Validates lifecycle and sequence |
| `DisputeState` | class | Current persisted state |
| `ProviderEvent` | class | Incoming event |
| `Transition` | class | Deterministic outcome |

## طراحی دیتابیس — ERD

</div>

![ERD — Chargeback and Dispute Management](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `DISPUTE` | Case aggregate |
| `PROVIDER_EVENT` | Deduplicated incoming event |
| `EVIDENCE` | Evidence revision |
| `LEDGER_INSTRUCTION` | Idempotent financial effect |

**قیدهای مهم داده**

شناسه پرونده به‌ازای processor و external_id یکتا است. انتقال و outbox در یک تراکنش انجام می‌شوند. operation_id فقط یک بار در Ledger اعمال می‌شود.

**API پیشنهادی**

`POST /provider-events`، `POST /disputes/{id}/evidence`، `POST /disputes/{id}/submit (Idempotency-Key)`، `GET /disputes?due_before=...&cursor=...`. submit بعد از گذشت مهلت براساس سیاست برگشت خطای `409` دارد.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | ترتیب محلی event تضمین کافی برای sequence پردازشگر نیست. رویداد قدیمی را با source version تشخیص دهید و در ابهام snapshot معتبر استعلام شود. ارسال شواهد با timeout باید با رسید شبکه آشتی داده شود. |
| Security / Privacy | تفکیک نقش ثبت و تأیید شواهد. ماسک اطلاعات کارت و داده مشتری. محدودیت دسترسی پذیرنده و audit هر نسخه. |
| Observability / Testing | تعداد پرونده نزدیک مهلت، oldest unprocessed event، وضعیت نامعلوم ارسال و مغایرت ledger. تست callback duplicate، تغییر deadline و قطع ledger. |
| Scalability / Trade-off | ثبت timeline افزایشی برای audit و بازسازی مفید است. state عملیاتی در جدول snapshot با تراکنش به‌روز شود تا صف کار ارزان بماند. |

## سؤال تکمیلی Technical Team Lead

اگر نتیجه LOST دو مرتبه برسد، آیا دو بار کسر وجه می‌کنیم؟

**پاسخ پیشنهادی**

خیر. از شناسه transition و operation_id پایدار استفاده می‌شود. تکرار پیام همان نتیجه قبلی ledger را برمی‌گرداند و replay اثر جدید ندارد.

**برنامه اجرا و مسئولیت تیم‌ها**

قرارداد رویداد و ماتریس state با تیم مالی تعریف شود. rollout ابتدا پردازش shadow رویدادها و مقایسه نتیجه، سپس ارسال واقعی شواهد.

[بازگشت به فهرست](../../README.md)

</div>
