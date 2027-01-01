<div dir="rtl">

# 39 — Managed DNS Platform

**پلتفرم DNS مدیریت‌شده** — کنترل تغییر Zone، توزیع authoritative و TTL

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

مدیران محصول می‌خواهند دامنه و zone رکوردهای DNS را مدیریت کنند و تغییرات معتبر با تأخیر کم به authoritative DNS nodeهای چند منطقه منتشر شوند. Resolverهای بیرونی cache دارند.

**نیازمندی‌های عملکردی**

- ایجاد zone، تأیید مالکیت و ثبت A/AAAA/CNAME/TXT و TTL.
- validate و انتشار مجموعه رکورد به صورت snapshot شماره‌دار.
- سرویس‌دهی query authoritative از snapshot محلی و وضعیت deployment هر node.
- rollback به محتوای نسخه قبلی با serial جدید و audit تغییرات.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability مسیر DNS authoritative هدف 99.99% و p95 پاسخ از node سالم زیر 25ms.
- p99 انتشار snapshot در node متصل زیر 10s. cache resolver تابع TTL و جداگانه اندازه‌گیری شود.
- رکوردهای نامعتبر و CNAME conflict نباید publish شوند.
- بار پیک تمرینی 250,000 Query/s در Data Plane و 200 تغییر zone در ثانیه در Control Plane.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Zone Publisher`، نمودار Class برای `Record Set Validator`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Managed DNS Platform](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Zone Administrator | Person | Changes validated zone records |
| Recursive Resolver | External System | Queries authoritative nameservers |
| Domain Registrar | External System | Provides ownership and delegation context |
| Managed DNS Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Zone Administrator | Managed DNS Platform | Updates DNS zones |
| 2 | Recursive Resolver | Managed DNS Platform | Queries authoritative nameserver |
| 3 | Managed DNS Platform | Domain Registrar | Verifies delegated ownership |

## C2 — Container

</div>

![C2 — Managed DNS Platform](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Zone Control API | Spring Boot | Admin and zone revisions |
| Zone Publisher | Go Worker | Builds signed versioned snapshots |
| Zone DB | PostgreSQL | Zone ownership records and serials |
| Zone Snapshot Store | Object Storage | Immutable zone snapshot |
| Authoritative DNS Node | Go Service | Answers DNS locally |
| Zone Release Stream | Kafka | Distributes active serial |

**دلیل انتخاب معماری**

Zone API نسخه رکوردها را ثبت و Validator قواعد zone را کنترل می‌کند. Publisher snapshot و serial افزایشی ایجاد می‌کند. Edge DNS Nodes نسخه را تأیید و به صورت اتمیک در حافظه swap می‌کنند. query مسیر Control Plane را فراخوانی نمی‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Zone Administrator | Zone Control API | Zone changes / HTTPS |
| 2 | Zone Control API | Domain Registrar | Ownership verification / HTTPS |
| 3 | Zone Control API | Zone DB | Commits revision / SQL |
| 4 | Zone Publisher | Zone DB | Reads and activates serial / SQL |
| 5 | Zone Publisher | Zone Snapshot Store | Writes snapshot / HTTPS |
| 6 | Zone DB | Zone Release Stream | Publishes serial / CDC |
| 7 | Zone Release Stream | Authoritative DNS Node | Loads release / Kafka |
| 8 | Authoritative DNS Node | Zone Snapshot Store | Reads snapshot / HTTPS |
| 9 | Recursive Resolver | Authoritative DNS Node | DNS UDP or TCP |

## C3 — Component

Container انتخاب‌شده `Zone Publisher`.

</div>

![C3 — Managed DNS Platform](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Zone Revision Poller | Go | Claims approved revision |
| Zone Publish Service | Go | Builds and activates snapshot |
| Record Set Validator | Go | Rejects conflicting records |
| Zone Serializer | Go | Builds deterministic zone |
| Zone Repository | Go / SQL Client | Commits serial |
| Snapshot Writer | S3 SDK | Writes immutable snapshot |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Zone Revision Poller | Zone Repository | Claims revision |
| 2 | Zone Revision Poller | Zone Publish Service | Publishes |
| 3 | Zone Publish Service | Record Set Validator | Validates record sets |
| 4 | Zone Publish Service | Zone Serializer | Serializes zone |
| 5 | Zone Publish Service | Snapshot Writer | Writes candidate object |
| 6 | Snapshot Writer | Zone Snapshot Store | HTTPS |
| 7 | Zone Publish Service | Zone Repository | Activates new serial |
| 8 | Zone Repository | Zone DB | SQL |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Record Set Validator`. کلاس `RecordSetValidator` مسئول رفتار اصلی آن است.

</div>

![C4 — Managed DNS Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `RecordSetValidator` | class | Checks DNS constraints |
| `ZoneRevision` | class | Immutable input |
| `RecordSet` | class | DNS set |
| `ValidationResult` | class | Actionable issues |

## طراحی دیتابیس — ERD

</div>

![ERD — Managed DNS Platform](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `DNS_ZONE` | Zone ownership |
| `ZONE_REVISION` | Immutable serial |
| `RECORD_SET` | Versioned records |
| `EDGE_ACK` | Distribution observation |

**قیدهای مهم داده**

serial انتشار برای zone افزایشی است. مجموعه رکورد با owner/type در revision یکتا است. conflict CNAME در validation بررسی و pointer فقط پس از ایجاد snapshot فعال می‌شود.

**API پیشنهادی**

`PUT /zones/{id}/revisions (If-Match)`، `POST /zones/{id}/revisions/{serial}:publish`، `GET /zones/{id}/status` و پروتکل DNS برای Query.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در قطعی publisher node آخرین snapshot معتبر را تا حد سیاست ارائه می‌دهد. شکست apply نسخه جدید نباید نسخه جاری را حذف کند. rollback snapshot قبلی با serial بالاتر منتشر شود. |
| Security / Privacy | تأیید کنترل دامنه و zone ACL، محدودیت تغییر حساس، rate limiting query و محافظت کلید امضا در صورت فعال بودن DNSSEC. |
| Observability / Testing | serial skew، query latency، NXDOMAIN rate و publish failure. تست تغییر TTL، قطع node region و پاسخ zone ناسازگار. |
| Scalability / Trade-off | snapshot مستقل availability data plane را بالا می‌برد، اما انتشار تغییر و cache resolver eventual است. |

## سؤال تکمیلی Technical Team Lead

آیا تغییر رکورد در Control Plane بلافاصله تمام کاربران اینترنت را به آدرس تازه می‌برد؟

**پاسخ پیشنهادی**

خیر. authoritative node باید snapshot جدید بگیرد و resolverهای بیرونی ممکن است رکورد قبلی را تا TTL cache کنند. پیش از تغییر حساس، TTL را طبق برنامه کاهش دهید.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم شبکه مسئول سرویس DNS، تیم Control Plane مسئول validation و rollout. ابتدا shadow validation و سپس انتشار برای zone کم‌ریسک.

[بازگشت به فهرست](../../README.md)

</div>
