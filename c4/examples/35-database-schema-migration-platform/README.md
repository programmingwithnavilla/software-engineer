<div dir="rtl">

# 35 — Database Schema Migration Platform

**پلتفرم مهاجرت Schema دیتابیس** — Online migration، Backfill و سازگاری چندنسخه‌ای

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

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

## C1 — System Context

</div>

![C1 — Database Schema Migration Platform](diagrams/01-context.png)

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

## C2 — Container

</div>

![C2 — Database Schema Migration Platform](diagrams/02-container.png)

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

## C3 — Component

Container انتخاب‌شده `Migration Orchestrator`.

</div>

![C3 — Database Schema Migration Platform](diagrams/03-component.png)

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

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Stage Transition Policy`. کلاس `StageTransitionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Database Schema Migration Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `StageTransitionPolicy` | class | Gates migration phase |
| `TargetRun` | class | Progress snapshot |
| `SafetySignals` | class | Gating signals |
| `StageDecision` | class | Proceed or pause |

## طراحی دیتابیس — ERD

</div>

![ERD — Database Schema Migration Platform](diagrams/05-database-erd.png)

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

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از timeout DDL، وضعیت schema واقعی با plan مقایسه شود. backfill فقط range تأییدنشده و شرط لازم را اعمال کند. در pause بعد از batch جاری checkpoint شود. contract ناسازگار با active client متوقف گردد. |
| Security / Privacy | مجوز موقت target، تأیید مستقل DDL حساس، audit plan digest و ممنوعیت اجرای متن DDL خارج از plan تأییدشده. |
| Observability / Testing | replica lag، lock wait، p99 target، progress و mismatch شمارش/نمونه. تست crash بعد از DDL، schema drift و توقف به‌علت latency. |
| Scalability / Trade-off | dual-write یا read-compatible window سرعت مهاجرت را زیاد می‌کند ولی نگهداری دو representation پیچیده است. contract فقط بعد از پایان backfill و حذف مخاطره client قدیمی. |

## سؤال تکمیلی Technical Team Lead

اگر backfill جدید روی داده‌ای که همین حالا توسط برنامه اصلاح شده اجرا شود چه می‌شود؟

**پاسخ پیشنهادی**

update باید براساس version یا predicate «هنوز مهاجرت نشده» باشد. backfill نتیجه قدیمی را روی write جدید overwrite نمی‌کند و validation اختلاف را بررسی می‌کند.

**برنامه اجرا و مسئولیت تیم‌ها**

ADR برای هر migration حساس و برنامه مسئولیت target. ابتدا canary shard، سپس waves کنترل‌شده با gate خودکار.

[بازگشت به فهرست](../../README.md)

</div>
