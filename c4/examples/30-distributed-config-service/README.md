<div dir="rtl">

# 30 — Distributed Configuration Service

**سامانه مدیریت تنظیمات توزیع‌شده** — نسخه تنظیمات، پخش سریع و سازگاری rollout

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

هزاران instance برنامه تنظیمات غیرمحرمانه خود را از سرویس مرکزی دریافت می‌کنند. تغییر باید validate، مرحله‌ای منتشر و در صورت خطا rollback شود.

**نیازمندی‌های عملکردی**

- ثبت namespace، schema، محیط و revision immutable تنظیمات.
- اعتبارسنجی schema، کنترل انتشار با approval و سازگاری نسخه client.
- دریافت snapshot اولیه و watch به‌روزرسانی با resume token.
- rollout مرحله‌ای و rollback به محتوای نسخه قبلی با revision جدید.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability خواندن snapshot 99.99%. p95 زیر 150ms.
- p99 انتشار تغییر هدف 5s برای client متصل در steady state.
- client قطع‌شده از آخرین snapshot معتبر با سقف staleness تعریف‌شده استفاده کند.
- بار پیک تمرینی 48,000 Read/s برای دریافت snapshot یا polling وضعیت و 240 Write/s برای ثبت تغییر و رخداد انتشار.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Regional Distributor`، نمودار Class برای `Generation Resolver`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Distributed Configuration Service](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Application SDKs | External System | Receive configuration snapshots |
| Platform Operator | Person | Publishes approved configuration |
| Distributed Configuration Service | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Application SDKs | Distributed Configuration Service | Reads snapshots and watches updates |
| 2 | Platform Operator | Distributed Configuration Service | Manages versioned configuration |

## C2 — Container

</div>

![C2 — Distributed Configuration Service](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Config Control API | Spring Boot | Validates and records revisions |
| Release Controller | Java Worker | Activates rollout cohorts |
| Revision DB | PostgreSQL | Policy, revision and generation |
| Snapshot Store | Object Storage | Content-addressed configs |
| Regional Distributor | Go Service | Serves snapshots and watches |
| Release Stream | Kafka | Ordered publication events |

**دلیل انتخاب معماری**

Control Plane revision را در DB و snapshot content-addressed ذخیره می‌کند. Release Controller نسل انتشار متناسب با cohort را انتخاب می‌کند. Regional Distributor cache نسخه و watch دارد. SDK ابتدا snapshot معتبر می‌گیرد و سپس تغییر را با cursor دریافت و به‌شکل اتمیک در حافظه swap می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Platform Operator | Config Control API | Creates revision / HTTPS |
| 2 | Config Control API | Revision DB | Commits metadata / SQL |
| 3 | Config Control API | Snapshot Store | Writes snapshot / HTTPS |
| 4 | Release Controller | Revision DB | Commits active generation / SQL |
| 5 | Revision DB | Release Stream | Publishes generation / CDC |
| 6 | Release Stream | Regional Distributor | Consumes / Kafka |
| 7 | Regional Distributor | Snapshot Store | Loads immutable revision / HTTPS |
| 8 | Application SDKs | Regional Distributor | GET and watch / HTTPS |

## C3 — Component

Container انتخاب‌شده `Regional Distributor`.

</div>

![C3 — Distributed Configuration Service](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Snapshot Handler | Go | Serves initial snapshot |
| Watch Handler | Go | Registers clients and cursors |
| Generation Resolver | Go | Chooses current cohort revision |
| Release Listener | Go | Consumes publication events |
| Snapshot Cache | Go | Caches digest and body |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Application SDKs | Snapshot Handler | HTTPS |
| 2 | Application SDKs | Watch Handler | SSE |
| 3 | Release Stream | Release Listener | Consumes |
| 4 | Release Listener | Generation Resolver | Advances generation |
| 5 | Watch Handler | Generation Resolver | Resolves current generation |
| 6 | Snapshot Handler | Generation Resolver | Resolves snapshot |
| 7 | Generation Resolver | Snapshot Cache | Loads body |
| 8 | Snapshot Cache | Snapshot Store | HTTPS |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Generation Resolver`. کلاس `GenerationResolver` مسئول رفتار اصلی آن است.

</div>

![C4 — Distributed Configuration Service](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `GenerationResolver` | class | Selects valid revision |
| `ClientContext` | class | Client state |
| `ReleaseSnapshot` | class | Immutable release |
| `RevisionRef` | class | Resolved content |

## طراحی دیتابیس — ERD

</div>

![ERD — Distributed Configuration Service](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `NAMESPACE` | Isolation boundary |
| `REVISION` | Immutable config |
| `RELEASE` | Publication generation |
| `CLIENT_ACK` | Observed rollout |

**قیدهای مهم داده**

revision محتوایی ثابت است و generation انتشار تنها صعودی است. rollback یک generation جدید به محتوای نسخه قبلی می‌سازد. FK revision شامل namespace است.

**API پیشنهادی**

`PUT /namespaces/{id}/revisions (If-Match)`، `POST /namespaces/{id}/releases`، `GET /config/{namespace}?revision=...`، `GET /watch?cursor=...`.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | شکاف revision یا cursor قدیمی با full snapshot بازیابی شود. reconnect با jitter. هنگام rollback نسل جدید با محتوای قبلی منتشر شود تا cache از ترتیب خارج نشود. |
| Security / Privacy | RBAC namespace/environment، audit approval و validate digest. secrets از مسیر مدیریت راز جدا دریافت شوند. |
| Observability / Testing | generation skew، oldest disconnected client، reconnect rate و watch fan-out latency. تست قطعی منطقه و تغییر schema ناسازگار. |
| Scalability / Trade-off | watch latency انتشار را کم می‌کند. polling ساده‌تر اما بار و زمان انتشار با تعداد instance افزایش می‌یابد. cache منطقه‌ای هزینه اتصال را کاهش می‌دهد. |

## سؤال تکمیلی Technical Team Lead

آیا شماره revision در rollback باید کاهش یابد؟

**پاسخ پیشنهادی**

خیر. rollback همان محتوای قبلی را با نسل انتشار افزایشی جدید ارائه می‌کند تا client و cache بتوانند ترتیب را قطعی تشخیص دهند.

**برنامه اجرا و مسئولیت تیم‌ها**

SDK و schema contract مالک مشخص داشته باشند. ابتدا محیط آزمایشی، سپس cohort کوچک تولید و gate بر سلامت سرویس مصرف‌کننده.

[بازگشت به فهرست](../../README.md)

</div>
