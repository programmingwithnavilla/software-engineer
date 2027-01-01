<div dir="rtl">

# 36 — Incident Management Platform

**پلتفرم مدیریت Incident و On-call** — Deduplication هشدار، هماهنگی پاسخ و timeline

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — Incident Management Platform](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — Incident Management Platform](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `Escalation Worker`.

</div>

![C3 — Incident Management Platform](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Escalation Policy`. کلاس `EscalationPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Incident Management Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `EscalationPolicy` | class | Prevents stale dispatch |
| `IncidentState` | class | Current state |
| `NotificationAttempt` | class | Scheduled attempt |
| `DispatchDecision` | class | Dispatch eligibility |

## طراحی دیتابیس — ERD

</div>

![ERD — Incident Management Platform](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در storm، هشدار تکراری با aggregation جمع شود اما شمارش رخداد حفظ گردد. ack پس از ارسال بیرونی امکان بازگرداندن پیام را ندارد. نسل از ارسال attempt بعدی جلوگیری می‌کند. قطعی کانال به fallback محدود و با audit منجر شود. |
| Security / Privacy | توکن ingest محدود به service، دسترسی on-call به incident مربوط، شماره تماس رمزنگاری‌شده و audit تغییر schedule. |
| Observability / Testing | alert lag، time-to-first-attempt، time-to-ack، duplicate attempt و missed escalation. تست storm، provider قطع و تغییر shift در حین حادثه. |
| Scalability / Trade-off | هم‌بستگی aggressive تعداد page را کم می‌کند اما ممکن است حادثه مستقل پنهان شود. rule با evidence، split دستی و ارزیابی پس از incident لازم است. |

## سؤال تکمیلی Technical Team Lead

اگر دو alert با fingerprint یکسان اما در دو region مستقل برسند، یکی شوند؟

**پاسخ پیشنهادی**

correlation_key باید دامنه اثرگذاری و قاعده نسخه‌دار را شامل شود. اگر وابستگی مشترک اثبات نشده است، دو پرونده و امکان link کردن آنها حفظ می‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

runbook مالک هر service و مسیر fallback مشخص شود. تست end-to-end اعلان با مقصد آزمایشی و تمرین incident پرترافیک قبل از rollout.

[بازگشت به فهرست](../../README.md)

</div>
