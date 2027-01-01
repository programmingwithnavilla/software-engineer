<div dir="rtl">

# 22 — KYC Case Management

**گردش کار احراز هویت مشتری** — ارکستراسیون بررسی هویت، تصمیم نسخه‌دار و داده حساس

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — KYC Case Management](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — KYC Case Management](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `KYC Workflow`.

</div>

![C3 — KYC Case Management](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Policy Evaluator`. کلاس `PolicyEvaluator` مسئول رفتار اصلی آن است.

</div>

![C4 — KYC Case Management](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PolicyEvaluator` | class | Evaluates rules |
| `PolicyVersion` | class | Immutable ruleset identity |
| `EvidenceSet` | class | Versioned evidence |
| `Decision` | class | Explainable decision |

## طراحی دیتابیس — ERD

</div>

![ERD — KYC Case Management](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | ارسال به provider پس از timeout با correlation ID تطبیق داده شود. نتیجه attempt قبلی پرونده بازبینی‌شده را تغییر ندهد. در قطعی provider، پرونده PENDING باقی بماند و recheck محدود اجرا شود. |
| Security / Privacy | انتخاب حداقل داده لازم برای provider، لینک upload یک‌بارمصرف و جداسازی داده هویتی. حذف اطلاعات حساس از log و کنترل نقش بازبین. |
| Observability / Testing | زمان pending بر اساس provider، نرخ ارجاع دستی، retry و policy mismatch. تست provider کند، تداخل دو بازبین و تغییر سیاست وسط بررسی. |
| Scalability / Trade-off | تصمیم خودکار throughput بالاتری دارد. ارجاع به انسان برای عدم قطعیت کیفیت تصمیم را حفظ می‌کند اما ظرفیت صف را باید اندازه گرفت. |

## سؤال تکمیلی Technical Team Lead

سیاست KYC در حین بررسی تغییر کند، تصمیم با کدام نسخه گرفته می‌شود؟

**پاسخ پیشنهادی**

نسخه هنگام ایجاد/شروع بررسی pin می‌شود. مهاجرت پرونده باز باید صریح، audit شده و همراه با ارزیابی مجدد شواهد باشد.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم ریسک مالک سیاست و معیار ارجاع است. تیم پلتفرم مالک state و قرارداد provider. ابتدا shadow evaluation سیاست جدید، سپس انتشار نسخه کنترل‌شده.

[بازگشت به فهرست](../../README.md)

</div>
