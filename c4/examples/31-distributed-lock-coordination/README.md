<div dir="rtl">

# 31 — Distributed Lock and Lease Coordination

**سرویس هماهنگی قفل و Lease توزیع‌شده** — Linearizability، fencing و تحمل partition

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

Workerهای چند میزبان برای منابع مشترک به lease کوتاه‌مدت، تمدید و آزادسازی نیاز دارند. worker قدیمی پس از وقفه یا قطع شبکه نباید بتواند روی منبع حفاظت‌شده بنویسد.

**نیازمندی‌های عملکردی**

- گرفتن lock بر کلید منبع با TTL، owner و fencing token صعودی.
- renew و release فقط توسط دارنده معتبر و token درست.
- استعلام وضعیت و watch اختیاری. انقضای lease و واگذاری به مالک جدید.
- کنترل quota و محدودیت کلیدهای داغ.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability write هدف 99.95% در حضور quorum. p95 acquire زیر 50ms در یک منطقه بدون contention.
- هیچ دو acquire موفق با lease فعال هم‌پوشان برای یک کلید صادر نشود. downstream token قدیمی را رد کند.
- RTO تغییر leader هدف 10s در خرابی تک replica.
- بار پیک تمرینی 6,000 Read/s برای استعلام وضعیت (linearizable) و 30,000 Write/s برای acquire/renew/release پذیرفته‌شده در log.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Consensus Node`، نمودار Class برای `Lease Transition Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Distributed Lock and Lease Coordination](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Worker Services | External System | Acquire and renew resource leases |
| Protected Resource | External System | Validates fencing tokens |
| Distributed Lock and Lease Coordination | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Worker Services | Distributed Lock and Lease Coordination | Acquires, renews and releases lease |
| 2 | Distributed Lock and Lease Coordination | Worker Services | Returns fencing token |
| 3 | Worker Services | Protected Resource | Performs fenced operation |

## C2 — Container

</div>

![C2 — Distributed Lock and Lease Coordination](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Lease API | Go Service | Validates namespace and routes key |
| Consensus Node | Go Service | Replicated linearizable lease state |
| Consensus Storage | WAL and Snapshots | Durable log and token history |
| Watch API | Go Service | Streams committed changes |

**دلیل انتخاب معماری**

API کلید را به consensus shard ثابت route می‌کند. Leader هر تغییر را از طریق quorum commit می‌کند. انتقال نسل و token durable است. کاربر lease را دوره‌ای renew می‌کند. منبع مقصد در تراکنش خود fencing token را کنترل می‌کند. برای کلید واحد، ترتیب توسط یک shard authoritative تعیین می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Worker Services | Lease API | Acquire and renew / gRPC |
| 2 | Lease API | Consensus Node | Routes command to leader / gRPC |
| 3 | Consensus Node | Consensus Storage | Replicates WAL per node |
| 4 | Watch API | Consensus Node | Reads committed state / gRPC |
| 5 | Worker Services | Watch API | Watches lease events / SSE |
| 6 | Worker Services | Protected Resource | Fenced write / gRPC |

## C3 — Component

Container انتخاب‌شده `Consensus Node`.

</div>

![C3 — Distributed Lock and Lease Coordination](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Consensus Handler | Go | Receives replicated command |
| Lease State Machine | Go | Applies ordered state transitions |
| Lease Transition Policy | Go | Validates ownership and expiry |
| Fencing Allocator | Go | Advances durable token |
| Log Repository | Go | Persists log and snapshots |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Lease API | Consensus Handler | Command / gRPC |
| 2 | Consensus Handler | Log Repository | Writes committed log |
| 3 | Consensus Handler | Lease State Machine | Applies committed command |
| 4 | Lease State Machine | Lease Transition Policy | Checks ownership |
| 5 | Lease State Machine | Fencing Allocator | Allocates new generation |
| 6 | Lease State Machine | Log Repository | Saves snapshot |
| 7 | Log Repository | Consensus Storage | Disk WAL |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Lease Transition Policy`. کلاس `LeaseTransitionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Distributed Lock and Lease Coordination](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `LeaseTransitionPolicy` | class | Checks ownership and expiry |
| `LeaseState` | class | Authoritative lease state |
| `LeaseCommand` | class | Replicated input |
| `LeaseResult` | class | Deterministic outcome |

## طراحی دیتابیس — ERD

</div>

![ERD — Distributed Lock and Lease Coordination](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `LOCK_STATE` | Consensus state |
| `LEASE_OPERATION` | Dedup result |
| `RESOURCE_FENCE` | Persisted by protected resource |

**قیدهای مهم داده**

ERD مدل منطقی state machine است، نه الزام SQL. token برای یک key پس از انقضا بازنشانی نمی‌شود. RESOURCE_FENCE در سامانه مقصد مستقل و به‌صورت اتمیک با اثر نهایی کنترل می‌شود.

**API پیشنهادی**

`POST /locks/{key}:acquire` با request_id، `POST /locks/{key}:renew`، `POST /locks/{key}:release`، `GET /locks/{key}`. conflict برای دارنده دیگر.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در minority partition عملیات write جدید fail شود. بعد از leader election، lease expiration با semantics زمان تعریف‌شده و حفظ safety ادامه یابد. pause طولانی worker توسط downstream fencing مهار شود. |
| Security / Privacy | احراز هویت service، namespace isolation و محدودیت TTL/key. token برای کنترل ترتیب است و باید همراه با مجوز منبع اعتبارسنجی شود. |
| Observability / Testing | quorum health، leader election، renew latency، contention و stale token rejects. تست pause worker، partition شبکه و clock skew. |
| Scalability / Trade-off | واگذاری فوری در partition باعث ضعیف شدن تضمین اختصاصی قفل می‌شود. در این طراحی availability write تابع quorum است و تنها برای عملیات واقعاً نیازمند lock استفاده می‌شود. |

## سؤال تکمیلی Technical Team Lead

اگر Worker A بعد از پایان lease و گرفتن lock توسط B بیدار شود چه می‌شود؟

**پاسخ پیشنهادی**

B token بزرگ‌تر دارد. مقصد پس از مشاهده token جدید، token قدیمی A را رد می‌کند. برای جلوگیری از side effect در زمان گذار نیز مقصد باید قرارداد fencing و اعتبار نسل را اعمال کند.

**برنامه اجرا و مسئولیت تیم‌ها**

سرویس lock با SDK استاندارد و مثال fencing به تیم‌ها عرضه شود. ابتدا تست fault injection و سپس workloadهای غیرحساس.

[بازگشت به فهرست](../../README.md)

</div>
