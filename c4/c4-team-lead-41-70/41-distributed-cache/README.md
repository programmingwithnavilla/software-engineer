<div dir="rtl">

# 41 — Distributed Cache Platform

**پلتفرم کش توزیع‌شده سازمانی** — Cache invalidation, hot key, shard ownership

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

چند سرویس سازمانی داده‌های پرتکرار را از cache مشترک می‌خوانند. سامانه باید انقضا، invalidation نسخه‌دار، جابه‌جایی shard و فشار کلیدهای داغ را مدیریت کند.

### مرز سامانه

منطق ذخیره authoritative و consistency دیتابیس کسب‌وکار خارج از محدوده cache است.

### نیازمندی‌های عملکردی

- GET/MGET/SET با TTL و namespace
- حذف یا invalidation با version قابل مقایسه
- توزیع shard و تغییر membership به صورت نسخه‌دار
- سهمیه حافظه و گزارش hit/miss هر tenant

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 250,000 GET/s و 35,000 SET/Invalidate/s در پیک. با payload میانگین 2 KB، ترافیک Read حدود 500 MB/s است. |
| SLO | p99 GET hit زیر 4ms در منطقه. Availability مسیر cache هدف 99.99%. p99 انتشار invalidation زیر 2s. |
| Core Invariant | نسخه قدیمی نمی‌تواند مقدار جدیدتر یا tombstone فعال را overwrite کند. cache مرجع قطعی داده کسب‌وکار نیست. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Cache Router`، C4 برای `Version Guard`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Distributed Cache Platform](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Product Services | External System | Read and populate cache |
| Source Databases | External System | Publish committed changes |
| Platform Operator | Person | Manages tenant and shards |
| Distributed Cache Platform | Software System | Cache invalidation, hot key, shard ownership |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Product Services | Distributed Cache Platform | Reads and populates cache |
| 2 | Source Databases | Distributed Cache Platform | Publishes versioned changes |
| 3 | Platform Operator | Distributed Cache Platform | Manages topology |

### C2 — Container Diagram

</div>

![C2 — Distributed Cache Platform](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Cache Router | Go Service | Routes keys and checks versions |
| Cache Shard | Redis-compatible | Values and tombstones |
| Topology Controller | Go Service | Publishes ownership epoch |
| Topology DB | Consensus KV | Shard mapping and tenants |
| Invalidation Worker | Go Worker | Consumes source change events |
| Change Stream | Kafka | Durable invalidation events |

#### تصمیم و مسیر طراحی

- پذیرش GET مستقل از منبع و fill با sourceVersion در اسکریپت اتمیک. رویداد commit از CDC به tombstone نسخه‌دار تبدیل شود.
- در migration epoch جدید تنها پس از آماده‌بودن destination فعال شود. write با epoch نامعتبر retry شود.
- hot-key با request coalescing و budget tenant مدیریت شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Product Services | Cache Router | GET and SET / RESP |
| 2 | Cache Router | Cache Shard | Version-aware cache op / RESP |
| 3 | Cache Router | Topology Controller | Reads routing epoch / gRPC |
| 4 | Platform Operator | Topology Controller | Updates topology / HTTPS |
| 5 | Topology Controller | Topology DB | Commits ownership / gRPC |
| 6 | Source Databases | Change Stream | Publishes CDC events / Kafka |
| 7 | Change Stream | Invalidation Worker | Reads events / Kafka |
| 8 | Invalidation Worker | Cache Shard | Applies tombstone / RESP |

### C3 — Component Diagram

Container انتخاب‌شده `Cache Router`.

</div>

![C3 — Distributed Cache Platform](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Cache Protocol Handler | Go | Parses and authorizes namespace |
| Shard Resolver | Go | Resolves ownership epoch |
| Version Guard | Go | Prevents stale fills |
| Shard Client | Go | Executes atomic cache script |
| Admission Policy | Go | Limits hot-key and tenant load |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Product Services | Cache Protocol Handler | RESP |
| 2 | Cache Protocol Handler | Admission Policy | Checks admission |
| 3 | Cache Protocol Handler | Shard Resolver | Resolves shard |
| 4 | Shard Resolver | Topology Controller | gRPC |
| 5 | Cache Protocol Handler | Version Guard | Validates write version |
| 6 | Version Guard | Shard Client | CAS or tombstone |
| 7 | Cache Protocol Handler | Shard Client | Reads value |
| 8 | Shard Client | Cache Shard | RESP |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Version Guard`. نوع `VersionGuard` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Distributed Cache Platform](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `VersionGuard` | class | Compares cache versions |
| `EntryVersion` | class | Authoritative cache version |
| `CacheUpdate` | class | Incoming fill |
| `WriteDecision` | class | CAS decision |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `VersionGuard` | `EntryVersion` | reads |
| `VersionGuard` | `CacheUpdate` | compares |
| `VersionGuard` | `WriteDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Distributed Cache Platform](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `NAMESPACE` | `PK id`, `tenant_id`, `memory_limit`, `policy_version` | Tenant namespace |
| `SHARD_MAP` | `PK namespace_id + epoch`, `FK namespace_id`, `shard_id`, `state` | Ownership map |
| `CACHE_ENTRY` | `PK namespace_id + key`, `FK namespace_id`, `source_version`, `expires_at`, `kind`, `value_ref` | Logical cache entry |
| `INVALIDATION_CURSOR` | `PK source_partition`, `last_offset`, `observed_at` | Replay progress |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `NAMESPACE` | `SHARD_MAP` | 1 : 0..* |
| `NAMESPACE` | `CACHE_ENTRY` | 1 : 0..* |

#### قیود داده و مرز سازگاری

CAS نسخه منبع، tombstone با TTL متناسب با حداکثر lateness، key prefix tenant و fencing ownership. CACHE_ENTRY مدل منطقی حافظه است.

### قراردادهای API و Integration

Protocol RESP: `GET namespace:key`، `MGET`، `SET namespace:key version ttl payload` (نسخه‌دار) و CDC event `Invalidate(key,sourceVersion,eventId)`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | هنگام سقوط shard، Router epoch را refresh می‌کند. در miss از منبع طبق budget خوانده می‌شود و fill قدیمی با tombstone/version رد می‌شود. |
| Security / Privacy | ACL namespace و سقف payload، حذف داده شخصی از key و log، secret اختصاصی اتصال. |
| SLIs & Monitoring | p99 hit/miss، eviction rate، hot key saturation، invalidation lag و stale-fill reject. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| race fill/invalidate | نسخه 12 پس از tombstone 13 رد شود. |
| shard migration | قطع owner قدیمی باعث پذیرش write با epoch قدیمی نشود. |
| peak load | 250k hit/s با p99 ≤ 4ms و بدون عبور budget tenant. |

### سؤال دفاع معماری Technical Team Lead

اگر CDC با چند ثانیه تأخیر برسد، cache چطور درست می‌ماند؟

**پاسخ پیشنهادی**

بین commit و invalidation امکان staleness در بودجه تعریف‌شده وجود دارد. برای تصمیم حساس منبع authoritative خوانده شود. tombstone جلوی بازگشت نسخه‌های قدیمی بعد از invalidation را می‌گیرد.

### Architecture Decision Record

**تصمیم محوری** — Versioned cache-aside with tombstones

کاهش فشار منبع و حذف race stale-fill در محدوده version.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
