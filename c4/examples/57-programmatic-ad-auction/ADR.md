<div dir="rtl">

# ADR-0001 — Deadline-driven parallel bidding with atomic budget holds

**سامانه** — 57 / Programmatic Advertising Auction

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Ads Platform و Finance Attribution
- **Scope** — Auction API / Winner Selector
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

برای نمایش تبلیغ، چند bidder باید در مهلت کوتاه bid برگردانند. سرویس حراج بر اساس policy و اولویت قیمت برنده را انتخاب و مصرف بودجه را قابل ردیابی کند.

**مسئله تصمیم**

bid خارج deadline یا خارج policy وارد winner نشود. مصرف بودجه بیش از سقف authoritative مجاز نیست.

**فرض بار و اهداف**

- 100,000 auction/s پیک و fan-out میانگین 5 bidder، حدود 500,000 outbound bid/s.
- p95 auction زیر 80ms و hard deadline 120ms. Availability پاسخ معتبر یا no-bid هدف 99.99%.

**خارج از محدوده**

نمایش creative و قرارداد تجاری تبلیغ‌دهنده خارج از auction engine است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | bid خارج deadline یا خارج policy وارد winner نشود. مصرف بودجه بیش از سقف authoritative مجاز نیست. |
| Performance & Scale | 100,000 auction/s پیک و fan-out میانگین 5 bidder، حدود 500,000 outbound bid/s. p95 auction زیر 80ms و hard deadline 120ms. Availability پاسخ معتبر یا no-bid هدف 99.99%. |
| Operability & Recovery | اگر بودجه winner timeout دهد، نتیجه unknown استعلام می‌شود. تا تعیین تکلیف و وجود زمان، candidate بعدی بدون double reserve انتخاب نمی‌شود. |
| Security & Audit | حداقل context مجاز، bidder identity، creative eligibility، محدودیت نرخ و عدم افشای داده شخصی خام. |
| Data integrity | winner فقط بعد از budget reserve معتبر. اگر impression نیامد TTL release. event_id و reservation id یکتا. قواعد قیمت و tie-break ثابت. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| فرآیند ترتیبی bidderها | پیاده‌سازی آسان | tail latency با fan-out بالا | بررسی شد |
| حراج موازی با بودجه eventual | سرعت بیشتر | ریسک overspend هنگام concurrency | بررسی شد |
| Parallel deadline + authoritative hold | latency کنترل‌شده و سقف خرج | هزینه reservation و timeout compensation | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Parallel deadline + authoritative hold**

- deadline از ابتدای request ثابت باشد و هر bidder timeout محدود داشته باشد.
- رتبه‌بندی قواعد floor و tie-break را deterministic اعمال کند. candidate بعدی فقط در بودجه زمانی در دسترس.
- رزرو atomic budget قبل از پاسخ winner. impression یک بار commit و hold منقضی آزاد شود.

**قرارداد اجرایی و مرز سازگاری**

Hold بودجه به campaign، currency، auction_id و مبلغ حداکثر تعهد وابسته است. impression بعد از expiry نمی‌تواند hold تازه بدون سیاست مالی ایجاد کند. deadline شامل latency reserve است؛ برنده زمانی معتبر است که reserve قطعی قبل از پاسخ ثبت شود. در صورت پایان deadline بدون اعلام winner، hold باید با شناسه ثابت release یا تا expiry تعیین تکلیف شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- پاسخ سریع و مصرف بودجه قابل حسابرسی.

**هزینه و ریسک پذیرفته‌شده**

- bidder کند یا budget hotspot ممکن است no-bid را زیاد کند. escrow budget در مقیاس بالا ارزیابی شود.

**کنترل ریسک عملیاتی**

- auction deadline miss، no-bid rate، fan-out latency، reserve rejects، duplicate impression و spend invariant.
- اگر بودجه winner timeout دهد، نتیجه unknown استعلام می‌شود. تا تعیین تکلیف و وجود زمان، candidate بعدی بدون double reserve انتخاب نمی‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| late bid | بعد از deadline برنده نشود. |
| last budget | دو auction هم‌زمان از سقف عبور نکنند. |
| load | 100k auction/s با p95 ≤80ms و no runaway fanout. |
| Reserve موفق شود ولی auction response گم شود و impression duplicate/late برسد | اثر مالی فقط با operation همان hold و طبق قرارداد زمان impression ثبت شود. hold رهاشده به مبلغ جدید خودکار تبدیل نشود. |
| Hard deadline در fan-out و reserve رقابتی | در ۱۰۰ هزار auction/s و میانگین ۵ bidder، p95 کمتر از ۸۰ms باشد و تصمیم نهایی حداکثر تا deadline تعریف‌شده ۱۲۰ms گرفته شود و bid دیررس برنده نشود. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا bidder محدود و shadow ranking، بودجه کم آزمایشی، سپس افزایش traffic و fan-out تحت guardrail.

**معیار عبور rollout**

pilot با بودجه سقف‌دار مصنوعی، reserve رقابتی و impression دیررس؛ صفر budget violation و latency هدف شرط افزایش bidder.

**Rollback / Recovery**

auction policy نسخه قبلی با cohort تازه فعال شود. budget holdهای صادرشده تا نتیجه impression/expiry reconcile شوند.

## 8. Review Trigger — شرایط بازنگری

اگر contention بودجه زیاد است، partitioned escrow با سقف تضمین‌شده و reconciliation بررسی شود.

**مسئول بازنگری** — تیم Ads Platform و Finance Attribution

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
