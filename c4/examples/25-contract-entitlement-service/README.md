<div dir="rtl">

# 25 — Contract Entitlement Service

**سامانه حق دسترسی مبتنی بر قرارداد** — مجوز مبتنی بر محصول، مصرف سهمیه و تغییر قرارداد

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — Contract Entitlement Service](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — Contract Entitlement Service](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `Quota Service`.

</div>

![C3 — Contract Entitlement Service](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Quota Guard`. کلاس `QuotaGuard` مسئول رفتار اصلی آن است.

</div>

![C4 — Contract Entitlement Service](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `QuotaGuard` | class | Evaluates quota |
| `Bucket` | class | Current authoritative counters |
| `QuotaDecision` | class | Result |
| `Reservation` | class | Reserved units |

## طراحی دیتابیس — ERD

</div>

![ERD — Contract Entitlement Service](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر commit پس از انقضای رزرو برسد، انتقال وضعیت CAS مانع محاسبه دوگانه می‌شود. در قطعی quota DB برای hard limit مجوز جدید صادر نشود. retry با همان شناسه. |
| Security / Privacy | توکن سرویس با scope مشتری/feature، اعتبارسنجی units مثبت، audit override و تفکیک طرح از داده شخصی. |
| Observability / Testing | quota invariant، contention bucket، age نسخه cache و رزروهای منقضی. آزمون concurrency در quota، اصلاح قرارداد و failover. |
| Scalability / Trade-off | برای حساب‌های بزرگ می‌توان quota را به escrowهای دارای سقف تقسیم کرد. هزینه پیچیدگی توزیع و بازپس‌گیری سهم باید با کاهش contention توجیه شود. |

## سؤال تکمیلی Technical Team Lead

آیا کش entitlement برای hard quota کافی است؟

**پاسخ پیشنهادی**

خیر. cache برای سیاست خواندنی مناسب است. سهمیه سخت به رزرو اتمیک یا الگوریتم escrow با سقف تضمین‌شده نیاز دارد.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم billing قرارداد و policy schema را نسخه‌دار کند. تیم platform API رزرو را با contract و load test به مصرف‌کنندگان معرفی کند.

[بازگشت به فهرست](../../README.md)

</div>
