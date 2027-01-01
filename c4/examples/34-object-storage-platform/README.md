<div dir="rtl">

# 34 — Distributed Object Storage Platform

**پلتفرم ذخیره‌سازی اشیای توزیع‌شده** — Multipart upload، durability و metadata consistency

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

سرویس عمومی ذخیره‌سازی فایل باید objectهای بزرگ را به‌صورت multipart دریافت و دانلود، نسخه‌گذاری و lifecycle را پشتیبانی کند. شکست node نباید object تأییدشده را غیرقابل بازخوانی کند.

**نیازمندی‌های عملکردی**

- ساخت bucket با policy و versioning. PUT/GET/HEAD/LIST و range read.
- multipart upload، checksum جزء و complete اتمیک manifest.
- ثبت نسخه object، delete marker و lifecycle expiration.
- ترمیم shard از replica/erasure coding و garbage collection قطعات orphan.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability GET هدف 99.99% و PUT هدف 99.95%. p95 پاسخ metadata زیر 100ms.
- read-after-write برای version تأییدشده. اهداف دوام بر پایه failure model و تست repair تعیین شوند.
- هیچ complete موفق قبل از تحقق سیاست durability و commit metadata صادر نشود.
- بار پیک تمرینی 50,000 Read/s برای HEAD/LIST محدود یا آغاز GET و 7,500 Write/s برای رخدادهای متادیتا PUT/delete/multipart.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Metadata Service`، نمودار Class برای `Durability Guard`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Distributed Object Storage Platform](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Storage Client | External System | Uploads and downloads objects |
| Platform Operator | Person | Manages lifecycle and monitors repair |
| Distributed Object Storage Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Storage Client | Distributed Object Storage Platform | Creates buckets and accesses objects |
| 2 | Platform Operator | Distributed Object Storage Platform | Manages policy and repairs |

## C2 — Container

</div>

![C2 — Distributed Object Storage Platform](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Object API Gateway | Go Service | Authorizes requests and routes metadata |
| Metadata Service | Go Service | Commits manifests and versions |
| Metadata DB | Distributed KV / Consensus | Authoritative object namespace |
| Storage Coordinator | Go Service | Places and verifies parts |
| Storage Nodes | Distributed Block Store | Persist redundant chunks |
| Repair and Lifecycle Worker | Go Worker | Repairs and reclaims chunks |

**دلیل انتخاب معماری**

Gateway مجوز را بررسی و metadata partition بر bucket/key را پیدا می‌کند. Storage Coordinator parts را روی failure domainهای مستقل می‌نویسد و checksum ثبت می‌کند. Complete پس از تأیید تعداد replica لازم، manifest immutable و pointer نسخه را تراکنشی commit می‌کند. Repairer و lifecycle worker جدا هستند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Storage Client | Object API Gateway | Object operations / HTTPS |
| 2 | Platform Operator | Object API Gateway | Admin policy / HTTPS |
| 3 | Object API Gateway | Metadata Service | Object namespace / gRPC |
| 4 | Metadata Service | Metadata DB | Metadata transaction / gRPC |
| 5 | Object API Gateway | Storage Coordinator | Streams object or range / gRPC |
| 6 | Storage Coordinator | Storage Nodes | Writes or reads fragments / gRPC |
| 7 | Storage Coordinator | Metadata Service | Reports durable part / gRPC |
| 8 | Repair and Lifecycle Worker | Metadata Service | Reads manifests / gRPC |
| 9 | Repair and Lifecycle Worker | Storage Coordinator | Repairs or deletes / gRPC |

## C3 — Component

Container انتخاب‌شده `Metadata Service`.

</div>

![C3 — Distributed Object Storage Platform](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Metadata Handler | Go | Handles namespace requests |
| Object Version Service | Go | Coordinates completion and visibility |
| Durability Guard | Go | Requires verified placements |
| Manifest Builder | Go | Builds immutable manifest |
| Metadata Repository | Go / KV Client | CAS commits object version |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Object API Gateway | Metadata Handler | gRPC |
| 2 | Metadata Handler | Object Version Service | Completes upload |
| 3 | Storage Coordinator | Metadata Handler | Reports verified parts |
| 4 | Object Version Service | Durability Guard | Validates placements |
| 5 | Durability Guard | Metadata Repository | Loads part metadata |
| 6 | Object Version Service | Manifest Builder | Builds manifest |
| 7 | Object Version Service | Metadata Repository | Commits pointer |
| 8 | Metadata Repository | Metadata DB | Transaction |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Durability Guard`. کلاس `DurabilityGuard` مسئول رفتار اصلی آن است.

</div>

![C4 — Distributed Object Storage Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DurabilityGuard` | class | Checks independent failure domains |
| `PartReceipt` | class | Verified fragment receipts |
| `PlacementPolicy` | class | Durability threshold |
| `Verification` | class | Result |

## طراحی دیتابیس — ERD

</div>

![ERD — Distributed Object Storage Platform](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `BUCKET` | Namespace |
| `OBJECT_VERSION` | Committed object |
| `UPLOAD` | Temporary upload |
| `PART` | Verified part |
| `MANIFEST` | Durable immutable reference |

**قیدهای مهم داده**

مدل منطقی KV با تراکنش metadata. تنها پس از کافی بودن placementها manifest commit می‌شود. object pointer معتبر باید به manifest آماده ارجاع دهد.

**API پیشنهادی**

`POST /buckets/{bucket}/uploads`، `PUT /uploads/{id}/parts/{n}`، `POST /uploads/{id}:complete`، `GET /buckets/{bucket}/objects/{key}` با `Range` و `version_id`.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | پس از crash در complete، request ID نتیجه commit یا وضعیت upload را بازیابی کند. metadata pointer فقط به manifest آماده اشاره کند. حذف فیزیکی بعد از tombstone، کنترل reference نسخه و grace period انجام شود. |
| Security / Privacy | policy bucket، credential محدود، TLS و رمزنگاری object. tenant isolation در مسیر metadata و placement. signed URL محدود به عملیات و key. |
| Observability / Testing | replica/fragment کمبود، checksum mismatch، repair backlog، metadata latency و range throughput. تست از دست‌رفتن disk/zone، multipart ناقص و bit corruption. |
| Scalability / Trade-off | سه replica هزینه و تعمیر ساده‌تری دارد. erasure coding فضای کمتر اما CPU، read amplification و repair پیچیده‌تر دارد. انتخاب بر workload و failure domain است. |

## سؤال تکمیلی Technical Team Lead

اگر همه partها روی دیسک باشند ولی manifest commit نشده باشد، GET باید فایل را برگرداند؟

**پاسخ پیشنهادی**

GET فقط نسخه commit‌شده را می‌بیند. partهای آماده هنوز object قابل انتشار محسوب نمی‌شوند. upload با همان شناسه تکمیل یا بعد از TTL پاک می‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

ابتدا نسخه ساده با replication و chaos test. بعد از اثبات repair و benchmark، erasure coding برای داده سرد با مهاجرت مرحله‌ای.

[بازگشت به فهرست](../../README.md)

</div>
