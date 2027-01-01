<div dir="rtl">

# 38 — Certificate Lifecycle Platform

**مدیریت چرخه گواهی و mTLS** — صدور و چرخش امن گواهی، ابطال و continuity

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

در یک سازمان، صدها هزار workload برای ارتباط mTLS به گواهی کوتاه‌عمر نیاز دارند. صدور باید پس از اثبات هویت workload، renewal قبل از انقضا، انتشار trust bundle و ابطال کنترل‌شده انجام شود.

**نیازمندی‌های عملکردی**

- ثبت درخواست CSR و بررسی workload identity و policy صدور.
- صدور گواهی با serial یکتا و مدت اعتبار محدود. کلید خصوصی در workload بماند.
- renewal خودکار با jitter و مشاهده وضعیت نسخه trust bundle.
- ابطال گواهی و انتشار وضعیت. rotation CA با دوره اعتماد هم‌پوشان.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability صدور 99.95% و p95 زیر 300ms بدون زمان retry CA.
- p99 انتشار trust bundle جدید زیر 30s برای agentهای متصل.
- کلید خصوصی از agent خارج نشود و صدور با policy نسخه‌دار قابل ردیابی باشد.
- بار پیک تمرینی 2,000 درخواست صدور/تمدید در ثانیه و 10,000 دریافت وضعیت یا trust bundle در ثانیه.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Issuance Service`، نمودار Class برای `Issuance Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Certificate Lifecycle Platform](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Workload Agent | External System | Requests and renews certificates |
| PKI Operator | Person | Controls trust and issuance policy |
| Certificate Authority | External System | Signs and revokes certificates |
| Certificate Lifecycle Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Workload Agent | Certificate Lifecycle Platform | Requests certificate and trust bundle |
| 2 | PKI Operator | Certificate Lifecycle Platform | Publishes issuance policy |
| 3 | Certificate Lifecycle Platform | Certificate Authority | Submits approved CSR and revocation |

## C2 — Container

</div>

![C2 — Certificate Lifecycle Platform](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Registration API | Spring Boot | Verifies identity and CSR |
| Issuance Service | Java Service | Coordinates signing and renewal |
| PKI DB | PostgreSQL | Requests serials policy versions |
| Trust Publisher | Java Worker | Publishes trust versions |
| Trust Bundle Store | Object Storage | Signed trust bundles |
| Certificate Status API | Spring Boot | Serves certificate and trust status |

**دلیل انتخاب معماری**

Registration API درخواست CSR را با هویت workload تطبیق می‌دهد. Issuance Service درخواست مجاز را به CA Adapter ارسال و نتیجه را با serial ثبت می‌کند. Trust Publisher bundle نسخه‌دار را منتشر می‌کند. Agent پیش از انقضا گواهی تازه دریافت می‌کند و دو زنجیره معتبر در زمان rotation انتقالی پذیرفته می‌شوند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Workload Agent | Registration API | CSR and renewal / HTTPS |
| 2 | PKI Operator | Registration API | Policy approval / HTTPS |
| 3 | Registration API | PKI DB | Registers authorized request / SQL |
| 4 | Registration API | Issuance Service | Requests issuance / gRPC |
| 5 | Issuance Service | Certificate Authority | Signs and checks status / HTTPS |
| 6 | Issuance Service | PKI DB | Records serial and result / SQL |
| 7 | Trust Publisher | PKI DB | Reads active trust generation / SQL |
| 8 | Trust Publisher | Trust Bundle Store | Publishes signed bundle / HTTPS |
| 9 | Workload Agent | Certificate Status API | Queries trust and status / HTTPS |
| 10 | Certificate Status API | Trust Bundle Store | Reads active bundle / HTTPS |
| 11 | Certificate Status API | PKI DB | Reads status / SQL |

## C3 — Component

Container انتخاب‌شده `Issuance Service`.

</div>

![C3 — Certificate Lifecycle Platform](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Issuance Handler | Java | Receives authorized request |
| Certificate Service | Java | Coordinates signing |
| Issuance Policy | Java | Validates SAN TTL and identity |
| CA Adapter | HTTP Client | Sends CSR to CA |
| Certificate Repository | Java / JDBC | Persists serial and status |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Registration API | Issuance Handler | gRPC |
| 2 | Issuance Handler | Certificate Service | Issues or renews |
| 3 | Certificate Service | Issuance Policy | Evaluates authorized identity |
| 4 | Certificate Service | CA Adapter | Signs approved CSR |
| 5 | CA Adapter | Certificate Authority | HTTPS |
| 6 | Certificate Service | Certificate Repository | Records result |
| 7 | Certificate Repository | PKI DB | SQL |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Issuance Policy`. کلاس `IssuancePolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Certificate Lifecycle Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `IssuancePolicy` | class | Checks identity and TTL |
| `CertificateRequest` | class | Public CSR |
| `WorkloadIdentity` | class | Authenticated workload |
| `PolicyVersion` | class | Immutable constraints |
| `IssuanceDecision` | class | Policy result |

## طراحی دیتابیس — ERD

</div>

![ERD — Certificate Lifecycle Platform](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `ISSUANCE_POLICY` | Versioned policy |
| `CERT_REQUEST` | Authorized request |
| `CERTIFICATE` | Certificate record |
| `TRUST_BUNDLE` | Immutable trust snapshot |
| `REVOCATION` | Revocation record |

**قیدهای مهم داده**

serial در حوزه issuer یکتا است. private key در مدل و سرویس وجود ندارد. صدور و تمدید با request_id و policy version قابل ردیابی است.

**API پیشنهادی**

`POST /certificate-requests (Idempotency-Key)`، `POST /certificates/{serial}:revoke`، `GET /certificate-requests/{id}`، `GET /trust-bundles/current`.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر CA بعد از صدور timeout داد، issuance_id با وضعیت CA reconcile شود. renewal با jitter از موج درخواست جلوگیری کند. قطعی CA باید قبل از نزدیک شدن به expiry alert شود. |
| Security / Privacy | اثبات مالکیت CSR و workload identity، کنترل SAN و TTL بر اساس policy، حفاظت کلید CA و audit صدور و ابطال. |
| Observability / Testing | cert expiry horizon، renewal failure، serial duplicate و trust generation skew. تست قطع CA و rotation root با client قدیمی. |
| Scalability / Trade-off | گواهی کوتاه‌عمر پنجره استفاده از گواهی لو رفته را محدود می‌کند، اما ظرفیت renewal و وابستگی به CA افزایش می‌یابد. |

## سؤال تکمیلی Technical Team Lead

اگر CA ریشه عوض شود، آیا یک‌باره bundle قدیمی را حذف می‌کنیم؟

**پاسخ پیشنهادی**

خیر. ابتدا اعتماد به root جدید اضافه می‌شود، workloadها با گواهی جدید rotate می‌شوند و پس از بررسی پوشش و پایان دوره گذار root قدیمی حذف می‌شود.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم امنیت مالک policy و PKI، تیم platform مالک agent و renewal است. ابتدا یک محیط آزمایشی و سپس rollout نسخه trust با telemetry.

[بازگشت به فهرست](../../README.md)

</div>
