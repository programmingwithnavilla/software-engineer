<div dir="rtl">

# 29 — Software Artifact Registry

**مخزن Artifact نرم‌افزاری** — Content addressability، تغییرناپذیری و زنجیره تأمین

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — Software Artifact Registry](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — Software Artifact Registry](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `Registry API`.

</div>

![C3 — Software Artifact Registry](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Reference Guard`. کلاس `ReferenceGuard` مسئول رفتار اصلی آن است.

</div>

![C4 — Software Artifact Registry](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ReferenceGuard` | class | Checks ready blob references |
| `ManifestInput` | class | Proposed manifest |
| `BlobRepository` | interface | Verified blob lookup |
| `Validation` | class | Verification outcome |

## طراحی دیتابیس — ERD

</div>

![ERD — Software Artifact Registry](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | upload ناقص state موقت دارد و expiration می‌خورد. tag mutable با CAS عوض می‌شود. deployment بر digest pin شود. GC با lock/version و دوباره‌خوانی reference جلوی حذف blob در حال publish را بگیرد. |
| Security / Privacy | namespace ACL، توکن کوتاه‌عمر، اعتبارسنجی provenance و scope دانلود. dedup بین tenantها نباید امکان probe وجود blob خصوصی را فراهم کند. |
| Observability / Testing | pull latency، origin egress، digest mismatch، orphan age و scan lag. تست upload ناقص، هم‌زمانی publish و GC، restore متادیتا. |
| Scalability / Trade-off | dedup بر digest هزینه ذخیره را کاهش می‌دهد. shared storage نیازمند کنترل مالکیت reference و سیاست tenant isolation است. |

## سؤال تکمیلی Technical Team Lead

آیا tag latest برای rollback کافی است؟

**پاسخ پیشنهادی**

tag ممکن است تغییر کند. deployment باید digest immutable و metadata provenance نسخه قبلی را ذخیره کند تا rollback دقیق امکان‌پذیر باشد.

**برنامه اجرا و مسئولیت تیم‌ها**

قرارداد artifact با CI و تیم امنیت را تعریف کنید. ابتدا registry با read-through cache، سپس GC در حالت dry-run و بعد حذف کنترل‌شده.

[بازگشت به فهرست](../../README.md)

</div>
