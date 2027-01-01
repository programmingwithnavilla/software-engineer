<div dir="rtl">

# ADR-0001 — Dynamic credentials with durable lease lifecycle

**سامانه** — 49 / Dynamic Secret Leasing Platform

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Security Platform و مالک target
- **Scope** — Credential Issuer / Lease Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

سرویس‌ها برای DB و API نیاز به credential کوتاه‌عمر دارند. سامانه باید پس از اثبات workload identity، credential محدود صادر و renewal/revoke را مدیریت کند.

**مسئله تصمیم**

credential فقط برای tenant/role و TTL مصوب صادر شود. lease revoke شده دوباره renew نشود.

**فرض بار و اهداف**

- 30,000 read/status/s و 3,000 issue/renew/s پیک. 250,000 lease فعال با TTL متوسط 30min.
- Availability issue هدف 99.95%. p95 صدور در target سالم زیر 350ms. p99 شروع revoke زیر 10s.

**خارج از محدوده**

تضمین رمزنگاری سیستم هدف و مدیریت private identity root در platform target/PKI خارج از scope است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | credential فقط برای tenant/role و TTL مصوب صادر شود. lease revoke شده دوباره renew نشود. |
| Performance & Scale | 30,000 read/status/s و 3,000 issue/renew/s پیک. 250,000 lease فعال با TTL متوسط 30min. Availability issue هدف 99.95%. p95 صدور در target سالم زیر 350ms. p99 شروع revoke زیر 10s. |
| Operability & Recovery | اگر adapter credential ایجاد کند اما metadata commit نشود، با target operation reference استعلام و lease نتیجه reconcile می‌شود. credential orphan revoke می‌شود. |
| Security & Audit | workload attestation، کنترل audience، least privilege، KMS، memory/log redaction و audit بدون credential. |
| Data integrity | Secret plaintext در metadata نیست. credential response رمزنگاری و TTL محدود دارد. انتقال revoked/expired تحت CAS و target revoke reconciliation. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| credential ثابت در config | ساده و latency کم | زمان exposure طولانی و rotation دشوار | بررسی شد |
| Credential کوتاه‌عمر بدون lease tracking | حداقل metadata | ابطال و reconciliation مبهم | بررسی شد |
| Lease پایدار و target credential محدود | کنترل expiry و audit | هزینه اتصال target و مدیریت revoke | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Lease پایدار و target credential محدود**

- درخواست پس از workload identity و policy version ثبت شود.
- adapter credential unique id ایجاد کند. timeout ابتدا استعلام و recovery با همان ID.
- expiry و revoke وضعیت مستقل با retry و alert داشته باشند. plaintext کوتاه‌عمر و رمزنگاری‌شده تحویل شود.

**قرارداد اجرایی و مرز سازگاری**

تحویل credential به workload پس از صدور باید در کانال و مدت محدود انجام شود. اگر مقدار حساس یک‌بارخوان است و پاسخ گم می‌شود، بازیابی باید با نسخه معتبر و سیاست reissue/revoke انجام شود. lease تازه بدون تعیین تکلیف credential قبلی ایجاد نشود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- سطح دسترسی محدود به عمر عملیات و مالک مشخص.

**هزینه و ریسک پذیرفته‌شده**

- availability به target و vault وابسته است. revocation ممکن است تا تکمیل target نامعلوم بماند.

**کنترل ریسک عملیاتی**

- lease expiry backlog، revoke unknown، target latency، denied issue و renewal storm.
- اگر adapter credential ایجاد کند اما metadata commit نشود، با target operation reference استعلام و lease نتیجه reconcile می‌شود. credential orphan revoke می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| issue retry | همان lease و مرجع credential بازیابی شود. اگر plaintext یک‌بارمصرف قابل بازیابی نباشد، جایگزینی پس از تعیین تکلیف credential قبلی طبق سیاست انجام شود. |
| renew vs revoke | renew بعد از revoke مجاز نباشد. |
| expiry storm | backlog revoke در fault متناسب با threshold گزارش شود. |
| صدور credential در target موفق شود اما worker پیش از ثبت نتیجه بمیرد | همان reference استعلام و یا credential قبلی طبق سیاست revoke شود. دو credential خارج از سقف مجاز برای یک lease باقی نمانند. |
| صدور و revoke در بار Lease | در ۳۰ هزار read/status/s و ۳ هزار issue/renew/s با target سالم، p95 issue کمتر از ۳۵۰ms و p99 شروع revoke کمتر از ۱۰s باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا role read-only برای workload محدود، سپس rotation و revoke drill و انتقال تدریجی credentialهای ثابت.

**معیار عبور rollout**

صدور read-only و drill revoke با target واقعی آزمایشی، سن credential نامعلوم و مهلت revoke را قبل از انتقال role بعدی بسنجید.

**Rollback / Recovery**

صدور role جدید pause و policy قبلی با version تازه فعال شود. leaseهای صادرشده صریح revoke یا تا expiry کنترل شوند.

## 8. Review Trigger — شرایط بازنگری

اگر target revoke/TTL قابل اتکا ندارد، issuing role محدود یا broker proxy بررسی شود.

**مسئول بازنگری** — تیم Security Platform و مالک target

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
