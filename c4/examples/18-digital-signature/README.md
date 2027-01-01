<div dir="rtl">

# 18 — Digital Document Signing Workflow

**سامانه گردش کار امضای دیجیتال اسناد** — امنیت، شواهد و نسخه‌پذیری

## صورت مسئله

سازمان می‌خواهد اسناد را برای چند امضاکننده در ترتیب مشخص ارسال کند. محتوا پس از شروع امضا ثابت می‌ماند، هر امضا باید به هش نسخه دقیق سند مرتبط باشد و نتیجه اعتبارسنجی، زمان و سوابق عمل قابل بررسی باشند.

### نیازمندی‌های عملکردی

- بارگذاری و قفل نسخه سند برای گردش امضا
- تعریف ترتیب و نقش امضاکنندگان
- درخواست امضا از سرویس کلید یا PKI مجاز و اعتبارسنجی نتیجه
- ذخیره شواهد، وضعیت هر مرحله و نسخه نهایی سند

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۵۰٬۰۰۰ گردش امضا روزانه و تحمل تأخیر سرویس امضای بیرونی
- هیچ تغییر محتوایی بعد از قفل نسخه نباید بدون نسخه جدید پذیرفته شود

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Signing Worker`، Class Diagram برای `Integrity Verifier`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Digital Document Signing Workflow](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Document Owner | Person | ایجاد گردش امضا |
| Authorized Signer | Person | تأیید و امضا |
| Digital Document Signing Workflow | Software System | سامانه گردش کار امضای دیجیتال اسناد |
| Signing Service | External System | خدمات امضای معتبر |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Owner | Digital Document Signing Workflow | Creates signing workflow |
| 2 | Authorized Signer | Digital Document Signing Workflow | Reviews and signs |
| 3 | Digital Document Signing Workflow | Signing Service | Requests and verifies signature |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Digital Document Signing Workflow](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Signing Portal | React SPA | رابط امضا |
| Document Workflow API | Spring Boot | مدیریت سند و مراحل |
| Signing Database | PostgreSQL | ذخیره سوابق |
| Document Store | S3-compatible | مخزن سند |
| Signing Worker | Java Worker | پردازش امضا |

**دلیل انتخاب معماری:** Document API نسخه immutable را با hash ثبت می‌کند. Signing Worker کار امضای مرحله جاری را با شناسه پایدار به سرویس امضای معتبر ارسال می‌کند. نتیجه به نسخه سند و مرحله امضا مرتبط می‌شود. کلید خصوصی در سامانه امضای مجاز می‌ماند و هر مرحله بعدی پس از ثبت قبلی فعال می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Owner | Signing Portal | Browser |
| 2 | Authorized Signer | Signing Portal | Browser |
| 3 | Signing Portal | Document Workflow API | Create / approve / HTTPS |
| 4 | Document Workflow API | Signing Database | Workflow state / SQL |
| 5 | Document Workflow API | Document Store | Stores document / HTTPS |
| 6 | Signing Worker | Signing Database | Claims steps and writes evidence |
| 7 | Signing Worker | Document Store | Reads fixed version / HTTPS |
| 8 | Signing Worker | Signing Service | Sign / verify / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Signing Worker`.

</div>

![C3 — Digital Document Signing Workflow](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Signing Step Poller | Java | برداشت مرحله |
| Signing Coordinator | Java | هماهنگی امضا |
| Integrity Verifier | Java | کنترل هش |
| Signature Repository | Java | ثبت شواهد |
| Signing Adapter | HTTP Client | ارتباط سرویس امضا |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Signing Step Poller | Signing Coordinator | Starts approved step |
| 2 | Signing Coordinator | Integrity Verifier | Verifies document hash |
| 3 | Integrity Verifier | Document Store | Reads immutable object |
| 4 | Signing Coordinator | Signature Repository | Records signing state |
| 5 | Signing Coordinator | Signing Adapter | Requests signature |
| 6 | Signature Repository | Signing Database | SQL |
| 7 | Signing Adapter | Signing Service | HTTPS |

### جریان اصلی پردازش

1. Document API فایل را در مخزن سند ثبت، هش نسخه را محاسبه و نسخه گردش امضا را قفل می‌کند.
2. Signing Worker مرحله مجاز جاری را claim می‌کند؛ Integrity Verifier هش محتوای نسخه قفل‌شده را با مقدار ثبت‌شده مقایسه می‌کند.
3. Signing Adapter درخواست امضا را با مرجع مرحله پایدار به سرویس امضای مجاز می‌فرستد و نتیجه معتبر را به نسخه و مرحله پیوند می‌دهد.
4. بعد از ثبت قطعی شواهد، مرحله بعدی فعال می‌شود؛ اختلاف هش یا وضعیت نامشخص باعث توقف/استعلام مرحله است.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Integrity Verifier`.

</div>

![C4 — Digital Document Signing Workflow](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IntegrityVerifier` | class | مقایسه هش سند |
| `HashAlgorithm` | interface | قرارداد تولید هش |
| `DocumentVersion` | class | مرجع نسخه قفل‌شده |
| `IntegrityResult` | class | نتیجه بررسی |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Digital Document Signing Workflow](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `DOCUMENT` | سند |
| `DOCUMENT_VERSION` | نسخه immutable |
| `SIGNING_STEP` | مرحله امضا |
| `SIGNATURE_EVIDENCE` | شواهد امضا |

**قیدهای مهم داده:** ترکیب document_id و version و همچنین version_id و sequence یکتا است. نسخه قفل‌شده تغییر نمی‌کند. اعتبار حقوقی امضا خارج از فرض این تمرین معماری است.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Integrity | hash نسخه و عدم تغییر object بعد از قفل |
| Security | کلید خصوصی در سامانه امضا، کنترل نقش و TLS |
| Auditability | ثبت hash، شناسه امضا، زمان و actor |
| Reliability | امضای نامشخص استعلام و retry با شناسه مرحله |
| Consistency | گذار اتمیک signing step و کنترل ترتیب |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** فایل سند بین تأیید کاربر و عملیات امضا تغییر داده شده است.
- **تصمیم معماری و trade-off:** هر امضا به هش نسخه قفل‌شده مرتبط است. اختلاف هش فرایند را متوقف می‌کند و ادامه فقط از نسخه جدید ممکن است.
- **اعتبارسنجی پیش از بهره‌برداری:** تست تغییر فایل، ترتیب امضاها، پاسخ تکراری PKI و بررسی checksum.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Immutable Document Versions and Hash-bound Signing](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
