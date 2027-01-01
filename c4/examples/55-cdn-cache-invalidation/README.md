<div dir="rtl">

# 55 — CDN Cache Invalidation Platform

**پلتفرم توزیع و ابطال کش CDN** — Edge delivery, purge propagation, origin protection

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

سایت‌ها محتوای cacheable را در Edge چند منطقه منتشر می‌کنند. تغییر محتوا باید ابطال محدود به path/key/tag داشته باشد و origin از cache miss storm محافظت شود.

### مرز سامانه

طراحی origin application و cacheability محتوای حساس بر عهده مالک origin است.

### نیازمندی‌های عملکردی

- تعریف cache policy و origin scoped
- انتشار purge request با generation و target match
- توزیع event و acknowledgement edge
- request coalescing، TTL و مشاهده purge coverage

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 2M GET/s جهانی، 1,000 purge/s پیک. hit ratio هدف 98%، در حالت steady حدود 40k origin GET/s. |
| SLO | p95 edge hit زیر 25ms نزدیک کاربر. p99 purge در edge متصل زیر 10s. Availability edge هدف 99.99%. |
| Core Invariant | edge پس از پردازش purge generation نباید نسخه invalidate‌شده را دوباره serve کند. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Edge Cache Node`، C4 برای `Cache Generation Guard`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — CDN Cache Invalidation Platform](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Public Client | External System | Fetches cacheable content |
| Site Operator | Person | Requests scoped purge |
| Origin Server | External System | Provides canonical objects |
| CDN Cache Invalidation Platform | Software System | Edge delivery, purge propagation, origin protection |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Public Client | CDN Cache Invalidation Platform | Fetches content |
| 2 | Site Operator | CDN Cache Invalidation Platform | Manages policy and purge |
| 3 | CDN Cache Invalidation Platform | Origin Server | Fetches origin on miss |

### C2 — Container Diagram

</div>

![C2 — CDN Cache Invalidation Platform](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| CDN Control API | Go Service | Policy and purge intent |
| CDN Metadata DB | PostgreSQL | Zones and generations |
| Purge Event Stream | Kafka | Durable regional events |
| Regional Purge Distributor | Go Worker | Delivers and tracks ack |
| Edge Cache Node | Go Service | Serves cache and fills |
| Edge Cache Store | Local SSD / RAM | Cached payload and epochs |

#### تصمیم و مسیر طراحی

- purge request selector و generation در control commit شود.
- edge tombstone را قبل از ack اعمال کند. fetch شروع‌شده قبل از generation حق ذخیره مقدار قدیمی ندارد.
- miss هم‌زمان یک key coalesce و origin rate-limit شود. unconnected edge طبق staleness policy رفتار کند.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Site Operator | CDN Control API | Purge / HTTPS |
| 2 | CDN Control API | CDN Metadata DB | Commits scoped generation / SQL |
| 3 | CDN Metadata DB | Purge Event Stream | Outbox / CDC |
| 4 | Purge Event Stream | Regional Purge Distributor | Consumes / Kafka |
| 5 | Regional Purge Distributor | Edge Cache Node | Delivers purge / gRPC |
| 6 | Regional Purge Distributor | CDN Metadata DB | Records ack / SQL |
| 7 | Public Client | Edge Cache Node | GET / HTTPS |
| 8 | Edge Cache Node | Edge Cache Store | Reads or writes / local KV |
| 9 | Edge Cache Node | Origin Server | Coalesced fetch / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Edge Cache Node`.

</div>

![C3 — CDN Cache Invalidation Platform](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| HTTP Edge Handler | Go | Resolves cache key |
| Cache Generation Guard | Go | Rejects stale content and fills |
| Cache Reader | Go | Reads cached payload |
| Origin Fetcher | HTTP Client | Coalesces miss |
| Purge Listener | Go | Applies generation tombstone |
| Edge Cache Repository | Go | Atomically stores values and versions |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Public Client | HTTP Edge Handler | HTTPS |
| 2 | HTTP Edge Handler | Cache Reader | Reads candidate |
| 3 | Cache Reader | Edge Cache Repository | Loads payload |
| 4 | HTTP Edge Handler | Cache Generation Guard | Checks generation |
| 5 | HTTP Edge Handler | Origin Fetcher | Fetches on miss |
| 6 | Origin Fetcher | Origin Server | HTTPS |
| 7 | Origin Fetcher | Cache Generation Guard | Validates in-flight fill |
| 8 | Regional Purge Distributor | Purge Listener | gRPC |
| 9 | Purge Listener | Edge Cache Repository | Applies tombstone |
| 10 | Cache Generation Guard | Edge Cache Repository | CAS stores valid fill |
| 11 | Edge Cache Repository | Edge Cache Store | Local KV |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Cache Generation Guard`. نوع `CacheGenerationGuard` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — CDN Cache Invalidation Platform](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CacheGenerationGuard` | class | Checks purge watermark |
| `OriginFill` | class | In-flight fetch |
| `CacheState` | class | Edge state |
| `CacheKey` | class | Canonical key |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `CacheGenerationGuard` | `OriginFill` | checks |
| `CacheGenerationGuard` | `CacheState` | compares |
| `OriginFill` | `CacheKey` | addresses |

### ERD — Logical Data Model

</div>

![ERD — CDN Cache Invalidation Platform](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `ZONE` | `PK id`, `tenant_id`, `origin_ref`, `policy_version` | Cache namespace |
| `PURGE_REQUEST` | `PK id`, `FK zone_id`, `UQ operation_id`, `generation`, `selector`, `state` | Purge command |
| `EDGE_ACK` | `PK purge_id + edge_id`, `FK purge_id`, `applied_at`, `state` | Coverage |
| `CACHE_ENTRY` | `PK zone_id + key`, `FK zone_id`, `generation`, `etag`, `expires_at` | Logical edge entry |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `ZONE` | `PURGE_REQUEST` | 1 : 0..* |
| `PURGE_REQUEST` | `EDGE_ACK` | 1 : 0..* |
| `ZONE` | `CACHE_ENTRY` | 1 : 0..* |

#### قیود داده و مرز سازگاری

purge generation per zone صعودی و selector scope معتبر. fill با fetching epoch قدیمی پس از purge رد شود. cache key شامل vary مجاز.

### قراردادهای API و Integration

`POST /zones/{id}/purges`، `GET /purges/{id}`، `PUT /zones/{id}/cache-policy`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر regional edge قطع باشد، purge ack pending می‌ماند. هنگام reconnect نسل missing را با snapshot sync می‌گیرد و cache stale طبق policy bypass می‌شود. |
| Security / Privacy | origin access scoped، purge ACL zone، جلوگیری cache poisoning و key confusion، TLS. |
| SLIs & Monitoring | purge lag و uncovered edge، origin burst، hit ratio، stale fill reject و error per region. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| fill vs purge | fill قدیمی پس از purge ذخیره نشود. |
| regional disconnect | edge به صورت policy stale یا bypass محدود رفتار کند. |
| origin burst | purge محبوب باعث عبور rate budget نشود. |

### سؤال دفاع معماری Technical Team Lead

چرا حذف کلید cache با purge کافی نیست؟

**پاسخ پیشنهادی**

fetch قدیمی ممکن است هم‌زمان در حال اجرا باشد. generation guard مانع ذخیره یا serve دوباره همان نسخه می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Versioned purge with edge-local guard and origin coalescing

ابطال دقیق با کاهش origin overload.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
