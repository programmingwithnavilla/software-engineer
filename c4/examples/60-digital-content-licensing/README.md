<div dir="rtl">

# 60 — Digital Content Licensing Platform

**سامانه مجوز مصرف محتوای دیجیتال** — Rights windows, regional entitlement, revocation

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

یک پلتفرم رسانه باید تعیین کند هر کاربر در منطقه، بازه زمانی و دستگاه مشخص حق دسترسی به محتوای دارای قرارداد را دارد و license کوتاه‌عمر ارائه دهد.

### مرز سامانه

تحویل فایل رسانه و رمزنگاری player خارج از سرویس تصمیم license است.

### نیازمندی‌های عملکردی

- ثبت قرارداد حقوق محتوا با territory و window و device limit
- بررسی entitlement کاربر و وضعیت قرارداد
- صدور license token bound به content/session و expiry
- ابطال و گزارش usage policy violation

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 120,000 check/s و 8,000 license issue/s پیک. snapshot policy برای catalog بزرگ در چند region. |
| SLO | p95 license decision زیر 60ms. Availability هدف 99.99%. تغییر حساس policy در مسیر authoritative معتبر باشد. |
| Core Invariant | license فقط در محدوده window، territory و entitlement معتبر صادر شود و expiry از پایان حقوق عبور نکند. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `License API`، C4 برای `Rights Decision Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Digital Content Licensing Platform](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Playback Application | External System | Requests playback license |
| Rights Manager | Person | Manages content rights |
| Subscription Provider | External System | Supplies user entitlement |
| Digital Content Licensing Platform | Software System | Rights windows, regional entitlement, revocation |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Playback Application | Digital Content Licensing Platform | Requests licensed playback |
| 2 | Rights Manager | Digital Content Licensing Platform | Publishes rights windows |
| 3 | Digital Content Licensing Platform | Subscription Provider | Checks entitlement |

### C2 — Container Diagram

</div>

![C2 — Digital Content Licensing Platform](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Rights Control API | Spring Boot | Manages approved rights policy |
| Rights DB | PostgreSQL | Contract versions and issuance |
| Policy Snapshot Cache | Redis | Fast rights lookup |
| License API | Go Service | Issues scoped license |
| License Audit Worker | Go Worker | Aggregates access events |

#### تصمیم و مسیر طراحی

- rights و entitlement روی region/window و scope اجتناب از stale حساس بررسی شود.
- token با content/session و expiry محدود امضا شود. issuance metadata audit شود.
- پخش‌کننده renewal در پایان TTL انجام دهد. revocation فوری در صورت نیاز با introspection محدود و policy روشن.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Rights Manager | Rights Control API | Updates contract / HTTPS |
| 2 | Rights Control API | Rights DB | Commits policy / SQL |
| 3 | Rights Control API | Policy Snapshot Cache | Publishes snapshot / RESP |
| 4 | Playback Application | License API | License request / HTTPS |
| 5 | License API | Policy Snapshot Cache | Reads policy / RESP |
| 6 | License API | Subscription Provider | Checks entitlement / HTTPS |
| 7 | License API | Rights DB | Records issuance / SQL |
| 8 | License Audit Worker | Rights DB | Reads usage records / SQL |

### C3 — Component Diagram

Container انتخاب‌شده `License API`.

</div>

![C3 — Digital Content Licensing Platform](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| License Handler | Go | Authenticates session |
| Rights Loader | Go | Loads applicable rights version |
| Entitlement Adapter | HTTP Client | Checks user eligibility |
| Rights Decision Policy | Go | Evaluates window and region |
| License Issuer | Go | Signs short-lived license |
| Issuance Repository | Go / SQL | Records unique license |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Playback Application | License Handler | HTTPS |
| 2 | License Handler | Rights Loader | Loads rights |
| 3 | Rights Loader | Policy Snapshot Cache | RESP |
| 4 | License Handler | Entitlement Adapter | Checks subscription |
| 5 | Entitlement Adapter | Subscription Provider | HTTPS |
| 6 | License Handler | Rights Decision Policy | Evaluates access |
| 7 | Rights Decision Policy | License Issuer | Approved scoped token |
| 8 | License Issuer | Issuance Repository | Records issuance |
| 9 | Issuance Repository | Rights DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Rights Decision Policy`. نوع `RightsDecisionPolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Digital Content Licensing Platform](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `RightsDecisionPolicy` | class | Checks rights constraints |
| `RightsWindow` | class | Contract scope |
| `PlaybackContext` | class | Access context |
| `LicenseDecision` | class | Bound license |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `RightsDecisionPolicy` | `RightsWindow` | applies |
| `RightsDecisionPolicy` | `PlaybackContext` | checks |
| `RightsDecisionPolicy` | `LicenseDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Digital Content Licensing Platform](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `CONTENT_RIGHT` | `PK id`, `content_id`, `version`, `territory`, `starts_at`, `ends_at`, `state` | Rights window |
| `LICENSE` | `PK id`, `FK right_id`, `user_ref`, `session_ref`, `expires_at`, `state` | Issued license |
| `LICENSE_EVENT` | `PK event_id`, `FK license_id`, `kind`, `observed_at` | Audit event |
| `RIGHTS_REVOCATION` | `PK id`, `FK right_id`, `generation`, `effective_at` | Revocation policy |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `CONTENT_RIGHT` | `LICENSE` | 1 : 0..* |
| `LICENSE` | `LICENSE_EVENT` | 1 : 0..* |
| `CONTENT_RIGHT` | `RIGHTS_REVOCATION` | 1 : 0..* |

#### قیود داده و مرز سازگاری

expiry حداکثر min(session TTL, rights ends_at). rights version در license ثبت شود. revocation نیازمند قرارداد زمان اعتبار/بررسی player است.

### قراردادهای API و Integration

`POST /licenses`، `GET /rights/{content_id}`، `POST /rights/{id}:publish`، `POST /licenses/{id}:revoke`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر entitlement provider timeout بدهد، license جدید برای حق حساس صادر نمی‌شود. session قبلی طبق مدت محدود token و policy معتبر رفتار می‌کند. |
| Security / Privacy | signed token با audience، user/session binding، TLS، حفظ privacy region و license key protection. |
| SLIs & Monitoring | license denial reason، rights freshness، token expiry mismatch، entitlement latency و revoke lag. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| window close | license جدید یا expiry بعد از پایان rights صادر نشود. |
| region mismatch | access رد شود. |
| load | 8k issue/s با p95 ≤60ms. |

### سؤال دفاع معماری Technical Team Lead

دارنده license در ثانیه آخر حقوق محتوا چه مدت مجوز می‌گیرد؟

**پاسخ پیشنهادی**

expiry از پایان window فراتر نمی‌رود. مدت token با سقف rights و TTL مصوب محدود می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Short-lived scoped licenses from versioned rights policy

کنترل قرارداد و مسیر پخش مستقل در بازه کوتاه.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
