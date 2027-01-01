<div dir="rtl">

# ADR-0001 — Online snapshot and CDC migration with fenced cutover

**سامانه** — 54 / Tenant Data Residency Migration

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Data Platform، Infra و مالک tenant
- **Scope** — Migration Orchestrator / Cutover Gate
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

یک SaaS باید tenant مشخص را از region A به B منتقل کند. کاربران باید کمترین وقفه را تجربه کنند و داده و write در زمان cutover گم نشود.

**مسئله تصمیم**

فقط یک region در هر route epoch حق write authoritative دارد. cutover بدون validation و catch-up مجاز نیست.

**فرض بار و اهداف**

- tenant بزرگ 8 TB داده و 2,000 write/s پیک. با backfill 200 MB/s زمان خام حدود 11.1h، catch-up جدا.
- p95 کنترل وضعیت زیر 300ms. downtime cutover هدف کمتر از 60s. RPO برای write پذیرفته‌شده صفر در cutover موفق.

**خارج از محدوده**

جابجایی زیرساخت shared یا tenantهایی که در plan نیستند خارج از scope است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | فقط یک region در هر route epoch حق write authoritative دارد. cutover بدون validation و catch-up مجاز نیست. |
| Performance & Scale | tenant بزرگ 8 TB داده و 2,000 write/s پیک. با backfill 200 MB/s زمان خام حدود 11.1h، catch-up جدا. p95 کنترل وضعیت زیر 300ms. downtime cutover هدف کمتر از 60s. RPO برای write پذیرفته‌شده صفر در cutover موفق. |
| Operability & Recovery | اگر بعد از fence و قبل از switch crash رخ دهد، orchestrator route epoch را می‌خواند. source فقط پس از abort معتبر reopen یا switch به target انجام می‌شود. |
| Security & Audit | data locality policy منطقه مقصد قبل از copy، TLS cross-region، credential scope tenant و audit پاکسازی. |
| Data integrity | unique migration فعال هر tenant. fence source قبل از final watermark و validation. rollback بعد از write مقصد نیازمند reverse replay و epoch تازه است. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| وقفه کامل و export/import | مدل ساده و consistency واضح | downtime طولانی برای 8 TB | بررسی شد |
| Dual writer active-active | وقفه کوتاه ظاهری | conflict resolution و split-brain | بررسی شد |
| Snapshot + CDC + single-writer cutover | downtime محدود و مسیر داده روشن | catch-up و rollback پیچیده | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Snapshot + CDC + single-writer cutover**

- snapshot در watermark معلوم تهیه و rangeها idempotent copy شوند.
- CDC تا نزدیک current اجرا، سپس source fence و آخرین watermark reconcile شود.
- بعد از proof و target ready، route epoch تحت CAS تغییر کند. source تا grace فقط در scope مجاز نگه‌داری شود.

**قرارداد اجرایی و مرز سازگاری**

route epoch باید در مقصد write نیز کنترل شود و source تا اثبات رسیدن CDC به watermark نهایی fenced بماند. پس از اولین write مقصد، بازگشت فقط با reverse CDC و barrier تازه مجاز است. کپی و snapshotها در scope مجاز residency باقی بمانند.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- انتقال بزرگ با توقف کوتاه و مرز write مشخص.

**هزینه و ریسک پذیرفته‌شده**

- replay backlog ممکن است cutover را به تعویق اندازد. reverse migration بعد از write مقصد نیازمند طرح جدا است.

**کنترل ریسک عملیاتی**

- copy throughput، replay lag، mismatch، fence duration و route epoch conflicts.
- اگر بعد از fence و قبل از switch crash رخ دهد، orchestrator route epoch را می‌خواند. source فقط پس از abort معتبر reopen یا switch به target انجام می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| write during copy | تغییر source در target پس از replay موجود باشد. |
| crash at cutover | دو region هم‌زمان write نپذیرند. |
| cutover budget | downtime <60s و RPO صفر برای نمونه موفق. |
| Crash بعد از تغییر route و اولین write مقصد ولی قبل از receipt cutover | پس از بازیابی route authoritative تعیین شود. source بدون reverse reconcile اجازه نوشتن نگیرد و write مقصد گم نشود. |
| Migration tenant بزرگ و وضعیت کنترل | در backfill نمونه ۸TB و ۲ هزار write/s، p95 وضعیت کمتر از ۳۰۰ms، downtime موفق کمتر از ۶۰s و RPO write پذیرفته‌شده صفر باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

dry-run با tenant آزمایشی، pilot 1%، rate-limit copy و gate health. قبل از switch abort امن. بعد از switch reverse plan.

**معیار عبور rollout**

در pilot، checksum rangeها، watermark نهایی، fence هر دو region و بودجه downtime قبل از cutover تأیید شود.

**Rollback / Recovery**

قبل از switch، abort و reopen fence با epoch تازه. بعد از write مقصد، rollback تنها پس از reverse replay و validation و cutover تازه ممکن است.

## 8. Review Trigger — شرایط بازنگری

اگر CDC تغییرات کامل را پوشش نمی‌دهد یا source fencing ممکن نیست، cutover با downtime برنامه‌ریزی‌شده لازم است.

**مسئول بازنگری** — تیم Data Platform، Infra و مالک tenant

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
