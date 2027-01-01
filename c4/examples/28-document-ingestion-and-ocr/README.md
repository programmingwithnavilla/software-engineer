<div dir="rtl">

# 28 — Document Ingestion and OCR

**پردازش سند و استخراج متن** — پردازش فایل سنگین، صف چندمرحله‌ای و کیفیت

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — Document Ingestion and OCR](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — Document Ingestion and OCR](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `OCR Orchestrator`.

</div>

![C3 — Document Ingestion and OCR](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Result Aggregator`. کلاس `ResultAggregator` مسئول رفتار اصلی آن است.

</div>

![C4 — Document Ingestion and OCR](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ResultAggregator` | class | Combines complete page set |
| `ParseJob` | class | Expected page set |
| `PageResult` | class | Unique result |
| `ExtractionResult` | class | Aggregated output |

## طراحی دیتابیس — ERD

</div>

![ERD — Document Ingestion and OCR](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پردازش هر صفحه با کلید job/page idempotent باشد. retry صفحه خراب کل سند را تکرار نکند. فرمت نامعتبر terminal و پردازش timeout قابل retry باشد. |
| Security / Privacy | sandbox مفسر فایل، محدودیت اندازه و تعداد صفحه، اسکن بدافزار، object private و عدم ثبت متن سند در log. |
| Observability / Testing | صف صفحات، زمان هر مرحله، GPU/CPU saturation، confidence drift و review rate. تست PDF مخرب، سند هزارصفحه‌ای و crash aggregator. |
| Scalability / Trade-off | fan-out صفحه‌ای پردازش موازی را سریع می‌کند. برای اسناد بزرگ سهمیه tenant مانع monopolization منابع می‌شود. |

## سؤال تکمیلی Technical Team Lead

اگر مدل OCR عوض شود، خروجی قبلی را overwrite کنیم؟

**پاسخ پیشنهادی**

job جدید با model_version جدید ایجاد می‌شود. نتیجه قبلی برای بازبینی حفظ می‌شود و انتخاب نسخه فعال با CAS انجام می‌گیرد.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم ML مالک معیار دقت و artifact مدل، تیم workflow مالک throughput و retry. rollout ابتدا shadow روی نمونه‌های برچسب‌خورده.

[بازگشت به فهرست](../../README.md)

</div>
