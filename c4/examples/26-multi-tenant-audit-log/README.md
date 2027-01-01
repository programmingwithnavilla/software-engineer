<div dir="rtl">

# 26 — Multi-tenant Audit Log

**سامانه رخداد حسابرسی چندمستاجری** — تمامیت رخداد، جست‌وجو و retention

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — Multi-tenant Audit Log](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — Multi-tenant Audit Log](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `Archive Writer`.

</div>

![C3 — Multi-tenant Audit Log](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Integrity Sealer`. کلاس `IntegritySealer` مسئول رفتار اصلی آن است.

</div>

![C4 — Multi-tenant Audit Log](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IntegritySealer` | class | Creates verifiable manifest |
| `AuditBatch` | class | Immutable batch metadata |
| `Signer` | interface | Signature boundary |
| `Manifest` | class | Sealed record |

## طراحی دیتابیس — ERD

</div>

![ERD — Multi-tenant Audit Log](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | index از روی offset قابل replay است. تکرار event با شناسه یکتا بی‌اثر شود. اگر آرشیو عقب افتاد، stream retention و backpressure متناسب با lag فعال شوند. |
| Security / Privacy | tenant از هویت service تعیین شود، دسترسی به audit مستقل از نقش عادی محصول، محدودسازی داده حساس، کنترل امضای manifest و ثبت دسترسی export. |
| Observability / Testing | ingestion lag، index freshness، gap در archive، digest mismatch و query saturation. تست حذف index و rebuild، cross-tenant و قطعی یک shard. |
| Scalability / Trade-off | ذخیره append-only ارزان برای تاریخچه و index قابل بازسازی برای خواندن، هزینه دو representation را در برابر پاسخ سریع می‌پذیرد. |

## سؤال تکمیلی Technical Team Lead

آیا یک جدول Elasticsearch به تنهایی برای audit کافی است؟

**پاسخ پیشنهادی**

در این طرح index نمای قابل بازسازی است. منبع durable با کنترل retention، تمامیت و دسترسی مستقل لازم است تا خرابی یا تغییر index تاریخچه را حذف نکند.

**برنامه اجرا و مسئولیت تیم‌ها**

schema رخداد و redaction با تیم امنیت تعیین شود. onboarding سرویس‌ها با SDK/outbox و آزمون بردارهای سوءاستفاده.

[بازگشت به فهرست](../../README.md)

</div>
