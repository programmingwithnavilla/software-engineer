<div dir="rtl">

# ۲۰ نمونه سؤال پیشرفته معماری نرم‌افزار برای Technical Team Lead

این مجموعه برای تمرین طراحی سیستم، تصمیم‌گیری معماری و دفاع از طرح در امتحان یا مصاحبه سطح Technical Team Lead آماده شده است. هر سؤال شامل نیازمندی، اهداف عددی فرضی، پاسخ C1 تا C4، ERD، راهکار نیازمندی‌های غیرعملکردی و سناریوی خرابی و تست است. فناوری‌ها گزینه‌های نمونه‌اند و تحقق SLO باید با آزمون و اندازه‌گیری بررسی شود.

## Contents

**فهرست تمرین‌ها**

| شماره | صورت مسئله | محور اصلی | Component انتخابی برای C4 | ADR |
| ---: | --- | --- | --- | --- |
| 01 | [درگاه متمرکز API و محدودسازی نرخ](#01-api-gateway-and-rate-limiting) | معماری توزیع‌شده | Rate Limiter | [ADR](./c4-team-lead-20/images/01-api-gateway/ADR.md) |
| 02 | [هویت و مجوز چندمستاجری سازمانی](#02-multi-tenant-identity-and-authorization) | امنیت و جداسازی داده | Policy Evaluator | [ADR](./c4-team-lead-20/images/02-tenant-identity/ADR.md) |
| 03 | [سامانه Feature Flag و انتشار تدریجی قابلیت](#03-feature-flag-control-plane) | معماری قابلیت و انتشار | Version Policy | [ADR](./c4-team-lead-20/images/03-feature-flags/ADR.md) |
| 04 | [زمان‌بند توزیع‌شده و اجرای قابل اعتماد Job](#04-distributed-job-scheduler) | هم‌زمانی و قابلیت بازیابی | Lease Manager | [ADR](./c4-team-lead-20/images/04-job-scheduler/ADR.md) |
| 05 | [پلتفرم انتشار Webhook قابل اعتماد](#05-reliable-webhook-delivery) | یکپارچه‌سازی غیرهم‌زمان | Signature Service | [ADR](./c4-team-lead-20/images/05-webhook-delivery/ADR.md) |
| 06 | [سامانه پیام‌رسان لحظه‌ای سازمانی](#06-real-time-enterprise-messaging) | ارتباط لحظه‌ای و ترتیب رویداد | Sequence Allocator | [ADR](./c4-team-lead-20/images/06-chat/ADR.md) |
| 07 | [سامانه ویرایش هم‌زمان سند](#07-collaborative-document-editing) | هم‌زمانی و سازگاری نهایی | CRDT Merge Engine | [ADR](./c4-team-lead-20/images/07-collaboration/ADR.md) |
| 08 | [پلتفرم پردازش و پخش ویدئو](#08-video-streaming-platform) | پردازش غیرهم‌زمان و تحویل محتوا | Transcode Engine | [ADR](./c4-team-lead-20/images/08-video-streaming/ADR.md) |
| 09 | [سامانه جست‌وجو و نمایه‌سازی سازمانی](#09-enterprise-search-and-indexing) | مدل خواندن و سازگاری نهایی | Version Guard | [ADR](./c4-team-lead-20/images/09-search-index/ADR.md) |
| 10 | [خط لوله تغییرات داده و CDC سازمانی](#10-change-data-capture-pipeline) | پردازش جریان و تکامل Schema | Schema Validator | [ADR](./c4-team-lead-20/images/10-cdc-pipeline/ADR.md) |
| 11 | [سامانه اندازه‌گیری هوشمند مصرف و صورتحساب](#11-smart-meter-telemetry-and-billing) | IoT و پردازش داده حجیم | Interval Calculator | [ADR](./c4-team-lead-20/images/11-smart-meter/ADR.md) |
| 12 | [سامانه تخصیص لحظه‌ای سفر و راننده](#12-real-time-ride-dispatch) | پردازش مکانی و هم‌زمانی | Candidate Ranker | [ADR](./c4-team-lead-20/images/12-ride-dispatch/ADR.md) |
| 13 | [سامانه هماهنگ‌سازی پرداخت چنددرگاهی](#13-payment-orchestration-platform) | طراحی تراکنش بین سیستم‌ها | Payment State Policy | [ADR](./c4-team-lead-20/images/13-payment-orchestration/ADR.md) |
| 14 | [سامانه تسویه و واریز پذیرندگان](#14-merchant-settlement-and-payout) | پردازش دسته‌ای مالی و حسابرسی | Net Amount Calculator | [ADR](./c4-team-lead-20/images/14-settlement-payout/ADR.md) |
| 15 | [سامانه تشکیل پرونده و ارزیابی وام بانکی](#15-bank-loan-origination-workflow) | گردش کار و تصمیم‌گیری نسخه‌دار | Credit Policy Engine | [ADR](./c4-team-lead-20/images/15-loan-origination/ADR.md) |
| 16 | [سامانه پایش تراکنش و کشف الگوهای پول‌شویی](#16-anti-money-laundering-monitoring) | پردازش جریان و بررسی پرونده | Scenario Engine | [ADR](./c4-team-lead-20/images/16-aml-monitoring/ADR.md) |
| 17 | [سامانه مدیریت رضایت و دسترسی Open Banking](#17-open-banking-consent-platform) | امنیت، رضایت و کنترل دسترسی | Consent Evaluator | [ADR](./c4-team-lead-20/images/17-open-banking/ADR.md) |
| 18 | [سامانه گردش کار امضای دیجیتال اسناد](#18-digital-document-signing-workflow) | امنیت، شواهد و نسخه‌پذیری | Integrity Verifier | [ADR](./c4-team-lead-20/images/18-digital-signature/ADR.md) |
| 19 | [سامانه هماهنگ‌سازی پشتیبان‌گیری و بازیابی چندمنطقه‌ای](#19-multi-region-backup-and-recovery) | قابلیت بازیابی و مدیریت بحران | Backup Integrity Verifier | [ADR](./c4-team-lead-20/images/19-backup-recovery/ADR.md) |
| 20 | [سامانه رزرو موجودی چندانباره و تخصیص کالا](#20-multi-warehouse-inventory-reservation) | تراکنش توزیع‌شده و جبران خطا | Allocation Planner | [ADR](./c4-team-lead-20/images/20-warehouse-reservation/ADR.md) |

**تمرین‌های جدید (۲۱ تا ۴۰)**

هر لینک به صورت مسئله و پنج نمودار کامل در مجموعهٔ جدید می‌رود.

| شماره | صورت مسئله | محور اصلی | Component انتخابی برای C4 | ADR |
| ---: | --- | --- | --- | --- |
| 21 | [مدیریت اعتراض و بازگشت اجباری وجه](./c4-team-lead-21-40/README.md#21-chargeback-and-dispute-management) | چرخه پرونده، مهلت پاسخ و ثبت مالی | Transition Policy | [ADR](./c4-team-lead-21-40/images/21-chargeback-dispute-management/ADR.md) |
| 22 | [گردش کار احراز هویت مشتری](./c4-team-lead-21-40/README.md#22-kyc-case-management) | ارکستراسیون بررسی هویت، تصمیم نسخه‌دار و داده حساس | Policy Evaluator | [ADR](./c4-team-lead-21-40/images/22-kyc-case-management/ADR.md) |
| 23 | [حواله بین‌المللی و تبدیل ارز](./c4-team-lead-21-40/README.md#23-cross-border-remittance) | Quote زمان‌دار، FX، مسیر تسویه و نتیجه نامعلوم | Payout State Policy | [ADR](./c4-team-lead-21-40/images/23-cross-border-remittance/ADR.md) |
| 24 | [موتور محاسبه مالیات و صدور فاکتور](./c4-team-lead-21-40/README.md#24-tax-and-invoice-calculation-engine) | قانون نسخه‌دار، rounding و بازتولید تاریخی | Rounding Policy | [ADR](./c4-team-lead-21-40/images/24-tax-invoicing-engine/ADR.md) |
| 25 | [سامانه حق دسترسی مبتنی بر قرارداد](./c4-team-lead-21-40/README.md#25-contract-entitlement-service) | مجوز مبتنی بر محصول، مصرف سهمیه و تغییر قرارداد | Quota Guard | [ADR](./c4-team-lead-21-40/images/25-contract-entitlement-service/ADR.md) |
| 26 | [سامانه رخداد حسابرسی چندمستاجری](./c4-team-lead-21-40/README.md#26-multi-tenant-audit-log) | تمامیت رخداد، جست‌وجو و retention | Integrity Sealer | [ADR](./c4-team-lead-21-40/images/26-multi-tenant-audit-log/ADR.md) |
| 27 | [هماهنگ‌سازی حذف داده شخصی](./c4-team-lead-21-40/README.md#27-privacy-erasure-orchestration) | Data inventory، حذف توزیع‌شده و اثبات تکمیل | Erasure Policy | [ADR](./c4-team-lead-21-40/images/27-privacy-erasure-orchestration/ADR.md) |
| 28 | [پردازش سند و استخراج متن](./c4-team-lead-21-40/README.md#28-document-ingestion-and-ocr) | پردازش فایل سنگین، صف چندمرحله‌ای و کیفیت | Result Aggregator | [ADR](./c4-team-lead-21-40/images/28-document-ingestion-and-ocr/ADR.md) |
| 29 | [مخزن Artifact نرم‌افزاری](./c4-team-lead-21-40/README.md#29-software-artifact-registry) | Content addressability، تغییرناپذیری و زنجیره تأمین | Reference Guard | [ADR](./c4-team-lead-21-40/images/29-software-artifact-registry/ADR.md) |
| 30 | [سامانه مدیریت تنظیمات توزیع‌شده](./c4-team-lead-21-40/README.md#30-distributed-configuration-service) | نسخه تنظیمات، پخش سریع و سازگاری rollout | Generation Resolver | [ADR](./c4-team-lead-21-40/images/30-distributed-config-service/ADR.md) |
| 31 | [سرویس هماهنگی قفل و Lease توزیع‌شده](./c4-team-lead-21-40/README.md#31-distributed-lock-and-lease-coordination) | Linearizability، fencing و تحمل partition | Lease Transition Policy | [ADR](./c4-team-lead-21-40/images/31-distributed-lock-coordination/ADR.md) |
| 32 | [پلتفرم بررسی و تعدیل محتوا](./c4-team-lead-21-40/README.md#32-content-moderation-platform) | پردازش ناهم‌زمان، تصمیم نسخه‌دار و صف انسانی | Decision Policy | [ADR](./c4-team-lead-21-40/images/32-content-moderation-platform/ADR.md) |
| 33 | [پلتفرم پیشنهاد شخصی‌سازی‌شده](./c4-team-lead-21-40/README.md#33-personalized-recommendation-platform) | Candidate retrieval، ranking و تازگی ویژگی‌ها | Eligibility Filter | [ADR](./c4-team-lead-21-40/images/33-personalized-recommendation-platform/ADR.md) |
| 34 | [پلتفرم ذخیره‌سازی اشیای توزیع‌شده](./c4-team-lead-21-40/README.md#34-distributed-object-storage-platform) | Multipart upload، durability و metadata consistency | Durability Guard | [ADR](./c4-team-lead-21-40/images/34-object-storage-platform/ADR.md) |
| 35 | [پلتفرم مهاجرت Schema دیتابیس](./c4-team-lead-21-40/README.md#35-database-schema-migration-platform) | Online migration، Backfill و سازگاری چندنسخه‌ای | Stage Transition Policy | [ADR](./c4-team-lead-21-40/images/35-database-schema-migration-platform/ADR.md) |
| 36 | [پلتفرم مدیریت Incident و On-call](./c4-team-lead-21-40/README.md#36-incident-management-platform) | Deduplication هشدار، هماهنگی پاسخ و timeline | Escalation Policy | [ADR](./c4-team-lead-21-40/images/36-incident-management-platform/ADR.md) |
| 37 | [پلتفرم پردازش جریان رویداد](./c4-team-lead-21-40/README.md#37-stream-processing-platform) | Event time، checkpoint، replay و اثر نهایی یکتا | Window State Engine | [ADR](./c4-team-lead-21-40/images/37-stream-processing-platform/ADR.md) |
| 38 | [مدیریت چرخه گواهی و mTLS](./c4-team-lead-21-40/README.md#38-certificate-lifecycle-platform) | صدور و چرخش امن گواهی، ابطال و continuity | Issuance Policy | [ADR](./c4-team-lead-21-40/images/38-certificate-lifecycle-platform/ADR.md) |
| 39 | [پلتفرم DNS مدیریت‌شده](./c4-team-lead-21-40/README.md#39-managed-dns-platform) | کنترل تغییر Zone، توزیع authoritative و TTL | Record Set Validator | [ADR](./c4-team-lead-21-40/images/39-managed-dns-platform/ADR.md) |
| 40 | [پلتفرم خرید سازمانی و تأمین‌کننده](./c4-team-lead-21-40/README.md#40-supplier-procurement-platform) | استعلام قیمت، مناقصه نسخه‌دار و تصمیم چندمرحله‌ای | Submission Policy | [ADR](./c4-team-lead-21-40/images/40-supplier-procurement-platform/ADR.md) |

**تمرین‌های ۴۱ تا ۷۰**

[مشاهده ۳۰ سناریوی جدید همراه نمودارهای C1 تا C4، ERD و ADR مستقل](./c4-team-lead-41-70/README.md)

[تمرین‌های ۷۱ تا ۸۰](./c4-team-lead-71-80/README.md) — ۱۰ سناریوی پیشرفته با ۵۰ نمودار و ۱۰ ADR مستقل.

## روش پاسخ‌گویی در آزمون

- مرز سامانه و فرض‌های بار، خطا و مسئولیت بیرونی را تعیین کنید.
- C1، C2 و C3 را با مسئولیت، فناوری، پروتکل و روابط رسم کنید.
- برای C4 یک Component مشخص را باز کنید و سپس ERD و قیدهای داده را طراحی کنید.
- تصمیم‌ها را بر اساس سازگاری، مقیاس‌پذیری، امنیت و مدیریت خرابی توضیح دهید. انتخاب فناوری باید قابل دفاع باشد.
- برای نقش Team Lead، سناریوی خرابی، معیار ارزیابی، trade-off و نحوه rollout یا بازیابی را توضیح دهید. شماره‌های روی نمودارها به راهنمای ارتباط‌ها اشاره دارند.

**نمره‌بندی پیشنهادی برای تمرین ۲۰ نمره‌ای:** C1 دو نمره، C2 چهار نمره، C3 چهار نمره، C4 سه نمره، ERD سه نمره و دفاع از نیازمندی‌های غیرعملکردی چهار نمره.

</div>

## 01 API Gateway and Rate Limiting

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/01-api-gateway/ADR.md)

**درگاه متمرکز API و محدودسازی نرخ** — معماری توزیع‌شده

### صورت مسئله

چندین محصول سازمانی درخواست API را از طریق درگاه مرکزی به سرویس‌های داخلی ارسال می‌کنند. مدیر پلتفرم بتواند سهمیه، مسیر، سیاست امنیتی و محدودیت هر مشتری را تغییر دهد. درگاه باید تجاوز از سهمیه را قبل از فراخوانی سرویس مقصد تشخیص دهد.

**نیازمندی‌های عملکردی**

- احراز هویت توکن و تعیین مشتری و مسیر
- محدودسازی نرخ بر اساس مشتری و API
- مسیریابی و بازگرداندن پاسخ سرویس مقصد
- مدیریت نسخه سیاست‌ها، ثبت رخداد و مشاهده آمار

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۳۰٬۰۰۰ درخواست در ثانیه و سربار p95 کمتر از ۲۰ میلی‌ثانیه در مسیر سالم
- در خرابی مخزن سهمیه، رفتار fail-open یا fail-closed باید برای هر مسیر تعریف شده باشد

**مورد خواسته‌شده:** C1، C2، C3 برای `API Gateway`، Class Diagram برای `Rate Limiter`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — API Gateway and Rate Limiting](images/01-api-gateway/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| API Consumers | External System | مصرف‌کننده API |
| Platform Admin | Person | مدیریت سیاست |
| API Gateway and Rate Limiting | Software System | درگاه متمرکز API و محدودسازی نرخ |
| Product APIs | External System | سرویس‌های مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | API Consumers | API Gateway and Rate Limiting | Calls APIs |
| 2 | Platform Admin | API Gateway and Rate Limiting | Manages policies |
| 3 | API Gateway and Rate Limiting | Product APIs | Routes accepted requests |

### C2 — Container

</div>

![C2 — API Gateway and Rate Limiting](images/01-api-gateway/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Admin Console | React SPA | رابط مدیریت |
| API Gateway | Java / Spring | کنترل مسیر و سهمیه |
| Control Plane API | Spring Boot | مدیریت نسخه سیاست |
| Quota Store | Redis | شمارنده اتمیک |
| Policy Database | PostgreSQL | ذخیره تنظیمات |

**دلیل انتخاب معماری:** سیاست‌های مسیریابی و سهمیه در نسخه‌های تغییرناپذیر نگهداری و در حافظه درگاه کش می‌شوند. شمارنده مشترک Redis با عملیات اتمیک برای هر کلید مشتری/مسیر به‌روزرسانی می‌شود. در مسیرهای حساس، خرابی شمارنده به خطای قابل تکرار یا رد درخواست منجر می‌شود؛ مسیر کم‌خطر می‌تواند سهمیه محلی محدود داشته باشد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | API Consumers | API Gateway | Calls / HTTPS |
| 2 | Platform Admin | Admin Console | Browser |
| 3 | Admin Console | Control Plane API | Configures / HTTPS |
| 4 | Control Plane API | Policy Database | Writes versions / SQL |
| 5 | API Gateway | Policy Database | Reads active versions / SQL |
| 6 | API Gateway | Quota Store | Checks quota / RESP |
| 7 | API Gateway | Product APIs | Proxies / HTTPS |

### C3 — Component

Container انتخاب‌شده: `API Gateway`.

</div>

![C3 — API Gateway and Rate Limiting](images/01-api-gateway/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Request Handler | Java | دریافت درخواست |
| Token Validator | Java | اعتبارسنجی توکن |
| Gateway Orchestrator | Java | هماهنگی مسیر |
| Policy Loader | Java | بارگذاری نسخه سیاست |
| Rate Limiter | Java | کنترل سهمیه |
| Upstream Proxy | HTTP Client | ارسال به مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | API Consumers | Request Handler | HTTPS |
| 2 | Request Handler | Token Validator | Validates token |
| 3 | Request Handler | Gateway Orchestrator | Handles authorized call |
| 4 | Gateway Orchestrator | Policy Loader | Loads route policy |
| 5 | Gateway Orchestrator | Rate Limiter | Checks quota |
| 6 | Gateway Orchestrator | Upstream Proxy | Proxies if allowed |
| 7 | Policy Loader | Policy Database | SQL |
| 8 | Rate Limiter | Quota Store | Atomic counter / RESP |
| 9 | Upstream Proxy | Product APIs | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Rate Limiter`.

</div>

![C4 — API Gateway and Rate Limiting](images/01-api-gateway/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `RateLimiter` | class | اجرای سیاست سهمیه |
| `BucketStore` | interface | درگاه عملیات اتمیک |
| `RatePolicy` | class | تنظیمات سهمیه |
| `RateDecision` | class | نتیجه کنترل سهمیه |

### طراحی دیتابیس — ERD

</div>

![ERD — API Gateway and Rate Limiting](images/01-api-gateway/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `API_CLIENT` | مشتری API |
| `API_ROUTE` | مسیر سرویس |
| `POLICY_VERSION` | نسخه سیاست |
| `QUOTA_RULE` | قواعد سهمیه نسخه‌دار |

**قیدهای مهم داده:** ترکیب client_id، route_id و version_id یکتا است. شمارنده لحظه‌ای مخزن Redis جدا از ERD سیاست‌های پایدار است.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Latency | کش نسخه فعال و فقط یک عملیات اتمیک شمارنده در مسیر اصلی |
| Scalability | افزایش نمونه‌های Gateway و شاردینگ کلیدهای Redis |
| Consistency | اتمیک بودن تصمیم و مصرف سهمیه در هر کلید |
| Security | اعتبارسنجی توکن، TLS و عدم ارسال شناسه جعلی |
| Availability | timeout کوتاه، سیاست خرابی و circuit breaker برای مقصد |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** Redis با timeout پاسخ می‌دهد و مقصد پرداخت حساس است.
- **تصمیم معماری و trade-off:** مسیرهای حساس fail-closed هستند؛ برای مسیرهای کم‌خطر محدودیت محلی با سقف مشخص انتخاب می‌شود. در تغییر سیاست، نسخه قبلی قابل بازگشت است.
- **اعتبارسنجی پیش از بهره‌برداری:** تست بار ۳۰هزار RPS، قطع Redis و بررسی سهمیه تحت درخواست هم‌زمان.

[بازگشت به فهرست](#contents)

</div>

## 02 Multi Tenant Identity and Authorization

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/02-tenant-identity/ADR.md)

**هویت و مجوز چندمستاجری سازمانی** — امنیت و جداسازی داده

### صورت مسئله

یک پلتفرم SaaS برای چند سازمان باید ورود کاربران، عضویت در سازمان‌ها، نقش‌ها و مجوز دسترسی به منابع را مدیریت کند. سامانه‌های محصول برای تصمیم مجوز به سرویس مرکزی مراجعه می‌کنند و مدیر هر سازمان فقط سیاست‌های همان سازمان را اداره می‌کند.

**نیازمندی‌های عملکردی**

- ورود با Identity Provider بیرونی و تطبیق کاربر
- مدیریت Tenant، عضویت، نقش و مجوز
- تصمیم Allow/Deny برای عملیات روی منبع
- ثبت تاریخچه تغییر نقش و ابطال دسترسی

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۱۵٬۰۰۰ بررسی مجوز در ثانیه و p95 کمتر از ۳۰ میلی‌ثانیه
- تغییرات حساس مجوز باید طبق قرارداد حداکثر در ۵ ثانیه اعمال شوند

**مورد خواسته‌شده:** C1، C2، C3 برای `Authorization API`، Class Diagram برای `Policy Evaluator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Multi Tenant Identity and Authorization](images/02-tenant-identity/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Organization User | Person | ورود به محصولات |
| Tenant Admin | Person | مدیریت نقش |
| Product Services | External System | درخواست مجوز |
| Multi Tenant Identity and Authorization | Software System | هویت و مجوز چندمستاجری سازمانی |
| Identity Provider | External System | احراز هویت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Multi Tenant Identity and Authorization | Signs in |
| 2 | Tenant Admin | Multi Tenant Identity and Authorization | Manages roles |
| 3 | Product Services | Multi Tenant Identity and Authorization | Checks permission |
| 4 | Multi Tenant Identity and Authorization | Identity Provider | Federated authentication |

### C2 — Container

</div>

![C2 — Multi Tenant Identity and Authorization](images/02-tenant-identity/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Admin Portal | React SPA | رابط مدیر |
| Identity Gateway | Spring Boot | ورود و نگاشت هویت |
| Authorization API | Spring Boot | تصمیم مجوز |
| Identity Management API | Spring Boot | مدیریت اعضا و نقش |
| Policy Cache | Redis | کش سیاست |
| Identity Database | PostgreSQL | ذخیره هویت و مجوز |

**دلیل انتخاب معماری:** سرویس تصمیم مجوز از API مدیریت جداست و سیاست‌های نسخه‌دار هر Tenant را می‌خواند. توکن یا شناسه Tenant از زمینه معتبر درخواست استخراج می‌شود. کش با نسخه مجوز و TTL محدود ساخته می‌شود؛ برای عملیات حساس نسخه جاری کنترل می‌شود و نبود سیاست به Deny منجر می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Identity Gateway | Signs in / HTTPS |
| 2 | Identity Gateway | Identity Provider | OIDC / HTTPS |
| 3 | Identity Gateway | Identity Database | Maps identity / SQL |
| 4 | Product Services | Authorization API | Authorization / HTTPS |
| 5 | Tenant Admin | Admin Portal | Browser |
| 6 | Admin Portal | Identity Management API | Manages / HTTPS |
| 7 | Identity Management API | Identity Database | Writes policies / SQL |
| 8 | Authorization API | Policy Cache | Reads version / RESP |
| 9 | Authorization API | Identity Database | Loads authoritative policy / SQL |

### C3 — Component

Container انتخاب‌شده: `Authorization API`.

</div>

![C3 — Multi Tenant Identity and Authorization](images/02-tenant-identity/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Authorization Controller | Spring MVC | دریافت درخواست |
| Authorization Service | Java | هماهنگی تصمیم |
| Tenant Context Resolver | Java | اعتبارسنجی Tenant |
| Policy Evaluator | Java | ارزیابی سیاست |
| Policy Repository | Java | دسترسی به سیاست |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Product Services | Authorization Controller | HTTPS |
| 2 | Authorization Controller | Authorization Service | Checks access |
| 3 | Authorization Service | Tenant Context Resolver | Resolves trusted tenant |
| 4 | Authorization Service | Policy Repository | Loads snapshot |
| 5 | Authorization Service | Policy Evaluator | Evaluates access |
| 6 | Policy Repository | Policy Cache | Reads cache |
| 7 | Policy Repository | Identity Database | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Policy Evaluator`.

</div>

![C4 — Multi Tenant Identity and Authorization](images/02-tenant-identity/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PolicyEvaluator` | class | ارزیابی مجوز |
| `AccessRule` | interface | قرارداد قانون |
| `AccessContext` | class | زمینه معتبر درخواست |
| `AccessDecision` | class | نتیجه و نسخه |

### طراحی دیتابیس — ERD

</div>

![ERD — Multi Tenant Identity and Authorization](images/02-tenant-identity/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `TENANT` | سازمان |
| `MEMBERSHIP` | عضویت در سازمان |
| `TENANT_ROLE` | نقش سازمان |
| `MEMBER_ROLE` | انتساب نقش |
| `ROLE_PERMISSION` | مجوز نقش |

**قیدهای مهم داده:** عضویت و نقش مرتبط باید tenant_id یکسان داشته باشند. جفت member_id و role_id یکتا است. تغییر سیاست همراه رویداد حسابرسی نسخه‌دار ثبت می‌شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Security | جداسازی Tenant در همه کلیدها و کوئری‌ها، کمترین دسترسی و واگذاری مجاز |
| Consistency | نسخه‌بندی سیاست و ابطال کش با کنترل نسخه |
| Latency | کش immutable policy و تصمیم‌گیری محلی روی snapshot |
| Auditability | ثبت تغییر نقش، عامل تغییر و tenant_id |
| Availability | Deny پیش‌فرض در نبود داده معتبر و تکثیر API تصمیم |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** مجوز یک کاربر ابطال شده ولی یک نمونه سرویس snapshot قبلی دارد.
- **تصمیم معماری و trade-off:** برای عملیات حساس، نسخه جاری کنترل می‌شود؛ برای عملیات عمومی bounded staleness قابل‌قبول است. سقف stale باید قرارداد شود.
- **اعتبارسنجی پیش از بهره‌برداری:** آزمون جداسازی Tenant، ابطال هم‌زمان نقش و کش قدیمی.

[بازگشت به فهرست](#contents)

</div>

## 03 Feature Flag Control Plane

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/03-feature-flags/ADR.md)

**سامانه Feature Flag و انتشار تدریجی قابلیت** — معماری قابلیت و انتشار

### صورت مسئله

یک سازمان ده‌ها سرویس دارد و می‌خواهد بدون استقرار مجدد، قابلیت‌ها را بر اساس محیط، مشتری، درصد کاربران و گروه آزمایشی فعال کند. تیم‌ها باید بتوانند انتشار را متوقف و نسخه سیاست را بازگردانند. SDK سرویس‌ها باید در خرابی شبکه همچنان تصمیم معتبر اخیر را استفاده کند.

**نیازمندی‌های عملکردی**

- تعریف Flag و قوانین هدف‌گیری نسخه‌دار
- انتشار درصدی پایدار بر اساس شناسه کاربر
- فعال‌سازی، rollback و مشاهده آمار
- توزیع snapshot به SDK و ثبت تغییرات

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۵۰٬۰۰۰ ارزیابی محلی در ثانیه در محصولات و انتشار تغییر به p95 زیر ۳ ثانیه
- در قطعی Control Plane، SDK از snapshot معتبر اخیر یا مقدار پیش‌فرض استفاده کند

**مورد خواسته‌شده:** C1، C2، C3 برای `Flag Control API`، Class Diagram برای `Version Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Feature Flag Control Plane](images/03-feature-flags/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Product Engineer | Person | مدیریت Flag |
| Product Applications | External System | ارزیابی قابلیت |
| Feature Flag Control Plane | Software System | سامانه Feature Flag و انتشار تدریجی قابلیت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Product Engineer | Feature Flag Control Plane | Publishes and rolls back policy |
| 2 | Product Applications | Feature Flag Control Plane | Fetches flag snapshots |

### C2 — Container

</div>

![C2 — Feature Flag Control Plane](images/03-feature-flags/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Flag Console | React SPA | رابط مدیریت |
| Flag Control API | Spring Boot | مدیریت نسخه‌ها |
| Flag Database | PostgreSQL | ذخیره قواعد |
| Distribution API | Spring Boot | توزیع snapshot |
| Snapshot Cache | Redis | کش نسخه فعال |

**دلیل انتخاب معماری:** مسیر تصمیم Flag در SDK برنامه مصرف‌کننده اجرا می‌شود. سامانه مرکزی Control Plane نسخه‌های سیاست را مدیریت می‌کند و Distribution API نسخه فعال را به SDK تحویل می‌دهد. برای rollout درصدی، هش پایدار flag key و subject ID استفاده می‌شود تا تصمیم کاربر در یک نسخه ثابت بماند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Product Engineer | Flag Console | Browser |
| 2 | Flag Console | Flag Control API | Publishes / HTTPS |
| 3 | Flag Control API | Flag Database | Writes policy version / SQL |
| 4 | Distribution API | Flag Database | Reads active version / SQL |
| 5 | Distribution API | Snapshot Cache | Caches snapshot / RESP |
| 6 | Product Applications | Distribution API | Fetch / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Flag Control API`.

</div>

![C3 — Feature Flag Control Plane](images/03-feature-flags/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Flag Controller | Spring MVC | دریافت تغییر |
| Flag Publishing Service | Java | هماهنگی انتشار |
| Targeting Validator | Java | اعتبارسنجی قوانین |
| Version Policy | Java | قواعد نسخه |
| Flag Repository | Java | ثبت تغییرات |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Flag Console | Flag Controller | HTTPS |
| 2 | Flag Controller | Flag Publishing Service | Publishes changes |
| 3 | Flag Publishing Service | Targeting Validator | Validates rules |
| 4 | Flag Publishing Service | Version Policy | Determines next version |
| 5 | Flag Publishing Service | Flag Repository | Commits snapshot and audit |
| 6 | Flag Repository | Flag Database | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Version Policy`.

</div>

![C4 — Feature Flag Control Plane](images/03-feature-flags/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `VersionPolicy` | class | ایجاد نسخه انتشار یا بازگشت |
| `FlagVersion` | class | نسخه ثابت سیاست |
| `PublishCommand` | class | اطلاعات و نسخه مورد انتظار |
| `VersionDecision` | class | نتیجه بررسی نسخه |

### طراحی دیتابیس — ERD

</div>

![ERD — Feature Flag Control Plane](images/03-feature-flags/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `ENVIRONMENT` | محیط محصول |
| `FEATURE_FLAG` | قابلیت |
| `FLAG_VERSION` | نسخه immutable |
| `TARGETING_RULE` | قانون هدف‌گیری |

**قیدهای مهم داده:** کلید Flag در هر محیط یکتا است. نسخه فعال با compare-and-set تغییر می‌کند و rollback نسخه قبلی را به‌عنوان نسخه انتشار جدید فعال می‌کند.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Latency | ارزیابی محلی بدون RPC در مسیر کسب‌وکار |
| Availability | snapshot معتبر اخیر و default تعریف‌شده برای Flag |
| Consistency | نسخه ترتیبی، دریافت کامل در شکاف نسخه و rollback به نسخه جدید |
| Security | کلید SDK محدود به محیط و عدم افشای قواعد حساس |
| Auditability | ثبت نسخه، تغییر‌دهنده و زمان فعال‌سازی |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** SDK چند دقیقه به Control Plane دسترسی ندارد.
- **تصمیم معماری و trade-off:** ارزیابی SDK از snapshot معتبر اخیر یا default استفاده می‌کند. کنترل سریع قابلیت حساس به سیاست انقضای snapshot وابسته است.
- **اعتبارسنجی پیش از بهره‌برداری:** تست rollout پایدار یک کاربر، rollback، قطع شبکه و دریافت کامل پس از شکاف نسخه.

[بازگشت به فهرست](#contents)

</div>

## 04 Distributed Job Scheduler

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/04-job-scheduler/ADR.md)

**زمان‌بند توزیع‌شده و اجرای قابل اعتماد Job** — هم‌زمانی و قابلیت بازیابی

### صورت مسئله

چندین تیم سازمانی کارهای دوره‌ای و یک‌باره تعریف می‌کنند. سامانه باید Jobها را در زمان مشخص اجرا کند، شکست‌ها را با سیاست Retry مدیریت کند، اجرای هم‌زمان بیش از حد را محدود کند و نتیجه هر اجرا را برای تیم قابل مشاهده سازد.

**نیازمندی‌های عملکردی**

- تعریف schedule، payload و سیاست اجرای موازی
- ایجاد Run یکتا برای هر زمان برنامه‌ریزی‌شده
- تخصیص کار به Worker و heartbeat
- تلاش مجدد، لغو و تاریخچه اجرا

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: یک میلیون schedule فعال و پیک ۲۰٬۰۰۰ Run در دقیقه
- خرابی یک Scheduler نباید Run برنامه‌ریزی‌شده را گم یا به‌طور نامحدود تکرار کند

**مورد خواسته‌شده:** C1، C2، C3 برای `Execution Worker`، Class Diagram برای `Lease Manager`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Distributed Job Scheduler](images/04-job-scheduler/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Service Team | Person | تعریف و پیگیری کار |
| Distributed Job Scheduler | Software System | زمان‌بند توزیع‌شده و اجرای قابل اعتماد Job |
| Target Services | External System | اجرای عملیات مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Service Team | Distributed Job Scheduler | Defines and tracks jobs |
| 2 | Distributed Job Scheduler | Target Services | Invokes scheduled work |

### C2 — Container

</div>

![C2 — Distributed Job Scheduler](images/04-job-scheduler/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Scheduler Console | React SPA | داشبورد کارها |
| Scheduler API | Spring Boot | مدیریت برنامه و اجرا |
| Scheduler Database | PostgreSQL | ذخیره اجرای پایدار |
| Schedule Engine | Java Worker | ایجاد اجرای سررسید |
| Run Queue | Kafka Topics | صف اجرا |
| Execution Worker | Java Worker | اجرای کار |

**دلیل انتخاب معماری:** Schedulerها با claim اتمیک زمان‌های due کار می‌کنند. کلید یکتای job_id و scheduled_at مالکیت Run را تثبیت می‌کند؛ ایجاد Run و Outbox با هم ثبت می‌شوند. Worker با lease و fencing token کار را انجام می‌دهد؛ عملیات مقصد باید کلید idempotency Run را بپذیرد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Service Team | Scheduler Console | Browser |
| 2 | Scheduler Console | Scheduler API | Defines / HTTPS |
| 3 | Scheduler API | Scheduler Database | SQL |
| 4 | Schedule Engine | Scheduler Database | Claims due schedule / SQL |
| 5 | Schedule Engine | Run Queue | Publishes committed runs / Kafka |
| 6 | Execution Worker | Run Queue | Consumes / Kafka |
| 7 | Execution Worker | Scheduler Database | Claims lease / records state |
| 8 | Execution Worker | Target Services | Invoke / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Execution Worker`.

</div>

![C3 — Distributed Job Scheduler](images/04-job-scheduler/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Run Consumer | Kafka Client | مصرف کار |
| Execution Coordinator | Java | مدیریت اجرا |
| Lease Manager | Java | مالکیت موقت |
| Retry Policy | Java | سیاست تلاش مجدد |
| Target Adapter | HTTP Client | فراخوانی مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Run Consumer | Run Queue | Consumes / Kafka |
| 2 | Run Consumer | Execution Coordinator | Starts run |
| 3 | Execution Coordinator | Lease Manager | Claims ownership |
| 4 | Lease Manager | Scheduler Database | SQL / fencing |
| 5 | Execution Coordinator | Retry Policy | Evaluates failure |
| 6 | Execution Coordinator | Target Adapter | Executes task |
| 7 | Target Adapter | Target Services | HTTPS / run key |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Lease Manager`.

</div>

![C4 — Distributed Job Scheduler](images/04-job-scheduler/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `LeaseManager` | class | مدیریت مالکیت |
| `LeaseStore` | interface | قرارداد ثبت شرطی |
| `LeaseToken` | class | توکن fencing |
| `LeasePolicy` | class | زمان اعتبار lease |

### طراحی دیتابیس — ERD

</div>

![ERD — Distributed Job Scheduler](images/04-job-scheduler/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `JOB` | تعریف زمان‌بندی |
| `JOB_RUN` | اجرای منطقی |
| `RUN_ATTEMPT` | تلاش اجرا |
| `OUTBOX_EVENT` | رویداد پایدار |

**قیدهای مهم داده:** جفت job_id و scheduled_at یکتا است. attempt_no در هر Run یکتا است. Fencing version با هر claim افزایش می‌یابد.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | قید یکتای Run و تراکنش ایجاد Run و Outbox |
| Reliability | lease، heartbeat، بازیابی کار منقضی و Retry |
| Scalability | پارتیشن‌بندی schedule و افزایش Worker مستقل |
| Safety | fencing token و idempotency مقصد برای اجرای تکراری |
| Observability | ثبت وضعیت، مدت اجرا، تأخیر صف و خطا |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** Worker پس از اجرای مقصد و قبل از ثبت موفقیت crash می‌کند.
- **تصمیم معماری و trade-off:** سیستم نمی‌تواند اجرای بیرونی دقیقاً یک‌بار را تضمین کند؛ Run ID پایدار، fencing و idempotency مقصد برای تکرار لازم‌اند.
- **اعتبارسنجی پیش از بهره‌برداری:** قتل Worker در مرز ACK و lease، آزمون schedule تکراری و بازیابی.

[بازگشت به فهرست](#contents)

</div>

## 05 Reliable Webhook Delivery

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/05-webhook-delivery/ADR.md)

**پلتفرم انتشار Webhook قابل اعتماد** — یکپارچه‌سازی غیرهم‌زمان

### صورت مسئله

چند سامانه سازمانی رویدادهای کسب‌وکار را برای ارسال به شرکای بیرونی ثبت می‌کنند. هر شریک endpoint و انواع رویداد موردنیاز را تنظیم می‌کند. ارسال باید امضاشده، قابل تلاش مجدد و قابل ردیابی باشد و خرابی یک شریک روی سایر شرکا اثر نگذارد.

**نیازمندی‌های عملکردی**

- ثبت endpoint، اشتراک و secret reference
- پذیرش رویداد و تعیین مقصدهای مشترک
- ارسال HTTP با امضا و شناسه تحویل
- Retry و dead-letter و نمایش وضعیت تحویل

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۵٬۰۰۰ رویداد ورودی در ثانیه با چند مقصد برای هر رویداد
- خرابی مقصد طی ۲۴ ساعت نباید پذیرش سایر رویدادها را متوقف کند

**مورد خواسته‌شده:** C1، C2، C3 برای `Webhook Worker`، Class Diagram برای `Signature Service`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Reliable Webhook Delivery](images/05-webhook-delivery/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Event Producers | External System | ارسال رویداد |
| Partner Admin | Person | تنظیم مقصدها |
| Reliable Webhook Delivery | Software System | پلتفرم انتشار Webhook قابل اعتماد |
| Partner Endpoints | External System | دریافت Webhook |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Event Producers | Reliable Webhook Delivery | Publishes events |
| 2 | Partner Admin | Reliable Webhook Delivery | Manages subscriptions |
| 3 | Reliable Webhook Delivery | Partner Endpoints | Delivers signed webhook |

### C2 — Container

</div>

![C2 — Reliable Webhook Delivery](images/05-webhook-delivery/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Integration Portal | React SPA | رابط یکپارچه‌سازی |
| Webhook API | Spring Boot | دریافت رویداد |
| Webhook Database | PostgreSQL | ذخیره وضعیت |
| Outbox Relay | Java Worker | انتشار تحویل |
| Delivery Queue | Kafka Topics | صف ارسال |
| Webhook Worker | Java Worker | امضا و ارسال |

**دلیل انتخاب معماری:** مسیریابی اشتراک‌ها رویداد را به Deliveryهای مستقل تبدیل می‌کند. ثبت Delivery و Outbox به‌صورت اتمیک است. Workerها سهمیه مستقل هر مقصد دارند؛ از امضای HMAC روی بدنه و زمان ارسال استفاده می‌شود و کلید پایدار delivery_id به مقصد امکان حذف تکراری می‌دهد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Event Producers | Webhook API | Submit / HTTPS |
| 2 | Partner Admin | Integration Portal | Browser |
| 3 | Integration Portal | Webhook API | Manages / HTTPS |
| 4 | Webhook API | Webhook Database | Atomic delivery / SQL |
| 5 | Outbox Relay | Webhook Database | Reads outbox / SQL |
| 6 | Outbox Relay | Delivery Queue | Publishes / Kafka |
| 7 | Webhook Worker | Delivery Queue | Consumes / Kafka |
| 8 | Webhook Worker | Webhook Database | Tracks attempts / SQL |
| 9 | Webhook Worker | Partner Endpoints | Signed HTTP |

### C3 — Component

Container انتخاب‌شده: `Webhook Worker`.

</div>

![C3 — Reliable Webhook Delivery](images/05-webhook-delivery/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Delivery Consumer | Kafka Client | مصرف پیام |
| Webhook Coordinator | Java | هماهنگی ارسال |
| Signature Service | Java | امضای پیام |
| Delivery Repository | Java | ثبت تلاش |
| Webhook Client | HTTP Client | ارسال و بررسی پاسخ |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Delivery Consumer | Delivery Queue | Consumes / Kafka |
| 2 | Delivery Consumer | Webhook Coordinator | Handles delivery |
| 3 | Webhook Coordinator | Signature Service | Signs request |
| 4 | Webhook Coordinator | Delivery Repository | Checks and records attempt |
| 5 | Webhook Coordinator | Webhook Client | Sends webhook |
| 6 | Delivery Repository | Webhook Database | SQL |
| 7 | Webhook Client | Partner Endpoints | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Signature Service`.

</div>

![C4 — Reliable Webhook Delivery](images/05-webhook-delivery/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SignatureService` | class | امضای بدنه و زمان |
| `SecretReader` | interface | دریافت کلید از مرجع امن |
| `HmacSigner` | class | محاسبه HMAC |
| `Signature` | class | هدر امضا |

### طراحی دیتابیس — ERD

</div>

![ERD — Reliable Webhook Delivery](images/05-webhook-delivery/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `ENDPOINT` | مقصد شریک |
| `SUBSCRIPTION` | اشتراک رویداد |
| `BUSINESS_EVENT` | رویداد ورودی |
| `DELIVERY` | تحویل منطقی به مقصد |
| `DELIVERY_ATTEMPT` | تلاش‌های ارسال |

**قیدهای مهم داده:** جفت event_id و endpoint_id یکتا است. secret_ref به مخزن راز سازمانی اشاره دارد. Outbox عملیاتی با delivery_id در همان تراکنش ثبت می‌شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | Outbox، تحویل حداقل یک‌بار و ثبت attempts |
| Isolation | صف یا ظرفیت مستقل بر اساس endpoint و circuit breaker |
| Security | HMAC، HTTPS، اعتبارسنجی URL و جلوگیری از SSRF |
| Idempotency | شناسه Delivery ثابت در تمام تلاش‌ها |
| Observability | نرخ شکست، تأخیر تحویل و وضعیت dead-letter |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** شریک ۲۴ ساعت خطای 5xx می‌دهد و مقصد دیگر سالم است.
- **تصمیم معماری و trade-off:** ظرفیت و retry هر endpoint جداست؛ پیام‌های ناموفق با backoff محدود و وضعیت dead-letter نگه داشته می‌شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** تزریق timeout و 5xx برای یک شریک، بررسی امضا و جلوگیری از SSRF.

[بازگشت به فهرست](#contents)

</div>

## 06 Real Time Enterprise Messaging

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/06-chat/ADR.md)

**سامانه پیام‌رسان لحظه‌ای سازمانی** — ارتباط لحظه‌ای و ترتیب رویداد

### صورت مسئله

یک سازمان پیام‌رسان چندسکویی با گفتگوهای گروهی، تاریخچه، پیام آفلاین و وضعیت خواندن می‌خواهد. کاربران ممکن است روی چند دستگاه متصل باشند و شبکه هنگام ارسال پیام قطع شود.

**نیازمندی‌های عملکردی**

- ایجاد گفتگو و مدیریت اعضا
- ارسال پیام با شناسه مشتری، مشاهده تاریخچه و دریافت لحظه‌ای
- ثبت رسید دریافت و خواندن برای هر عضو
- همگام‌سازی پیام پس از اتصال مجدد

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: یک میلیون اتصال WebSocket و ۲۰٬۰۰۰ پیام در ثانیه
- ترتیب پیام در هر گفتگو حفظ شود؛ تکرار درخواست پیام جدید ایجاد نکند

**مورد خواسته‌شده:** C1، C2، C3 برای `Message API`، Class Diagram برای `Sequence Allocator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Real Time Enterprise Messaging](images/06-chat/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Organization User | Person | ارسال و دریافت پیام |
| Real Time Enterprise Messaging | Software System | سامانه پیام‌رسان لحظه‌ای سازمانی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Real Time Enterprise Messaging | Sends reads and syncs messages |

### C2 — Container

</div>

![C2 — Real Time Enterprise Messaging](images/06-chat/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Chat Application | Web / Mobile | رابط پیام‌رسان |
| Message API | Spring Boot | ثبت پیام و تاریخچه |
| Message Store | Distributed SQL | مخزن گفتگو و پیام |
| Fan-out Worker | Java Worker | پردازش تحویل |
| Realtime Gateway | WebSocket Server | مدیریت اتصال لحظه‌ای |

**دلیل انتخاب معماری:** Message API پیام و sequence گفتگو را در تراکنش تخصیص می‌دهد و قبل از ACK آن را ثبت می‌کند. Gateway اتصال‌های WebSocket را نگه می‌دارد. رویداد پیام از Outbox به fan-out Worker می‌رسد و برای کاربران آفلاین، خواندن تاریخچه بر اساس sequence انجام می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Chat Application | Uses application |
| 2 | Chat Application | Message API | Sends / syncs / HTTPS |
| 3 | Message API | Message Store | Stores messages / SQL |
| 4 | Fan-out Worker | Message Store | Reads outbox / SQL |
| 5 | Fan-out Worker | Realtime Gateway | Dispatches event / HTTPS |
| 6 | Chat Application | Realtime Gateway | Connects / WSS |

### C3 — Component

Container انتخاب‌شده: `Message API`.

</div>

![C3 — Real Time Enterprise Messaging](images/06-chat/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Message Controller | Spring MVC | دریافت درخواست |
| Messaging Service | Java | هماهنگی ارسال |
| Membership Policy | Java | کنترل عضویت |
| Sequence Allocator | Java | تخصیص ترتیب |
| Message Repository | Java | ثبت پیام و رویداد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Chat Application | Message Controller | HTTPS |
| 2 | Message Controller | Messaging Service | Send / history |
| 3 | Messaging Service | Membership Policy | Checks membership |
| 4 | Messaging Service | Sequence Allocator | Allocates sequence |
| 5 | Messaging Service | Message Repository | Stores durable message |
| 6 | Sequence Allocator | Message Repository | Uses atomic sequence |
| 7 | Message Repository | Message Store | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Sequence Allocator`.

</div>

![C4 — Real Time Enterprise Messaging](images/06-chat/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SequenceAllocator` | class | تخصیص شماره گفتگو |
| `SequenceStore` | interface | قرارداد افزایش اتمیک |
| `ConversationHead` | class | وضعیت آخرین شماره |
| `SequenceResult` | class | شماره تخصیص‌یافته |

### طراحی دیتابیس — ERD

</div>

![ERD — Real Time Enterprise Messaging](images/06-chat/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `CONVERSATION` | گفتگو |
| `CONVERSATION_MEMBER` | عضویت و رسید خواندن |
| `MESSAGE` | پیام |
| `OUTBOX_EVENT` | رویداد تحویل |

**قیدهای مهم داده:** جفت conversation_id و sequence و ترکیب conversation_id، sender_id و client_msg_id یکتا است. last_read_sequence فقط به جلو حرکت می‌کند.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | تقسیم اتصال‌ها و پارتیشن گفتگوها |
| Ordering | شماره ترتیبی اتمیک برای هر گفتگو |
| Reliability | ACK بعد از commit، Outbox و بازیابی تاریخچه |
| Idempotency | شناسه پیام سمت مشتری همراه گفتگو و فرستنده |
| Security | کنترل عضویت و دسترسی گفتگو در ارسال و خواندن |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** کاربر پیام را ارسال کرده اما ACK دریافت نکرده است.
- **تصمیم معماری و trade-off:** ACK فقط پس از ثبت پایدار صادر می‌شود؛ با client_msg_id ثابت، پیام مجدداً ساخته نمی‌شود. Fan-out می‌تواند تکرار شود.
- **اعتبارسنجی پیش از بهره‌برداری:** قطع ارتباط پس از commit، ارسال دوباره، ترتیب گفتگو و sync آفلاین.

[بازگشت به فهرست](#contents)

</div>

## 07 Collaborative Document Editing

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/07-collaboration/ADR.md)

**سامانه ویرایش هم‌زمان سند** — هم‌زمانی و سازگاری نهایی

### صورت مسئله

کاربران باید یک سند مشترک را هم‌زمان ویرایش کنند و تغییرات دیگران را در همان لحظه ببینند. کلاینت‌های موقتاً آفلاین بعد از اتصال باید عملیات ثبت‌شده خود را همگام کنند. نسخه‌های قبلی سند نیز قابل بازیابی باشند.

**نیازمندی‌های عملکردی**

- ویرایش متن و همگام‌سازی عملیات
- کنترل دسترسی نویسنده و مشاهده‌کننده
- ذخیره عملیات یکتا و snapshot دوره‌ای
- اتصال مجدد و بازیابی نسخه

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: حداکثر ۱۰۰ ویرایشگر هم‌زمان در هر سند و p95 انتشار تغییر زیر ۱۵۰ میلی‌ثانیه در یک منطقه
- همگرایی سند پس از دریافت همه عملیات، حتی با تحویل تکراری یا خارج ترتیب

**مورد خواسته‌شده:** C1، C2، C3 برای `Collaboration Gateway`، Class Diagram برای `CRDT Merge Engine`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Collaborative Document Editing](images/07-collaboration/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Document Collaborator | Person | ویرایش و مشاهده |
| Collaborative Document Editing | Software System | سامانه ویرایش هم‌زمان سند |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Collaborator | Collaborative Document Editing | Edits syncs and restores documents |

### C2 — Container

</div>

![C2 — Collaborative Document Editing](images/07-collaboration/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Document Editor | Web SPA | رابط ویرایش |
| Document API | Spring Boot | مدیریت سند و ACL |
| Collaboration Gateway | WebSocket Server | همگام‌سازی لحظه‌ای |
| Document Store | Distributed SQL | مخزن عملیات و snapshot |
| Snapshot Worker | Java Worker | تولید snapshot |

**دلیل انتخاب معماری:** در این طرح از CRDT برای متن استفاده می‌شود. کلاینت‌ها عملیات با شناسه یکتا تولید می‌کنند. سرویس همکاری عملیات را معتبرسازی، ذخیره و منتشر می‌کند. Snapshot Worker وضعیت تجمیعی را در کنار log عملیات ثبت می‌کند و اتصال مجدد از snapshot و عملیات بعدی استفاده می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Collaborator | Document Editor | Uses editor |
| 2 | Document Editor | Document API | Document / HTTPS |
| 3 | Document Editor | Collaboration Gateway | Sync / WSS |
| 4 | Document API | Document Store | Metadata and ACL / SQL |
| 5 | Collaboration Gateway | Document Store | Stores operations / SQL |
| 6 | Snapshot Worker | Document Store | Reads ops and writes snapshot / SQL |

### C3 — Component

Container انتخاب‌شده: `Collaboration Gateway`.

</div>

![C3 — Collaborative Document Editing](images/07-collaboration/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Session Handler | WebSocket | دریافت تغییر |
| Sync Coordinator | Java | هماهنگی همگام‌سازی |
| Access Policy | Java | کنترل دسترسی |
| CRDT Merge Engine | Java | ادغام عملیات |
| Operation Repository | Java | ثبت عملیات یکتا |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Editor | Session Handler | WSS |
| 2 | Session Handler | Sync Coordinator | Receives edit |
| 3 | Sync Coordinator | Access Policy | Validates document access |
| 4 | Sync Coordinator | CRDT Merge Engine | Merges operations |
| 5 | Sync Coordinator | Operation Repository | Persists op before broadcast |
| 6 | Operation Repository | Document Store | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `CRDT Merge Engine`.

</div>

![C4 — Collaborative Document Editing](images/07-collaboration/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `MergeEngine` | class | اعمال عملیات CRDT |
| `Operation` | interface | قرارداد عملیات |
| `InsertOperation` | class | درج متن |
| `DeleteOperation` | class | حذف منطقی |
| `DocumentState` | class | وضعیت سند |

### طراحی دیتابیس — ERD

</div>

![ERD — Collaborative Document Editing](images/07-collaboration/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `DOCUMENT` | سند |
| `DOCUMENT_ACCESS` | دسترسی سند |
| `DOCUMENT_OPERATION` | عملیات یکتا |
| `DOCUMENT_SNAPSHOT` | تصویر وضعیت |

**قیدهای مهم داده:** op_id یکتا است؛ snapshot دارای checkpoint معتبر است و حذف عملیات قدیمی پس از تضمین قابلیت همگام‌سازی کلاینت‌ها انجام می‌شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | CRDT و حذف عملیات تکراری بر اساس op_id |
| Latency | WebSocket و انتشار عملیات کوچک به همکاران |
| Reliability | log پایدار عملیات و snapshot دوره‌ای |
| Security | کنترل ACL سند و ابطال دسترسی جلسه |
| Scalability | توزیع جلسات بر اساس سند و محدودیت ویرایشگر |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** دو کاربر آفلاین هم‌زمان یک بخش سند را تغییر می‌دهند.
- **تصمیم معماری و trade-off:** با CRDT تصمیم نهایی به ترتیب دریافت وابسته نیست. شناسه‌ها و سیاست tombstone در ادغام و snapshot باید حفظ شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** اجرای همه جایگشت‌های عملیات و بررسی همگرایی و بازاتصال.

[بازگشت به فهرست](#contents)

</div>

## 08 Video Streaming Platform

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/08-video-streaming/ADR.md)

**پلتفرم پردازش و پخش ویدئو** — پردازش غیرهم‌زمان و تحویل محتوا

### صورت مسئله

کاربران ویدئو را بارگذاری می‌کنند. سامانه باید فایل‌های بزرگ را اعتبارسنجی، به کیفیت‌های مختلف تبدیل و برای پخش تطبیقی منتشر کند. بینندگان ویدئو را از طریق CDN دریافت می‌کنند و تولیدکننده وضعیت پردازش را می‌بیند.

**نیازمندی‌های عملکردی**

- بارگذاری چندبخشی و ثبت Asset
- Transcoding چند کیفیت و ایجاد manifest
- انتشار ویدئوی آماده و مدیریت وضعیت پردازش
- پخش با URL محدودشده و گزارش خطا

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۱۰٬۰۰۰ بارگذاری در روز و ۱۰۰٬۰۰۰ بیننده هم‌زمان
- شکست تبدیل یک کیفیت با Retry بازیابی شود و ویدئو ناقص منتشر نشود

**مورد خواسته‌شده:** C1، C2، C3 برای `Transcode Worker`، Class Diagram برای `Transcode Engine`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Video Streaming Platform](images/08-video-streaming/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Video Creator | Person | بارگذاری ویدئو |
| Viewer | Person | تماشای ویدئو |
| Video Streaming Platform | Software System | پلتفرم پردازش و پخش ویدئو |
| CDN | External System | تحویل محتوا |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Video Creator | Video Streaming Platform | Uploads and tracks videos |
| 2 | Viewer | Video Streaming Platform | Streams published video |
| 3 | Video Streaming Platform | CDN | Publishes video content |

### C2 — Container

</div>

![C2 — Video Streaming Platform](images/08-video-streaming/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Video Web App | React SPA | رابط بارگذاری و پخش |
| Media API | Spring Boot | مدیریت Asset |
| Media Database | PostgreSQL | ذخیره وضعیت |
| Transcode Queue | Kafka Topics | صف تبدیل |
| Transcode Worker | Media Worker | تبدیل ویدئو |
| Media Object Store | S3-compatible | مخزن فایل |

**دلیل انتخاب معماری:** فایل اصلی در Object Store ذخیره می‌شود. Media API کارهای تبدیل را به صف می‌فرستد و Workerها کیفیت‌های مستقل تولید می‌کنند. نتیجه فقط پس از تکمیل کیفیت‌های لازم و ثبت manifest منتشر می‌شود؛ CDN فایل‌های immutable را کش می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Video Creator | Video Web App | Browser |
| 2 | Viewer | Video Web App | Browser |
| 3 | Video Web App | Media API | Asset operations / HTTPS |
| 4 | Media API | Media Database | SQL |
| 5 | Media API | Media Object Store | Upload / signed HTTPS |
| 6 | Media API | Transcode Queue | Enqueues durable jobs / Kafka |
| 7 | Transcode Worker | Transcode Queue | Consumes |
| 8 | Transcode Worker | Media Object Store | Read / write objects |
| 9 | Transcode Worker | Media Database | Updates renditions |
| 10 | Video Web App | CDN | Streams HLS / HTTPS |
| 11 | CDN | Media Object Store | Fetches origin / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Transcode Worker`.

</div>

![C3 — Video Streaming Platform](images/08-video-streaming/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Transcode Consumer | Kafka Client | مصرف کار |
| Transcode Coordinator | Java | هماهنگی تبدیل |
| Transcode Engine | FFmpeg Adapter | تولید کیفیت |
| Rendition Repository | Java | ثبت خروجی |
| Media Storage Adapter | S3 SDK | دسترسی فایل |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Transcode Consumer | Transcode Queue | Consumes |
| 2 | Transcode Consumer | Transcode Coordinator | Executes job |
| 3 | Transcode Coordinator | Transcode Engine | Encodes rendition |
| 4 | Transcode Coordinator | Rendition Repository | Records status |
| 5 | Transcode Coordinator | Media Storage Adapter | Reads source and writes output |
| 6 | Rendition Repository | Media Database | SQL |
| 7 | Media Storage Adapter | Media Object Store | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Transcode Engine`.

</div>

![C4 — Video Streaming Platform](images/08-video-streaming/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `TranscodeEngine` | class | اجرای تبدیل کیفیت |
| `EncoderAdapter` | interface | قرارداد مبدل |
| `RenditionJob` | class | کار تبدیل |
| `TranscodeResult` | class | خروجی و شواهد |

### طراحی دیتابیس — ERD

</div>

![ERD — Video Streaming Platform](images/08-video-streaming/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `MEDIA_ASSET` | فایل منبع |
| `RENDITION` | کیفیت تبدیل |
| `TRANSCODE_JOB` | کار تبدیل |
| `MANIFEST_VERSION` | نسخه پخش |

**قیدهای مهم داده:** جفت asset_id و profile در RENDITION یکتا است. نسخه manifest تنها پس از ثبت موفق خروجی‌های الزامی فعال می‌شود. Jobهای معلق به‌صورت پایدار ثبت می‌شوند؛ انتشار Kafka با Outbox یا بازیابی Job ثبت‌شده انجام می‌شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | Worker بر اساس backlog و ظرفیت GPU/CPU |
| Reliability | Job پایدار و Retry مستقل هر rendition |
| Performance | CDN، پخش HLS و فایل‌های chunk شده |
| Security | signed URLs و کنترل مالکیت Asset |
| Consistency | انتشار اتمیک نسخه manifest پس از آماده‌شدن خروجی‌ها |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** تبدیل کیفیت 1080p شکست می‌خورد ولی 720p آماده است.
- **تصمیم معماری و trade-off:** نسخه manifest فقط طبق سیاست کیفیت الزامی منتشر می‌شود؛ Retry مستقل کیفیت و عدم افشای نسخه ناقص ضروری است.
- **اعتبارسنجی پیش از بهره‌برداری:** تست قطع Worker، بارگذاری چندبخشی و تغییر manifest هم‌زمان با پخش.

[بازگشت به فهرست](#contents)

</div>

## 09 Enterprise Search and Indexing

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/09-search-index/ADR.md)

**سامانه جست‌وجو و نمایه‌سازی سازمانی** — مدل خواندن و سازگاری نهایی

### صورت مسئله

چند سامانه سازمانی اسناد و داده‌های قابل جست‌وجو دارند. سامانه مرکزی باید تغییرات منابع را بگیرد، داده‌ها را نرمال کند، ایندکس بسازد و جست‌وجو با فیلتر Tenant و مجوز ارائه دهد. ایندکس باید بدون قطعی قابل بازسازی باشد.

**نیازمندی‌های عملکردی**

- دریافت تغییر یا حذف سند از منابع
- پردازش و نرمال‌سازی محتوا و ACL
- جست‌وجوی متن و فیلتر با کنترل مجوز
- بازسازی ایندکس و انتقال alias به نسخه آماده

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۵۰ میلیون سند و p95 جست‌وجو زیر ۲۵۰ میلی‌ثانیه
- تأخیر نمایه‌سازی تغییر معمول زیر ۳۰ ثانیه؛ حذف مجوز حساس باید طبق سیاست سریع اعمال شود

**مورد خواسته‌شده:** C1، C2، C3 برای `Index Worker`، Class Diagram برای `Version Guard`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Enterprise Search and Indexing](images/09-search-index/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Source Systems | External System | ارسال تغییر سند |
| Search User | Person | جست‌وجوی مجاز |
| Enterprise Search and Indexing | Software System | سامانه جست‌وجو و نمایه‌سازی سازمانی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Source Systems | Enterprise Search and Indexing | Publishes document changes |
| 2 | Search User | Enterprise Search and Indexing | Searches authorized documents |

### C2 — Container

</div>

![C2 — Enterprise Search and Indexing](images/09-search-index/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Index Ingestion API | Spring Boot | دریافت تغییر |
| Index Event Queue | Kafka Topics | صف تغییرات |
| Index Worker | Java Worker | پردازش ایندکس |
| Search Index | OpenSearch | ایندکس جست‌وجو |
| Search Portal | React SPA | رابط جست‌وجو |
| Search API | Spring Boot | کنترل مجوز جست‌وجو |
| Index Metadata DB | PostgreSQL | متادیتای ایندکس |

**دلیل انتخاب معماری:** Source Connectors رویداد نسخه‌دار منتشر می‌کنند. Index Worker با کنترل version، upsert یا delete را روی ایندکس اعمال می‌کند. Query API فیلتر Tenant و ACL را اعمال می‌کند. ساخت ایندکس جدید با backfill و replay انجام شده و alias پس از کنترل آمادگی جابه‌جا می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Source Systems | Index Ingestion API | Changes / HTTPS |
| 2 | Index Ingestion API | Index Event Queue | Publishes / Kafka |
| 3 | Index Worker | Index Event Queue | Consumes |
| 4 | Index Worker | Search Index | Bulk upsert / HTTPS |
| 5 | Index Worker | Index Metadata DB | Records sync / SQL |
| 6 | Search User | Search Portal | Browser |
| 7 | Search Portal | Search API | Search / HTTPS |
| 8 | Search API | Search Index | Search with ACL / HTTPS |
| 9 | Search API | Index Metadata DB | Reads active index metadata |

### C3 — Component

Container انتخاب‌شده: `Index Worker`.

</div>

![C3 — Enterprise Search and Indexing](images/09-search-index/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Index Consumer | Kafka Client | مصرف تغییر |
| Indexing Coordinator | Java | هماهنگی نمایه‌سازی |
| Document Normalizer | Java | نرمال‌سازی سند |
| Version Guard | Java | کنترل نسخه |
| Index Adapter | OpenSearch Client | ثبت ایندکس |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Index Consumer | Index Event Queue | Consumes / Kafka |
| 2 | Index Consumer | Indexing Coordinator | Processes doc change |
| 3 | Indexing Coordinator | Document Normalizer | Builds index document |
| 4 | Indexing Coordinator | Version Guard | Checks version |
| 5 | Indexing Coordinator | Index Adapter | Applies upsert / delete |
| 6 | Index Adapter | Search Index | HTTPS |
| 7 | Index Adapter | Index Metadata DB | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Version Guard`.

</div>

![C4 — Enterprise Search and Indexing](images/09-search-index/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `VersionGuard` | class | تصمیم پذیرش تغییر |
| `DocumentEvent` | class | رویداد تغییر نسخه‌دار |
| `IndexState` | class | وضعیت ثبت‌شده |
| `IndexDecision` | class | پذیرش یا رد تغییر |

### طراحی دیتابیس — ERD

</div>

![ERD — Enterprise Search and Indexing](images/09-search-index/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `SOURCE_SYSTEM` | منبع داده |
| `DOCUMENT_MAPPING` | فراداده نسخه سند |
| `INDEX_BUILD` | ساخت نسخه ایندکس |
| `SOURCE_CHECKPOINT` | نقطه پیشرفت |

**قیدهای مهم داده:** جفت source_id و source_key یکتا است. سند حذف‌شده tombstone نسخه‌دار دارد تا رویداد دیررس آن را دوباره ایجاد نکند. متن اسناد در OpenSearch نگهداری می‌شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | version سند و جلوگیری از بازگشت وضعیت با رویداد قدیمی |
| Security | فیلتر ACL اجباری در Query API و کنترل نسخه حذف دسترسی |
| Scalability | شارد جست‌وجو و Worker مستقل |
| Availability | بازسازی blue/green index و تعویض alias اتمیک |
| Performance | cache پرس‌وجوی مجاز، pagination محدود و تنظیم index |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** رویداد حذف سند بعد از یک update قدیمی رسیده و سپس update دوباره تحویل می‌شود.
- **تصمیم معماری و trade-off:** tombstone نسخه‌دار از زنده شدن سند جلوگیری می‌کند. بازسازی ایندکس با replay و تعویض alias انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست رویداد خارج از ترتیب، بازسازی هنگام جست‌وجو و حذف مجوز.

[بازگشت به فهرست](#contents)

</div>

## 10 Change Data Capture Pipeline

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/10-cdc-pipeline/ADR.md)

**خط لوله تغییرات داده و CDC سازمانی** — پردازش جریان و تکامل Schema

### صورت مسئله

سازمان می‌خواهد پایگاه‌های داده عملیاتی چند سرویس را به مخزن تحلیلی منتقل کند. تغییرات ایجاد، ویرایش و حذف باید با حفظ ترتیب هر کلید و امکان replay به مقصد برسند. Schema منابع ممکن است تغییر کند.

**نیازمندی‌های عملکردی**

- دریافت اولیه snapshot و تغییرات CDC
- نرمال‌سازی و اعتبارسنجی Schema نسخه‌دار
- ثبت داده تحلیلی با upsert/delete
- مدیریت checkpoint، replay و dead-letter

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۱۰۰٬۰۰۰ رویداد CDC در ثانیه و تأخیر p95 کمتر از یک دقیقه
- وقفه مقصد یا تغییر ناسازگار Schema باعث گم‌شدن رویداد نشود

**مورد خواسته‌شده:** C1، C2، C3 برای `Change Processor`، Class Diagram برای `Schema Validator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Change Data Capture Pipeline](images/10-cdc-pipeline/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Operational Databases | External System | منابع عملیاتی |
| Data Engineer | Person | مدیریت خط لوله |
| Change Data Capture Pipeline | Software System | خط لوله تغییرات داده و CDC سازمانی |
| Analytics Warehouse | External System | مخزن تحلیلی مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Operational Databases | Change Data Capture Pipeline | Supplies database changes |
| 2 | Data Engineer | Change Data Capture Pipeline | Configures and monitors |
| 3 | Change Data Capture Pipeline | Analytics Warehouse | Writes transformed records |

### C2 — Container

</div>

![C2 — Change Data Capture Pipeline](images/10-cdc-pipeline/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| CDC Connector | Debezium-compatible | دریافت تغییر منبع |
| CDC Topics | Kafka | جریان تغییرات |
| Change Processor | Stream Worker | پردازش جریان |
| Schema Registry | Schema API / PostgreSQL | مدیریت Schema |
| Pipeline Console | React SPA | رابط مدیریت |
| Pipeline API | Spring Boot | مدیریت پیشرفت |
| Pipeline Database | PostgreSQL | متادیتای خط لوله |

**دلیل انتخاب معماری:** Connector تغییرات منبع را با offset پایدار می‌گیرد و در Kafka با کلید رکورد منتشر می‌کند. پردازشگر قبل از ذخیره مقصد نسخه Schema را کنترل می‌کند. مقصد از کلید و نسخه/offset برای عملیات idempotent استفاده می‌کند. checkpoint پس از اعمال موفق داده جلو می‌رود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | CDC Connector | Operational Databases | Reads snapshot / log protocol |
| 2 | CDC Connector | CDC Topics | Publishes changes / Kafka |
| 3 | Change Processor | CDC Topics | Consumes |
| 4 | Change Processor | Schema Registry | Reads schema / HTTPS |
| 5 | Change Processor | Analytics Warehouse | Upserts / SQL or API |
| 6 | Change Processor | Pipeline Database | Records checkpoint / SQL |
| 7 | Data Engineer | Pipeline Console | Browser |
| 8 | Pipeline Console | Pipeline API | Configures / HTTPS |
| 9 | Pipeline API | Pipeline Database | SQL |

### C3 — Component

Container انتخاب‌شده: `Change Processor`.

</div>

![C3 — Change Data Capture Pipeline](images/10-cdc-pipeline/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| CDC Consumer | Kafka Client | مصرف تغییر |
| Change Coordinator | Java | هماهنگی پردازش |
| Schema Validator | Java | کنترل Schema |
| Target Writer | SQL Adapter | ثبت مقصد |
| Checkpoint Manager | Java | ثبت نقطه پیشرفت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | CDC Consumer | CDC Topics | Consumes |
| 2 | CDC Consumer | Change Coordinator | Handles change |
| 3 | Change Coordinator | Schema Validator | Checks schema |
| 4 | Schema Validator | Schema Registry | Loads version / HTTPS |
| 5 | Change Coordinator | Target Writer | Applies insert / update / delete |
| 6 | Target Writer | Analytics Warehouse | SQL / target API |
| 7 | Change Coordinator | Checkpoint Manager | Commits successful offset |
| 8 | Checkpoint Manager | Pipeline Database | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Schema Validator`.

</div>

![C4 — Change Data Capture Pipeline](images/10-cdc-pipeline/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SchemaValidator` | class | اعتبارسنجی رویداد |
| `SchemaReader` | interface | دسترسی به Schema |
| `ChangeEvent` | class | رویداد تغییر |
| `ValidationResult` | class | نتیجه اعتبارسنجی |

### طراحی دیتابیس — ERD

</div>

![ERD — Change Data Capture Pipeline](images/10-cdc-pipeline/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `PIPELINE` | تعریف مسیر داده |
| `SCHEMA_VERSION` | نسخه Schema |
| `PARTITION_CHECKPOINT` | نقطه پیشرفت |
| `QUARANTINED_EVENT` | رویداد ناسازگار |

**قیدهای مهم داده:** جفت pipeline_id و partition_no یکتا است و offset فقط پس از موفقیت مقصد پیش می‌رود. Schema Registry می‌تواند الگوی داده جداگانه داشته باشد.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | نگهداری offset و replay از صف پایدار |
| Consistency | ترتیب هر کلید، upsert نسخه‌دار و tombstone حذف |
| Schema evolution | نسخه Schema و قرنطینه تغییر ناسازگار |
| Scalability | پارتیشن‌بندی Kafka و افزایش پردازشگر |
| Observability | میزان lag، خطای Schema و نرخ replay |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** Schema منبع ناسازگار تغییر کرده و مقصد قطع است.
- **تصمیم معماری و trade-off:** رویداد ناسازگار قرنطینه و offset بر اساس سیاست ثبت می‌شود. مقصد باید idempotent باشد تا replay بعد از بازیابی مجاز شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست schema evolution، قطع مقصد و replay از checkpoint.

[بازگشت به فهرست](#contents)

</div>

## 11 Smart Meter Telemetry and Billing

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/11-smart-meter/ADR.md)

**سامانه اندازه‌گیری هوشمند مصرف و صورتحساب** — IoT و پردازش داده حجیم

### صورت مسئله

یک شرکت خدمات انرژی میلیون‌ها کنتور هوشمند دارد که مقادیر تجمعی مصرف را ارسال می‌کنند. سیستم باید مصرف بازه‌ای را محاسبه کند، داده دیررس را اصلاح کند، قرائت غیرعادی را علامت‌گذاری کند و بر اساس تعرفه نسخه‌دار صورتحساب تولید کند.

**نیازمندی‌های عملکردی**

- دریافت قرائت با شناسه دستگاه و sequence
- محاسبه مصرف از اختلاف قرائت‌های معتبر
- مدیریت داده دیررس، تکراری و reset کنتور
- تولید صورتحساب و نگهداری شواهد محاسبه

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۵ میلیون کنتور با ارسال هر ۱۵ دقیقه و پردازش موج ورودی دوره‌ای
- صورتحساب قابل بازتولید با نسخه تعرفه و مجموعه قرائت‌های معتبر باشد

**مورد خواسته‌شده:** C1، C2، C3 برای `Reading Processor`، Class Diagram برای `Interval Calculator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Smart Meter Telemetry and Billing](images/11-smart-meter/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Smart Meters | External System | ارسال قرائت |
| Energy Subscriber | Person | بررسی مصرف و قبض |
| Billing Operator | Person | مدیریت تعرفه |
| Smart Meter Telemetry and Billing | Software System | سامانه اندازه‌گیری هوشمند مصرف و صورتحساب |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Smart Meters | Smart Meter Telemetry and Billing | Sends readings |
| 2 | Energy Subscriber | Smart Meter Telemetry and Billing | Views bills |
| 3 | Billing Operator | Smart Meter Telemetry and Billing | Manages tariffs |

### C2 — Container

</div>

![C2 — Smart Meter Telemetry and Billing](images/11-smart-meter/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Meter Ingestion API | Spring Boot | دریافت قرائت |
| Reading Topics | Kafka | جریان قرائت |
| Reading Processor | Stream Worker | محاسبه مصرف بازه‌ای |
| Meter Data Store | Distributed SQL | مخزن مصرف و تعرفه |
| Billing Portal | React SPA | رابط قبض و تعرفه |
| Billing API | Spring Boot | مدیریت قبض |
| Billing Worker | Java Batch | تولید صورتحساب |

**دلیل انتخاب معماری:** Telemetry API قرائت‌ها را به جریان پایدار منتشر می‌کند. Reading Processor بر اساس device_id و زمان رویداد داده را نرمال می‌کند و بازه‌های اصلاحی می‌سازد. Billing Worker دوره صورتحساب را با snapshot مصرف و نسخه تعرفه پردازش می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Smart Meters | Meter Ingestion API | Telemetry / HTTPS |
| 2 | Meter Ingestion API | Reading Topics | Publishes / Kafka |
| 3 | Reading Processor | Reading Topics | Consumes |
| 4 | Reading Processor | Meter Data Store | Writes readings and intervals / SQL |
| 5 | Energy Subscriber | Billing Portal | Browser |
| 6 | Billing Operator | Billing Portal | Browser |
| 7 | Billing Portal | Billing API | Bills and tariffs / HTTPS |
| 8 | Billing API | Meter Data Store | SQL |
| 9 | Billing Worker | Meter Data Store | Claims periods and produces invoices / SQL |

### C3 — Component

Container انتخاب‌شده: `Reading Processor`.

</div>

![C3 — Smart Meter Telemetry and Billing](images/11-smart-meter/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Reading Consumer | Kafka Client | مصرف قرائت |
| Reading Coordinator | Java | هماهنگی محاسبه |
| Reading Validator | Java | کنترل ترتیب و reset |
| Interval Calculator | Java | محاسبه مصرف |
| Reading Repository | Java | ثبت قرائت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Reading Consumer | Reading Topics | Consumes |
| 2 | Reading Consumer | Reading Coordinator | Processes reading |
| 3 | Reading Coordinator | Reading Validator | Checks validity |
| 4 | Reading Coordinator | Reading Repository | Loads previous readings |
| 5 | Reading Coordinator | Interval Calculator | Calculates delta |
| 6 | Reading Coordinator | Reading Repository | Persists versioned result |
| 7 | Reading Repository | Meter Data Store | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Interval Calculator`.

</div>

![C4 — Smart Meter Telemetry and Billing](images/11-smart-meter/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IntervalCalculator` | class | محاسبه اختلاف قرائت |
| `Reading` | class | قرائت معتبر |
| `ResetPolicy` | interface | سیاست اصلاح reset |
| `Consumption` | class | مصرف بازه |

### طراحی دیتابیس — ERD

</div>

![ERD — Smart Meter Telemetry and Billing](images/11-smart-meter/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `METER` | کنتور |
| `METER_READING` | قرائت |
| `CONSUMPTION_INTERVAL` | مصرف بازه نسخه‌دار |
| `TARIFF_VERSION` | نسخه تعرفه |
| `BILLING_INVOICE` | صورتحساب |

**قیدهای مهم داده:** جفت meter_id و sequence یکتا است. مصرف دیررس با revision جدید اصلاح می‌شود و قبض با شناسه منطقی meter/period/revision یکتا است.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | پارتیشن device_id و افزایش Processor مستقل |
| Consistency | کنترل sequence و اصلاح بازه دیررس با نسخه محاسبه |
| Auditability | ثبت ورودی، نسخه تعرفه و خطوط محاسبه |
| Reliability | صف پایدار، replay و صورتحساب idempotent |
| Security | احراز هویت دستگاه و کنترل دسترسی مشترک |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** قرائت دیررس بعد از صدور قبض می‌رسد.
- **تصمیم معماری و trade-off:** مصرف و قبض با revision جدید اصلاح می‌شوند؛ قبض قبلی و نسخه تعرفه برای حسابرسی حفظ می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** رویدادهای تکراری و دیررس، reset کنتور و کنترل بازتولید قبض.

[بازگشت به فهرست](#contents)

</div>

## 12 Real Time Ride Dispatch

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/12-ride-dispatch/ADR.md)

**سامانه تخصیص لحظه‌ای سفر و راننده** — پردازش مکانی و هم‌زمانی

### صورت مسئله

مسافر درخواست سفر می‌دهد و سیستم باید راننده نزدیک را مطابق منطقه، وضعیت و ظرفیت انتخاب کند. رانندگان موقعیت زنده ارسال می‌کنند و پیشنهاد سفر را می‌پذیرند یا رد می‌کنند. هیچ راننده‌ای نباید هم‌زمان به دو سفر تخصیص یابد.

**نیازمندی‌های عملکردی**

- دریافت درخواست سفر و موقعیت رانندگان
- جست‌وجوی مکانی راننده‌های در دسترس
- ارسال پیشنهاد با زمان انقضا
- تأیید تخصیص اتمیک و نمایش وضعیت سفر

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۱۰۰٬۰۰۰ راننده متصل و ۲٬۰۰۰ درخواست سفر در ثانیه
- پیشنهاد اولیه p95 کمتر از یک ثانیه و جلوگیری از تخصیص دوگانه

**مورد خواسته‌شده:** C1، C2، C3 برای `Matching Worker`، Class Diagram برای `Candidate Ranker`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Real Time Ride Dispatch](images/12-ride-dispatch/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Rider | Person | درخواست سفر |
| Driver | Person | موقعیت و پذیرش پیشنهاد |
| Real Time Ride Dispatch | Software System | سامانه تخصیص لحظه‌ای سفر و راننده |
| Routing Provider | External System | برآورد زمان مسیر |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Rider | Real Time Ride Dispatch | Requests rides |
| 2 | Driver | Real Time Ride Dispatch | Sends GPS and accepts offers |
| 3 | Real Time Ride Dispatch | Routing Provider | Estimates ETA |

### C2 — Container

</div>

![C2 — Real Time Ride Dispatch](images/12-ride-dispatch/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Rider and Driver App | Mobile App | رابط سفر و راننده |
| Ride API | Spring Boot | مدیریت سفر |
| Dispatch Database | PostgreSQL | ذخیره سفر |
| Location API | Spring Boot | مدیریت موقعیت زنده |
| Geo Store | Redis GEO | مخزن مکانی |
| Matching Worker | Java Worker | تخصیص راننده |

**دلیل انتخاب معماری:** موقعیت زنده در مخزن مکانی Redis نگهداری می‌شود و داده سفر در دیتابیس رابطه‌ای پایدار ثبت می‌شود. Matching Worker رانندگان نزدیک را رتبه‌بندی و پیشنهاد را با شناسه یکتا ثبت می‌کند. پذیرش راننده فقط از طریق update شرطی وضعیت سفر و راننده معتبر می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Rider | Rider and Driver App | Uses app |
| 2 | Driver | Rider and Driver App | Uses app |
| 3 | Rider and Driver App | Ride API | Ride operations / HTTPS |
| 4 | Rider and Driver App | Location API | GPS / HTTPS |
| 5 | Ride API | Dispatch Database | Trip and acceptance / SQL |
| 6 | Location API | Geo Store | Updates location / RESP |
| 7 | Matching Worker | Geo Store | Finds nearby candidates |
| 8 | Matching Worker | Dispatch Database | Claims trip and writes offer / SQL |
| 9 | Matching Worker | Routing Provider | ETA / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Matching Worker`.

</div>

![C3 — Real Time Ride Dispatch](images/12-ride-dispatch/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Pending Ride Poller | Java | دریافت سفر آماده |
| Matching Coordinator | Java | هماهنگی تطبیق |
| Candidate Finder | Java | جست‌وجوی نامزد |
| Candidate Ranker | Java | رتبه‌بندی راننده |
| Offer Repository | Java | ثبت پیشنهاد موقت |
| ETA Adapter | HTTP Client | برآورد زمان |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Pending Ride Poller | Matching Coordinator | Starts match |
| 2 | Matching Coordinator | Candidate Finder | Finds candidates |
| 3 | Candidate Finder | Geo Store | Geo query |
| 4 | Matching Coordinator | ETA Adapter | Gets ETA |
| 5 | ETA Adapter | Routing Provider | HTTPS |
| 6 | Matching Coordinator | Candidate Ranker | Ranks candidates |
| 7 | Matching Coordinator | Offer Repository | Stores offer |
| 8 | Offer Repository | Dispatch Database | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Candidate Ranker`.

</div>

![C4 — Real Time Ride Dispatch](images/12-ride-dispatch/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CandidateRanker` | class | مرتب‌سازی نامزدها |
| `RankingRule` | interface | قرارداد امتیازدهی |
| `EtaRule` | class | امتیاز زمان رسیدن |
| `Candidate` | class | اطلاعات راننده نامزد |

### طراحی دیتابیس — ERD

</div>

![ERD — Real Time Ride Dispatch](images/12-ride-dispatch/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `RIDE_REQUEST` | درخواست سفر |
| `DRIVER` | وضعیت راننده |
| `RIDE_OFFER` | پیشنهاد سفر |
| `ASSIGNMENT` | تخصیص قطعی |

**قیدهای مهم داده:** برای هر سفر و هر راننده صرفاً یک تخصیص فعال مجاز است. پذیرش offer منقضی یا راننده غیرآزاد در تراکنش رد می‌شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Performance | جست‌وجوی مکانی محدود به منطقه و cache موقعیت |
| Consistency | تخصیص اتمیک راننده و سفر و بررسی انقضای offer |
| Scalability | تقسیم کار بر اساس شهر یا منطقه |
| Reliability | Outbox یا صف پایدار و بازیابی پیشنهاد منقضی |
| Security | اعتبارسنجی هویت راننده و مسافر و محدودیت داده مکانی |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** دو مسافر هم‌زمان یک راننده را انتخاب کرده‌اند.
- **تصمیم معماری و trade-off:** نمای مکان فقط برای انتخاب نامزد است؛ تخصیص نهایی با شرط یکتا و تراکنش روی وضعیت authoritative انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** رقابت پذیرش offer، انقضای هم‌زمان و قطع موقعیت زنده.

[بازگشت به فهرست](#contents)

</div>

## 13 Payment Orchestration Platform

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/13-payment-orchestration/ADR.md)

**سامانه هماهنگ‌سازی پرداخت چنددرگاهی** — طراحی تراکنش بین سیستم‌ها

### صورت مسئله

یک کسب‌وکار تراکنش‌های پرداخت را از طریق چند PSP اجرا می‌کند. سامانه باید با توجه به سلامت، هزینه و سیاست پذیرش درگاه مناسب را انتخاب کند. تایم‌اوت درگاه ممکن است نتیجه پرداخت را نامشخص کند و نباید باعث برداشت دوباره شود.

**نیازمندی‌های عملکردی**

- ایجاد Payment Intent با کلید یکتا
- انتخاب PSP و شروع پرداخت
- اعتبارسنجی callback و استعلام نتیجه نامشخص
- مدیریت Refund و ثبت تاریخچه اقدام‌ها

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۸٬۰۰۰ درخواست پرداخت در ثانیه با p95 پردازش داخلی کمتر از ۱۰۰ میلی‌ثانیه
- در وضعیت UNKNOWN تا تعیین نتیجه، تغییر درگاه یا آغاز پرداخت تازه بدون بررسی مجاز نیست

**مورد خواسته‌شده:** C1، C2، C3 برای `Payment API`، Class Diagram برای `Payment State Policy`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Payment Orchestration Platform](images/13-payment-orchestration/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Merchant System | External System | ثبت پرداخت |
| Payment Operator | Person | بررسی وضعیت |
| Payment Orchestration Platform | Software System | سامانه هماهنگ‌سازی پرداخت چنددرگاهی |
| PSP A | External System | درگاه اول |
| PSP B | External System | درگاه دوم |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Merchant System | Payment Orchestration Platform | Creates and queries payments |
| 2 | Payment Operator | Payment Orchestration Platform | Reviews and resolves payments |
| 3 | Payment Orchestration Platform | PSP A | Initiates verifies refunds |
| 4 | Payment Orchestration Platform | PSP B | Initiates verifies refunds |

### C2 — Container

</div>

![C2 — Payment Orchestration Platform](images/13-payment-orchestration/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Payment Console | React SPA | رابط اپراتور |
| Payment API | Spring Boot | مدیریت پرداخت |
| Payment Database | Distributed SQL | مخزن پرداخت |
| Recovery Worker | Java Worker | بازیابی پرداخت نامشخص |
| Provider Health Cache | Redis | وضعیت سلامت درگاه |

**دلیل انتخاب معماری:** Payment API چرخه وضعیت Intent را ثبت می‌کند و Routing Policy مقصد را انتخاب می‌کند. Payment Adapter درخواست را با شناسه پایدار می‌فرستد. در timeout، Intent وارد UNKNOWN شده و Reconciliation Worker از PSP نتیجه استعلام می‌کند. Refund شناسه یکتای مستقل دارد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Merchant System | Payment API | Create / query / HTTPS |
| 2 | Payment Operator | Payment Console | Browser |
| 3 | Payment Console | Payment API | Monitor / HTTPS |
| 4 | Payment API | Payment Database | State transitions / SQL |
| 5 | Payment API | Provider Health Cache | Reads health and records outcomes / RESP |
| 6 | Payment API | PSP A | Payment operations / HTTPS |
| 7 | Payment API | PSP B | Payment operations / HTTPS |
| 8 | PSP A | Payment API | Verified callback |
| 9 | PSP B | Payment API | Verified callback |
| 10 | Recovery Worker | Payment Database | Claims unknown attempts / SQL |
| 11 | Recovery Worker | PSP A | Queries result |
| 12 | Recovery Worker | PSP B | Queries result |

### C3 — Component

Container انتخاب‌شده: `Payment API`.

</div>

![C3 — Payment Orchestration Platform](images/13-payment-orchestration/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Payment Controller | Spring MVC | دریافت درخواست |
| Payment Service | Java | هماهنگی وضعیت |
| Provider Routing Policy | Java | انتخاب درگاه |
| Payment State Policy | Java | کنترل چرخه وضعیت |
| Payment Repository | Java | ثبت پرداخت |
| PSP Adapters | HTTP Client | ارتباط درگاه |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Merchant System | Payment Controller | HTTPS |
| 2 | PSP A | Payment Controller | Callback |
| 3 | PSP B | Payment Controller | Callback |
| 4 | Payment Controller | Payment Service | Payment operation |
| 5 | Payment Service | Provider Routing Policy | Selects provider / records outcome |
| 6 | Provider Routing Policy | Provider Health Cache | Reads and updates health |
| 7 | Payment Service | Payment State Policy | Checks transition |
| 8 | Payment Service | Payment Repository | Commits intent/attempt |
| 9 | Payment Service | PSP Adapters | Executes operation |
| 10 | Payment Repository | Payment Database | SQL |
| 11 | PSP Adapters | PSP A | HTTPS |
| 12 | PSP Adapters | PSP B | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Payment State Policy`.

</div>

![C4 — Payment Orchestration Platform](images/13-payment-orchestration/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PaymentStatePolicy` | class | کنترل گذارهای پرداخت |
| `PaymentState` | enum | وضعیت‌های مجاز |
| `PaymentEvent` | class | رخداد پرداخت |
| `TransitionDecision` | class | نتیجه گذار |

### طراحی دیتابیس — ERD

</div>

![ERD — Payment Orchestration Platform](images/13-payment-orchestration/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `PAYMENT_INTENT` | پرداخت منطقی |
| `PAYMENT_ATTEMPT` | تلاش پرداخت |
| `PAYMENT_CALLBACK` | رویداد دریافتی |
| `REFUND` | درخواست بازپرداخت |

**قیدهای مهم داده:** جفت merchant_id و idempotency_key یکتا است. operation_id و شناسه معتبر callback یکتا هستند. مجموع Refundهای موفق از مبلغ پرداخت بیش‌تر نمی‌شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Idempotency | کلید منطقی Intent و operation_id پایدار برای PSP |
| Consistency | گذارهای شرطی وضعیت و عدم retry مبهم روی PSP دیگر |
| Reliability | ثبت تلاش، استعلام UNKNOWN و retry قابل کنترل |
| Security | اعتبارسنجی امضای callback، TLS و عدم ذخیره PAN |
| Availability | انتخاب درگاه سالم برای Intentهای جدید و circuit breaker |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** درگاه پس از برداشت وجه، پاسخ timeout داده است.
- **تصمیم معماری و trade-off:** Intent در UNKNOWN قرار می‌گیرد و به درگاه دیگر فرستاده نمی‌شود؛ استعلام و callback نتیجه را مشخص می‌کنند.
- **اعتبارسنجی پیش از بهره‌برداری:** تست callback تکراری، timeout پس از برداشت و refund هم‌زمان.

[بازگشت به فهرست](#contents)

</div>

## 14 Merchant Settlement and Payout

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/14-settlement-payout/ADR.md)

**سامانه تسویه و واریز پذیرندگان** — پردازش دسته‌ای مالی و حسابرسی

### صورت مسئله

یک شبکه پرداخت باید پرداخت‌های نهایی را بر اساس پذیرنده، کارمزد و دوره زمانی تجمیع کند و مبلغ خالص قابل واریز را برای بانک تسویه ارسال کند. مغایرت یا شکست دسته واریز باید قابل بررسی و اجرای مجدد باشد.

**نیازمندی‌های عملکردی**

- دریافت پرداخت‌های نهایی و محاسبه مطالبات پذیرنده
- اعمال کارمزد و تعدیلات نسخه‌دار
- ساخت Settlement Batch و دستورهای واریز
- ثبت نتیجه بانک و پیگیری موارد نامشخص

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۲۰ میلیون رکورد پرداخت روزانه و مهلت ساخت Batch برابر ۲ ساعت
- هر پرداخت نهایی فقط یک بار در یک دوره منطقی تسویه لحاظ شود

**مورد خواسته‌شده:** C1، C2، C3 برای `Settlement Worker`، Class Diagram برای `Net Amount Calculator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Merchant Settlement and Payout](images/14-settlement-payout/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Payment Processing System | External System | ارسال پرداخت نهایی |
| Settlement Operator | Person | بررسی دوره تسویه |
| Merchant Settlement and Payout | Software System | سامانه تسویه و واریز پذیرندگان |
| Settlement Bank | External System | انجام واریز |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Payment Processing System | Merchant Settlement and Payout | Supplies finalized transactions |
| 2 | Settlement Operator | Merchant Settlement and Payout | Reviews settlement batches |
| 3 | Merchant Settlement and Payout | Settlement Bank | Submits and queries payouts |

### C2 — Container

</div>

![C2 — Merchant Settlement and Payout](images/14-settlement-payout/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Settlement Import API | Spring Boot | دریافت داده |
| Settlement Database | PostgreSQL | ذخیره تسویه |
| Settlement Worker | Java Batch | محاسبه تسویه |
| Settlement Console | React SPA | رابط بررسی |
| Settlement Management API | Spring Boot | مدیریت Batch |
| Payout Worker | Java Worker | ارسال واریز |

**دلیل انتخاب معماری:** داده پرداخت نهایی وارد مخزن تسویه می‌شود. Settlement Worker بر اساس دوره و پذیرنده مجموع را محاسبه می‌کند و Batch و اقلام آن را به‌صورت اتمیک نهایی می‌کند. Payout Worker فقط دستورهای ثبت‌شده را با کلید یکتا ارسال می‌کند و نتیجه نامشخص استعلام می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Payment Processing System | Settlement Import API | Payments / HTTPS |
| 2 | Settlement Import API | Settlement Database | Imports / SQL |
| 3 | Settlement Worker | Settlement Database | Reads payments and persists batch |
| 4 | Settlement Operator | Settlement Console | Browser |
| 5 | Settlement Console | Settlement Management API | Approves / HTTPS |
| 6 | Settlement Management API | Settlement Database | Changes batch state / SQL |
| 7 | Payout Worker | Settlement Database | Claims approved payouts |
| 8 | Payout Worker | Settlement Bank | Submit/query / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Settlement Worker`.

</div>

![C3 — Merchant Settlement and Payout](images/14-settlement-payout/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Period Poller | Java | برداشت دوره |
| Settlement Coordinator | Java | هماهنگی تسویه |
| Fee Calculator | Java | محاسبه کارمزد |
| Net Amount Calculator | Java | محاسبه خالص واریز |
| Settlement Repository | Java | ثبت اقلام |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Period Poller | Settlement Coordinator | Starts due period |
| 2 | Settlement Coordinator | Settlement Repository | Loads eligible payments |
| 3 | Settlement Coordinator | Fee Calculator | Calculates fees |
| 4 | Settlement Coordinator | Net Amount Calculator | Totals net amount |
| 5 | Settlement Coordinator | Settlement Repository | Commits batch and items |
| 6 | Settlement Repository | Settlement Database | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Net Amount Calculator`.

</div>

![C4 — Merchant Settlement and Payout](images/14-settlement-payout/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `NetAmountCalculator` | class | تجمیع مبالغ |
| `SettlementItem` | class | قلم محاسبه |
| `RoundingPolicy` | interface | سیاست گرد کردن |
| `NetAmount` | class | نتیجه تسویه |

### طراحی دیتابیس — ERD

</div>

![ERD — Merchant Settlement and Payout](images/14-settlement-payout/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `FINAL_PAYMENT` | ورودی نهایی |
| `FEE_VERSION` | نسخه کارمزد |
| `SETTLEMENT_BATCH` | دسته تسویه |
| `SETTLEMENT_ITEM` | ردیف تسویه |
| `PAYOUT_ORDER` | دستور واریز |

**قیدهای مهم داده:** payment_id در SETTLEMENT_ITEM یکتا و ترکیب merchant، period و ارز در Batch بر اساس فرض مسئله یکتا است. payout_id در ارسال و استعلام پایدار می‌ماند.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | قید یکتای تخصیص پرداخت و تراز مبلغ خالص |
| Idempotency | شناسه Batch و دستور واریز در تمام تلاش‌ها ثابت |
| Auditability | ثبت نسخه کارمزد، اقلام و نتیجه هر واریز |
| Scalability | تقسیم دوره بر اساس پذیرنده و پردازش دسته‌ای |
| Reliability | استعلام وضعیت و عدم تکرار کورکورانه دستور مالی |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** بانک دستور واریز را پذیرفته ولی پاسخ شبکه گم شده است.
- **تصمیم معماری و trade-off:** دستور مالی با مرجع ثابت استعلام می‌شود؛ ارسال تازه بدون روشن شدن وضعیت مجاز نیست.
- **اعتبارسنجی پیش از بهره‌برداری:** تست batch تکراری، اختلاف مجموع کارمزد و وضعیت نامشخص بانک.

[بازگشت به فهرست](#contents)

</div>

## 15 Bank Loan Origination Workflow

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/15-loan-origination/ADR.md)

**سامانه تشکیل پرونده و ارزیابی وام بانکی** — گردش کار و تصمیم‌گیری نسخه‌دار

### صورت مسئله

بانک قصد دارد درخواست تسهیلات را دریافت، مدارک را بررسی، استعلام اعتباری را از سامانه بیرونی دریافت و بر اساس سیاست‌های نسخه‌دار تصمیم اولیه را تعیین کند. پرونده‌های خاص توسط کارشناس بررسی می‌شوند و نتیجه تأییدشده برای سامانه تسهیلات بانک ارسال می‌شود.

**نیازمندی‌های عملکردی**

- ثبت درخواست و بارگذاری مدارک
- استعلام اعتباری و ارزیابی سیاست
- مدیریت پرونده، بررسی انسانی و دلایل تصمیم
- ارسال درخواست تأیید نهایی به سامانه تسهیلات

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۱۰۰٬۰۰۰ درخواست در روز و تحمل قطعی سرویس استعلام
- تصمیم هر پرونده باید با نسخه سیاست و داده استعلام قابل توضیح باشد

**مورد خواسته‌شده:** C1، C2، C3 برای `Assessment Worker`، Class Diagram برای `Credit Policy Engine`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Bank Loan Origination Workflow](images/15-loan-origination/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Loan Applicant | Person | درخواست تسهیلات |
| Credit Analyst | Person | بررسی پرونده |
| Bank Loan Origination Workflow | Software System | سامانه تشکیل پرونده و ارزیابی وام بانکی |
| Credit Bureau | External System | استعلام اعتباری |
| Loan Core System | External System | ثبت وام تأییدشده |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Loan Applicant | Bank Loan Origination Workflow | Submits loan request |
| 2 | Credit Analyst | Bank Loan Origination Workflow | Reviews applications |
| 3 | Bank Loan Origination Workflow | Credit Bureau | Requests credit assessment |
| 4 | Bank Loan Origination Workflow | Loan Core System | Registers approved loan |

### C2 — Container

</div>

![C2 — Bank Loan Origination Workflow](images/15-loan-origination/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Loan Portal | React SPA | رابط درخواست |
| Loan Workflow API | Spring Boot | مدیریت پرونده |
| Loan Case Database | PostgreSQL | مخزن پرونده |
| Document Store | S3-compatible | مخزن مدارک |
| Assessment Worker | Java Worker | ارزیابی و استعلام |

**دلیل انتخاب معماری:** API پرونده مدارک و وضعیت را ثبت می‌کند. Workflow Worker فعالیت استعلام و ارزیابی را به‌صورت قابل بازیابی پیش می‌برد. نتیجه بیرونی snapshot و شناسه مرجع دارد. تصمیم اولیه نسخه‌دار ثبت می‌شود و پرونده نیازمند بررسی با قاعده گردش کار به کارشناس ارجاع می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Loan Applicant | Loan Portal | Browser |
| 2 | Credit Analyst | Loan Portal | Browser |
| 3 | Loan Portal | Loan Workflow API | Apply / review / HTTPS |
| 4 | Loan Workflow API | Loan Case Database | Case and task / SQL |
| 5 | Loan Workflow API | Document Store | Upload document / HTTPS |
| 6 | Assessment Worker | Loan Case Database | Claims tasks and writes assessment |
| 7 | Assessment Worker | Credit Bureau | Credit check / HTTPS |
| 8 | Assessment Worker | Loan Core System | Approved loan registration / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Assessment Worker`.

</div>

![C3 — Bank Loan Origination Workflow](images/15-loan-origination/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Workflow Poller | Java | برداشت فعالیت |
| Assessment Coordinator | Java | هماهنگی ارزیابی |
| Credit Bureau Adapter | HTTP Client | استعلام اعتبار |
| Credit Policy Engine | Java | ارزیابی سیاست |
| Assessment Repository | Java | ثبت شواهد |
| Loan Core Adapter | HTTP Client | ثبت پرونده تأییدشده |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Workflow Poller | Assessment Coordinator | Starts task |
| 2 | Assessment Coordinator | Credit Bureau Adapter | Queries credit |
| 3 | Credit Bureau Adapter | Credit Bureau | HTTPS |
| 4 | Assessment Coordinator | Credit Policy Engine | Evaluates policy |
| 5 | Assessment Coordinator | Assessment Repository | Persists evidence |
| 6 | Assessment Repository | Loan Case Database | SQL |
| 7 | Assessment Coordinator | Loan Core Adapter | Registers after approval |
| 8 | Loan Core Adapter | Loan Core System | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Credit Policy Engine`.

</div>

![C4 — Bank Loan Origination Workflow](images/15-loan-origination/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CreditPolicyEngine` | class | ارزیابی سیاست |
| `CreditRule` | interface | قرارداد قانون |
| `CreditProfile` | class | داده مورد استفاده |
| `Assessment` | class | نتیجه قابل توضیح |

### طراحی دیتابیس — ERD

</div>

![ERD — Bank Loan Origination Workflow](images/15-loan-origination/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `LOAN_APPLICATION` | درخواست تسهیلات |
| `APPLICATION_DOCUMENT` | مدارک |
| `CREDIT_POLICY_VERSION` | نسخه معیار تصمیم |
| `ASSESSMENT` | ارزیابی ثبت‌شده |
| `CASE_REVIEW` | بررسی انسانی |

**قیدهای مهم داده:** مدارک با کلید امن در مخزن فایل ذخیره می‌شوند. ارزیابی نسخه سیاست و مرجع استعلام را ثبت می‌کند. ثبت وام تأییدشده با application_id پایدار است.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | کارهای workflow پایدار، Retry با timeout و ثبت خطای استعلام |
| Security | مالکیت مدارک، دسترسی کارشناس و رمزنگاری داده حساس |
| Auditability | نسخه سیاست، داده ارزیابی و تاریخچه تصمیم |
| Consistency | گذار شرطی پرونده و ارسال تنها پس از تأیید نهایی |
| Scalability | Worker قابل افزایش و جداسازی بارگذاری فایل |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** سرویس استعلام اعتباری چند ساعت دردسترس نیست.
- **تصمیم معماری و trade-off:** پرونده در وضعیت انتظار استعلام پایدار می‌ماند؛ تصمیم نهایی بر اساس داده نامعتبر گرفته نمی‌شود. Retry یا بررسی انسانی طبق سیاست انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست قطع سرویس استعلام، تغییر سیاست وسط پرونده و ارسال تکراری ثبت وام.

[بازگشت به فهرست](#contents)

</div>

## 16 Anti Money Laundering Monitoring

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/16-aml-monitoring/ADR.md)

**سامانه پایش تراکنش و کشف الگوهای پول‌شویی** — پردازش جریان و بررسی پرونده

### صورت مسئله

بانک می‌خواهد الگوهای مشکوک را در مجموعه تراکنش‌های مشتری در بازه‌های زمانی طولانی تشخیص دهد. برخلاف بررسی لحظه‌ای یک تراکنش، این سامانه الگوهایی مانند خردکردن مبالغ، شبکه حساب‌ها و گردش غیرمعمول را پس از پردازش داده ارزیابی می‌کند و پرونده قابل بررسی تولید می‌کند.

**نیازمندی‌های عملکردی**

- دریافت تاریخچه و تغییرات تراکنش از بانک
- محاسبه ویژگی پنجره زمانی و اجرای سناریوهای نسخه‌دار
- تجمیع هشدارهای مرتبط در پرونده
- بررسی کارشناس و ثبت دلایل تصمیم

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۳۰ میلیون تراکنش روزانه و پایش نزدیک به زمان واقعی زیر ۵ دقیقه
- بازپردازش یک بازه نباید هشدار منطقی تکراری بسازد

**مورد خواسته‌شده:** C1، C2، C3 برای `Scenario Worker`، Class Diagram برای `Scenario Engine`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Anti Money Laundering Monitoring](images/16-aml-monitoring/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Core Banking System | External System | ارسال تراکنش |
| AML Analyst | Person | بررسی الگو |
| Compliance Admin | Person | مدیریت سناریو |
| Anti Money Laundering Monitoring | Software System | سامانه پایش تراکنش و کشف الگوهای پول‌شویی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Core Banking System | Anti Money Laundering Monitoring | Supplies transaction events |
| 2 | AML Analyst | Anti Money Laundering Monitoring | Investigates cases |
| 3 | Compliance Admin | Anti Money Laundering Monitoring | Configures scenarios |

### C2 — Container

</div>

![C2 — Anti Money Laundering Monitoring](images/16-aml-monitoring/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| AML Ingestion API | Spring Boot | دریافت تراکنش |
| Transaction Topics | Kafka | جریان تراکنش |
| Scenario Worker | Stream Worker | تحلیل سناریو |
| AML Database | Distributed SQL | ذخیره نتایج |
| AML Console | React SPA | رابط بررسی |
| Case Management API | Spring Boot | مدیریت پرونده |

**دلیل انتخاب معماری:** رویدادها از بانک وارد Kafka می‌شوند. Scenario Worker بر اساس شناسه مشتری پنجره زمانی و ویژگی‌ها را محاسبه و سناریوهای نسخه‌دار را اجرا می‌کند. هشدارها با کلید مشتری، سناریو، پنجره و نسخه جداسازی می‌شوند. Case API بررسی انسانی را با تاریخچه جدا مدیریت می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Core Banking System | AML Ingestion API | Transactions / HTTPS |
| 2 | AML Ingestion API | Transaction Topics | Publishes / Kafka |
| 3 | Scenario Worker | Transaction Topics | Consumes |
| 4 | Scenario Worker | AML Database | Stores features and alerts / SQL |
| 5 | AML Analyst | AML Console | Browser |
| 6 | Compliance Admin | AML Console | Browser |
| 7 | AML Console | Case Management API | Cases and scenarios / HTTPS |
| 8 | Case Management API | AML Database | SQL |

### C3 — Component

Container انتخاب‌شده: `Scenario Worker`.

</div>

![C3 — Anti Money Laundering Monitoring](images/16-aml-monitoring/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Transaction Consumer | Kafka Client | مصرف تراکنش |
| Scenario Coordinator | Java | هماهنگی پایش |
| Window Feature Builder | Java | محاسبه ویژگی |
| Scenario Engine | Java | اجرای سناریو |
| Alert Repository | Java | ثبت هشدار و شواهد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Transaction Consumer | Transaction Topics | Consumes |
| 2 | Transaction Consumer | Scenario Coordinator | Processes event |
| 3 | Scenario Coordinator | Window Feature Builder | Builds rolling features |
| 4 | Scenario Coordinator | Scenario Engine | Runs scenarios |
| 5 | Scenario Coordinator | Alert Repository | Stores alert and evidence |
| 6 | Alert Repository | AML Database | SQL |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Scenario Engine`.

</div>

![C4 — Anti Money Laundering Monitoring](images/16-aml-monitoring/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ScenarioEngine` | class | ارزیابی الگو |
| `Scenario` | interface | قرارداد سناریو |
| `StructuringRule` | class | تشخیص الگویی از خردکردن |
| `ScenarioResult` | class | نتیجه مستند |

### طراحی دیتابیس — ERD

</div>

![ERD — Anti Money Laundering Monitoring](images/16-aml-monitoring/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `BANK_TRANSACTION` | تراکنش ورودی |
| `SCENARIO_VERSION` | نسخه سناریو |
| `AML_ALERT` | هشدار منطقی |
| `ALERT_EVIDENCE` | شواهد تراکنش |
| `AML_CASE` | پرونده بررسی |
| `CASE_ALERT` | ارتباط چند هشدار با پرونده |
| `CASE_REVIEW` | تاریخچه بررسی و تصمیم کارشناس |

**قیدهای مهم داده:** کلید مشتری، سناریو، نسخه و پنجره هشدار یکتا است. برای مثال، قاعده AML فرض آزمون است و معیار واقعی باید از سیاست معتبر بانک استخراج شود. alert_id در CASE_ALERT یکتا است تا هر هشدار فقط به یک پرونده فعال مرتبط شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | تقسیم رویداد بر مشتری و پردازش پنجره‌ها |
| Consistency | watermark و اصلاح داده دیررس با نسخه نتیجه |
| Auditability | ثبت نسخه سناریو و شناسه تراکنش‌های شاهد |
| Idempotency | کلید منطقی هشدار و replay ایمن |
| Security | کنترل دسترسی کارشناس و حداقل افشای داده مالی |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** داده یک تراکنش قدیمی بعد از ایجاد هشدار می‌رسد.
- **تصمیم معماری و trade-off:** پنجره اصلاحی و کلید منطقی هشدار اجازه به‌روزرسانی نتیجه را می‌دهند؛ نسخه سناریو و شواهد قبلی حفظ می‌شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** replay بازه، داده دیررس و بررسی عدم تولید پرونده تکراری.

[بازگشت به فهرست](#contents)

</div>

## 17 Open Banking Consent Platform

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/17-open-banking/ADR.md)

**سامانه مدیریت رضایت و دسترسی Open Banking** — امنیت، رضایت و کنترل دسترسی

### صورت مسئله

مشتری بانک می‌تواند به یک ارائه‌دهنده خدمات ثالث اجازه دهد برای مدت محدود به اطلاعات مشخص حساب دسترسی داشته باشد. مشتری می‌تواند رضایت را لغو کند. درخواست سرویس ثالث باید بر اساس دامنه مجوز، مالک حساب، زمان و وضعیت رضایت کنترل شود.

**نیازمندی‌های عملکردی**

- ثبت درخواست رضایت و تأیید مشتری
- صدور مرجع یا توکن محدود به scope و حساب
- بررسی رضایت و فراخوانی API بانک
- لغو رضایت، انقضا و ثبت حسابرسی

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۱۰٬۰۰۰ درخواست اطلاعات حساب در ثانیه
- لغو رضایت برای عملیات حساس باید بدون اتکا به کش منقضی‌نشده اثر کند

**مورد خواسته‌شده:** C1، C2، C3 برای `Access Gateway`، Class Diagram برای `Consent Evaluator`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Open Banking Consent Platform](images/17-open-banking/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Bank Customer | Person | تأیید و لغو رضایت |
| Third Party Provider | External System | درخواست داده حساب |
| Open Banking Consent Platform | Software System | سامانه مدیریت رضایت و دسترسی Open Banking |
| Bank Account API | External System | ارائه اطلاعات حساب |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Bank Customer | Open Banking Consent Platform | Grants or revokes consent |
| 2 | Third Party Provider | Open Banking Consent Platform | Requests scoped data |
| 3 | Open Banking Consent Platform | Bank Account API | Queries consented accounts |

### C2 — Container

</div>

![C2 — Open Banking Consent Platform](images/17-open-banking/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Consent Portal | React SPA | رابط مشتری |
| Consent API | Spring Boot | مدیریت رضایت |
| Consent Database | PostgreSQL | ذخیره رضایت |
| Access Gateway | Spring Boot | کنترل دسترسی |

**دلیل انتخاب معماری:** Consent API چرخه رضایت را مدیریت می‌کند. Access Gateway درخواست سیستم ثالث را به دامنه و حساب‌های مجاز محدود می‌کند و سپس API حساب بانک را فراخوانی می‌کند. نسخه رضایت و وضعیت لغو در مخزن پایدار authoritative است و داده حساب خارج از سامانه رضایت باقی می‌ماند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Bank Customer | Consent Portal | Browser |
| 2 | Consent Portal | Consent API | Grant / revoke / HTTPS |
| 3 | Consent API | Consent Database | Stores consent / SQL |
| 4 | Third Party Provider | Access Gateway | Scoped request / HTTPS |
| 5 | Access Gateway | Consent Database | Checks current consent / SQL |
| 6 | Access Gateway | Bank Account API | Account data / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Access Gateway`.

</div>

![C3 — Open Banking Consent Platform](images/17-open-banking/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Access Controller | Spring MVC | دریافت درخواست |
| Access Coordinator | Java | هماهنگی کنترل |
| Consent Evaluator | Java | ارزیابی رضایت |
| Consent Repository | Java | دسترسی به رضایت |
| Bank API Adapter | HTTP Client | ارتباط بانک |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Third Party Provider | Access Controller | HTTPS |
| 2 | Access Controller | Access Coordinator | Checks request |
| 3 | Access Coordinator | Consent Repository | Reads current version |
| 4 | Access Coordinator | Consent Evaluator | Evaluates scope and ownership |
| 5 | Access Coordinator | Bank API Adapter | Queries approved account |
| 6 | Consent Repository | Consent Database | SQL |
| 7 | Bank API Adapter | Bank Account API | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Consent Evaluator`.

</div>

![C4 — Open Banking Consent Platform](images/17-open-banking/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ConsentEvaluator` | class | ارزیابی رضایت |
| `ConsentSnapshot` | class | رضایت نسخه‌دار |
| `AccessRequest` | class | درخواست محدودشده |
| `AccessDecision` | class | نتیجه دسترسی |

### طراحی دیتابیس — ERD

</div>

![ERD — Open Banking Consent Platform](images/17-open-banking/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `THIRD_PARTY_PROVIDER` | ارائه‌دهنده ثالث |
| `CONSENT` | رضایت |
| `CONSENT_ACCOUNT` | حساب و scope مجاز |
| `CONSENT_AUDIT` | تاریخچه رضایت |

**قیدهای مهم داده:** پایان اعتبار و وضعیت لغو به‌صورت authoritative بررسی می‌شوند. این طرح نمونه معماری است و الزامات حقوقی رضایت باید بر اساس قرارداد و مقررات مربوط تعیین شود.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Security | احراز هویت مشتری و TPP، scope محدود و بررسی مالکیت حساب |
| Consistency | کنترل نسخه فعلی و وضعیت revocation در مسیر دسترسی حساس |
| Privacy | عدم نگهداری غیرضروری داده حساب در سامانه رضایت |
| Auditability | ثبت درخواست، رضایت، scope و actor |
| Reliability | timeout مقصد و منع دسترسی وقتی رضایت نامعتبر است |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** مشتری رضایت را لغو کرده ولی TPP توکن قبلی را ارسال می‌کند.
- **تصمیم معماری و trade-off:** توکن به‌تنهایی مجوز کافی نیست؛ وضعیت رضایت authoritative در مسیر حساس بررسی می‌شود و درخواست لغوشده رد می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست revocation race، scope نادرست و دسترسی حساب متعلق به مشتری دیگر.

[بازگشت به فهرست](#contents)

</div>

## 18 Digital Document Signing Workflow

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/18-digital-signature/ADR.md)

**سامانه گردش کار امضای دیجیتال اسناد** — امنیت، شواهد و نسخه‌پذیری

### صورت مسئله

سازمان می‌خواهد اسناد را برای چند امضاکننده در ترتیب مشخص ارسال کند. محتوا پس از شروع امضا ثابت می‌ماند، هر امضا باید به هش نسخه دقیق سند مرتبط باشد و نتیجه اعتبارسنجی، زمان و سوابق عمل قابل بررسی باشند.

**نیازمندی‌های عملکردی**

- بارگذاری و قفل نسخه سند برای گردش امضا
- تعریف ترتیب و نقش امضاکنندگان
- درخواست امضا از سرویس کلید یا PKI مجاز و اعتبارسنجی نتیجه
- ذخیره شواهد، وضعیت هر مرحله و نسخه نهایی سند

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۵۰٬۰۰۰ گردش امضا روزانه و تحمل تأخیر سرویس امضای بیرونی
- هیچ تغییر محتوایی بعد از قفل نسخه نباید بدون نسخه جدید پذیرفته شود

**مورد خواسته‌شده:** C1، C2، C3 برای `Signing Worker`، Class Diagram برای `Integrity Verifier`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Digital Document Signing Workflow](images/18-digital-signature/01-context.png)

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

### C2 — Container

</div>

![C2 — Digital Document Signing Workflow](images/18-digital-signature/02-container.png)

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

### C3 — Component

Container انتخاب‌شده: `Signing Worker`.

</div>

![C3 — Digital Document Signing Workflow](images/18-digital-signature/03-component.png)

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

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Integrity Verifier`.

</div>

![C4 — Digital Document Signing Workflow](images/18-digital-signature/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IntegrityVerifier` | class | مقایسه هش سند |
| `HashAlgorithm` | interface | قرارداد تولید هش |
| `DocumentVersion` | class | مرجع نسخه قفل‌شده |
| `IntegrityResult` | class | نتیجه بررسی |

### طراحی دیتابیس — ERD

</div>

![ERD — Digital Document Signing Workflow](images/18-digital-signature/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `DOCUMENT` | سند |
| `DOCUMENT_VERSION` | نسخه immutable |
| `SIGNING_STEP` | مرحله امضا |
| `SIGNATURE_EVIDENCE` | شواهد امضا |

**قیدهای مهم داده:** ترکیب document_id و version و همچنین version_id و sequence یکتا است. نسخه قفل‌شده تغییر نمی‌کند. اعتبار حقوقی امضا خارج از فرض این تمرین معماری است.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Integrity | hash نسخه و عدم تغییر object بعد از قفل |
| Security | کلید خصوصی در سامانه امضا، کنترل نقش و TLS |
| Auditability | ثبت hash، شناسه امضا، زمان و actor |
| Reliability | امضای نامشخص استعلام و retry با شناسه مرحله |
| Consistency | گذار اتمیک signing step و کنترل ترتیب |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** فایل سند بین تأیید کاربر و عملیات امضا تغییر داده شده است.
- **تصمیم معماری و trade-off:** هر امضا به هش نسخه قفل‌شده مرتبط است. اختلاف هش فرایند را متوقف می‌کند و ادامه فقط از نسخه جدید ممکن است.
- **اعتبارسنجی پیش از بهره‌برداری:** تست تغییر فایل، ترتیب امضاها، پاسخ تکراری PKI و بررسی checksum.

[بازگشت به فهرست](#contents)

</div>

## 19 Multi Region Backup and Recovery

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/19-backup-recovery/ADR.md)

**سامانه هماهنگ‌سازی پشتیبان‌گیری و بازیابی چندمنطقه‌ای** — قابلیت بازیابی و مدیریت بحران

### صورت مسئله

شرکت ده‌ها سرویس حیاتی و مخزن داده در چند منطقه دارد. سامانه مرکزی باید سیاست پشتیبان‌گیری را اجرا، نسخه رمزنگاری‌شده را در منطقه دیگر نگه‌داری و امکان آزمایش بازیابی و گزارش RPO/RTO را فراهم کند.

**نیازمندی‌های عملکردی**

- ثبت منابع و سیاست backup شامل زمان‌بندی و retention
- اجرای Job پشتیبان‌گیری و انتقال نسخه دوردست
- اعتبارسنجی checksum و آزمایش restore
- مدیریت بازیابی مجاز و گزارش وضعیت

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: RPO حداکثر ۱۵ دقیقه و RTO حداکثر ۶۰ دقیقه برای منابع اولویت بالا
- آزمون بازیابی خودکار و عدم حذف نسخه معتبر قبل از تایید نسخه جایگزین الزامی است

**مورد خواسته‌شده:** C1، C2، C3 برای `Restore Worker`، Class Diagram برای `Backup Integrity Verifier`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Multi Region Backup and Recovery](images/19-backup-recovery/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Platform Operator | Person | مدیریت پشتیبان |
| Multi Region Backup and Recovery | Software System | سامانه هماهنگ‌سازی پشتیبان‌گیری و بازیابی چندمنطقه‌ای |
| Production Data Resources | External System | منبع داده |
| Restore Target Environment | External System | محیط بازیابی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Platform Operator | Multi Region Backup and Recovery | Manages backup and recovery |
| 2 | Multi Region Backup and Recovery | Production Data Resources | Reads snapshots |
| 3 | Multi Region Backup and Recovery | Restore Target Environment | Restores approved version |

### C2 — Container

</div>

![C2 — Multi Region Backup and Recovery](images/19-backup-recovery/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Recovery Console | React SPA | رابط مدیریت |
| Backup Control API | Spring Boot | مدیریت سیاست |
| Backup Metadata DB | PostgreSQL | متادیتا |
| Backup Worker | Java Worker | تهیه نسخه پشتیبان |
| Backup Vault | Immutable Object Store | مخزن پشتیبان |
| Restore Worker | Java Worker | بازیابی نسخه |

**دلیل انتخاب معماری:** Backup Control API سیاست‌ها را ثبت می‌کند و Scheduler اجرای due را آغاز می‌کند. Backup Worker snapshot منبع را از طریق adapter می‌گیرد و به Vault چندمنطقه‌ای انتقال می‌دهد. Restore Worker بازیابی را در مقصد آزمایشی یا تأییدشده انجام می‌دهد؛ رسیدن به RPO/RTO با drill اندازه‌گیری می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Platform Operator | Recovery Console | Browser |
| 2 | Recovery Console | Backup Control API | Config / restore / HTTPS |
| 3 | Backup Control API | Backup Metadata DB | Policies and jobs / SQL |
| 4 | Backup Worker | Backup Metadata DB | Claims scheduled jobs |
| 5 | Backup Worker | Production Data Resources | Reads snapshots / provider API |
| 6 | Backup Worker | Backup Vault | Uploads encrypted backup / HTTPS |
| 7 | Restore Worker | Backup Metadata DB | Claims authorized restore |
| 8 | Restore Worker | Backup Vault | Reads backup / HTTPS |
| 9 | Restore Worker | Restore Target Environment | Restores / provider API |

### C3 — Component

Container انتخاب‌شده: `Restore Worker`.

</div>

![C3 — Multi Region Backup and Recovery](images/19-backup-recovery/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Restore Job Poller | Java | برداشت کار بازیابی |
| Restore Coordinator | Java | هماهنگی بازیابی |
| Backup Integrity Verifier | Java | اعتبارسنجی نسخه |
| Restore Repository | Java | ثبت وضعیت |
| Vault Adapter | Object SDK | خواندن نسخه |
| Restore Target Adapter | Provider SDK | بازیابی در مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Restore Job Poller | Restore Coordinator | Starts authorized restore |
| 2 | Restore Coordinator | Vault Adapter | Reads backup |
| 3 | Vault Adapter | Backup Vault | HTTPS |
| 4 | Restore Coordinator | Backup Integrity Verifier | Checks integrity |
| 5 | Restore Coordinator | Restore Repository | Records progress and outcome |
| 6 | Restore Repository | Backup Metadata DB | SQL |
| 7 | Restore Coordinator | Restore Target Adapter | Restores version |
| 8 | Restore Target Adapter | Restore Target Environment | Provider API |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Backup Integrity Verifier`.

</div>

![C4 — Multi Region Backup and Recovery](images/19-backup-recovery/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `BackupIntegrityVerifier` | class | اعتبارسنجی نسخه |
| `ChecksumCalculator` | interface | محاسبه checksum |
| `BackupCopy` | class | فراداده نسخه |
| `VerifyResult` | class | نتیجه اعتبارسنجی |

### طراحی دیتابیس — ERD

</div>

![ERD — Multi Region Backup and Recovery](images/19-backup-recovery/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `DATA_RESOURCE` | منبع داده |
| `BACKUP_POLICY` | سیاست پشتیبان |
| `BACKUP_JOB` | اجرای پشتیبان |
| `BACKUP_COPY` | نسخه پشتیبان |
| `RESTORE_JOB` | اجرای بازیابی |

**قیدهای مهم داده:** جفت policy_id و scheduled_at یکتا است. نسخه backup پس از تایید checksum معتبر می‌شود. RPO و RTO هدف هستند و با آزمون بازیابی سنجیده می‌شوند.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | تکثیر بین منطقه‌ای، checksum و آزمون بازیابی واقعی |
| Security | رمزنگاری، کلید جداگانه، least privilege و تایید restore |
| Availability | Control Plane مستقل از منطقه منبع و صف اجرا پایدار |
| Recoverability | اندازه‌گیری RPO/RTO بر اساس snapshot و drill |
| Integrity | نسخه immutable و retention با کنترل مجاز |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** منطقه تولید کاملاً از دسترس خارج شده و آخرین نسخه backup خراب است.
- **تصمیم معماری و trade-off:** نسخه‌های تاییدشده چندمنطقه‌ای نگهداری می‌شوند؛ انتخاب نسخه معتبر قبلی و بازیابی با مجوز انسانی/سیاست تعریف‌شده انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** drill خرابی منطقه، restore از نسخه دوردست و اندازه‌گیری RPO/RTO.

[بازگشت به فهرست](#contents)

</div>

## 20 Multi Warehouse Inventory Reservation

<div dir="rtl">

[ADR-0001 — سند تصمیم معماری](./c4-team-lead-20/images/20-warehouse-reservation/ADR.md)

**سامانه رزرو موجودی چندانباره و تخصیص کالا** — تراکنش توزیع‌شده و جبران خطا

### صورت مسئله

چند کانال فروش درخواست رزرو کالا می‌فرستند. سیستم باید سفارش را از انبار مناسب یا چند انبار تأمین کند، موجودی را برای مدت محدود رزرو کند و پس از تأیید خرید قطعی یا آزاد کند. عملیات انبارها مستقل و ممکن است موقتاً قطع باشند.

**نیازمندی‌های عملکردی**

- دریافت درخواست چند قلم با کلید یکتا
- تعیین انبارها بر اساس موجودی و موقعیت
- رزرو موقت در یک یا چند انبار
- تأیید یا آزادسازی همه رزروها و جبران شکست جزئی

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- فرض آزمون: ۱۰٬۰۰۰ رزرو در ثانیه و جلوگیری از overselling در هر انبار
- اگر یکی از انبارها رزرو را رد کرد یا نتیجه مبهم شد، سفارش نباید به‌صورت کاذب کامل شود

**مورد خواسته‌شده:** C1، C2، C3 برای `Allocation Worker`، Class Diagram برای `Allocation Planner`، ERD و دفاع از تصمیم‌های معماری.

### C1 — System Context

</div>

![C1 — Multi Warehouse Inventory Reservation](images/20-warehouse-reservation/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Sales Channels | External System | درخواست رزرو |
| Inventory Operator | Person | بررسی خطا |
| Multi Warehouse Inventory Reservation | Software System | سامانه رزرو موجودی چندانباره و تخصیص کالا |
| Warehouse Inventory APIs | External System | مالک موجودی انبار |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Sales Channels | Multi Warehouse Inventory Reservation | Requests reservation |
| 2 | Inventory Operator | Multi Warehouse Inventory Reservation | Reviews exceptions |
| 3 | Multi Warehouse Inventory Reservation | Warehouse Inventory APIs | Reserves confirms or releases stock |

### C2 — Container

</div>

![C2 — Multi Warehouse Inventory Reservation](images/20-warehouse-reservation/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Inventory Console | React SPA | رابط پایش |
| Reservation API | Spring Boot | پذیرش رزرو |
| Reservation Database | PostgreSQL | ذخیره فرایند |
| Stock Projection | Redis | نمای تقریبی موجودی |
| Allocation Worker | Java Worker | هماهنگی رزرو انبار |

**دلیل انتخاب معماری:** Reservation API رزرو منطقی را ثبت و Allocation Worker برنامه تأمین را می‌سازد. درخواست رزرو به Inventory Service انبار با کلید پایدار ارسال می‌شود و هر انبار موجودی خودش را اتمیک کنترل می‌کند. Orchestrator وضعیت Saga را نگه می‌دارد و شکست جزئی را با آزادسازی رزروهای موفق جبران می‌کند. نتیجه نامشخص باید استعلام شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Sales Channels | Reservation API | Reserve / confirm / HTTPS |
| 2 | Inventory Operator | Inventory Console | Browser |
| 3 | Inventory Console | Reservation API | Status / HTTPS |
| 4 | Reservation API | Reservation Database | Stores reservation / SQL |
| 5 | Allocation Worker | Reservation Database | Claims saga and records legs |
| 6 | Allocation Worker | Stock Projection | Reads stock projection |
| 7 | Allocation Worker | Warehouse Inventory APIs | Reserve / confirm / release / HTTPS |

### C3 — Component

Container انتخاب‌شده: `Allocation Worker`.

</div>

![C3 — Multi Warehouse Inventory Reservation](images/20-warehouse-reservation/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Saga Poller | Java | برداشت کار |
| Allocation Coordinator | Java | هماهنگی فرایند |
| Allocation Planner | Java | تعیین انبار |
| Saga Repository | Java | ثبت وضعیت Saga |
| Warehouse Adapter | HTTP Client | ارتباط انبار |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Saga Poller | Allocation Coordinator | Starts saga |
| 2 | Allocation Coordinator | Allocation Planner | Builds allocation plan |
| 3 | Allocation Planner | Stock Projection | Reads candidate stock |
| 4 | Allocation Coordinator | Saga Repository | Records leg and saga state |
| 5 | Allocation Coordinator | Warehouse Adapter | Reserves / compensates |
| 6 | Saga Repository | Reservation Database | SQL |
| 7 | Warehouse Adapter | Warehouse Inventory APIs | HTTPS |

### C4 — Code (Class Diagram)

Component انتخاب‌شده: `Allocation Planner`.

</div>

![C4 — Multi Warehouse Inventory Reservation](images/20-warehouse-reservation/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `AllocationPlanner` | class | تعیین برنامه تأمین |
| `Demand` | class | درخواست قلم |
| `WarehouseStock` | class | نمای موجودی |
| `AllocationPlan` | class | برنامه تخصیص |

### طراحی دیتابیس — ERD

</div>

![ERD — Multi Warehouse Inventory Reservation](images/20-warehouse-reservation/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `RESERVATION_REQUEST` | درخواست رزرو |
| `REQUEST_ITEM` | قلم سفارش |
| `ALLOCATION_LEG` | بخش تخصیص یک انبار |
| `SAGA_ACTION` | اقدام رزرو یا جبران |

**قیدهای مهم داده:** idempotency_key در کانال فروش یکتا است. هر leg و اقدام جبرانی شناسه پایدار دارد؛ موجودی authoritative در پایگاه داده انبارها قرار دارد.

### پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | رزرو اتمیک هر انبار و Saga برای رزرو چندانباره |
| Idempotency | کلید یکتای درخواست و leg_id برای هر انبار |
| Reliability | ثبت وضعیت Saga و جبران قابل تکرار |
| Scalability | تقسیم بر warehouse_id و Worker مستقل |
| Safety | انقضای رزرو، استعلام وضعیت مبهم و جلوگیری از تأیید ناقص |

### سؤال تکمیلی Technical Team Lead

- **سناریوی خرابی یا چالش:** انبار اول رزرو موفق و انبار دوم پاسخ timeout داده است.
- **تصمیم معماری و trade-off:** وضعیت شاخه دوم نامشخص ثبت می‌شود و استعلام انجام می‌شود. در شکست قطعی، رزروهای موفق با جبران idempotent آزاد می‌شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** تست شکست جزئی، replay جبران، رزرو هم‌زمان و عدم تأیید ناقص.

[بازگشت به فهرست](#contents)

</div>

<div dir="rtl">

## نمونه‌های قبلی و منابع

- [سیستم مدیریت لاگ](../c4-logging/README.md)
- [سامانه تشخیص تقلب بانکی](../c4-fraud-detection/README.md)
- [۱۰ تمرین کامل C4](../c4-practice/README.md)
- [مرجع رسمی C4](https://c4model.com/diagrams)

</div>
