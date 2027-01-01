<div dir="rtl">

# ADR-0001 — Versioned snapshot validation as publication gate

**سامانه** — 47 / Data Quality Gate Platform

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Data Governance و Data Producer
- **Scope** — Validation Worker / Quality Gate
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

خطوط داده سازمان قبل از انتشار dataset باید completeness، uniqueness و قواعد کسب‌وکار را بسنجند. خروجی نامعتبر نباید به مصرف‌کننده اعلام شود.

**مسئله تصمیم**

هیچ manifest مصرف‌پذیر به snapshot قرنطینه‌شده اشاره نکند. waiver تأییدشده نسخه‌دار باشد.

**فرض بار و اهداف**

- 5,000 dataset runs/day، پیک 100 run/min. ورودی روزانه 40 TB و validation موازی target 5 GB/s.
- p95 پذیرش run زیر 300ms. کیفیت داده قبل از publish gate بررسی شود. p95 گزارش validation نمونه تا 2 GB زیر 5min در ظرفیت فرضی.

**خارج از محدوده**

خود pipeline transformation و اصلاح دستی داده خام بر عهده Data Producer است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | هیچ manifest مصرف‌پذیر به snapshot قرنطینه‌شده اشاره نکند. waiver تأییدشده نسخه‌دار باشد. |
| Performance & Scale | 5,000 dataset runs/day، پیک 100 run/min. ورودی روزانه 40 TB و validation موازی target 5 GB/s. p95 پذیرش run زیر 300ms. کیفیت داده قبل از publish gate بررسی شود. p95 گزارش validation نمونه تا 2 GB زیر 5min در ظرفیت فرضی. |
| Operability & Recovery | اگر validation worker crash کند، run در state ناقص می‌ماند. ruleهای تکمیل‌نشده retry می‌شوند و manifest مصرف‌پذیر صادر نمی‌شود. |
| Security & Audit | دسترسی dataset و query sandbox، report بدون داده حساس خام، تأیید مستقل waiver. |
| Data integrity | unique روی snapshot_id و contract_id برای اجرای استاندارد. publish با run state معتبر و pointer CAS. waiver با محدوده، دلیل و expiry. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| بررسی در مصرف‌کننده | استقلال مصرف‌کننده | داده بد قبلاً منتشر و اثرش پراکنده می‌شود | بررسی شد |
| توقف تمام pipeline با اولین warn | قواعد ساده | availability بی‌دلیل برای خطای کم‌ریسک کاهش می‌یابد | بررسی شد |
| Gate نسخه‌دار با quarantine و waiver | شواهد و سیاست شفاف | نیاز به ذخیره snapshot و reprocessing | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Gate نسخه‌دار با quarantine و waiver**

- snapshot را با hash و contract pin کنید.
- ruleهای hard و warn جدا تعریف شوند. hard failure انتشار را مسدود کند.
- waiver محدود قبل از publish بازبینی شود و manifest فقط به run پذیرفته ارجاع دهد.

**قرارداد اجرایی و مرز سازگاری**

Waiver باید علاوه بر rule و dataset version، snapshot hash، scope و زمان انقضا را مشخص کند. publish و مصرف waiver به همان اجرای Gate و revision جاری وابسته باشند. waiver مجاز تنها برای rule قابل استثنا اثر دارد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- انتشار قابل اعتماد و بازتولید دلیل تصمیم.

**هزینه و ریسک پذیرفته‌شده**

- full scan هزینه و latency اضافه دارد. sample برای invariantهای قطعی کافی نیست.

**کنترل ریسک عملیاتی**

- quarantine rate، rule failure distribution، scan bytes، oldest pending run و publish lag.
- اگر validation worker crash کند، run در state ناقص می‌ماند. ruleهای تکمیل‌نشده retry می‌شوند و manifest مصرف‌پذیر صادر نمی‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| missing mandatory field | hard failure هیچ manifest فعال ایجاد نکند. |
| concurrent waiver | waiver خارج از scope مجوز انتشار ندهد. |
| capacity | 40 TB/day در throughput هدف پردازش شود. |
| waiver معتبر برای snapshot A پس از انتشار snapshot B replay شود | انتشار B با waiver A مجاز نباشد. hard rule غیرقابل استثنا همچنان publication را مسدود کند. |
| موج run و throughput اعتبارسنجی | پیک ۱۰۰ run/min با پذیرش p95 کمتر از ۳۰۰ms؛ گزارش نمونه تا ۲ GB با p95 کمتر از ۵ دقیقه و throughput موازی هدف ۵ GB/s. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

قواعد report-only روی dataset منتخب، سپس hard gate برای critical datasets. بازگشت به contract قبلی با نسخه انتشار جدید.

**معیار عبور rollout**

قبل از افزایش datasets enforce شده، اختلاف hard-fail، warning و waiverهای مصرف‌شده در report-only با مالک داده تأیید شود.

**Rollback / Recovery**

gate به contract version قبلی فقط در صورت تأیید دوباره snapshot برگردد. manifest مشکوک deactivate و آخرین snapshot سالم pin شود.

## 8. Review Trigger — شرایط بازنگری

در صورت افزایش بیش از بودجه latency، incremental validation را با اثبات پوشش rule بررسی کنید.

**مسئول بازنگری** — تیم Data Governance و Data Producer

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
