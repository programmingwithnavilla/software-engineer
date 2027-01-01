<div dir="rtl">

# ADR-0001 — Time partitioned TSDB with tenant cardinality admission

**سامانه** — 46 / Multi-tenant Time-series Metrics

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Observability Platform
- **Scope** — Metric Ingest API / Cardinality Guard
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

تیم‌ها سری زمانی Metric را با labelهای متفاوت ارسال می‌کنند. سیستم باید ingest حجیم، query بازه زمانی، aggregation و نگهداری داده را با کنترل cardinality ارائه کند.

**مسئله تصمیم**

نمونه یک series/timestamp با مقدار متفاوت طبق policy conflict ثبت شود. cardinality هر tenant سقف داشته باشد.

**فرض بار و اهداف**

- 2,000,000 samples/s پیک و 8,000 query/s. با 16 B/sample حدود 32 MB/s نمونه خام، labels و index جدا.
- p95 ACK زیر 150ms در ظرفیت پذیرش. p95 query محدود 1h زیر 700ms. Availability ingest هدف 99.95%.

**خارج از محدوده**

تعریف alert escalation و incident پاسخ‌گویی خارج از scope ذخیره و query metric است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | نمونه یک series/timestamp با مقدار متفاوت طبق policy conflict ثبت شود. cardinality هر tenant سقف داشته باشد. |
| Performance & Scale | 2,000,000 samples/s پیک و 8,000 query/s. با 16 B/sample حدود 32 MB/s نمونه خام، labels و index جدا. p95 ACK زیر 150ms در ظرفیت پذیرش. p95 query محدود 1h زیر 700ms. Availability ingest هدف 99.95%. |
| Operability & Recovery | در فشار cardinality، series جدید tenant متجاوز رد می‌شود. نمونه series موجود طبق quota ادامه می‌یابد. writer از offset replay می‌کند. |
| Security & Audit | ACL tenant، حذف label محرمانه، محدودیت طول label و query scan budget. |
| Data integrity | series fingerprint از labelهای canonical. conflict timestamp به صورت deterministic. block revision و manifest commit قبل از حذف source. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| SQL row per sample | جست‌وجوی انعطاف‌پذیر | سربار index و write در حجم بالا | بررسی شد |
| KV فقط آخرین مقدار | latency بسیار کم | تاریخچه و range query را نمی‌دهد | بررسی شد |
| TSDB hot blocks + cold rollup | فشرده‌سازی زمان و query بازه | compaction، retention و limit پیچیده | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**TSDB hot blocks + cold rollup**

- ابتدا series identity با quota اتمیک پذیرفته شود. رزرو identity idempotent باشد و رزرو بدون نمونه با grace قابل reclaim باشد.
- نمونه‌ها بر tenant و fingerprint تقسیم و با timestamp در block ذخیره شوند.
- metadata sealed و checksum قبل از lifecycle انتقال ثبت شود. query از tier مناسب resolution بخواند.

**قرارداد اجرایی و مرز سازگاری**

کلید series علاوه بر tenant و fingerprint باید canonical labels را کنترل کند تا collision منجر به ادغام سری‌ها نشود. rollup باید آمار قابل ادغام مانند sum/count داشته باشد؛ میانگین میانگین‌ها بدون وزن معتبر نیست.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- کنترل هزینه cardinality و مقیاس تاریخچه.

**هزینه و ریسک پذیرفته‌شده**

- rollup دقت زمانی را کاهش می‌دهد و quota ممکن است سری جدید را موقتاً رد کند.

**کنترل ریسک عملیاتی**

- active series، cardinality rejection، ingest lag، out-of-order samples و query scanned bytes.
- در فشار cardinality، series جدید tenant متجاوز رد می‌شود. نمونه series موجود طبق quota ادامه می‌یابد. writer از offset replay می‌کند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| cardinality burst | tenant متجاوز باعث اختلال tenant دیگر نشود. |
| late sample | conflict با policy مشخص و replay بی‌اثر باشد. |
| load | 2M sample/s با p95 ACK ≤150ms. |
| دو bucket ۲ و ۸ نمونه با میانگین متفاوت | rollup بزرگ‌تر میانگین وزنی برابر raw محاسبه کند و سری همنام tenant دیگر وارد نشود. |
| Query هم‌زمان با ingest | در ۲ میلیون sample/s و ۸ هزار query/s، p95 ACK کمتر از ۱۵۰ms و p95 query محدود یک‌ساعته کمتر از ۷۰۰ms باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

شروع tenant کم‌بار، مقایسه aggregate raw و rollup و فعال‌سازی retention مرحله‌ای.

**معیار عبور rollout**

پیش از حذف raw قدیمی، checksum block، پوشش بازه و برابری aggregate raw/rollup در نمونه‌ها تأیید شود.

**Rollback / Recovery**

rollup جدید غیر فعال و query به block raw معتبر برگردد تا retention source پایان نیافته است. تغییر limit با revision جدید rollback شود.

## 8. Review Trigger — شرایط بازنگری

اگر نیاز query شامل label join نامحدود است، workload خاص با محدودیت یا storage تحلیلی جدا شود.

**مسئول بازنگری** — تیم Observability Platform

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
