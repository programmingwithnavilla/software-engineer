<div dir="rtl">

# ADR-0001 — Repository-backed descriptors with derived catalog index

**سامانه** — 52 / Internal Developer Service Catalog

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Developer Experience و Service Owners
- **Scope** — Descriptor Worker / Ownership Resolver
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

صدها تیم سرویس‌های خود را با مالک، repository، API contract، dependency و runbook ثبت می‌کنند. توسعه‌دهنده باید مالک هر سرویس و وضعیت lifecycle را پیدا کند.

**مسئله تصمیم**

مالکیت authoritative از descriptor تأییدشده و identity map انتخاب شود. index stale نمی‌تواند mutation مالکیت ایجاد کند.

**فرض بار و اهداف**

- 80,000 service و 1M dependency edge. پیک 3,000 search/s و 200 ingestion/s.
- p95 جست‌وجو زیر 300ms. p99 freshness descriptor پس از merge زیر 2min. Availability read هدف 99.95%.

**خارج از محدوده**

Deployment و provisioning واقعی منابع داخل catalog انجام نمی‌شود.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | مالکیت authoritative از descriptor تأییدشده و identity map انتخاب شود. index stale نمی‌تواند mutation مالکیت ایجاد کند. |
| Performance & Scale | 80,000 service و 1M dependency edge. پیک 3,000 search/s و 200 ingestion/s. p95 جست‌وجو زیر 300ms. p99 freshness descriptor پس از merge زیر 2min. Availability read هدف 99.95%. |
| Operability & Recovery | اگر index خراب شود، API detail از DB authoritative می‌خواند و index از revisionها rebuild می‌شود. search freshness آشکار است. |
| Security & Audit | repository write proof، ACL تغییر مالکیت، اطلاعات داخلی API و runbook با scope مناسب. |
| Data integrity | service_key یکتا. فقط revision جدیدتر و معتبر active pointer را تغییر دهد. gapped dependency به UNKNOWN با evidence ثبت شود. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| ثبت دستی در UI | آسان برای شروع | drift و مالکیت بی‌اعتبار | بررسی شد |
| خواندن مستقیم همه repoها در هر query | اطلاعات تازه | latency و dependency گسترده | بررسی شد |
| Descriptor versioned + derived search index | جست‌وجوی سریع و audit source commit | synchronization و reconciliation | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Descriptor versioned + derived search index**

- descriptor در repo با version و مالکیت مستند باشد.
- ingestion identity و revision را validate کند و graph اتمیک ذخیره شود.
- search index از DB بازسازی‌پذیر باشد. تغییر مالکیت workflow مستقل approval داشته باشد.

**قرارداد اجرایی و مرز سازگاری**

مالکیت descriptor از revision فعال و approval جدید محاسبه شود. فراداده webhook ممکن است out-of-order باشد، بنابراین حذف سرویس نیز revision/tombstone دارد. جست‌وجو باید مالک و visibility را مطابق دسترسی نهایی کنترل کند.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- مسئولیت سرویس و dependency قابل ردیابی و جست‌وجوی سریع.

**هزینه و ریسک پذیرفته‌شده**

- schema evolution descriptor و index lag نیازمند مدیریت است.

**کنترل ریسک عملیاتی**

- descriptor lag، orphan service، unresolved team، index freshness و transfer pending.
- اگر index خراب شود، API detail از DB authoritative می‌خواند و index از revisionها rebuild می‌شود. search freshness آشکار است.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| out-of-order merge | revision قدیمی مالک جدید را overwrite نکند. |
| owner inactive | descriptor با وضعیت review ثبت شود. |
| load | 3k search/s با p95 ≤300ms. |
| سرویس حذف شود و webhook قدیمی merge دوباره برسد | tombstone حذف باقی بماند و descriptor فقط از revision تازه مجاز فعال شود. |
| Freshness descriptor هنگام ingest و query | در ۳ هزار search/s و ۲۰۰ ingestion/s، p95 search کمتر از ۳۰۰ms و p99 تازگی پس از merge کمتر از ۲ دقیقه باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا inventory read-only و گزارش metadata ناقص، سپس descriptor policy برای سرویس جدید و migration سرویس قدیمی.

**معیار عبور rollout**

پیش از enforce descriptor policy، completeness، owner inactive و freshness ایندکس برای سرویس‌های pilot با inventory مرجع تطبیق داده شوند.

**Rollback / Recovery**

index alias به نسخه سالم previous برگردد. descriptor تغییر مالکیت نیازمند commit اصلاحی/approval با revision جدید است.

## 8. Review Trigger — شرایط بازنگری

اگر repo برای سرویس third-party موجود نیست، source authority جایگزین با approval تعریف شود.

**مسئول بازنگری** — تیم Developer Experience و Service Owners

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
