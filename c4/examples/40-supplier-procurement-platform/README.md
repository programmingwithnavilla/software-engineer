<div dir="rtl">

# 40 — Supplier Procurement Platform

**پلتفرم خرید سازمانی و تأمین‌کننده** — استعلام قیمت، مناقصه نسخه‌دار و تصمیم چندمرحله‌ای

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — Supplier Procurement Platform](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — Supplier Procurement Platform](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `Proposal Service`.

</div>

![C3 — Supplier Procurement Platform](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Submission Policy`. کلاس `SubmissionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Supplier Procurement Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SubmissionPolicy` | class | Enforces tender deadline |
| `RfqRevision` | class | Current RFQ |
| `ProposalRequest` | class | Submitted evidence |
| `SubmissionDecision` | class | Acceptance result |

## طراحی دیتابیس — ERD

</div>

![ERD — Supplier Procurement Platform](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | تعارض ارسال در زمان deadline با clock authoritative و شرط تراکنشی حل شود. ارسال PO پس از timeout با operation_id و استعلام ERP reconcile شود. |
| Security / Privacy | تفکیک نقش درخواست‌کننده، بازبین و تأییدکننده. کنترل دسترسی پیشنهاد محرمانه و audit مشاهده آن. جلوگیری از تغییر معیار پس از باز شدن پیشنهادها. |
| Observability / Testing | پیشنهاد نزدیک deadline، award بدون approval، PO UNKNOWN و اختلاف ERP. تست دوباره ارسال، مرز deadline و قطع ERP. |
| Scalability / Trade-off | مدل workflow پایدار قابلیت حسابرسی و کنترل مرحله‌ها را بالا می‌برد ولی زمان آزمون و طراحی انتقال‌های state را افزایش می‌دهد. |

## سؤال تکمیلی Technical Team Lead

اگر تأمین‌کننده پیشنهادی قبل از deadline ارسال کند اما پاسخ HTTP گم شود چه می‌شود؟

**پاسخ پیشنهادی**

رسید زمان پذیرش authoritative و شناسه idempotency در تراکنش ثبت می‌شوند. درخواست تکراری بعد از deadline نتیجه قبلی را برمی‌گرداند، بدون ایجاد proposal تازه.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم خرید مالک معیار و فرایند approval، تیم integration مالک قرارداد ERP است. ابتدا مسیر کوچک و سپس rollout با audit و reconciliation.

[بازگشت به فهرست](../../README.md)

</div>
