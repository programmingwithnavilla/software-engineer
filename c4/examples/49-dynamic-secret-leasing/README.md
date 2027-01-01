<div dir="rtl">

# 49 — Dynamic Secret Leasing Platform

**پلتفرم صدور اعتبارنامه موقت** — Lease, revocation, secret zero

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

سرویس‌ها برای DB و API نیاز به credential کوتاه‌عمر دارند. سامانه باید پس از اثبات workload identity، credential محدود صادر و renewal/revoke را مدیریت کند.

### مرز سامانه

تضمین رمزنگاری سیستم هدف و مدیریت private identity root در platform target/PKI خارج از scope است.

### نیازمندی‌های عملکردی

- تعریف role، policy، TTL و target connector
- صدور lease credential با workload identity و operation ID
- renewal محدود و revoke فوری یا expiry
- ثبت audit بدون محتوای secret و گزارش leaseهای نزدیک انقضا

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 30,000 read/status/s و 3,000 issue/renew/s پیک. 250,000 lease فعال با TTL متوسط 30min. |
| SLO | Availability issue هدف 99.95%. p95 صدور در target سالم زیر 350ms. p99 شروع revoke زیر 10s. |
| Core Invariant | credential فقط برای tenant/role و TTL مصوب صادر شود. lease revoke شده دوباره renew نشود. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Credential Issuer`، C4 برای `Lease Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Dynamic Secret Leasing Platform](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Workload Agent | External System | Requests short-lived credential |
| Security Admin | Person | Controls roles and revoke |
| Target Database or API | External System | Creates revocable credentials |
| Dynamic Secret Leasing Platform | Software System | Lease, revocation, secret zero |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Workload Agent | Dynamic Secret Leasing Platform | Requests credentials |
| 2 | Security Admin | Dynamic Secret Leasing Platform | Manages policy and revoke |
| 3 | Dynamic Secret Leasing Platform | Target Database or API | Creates and revokes scoped credential |

### C2 — Container Diagram

</div>

![C2 — Dynamic Secret Leasing Platform](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Lease API | Spring Boot | Authenticates and accepts request |
| Credential Issuer | Java Worker | Issues with target adapter |
| Lease Metadata DB | PostgreSQL | Roles lease references and states |
| Encrypted Secret Vault | KMS-backed Store | Protected short-lived results |
| Revocation Worker | Java Worker | Expires and revokes credentials |

#### تصمیم و مسیر طراحی

- درخواست پس از workload identity و policy version ثبت شود.
- adapter credential unique id ایجاد کند. timeout ابتدا استعلام و recovery با همان ID.
- expiry و revoke وضعیت مستقل با retry و alert داشته باشند. plaintext کوتاه‌عمر و رمزنگاری‌شده تحویل شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Workload Agent | Lease API | Issue or renew / HTTPS |
| 2 | Security Admin | Lease API | Policy and revoke / HTTPS |
| 3 | Lease API | Lease Metadata DB | Commits lease intent / SQL |
| 4 | Lease API | Credential Issuer | Requests issuance / gRPC |
| 5 | Credential Issuer | Lease Metadata DB | Updates state / SQL |
| 6 | Credential Issuer | Target Database or API | Creates target account / TLS |
| 7 | Credential Issuer | Encrypted Secret Vault | Protects credential / HTTPS |
| 8 | Lease API | Encrypted Secret Vault | Returns scoped result / HTTPS |
| 9 | Revocation Worker | Lease Metadata DB | Claims expiry / SQL |
| 10 | Revocation Worker | Target Database or API | Revokes credential / TLS |

### C3 — Component Diagram

Container انتخاب‌شده `Credential Issuer`.

</div>

![C3 — Dynamic Secret Leasing Platform](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Issue Handler | Java | Receives authorized intent |
| Issuance Service | Java | Coordinates issuance and reconciliation |
| Lease Policy | Java | Evaluates role and TTL |
| Target Adapter | Java / TLS | Creates scoped credential |
| Vault Client | Java | Stores encrypted response temporarily |
| Lease Repository | Java / JDBC | Commits issue state |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Lease API | Issue Handler | gRPC |
| 2 | Issue Handler | Issuance Service | Processes issue |
| 3 | Issuance Service | Lease Policy | Validates scope |
| 4 | Issuance Service | Target Adapter | Creates unique credential |
| 5 | Target Adapter | Target Database or API | TLS |
| 6 | Issuance Service | Vault Client | Protects result |
| 7 | Vault Client | Encrypted Secret Vault | HTTPS |
| 8 | Issuance Service | Lease Repository | Persists reference |
| 9 | Lease Repository | Lease Metadata DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Lease Policy`. نوع `LeasePolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Dynamic Secret Leasing Platform](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `LeasePolicy` | class | Enforces policy |
| `WorkloadIdentity` | class | Attested identity |
| `RolePolicy` | class | Role limits |
| `LeaseDecision` | class | Approved issuance |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `LeasePolicy` | `WorkloadIdentity` | checks |
| `LeasePolicy` | `RolePolicy` | applies |
| `LeasePolicy` | `LeaseDecision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Dynamic Secret Leasing Platform](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `ROLE_POLICY` | `PK id`, `tenant_id`, `version`, `max_ttl`, `target_scope` | Versioned access policy |
| `LEASE` | `PK id`, `FK role_policy_id`, `workload_ref`, `state`, `expires_at`, `target_ref` | Issued lease |
| `LEASE_OPERATION` | `PK operation_id`, `FK lease_id`, `kind`, `request_hash`, `state` | Durable effect |
| `REVOCATION_ATTEMPT` | `PK id`, `FK lease_id`, `attempt`, `result`, `observed_at` | Revocation evidence |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `ROLE_POLICY` | `LEASE` | 1 : 0..* |
| `LEASE` | `LEASE_OPERATION` | 1 : 0..* |
| `LEASE` | `REVOCATION_ATTEMPT` | 1 : 0..* |

#### قیود داده و مرز سازگاری

Secret plaintext در metadata نیست. credential response رمزنگاری و TTL محدود دارد. انتقال revoked/expired تحت CAS و target revoke reconciliation.

### قراردادهای API و Integration

`POST /leases`، `POST /leases/{id}:renew`، `POST /leases/{id}:revoke`، `GET /leases/{id}/status`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر adapter credential ایجاد کند اما metadata commit نشود، با target operation reference استعلام و lease نتیجه reconcile می‌شود. credential orphan revoke می‌شود. |
| Security / Privacy | workload attestation، کنترل audience، least privilege، KMS، memory/log redaction و audit بدون credential. |
| SLIs & Monitoring | lease expiry backlog، revoke unknown، target latency، denied issue و renewal storm. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| issue retry | همان lease و target credential بازیابی شود. |
| renew vs revoke | renew بعد از revoke مجاز نباشد. |
| expiry storm | backlog revoke در fault متناسب با threshold گزارش شود. |

### سؤال دفاع معماری Technical Team Lead

اگر target credential ساخته شد ولی نتیجه API timeout شد، دوباره credential می‌سازیم؟

**پاسخ پیشنهادی**

operation ID ثابت و target reference برای استعلام و reconcile استفاده می‌شود. نتیجه نامعلوم را با credential تازه حل نمی‌کنیم.

### Architecture Decision Record

**تصمیم محوری** — Dynamic credentials with durable lease lifecycle

سطح دسترسی محدود به عمر عملیات و مالک مشخص.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
