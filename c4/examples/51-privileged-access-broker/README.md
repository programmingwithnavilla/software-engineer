<div dir="rtl">

# 51 — Privileged Access Session Broker

**درگاه دسترسی ممتاز و نشست مدیریتی** — JIT access, session fencing, audit

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

مدیر عملیاتی باید به محیط حساس برای مدت محدود و پس از تأیید دسترسی داشته باشد. سامانه نشست مدیریتی را واسطه‌گری و فعالیت را ثبت کند.

### مرز سامانه

مدیریت هویت اصلی کاربر و فرمان‌های واقعی سیستم مقصد خارج از broker است.

### نیازمندی‌های عملکردی

- درخواست JIT access با justification و approval
- صدور session کوتاه‌عمر bound به کاربر و target
- proxy session با محدودیت فرمان/نقش و قطع فوری
- ثبت session timeline و audit review

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | پیک 2,000 session start/min و 30,000 نشست هم‌زمان. با 20 KB/s میانگین ترافیک نشست، data plane حدود 600 MB/s. |
| SLO | p95 start مجاز زیر 800ms در target سالم. p99 آغاز terminate زیر 3s. Availability کنترل دسترسی هدف 99.95%. |
| Core Invariant | session بدون approval معتبر یا پس از expiry/revoke اجازه فرمان تازه ندارد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Session Proxy`، C4 برای `Session Guard`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Privileged Access Session Broker](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Privileged Operator | Person | Requests controlled target session |
| Approver | Person | Approves access scope |
| Protected Target | External System | Receives proxied commands |
| Privileged Access Session Broker | Software System | JIT access, session fencing, audit |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Privileged Operator | Privileged Access Session Broker | Requests and uses privileged access |
| 2 | Approver | Privileged Access Session Broker | Approves or revokes |
| 3 | Privileged Access Session Broker | Protected Target | Proxies authorized session |

### C2 — Container Diagram

</div>

![C2 — Privileged Access Session Broker](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Access Control API | Spring Boot | Manages requests and approvals |
| Access DB | PostgreSQL | Approvals and session generations |
| Session Proxy | Go Service | Brokers target sessions |
| Audit Capture | Go Worker | Seals command metadata |
| Session Audit Store | Object Storage | Protected session evidence |

#### تصمیم و مسیر طراحی

- approval scope و expiry در DB ثبت و session epoch صادر شود.
- proxy پیش از شروع و فرمان حساس state معتبر را کنترل کند و revoke signal اتصال را ببندد.
- audit با حساسیت داده و state قابل اثبات بسته شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Privileged Operator | Access Control API | Requests access / HTTPS |
| 2 | Approver | Access Control API | Approves or revokes / HTTPS |
| 3 | Access Control API | Access DB | Commits approval / SQL |
| 4 | Privileged Operator | Session Proxy | Connects session / SSH over TLS |
| 5 | Session Proxy | Access DB | Checks epoch and expiry / SQL |
| 6 | Session Proxy | Protected Target | Scoped connection / SSH or TLS |
| 7 | Session Proxy | Audit Capture | Sends audit events / gRPC |
| 8 | Audit Capture | Session Audit Store | Writes evidence / HTTPS |

### C3 — Component Diagram

Container انتخاب‌شده `Session Proxy`.

</div>

![C3 — Privileged Access Session Broker](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Session Handler | Go | Authenticates connection |
| Session Guard | Go | Checks approval epoch and deadline |
| Target Bridge | Go | Proxies allowed commands |
| Audit Recorder | Go | Streams sanitized session events |
| Session State Client | Go / SQL | Reads authoritative session state |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Privileged Operator | Session Handler | SSH over TLS |
| 2 | Session Handler | Session Guard | Checks start and each sensitive action |
| 3 | Session Guard | Session State Client | Validates epoch |
| 4 | Session State Client | Access DB | SQL |
| 5 | Session Handler | Target Bridge | Starts authorized bridge |
| 6 | Target Bridge | Protected Target | SSH or TLS |
| 7 | Target Bridge | Audit Recorder | Records activity |
| 8 | Audit Recorder | Audit Capture | gRPC |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Session Guard`. نوع `SessionGuard` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Privileged Access Session Broker](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SessionGuard` | class | Enforces scope and expiration |
| `SessionState` | class | Current authorization |
| `Command` | class | Requested operation |
| `GuardDecision` | class | Authorization outcome |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `SessionGuard` | `SessionState` | checks |
| `SessionGuard` | `Command` | authorizes |
| `SessionGuard` | `GuardDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Privileged Access Session Broker](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `ACCESS_REQUEST` | `PK id`, `actor_id`, `target_id`, `scope`, `state` | Justification |
| `APPROVAL` | `PK id`, `FK request_id`, `approver_id`, `decision`, `expires_at` | Independent approval |
| `SESSION` | `PK id`, `FK request_id`, `epoch`, `expires_at`, `state` | JIT session |
| `AUDIT_CHUNK` | `PK session_id + sequence`, `FK session_id`, `object_uri`, `digest` | Session evidence |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `ACCESS_REQUEST` | `APPROVAL` | 1 : 0..* |
| `ACCESS_REQUEST` | `SESSION` | 1 : 0..* |
| `SESSION` | `AUDIT_CHUNK` | 1 : 0..* |

#### قیود داده و مرز سازگاری

approval و requester تفکیک شوند. epoch نشست پس از revoke صعودی. audit chunks sequence و checksum یکتا.

### قراردادهای API و Integration

`POST /access-requests`، `POST /access-requests/{id}/approve`، `POST /sessions`، `POST /sessions/{id}:terminate`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر state DB در مسیر فرمان حساس قابل دسترسی نباشد، proxy مطابق policy fail-closed می‌کند و جلسه را محدود یا terminate می‌نماید. |
| Security / Privacy | MFA قبل از session، least privilege، allowlist target، encryption audit، mask secret و نقش بازبین مستقل. |
| SLIs & Monitoring | open privileged sessions، revoke lag، audit gap، target connection failure و unauthorized attempt. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| revocation race | فرمان بعد از revoke قطعی پذیرفته نشود. |
| expired approval | session جدید ایجاد نشود. |
| load | 30k نشست، terminate p99 ≤3s. |

### سؤال دفاع معماری Technical Team Lead

اگر approval لغو شود اما TCP session برقرار باشد، چه می‌شود؟

**پاسخ پیشنهادی**

proxy با revoke notification و بررسی epoch نشست را terminate می‌کند. فرمان‌های جدید بعد از revoke رد شوند.

### Architecture Decision Record

**تصمیم محوری** — JIT privileged access through fenced session proxy

کاهش دسترسی دائمی و پاسخ incident قابل ردیابی.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
