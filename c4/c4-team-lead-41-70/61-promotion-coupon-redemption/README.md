<div dir="rtl">

# 61 — Promotion and Coupon Redemption

**موتور تخفیف و مصرف کوپن** — Rule composition, redemption caps, deterministic pricing

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

فروشگاه چند کانال باید تخفیف‌های مشروط، کوپن یک‌بارمصرف و سقف مصرف کمپین را در checkout ارزیابی کند و مبلغ نهایی را روی نسخه قواعد ثابت ثبت کند.

### مرز سامانه

نهایی‌سازی سفارش و عملیات پرداخت در سرویس checkout باقی می‌ماند.

### نیازمندی‌های عملکردی

- انتشار promotion با eligibility و effective window
- Quote تخفیف بر basket و ترتیب stacking مصوب
- رزرو مصرف coupon/campaign با expiry و idempotency
- commit یا release پس از نتیجه قطعی سفارش

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 50,000 pricing check/s و 8,000 redemption reserve/s در پیک فروش. |
| SLO | p95 pricing زیر 50ms برای سبد تا 100 قلم. p95 reserve زیر 120ms. Availability check هدف 99.99%. |
| Core Invariant | تعداد redeem قطعی و hold معتبر از cap عبور نکند. تخفیف و rounding با rule version ثابت باشد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Pricing API`، C4 برای `Discount Composition Engine`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Promotion and Coupon Redemption](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Checkout Service | External System | Checks discounts and reserves coupon |
| Marketing Manager | Person | Configures promotion policy |
| Promotion and Coupon Redemption | Software System | Rule composition, redemption caps, deterministic pricing |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Checkout Service | Promotion and Coupon Redemption | Quotes and consumes promotion |
| 2 | Marketing Manager | Promotion and Coupon Redemption | Publishes rules and campaign limits |

### C2 — Container Diagram

</div>

![C2 — Promotion and Coupon Redemption](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Promotion Control API | Spring Boot | Approves promotion versions |
| Pricing API | Java Service | Calculates deterministic discounts |
| Rule Snapshot Cache | Redis | Immutable active rules |
| Redemption Service | Java Service | Atomic coupon holds |
| Promotion DB | PostgreSQL | Rules and usage counters |
| Expiry Worker | Java Worker | Releases expired hold |

#### تصمیم و مسیر طراحی

- قواعد eligible با order و stacking ثابت روی basket محاسبه شود.
- Quote امضاشده روی basket hash، rule version و expiry صادر و هنگام reserve پذیرفته‌شده ذخیره شود.
- Redemption reserve شرط cap و idempotency را اتمیک بررسی کند. commit قطعی یا release انجام شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Marketing Manager | Promotion Control API | Manage promotions / HTTPS |
| 2 | Promotion Control API | Promotion DB | Commits rule / SQL |
| 3 | Promotion Control API | Rule Snapshot Cache | Publishes snapshot / RESP |
| 4 | Checkout Service | Pricing API | Quote / HTTPS |
| 5 | Pricing API | Rule Snapshot Cache | Reads rules / RESP |
| 6 | Checkout Service | Redemption Service | Reserve or commit / HTTPS |
| 7 | Redemption Service | Promotion DB | Atomic usage change / SQL |
| 8 | Expiry Worker | Promotion DB | Releases hold / SQL |

### C3 — Component Diagram

Container انتخاب‌شده `Pricing API`.

</div>

![C3 — Promotion and Coupon Redemption](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Pricing Handler | Java | Validates basket context |
| Rule Loader | Java | Loads versioned rules |
| Eligibility Filter | Java | Checks applicable promotion |
| Discount Composition Engine | Java | Applies stacking and precedence |
| Rounding Allocator | Java | Balances discount lines |
| Quote Token Issuer | Java | Signs price and rule snapshot |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Checkout Service | Pricing Handler | HTTPS |
| 2 | Pricing Handler | Rule Loader | Loads active rules |
| 3 | Rule Loader | Rule Snapshot Cache | RESP |
| 4 | Pricing Handler | Eligibility Filter | Evaluates eligibility |
| 5 | Eligibility Filter | Discount Composition Engine | Eligible rules |
| 6 | Discount Composition Engine | Rounding Allocator | Allocates net discount |
| 7 | Pricing Handler | Quote Token Issuer | Signs immutable quote |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Discount Composition Engine`. نوع `DiscountCompositionEngine` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Promotion and Coupon Redemption](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DiscountCompositionEngine` | class | Applies deterministic stacking |
| `PromotionRule` | class | Pinned rule |
| `Basket` | class | Pricing input |
| `DiscountPlan` | class | Auditable quote |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `DiscountCompositionEngine` | `PromotionRule` | applies |
| `DiscountCompositionEngine` | `Basket` | evaluates |
| `DiscountCompositionEngine` | `DiscountPlan` | returns |

### ERD — Logical Data Model

</div>

![ERD — Promotion and Coupon Redemption](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `PROMOTION_VERSION` | `PK id`, `campaign_id`, `version`, `rule_digest`, `starts_at`, `ends_at` | Approved rule |
| `COUPON` | `PK id`, `FK promotion_version_id`, `code_hash`, `cap` | Coupon |
| `CAP_BUCKET` | `PK id`, `FK promotion_version_id`, `used`, `reserved`, `limit_value`, `period` | Campaign constraint |
| `REDEMPTION` | `PK id`, `FK coupon_id`, `FK bucket_id`, `UQ operation_id`, `state`, `expires_at` | Usage hold |
| `PRICE_QUOTE` | `PK id`, `rule_version_ref`, `basket_hash`, `discount_minor`, `expires_at` | Accepted pinned quote |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `PROMOTION_VERSION` | `COUPON` | 1 : 0..* |
| `PROMOTION_VERSION` | `CAP_BUCKET` | 1 : 0..* |
| `COUPON` | `REDEMPTION` | 1 : 0..* |
| `CAP_BUCKET` | `REDEMPTION` | 1 : 0..* |

#### قیود داده و مرز سازگاری

شرط used+reserved ≤ cap در یک تراکنش. coupon single-use قید unique active/customer مناسب. quote hash و نسخه قواعد در سفارش pin. Quote به صورت token امضاشده بدون write هر بار صادر و snapshot هنگام reserve پذیرفته‌شده ذخیره می‌شود.

### قراردادهای API و Integration

`POST /promotions:quote`، `POST /redemptions:reserve`، `POST /redemptions/{id}:commit`، `POST /redemptions/{id}:release`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر checkout بعد از reserve قطع شود، hold به expiry می‌رسد یا نتیجه سفارش استعلام می‌شود. release و commit رقابتی با state CAS حل می‌شوند. |
| Security / Privacy | code hash و rate limit probe، کنترل نقش publish، ACL tenant و audit manual override. |
| SLIs & Monitoring | quote mismatch، reserve conflict، cap overshoot invariant، expiry lag و p95 pricing. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| concurrent last coupon | حداکثر یک reserve موفق. |
| rule change | quote پذیرفته قبل از expiry طبق policy نسخه قبلی محاسبه شود. |
| peak | 50k quotes/s p95≤50ms. |

### سؤال دفاع معماری Technical Team Lead

آیا می‌توان قبل از تأیید سفارش مصرف coupon را قطعی کرد؟

**پاسخ پیشنهادی**

رزرو موقت مناسب‌تر است. پس از نتیجه قطعی سفارش commit یا release انجام می‌شود تا مصرف بی‌دلیل و overshoot رخ ندهد.

### Architecture Decision Record

**تصمیم محوری** — Deterministic rule pricing with transactional redemption hold

قیمت منطقی و جلوگیری از مصرف بیش از سقف.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
