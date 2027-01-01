<div dir="rtl">

# 23 — Cross-border Remittance

**حواله بین‌المللی و تبدیل ارز** — Quote زمان‌دار، FX، مسیر تسویه و نتیجه نامعلوم

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

یک اپلیکیشن حواله، نرخ و کارمزد قابل قبول برای زمان محدود ارائه می‌دهد، وجه مبدأ را رزرو و انتقال به شبکه مقصد را ردیابی می‌کند. پرداخت خارجی asynchronous و نرخ بازار متغیر است.

**نیازمندی‌های عملکردی**

- محاسبه Quote با ارز مبدأ/مقصد، نرخ، کارمزد و زمان اعتبار.
- ثبت transfer با Quote معتبر و رزرو وجه با شناسه یکتا.
- مسیر انتخاب شبکه مقصد، ارسال، دریافت تأیید و وضعیت قابل پیگیری.
- مدیریت رد، برگشت، انقضای Quote و مغایرت مبلغ تسویه.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability ایجاد Quote هدف 99.95%. p95 زیر 200ms با قیمت بازار معتبر.
- p95 پذیرش درخواست حواله زیر 500ms. زمان وصول وابسته به شبکه مقصد و جداگانه اندازه‌گیری شود.
- اصل مبلغ، کارمزد و گرد کردن مطابق Quote پذیرفته‌شده ثابت بمانند.
- بار پیک تمرینی 7,200 Read/s برای استعلام نرخ، Quote و وضعیت و 1,200 Write/s برای رخدادهای پایدار پذیرش/ارسال/تسویه.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Remittance Saga`، نمودار Class برای `Payout State Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Cross-border Remittance](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Sender | Person | Quotes and tracks transfer |
| FX Rate Provider | External System | Publishes currency rates |
| Ledger | External System | Reserves and posts funds |
| Payout Network | External System | Delivers funds to recipients |
| Cross-border Remittance | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Sender | Cross-border Remittance | Requests quote and remittance |
| 2 | Cross-border Remittance | FX Rate Provider | Reads FX rates |
| 3 | Cross-border Remittance | Ledger | Reserves and settles funds |
| 4 | Cross-border Remittance | Payout Network | Sends payout and checks status |
| 5 | Payout Network | Cross-border Remittance | Reports payout outcome |

## C2 — Container

</div>

![C2 — Cross-border Remittance](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Remittance API | Spring Boot | Quotes and transfer requests |
| Quote Service | Java Service | Prices time-bound quote |
| Remittance Saga | Java Worker | Coordinates reservation and payout |
| Transfer DB | PostgreSQL | Accepted quotes and transfers |
| Transfer Queue | Kafka | Durable transition events |
| Rate Cache | Redis | Timestamped FX rates |

**دلیل انتخاب معماری**

Rate Cache نرخ timestamped را می‌گیرد و Quote Service مبلغ دقیق را با decimal محاسبه و Quote زمان‌دار امضاشده صادر می‌کند. snapshot Quote هنگام پذیرش در DB ثبت می‌شود. Transfer API اعتبار Quote و رزرو ledger را با operation ID هماهنگ می‌کند. Saga پس از تأیید قطعی رزرو، payout می‌فرستد. Reconciliation Worker خروجی شبکه را با transfer و دفتر کل تطبیق می‌دهد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Sender | Remittance API | Requests / HTTPS |
| 2 | Remittance API | Quote Service | Prices / HTTPS |
| 3 | Quote Service | FX Rate Provider | Fetches rates / HTTPS |
| 4 | Quote Service | Rate Cache | Caches rates / RESP |
| 5 | Remittance API | Transfer DB | Accepts quote + outbox / SQL |
| 6 | Transfer DB | Transfer Queue | Publishes transition / CDC |
| 7 | Transfer Queue | Remittance Saga | Consumes / Kafka |
| 8 | Remittance Saga | Transfer DB | Updates state / SQL |
| 9 | Remittance Saga | Ledger | Reservation and settlement / HTTPS |
| 10 | Remittance Saga | Payout Network | Payout and status / HTTPS |
| 11 | Payout Network | Remittance API | Results / HTTPS |

## C3 — Component

Container انتخاب‌شده `Remittance Saga`.

</div>

![C3 — Cross-border Remittance](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Transition Consumer | Java | Consumes transfer event |
| Transfer Coordinator | Java | Runs durable saga |
| Payout State Policy | Java | Determines allowed next step |
| Ledger Adapter | HTTP Client | Reserves/releases funds |
| Payout Adapter | HTTP Client | Sends and queries payout |
| Transfer Repository | Java / JDBC | Commits state and operations |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Transfer Queue | Transition Consumer | Consumes |
| 2 | Transition Consumer | Transfer Coordinator | Dispatches |
| 3 | Transfer Coordinator | Payout State Policy | Evaluates |
| 4 | Transfer Coordinator | Ledger Adapter | Requests financial operation |
| 5 | Ledger Adapter | Ledger | HTTPS |
| 6 | Transfer Coordinator | Payout Adapter | Sends or queries |
| 7 | Payout Adapter | Payout Network | HTTPS |
| 8 | Transfer Coordinator | Transfer Repository | Persists outcome |
| 9 | Transfer Repository | Transfer DB | SQL |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Payout State Policy`. کلاس `PayoutStatePolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Cross-border Remittance](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PayoutStatePolicy` | class | Prevents unsafe resends |
| `TransferState` | class | Transfer state |
| `PayoutResult` | class | Provider outcome |
| `SagaAction` | class | Deterministic next operation |

## طراحی دیتابیس — ERD

</div>

![ERD — Cross-border Remittance](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `QUOTE` | Accepted price snapshot |
| `REMITTANCE` | Transfer aggregate |
| `PAYOUT_ATTEMPT` | External attempt |
| `SETTLEMENT` | Reconciled settlement |

**قیدهای مهم داده**

Quote هنگام پذیرش به صورت snapshot ثبت می‌شود و مصرف آن یکتا است. مبلغ‌ها به واحد خرد و نرخ با decimal نگهداری می‌شوند. payout با نتیجه UNKNOWN دوباره به شبکه ارسال نمی‌شود.

**API پیشنهادی**

`POST /quotes`، `POST /remittances (Idempotency-Key)`، `GET /remittances/{id}`، `POST /remittances/{id}/cancel`. Quote منقضی → `409` و دریافت نرخ جدید.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از timeout payout وضعیت UNKNOWN مانع ارسال دوباره به شبکه دیگر می‌شود تا استعلام/مغایرت‌گیری نتیجه را تعیین کند. release رزرو تنها بعد از رد قطعی یا لغو مجاز انجام شود. |
| Security / Privacy | کنترل مالکیت حواله، احراز قوی در عملیات حساس، رمزنگاری مبدأ/مقصد و بررسی دسترسی اپراتور. داده کامل حساب در log ثبت نشود. |
| Observability / Testing | Quote stale، میزان UNKNOWN، deadline رزرو، اختلاف FX و اختلاف تسویه. تست انقضا هم‌زمان با پذیرش، قطعی شبکه مقصد و callback دیررس. |
| Scalability / Trade-off | Quote ثابت ریسک FX را برای پنجره اعتبار به سرویس منتقل می‌کند. کاهش مدت اعتبار ریسک را کم و نرخ تکمیل کاربر را ممکن است کاهش دهد. |

## سؤال تکمیلی Technical Team Lead

اگر نرخ ارز بعد از قبول Quote تغییر کند چه کنیم؟

**پاسخ پیشنهادی**

مقادیر پذیرفته‌شده در Remittance قفل می‌شوند. مدیریت زیان/سود نرخ بر اساس سیاست treasury انجام می‌شود و transfer بی‌اطلاع کاربر repricing نمی‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

توافق با تیم treasury درباره precision و exposure. تیم پرداخت مالک idempotency شبکه‌ها. ابتدا corridor محدود، سپس افزایش مسیرها با reconciliation روزانه.

[بازگشت به فهرست](../../README.md)

</div>
