<div dir="rtl">

# 53 — Software Supply Chain Attestation

**سامانه اعتبارسنجی زنجیره تأمین نرم‌افزار** — SBOM, provenance, admission gate

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

سازمان قبل از deploy artifact باید provenance امضاشده، dependency و نتیجه بررسی policy را بر digest ثابت ارزیابی کند.

### مرز سامانه

اصلاح vulnerability dependency و build artifact بر عهده تیم تولیدکننده است.

### نیازمندی‌های عملکردی

- دریافت SBOM و provenance بر artifact digest
- verify امضا، identity صادرکننده و freshness evidence
- ارزیابی policy وابستگی و ریسک با waiver محدود
- صدور admission decision قابل audit و revoke policy

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 100,000 artifact/day و پیک 5,000 admission check/s. به‌روزرسانی vulnerability feed موجب موج ارزیابی مجدد. |
| SLO | p95 check cache گرم زیر 100ms. p99 assessment جدید زیر 2min برای SBOM تا 10k dependency. Availability admission هدف 99.95%. |
| Core Invariant | decision فقط برای digest، policy version و evidence hash همان artifact معتبر است. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Assessment Worker`، C4 برای `Admission Policy Engine`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Software Supply Chain Attestation](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| CI Pipeline | External System | Submits signed provenance and SBOM |
| Deployment Admission | External System | Checks artifact eligibility |
| Security Reviewer | Person | Manages policy and waivers |
| Risk Intelligence Feed | External System | Provides versioned risk data |
| Software Supply Chain Attestation | Software System | SBOM, provenance, admission gate |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | CI Pipeline | Software Supply Chain Attestation | Submits evidence |
| 2 | Deployment Admission | Software Supply Chain Attestation | Requests admission decision |
| 3 | Security Reviewer | Software Supply Chain Attestation | Manages security policy |
| 4 | Software Supply Chain Attestation | Risk Intelligence Feed | Retrieves approved risk snapshot |

### C2 — Container Diagram

</div>

![C2 — Software Supply Chain Attestation](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Attestation API | Spring Boot | Registers evidence and policy |
| Attestation DB | PostgreSQL | Digest versions and decisions |
| Evidence Store | Object Storage | Signed immutable SBOM and provenance |
| Assessment Worker | Java Worker | Evaluates evidence graph |
| Risk Data Cache | Redis | Versioned vulnerability feed |
| Admission API | Go Service | Resolves decision by digest |
| Risk Feed Importer | Java Worker | Verifies and pins intelligence versions |

#### تصمیم و مسیر طراحی

- verify امضا و digest قبل از assessment. policy و risk feed نسخه‌دار pin شوند.
- decision immutable بر digest و evidence ذخیره شود.
- Admission API freshness و policy active را authoritative بررسی کند و decision نامعتبر را pending/reject سازد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | CI Pipeline | Attestation API | Submit evidence / HTTPS |
| 2 | Security Reviewer | Attestation API | Policy and waiver / HTTPS |
| 3 | Attestation API | Evidence Store | Stores evidence / HTTPS |
| 4 | Attestation API | Attestation DB | Commits metadata / SQL |
| 5 | Assessment Worker | Attestation DB | Claims assessment / SQL |
| 6 | Assessment Worker | Evidence Store | Loads evidence / HTTPS |
| 7 | Assessment Worker | Risk Data Cache | Reads risk snapshot / RESP |
| 8 | Deployment Admission | Admission API | Checks digest / gRPC |
| 9 | Admission API | Attestation DB | Reads active decision / SQL |
| 10 | Risk Feed Importer | Risk Intelligence Feed | Retrieves risk snapshot / HTTPS |
| 11 | Risk Feed Importer | Risk Data Cache | Caches verified snapshot / RESP |

### C3 — Component Diagram

Container انتخاب‌شده `Assessment Worker`.

</div>

![C3 — Software Supply Chain Attestation](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Assessment Poller | Java | Claims pending artifact |
| Provenance Verifier | Java | Validates evidence identity and digest |
| Dependency Resolver | Java | Reads SBOM graph |
| Admission Policy Engine | Java | Evaluates approved rules |
| Decision Repository | Java / JDBC | Commits evidence-bound result |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Assessment Poller | Decision Repository | Claims assessment |
| 2 | Assessment Poller | Provenance Verifier | Verifies evidence |
| 3 | Provenance Verifier | Evidence Store | HTTPS |
| 4 | Assessment Poller | Dependency Resolver | Resolves dependencies |
| 5 | Dependency Resolver | Evidence Store | HTTPS |
| 6 | Dependency Resolver | Risk Data Cache | RESP |
| 7 | Assessment Poller | Admission Policy Engine | Evaluates evidence and risks |
| 8 | Admission Policy Engine | Decision Repository | Commits bound decision |
| 9 | Decision Repository | Attestation DB | SQL |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Admission Policy Engine`. نوع `AdmissionPolicyEngine` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Software Supply Chain Attestation](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `AdmissionPolicyEngine` | class | Computes admission |
| `VerifiedEvidence` | class | Verified provenance |
| `PolicyVersion` | class | Immutable policy |
| `RiskSnapshot` | class | Risk feed snapshot |
| `Verdict` | class | Bound decision |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `AdmissionPolicyEngine` | `VerifiedEvidence` | checks |
| `AdmissionPolicyEngine` | `PolicyVersion` | applies |
| `AdmissionPolicyEngine` | `RiskSnapshot` | uses |
| `AdmissionPolicyEngine` | `Verdict` | returns |

### ERD — Logical Data Model

</div>

![ERD — Software Supply Chain Attestation](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `ARTIFACT` | `PK digest`, `repository`, `created_at` | Artifact identity |
| `ATTESTATION` | `PK id`, `FK artifact_digest`, `issuer`, `evidence_hash`, `object_uri` | Signed evidence |
| `POLICY_VERSION` | `PK id`, `rules_digest`, `effective_at` | Approved rules |
| `ADMISSION_DECISION` | `PK id`, `FK artifact_digest`, `FK policy_id`, `evidence_hash`, `risk_version`, `verdict`, `valid_until` | Bound verdict |
| `WAIVER` | `PK id`, `FK artifact_digest`, `scope`, `expires_at`, `approved_by` | Scoped exception |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `ARTIFACT` | `ATTESTATION` | 1 : 0..* |
| `ARTIFACT` | `ADMISSION_DECISION` | 1 : 0..* |
| `POLICY_VERSION` | `ADMISSION_DECISION` | 1 : 0..* |
| `ARTIFACT` | `WAIVER` | 1 : 0..* |

#### قیود داده و مرز سازگاری

unique بر artifact digest و policy/evidence/risk version برای assessment. اعتبار decision با تغییر policy یا expiry بررسی شود.

### قراردادهای API و Integration

`POST /attestations`، `POST /artifacts/{digest}:evaluate`، `GET /decisions/{id}`، `POST /waivers`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر risk feed عقب افتاده باشد، admission طبق freshness policy تصمیم را pending یا deny می‌کند. re-assessment برای digest صف می‌شود. |
| Security / Privacy | trust root و signing identity کنترل‌شده، waiver دو نقش، SBOM ACL و artifact digest از admission caller معتبر. |
| SLIs & Monitoring | unverified provenance، stale decision، waiver expiry، feed lag و gate denial reasons. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| artifact mismatch | evidence digest دیگر رد شود. |
| policy change | decision قدیمی برای policy تازه استفاده نشود. |
| peak | 5k check/s p95 ≤100ms با cache معتبر. |

### سؤال دفاع معماری Technical Team Lead

آیا SBOM برای tag latest کافی است؟

**پاسخ پیشنهادی**

شواهد باید به digest همان artifact متصل باشند. tag ممکن است بعد از assessment عوض شود.

### Architecture Decision Record

**تصمیم محوری** — Digest-bound offline assessment with fresh admission checks

gate سریع با شواهد بازتولیدپذیر.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
