<div dir="rtl">

# ۲۰ نمونه جدید طراحی معماری C4 برای Technical Team Lead (۲۱ تا ۴۰)

این مجموعه ادامه تمرین‌های پیشرفته قبلی است. تمام ۲۰ سناریو دارای ADR مستقل، صورت مسئله، نیازمندی، اهداف تمرینی، پنج نمودار مستقل C1 تا C4 و ERD، روابط دارای جهت و پروتکل، قیدهای داده، پرسش دفاع معماری و پاسخ تشریحی هستند. فناوری‌ها و SLOها فرض طراحی و قابل ارزیابی با آزمون هستند.

[تمرین‌های ۱ تا ۲۰](../c4-team-lead-20/README.md) · [تمرین‌های ۴۱ تا ۷۰ و ADR](../c4-team-lead-41-70/README.md) · [تمرین‌های ۷۱ تا ۸۰](../c4-team-lead-71-80/README.md) · [فهرست C4](../README.md)

## Contents

| شماره | صورت مسئله | محور اصلی | Component انتخابی برای C4 | ADR |
| --- | --- | --- | --- | --- |
| 21 | [مدیریت اعتراض و بازگشت اجباری وجه](#21-chargeback-and-dispute-management) | چرخه پرونده، مهلت پاسخ و ثبت مالی | Transition Policy | [ADR](images/21-chargeback-dispute-management/ADR.md) |
| 22 | [گردش کار احراز هویت مشتری](#22-kyc-case-management) | ارکستراسیون بررسی هویت، تصمیم نسخه‌دار و داده حساس | Policy Evaluator | [ADR](images/22-kyc-case-management/ADR.md) |
| 23 | [حواله بین‌المللی و تبدیل ارز](#23-cross-border-remittance) | Quote زمان‌دار، FX، مسیر تسویه و نتیجه نامعلوم | Payout State Policy | [ADR](images/23-cross-border-remittance/ADR.md) |
| 24 | [موتور محاسبه مالیات و صدور فاکتور](#24-tax-and-invoice-calculation-engine) | قانون نسخه‌دار، rounding و بازتولید تاریخی | Rounding Policy | [ADR](images/24-tax-invoicing-engine/ADR.md) |
| 25 | [سامانه حق دسترسی مبتنی بر قرارداد](#25-contract-entitlement-service) | مجوز مبتنی بر محصول، مصرف سهمیه و تغییر قرارداد | Quota Guard | [ADR](images/25-contract-entitlement-service/ADR.md) |
| 26 | [سامانه رخداد حسابرسی چندمستاجری](#26-multi-tenant-audit-log) | تمامیت رخداد، جست‌وجو و retention | Integrity Sealer | [ADR](images/26-multi-tenant-audit-log/ADR.md) |
| 27 | [هماهنگ‌سازی حذف داده شخصی](#27-privacy-erasure-orchestration) | Data inventory، حذف توزیع‌شده و اثبات تکمیل | Erasure Policy | [ADR](images/27-privacy-erasure-orchestration/ADR.md) |
| 28 | [پردازش سند و استخراج متن](#28-document-ingestion-and-ocr) | پردازش فایل سنگین، صف چندمرحله‌ای و کیفیت | Result Aggregator | [ADR](images/28-document-ingestion-and-ocr/ADR.md) |
| 29 | [مخزن Artifact نرم‌افزاری](#29-software-artifact-registry) | Content addressability، تغییرناپذیری و زنجیره تأمین | Reference Guard | [ADR](images/29-software-artifact-registry/ADR.md) |
| 30 | [سامانه مدیریت تنظیمات توزیع‌شده](#30-distributed-configuration-service) | نسخه تنظیمات، پخش سریع و سازگاری rollout | Generation Resolver | [ADR](images/30-distributed-config-service/ADR.md) |
| 31 | [سرویس هماهنگی قفل و Lease توزیع‌شده](#31-distributed-lock-and-lease-coordination) | Linearizability، fencing و تحمل partition | Lease Transition Policy | [ADR](images/31-distributed-lock-coordination/ADR.md) |
| 32 | [پلتفرم بررسی و تعدیل محتوا](#32-content-moderation-platform) | پردازش ناهم‌زمان، تصمیم نسخه‌دار و صف انسانی | Decision Policy | [ADR](images/32-content-moderation-platform/ADR.md) |
| 33 | [پلتفرم پیشنهاد شخصی‌سازی‌شده](#33-personalized-recommendation-platform) | Candidate retrieval، ranking و تازگی ویژگی‌ها | Eligibility Filter | [ADR](images/33-personalized-recommendation-platform/ADR.md) |
| 34 | [پلتفرم ذخیره‌سازی اشیای توزیع‌شده](#34-distributed-object-storage-platform) | Multipart upload، durability و metadata consistency | Durability Guard | [ADR](images/34-object-storage-platform/ADR.md) |
| 35 | [پلتفرم مهاجرت Schema دیتابیس](#35-database-schema-migration-platform) | Online migration، Backfill و سازگاری چندنسخه‌ای | Stage Transition Policy | [ADR](images/35-database-schema-migration-platform/ADR.md) |
| 36 | [پلتفرم مدیریت Incident و On-call](#36-incident-management-platform) | Deduplication هشدار، هماهنگی پاسخ و timeline | Escalation Policy | [ADR](images/36-incident-management-platform/ADR.md) |
| 37 | [پلتفرم پردازش جریان رویداد](#37-stream-processing-platform) | Event time، checkpoint، replay و اثر نهایی یکتا | Window State Engine | [ADR](images/37-stream-processing-platform/ADR.md) |
| 38 | [مدیریت چرخه گواهی و mTLS](#38-certificate-lifecycle-platform) | صدور و چرخش امن گواهی، ابطال و continuity | Issuance Policy | [ADR](images/38-certificate-lifecycle-platform/ADR.md) |
| 39 | [پلتفرم DNS مدیریت‌شده](#39-managed-dns-platform) | کنترل تغییر Zone، توزیع authoritative و TTL | Record Set Validator | [ADR](images/39-managed-dns-platform/ADR.md) |
| 40 | [پلتفرم خرید سازمانی و تأمین‌کننده](#40-supplier-procurement-platform) | استعلام قیمت، مناقصه نسخه‌دار و تصمیم چندمرحله‌ای | Submission Policy | [ADR](images/40-supplier-procurement-platform/ADR.md) |

**روش استفاده**

- ابتدا صورت مسئله، مرز سامانه و فرض‌های بار را مشخص کنید.
- نمودار C1 را از تعامل افراد و سامانه‌های بیرونی آغاز کنید و سپس در C2، Containerهای درون مرز را مشخص کنید.
- در C3 تنها Container انتخاب‌شده را باز کنید. در C4 یک Component مشخص را به کلاس‌ها و رابط‌های کد تبدیل کنید. برای Go، کلاس‌های نمودار نمای UML از struct، interface و رفتار متناظر هستند.
- نمودار ERD مدل منطقی داده و cardinality روابط را نشان می‌دهد. مخازن غیررابطه‌ای الزاماً جدول فیزیکی ندارند.
- در نمودارهای C1 تا C3 شماره روابط با جدول پایین همان نمودار یکسان است. پیکان جهت تعامل یا جریان رویداد عنوان‌شده را نشان می‌دهد. Component سبزرنگ C3 همان عنصری است که در C4 باز شده است.

</div>

## 21 Chargeback and Dispute Management

<div dir="rtl">

**مدیریت اعتراض و بازگشت اجباری وجه** — چرخه پرونده، مهلت پاسخ و ثبت مالی

[ADR-0001 — سند تصمیم معماری](images/21-chargeback-dispute-management/ADR.md)

### صورت مسئله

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

### C1 — System Context

</div>

![C1 — Chargeback and Dispute Management](images/21-chargeback-dispute-management/01-context.png)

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

### C2 — Container

</div>

![C2 — Chargeback and Dispute Management](images/21-chargeback-dispute-management/02-container.png)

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

### C3 — Component

Container انتخاب‌شده `Dispute Worker`.

</div>

![C3 — Chargeback and Dispute Management](images/21-chargeback-dispute-management/03-component.png)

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

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Transition Policy`. کلاس `TransitionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Chargeback and Dispute Management](images/21-chargeback-dispute-management/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `TransitionPolicy` | class | Validates lifecycle and sequence |
| `DisputeState` | class | Current persisted state |
| `ProviderEvent` | class | Incoming event |
| `Transition` | class | Deterministic outcome |

### طراحی دیتابیس — ERD

</div>

![ERD — Chargeback and Dispute Management](images/21-chargeback-dispute-management/05-database-erd.png)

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

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | ترتیب محلی event تضمین کافی برای sequence پردازشگر نیست. رویداد قدیمی را با source version تشخیص دهید و در ابهام snapshot معتبر استعلام شود. ارسال شواهد با timeout باید با رسید شبکه آشتی داده شود. |
| Security / Privacy | تفکیک نقش ثبت و تأیید شواهد. ماسک اطلاعات کارت و داده مشتری. محدودیت دسترسی پذیرنده و audit هر نسخه. |
| Observability / Testing | تعداد پرونده نزدیک مهلت، oldest unprocessed event، وضعیت نامعلوم ارسال و مغایرت ledger. تست callback duplicate، تغییر deadline و قطع ledger. |
| Scalability / Trade-off | ثبت timeline افزایشی برای audit و بازسازی مفید است. state عملیاتی در جدول snapshot با تراکنش به‌روز شود تا صف کار ارزان بماند. |

### سؤال تکمیلی Technical Team Lead

اگر نتیجه LOST دو مرتبه برسد، آیا دو بار کسر وجه می‌کنیم؟

**پاسخ پیشنهادی**

خیر. از شناسه transition و operation_id پایدار استفاده می‌شود. تکرار پیام همان نتیجه قبلی ledger را برمی‌گرداند و replay اثر جدید ندارد.

**برنامه اجرا و مسئولیت تیم‌ها**

قرارداد رویداد و ماتریس state با تیم مالی تعریف شود. rollout ابتدا پردازش shadow رویدادها و مقایسه نتیجه، سپس ارسال واقعی شواهد.

[بازگشت به فهرست](#contents)

</div>

## 22 KYC Case Management

<div dir="rtl">

**گردش کار احراز هویت مشتری** — ارکستراسیون بررسی هویت، تصمیم نسخه‌دار و داده حساس

[ADR-0001 — سند تصمیم معماری](images/22-kyc-case-management/ADR.md)

### صورت مسئله

سامانه افتتاح حساب مدارک هویتی و نتیجه ارائه‌دهندگان بررسی را جمع‌آوری کند، پرونده‌های مبهم را به بررسی انسانی ببرد و تصمیم و دلایل آن را ثبت کند. سیاست کسب‌وکار در این تمرین فرضی است.

**نیازمندی‌های عملکردی**

- ایجاد پرونده و بارگذاری مدارک، مدیریت رضایت و نسخه مدرک.
- شروع بررسی هویت با provider و کنترل نتیجه asynchronous.
- قواعد نسخه‌دار برای قبول، رد یا ارجاع به بررسی دستی.
- ثبت تصمیم نهایی و شواهد مجاز، امکان بررسی مجدد با پرونده جدید.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability دریافت درخواست 99.95%. p95 ایجاد پرونده زیر 300ms.
- p95 آغاز بررسی زیر 10s. هدف تصمیم خودکار زیر 2min در صورت پاسخ‌گویی provider، زمان بررسی انسانی جداست.
- هر تصمیم قابل ردیابی به policy version و evidence version باشد.
- بار پیک تمرینی 2,400 Read/s برای وضعیت و صف بررسی و 800 Write/s برای درخواست یا رخداد گردش کار.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `KYC Workflow`، نمودار Class برای `Policy Evaluator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — KYC Case Management](images/22-kyc-case-management/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Customer | Person | Submits identity evidence |
| KYC Reviewer | Person | Reviews ambiguous cases |
| Identity Provider | External System | Performs external checks |
| KYC Case Management | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Customer | KYC Case Management | Creates case and uploads |
| 2 | KYC Reviewer | KYC Case Management | Reviews and decides |
| 3 | KYC Case Management | Identity Provider | Requests verification |
| 4 | Identity Provider | KYC Case Management | Returns verification results |

### C2 — Container

</div>

![C2 — KYC Case Management](images/22-kyc-case-management/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Case API | Spring Boot | Case and review operations |
| Document Scanner | Worker | Validates uploaded evidence |
| KYC Workflow | Java Worker | Coordinates verification and decision |
| Case DB | PostgreSQL | Versioned workflow state |
| Document Store | Object Storage | Protected evidence |
| Case Queue | Kafka | Durable workflow events |

**دلیل انتخاب معماری**

API لینک بارگذاری محدود تولید می‌کند. Scanner مدارک را قبل از انتقال به Workflow Engine بررسی می‌کند. Adapterها provider را فراخوانی می‌کنند و نتیجه در Inbox ثبت می‌شود. Policy Evaluator روی شواهد نسخه‌دار تصمیم می‌سازد و مسیرهای مبهم را به Review Queue می‌فرستد. DB مرجع انتقال وضعیت است.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Customer | Case API | Requests and uploads / HTTPS |
| 2 | KYC Reviewer | Case API | Reviews / HTTPS |
| 3 | Case API | Case DB | Case and callback inbox / SQL |
| 4 | Case API | Document Store | Upload grant / HTTPS |
| 5 | Document Store | Document Scanner | Object events / HTTPS |
| 6 | Document Scanner | Case Queue | Verified document / Kafka |
| 7 | Case Queue | KYC Workflow | Consumes event / Kafka |
| 8 | KYC Workflow | Case DB | Persists status and decision / SQL |
| 9 | KYC Workflow | Identity Provider | External checks / HTTPS |
| 10 | Identity Provider | Case API | Result callback / HTTPS |
| 11 | Case DB | Case Queue | Publishes callback outbox / CDC |

### C3 — Component

Container انتخاب‌شده `KYC Workflow`.

</div>

![C3 — KYC Case Management](images/22-kyc-case-management/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Case Event Listener | Java | Consumes workflow event |
| Case Orchestrator | Java | Coordinates checks |
| Policy Evaluator | Java | Evaluates pinned policy version |
| Identity Adapter | HTTP Client | Requests identity check |
| Case Repository | Java / JDBC | Commits checks and decision |
| Review Router | Java | Creates manual review |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Case Queue | Case Event Listener | Consumes |
| 2 | Case Event Listener | Case Orchestrator | Processes event |
| 3 | Case Orchestrator | Identity Adapter | Starts check |
| 4 | Identity Adapter | Identity Provider | HTTPS |
| 5 | Case Orchestrator | Policy Evaluator | Evaluates evidence |
| 6 | Case Orchestrator | Review Router | Routes ambiguous case |
| 7 | Case Orchestrator | Case Repository | Persists outcome |
| 8 | Review Router | Case Repository | Saves review task |
| 9 | Case Repository | Case DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Policy Evaluator`. کلاس `PolicyEvaluator` مسئول رفتار اصلی آن است.

</div>

![C4 — KYC Case Management](images/22-kyc-case-management/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PolicyEvaluator` | class | Evaluates rules |
| `PolicyVersion` | class | Immutable ruleset identity |
| `EvidenceSet` | class | Versioned evidence |
| `Decision` | class | Explainable decision |

### طراحی دیتابیس — ERD

</div>

![ERD — KYC Case Management](images/22-kyc-case-management/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `KYC_CASE` | Case record |
| `DOCUMENT` | Document version |
| `CHECK_RESULT` | External check |
| `DECISION` | Recorded decision |

**قیدهای مهم داده**

policy_version و evidence_hash هر تصمیم ثابت‌اند. provider_ref یکتا است. بازبین با expected version پرونده تصمیم ثبت می‌کند.

**API پیشنهادی**

`POST /kyc/cases (Idempotency-Key)`، `POST /kyc/cases/{id}/documents:complete`، `POST /kyc/cases/{id}/decisions`، `GET /kyc/cases/{id}`. ارسال تصمیم با `If-Match` روی نسخه پرونده.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | ارسال به provider پس از timeout با correlation ID تطبیق داده شود. نتیجه attempt قبلی پرونده بازبینی‌شده را تغییر ندهد. در قطعی provider، پرونده PENDING باقی بماند و recheck محدود اجرا شود. |
| Security / Privacy | انتخاب حداقل داده لازم برای provider، لینک upload یک‌بارمصرف و جداسازی داده هویتی. حذف اطلاعات حساس از log و کنترل نقش بازبین. |
| Observability / Testing | زمان pending بر اساس provider، نرخ ارجاع دستی، retry و policy mismatch. تست provider کند، تداخل دو بازبین و تغییر سیاست وسط بررسی. |
| Scalability / Trade-off | تصمیم خودکار throughput بالاتری دارد. ارجاع به انسان برای عدم قطعیت کیفیت تصمیم را حفظ می‌کند اما ظرفیت صف را باید اندازه گرفت. |

### سؤال تکمیلی Technical Team Lead

سیاست KYC در حین بررسی تغییر کند، تصمیم با کدام نسخه گرفته می‌شود؟

**پاسخ پیشنهادی**

نسخه هنگام ایجاد/شروع بررسی pin می‌شود. مهاجرت پرونده باز باید صریح، audit شده و همراه با ارزیابی مجدد شواهد باشد.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم ریسک مالک سیاست و معیار ارجاع است. تیم پلتفرم مالک state و قرارداد provider. ابتدا shadow evaluation سیاست جدید، سپس انتشار نسخه کنترل‌شده.

[بازگشت به فهرست](#contents)

</div>

## 23 Cross-border Remittance

<div dir="rtl">

**حواله بین‌المللی و تبدیل ارز** — Quote زمان‌دار، FX، مسیر تسویه و نتیجه نامعلوم

[ADR-0001 — سند تصمیم معماری](images/23-cross-border-remittance/ADR.md)

### صورت مسئله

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

### C1 — System Context

</div>

![C1 — Cross-border Remittance](images/23-cross-border-remittance/01-context.png)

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

### C2 — Container

</div>

![C2 — Cross-border Remittance](images/23-cross-border-remittance/02-container.png)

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

### C3 — Component

Container انتخاب‌شده `Remittance Saga`.

</div>

![C3 — Cross-border Remittance](images/23-cross-border-remittance/03-component.png)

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

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Payout State Policy`. کلاس `PayoutStatePolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Cross-border Remittance](images/23-cross-border-remittance/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PayoutStatePolicy` | class | Prevents unsafe resends |
| `TransferState` | class | Transfer state |
| `PayoutResult` | class | Provider outcome |
| `SagaAction` | class | Deterministic next operation |

### طراحی دیتابیس — ERD

</div>

![ERD — Cross-border Remittance](images/23-cross-border-remittance/05-database-erd.png)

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

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از timeout payout وضعیت UNKNOWN مانع ارسال دوباره به شبکه دیگر می‌شود تا استعلام/مغایرت‌گیری نتیجه را تعیین کند. release رزرو تنها بعد از رد قطعی یا لغو مجاز انجام شود. |
| Security / Privacy | کنترل مالکیت حواله، احراز قوی در عملیات حساس، رمزنگاری مبدأ/مقصد و بررسی دسترسی اپراتور. داده کامل حساب در log ثبت نشود. |
| Observability / Testing | Quote stale، میزان UNKNOWN، deadline رزرو، اختلاف FX و اختلاف تسویه. تست انقضا هم‌زمان با پذیرش، قطعی شبکه مقصد و callback دیررس. |
| Scalability / Trade-off | Quote ثابت ریسک FX را برای پنجره اعتبار به سرویس منتقل می‌کند. کاهش مدت اعتبار ریسک را کم و نرخ تکمیل کاربر را ممکن است کاهش دهد. |

### سؤال تکمیلی Technical Team Lead

اگر نرخ ارز بعد از قبول Quote تغییر کند چه کنیم؟

**پاسخ پیشنهادی**

مقادیر پذیرفته‌شده در Remittance قفل می‌شوند. مدیریت زیان/سود نرخ بر اساس سیاست treasury انجام می‌شود و transfer بی‌اطلاع کاربر repricing نمی‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

توافق با تیم treasury درباره precision و exposure. تیم پرداخت مالک idempotency شبکه‌ها. ابتدا corridor محدود، سپس افزایش مسیرها با reconciliation روزانه.

[بازگشت به فهرست](#contents)

</div>

## 24 Tax and Invoice Calculation Engine

<div dir="rtl">

**موتور محاسبه مالیات و صدور فاکتور** — قانون نسخه‌دار، rounding و بازتولید تاریخی

[ADR-0001 — سند تصمیم معماری](images/24-tax-invoicing-engine/ADR.md)

### صورت مسئله

یک پلتفرم فروش با حوزه‌های مالیاتی متفاوت باید مبلغ فاکتور را طبق قواعد فرضی معتبر در زمان تراکنش محاسبه و فاکتور صادرشده را برای حسابرسی قابل بازتولید کند.

**نیازمندی‌های عملکردی**

- مدیریت قوانین نرخ با حوزه، نوع کالا، بازه مؤثر و تأیید انتشار.
- محاسبه Quote شامل تخفیف، مالیات، گرد کردن و اقلام فاکتور.
- صدور فاکتور نهایی با snapshot قواعد و مبلغ‌ها و منع تغییر مستقیم آن.
- صدور Credit Note با ارجاع به فاکتور قبلی و گزارش جمع مالیات.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability محاسبه 99.99%. p95 محاسبه تا 100 قلم زیر 120ms.
- p95 صدور فاکتور زیر 300ms، در شرایط بار فرضی.
- مجموع اقلام، مالیات و گرد کردن با total فاکتور برابر باشد. نتیجه تاریخی deterministic.
- بار پیک تمرینی 24,000 Read/s برای محاسبه بدون اثر پایدار و مشاهده فاکتور و 3,000 Write/s برای صدور فاکتور یا Credit Note.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Tax Calculator`، نمودار Class برای `Rounding Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Tax and Invoice Calculation Engine](images/24-tax-invoicing-engine/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Checkout System | External System | Requests tax and invoices |
| Finance Admin | Person | Publishes tax rules |
| Accounting System | External System | Receives posted invoices |
| Tax and Invoice Calculation Engine | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Checkout System | Tax and Invoice Calculation Engine | Calculates tax and issues invoice |
| 2 | Finance Admin | Tax and Invoice Calculation Engine | Manages versioned rules |
| 3 | Tax and Invoice Calculation Engine | Accounting System | Exports issued documents |

### C2 — Container

</div>

![C2 — Tax and Invoice Calculation Engine](images/24-tax-invoicing-engine/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Invoice API | Spring Boot | Calculates and issues invoices |
| Rule Publisher | Spring Boot | Approves and activates rules |
| Tax Calculator | Java Service | Deterministic line calculation |
| Invoice DB | PostgreSQL | Invoices and policy versions |
| Document Worker | Java Worker | Builds PDF and exports |
| Invoice Store | Object Storage | Immutable issued documents |

**دلیل انتخاب معماری**

Rule Publisher نسخه تأییدشده را در Rule DB و snapshot منتشر می‌کند. Calculator با effective_at و نسخه rule محاسبه deterministic انجام می‌دهد. Invoice Service snapshot اقلام و نسخه قانون را به‌صورت اتمیک ثبت می‌کند. Document Worker از داده صادرشده PDF می‌سازد. partition بر tenant و دوره صدور.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Checkout System | Invoice API | Calculate and issue / HTTPS |
| 2 | Finance Admin | Rule Publisher | Approves rule / HTTPS |
| 3 | Rule Publisher | Invoice DB | Writes versions / SQL |
| 4 | Invoice API | Tax Calculator | Amounts / gRPC |
| 5 | Tax Calculator | Invoice DB | Reads effective policy / SQL |
| 6 | Invoice API | Invoice DB | Commits invoice + lines / SQL |
| 7 | Document Worker | Invoice DB | Claims issued invoices / SQL |
| 8 | Document Worker | Invoice Store | Stores PDF / HTTPS |
| 9 | Document Worker | Accounting System | Exports invoice / HTTPS |

### C3 — Component

Container انتخاب‌شده `Tax Calculator`.

</div>

![C3 — Tax and Invoice Calculation Engine](images/24-tax-invoicing-engine/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Calculation Handler | Java | Validates input |
| Calculation Service | Java | Coordinates line totals |
| Rule Selector | Java | Resolves effective rule |
| Rounding Policy | Java | Allocates rounding deterministically |
| Rule Repository | Java / JDBC | Loads immutable rule version |
| Line Tax Engine | Java | Computes per-line taxes |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Invoice API | Calculation Handler | gRPC |
| 2 | Calculation Handler | Calculation Service | Calculates |
| 3 | Calculation Service | Rule Selector | Selects rule |
| 4 | Rule Selector | Rule Repository | Loads version |
| 5 | Rule Repository | Invoice DB | SQL |
| 6 | Calculation Service | Line Tax Engine | Computes each line |
| 7 | Calculation Service | Rounding Policy | Allocates residual |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Rounding Policy`. کلاس `RoundingPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Tax and Invoice Calculation Engine](images/24-tax-invoicing-engine/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `RoundingPolicy` | class | Allocates smallest units |
| `TaxLine` | class | Unrounded tax |
| `Currency` | class | Currency precision |
| `RoundedInvoice` | class | Balanced invoice result |

### طراحی دیتابیس — ERD

</div>

![ERD — Tax and Invoice Calculation Engine](images/24-tax-invoicing-engine/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `TAX_RULE` | Versioned rule |
| `INVOICE` | Issued invoice |
| `INVOICE_LINE` | Immutable line |
| `CREDIT_NOTE` | Correction |

**قیدهای مهم داده**

شماره فاکتور در حوزه tenant یکتا و بازه قواعد به‌صورت معتبر تعریف می‌شود. جمع مالیات و اقلام با total ثبت‌شده برابر است. اصلاح با Credit Note و ارجاع به اصل صورت می‌گیرد.

**API پیشنهادی**

`POST /tax:calculate`، `POST /invoices (Idempotency-Key)`، `GET /invoices/{id}`، `POST /invoices/{id}/credit-notes`. نتیجه محاسبه شامل `rule_version` و اجزای مبلغ.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | نسخه cache باید معتبر و محدوده زمانی روشن داشته باشد. با نبود قانون معتبر صدور متوقف شود و خطای قابل اقدام برگردد. retry صدور با hash درخواست، همان شماره و مبلغ را برگرداند. |
| Security / Privacy | تفکیک نویسنده و تأییدکننده rule. audit انتشار و scope tenant. اسناد صادره فقط از مسیر مجاز قابل دریافت باشند. |
| Observability / Testing | اختلاف total و line، cache rule age، نرخ صدور ناموفق و نسخه نامعتبر. تست مرز تاریخی، ارز با precision متفاوت، تخفیف و round-off. |
| Scalability / Trade-off | پیش‌محاسبه snapshot قواعد latency را کم می‌کند. انعطاف تفسیر قواعد در runtime بدون versioning نتیجه تاریخی را مبهم می‌کند. |

### سؤال تکمیلی Technical Team Lead

اگر نرخ مالیات یک ماه بعد به صورت اصلاحی تغییر کند چه کنیم؟

**پاسخ پیشنهادی**

فاکتور قبلی در نسخه اصلی حفظ می‌شود. اصلاح از طریق سند اصلاحی با ارجاع و قواعد معتبر همان اصلاح صورت می‌گیرد. تاریخچه قابل بازتولید می‌ماند.

**برنامه اجرا و مسئولیت تیم‌ها**

Golden dataset با تیم مالی برای قواعد و rounding ساخته شود. rollout نسخه جدید با اجرای موازی محاسبه و بررسی اختلاف انجام شود.

[بازگشت به فهرست](#contents)

</div>

## 25 Contract Entitlement Service

<div dir="rtl">

**سامانه حق دسترسی مبتنی بر قرارداد** — مجوز مبتنی بر محصول، مصرف سهمیه و تغییر قرارداد

[ADR-0001 — سند تصمیم معماری](images/25-contract-entitlement-service/ADR.md)

### صورت مسئله

محصول SaaS باید تعیین کند هر مشتری براساس قرارداد چه قابلیت‌ها و محدودیت‌هایی دارد و مصرف را ثبت کند. تغییر طرح و لغو قرارداد باید در سیاست دسترسی اثر داشته باشند.

**نیازمندی‌های عملکردی**

- ثبت نسخه قرارداد، plan، entitlement، دوره اعتبار و quota.
- بررسی دسترسی به قابلیت همراه با دلیل و نسخه سیاست.
- رزرو و نهایی‌سازی واحد مصرف با جلوگیری از عبور از hard quota.
- اعمال تغییر قرارداد، لغو، reset دوره‌ای و گزارش مصرف.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability تصمیم دسترسی 99.99%. p95 تصمیم آنلاین زیر 40ms.
- p99 انتشار تغییر عادی قرارداد زیر 10s. لغو حساس در مسیر authoritative بررسی شود.
- hard quota در حضور درخواست‌های هم‌زمان دقیق بماند.
- بار پیک تمرینی 125,000 Read/s برای استعلام entitlement از سرویس و 12,500 Write/s برای رزرو یا ثبت رخداد مصرف.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Quota Service`، نمودار Class برای `Quota Guard`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Contract Entitlement Service](images/25-contract-entitlement-service/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Product Service | External System | Checks features and consumes quota |
| Contract Manager | Person | Manages customer entitlements |
| Billing System | External System | Receives usage reports |
| Contract Entitlement Service | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Service | Contract Entitlement Service | Checks and reserves usage |
| 2 | Contract Manager | Contract Entitlement Service | Publishes contract |
| 3 | Contract Entitlement Service | Billing System | Reports confirmed usage |

### C2 — Container

</div>

![C2 — Contract Entitlement Service](images/25-contract-entitlement-service/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Contract API | Spring Boot | Publishes entitlement versions |
| Decision API | Spring Boot | Checks plan features |
| Quota Service | Java Service | Reserves and confirms usage |
| Policy Cache | Redis | Versioned entitlement snapshots |
| Entitlement DB | PostgreSQL | Contracts, buckets, reservations |
| Usage Worker | Java Worker | Aggregates and expires usage |

**دلیل انتخاب معماری**

Contract Service snapshot نسخه‌دار را در cache منتشر می‌کند. Decision API برای بررسی entitlement عمومی از snapshot استفاده می‌کند. Quota Service رزرو و جمع used+reserved را در تراکنش روی bucket کنترل می‌کند. Worker رزروهای منقضی را release و CDC گزارش مصرف را تغذیه می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Contract Manager | Contract API | Updates plans / HTTPS |
| 2 | Contract API | Entitlement DB | Commits contract / SQL |
| 3 | Contract API | Policy Cache | Publishes snapshot / RESP |
| 4 | Product Service | Decision API | Checks features / HTTPS |
| 5 | Decision API | Policy Cache | Reads policy / RESP |
| 6 | Product Service | Quota Service | Reserves and commits / HTTPS |
| 7 | Quota Service | Entitlement DB | Atomic bucket change / SQL |
| 8 | Usage Worker | Entitlement DB | Expires and aggregates / SQL |
| 9 | Usage Worker | Billing System | Exports usage / HTTPS |

### C3 — Component

Container انتخاب‌شده `Quota Service`.

</div>

![C3 — Contract Entitlement Service](images/25-contract-entitlement-service/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Quota Handler | Java | Validates request and key |
| Reservation Service | Java | Coordinates reserve/commit |
| Quota Guard | Java | Checks hard limit |
| Quota Repository | Java / JDBC | Locks and updates bucket |
| Expiry Policy | Java | Checks reservation expiry |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Service | Quota Handler | HTTPS |
| 2 | Quota Handler | Reservation Service | Reserves or commits |
| 3 | Reservation Service | Quota Guard | Checks limit |
| 4 | Reservation Service | Expiry Policy | Checks deadline |
| 5 | Reservation Service | Quota Repository | Atomic transition |
| 6 | Quota Repository | Entitlement DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Quota Guard`. کلاس `QuotaGuard` مسئول رفتار اصلی آن است.

</div>

![C4 — Contract Entitlement Service](images/25-contract-entitlement-service/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `QuotaGuard` | class | Evaluates quota |
| `Bucket` | class | Current authoritative counters |
| `QuotaDecision` | class | Result |
| `Reservation` | class | Reserved units |

### طراحی دیتابیس — ERD

</div>

![ERD — Contract Entitlement Service](images/25-contract-entitlement-service/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `CONTRACT` | Contract history |
| `ENTITLEMENT` | Feature limit |
| `QUOTA_BUCKET` | Authoritative quota |
| `RESERVATION` | Held usage |

**قیدهای مهم داده**

used + reserved نباید از hard quota فراتر رود. reserve، commit و release تحت lock/version یک bucket انجام می‌شوند. مصرف تکراری با operation_key رد یا بازیابی می‌شود.

**API پیشنهادی**

`POST /entitlements:check`، `POST /quotas:reserve (Idempotency-Key)`، `POST /reservations/{id}:commit`، `GET /customers/{id}/usage?period=...`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر commit پس از انقضای رزرو برسد، انتقال وضعیت CAS مانع محاسبه دوگانه می‌شود. در قطعی quota DB برای hard limit مجوز جدید صادر نشود. retry با همان شناسه. |
| Security / Privacy | توکن سرویس با scope مشتری/feature، اعتبارسنجی units مثبت، audit override و تفکیک طرح از داده شخصی. |
| Observability / Testing | quota invariant، contention bucket، age نسخه cache و رزروهای منقضی. آزمون concurrency در quota، اصلاح قرارداد و failover. |
| Scalability / Trade-off | برای حساب‌های بزرگ می‌توان quota را به escrowهای دارای سقف تقسیم کرد. هزینه پیچیدگی توزیع و بازپس‌گیری سهم باید با کاهش contention توجیه شود. |

### سؤال تکمیلی Technical Team Lead

آیا کش entitlement برای hard quota کافی است؟

**پاسخ پیشنهادی**

خیر. cache برای سیاست خواندنی مناسب است. سهمیه سخت به رزرو اتمیک یا الگوریتم escrow با سقف تضمین‌شده نیاز دارد.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم billing قرارداد و policy schema را نسخه‌دار کند. تیم platform API رزرو را با contract و load test به مصرف‌کنندگان معرفی کند.

[بازگشت به فهرست](#contents)

</div>

## 26 Multi-tenant Audit Log

<div dir="rtl">

**سامانه رخداد حسابرسی چندمستاجری** — تمامیت رخداد، جست‌وجو و retention

[ADR-0001 — سند تصمیم معماری](images/26-multi-tenant-audit-log/ADR.md)

### صورت مسئله

چند سرویس سازمانی باید اقدامات حساس کاربران و مدیران را در audit trail ثبت کنند و امکان جست‌وجو برحسب tenant، actor و بازه زمان داشته باشند.

**نیازمندی‌های عملکردی**

- ثبت رخداد نسخه‌دار با actor، action، resource، outcome و correlation ID.
- دریافت batch و deduplication بر اساس شناسه تولیدکننده.
- جست‌وجو و export صفحه‌بندی‌شده با فیلتر tenant و زمان.
- اعمال retention و legal-hold فرضی و اعتبارسنجی تمامیت آرشیو.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability دریافت durable رخداد 99.99%. p95 ack زیر 100ms.
- p99 فاصله ingest تا قابل جست‌وجو شدن کمتر از 30s. p95 جست‌وجوی محدود یک روزه زیر 500ms.
- رخداد پذیرفته‌شده در اثر قطعی index از بین نرود.
- بار پیک تمرینی 2,000 Read/s برای کوئری و صفحه export متادیتا و 100,000 Write/s برای رخداد audit پذیرفته‌شده.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Archive Writer`، نمودار Class برای `Integrity Sealer`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Multi-tenant Audit Log](images/26-multi-tenant-audit-log/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Product Services | External System | Emit security and business audit events |
| Security Auditor | Person | Searches and exports authorized history |
| Multi-tenant Audit Log | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Services | Multi-tenant Audit Log | Publishes audit events |
| 2 | Security Auditor | Multi-tenant Audit Log | Searches and verifies events |

### C2 — Container

</div>

![C2 — Multi-tenant Audit Log](images/26-multi-tenant-audit-log/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Audit Intake | Spring Boot | Authenticates and appends events |
| Audit Stream | Kafka | Durable accepted events |
| Archive Writer | Java Worker | Seals immutable batches |
| Index Worker | Java Worker | Builds query projection |
| Audit Archive | Object Storage | Immutable events and manifests |
| Search Index | OpenSearch | Tenant and time projections |
| Audit Query API | Spring Boot | Searches and exports |

**دلیل انتخاب معماری**

سرویس تولیدکننده رخداد را با outbox ثبت می‌کند. Intake احراز هویت tenant و schema را بررسی و در durable stream می‌نویسد. Archive Writer ساختار append-only و manifest مهرشده دارد. Indexer نمای جست‌وجو را می‌سازد. partition بر hash tenant به همراه sub-shard برای مشتری بزرگ. Query Service همه shardهای مجاز را محدود به بازه زمانی می‌خواند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Services | Audit Intake | Batch ingest / HTTPS |
| 2 | Audit Intake | Audit Stream | Append / Kafka |
| 3 | Audit Stream | Archive Writer | Consumes / Kafka |
| 4 | Archive Writer | Audit Archive | Seals batches / HTTPS |
| 5 | Audit Stream | Index Worker | Consumes / Kafka |
| 6 | Index Worker | Search Index | Indexes / HTTPS |
| 7 | Security Auditor | Audit Query API | Search and export / HTTPS |
| 8 | Audit Query API | Search Index | Queries / HTTPS |
| 9 | Audit Query API | Audit Archive | Verifies and exports / HTTPS |
| 10 | Archive Writer | Audit Stream | Commits processed offset / Kafka |

### C3 — Component

Container انتخاب‌شده `Archive Writer`.

</div>

![C3 — Multi-tenant Audit Log](images/26-multi-tenant-audit-log/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Audit Consumer | Java | Reads assigned partition |
| Archive Service | Java | Builds sealed batch |
| Integrity Sealer | Java | Computes manifest digest and signature |
| Object Writer | S3 SDK | Writes immutable objects |
| Offset Committer | Kafka Client | Commits offset after seal |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Audit Stream | Audit Consumer | Consumes |
| 2 | Audit Consumer | Archive Service | Builds archive batch |
| 3 | Archive Service | Integrity Sealer | Seals manifest |
| 4 | Archive Service | Object Writer | Writes immutable batch |
| 5 | Object Writer | Audit Archive | HTTPS |
| 6 | Archive Service | Offset Committer | Confirms durability |
| 7 | Offset Committer | Audit Stream | Commits offset |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Integrity Sealer`. کلاس `IntegritySealer` مسئول رفتار اصلی آن است.

</div>

![C4 — Multi-tenant Audit Log](images/26-multi-tenant-audit-log/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IntegritySealer` | class | Creates verifiable manifest |
| `AuditBatch` | class | Immutable batch metadata |
| `Signer` | interface | Signature boundary |
| `Manifest` | class | Sealed record |

### طراحی دیتابیس — ERD

</div>

![ERD — Multi-tenant Audit Log](images/26-multi-tenant-audit-log/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `AUDIT_EVENT` | Logical append-only event |
| `ARCHIVE_BATCH` | Sealed object metadata |
| `EXPORT_JOB` | Authorized export |
| `BATCH_EVENT` | Logical batch membership |

**قیدهای مهم داده**

ERD نمای منطقی stream و archive است. dedup در مرز منطقی بر کلید تولیدکننده. manifest ثابت و offset range قابل راستی‌آزمایی. نمای index مرجع نهایی نیست.

**API پیشنهادی**

`POST /audit/events:batch` با شناسه هر رخداد، `GET /audit/events?from=...&to=...&cursor=...`، `POST /audit/exports`، `GET /audit/exports/{id}`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | index از روی offset قابل replay است. تکرار event با شناسه یکتا بی‌اثر شود. اگر آرشیو عقب افتاد، stream retention و backpressure متناسب با lag فعال شوند. |
| Security / Privacy | tenant از هویت service تعیین شود، دسترسی به audit مستقل از نقش عادی محصول، محدودسازی داده حساس، کنترل امضای manifest و ثبت دسترسی export. |
| Observability / Testing | ingestion lag، index freshness، gap در archive، digest mismatch و query saturation. تست حذف index و rebuild، cross-tenant و قطعی یک shard. |
| Scalability / Trade-off | ذخیره append-only ارزان برای تاریخچه و index قابل بازسازی برای خواندن، هزینه دو representation را در برابر پاسخ سریع می‌پذیرد. |

### سؤال تکمیلی Technical Team Lead

آیا یک جدول Elasticsearch به تنهایی برای audit کافی است؟

**پاسخ پیشنهادی**

در این طرح index نمای قابل بازسازی است. منبع durable با کنترل retention، تمامیت و دسترسی مستقل لازم است تا خرابی یا تغییر index تاریخچه را حذف نکند.

**برنامه اجرا و مسئولیت تیم‌ها**

schema رخداد و redaction با تیم امنیت تعیین شود. onboarding سرویس‌ها با SDK/outbox و آزمون بردارهای سوءاستفاده.

[بازگشت به فهرست](#contents)

</div>

## 27 Privacy Erasure Orchestration

<div dir="rtl">

**هماهنگ‌سازی حذف داده شخصی** — Data inventory، حذف توزیع‌شده و اثبات تکمیل

[ADR-0001 — سند تصمیم معماری](images/27-privacy-erasure-orchestration/ADR.md)

### صورت مسئله

کاربر مجاز درخواست حذف داده شخصی می‌دهد. سامانه باید داده مربوط را در چند سرویس پیدا و طبق سیاست تمرینی حذف یا محدود کند، وضعیت قابل پیگیری و شواهد نتیجه داشته باشد.

**نیازمندی‌های عملکردی**

- ایجاد درخواست، بررسی مالکیت و شناسایی subject identifiers.
- تعیین پوشش سرویس‌ها و نسخه policy شامل موارد استثنا و نگهداری مجاز.
- ارسال فرمان حذف idempotent، پیگیری نتیجه و مدیریت موارد دستی.
- ثبت نتیجه، گزارش موارد اجرا نشده و جلوگیری از بازورود ناخواسته داده.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability API درخواست 99.9%. p95 پذیرش زیر 400ms.
- p95 رسیدن فرمان به سرویس‌ها زیر 10min. تکمیل هدف تمرینی 7 روز در موارد قابل خودکارسازی.
- در صورت پاسخ نامعلوم سرویس، درخواست complete نشود.
- بار پیک تمرینی 1,200 Read/s برای وضعیت درخواست و گزارش عملیات و 300 Write/s برای رخداد workflow شامل acknowledgment هر سرویس.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Erasure Planner`، نمودار Class برای `Erasure Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Privacy Erasure Orchestration](images/27-privacy-erasure-orchestration/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Data Subject | Person | Requests erasure and tracks status |
| Privacy Operator | Person | Reviews exceptions |
| Data Owner Services | External System | Execute erasure tasks |
| Privacy Erasure Orchestration | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Data Subject | Privacy Erasure Orchestration | Submits verified request |
| 2 | Privacy Operator | Privacy Erasure Orchestration | Reviews policy exceptions |
| 3 | Privacy Erasure Orchestration | Data Owner Services | Dispatches deletion tasks |
| 4 | Data Owner Services | Privacy Erasure Orchestration | Returns proof and state |

### C2 — Container

</div>

![C2 — Privacy Erasure Orchestration](images/27-privacy-erasure-orchestration/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Privacy API | Spring Boot | Verifies and accepts requests |
| Erasure Planner | Java Worker | Resolves datasets and policies |
| Task Dispatcher | Java Worker | Dispatches and reconciles work |
| Privacy DB | PostgreSQL | Requests, inventory, proofs |
| Task Queue | Kafka | Per service commands |
| Result API | Spring Boot | Accepts evidence of completion |

**دلیل انتخاب معماری**

API پس از تأیید هویت، workflow را ثبت می‌کند. Planner از inventory و policy نسخه‌دار فهرست مقصد می‌سازد. Command Dispatcher taskهای پایدار را به سرویس‌های مالک داده می‌دهد. هر سرویس نتیجه و شواهد حداقلی را ثبت می‌کند. Coordinator فقط با تکمیل همه taskهای الزامی و ثبت exception تأییدشده وضعیت را نهایی می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Data Subject | Privacy API | Requests / HTTPS |
| 2 | Privacy Operator | Privacy API | Exception review / HTTPS |
| 3 | Privacy API | Privacy DB | Commits verified request / SQL |
| 4 | Erasure Planner | Privacy DB | Reads inventory and creates tasks / SQL |
| 5 | Privacy DB | Task Queue | Publishes tasks / CDC |
| 6 | Task Queue | Task Dispatcher | Consumes / Kafka |
| 7 | Task Dispatcher | Data Owner Services | Erase task / HTTPS |
| 8 | Data Owner Services | Result API | Task result / HTTPS |
| 9 | Result API | Privacy DB | Records proof / SQL |
| 10 | Task Dispatcher | Privacy DB | Tracks attempts / SQL |

### C3 — Component

Container انتخاب‌شده `Erasure Planner`.

</div>

![C3 — Privacy Erasure Orchestration](images/27-privacy-erasure-orchestration/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Request Poller | Java | Claims verified request |
| Planning Service | Java | Builds task plan |
| Inventory Resolver | Java | Finds required data owners |
| Erasure Policy | Java | Applies exceptions with reasons |
| Task Repository | Java / JDBC | Commits immutable plan |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Request Poller | Privacy DB | Claims pending request / SQL |
| 2 | Request Poller | Planning Service | Plans |
| 3 | Planning Service | Inventory Resolver | Resolves datasets |
| 4 | Inventory Resolver | Privacy DB | Reads inventory / SQL |
| 5 | Planning Service | Erasure Policy | Evaluates scope |
| 6 | Planning Service | Task Repository | Writes tasks and snapshot |
| 7 | Task Repository | Privacy DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Erasure Policy`. کلاس `ErasurePolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Privacy Erasure Orchestration](images/27-privacy-erasure-orchestration/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ErasurePolicy` | class | Determines allowed action |
| `Dataset` | class | Inventory item |
| `VerifiedRequest` | class | Verified subject scope |
| `ErasureDecision` | class | Recordable action |

### طراحی دیتابیس — ERD

</div>

![ERD — Privacy Erasure Orchestration](images/27-privacy-erasure-orchestration/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `ERASURE_REQUEST` | Request aggregate |
| `DATA_INVENTORY` | Service coverage |
| `SERVICE_TASK` | Erasure task |
| `TOMBSTONE` | Replay suppression |

**قیدهای مهم داده**

unique روی request_id و dataset_id اعمال شود. complete فقط بعد از نتیجه همه taskهای الزامی و استثنای تأییدشده مجاز است. Tombstone باید هنگام restore/replay اعمال شود.

**API پیشنهادی**

`POST /privacy/requests (Idempotency-Key)`، `GET /privacy/requests/{id}`، `POST /internal/erasure-tasks/{id}/results`. API داخلی با service identity و attempt token.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | فرمان حذف تکراری باید نتیجه پایدار بدهد. Restore backup قبل از بازگشایی سرویس، tombstoneهای معتبر را اعمال کند. task ناموفق با backoff، deadline و escalation انسانی مدیریت شود. |
| Security / Privacy | اثبات مالکیت قبل از حذف، محدودیت عملیات سرویس‌ها، audit دسترسی و نگهداری حداقل شناسه در شواهد. سیاست حذف backup و استثنا با مالک داده توافق شود. |
| Observability / Testing | oldest request، task coverage، درصد exception و restore replay gap. تست سرویس آفلاین، شناسه‌های alias و بازیابی backup قدیمی. |
| Scalability / Trade-off | فرمان‌های مالک‌محور دانش داده را در سرویس صاحب آن نگه می‌دارند. inventory ناقص ریسک فراموش شدن مقصد را بالا می‌برد. |

### سؤال تکمیلی Technical Team Lead

اگر بعد از حذف، event قدیمی دوباره داده کاربر را ایجاد کند چه کنیم؟

**پاسخ پیشنهادی**

مصرف‌کننده replay باید tombstone/version معتبر را بررسی کند و ایجاد را منع کند. در restore یا migration، اعمال tombstone بخشی از gate بازگشایی است.

**برنامه اجرا و مسئولیت تیم‌ها**

مالک و قرارداد حذف هر dataset تعیین شود. قبل از فعال‌سازی، dry-run پوشش و زمان پاسخ سرویس‌ها با داده آزمایشی.

[بازگشت به فهرست](#contents)

</div>

## 28 Document Ingestion and OCR

<div dir="rtl">

**پردازش سند و استخراج متن** — پردازش فایل سنگین، صف چندمرحله‌ای و کیفیت

[ADR-0001 — سند تصمیم معماری](images/28-document-ingestion-and-ocr/ADR.md)

### صورت مسئله

سازمان فایل PDF یا تصویر دریافت می‌کند و باید متن، فیلدها و نتیجه اعتبارسنجی را با امکان بازبینی انسانی تولید کند.

**نیازمندی‌های عملکردی**

- آپلود مستقیم و دریافت شناسه سند، تشخیص فرمت و امنیت فایل.
- تقسیم صفحه، پردازش OCR و استخراج فیلدها با confidence و model version.
- ترکیب نتایج صفحه و بازبینی دستی موارد کم‌اطمینان.
- پشتیبانی retry مرحله‌ای، مشاهده وضعیت و دانلود نتیجه نسخه‌دار.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability ثبت فایل 99.95%. p95 ثبت متادیتا زیر 250ms.
- p95 پایان پردازش PDF ده‌صفحه‌ای زیر 120s در بار فرضی، کیفیت با مجموعه برچسب‌خورده اندازه‌گیری شود.
- خروجی هر صفحه مربوط به digest فایل و نسخه مدل باشد.
- بار پیک تمرینی 4,000 Read/s برای وضعیت سند و نتیجه خلاصه و 1,000 Write/s برای رخداد پذیرش و وضعیت مرحله.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `OCR Orchestrator`، نمودار Class برای `Result Aggregator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Document Ingestion and OCR](images/28-document-ingestion-and-ocr/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Document Producer | External System | Uploads documents for extraction |
| Document Reviewer | Person | Corrects low-confidence fields |
| Document Ingestion and OCR | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Document Producer | Document Ingestion and OCR | Uploads and retrieves extraction |
| 2 | Document Reviewer | Document Ingestion and OCR | Reviews extracted fields |

### C2 — Container

</div>

![C2 — Document Ingestion and OCR](images/28-document-ingestion-and-ocr/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Document API | Spring Boot | Upload grants and job status |
| Document Store | Object Storage | Quarantined and verified originals |
| Scanner Worker | Java Worker | Validates format and safe content |
| OCR Orchestrator | Java Worker | Creates page tasks and assembles result |
| Page Queue | Kafka | Durable page jobs |
| OCR Worker | Python Worker | Extracts text per page |
| Extraction DB | PostgreSQL | Jobs and result references |

**دلیل انتخاب معماری**

Upload مستقیم به quarantine object انجام می‌شود. Scanner، فایل معتبر را به original store منتقل می‌کند. Orchestrator page taskها را روی صف با سقف concurrency tenant منتشر می‌کند. OCR worker خروجی صفحه را ذخیره می‌کند. Aggregator با شمارش صفحات یکتا نتیجه را نهایی و موارد نامطمئن را به Review Queue می‌فرستد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Document Producer | Document API | Starts and checks job / HTTPS |
| 2 | Document Producer | Document Store | Uploads / HTTPS |
| 3 | Document Reviewer | Document API | Reviews / HTTPS |
| 4 | Document API | Extraction DB | Registers document / SQL |
| 5 | Scanner Worker | Document Store | Reads and verifies / HTTPS |
| 6 | Scanner Worker | Extraction DB | Marks verified / SQL |
| 7 | OCR Orchestrator | Extraction DB | Claims job and updates progress / SQL |
| 8 | OCR Orchestrator | Page Queue | Enqueues page jobs / Kafka |
| 9 | Page Queue | OCR Worker | Consumes / Kafka |
| 10 | OCR Worker | Document Store | Reads and writes page result / HTTPS |
| 11 | OCR Worker | Extraction DB | Commits page metadata / SQL |

### C3 — Component

Container انتخاب‌شده `OCR Orchestrator`.

</div>

![C3 — Document Ingestion and OCR](images/28-document-ingestion-and-ocr/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Job Claimer | Java | Claims verified documents |
| Page Task Planner | Java | Creates bounded page jobs |
| Result Aggregator | Java | Checks completeness and confidence |
| Extraction Repository | Java / JDBC | Reads unique page results |
| Task Publisher | Kafka Client | Publishes durable task command |
| Review Policy | Java | Routes uncertain fields |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Job Claimer | Extraction Repository | Claims job |
| 2 | Job Claimer | Page Task Planner | Plans pages |
| 3 | Page Task Planner | Extraction Repository | Persists page task + outbox |
| 4 | Task Publisher | Extraction Repository | Reads outbox |
| 5 | Task Publisher | Page Queue | Publishes tasks |
| 6 | Result Aggregator | Extraction Repository | Loads page results |
| 7 | Result Aggregator | Review Policy | Classifies review need |
| 8 | Result Aggregator | Extraction Repository | Commits final result |
| 9 | Extraction Repository | Extraction DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Result Aggregator`. کلاس `ResultAggregator` مسئول رفتار اصلی آن است.

</div>

![C4 — Document Ingestion and OCR](images/28-document-ingestion-and-ocr/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ResultAggregator` | class | Combines complete page set |
| `ParseJob` | class | Expected page set |
| `PageResult` | class | Unique result |
| `ExtractionResult` | class | Aggregated output |

### طراحی دیتابیس — ERD

</div>

![ERD — Document Ingestion and OCR](images/28-document-ingestion-and-ocr/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `DOCUMENT` | Verified input |
| `PARSE_JOB` | Extraction attempt |
| `PAGE_RESULT` | Unique page output |
| `FIELD_REVIEW` | Human correction |

**قیدهای مهم داده**

page result بر job_id و page_no یکتا است. job فقط پس از تکمیل شمار مورد انتظار صفحه و نتیجه بررسی نهایی می‌شود. فایل خام با digest و مدل با version ثابت می‌ماند.

**API پیشنهادی**

`POST /documents:prepare-upload`، `POST /documents/{id}:complete-upload`، `GET /documents/{id}/jobs/{job_id}`، `POST /documents/{id}/reviews`. لینک بارگذاری با محدودیت حجم و hash.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پردازش هر صفحه با کلید job/page idempotent باشد. retry صفحه خراب کل سند را تکرار نکند. فرمت نامعتبر terminal و پردازش timeout قابل retry باشد. |
| Security / Privacy | sandbox مفسر فایل، محدودیت اندازه و تعداد صفحه، اسکن بدافزار، object private و عدم ثبت متن سند در log. |
| Observability / Testing | صف صفحات، زمان هر مرحله، GPU/CPU saturation، confidence drift و review rate. تست PDF مخرب، سند هزارصفحه‌ای و crash aggregator. |
| Scalability / Trade-off | fan-out صفحه‌ای پردازش موازی را سریع می‌کند. برای اسناد بزرگ سهمیه tenant مانع monopolization منابع می‌شود. |

### سؤال تکمیلی Technical Team Lead

اگر مدل OCR عوض شود، خروجی قبلی را overwrite کنیم؟

**پاسخ پیشنهادی**

job جدید با model_version جدید ایجاد می‌شود. نتیجه قبلی برای بازبینی حفظ می‌شود و انتخاب نسخه فعال با CAS انجام می‌گیرد.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم ML مالک معیار دقت و artifact مدل، تیم workflow مالک throughput و retry. rollout ابتدا shadow روی نمونه‌های برچسب‌خورده.

[بازگشت به فهرست](#contents)

</div>

## 29 Software Artifact Registry

<div dir="rtl">

**مخزن Artifact نرم‌افزاری** — Content addressability، تغییرناپذیری و زنجیره تأمین

[ADR-0001 — سند تصمیم معماری](images/29-software-artifact-registry/ADR.md)

### صورت مسئله

تیم‌ها image، package و artifact نسخه‌دار منتشر می‌کنند. سیستم باید upload/download حجیم، tag، metadata، provenance و سیاست نگهداری را پشتیبانی کند.

**نیازمندی‌های عملکردی**

- شروع و تکمیل upload چندبخشی و تأیید digest محتوا.
- ثبت manifest و tag با مجوز namespace. جست‌وجو و pull بر digest.
- اسکن آسیب‌پذیری و ثبت نتیجه بر digest و نسخه scanner database.
- retention، pin سرویس‌های فعال و garbage collection blob بدون مرجع.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability pull metadata هدف 99.99%. p95 زیر 150ms.
- Availability شروع push 99.9%. throughput انتقال blob جداگانه پایش شود.
- Artifact تأییدشده از digest و size مورد انتظار انحراف نداشته باشد.
- بار پیک تمرینی 21,000 Read/s برای manifest/tag lookup و مجوز download و 1,500 Write/s برای ثبت رخداد متادیتای upload/tag/scan.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Registry API`، نمودار Class برای `Reference Guard`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Software Artifact Registry](images/29-software-artifact-registry/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| CI Pipeline | External System | Pushes artifacts |
| Deployment System | External System | Pulls pinned artifacts |
| Security Operator | Person | Reviews scans and retention |
| Software Artifact Registry | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | CI Pipeline | Software Artifact Registry | Publishes artifacts |
| 2 | Deployment System | Software Artifact Registry | Pulls by manifest digest |
| 3 | Security Operator | Software Artifact Registry | Reviews provenance and scan |

### C2 — Container

</div>

![C2 — Software Artifact Registry](images/29-software-artifact-registry/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Registry API | Spring Boot | Manages uploads, manifests and tags |
| Verification Worker | Java Worker | Verifies uploaded digest |
| Blob Store | Object Storage | Immutable blob contents |
| Registry DB | PostgreSQL | Manifests and references |
| Regional Pull Cache | HTTP Cache | Caches digest-addressed blobs |
| Lifecycle Worker | Java Worker | Scans and collects eligible blobs |

**دلیل انتخاب معماری**

Registry API metadata را در DB ثبت می‌کند. client از signed URL در blob store با multipart upload استفاده می‌کند. Verify Worker digest و size را تصدیق می‌کند. manifest در تراکنش بعد از آماده بودن blobها ثبت می‌شود. Pull Cache براساس digest محتوا را cache می‌کند. Mark-and-Sweep تنها پس از grace period و بررسی دوباره reference حذف می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | CI Pipeline | Registry API | Push metadata / HTTPS |
| 2 | CI Pipeline | Blob Store | Upload via signed URL / HTTPS |
| 3 | Deployment System | Registry API | Manifest request / HTTPS |
| 4 | Deployment System | Regional Pull Cache | Pull authorized blob / HTTPS |
| 5 | Regional Pull Cache | Blob Store | Fetch by digest / HTTPS |
| 6 | Registry API | Registry DB | Commits metadata / SQL |
| 7 | Verification Worker | Blob Store | Verifies digest / HTTPS |
| 8 | Verification Worker | Registry DB | Marks blob ready / SQL |
| 9 | Security Operator | Registry API | Inspect scan status / HTTPS |
| 10 | Lifecycle Worker | Registry DB | Checks references / SQL |
| 11 | Lifecycle Worker | Blob Store | Scans or removes eligible blob / HTTPS |
| 12 | Registry API | Blob Store | Creates scoped upload grant / HTTPS |

### C3 — Component

Container انتخاب‌شده `Registry API`.

</div>

![C3 — Software Artifact Registry](images/29-software-artifact-registry/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Registry Handler | Java | Authenticates upload and manifest |
| Manifest Service | Java | Validates publish |
| Reference Guard | Java | Requires verified blob references |
| Upload Manager | Java | Grants scoped upload |
| Registry Repository | Java / JDBC | Commits tag and references |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | CI Pipeline | Registry Handler | HTTPS |
| 2 | Deployment System | Registry Handler | HTTPS |
| 3 | Registry Handler | Manifest Service | Publishes or resolves |
| 4 | Registry Handler | Upload Manager | Prepares upload |
| 5 | Manifest Service | Reference Guard | Checks references |
| 6 | Reference Guard | Registry Repository | Reads blob state |
| 7 | Manifest Service | Registry Repository | Commits manifest |
| 8 | Upload Manager | Blob Store | Creates signed URL |
| 9 | Registry Repository | Registry DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Reference Guard`. کلاس `ReferenceGuard` مسئول رفتار اصلی آن است.

</div>

![C4 — Software Artifact Registry](images/29-software-artifact-registry/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ReferenceGuard` | class | Checks ready blob references |
| `ManifestInput` | class | Proposed manifest |
| `BlobRepository` | interface | Verified blob lookup |
| `Validation` | class | Verification outcome |

### طراحی دیتابیس — ERD

</div>

![ERD — Software Artifact Registry](images/29-software-artifact-registry/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `BLOB` | Immutable content |
| `MANIFEST` | Artifact manifest |
| `MANIFEST_BLOB` | Content references |
| `TAG` | Mutable alias |
| `PIN` | Retention protection |

**قیدهای مهم داده**

manifest فقط به blob READY اشاره می‌کند. tag با CAS و digest ثابت منتشر می‌شود. GC هنگام حذف فیزیکی reference و pin را مجدداً بررسی می‌کند.

**API پیشنهادی**

`POST /uploads`، `POST /uploads/{id}:complete`، `GET /repositories/{repo}/manifests/{ref}`، `PUT /repositories/{repo}/tags/{tag}` با `If-Match`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | upload ناقص state موقت دارد و expiration می‌خورد. tag mutable با CAS عوض می‌شود. deployment بر digest pin شود. GC با lock/version و دوباره‌خوانی reference جلوی حذف blob در حال publish را بگیرد. |
| Security / Privacy | namespace ACL، توکن کوتاه‌عمر، اعتبارسنجی provenance و scope دانلود. dedup بین tenantها نباید امکان probe وجود blob خصوصی را فراهم کند. |
| Observability / Testing | pull latency، origin egress، digest mismatch، orphan age و scan lag. تست upload ناقص، هم‌زمانی publish و GC، restore متادیتا. |
| Scalability / Trade-off | dedup بر digest هزینه ذخیره را کاهش می‌دهد. shared storage نیازمند کنترل مالکیت reference و سیاست tenant isolation است. |

### سؤال تکمیلی Technical Team Lead

آیا tag latest برای rollback کافی است؟

**پاسخ پیشنهادی**

tag ممکن است تغییر کند. deployment باید digest immutable و metadata provenance نسخه قبلی را ذخیره کند تا rollback دقیق امکان‌پذیر باشد.

**برنامه اجرا و مسئولیت تیم‌ها**

قرارداد artifact با CI و تیم امنیت را تعریف کنید. ابتدا registry با read-through cache، سپس GC در حالت dry-run و بعد حذف کنترل‌شده.

[بازگشت به فهرست](#contents)

</div>

## 30 Distributed Configuration Service

<div dir="rtl">

**سامانه مدیریت تنظیمات توزیع‌شده** — نسخه تنظیمات، پخش سریع و سازگاری rollout

[ADR-0001 — سند تصمیم معماری](images/30-distributed-config-service/ADR.md)

### صورت مسئله

هزاران instance برنامه تنظیمات غیرمحرمانه خود را از سرویس مرکزی دریافت می‌کنند. تغییر باید validate، مرحله‌ای منتشر و در صورت خطا rollback شود.

**نیازمندی‌های عملکردی**

- ثبت namespace، schema، محیط و revision immutable تنظیمات.
- اعتبارسنجی schema، کنترل انتشار با approval و سازگاری نسخه client.
- دریافت snapshot اولیه و watch به‌روزرسانی با resume token.
- rollout مرحله‌ای و rollback به محتوای نسخه قبلی با revision جدید.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability خواندن snapshot 99.99%. p95 زیر 150ms.
- p99 انتشار تغییر هدف 5s برای client متصل در steady state.
- client قطع‌شده از آخرین snapshot معتبر با سقف staleness تعریف‌شده استفاده کند.
- بار پیک تمرینی 48,000 Read/s برای دریافت snapshot یا polling وضعیت و 240 Write/s برای ثبت تغییر و رخداد انتشار.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Regional Distributor`، نمودار Class برای `Generation Resolver`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Distributed Configuration Service](images/30-distributed-config-service/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Application SDKs | External System | Receive configuration snapshots |
| Platform Operator | Person | Publishes approved configuration |
| Distributed Configuration Service | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Application SDKs | Distributed Configuration Service | Reads snapshots and watches updates |
| 2 | Platform Operator | Distributed Configuration Service | Manages versioned configuration |

### C2 — Container

</div>

![C2 — Distributed Configuration Service](images/30-distributed-config-service/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Config Control API | Spring Boot | Validates and records revisions |
| Release Controller | Java Worker | Activates rollout cohorts |
| Revision DB | PostgreSQL | Policy, revision and generation |
| Snapshot Store | Object Storage | Content-addressed configs |
| Regional Distributor | Go Service | Serves snapshots and watches |
| Release Stream | Kafka | Ordered publication events |

**دلیل انتخاب معماری**

Control Plane revision را در DB و snapshot content-addressed ذخیره می‌کند. Release Controller نسل انتشار متناسب با cohort را انتخاب می‌کند. Regional Distributor cache نسخه و watch دارد. SDK ابتدا snapshot معتبر می‌گیرد و سپس تغییر را با cursor دریافت و به‌شکل اتمیک در حافظه swap می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Platform Operator | Config Control API | Creates revision / HTTPS |
| 2 | Config Control API | Revision DB | Commits metadata / SQL |
| 3 | Config Control API | Snapshot Store | Writes snapshot / HTTPS |
| 4 | Release Controller | Revision DB | Commits active generation / SQL |
| 5 | Revision DB | Release Stream | Publishes generation / CDC |
| 6 | Release Stream | Regional Distributor | Consumes / Kafka |
| 7 | Regional Distributor | Snapshot Store | Loads immutable revision / HTTPS |
| 8 | Application SDKs | Regional Distributor | GET and watch / HTTPS |

### C3 — Component

Container انتخاب‌شده `Regional Distributor`.

</div>

![C3 — Distributed Configuration Service](images/30-distributed-config-service/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Snapshot Handler | Go | Serves initial snapshot |
| Watch Handler | Go | Registers clients and cursors |
| Generation Resolver | Go | Chooses current cohort revision |
| Release Listener | Go | Consumes publication events |
| Snapshot Cache | Go | Caches digest and body |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Application SDKs | Snapshot Handler | HTTPS |
| 2 | Application SDKs | Watch Handler | SSE |
| 3 | Release Stream | Release Listener | Consumes |
| 4 | Release Listener | Generation Resolver | Advances generation |
| 5 | Watch Handler | Generation Resolver | Resolves current generation |
| 6 | Snapshot Handler | Generation Resolver | Resolves snapshot |
| 7 | Generation Resolver | Snapshot Cache | Loads body |
| 8 | Snapshot Cache | Snapshot Store | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Generation Resolver`. کلاس `GenerationResolver` مسئول رفتار اصلی آن است.

</div>

![C4 — Distributed Configuration Service](images/30-distributed-config-service/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `GenerationResolver` | class | Selects valid revision |
| `ClientContext` | class | Client state |
| `ReleaseSnapshot` | class | Immutable release |
| `RevisionRef` | class | Resolved content |

### طراحی دیتابیس — ERD

</div>

![ERD — Distributed Configuration Service](images/30-distributed-config-service/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `NAMESPACE` | Isolation boundary |
| `REVISION` | Immutable config |
| `RELEASE` | Publication generation |
| `CLIENT_ACK` | Observed rollout |

**قیدهای مهم داده**

revision محتوایی ثابت است و generation انتشار تنها صعودی است. rollback یک generation جدید به محتوای نسخه قبلی می‌سازد. FK revision شامل namespace است.

**API پیشنهادی**

`PUT /namespaces/{id}/revisions (If-Match)`، `POST /namespaces/{id}/releases`، `GET /config/{namespace}?revision=...`، `GET /watch?cursor=...`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | شکاف revision یا cursor قدیمی با full snapshot بازیابی شود. reconnect با jitter. هنگام rollback نسل جدید با محتوای قبلی منتشر شود تا cache از ترتیب خارج نشود. |
| Security / Privacy | RBAC namespace/environment، audit approval و validate digest. secrets از مسیر مدیریت راز جدا دریافت شوند. |
| Observability / Testing | generation skew، oldest disconnected client، reconnect rate و watch fan-out latency. تست قطعی منطقه و تغییر schema ناسازگار. |
| Scalability / Trade-off | watch latency انتشار را کم می‌کند. polling ساده‌تر اما بار و زمان انتشار با تعداد instance افزایش می‌یابد. cache منطقه‌ای هزینه اتصال را کاهش می‌دهد. |

### سؤال تکمیلی Technical Team Lead

آیا شماره revision در rollback باید کاهش یابد؟

**پاسخ پیشنهادی**

خیر. rollback همان محتوای قبلی را با نسل انتشار افزایشی جدید ارائه می‌کند تا client و cache بتوانند ترتیب را قطعی تشخیص دهند.

**برنامه اجرا و مسئولیت تیم‌ها**

SDK و schema contract مالک مشخص داشته باشند. ابتدا محیط آزمایشی، سپس cohort کوچک تولید و gate بر سلامت سرویس مصرف‌کننده.

[بازگشت به فهرست](#contents)

</div>

## 31 Distributed Lock and Lease Coordination

<div dir="rtl">

**سرویس هماهنگی قفل و Lease توزیع‌شده** — Linearizability، fencing و تحمل partition

[ADR-0001 — سند تصمیم معماری](images/31-distributed-lock-coordination/ADR.md)

### صورت مسئله

Workerهای چند میزبان برای منابع مشترک به lease کوتاه‌مدت، تمدید و آزادسازی نیاز دارند. worker قدیمی پس از وقفه یا قطع شبکه نباید بتواند روی منبع حفاظت‌شده بنویسد.

**نیازمندی‌های عملکردی**

- گرفتن lock بر کلید منبع با TTL، owner و fencing token صعودی.
- renew و release فقط توسط دارنده معتبر و token درست.
- استعلام وضعیت و watch اختیاری. انقضای lease و واگذاری به مالک جدید.
- کنترل quota و محدودیت کلیدهای داغ.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability write هدف 99.95% در حضور quorum. p95 acquire زیر 50ms در یک منطقه بدون contention.
- هیچ دو acquire موفق با lease فعال هم‌پوشان برای یک کلید صادر نشود. downstream token قدیمی را رد کند.
- RTO تغییر leader هدف 10s در خرابی تک replica.
- بار پیک تمرینی 6,000 Read/s برای استعلام وضعیت (linearizable) و 30,000 Write/s برای acquire/renew/release پذیرفته‌شده در log.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Consensus Node`، نمودار Class برای `Lease Transition Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Distributed Lock and Lease Coordination](images/31-distributed-lock-coordination/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Worker Services | External System | Acquire and renew resource leases |
| Protected Resource | External System | Validates fencing tokens |
| Distributed Lock and Lease Coordination | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Worker Services | Distributed Lock and Lease Coordination | Acquires, renews and releases lease |
| 2 | Distributed Lock and Lease Coordination | Worker Services | Returns fencing token |
| 3 | Worker Services | Protected Resource | Performs fenced operation |

### C2 — Container

</div>

![C2 — Distributed Lock and Lease Coordination](images/31-distributed-lock-coordination/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Lease API | Go Service | Validates namespace and routes key |
| Consensus Node | Go Service | Replicated linearizable lease state |
| Consensus Storage | WAL and Snapshots | Durable log and token history |
| Watch API | Go Service | Streams committed changes |

**دلیل انتخاب معماری**

API کلید را به consensus shard ثابت route می‌کند. Leader هر تغییر را از طریق quorum commit می‌کند. انتقال نسل و token durable است. کاربر lease را دوره‌ای renew می‌کند. منبع مقصد در تراکنش خود fencing token را کنترل می‌کند. برای کلید واحد، ترتیب توسط یک shard authoritative تعیین می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Worker Services | Lease API | Acquire and renew / gRPC |
| 2 | Lease API | Consensus Node | Routes command to leader / gRPC |
| 3 | Consensus Node | Consensus Storage | Replicates WAL per node |
| 4 | Watch API | Consensus Node | Reads committed state / gRPC |
| 5 | Worker Services | Watch API | Watches lease events / SSE |
| 6 | Worker Services | Protected Resource | Fenced write / gRPC |

### C3 — Component

Container انتخاب‌شده `Consensus Node`.

</div>

![C3 — Distributed Lock and Lease Coordination](images/31-distributed-lock-coordination/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Consensus Handler | Go | Receives replicated command |
| Lease State Machine | Go | Applies ordered state transitions |
| Lease Transition Policy | Go | Validates ownership and expiry |
| Fencing Allocator | Go | Advances durable token |
| Log Repository | Go | Persists log and snapshots |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Lease API | Consensus Handler | Command / gRPC |
| 2 | Consensus Handler | Log Repository | Writes committed log |
| 3 | Consensus Handler | Lease State Machine | Applies committed command |
| 4 | Lease State Machine | Lease Transition Policy | Checks ownership |
| 5 | Lease State Machine | Fencing Allocator | Allocates new generation |
| 6 | Lease State Machine | Log Repository | Saves snapshot |
| 7 | Log Repository | Consensus Storage | Disk WAL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Lease Transition Policy`. کلاس `LeaseTransitionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Distributed Lock and Lease Coordination](images/31-distributed-lock-coordination/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `LeaseTransitionPolicy` | class | Checks ownership and expiry |
| `LeaseState` | class | Authoritative lease state |
| `LeaseCommand` | class | Replicated input |
| `LeaseResult` | class | Deterministic outcome |

### طراحی دیتابیس — ERD

</div>

![ERD — Distributed Lock and Lease Coordination](images/31-distributed-lock-coordination/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `LOCK_STATE` | Consensus state |
| `LEASE_OPERATION` | Dedup result |
| `RESOURCE_FENCE` | Persisted by protected resource |

**قیدهای مهم داده**

ERD مدل منطقی state machine است، نه الزام SQL. token برای یک key پس از انقضا بازنشانی نمی‌شود. RESOURCE_FENCE در سامانه مقصد مستقل و به‌صورت اتمیک با اثر نهایی کنترل می‌شود.

**API پیشنهادی**

`POST /locks/{key}:acquire` با request_id، `POST /locks/{key}:renew`، `POST /locks/{key}:release`، `GET /locks/{key}`. conflict برای دارنده دیگر.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در minority partition عملیات write جدید fail شود. بعد از leader election، lease expiration با semantics زمان تعریف‌شده و حفظ safety ادامه یابد. pause طولانی worker توسط downstream fencing مهار شود. |
| Security / Privacy | احراز هویت service، namespace isolation و محدودیت TTL/key. token برای کنترل ترتیب است و باید همراه با مجوز منبع اعتبارسنجی شود. |
| Observability / Testing | quorum health، leader election، renew latency، contention و stale token rejects. تست pause worker، partition شبکه و clock skew. |
| Scalability / Trade-off | واگذاری فوری در partition باعث ضعیف شدن تضمین اختصاصی قفل می‌شود. در این طراحی availability write تابع quorum است و تنها برای عملیات واقعاً نیازمند lock استفاده می‌شود. |

### سؤال تکمیلی Technical Team Lead

اگر Worker A بعد از پایان lease و گرفتن lock توسط B بیدار شود چه می‌شود؟

**پاسخ پیشنهادی**

B token بزرگ‌تر دارد. مقصد پس از مشاهده token جدید، token قدیمی A را رد می‌کند. برای جلوگیری از side effect در زمان گذار نیز مقصد باید قرارداد fencing و اعتبار نسل را اعمال کند.

**برنامه اجرا و مسئولیت تیم‌ها**

سرویس lock با SDK استاندارد و مثال fencing به تیم‌ها عرضه شود. ابتدا تست fault injection و سپس workloadهای غیرحساس.

[بازگشت به فهرست](#contents)

</div>

## 32 Content Moderation Platform

<div dir="rtl">

**پلتفرم بررسی و تعدیل محتوا** — پردازش ناهم‌زمان، تصمیم نسخه‌دار و صف انسانی

[ADR-0001 — سند تصمیم معماری](images/32-content-moderation-platform/ADR.md)

### صورت مسئله

یک سرویس محتوای تولیدشده کاربران باید متن، تصویر و ویدئو را طبق سیاست فرضی بررسی، تصمیم publish/restrict/review بگیرد و امکان اعتراض داشته باشد.

**نیازمندی‌های عملکردی**

- دریافت رخداد محتوای نسخه‌دار و اجرای بررسی‌های خودکار.
- تصمیم طبق نوع محتوا، نسخه policy، confidence و خطر.
- صف بررسی انسانی با اولویت و SLA متفاوت، ثبت دلیل و شواهد.
- اعتراض و بازبینی مستقل و به‌روزکردن visibility از طریق command.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability ingest هدف 99.99%. p95 ثبت زیر 150ms.
- p95 بررسی متن زیر 2s و تصویر زیر 10s، ویدئو برحسب مدت جدا اندازه‌گیری شود.
- هیچ تصمیمی برای نسخه قبلی محتوا visibility نسخه جدید را تغییر ندهد.
- بار پیک تمرینی 6,000 Read/s برای وضعیت محتوا و صف بررسی و 20,000 Write/s برای رخداد ingest/decision/review ثبت‌شده.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Policy Worker`، نمودار Class برای `Decision Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Content Moderation Platform](images/32-content-moderation-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Content Service | External System | Publishes versioned user content |
| Moderator | Person | Reviews and adjudicates appeals |
| Inference Provider | External System | Returns classification signals |
| Content Moderation Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Content Service | Content Moderation Platform | Submits new content revision |
| 2 | Content Moderation Platform | Content Service | Applies versioned visibility action |
| 3 | Moderator | Content Moderation Platform | Reviews cases and appeals |
| 4 | Content Moderation Platform | Inference Provider | Requests classification |

### C2 — Container

</div>

![C2 — Content Moderation Platform](images/32-content-moderation-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Moderation API | Spring Boot | Ingest and human review |
| Moderation Stream | Kafka | Durable content events |
| Classifier Worker | Python Worker | Extracts risk signals |
| Policy Worker | Java Worker | Applies policy and routes review |
| Moderation DB | PostgreSQL | Assessment, decision and review |
| Visibility Adapter | Java Worker | Applies versioned action |

**دلیل انتخاب معماری**

Intake stream را با partition محتوا تغذیه می‌کند. Classifierهای متن و تصویر نتایج را ثبت می‌کنند. Policy Engine با نسخه همان محتوا تصمیم می‌سازد. موارد ابهام به priority queue می‌روند. Action Adapter فرمان visibility را با expected content version به سرویس محتوا می‌فرستد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Content Service | Moderation API | Content revision / HTTPS |
| 2 | Moderator | Moderation API | Review or appeal / HTTPS |
| 3 | Moderation API | Moderation DB | Commits case and outbox / SQL |
| 4 | Moderation DB | Moderation Stream | Publishes revision / CDC |
| 5 | Moderation Stream | Classifier Worker | Consumes / Kafka |
| 6 | Classifier Worker | Inference Provider | Inference / HTTPS |
| 7 | Classifier Worker | Moderation DB | Records assessment / SQL |
| 8 | Policy Worker | Moderation DB | Reads assessment and writes decision / SQL |
| 9 | Visibility Adapter | Moderation DB | Claims decision / SQL |
| 10 | Visibility Adapter | Content Service | Conditional visibility update / HTTPS |

### C3 — Component

Container انتخاب‌شده `Policy Worker`.

</div>

![C3 — Content Moderation Platform](images/32-content-moderation-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Assessment Poller | Java | Claims ready assessment |
| Moderation Service | Java | Coordinates decision |
| Decision Policy | Java | Maps signals to versioned verdict |
| Review Router | Java | Creates priority review task |
| Decision Repository | Java / JDBC | Commits decision and outbox |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Assessment Poller | Decision Repository | Claims assessment |
| 2 | Assessment Poller | Moderation Service | Processes |
| 3 | Moderation Service | Decision Policy | Evaluates policy |
| 4 | Moderation Service | Review Router | Routes uncertain result |
| 5 | Moderation Service | Decision Repository | Commits verdict |
| 6 | Review Router | Decision Repository | Writes task |
| 7 | Decision Repository | Moderation DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Decision Policy`. کلاس `DecisionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Content Moderation Platform](images/32-content-moderation-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DecisionPolicy` | class | Evaluates uncertainty by class |
| `Assessment` | class | Versioned evidence |
| `PolicyVersion` | class | Approved risk rules |
| `Verdict` | class | Action decision |

### طراحی دیتابیس — ERD

</div>

![ERD — Content Moderation Platform](images/32-content-moderation-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `CONTENT_REVISION` | Versioned content |
| `ASSESSMENT` | Classifier evidence |
| `DECISION` | Versioned decision |
| `REVIEW_TASK` | Human review |
| `APPEAL` | Appeal |

**قیدهای مهم داده**

فرمان visibility با content_id و expected version ارسال می‌شود. decision و review دارای revision مستقل هستند. تصمیم نسخه قدیمی حق تغییر نسخه تازه را ندارد.

**API پیشنهادی**

`POST /moderation/events:batch`، `GET /moderation/items/{id}?version=...`، `POST /reviews/{id}/decision (If-Match)`، `POST /appeals`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | تاخیر یا شکست مدل برای دسته‌های ریسک بالا طبق سیاست به pending/review منجر شود. command دیررس با expected version رد و moderation نسخه جدید آغاز شود. |
| Security / Privacy | مدرک فقط برای بازبین مجاز و مدت محدود. redaction داده هویتی و audit تصمیم مدیر. دسترسی cross-tenant مسدود شود. |
| Observability / Testing | نرخ false positive/negative روی sample برچسب‌خورده، oldest review به تفکیک اولویت، stale command و drift مدل. تست اعتراض و تغییر محتوا. |
| Scalability / Trade-off | بررسی قبل از انتشار برای دسته پرخطر اثر انتشار نامطلوب را کاهش می‌دهد و latency کاربر را افزایش می‌دهد. بررسی بعد از انتشار فقط برای سطح ریسک پذیرفته‌شده. |

### سؤال تکمیلی Technical Team Lead

وقتی classifier مطمئن نیست، آیا امتیاز 50% را همیشه به reject تبدیل کنیم؟

**پاسخ پیشنهادی**

آستانه برای هر کلاس و هزینه خطا تعریف می‌شود. ناحیه عدم قطعیت می‌تواند به review برود و تصمیم نهایی با policy و نسخه مدل ثبت شود.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم policy و مدل معیار دسته‌های حساس را تعیین کنند. ابتدا shadow mode و نمونه‌گیری مستقل برای اندازه‌گیری کیفیت، سپس rollout مرحله‌ای.

[بازگشت به فهرست](#contents)

</div>

## 33 Personalized Recommendation Platform

<div dir="rtl">

**پلتفرم پیشنهاد شخصی‌سازی‌شده** — Candidate retrieval، ranking و تازگی ویژگی‌ها

[ADR-0001 — سند تصمیم معماری](images/33-personalized-recommendation-platform/ADR.md)

### صورت مسئله

یک سرویس محتوا یا فروشگاه باید به کاربر فهرست شخصی‌سازی‌شده بدهد، تعاملات را دریافت، ویژگی‌ها را به‌روز و نسخه مدل را قابل مقایسه کند.

**نیازمندی‌های عملکردی**

- دریافت impression/click/conversion با شناسه رویداد و context.
- ساخت candidate از چند منبع، فیلتر eligibility و ranking برای کاربر.
- سرویس توصیه صفحه‌بندی‌شده با fallback برای کاربران جدید.
- انتشار مدل و feature schema نسخه‌دار و ثبت exposure برای تحلیل.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability توصیه 99.95%. p95 درخواست top-50 زیر 180ms.
- p99 به‌روزرسانی ویژگی تعاملی زیر 60s. مدل offline با زمان‌بندی مستقل.
- هر توصیه باید پس از فیلتر موجودی، محدودیت دسترسی و سیاست محتوا ارائه شود.
- بار پیک تمرینی 70,000 Read/s برای درخواست recommendation API و 40,000 Write/s برای رویداد تعامل/impression پذیرفته‌شده.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Recommendation API`، نمودار Class برای `Eligibility Filter`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Personalized Recommendation Platform](images/33-personalized-recommendation-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Product Application | External System | Requests ranked items |
| ML Operator | Person | Publishes model and observes experiments |
| Catalog and Eligibility | External System | Provides allowed-item state |
| Personalized Recommendation Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Application | Personalized Recommendation Platform | Requests recommendations and records interactions |
| 2 | ML Operator | Personalized Recommendation Platform | Publishes model versions |
| 3 | Personalized Recommendation Platform | Catalog and Eligibility | Checks current item eligibility |

### C2 — Container

</div>

![C2 — Personalized Recommendation Platform](images/33-personalized-recommendation-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Recommendation API | Go Service | Serves ranked recommendations |
| Interaction Intake | Go Service | Accepts impression and click |
| Interaction Stream | Kafka | Durable interaction events |
| Feature Worker | Python Worker | Computes online features |
| Online Feature Store | Redis | Fresh versioned feature values |
| Candidate Index | Vector Index | Retrieves candidate items |
| Ranking Service | Python Inference | Scores ranked candidates |
| Model Registry | Object Storage | Immutable model artifacts |

**دلیل انتخاب معماری**

Interaction Intake رویداد را به stream می‌فرستد. Feature Processor وضعیت کاربران را به Online Feature Store و داده آموزش منتقل می‌کند. Recommendation API از Candidate Index و Popularity Store نمونه می‌گیرد، ranker را با feature نسخه درست اجرا و فیلتر eligibility نهایی را اعمال می‌کند. fallback بر آیتم محبوب مجاز است.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Application | Recommendation API | Recommendations / HTTPS |
| 2 | Product Application | Interaction Intake | Interactions / HTTPS |
| 3 | Interaction Intake | Interaction Stream | Appends / Kafka |
| 4 | Interaction Stream | Feature Worker | Consumes / Kafka |
| 5 | Feature Worker | Online Feature Store | Updates features / RESP |
| 6 | Recommendation API | Candidate Index | Retrieves candidates / gRPC |
| 7 | Recommendation API | Online Feature Store | Reads features / RESP |
| 8 | Recommendation API | Ranking Service | Scores top candidates / gRPC |
| 9 | ML Operator | Model Registry | Publishes artifacts / HTTPS |
| 10 | Ranking Service | Model Registry | Loads pinned artifact / HTTPS |
| 11 | Recommendation API | Catalog and Eligibility | Checks eligibility / HTTPS |

### C3 — Component

Container انتخاب‌شده `Recommendation API`.

</div>

![C3 — Personalized Recommendation Platform](images/33-personalized-recommendation-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Recommendation Handler | Go | Validates request context |
| Recommendation Service | Go | Runs retrieval and ranking |
| Candidate Retriever | Go | Fetches multiple candidate sources |
| Feature Loader | Go | Loads compatible features |
| Ranker Adapter | gRPC Client | Calls model service |
| Eligibility Filter | Go | Checks item visibility and limits |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Application | Recommendation Handler | HTTPS |
| 2 | Recommendation Handler | Recommendation Service | Requests top K |
| 3 | Recommendation Service | Candidate Retriever | Gets candidates |
| 4 | Candidate Retriever | Candidate Index | gRPC |
| 5 | Recommendation Service | Feature Loader | Loads inputs |
| 6 | Feature Loader | Online Feature Store | RESP |
| 7 | Recommendation Service | Ranker Adapter | Scores |
| 8 | Ranker Adapter | Ranking Service | gRPC |
| 9 | Recommendation Service | Eligibility Filter | Filters ranked list |
| 10 | Eligibility Filter | Catalog and Eligibility | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Eligibility Filter`. کلاس `EligibilityFilter` مسئول رفتار اصلی آن است.

</div>

![C4 — Personalized Recommendation Platform](images/33-personalized-recommendation-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `EligibilityFilter` | class | Enforces eligibility on ranked list |
| `RankedItem` | class | Candidate score |
| `EligibilityPort` | interface | Current item policy |
| `RequestContext` | class | Request context |

### طراحی دیتابیس — ERD

</div>

![ERD — Personalized Recommendation Platform](images/33-personalized-recommendation-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `INTERACTION` | Durable events |
| `MODEL_VERSION` | Deployment version |
| `EXPOSURE` | Recommendation exposure |
| `EXPOSURE_ITEM` | Ranked exposure |
| `ONLINE_FEATURE` | Feature snapshot |

**قیدهای مهم داده**

event_id یکتا، مدل و feature schema باید سازگار باشند. EXPOSURE و اقلام واقعی served ثبت شوند و زمان ویژگی برای آموزش historical لحاظ شود.

**API پیشنهادی**

`GET /recommendations?surface=home&limit=50&cursor=...`، `POST /interactions:batch`، `POST /internal/models/{version}:activate`. پاسخ شامل request_id/model_version.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر feature timestamp یا schema ناسازگار است، مدل fallback مشخص انتخاب شود. timeout هر منبع candidate محدود و نتیجه جزئی مجاز باشد. از آینده‌نگری در feature offline با point-in-time join جلوگیری شود. |
| Security / Privacy | شناسه شبه‌ناشناس در feature، دسترسی به تاریخچه تعامل محدود، رعایت visibility در فیلتر نهایی و حذف feature مطابق سیاست. |
| Observability / Testing | p95 ranking، feature freshness، eligible result count، CTR/conversion و معیار کیفیت/پوشش. تست cold start، مدل جدید و قطع feature store. |
| Scalability / Trade-off | ranking سنگین کیفیت احتمالی بیشتری دارد و latency/هزینه CPU/GPU را افزایش می‌دهد. candidate retrieval و محدود کردن تعداد ارزیابی از هزینه می‌کاهد. |

### سؤال تکمیلی Technical Team Lead

آیا می‌توان مدل جدید را فقط براساس CTR بالاتر به تولید برد؟

**پاسخ پیشنهادی**

CTR یکی از معیارهاست. کیفیت، conversion، latency، تنوع و guardrailهای سطح سرویس نیز در آزمایش کنترل‌شده مقایسه می‌شوند.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم ML مالک model card و metric offline، تیم سرویس مالک latency budget و fallback. انتشار shadow سپس A/B محدود با guardrail.

[بازگشت به فهرست](#contents)

</div>

## 34 Distributed Object Storage Platform

<div dir="rtl">

**پلتفرم ذخیره‌سازی اشیای توزیع‌شده** — Multipart upload، durability و metadata consistency

[ADR-0001 — سند تصمیم معماری](images/34-object-storage-platform/ADR.md)

### صورت مسئله

سرویس عمومی ذخیره‌سازی فایل باید objectهای بزرگ را به‌صورت multipart دریافت و دانلود، نسخه‌گذاری و lifecycle را پشتیبانی کند. شکست node نباید object تأییدشده را غیرقابل بازخوانی کند.

**نیازمندی‌های عملکردی**

- ساخت bucket با policy و versioning. PUT/GET/HEAD/LIST و range read.
- multipart upload، checksum جزء و complete اتمیک manifest.
- ثبت نسخه object، delete marker و lifecycle expiration.
- ترمیم shard از replica/erasure coding و garbage collection قطعات orphan.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability GET هدف 99.99% و PUT هدف 99.95%. p95 پاسخ metadata زیر 100ms.
- read-after-write برای version تأییدشده. اهداف دوام بر پایه failure model و تست repair تعیین شوند.
- هیچ complete موفق قبل از تحقق سیاست durability و commit metadata صادر نشود.
- بار پیک تمرینی 50,000 Read/s برای HEAD/LIST محدود یا آغاز GET و 7,500 Write/s برای رخدادهای متادیتا PUT/delete/multipart.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Metadata Service`، نمودار Class برای `Durability Guard`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Distributed Object Storage Platform](images/34-object-storage-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Storage Client | External System | Uploads and downloads objects |
| Platform Operator | Person | Manages lifecycle and monitors repair |
| Distributed Object Storage Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Storage Client | Distributed Object Storage Platform | Creates buckets and accesses objects |
| 2 | Platform Operator | Distributed Object Storage Platform | Manages policy and repairs |

### C2 — Container

</div>

![C2 — Distributed Object Storage Platform](images/34-object-storage-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Object API Gateway | Go Service | Authorizes requests and routes metadata |
| Metadata Service | Go Service | Commits manifests and versions |
| Metadata DB | Distributed KV / Consensus | Authoritative object namespace |
| Storage Coordinator | Go Service | Places and verifies parts |
| Storage Nodes | Distributed Block Store | Persist redundant chunks |
| Repair and Lifecycle Worker | Go Worker | Repairs and reclaims chunks |

**دلیل انتخاب معماری**

Gateway مجوز را بررسی و metadata partition بر bucket/key را پیدا می‌کند. Storage Coordinator parts را روی failure domainهای مستقل می‌نویسد و checksum ثبت می‌کند. Complete پس از تأیید تعداد replica لازم، manifest immutable و pointer نسخه را تراکنشی commit می‌کند. Repairer و lifecycle worker جدا هستند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Storage Client | Object API Gateway | Object operations / HTTPS |
| 2 | Platform Operator | Object API Gateway | Admin policy / HTTPS |
| 3 | Object API Gateway | Metadata Service | Object namespace / gRPC |
| 4 | Metadata Service | Metadata DB | Metadata transaction / gRPC |
| 5 | Object API Gateway | Storage Coordinator | Streams object or range / gRPC |
| 6 | Storage Coordinator | Storage Nodes | Writes or reads fragments / gRPC |
| 7 | Storage Coordinator | Metadata Service | Reports durable part / gRPC |
| 8 | Repair and Lifecycle Worker | Metadata Service | Reads manifests / gRPC |
| 9 | Repair and Lifecycle Worker | Storage Coordinator | Repairs or deletes / gRPC |

### C3 — Component

Container انتخاب‌شده `Metadata Service`.

</div>

![C3 — Distributed Object Storage Platform](images/34-object-storage-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Metadata Handler | Go | Handles namespace requests |
| Object Version Service | Go | Coordinates completion and visibility |
| Durability Guard | Go | Requires verified placements |
| Manifest Builder | Go | Builds immutable manifest |
| Metadata Repository | Go / KV Client | CAS commits object version |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Object API Gateway | Metadata Handler | gRPC |
| 2 | Metadata Handler | Object Version Service | Completes upload |
| 3 | Storage Coordinator | Metadata Handler | Reports verified parts |
| 4 | Object Version Service | Durability Guard | Validates placements |
| 5 | Durability Guard | Metadata Repository | Loads part metadata |
| 6 | Object Version Service | Manifest Builder | Builds manifest |
| 7 | Object Version Service | Metadata Repository | Commits pointer |
| 8 | Metadata Repository | Metadata DB | Transaction |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Durability Guard`. کلاس `DurabilityGuard` مسئول رفتار اصلی آن است.

</div>

![C4 — Distributed Object Storage Platform](images/34-object-storage-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DurabilityGuard` | class | Checks independent failure domains |
| `PartReceipt` | class | Verified fragment receipts |
| `PlacementPolicy` | class | Durability threshold |
| `Verification` | class | Result |

### طراحی دیتابیس — ERD

</div>

![ERD — Distributed Object Storage Platform](images/34-object-storage-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `BUCKET` | Namespace |
| `OBJECT_VERSION` | Committed object |
| `UPLOAD` | Temporary upload |
| `PART` | Verified part |
| `MANIFEST` | Durable immutable reference |

**قیدهای مهم داده**

مدل منطقی KV با تراکنش metadata. تنها پس از کافی بودن placementها manifest commit می‌شود. object pointer معتبر باید به manifest آماده ارجاع دهد.

**API پیشنهادی**

`POST /buckets/{bucket}/uploads`، `PUT /uploads/{id}/parts/{n}`، `POST /uploads/{id}:complete`، `GET /buckets/{bucket}/objects/{key}` با `Range` و `version_id`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از crash در complete، request ID نتیجه commit یا وضعیت upload را بازیابی کند. metadata pointer فقط به manifest آماده اشاره کند. حذف فیزیکی بعد از tombstone، کنترل reference نسخه و grace period انجام شود. |
| Security / Privacy | policy bucket، credential محدود، TLS و رمزنگاری object. tenant isolation در مسیر metadata و placement. signed URL محدود به عملیات و key. |
| Observability / Testing | replica/fragment کمبود، checksum mismatch، repair backlog، metadata latency و range throughput. تست از دست‌رفتن disk/zone، multipart ناقص و bit corruption. |
| Scalability / Trade-off | سه replica هزینه و تعمیر ساده‌تری دارد. erasure coding فضای کمتر اما CPU، read amplification و repair پیچیده‌تر دارد. انتخاب بر workload و failure domain است. |

### سؤال تکمیلی Technical Team Lead

اگر همه partها روی دیسک باشند ولی manifest commit نشده باشد، GET باید فایل را برگرداند؟

**پاسخ پیشنهادی**

GET فقط نسخه commit‌شده را می‌بیند. partهای آماده هنوز object قابل انتشار محسوب نمی‌شوند. upload با همان شناسه تکمیل یا بعد از TTL پاک می‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

ابتدا نسخه ساده با replication و chaos test. بعد از اثبات repair و benchmark، erasure coding برای داده سرد با مهاجرت مرحله‌ای.

[بازگشت به فهرست](#contents)

</div>

## 35 Database Schema Migration Platform

<div dir="rtl">

**پلتفرم مهاجرت Schema دیتابیس** — Online migration، Backfill و سازگاری چندنسخه‌ای

[ADR-0001 — سند تصمیم معماری](images/35-database-schema-migration-platform/ADR.md)

### صورت مسئله

تیم‌های محصول باید تغییر schema پایگاه داده بزرگ را با کمترین اختلال، ردیابی پیشرفت و امکان توقف انجام دهند. بعضی نسخه‌های قدیمی برنامه در زمان migration فعال‌اند.

**نیازمندی‌های عملکردی**

- ثبت migration plan نسخه‌دار، وابستگی، approvals و preflight.
- اجرای expand، backfill قطعه‌ای، validation و contract با gate.
- تنظیم نرخ backfill برحسب latency و replica lag، pause/resume.
- ثبت checkpoint، وضعیت targetها و برنامه forward-fix یا rollback مجاز.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability Control Plane 99.9%. p95 دریافت وضعیت زیر 300ms.
- هدف افزایش p99 latency مسیر اصلی حداکثر 10% نسبت به baseline تحت بار آزمون.
- یک migration ناسازگار در هر target و اجرای contract پس از احراز سازگاری همه clientهای فعال.
- بار پیک تمرینی 1,800 Read/s برای وضعیت plan و پیشرفت target و 360 Write/s برای ثبت checkpoint، مرحله یا تأیید.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Migration Orchestrator`، نمودار Class برای `Stage Transition Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Database Schema Migration Platform](images/35-database-schema-migration-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Developer | Person | Creates approved migration plan |
| Database Operator | Person | Monitors and pauses target runs |
| Product Databases | External System | Own existing production data |
| Monitoring System | External System | Provides target health and version signals |
| Database Schema Migration Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Developer | Database Schema Migration Platform | Submits migration plan |
| 2 | Database Operator | Database Schema Migration Platform | Approves and monitors rollout |
| 3 | Database Schema Migration Platform | Product Databases | Executes bounded migration stages |
| 4 | Database Schema Migration Platform | Monitoring System | Queries target health |

### C2 — Container

</div>

![C2 — Database Schema Migration Platform](images/35-database-schema-migration-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Migration API | Spring Boot | Plan validation and status |
| Migration DB | PostgreSQL | Plans and checkpoints |
| Migration Orchestrator | Java Worker | Schedules safe stage transitions |
| Backfill Worker | Java Worker | Applies bounded batches |
| Schema Adapter | Java Service | Executes verified DDL |
| Safety Gate Service | Java Service | Evaluates rollout signals |

**دلیل انتخاب معماری**

Control Plane plan را validate و immutable ذخیره می‌کند. Orchestrator per target lease/fencing می‌گیرد. Schema Adapter مرحله DDL مناسب موتور را انجام می‌دهد. Backfill Worker شرط version/value دارد و checkpoint ثبت می‌کند. Safety Gate از metrics DB و نسخه active app برای ادامه تصمیم می‌گیرد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Developer | Migration API | Submits plan / HTTPS |
| 2 | Database Operator | Migration API | Approves or pauses / HTTPS |
| 3 | Migration API | Migration DB | Writes plan / SQL |
| 4 | Migration Orchestrator | Migration DB | Claims target and records stage / SQL |
| 5 | Migration Orchestrator | Schema Adapter | Executes approved stage / gRPC |
| 6 | Schema Adapter | Product Databases | Verified DDL / SQL |
| 7 | Migration Orchestrator | Backfill Worker | Starts bounded chunk / gRPC |
| 8 | Backfill Worker | Product Databases | Conditional update / SQL |
| 9 | Backfill Worker | Migration DB | Checkpoint / SQL |
| 10 | Migration Orchestrator | Safety Gate Service | Checks health / gRPC |
| 11 | Safety Gate Service | Monitoring System | Reads metrics / HTTPS |

### C3 — Component

Container انتخاب‌شده `Migration Orchestrator`.

</div>

![C3 — Database Schema Migration Platform](images/35-database-schema-migration-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Target Claimer | Java | Claims fenced target |
| Stage Runner | Java | Coordinates migration sequence |
| Stage Transition Policy | Java | Checks phase prerequisites |
| Schema Client | gRPC Client | Executes and inspects DDL |
| Backfill Client | gRPC Client | Starts or resumes chunks |
| Migration Repository | Java / JDBC | Commits stage and fencing |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Target Claimer | Migration Repository | Claims target |
| 2 | Target Claimer | Stage Runner | Runs stage |
| 3 | Stage Runner | Stage Transition Policy | Checks prerequisites |
| 4 | Stage Transition Policy | Safety Gate Service | Health signal / gRPC |
| 5 | Stage Runner | Schema Client | Executes DDL |
| 6 | Schema Client | Schema Adapter | gRPC |
| 7 | Stage Runner | Backfill Client | Starts chunk |
| 8 | Backfill Client | Backfill Worker | gRPC |
| 9 | Stage Runner | Migration Repository | Commits checkpoint |
| 10 | Migration Repository | Migration DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Stage Transition Policy`. کلاس `StageTransitionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Database Schema Migration Platform](images/35-database-schema-migration-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `StageTransitionPolicy` | class | Gates migration phase |
| `TargetRun` | class | Progress snapshot |
| `SafetySignals` | class | Gating signals |
| `StageDecision` | class | Proceed or pause |

### طراحی دیتابیس — ERD

</div>

![ERD — Database Schema Migration Platform](images/35-database-schema-migration-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `MIGRATION` | Immutable plan |
| `TARGET_RUN` | Per target progress |
| `CHUNK` | Backfill unit |
| `VALIDATION` | Compatibility evidence |

**قیدهای مهم داده**

unique روی migration_id و target_id و یک migration ناسازگار فعال برای هر target. contract بدون احراز سازگاری و backfill کامل مجاز نیست.

**API پیشنهادی**

`POST /migrations`، `POST /migrations/{id}:start (Idempotency-Key)`، `POST /migrations/{id}:pause`، `GET /migrations/{id}/targets`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از timeout DDL، وضعیت schema واقعی با plan مقایسه شود. backfill فقط range تأییدنشده و شرط لازم را اعمال کند. در pause بعد از batch جاری checkpoint شود. contract ناسازگار با active client متوقف گردد. |
| Security / Privacy | مجوز موقت target، تأیید مستقل DDL حساس، audit plan digest و ممنوعیت اجرای متن DDL خارج از plan تأییدشده. |
| Observability / Testing | replica lag، lock wait، p99 target، progress و mismatch شمارش/نمونه. تست crash بعد از DDL، schema drift و توقف به‌علت latency. |
| Scalability / Trade-off | dual-write یا read-compatible window سرعت مهاجرت را زیاد می‌کند ولی نگهداری دو representation پیچیده است. contract فقط بعد از پایان backfill و حذف مخاطره client قدیمی. |

### سؤال تکمیلی Technical Team Lead

اگر backfill جدید روی داده‌ای که همین حالا توسط برنامه اصلاح شده اجرا شود چه می‌شود؟

**پاسخ پیشنهادی**

update باید براساس version یا predicate «هنوز مهاجرت نشده» باشد. backfill نتیجه قدیمی را روی write جدید overwrite نمی‌کند و validation اختلاف را بررسی می‌کند.

**برنامه اجرا و مسئولیت تیم‌ها**

ADR برای هر migration حساس و برنامه مسئولیت target. ابتدا canary shard، سپس waves کنترل‌شده با gate خودکار.

[بازگشت به فهرست](#contents)

</div>

## 36 Incident Management Platform

<div dir="rtl">

**پلتفرم مدیریت Incident و On-call** — Deduplication هشدار، هماهنگی پاسخ و timeline

[ADR-0001 — سند تصمیم معماری](images/36-incident-management-platform/ADR.md)

### صورت مسئله

هشدارهای چند مانیتورینگ باید هم‌بسته شوند، به فرد on-call برسند، escalation داشته باشند و timeline اقدامات حادثه قابل بازسازی بماند.

**نیازمندی‌های عملکردی**

- دریافت alert با fingerprint، severity، service و source event ID.
- هم‌بستگی رخدادها و ایجاد incident با rule نسخه‌دار.
- محاسبه زمان‌بندی on-call، اعلان، ack، escalation و handoff.
- ثبت timeline، resolution و گزارش شاخص‌های پاسخ به حادثه.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability دریافت هشدار هدف 99.99%. p95 ack durable زیر 150ms.
- p99 شروع تلاش ارسال هشدار بحرانی زیر 15s. تحویل بیرونی جدا اندازه‌گیری شود.
- یک acknowledgment معتبر باید escalation بعدی غیرفعال‌نشده را قبل از dispatch متوقف کند.
- بار پیک تمرینی 3,600 Read/s برای incident dashboard، schedule و وضعیت و 12,000 Write/s برای هشدار و رخداد timeline/attempt پذیرفته‌شده.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Escalation Worker`، نمودار Class برای `Escalation Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Incident Management Platform](images/36-incident-management-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Monitoring Systems | External System | Emit service alerts |
| On-call Responder | Person | Acknowledges and resolves incidents |
| Notification Providers | External System | Deliver messages to responders |
| Incident Management Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Monitoring Systems | Incident Management Platform | Publishes alerts |
| 2 | On-call Responder | Incident Management Platform | Acknowledges and resolves |
| 3 | Incident Management Platform | Notification Providers | Sends escalation notification |

### C2 — Container

</div>

![C2 — Incident Management Platform](images/36-incident-management-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Alert Intake | Spring Boot | Authenticates and accepts alerts |
| Alert Stream | Kafka | Durable accepted alerts |
| Correlation Worker | Java Worker | Correlates and creates incidents |
| Incident API | Spring Boot | Timeline and schedule management |
| Incident DB | PostgreSQL | Incidents, schedules and attempts |
| Escalation Worker | Java Worker | Claims and delivers attempts |

**دلیل انتخاب معماری**

Intake alertها را durable می‌کند. Correlator بر service/fingerprint partition می‌شود و incident state و outbox را ثبت می‌کند. Scheduler براساس schedule نسخه‌دار و escalation deadline کار را claim می‌کند، recheck وضعیت و نسل را قبل از send انجام می‌دهد. Notifier کانال اصلی و fallback را با provider idempotency ممکن مدیریت می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Monitoring Systems | Alert Intake | Alerts / HTTPS |
| 2 | Alert Intake | Alert Stream | Appends / Kafka |
| 3 | Alert Stream | Correlation Worker | Consumes / Kafka |
| 4 | Correlation Worker | Incident DB | Commits incident / SQL |
| 5 | On-call Responder | Incident API | Ack and resolve / HTTPS |
| 6 | Incident API | Incident DB | Reads and updates / SQL |
| 7 | Escalation Worker | Incident DB | Claims due escalation / SQL |
| 8 | Escalation Worker | Notification Providers | Dispatches message / HTTPS |

### C3 — Component

Container انتخاب‌شده `Escalation Worker`.

</div>

![C3 — Incident Management Platform](images/36-incident-management-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Escalation Poller | Java | Claims due attempts |
| Escalation Service | Java | Coordinates delivery and fallback |
| Escalation Policy | Java | Checks ack and generation |
| Schedule Resolver | Java | Resolves recipient on call |
| Channel Adapter | HTTP Client | Invokes provider |
| Attempt Repository | Java / JDBC | Saves attempt state |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Escalation Poller | Attempt Repository | Claims due escalation |
| 2 | Escalation Poller | Escalation Service | Processes |
| 3 | Escalation Service | Escalation Policy | Checks active generation |
| 4 | Escalation Service | Schedule Resolver | Resolves on-call |
| 5 | Schedule Resolver | Attempt Repository | Reads schedule |
| 6 | Escalation Service | Channel Adapter | Sends if eligible |
| 7 | Channel Adapter | Notification Providers | HTTPS |
| 8 | Escalation Service | Attempt Repository | Records outcome |
| 9 | Attempt Repository | Incident DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Escalation Policy`. کلاس `EscalationPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Incident Management Platform](images/36-incident-management-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `EscalationPolicy` | class | Prevents stale dispatch |
| `IncidentState` | class | Current state |
| `NotificationAttempt` | class | Scheduled attempt |
| `DispatchDecision` | class | Dispatch eligibility |

### طراحی دیتابیس — ERD

</div>

![ERD — Incident Management Platform](images/36-incident-management-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `ALERT` | Accepted alert |
| `INCIDENT` | Incident lifecycle |
| `INCIDENT_ALERT` | Correlated event |
| `ON_CALL_SHIFT` | Versioned schedule |
| `NOTIFICATION_ATTEMPT` | Dispatch attempt |

**قیدهای مهم داده**

شناسه alert و attempt در نسل incident یکتا باشند. قبل از ارسال eligibility در وضعیت تازه بازبینی شود. ack بر attemptهای آینده اثر دارد.

**API پیشنهادی**

`POST /alerts:ingest`، `POST /incidents/{id}:acknowledge`، `POST /incidents/{id}:resolve`، `GET /incidents?service=...&cursor=...`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در storm، هشدار تکراری با aggregation جمع شود اما شمارش رخداد حفظ گردد. ack پس از ارسال بیرونی امکان بازگرداندن پیام را ندارد. نسل از ارسال attempt بعدی جلوگیری می‌کند. قطعی کانال به fallback محدود و با audit منجر شود. |
| Security / Privacy | توکن ingest محدود به service، دسترسی on-call به incident مربوط، شماره تماس رمزنگاری‌شده و audit تغییر schedule. |
| Observability / Testing | alert lag، time-to-first-attempt، time-to-ack، duplicate attempt و missed escalation. تست storm، provider قطع و تغییر shift در حین حادثه. |
| Scalability / Trade-off | هم‌بستگی aggressive تعداد page را کم می‌کند اما ممکن است حادثه مستقل پنهان شود. rule با evidence، split دستی و ارزیابی پس از incident لازم است. |

### سؤال تکمیلی Technical Team Lead

اگر دو alert با fingerprint یکسان اما در دو region مستقل برسند، یکی شوند؟

**پاسخ پیشنهادی**

correlation_key باید دامنه اثرگذاری و قاعده نسخه‌دار را شامل شود. اگر وابستگی مشترک اثبات نشده است، دو پرونده و امکان link کردن آنها حفظ می‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

runbook مالک هر service و مسیر fallback مشخص شود. تست end-to-end اعلان با مقصد آزمایشی و تمرین incident پرترافیک قبل از rollout.

[بازگشت به فهرست](#contents)

</div>

## 37 Stream Processing Platform

<div dir="rtl">

**پلتفرم پردازش جریان رویداد** — Event time، checkpoint، replay و اثر نهایی یکتا

[ADR-0001 — سند تصمیم معماری](images/37-stream-processing-platform/ADR.md)

### صورت مسئله

چند تیم می‌خواهند pipelineهای رویدادی stateful بسازند، join و window اجرا کنند و خروجی قابل بازیابی به دیتابیس یا stream دیگر بنویسند. تکرار و دیررسیدن داده عادی است.

**نیازمندی‌های عملکردی**

- ثبت job، source/sink، schema و نسخه کد و پیکربندی.
- پردازش partitioned با window، watermark، state و checkpoint.
- pause/resume، افزایش parallelism و replay از offset مشخص.
- DLQ همراه دلیل و redrive کنترل‌شده. مانیتورینگ lag و هزینه هر job.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability Control Plane هدف 99.9%. پردازش job مستقر در قطع Control Plane ادامه یابد.
- p99 پردازش event تا sink در steady state کمتر از 5s برای job بدون window انتظار. پنجره event-time زمان جدا دارد.
- پس از خرابی و بازیابی، نتیجه sink طبق semantics اعلام‌شده (idempotent یا transactional) معتبر باشد.
- بار پیک تمرینی 1,500 استعلام کنترل و 500,000 رخداد data plane در ثانیه. اندازه‌گیری ظرفیت این دو مسیر مستقل است.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Stateful Worker`، نمودار Class برای `Window State Engine`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Stream Processing Platform](images/37-stream-processing-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Pipeline Owner | Person | Deploys and monitors stream jobs |
| Event Producers | External System | Write source streams |
| Sink Systems | External System | Receive result effects |
| Stream Processing Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Pipeline Owner | Stream Processing Platform | Deploys and restores job |
| 2 | Event Producers | Stream Processing Platform | Publishes stream records |
| 3 | Stream Processing Platform | Sink Systems | Writes result with declared guarantees |

### C2 — Container

</div>

![C2 — Stream Processing Platform](images/37-stream-processing-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Job Control API | Spring Boot | Versioned graph and job lifecycle |
| Job Metadata DB | PostgreSQL | Deployments and checkpoint catalog |
| Source Stream | Kafka | Durable partitioned events |
| Job Scheduler | Java Worker | Deploys and adjusts workers |
| Stateful Worker | Java Stream Runtime | Processes state and offsets |
| Checkpoint Store | Object Storage | Durable state snapshots |
| Sink Adapter | Java Worker | Commits idempotent output |

**دلیل انتخاب معماری**

Control Plane job graph و resource quota را ثبت می‌کند. Scheduler workerها را deploy می‌کند. Source Reader offsetها را با checkpoint هماهنگ می‌کند. پردازش partition بر key، state محلی و checkpoint در Object Store دارد. Sink Writer از transaction مربوط به checkpoint یا upsert با کلید business استفاده می‌کند. Watermark محدوده lateness را تعیین می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Pipeline Owner | Job Control API | Job operations / HTTPS |
| 2 | Job Control API | Job Metadata DB | Persists deployment / SQL |
| 3 | Job Scheduler | Job Metadata DB | Claims job / SQL |
| 4 | Job Scheduler | Stateful Worker | Controls workers / gRPC |
| 5 | Event Producers | Source Stream | Produces / Kafka |
| 6 | Source Stream | Stateful Worker | Consumes / Kafka |
| 7 | Stateful Worker | Checkpoint Store | Saves state / HTTPS |
| 8 | Stateful Worker | Job Metadata DB | Commits checkpoint catalog / SQL |
| 9 | Stateful Worker | Sink Adapter | Result records / gRPC |
| 10 | Sink Adapter | Sink Systems | Transactional or idempotent effect / HTTPS |

### C3 — Component

Container انتخاب‌شده `Stateful Worker`.

</div>

![C3 — Stream Processing Platform](images/37-stream-processing-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Source Reader | Kafka Client | Reads and tracks offset |
| Operator Runner | Java | Processes graph operators |
| Window State Engine | Java | Event-time windows and watermark |
| Checkpoint Coordinator | Java | Coordinates state/offset barrier |
| State Backend | Java / Object SDK | Snapshots state |
| Result Emitter | gRPC Client | Emits result with key |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Source Stream | Source Reader | Consumes |
| 2 | Source Reader | Operator Runner | Passes records |
| 3 | Operator Runner | Window State Engine | Processes event time |
| 4 | Operator Runner | Checkpoint Coordinator | Reports barrier |
| 5 | Checkpoint Coordinator | State Backend | Saves consistent state |
| 6 | State Backend | Checkpoint Store | HTTPS |
| 7 | Checkpoint Coordinator | Job Metadata DB | Commits checkpoint metadata |
| 8 | Operator Runner | Result Emitter | Emits output |
| 9 | Result Emitter | Sink Adapter | gRPC |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Window State Engine`. کلاس `WindowStateEngine` مسئول رفتار اصلی آن است.

</div>

![C4 — Stream Processing Platform](images/37-stream-processing-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `WindowStateEngine` | class | Applies event-time policy |
| `EventRecord` | class | Versioned event |
| `WindowState` | class | State per key/window |
| `WindowUpdate` | class | Emit, late or update |

### طراحی دیتابیس — ERD

</div>

![ERD — Stream Processing Platform](images/37-stream-processing-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `JOB` | Job definition |
| `DEPLOYMENT` | Running generation |
| `CHECKPOINT` | Committed snapshot |
| `SINK_COMMIT` | Sink commit metadata |

**قیدهای مهم داده**

checkpoint شامل offset و snapshot consistent است. sink effect فقط در محدوده قرارداد idempotent/transactional تضمین می‌شود. نسل deployment و commit_ref از اعمال دوباره غیرمجاز جلوگیری می‌کنند.

**API پیشنهادی**

`POST /jobs`، `POST /jobs/{id}:deploy`، `POST /jobs/{id}:savepoint`، `POST /jobs/{id}:restore`، `GET /jobs/{id}/metrics`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر sink غیرتراکنشی پیش از checkpoint اثر گذاشت، replay می‌تواند duplicate تولید کند. sink باید کلید یکتا یا سازوکار reconciliation داشته باشد. داده دیررس به window اصلاحی یا DLQ طبق قرارداد ارسال شود. restart از checkpoint کامل انجام شود. |
| Security / Privacy | service identity per job، credential کوتاه‌عمر source/sink، ACL topic و quota پردازش. جداسازی داده و state بین tenantها. |
| Observability / Testing | source lag، watermark lag، checkpoint duration/failure، backpressure و sink duplicate. تست kill worker وسط checkpoint، rescale و skew کلید. |
| Scalability / Trade-off | checkpoint کوتاه RPO پردازشی و replay را کم می‌کند اما I/O بیشتری دارد. فاصله checkpoint براساس اندازه state و سرعت recovery تنظیم شود. |

### سؤال تکمیلی Technical Team Lead

آیا تضمین exactly-once موتور برای API خارجی بدون idempotency کافی است؟

**پاسخ پیشنهادی**

خیر. checkpoint داخلی نمی‌تواند اثر بیرونی تکرارناپذیر را اتمیک کند. باید idempotency business، sink تراکنشی یا reconcile اثر بیرونی طراحی شود.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم platform template و semantics sink را مستند کند. تیم job مالک schema، lateness و invariant خروجی باشد. rollout با replay shadow و مقایسه خروجی قبل از تعویض.

[بازگشت به فهرست](#contents)

</div>

## 38 Certificate Lifecycle Platform

<div dir="rtl">

**مدیریت چرخه گواهی و mTLS** — صدور و چرخش امن گواهی، ابطال و continuity

[ADR-0001 — سند تصمیم معماری](images/38-certificate-lifecycle-platform/ADR.md)

### صورت مسئله

در یک سازمان، صدها هزار workload برای ارتباط mTLS به گواهی کوتاه‌عمر نیاز دارند. صدور باید پس از اثبات هویت workload، renewal قبل از انقضا، انتشار trust bundle و ابطال کنترل‌شده انجام شود.

**نیازمندی‌های عملکردی**

- ثبت درخواست CSR و بررسی workload identity و policy صدور.
- صدور گواهی با serial یکتا و مدت اعتبار محدود. کلید خصوصی در workload بماند.
- renewal خودکار با jitter و مشاهده وضعیت نسخه trust bundle.
- ابطال گواهی و انتشار وضعیت. rotation CA با دوره اعتماد هم‌پوشان.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability صدور 99.95% و p95 زیر 300ms بدون زمان retry CA.
- p99 انتشار trust bundle جدید زیر 30s برای agentهای متصل.
- کلید خصوصی از agent خارج نشود و صدور با policy نسخه‌دار قابل ردیابی باشد.
- بار پیک تمرینی 2,000 درخواست صدور/تمدید در ثانیه و 10,000 دریافت وضعیت یا trust bundle در ثانیه.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Issuance Service`، نمودار Class برای `Issuance Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Certificate Lifecycle Platform](images/38-certificate-lifecycle-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Workload Agent | External System | Requests and renews certificates |
| PKI Operator | Person | Controls trust and issuance policy |
| Certificate Authority | External System | Signs and revokes certificates |
| Certificate Lifecycle Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Workload Agent | Certificate Lifecycle Platform | Requests certificate and trust bundle |
| 2 | PKI Operator | Certificate Lifecycle Platform | Publishes issuance policy |
| 3 | Certificate Lifecycle Platform | Certificate Authority | Submits approved CSR and revocation |

### C2 — Container

</div>

![C2 — Certificate Lifecycle Platform](images/38-certificate-lifecycle-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Registration API | Spring Boot | Verifies identity and CSR |
| Issuance Service | Java Service | Coordinates signing and renewal |
| PKI DB | PostgreSQL | Requests serials policy versions |
| Trust Publisher | Java Worker | Publishes trust versions |
| Trust Bundle Store | Object Storage | Signed trust bundles |
| Certificate Status API | Spring Boot | Serves certificate and trust status |

**دلیل انتخاب معماری**

Registration API درخواست CSR را با هویت workload تطبیق می‌دهد. Issuance Service درخواست مجاز را به CA Adapter ارسال و نتیجه را با serial ثبت می‌کند. Trust Publisher bundle نسخه‌دار را منتشر می‌کند. Agent پیش از انقضا گواهی تازه دریافت می‌کند و دو زنجیره معتبر در زمان rotation انتقالی پذیرفته می‌شوند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Workload Agent | Registration API | CSR and renewal / HTTPS |
| 2 | PKI Operator | Registration API | Policy approval / HTTPS |
| 3 | Registration API | PKI DB | Registers authorized request / SQL |
| 4 | Registration API | Issuance Service | Requests issuance / gRPC |
| 5 | Issuance Service | Certificate Authority | Signs and checks status / HTTPS |
| 6 | Issuance Service | PKI DB | Records serial and result / SQL |
| 7 | Trust Publisher | PKI DB | Reads active trust generation / SQL |
| 8 | Trust Publisher | Trust Bundle Store | Publishes signed bundle / HTTPS |
| 9 | Workload Agent | Certificate Status API | Queries trust and status / HTTPS |
| 10 | Certificate Status API | Trust Bundle Store | Reads active bundle / HTTPS |
| 11 | Certificate Status API | PKI DB | Reads status / SQL |

### C3 — Component

Container انتخاب‌شده `Issuance Service`.

</div>

![C3 — Certificate Lifecycle Platform](images/38-certificate-lifecycle-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Issuance Handler | Java | Receives authorized request |
| Certificate Service | Java | Coordinates signing |
| Issuance Policy | Java | Validates SAN TTL and identity |
| CA Adapter | HTTP Client | Sends CSR to CA |
| Certificate Repository | Java / JDBC | Persists serial and status |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Registration API | Issuance Handler | gRPC |
| 2 | Issuance Handler | Certificate Service | Issues or renews |
| 3 | Certificate Service | Issuance Policy | Evaluates authorized identity |
| 4 | Certificate Service | CA Adapter | Signs approved CSR |
| 5 | CA Adapter | Certificate Authority | HTTPS |
| 6 | Certificate Service | Certificate Repository | Records result |
| 7 | Certificate Repository | PKI DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Issuance Policy`. کلاس `IssuancePolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Certificate Lifecycle Platform](images/38-certificate-lifecycle-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IssuancePolicy` | class | Checks identity and TTL |
| `CertificateRequest` | class | Public CSR |
| `WorkloadIdentity` | class | Authenticated workload |
| `PolicyVersion` | class | Immutable constraints |
| `IssuanceDecision` | class | Policy result |

### طراحی دیتابیس — ERD

</div>

![ERD — Certificate Lifecycle Platform](images/38-certificate-lifecycle-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `ISSUANCE_POLICY` | Versioned policy |
| `CERT_REQUEST` | Authorized request |
| `CERTIFICATE` | Certificate record |
| `TRUST_BUNDLE` | Immutable trust snapshot |
| `REVOCATION` | Revocation record |

**قیدهای مهم داده**

serial در حوزه issuer یکتا است. private key در مدل و سرویس وجود ندارد. صدور و تمدید با request_id و policy version قابل ردیابی است.

**API پیشنهادی**

`POST /certificate-requests (Idempotency-Key)`، `POST /certificates/{serial}:revoke`، `GET /certificate-requests/{id}`، `GET /trust-bundles/current`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر CA بعد از صدور timeout داد، issuance_id با وضعیت CA reconcile شود. renewal با jitter از موج درخواست جلوگیری کند. قطعی CA باید قبل از نزدیک شدن به expiry alert شود. |
| Security / Privacy | اثبات مالکیت CSR و workload identity، کنترل SAN و TTL بر اساس policy، حفاظت کلید CA و audit صدور و ابطال. |
| Observability / Testing | cert expiry horizon، renewal failure، serial duplicate و trust generation skew. تست قطع CA و rotation root با client قدیمی. |
| Scalability / Trade-off | گواهی کوتاه‌عمر پنجره استفاده از گواهی لو رفته را محدود می‌کند، اما ظرفیت renewal و وابستگی به CA افزایش می‌یابد. |

### سؤال تکمیلی Technical Team Lead

اگر CA ریشه عوض شود، آیا یک‌باره bundle قدیمی را حذف می‌کنیم؟

**پاسخ پیشنهادی**

خیر. ابتدا اعتماد به root جدید اضافه می‌شود، workloadها با گواهی جدید rotate می‌شوند و پس از بررسی پوشش و پایان دوره گذار root قدیمی حذف می‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم امنیت مالک policy و PKI، تیم platform مالک agent و renewal است. ابتدا یک محیط آزمایشی و سپس rollout نسخه trust با telemetry.

[بازگشت به فهرست](#contents)

</div>

## 39 Managed DNS Platform

<div dir="rtl">

**پلتفرم DNS مدیریت‌شده** — کنترل تغییر Zone، توزیع authoritative و TTL

[ADR-0001 — سند تصمیم معماری](images/39-managed-dns-platform/ADR.md)

### صورت مسئله

مدیران محصول می‌خواهند دامنه و zone رکوردهای DNS را مدیریت کنند و تغییرات معتبر با تأخیر کم به authoritative DNS nodeهای چند منطقه منتشر شوند. Resolverهای بیرونی cache دارند.

**نیازمندی‌های عملکردی**

- ایجاد zone، تأیید مالکیت و ثبت A/AAAA/CNAME/TXT و TTL.
- validate و انتشار مجموعه رکورد به صورت snapshot شماره‌دار.
- سرویس‌دهی query authoritative از snapshot محلی و وضعیت deployment هر node.
- rollback به محتوای نسخه قبلی با serial جدید و audit تغییرات.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability مسیر DNS authoritative هدف 99.99% و p95 پاسخ از node سالم زیر 25ms.
- p99 انتشار snapshot در node متصل زیر 10s. cache resolver تابع TTL و جداگانه اندازه‌گیری شود.
- رکوردهای نامعتبر و CNAME conflict نباید publish شوند.
- بار پیک تمرینی 250,000 Query/s در Data Plane و 200 تغییر zone در ثانیه در Control Plane.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Zone Publisher`، نمودار Class برای `Record Set Validator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Managed DNS Platform](images/39-managed-dns-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Zone Administrator | Person | Changes validated zone records |
| Recursive Resolver | External System | Queries authoritative nameservers |
| Domain Registrar | External System | Provides ownership and delegation context |
| Managed DNS Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Zone Administrator | Managed DNS Platform | Updates DNS zones |
| 2 | Recursive Resolver | Managed DNS Platform | Queries authoritative nameserver |
| 3 | Managed DNS Platform | Domain Registrar | Verifies delegated ownership |

### C2 — Container

</div>

![C2 — Managed DNS Platform](images/39-managed-dns-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Zone Control API | Spring Boot | Admin and zone revisions |
| Zone Publisher | Go Worker | Builds signed versioned snapshots |
| Zone DB | PostgreSQL | Zone ownership records and serials |
| Zone Snapshot Store | Object Storage | Immutable zone snapshot |
| Authoritative DNS Node | Go Service | Answers DNS locally |
| Zone Release Stream | Kafka | Distributes active serial |

**دلیل انتخاب معماری**

Zone API نسخه رکوردها را ثبت و Validator قواعد zone را کنترل می‌کند. Publisher snapshot و serial افزایشی ایجاد می‌کند. Edge DNS Nodes نسخه را تأیید و به صورت اتمیک در حافظه swap می‌کنند. query مسیر Control Plane را فراخوانی نمی‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Zone Administrator | Zone Control API | Zone changes / HTTPS |
| 2 | Zone Control API | Domain Registrar | Ownership verification / HTTPS |
| 3 | Zone Control API | Zone DB | Commits revision / SQL |
| 4 | Zone Publisher | Zone DB | Reads and activates serial / SQL |
| 5 | Zone Publisher | Zone Snapshot Store | Writes snapshot / HTTPS |
| 6 | Zone DB | Zone Release Stream | Publishes serial / CDC |
| 7 | Zone Release Stream | Authoritative DNS Node | Loads release / Kafka |
| 8 | Authoritative DNS Node | Zone Snapshot Store | Reads snapshot / HTTPS |
| 9 | Recursive Resolver | Authoritative DNS Node | DNS UDP or TCP |

### C3 — Component

Container انتخاب‌شده `Zone Publisher`.

</div>

![C3 — Managed DNS Platform](images/39-managed-dns-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Zone Revision Poller | Go | Claims approved revision |
| Zone Publish Service | Go | Builds and activates snapshot |
| Record Set Validator | Go | Rejects conflicting records |
| Zone Serializer | Go | Builds deterministic zone |
| Zone Repository | Go / SQL Client | Commits serial |
| Snapshot Writer | S3 SDK | Writes immutable snapshot |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Zone Revision Poller | Zone Repository | Claims revision |
| 2 | Zone Revision Poller | Zone Publish Service | Publishes |
| 3 | Zone Publish Service | Record Set Validator | Validates record sets |
| 4 | Zone Publish Service | Zone Serializer | Serializes zone |
| 5 | Zone Publish Service | Snapshot Writer | Writes candidate object |
| 6 | Snapshot Writer | Zone Snapshot Store | HTTPS |
| 7 | Zone Publish Service | Zone Repository | Activates new serial |
| 8 | Zone Repository | Zone DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Record Set Validator`. کلاس `RecordSetValidator` مسئول رفتار اصلی آن است.

</div>

![C4 — Managed DNS Platform](images/39-managed-dns-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `RecordSetValidator` | class | Checks DNS constraints |
| `ZoneRevision` | class | Immutable input |
| `RecordSet` | class | DNS set |
| `ValidationResult` | class | Actionable issues |

### طراحی دیتابیس — ERD

</div>

![ERD — Managed DNS Platform](images/39-managed-dns-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `DNS_ZONE` | Zone ownership |
| `ZONE_REVISION` | Immutable serial |
| `RECORD_SET` | Versioned records |
| `EDGE_ACK` | Distribution observation |

**قیدهای مهم داده**

serial انتشار برای zone افزایشی است. مجموعه رکورد با owner/type در revision یکتا است. conflict CNAME در validation بررسی و pointer فقط پس از ایجاد snapshot فعال می‌شود.

**API پیشنهادی**

`PUT /zones/{id}/revisions (If-Match)`، `POST /zones/{id}/revisions/{serial}:publish`، `GET /zones/{id}/status` و پروتکل DNS برای Query.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در قطعی publisher node آخرین snapshot معتبر را تا حد سیاست ارائه می‌دهد. شکست apply نسخه جدید نباید نسخه جاری را حذف کند. rollback snapshot قبلی با serial بالاتر منتشر شود. |
| Security / Privacy | تأیید کنترل دامنه و zone ACL، محدودیت تغییر حساس، rate limiting query و محافظت کلید امضا در صورت فعال بودن DNSSEC. |
| Observability / Testing | serial skew، query latency، NXDOMAIN rate و publish failure. تست تغییر TTL، قطع node region و پاسخ zone ناسازگار. |
| Scalability / Trade-off | snapshot مستقل availability data plane را بالا می‌برد، اما انتشار تغییر و cache resolver eventual است. |

### سؤال تکمیلی Technical Team Lead

آیا تغییر رکورد در Control Plane بلافاصله تمام کاربران اینترنت را به آدرس تازه می‌برد؟

**پاسخ پیشنهادی**

خیر. authoritative node باید snapshot جدید بگیرد و resolverهای بیرونی ممکن است رکورد قبلی را تا TTL cache کنند. پیش از تغییر حساس، TTL را طبق برنامه کاهش دهید.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم شبکه مسئول سرویس DNS، تیم Control Plane مسئول validation و rollout. ابتدا shadow validation و سپس انتشار برای zone کم‌ریسک.

[بازگشت به فهرست](#contents)

</div>

## 40 Supplier Procurement Platform

<div dir="rtl">

**پلتفرم خرید سازمانی و تأمین‌کننده** — استعلام قیمت، مناقصه نسخه‌دار و تصمیم چندمرحله‌ای

[ADR-0001 — سند تصمیم معماری](images/40-supplier-procurement-platform/ADR.md)

### صورت مسئله

سازمان درخواست خرید ثبت می‌کند، برای تأمین‌کنندگان استعلام می‌فرستد، پیشنهادهای محرمانه را تا deadline دریافت می‌کند و پس از ارزیابی، سفارش خرید صادر می‌کند.

**نیازمندی‌های عملکردی**

- ایجاد Purchase Request، تأیید بودجه و انتشار RFQ نسخه‌دار.
- ثبت پیشنهاد نسخه‌دار تأمین‌کننده تا deadline و رسید یکتا.
- مقایسه پیشنهاد با معیار نسخه‌دار و ثبت تصمیم و تأییدهای لازم.
- صدور PO به ERP با operation_id، پیگیری دریافت و audit پرونده.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability ارسال پیشنهاد هدف 99.95% و p95 زیر 300ms پس از metadata ثبت‌شده.
- پس از deadline، proposal جدید پذیرفته نشود و پیشنهاد محرمانه تا زمان مجاز نمایان نشود.
- صدور PO تکراری برای award واحد ممنوع باشد.
- بار پیک تمرینی 2,000 مشاهده پرونده در ثانیه و 400 ثبت پیشنهاد یا تغییر وضعیت در ثانیه.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Proposal Service`، نمودار Class برای `Submission Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Supplier Procurement Platform](images/40-supplier-procurement-platform/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Purchase Requester | Person | Initiates purchase |
| Supplier | Person | Submits confidential proposal |
| Procurement Approver | Person | Evaluates and approves award |
| ERP | External System | Records purchase orders |
| Supplier Procurement Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Purchase Requester | Supplier Procurement Platform | Creates purchase request |
| 2 | Supplier | Supplier Procurement Platform | Submits proposal |
| 3 | Procurement Approver | Supplier Procurement Platform | Evaluates and approves |
| 4 | Supplier Procurement Platform | ERP | Issues unique purchase order |

### C2 — Container

</div>

![C2 — Supplier Procurement Platform](images/40-supplier-procurement-platform/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Procurement API | Spring Boot | RFQ requests and review |
| Proposal Service | Java Service | Receives deadline-bound proposals |
| Procurement DB | PostgreSQL | RFQ proposals awards |
| Proposal Vault | Object Storage | Encrypted proposal documents |
| Award Worker | Java Worker | Evaluates approved selection |
| ERP Adapter | Java Worker | Issues PO and reconciles |

**دلیل انتخاب معماری**

Procurement API درخواست و RFQ را در DB ثبت می‌کند. Tender Worker با outbox دعوت‌ها و ارزیابی را هماهنگ می‌کند. Proposal Store اسناد رمزنگاری‌شده را نگه می‌دارد. Award Service تأییدها و معیار امتیازدهی را بررسی و ERP Adapter سفارش خرید را ارسال می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Purchase Requester | Procurement API | Purchase request / HTTPS |
| 2 | Procurement Approver | Procurement API | Review and approval / HTTPS |
| 3 | Procurement API | Procurement DB | Records RFQ and approvals / SQL |
| 4 | Supplier | Proposal Service | Submits proposal / HTTPS |
| 5 | Proposal Service | Proposal Vault | Stores encrypted document / HTTPS |
| 6 | Proposal Service | Procurement DB | Commits acceptance ticket / SQL |
| 7 | Award Worker | Procurement DB | Checks award and decision / SQL |
| 8 | ERP Adapter | Procurement DB | Claims approved PO / SQL |
| 9 | ERP Adapter | ERP | Issues or checks PO / HTTPS |

### C3 — Component

Container انتخاب‌شده `Proposal Service`.

</div>

![C3 — Supplier Procurement Platform](images/40-supplier-procurement-platform/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Proposal Handler | Java | Authenticates supplier |
| Submission Service | Java | Coordinates receipt and state |
| Submission Policy | Java | Checks deadline and RFQ revision |
| Proposal Vault Client | S3 SDK | Stores encrypted evidence |
| Proposal Repository | Java / JDBC | Commits unique receipt |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Supplier | Proposal Handler | HTTPS |
| 2 | Proposal Handler | Submission Service | Submits |
| 3 | Submission Service | Submission Policy | Checks cutoff and invitation |
| 4 | Submission Policy | Proposal Repository | Reads RFQ state |
| 5 | Submission Service | Proposal Vault Client | Stores document |
| 6 | Proposal Vault Client | Proposal Vault | HTTPS |
| 7 | Submission Service | Proposal Repository | Commits receipt |
| 8 | Proposal Repository | Procurement DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده `Submission Policy`. کلاس `SubmissionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Supplier Procurement Platform](images/40-supplier-procurement-platform/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SubmissionPolicy` | class | Enforces tender deadline |
| `RfqRevision` | class | Current RFQ |
| `ProposalRequest` | class | Submitted evidence |
| `SubmissionDecision` | class | Acceptance result |

### طراحی دیتابیس — ERD

</div>

![ERD — Supplier Procurement Platform](images/40-supplier-procurement-platform/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `PURCHASE_REQUEST` | Purchase request |
| `RFQ_REVISION` | Fixed tender revision |
| `PROPOSAL` | Received proposal |
| `AWARD` | Approved selection |
| `PURCHASE_ORDER` | Unique PO instruction |

**قیدهای مهم داده**

مهلت با زمان معتبر DB در commit enforce می‌شود. معیار ثابت است و پیشنهاد پس از مهلت جدید پذیرفته نمی‌شود. operation_id و award_id برای PO یکتا هستند.

**API پیشنهادی**

`POST /purchase-requests`، `POST /rfqs/{id}/proposals (Idempotency-Key)`، `POST /rfqs/{id}/awards (If-Match)`، `GET /purchase-orders/{id}`.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | تعارض ارسال در زمان deadline با clock authoritative و شرط تراکنشی حل شود. ارسال PO پس از timeout با operation_id و استعلام ERP reconcile شود. |
| Security / Privacy | تفکیک نقش درخواست‌کننده، بازبین و تأییدکننده. کنترل دسترسی پیشنهاد محرمانه و audit مشاهده آن. جلوگیری از تغییر معیار پس از باز شدن پیشنهادها. |
| Observability / Testing | پیشنهاد نزدیک deadline، award بدون approval، PO UNKNOWN و اختلاف ERP. تست دوباره ارسال، مرز deadline و قطع ERP. |
| Scalability / Trade-off | مدل workflow پایدار قابلیت حسابرسی و کنترل مرحله‌ها را بالا می‌برد ولی زمان آزمون و طراحی انتقال‌های state را افزایش می‌دهد. |

### سؤال تکمیلی Technical Team Lead

اگر تأمین‌کننده پیشنهادی قبل از deadline ارسال کند اما پاسخ HTTP گم شود چه می‌شود؟

**پاسخ پیشنهادی**

رسید زمان پذیرش authoritative و شناسه idempotency در تراکنش ثبت می‌شوند. درخواست تکراری بعد از deadline نتیجه قبلی را برمی‌گرداند، بدون ایجاد proposal تازه.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم خرید مالک معیار و فرایند approval، تیم integration مالک قرارداد ERP است. ابتدا مسیر کوچک و سپس rollout با audit و reconciliation.

[بازگشت به فهرست](#contents)

</div>
