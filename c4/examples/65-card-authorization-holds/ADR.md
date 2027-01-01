<div dir="rtl">

# ADR-0001 — Authoritative balance reservation with durable hold state machine

**سامانه** — 65 / Card Authorization and Holds

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Card Core و Ledger
- **Scope** — Authorization API / Hold Transition Guard
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

پرداخت کارت ابتدا authorization و hold مبلغ ایجاد می‌کند. پذیرنده ممکن است بعداً capture کامل/جزئی یا reversal انجام دهد. موجودی قابل مصرف و اثر ledger باید درست باقی بماند.

**مسئله تصمیم**

hold amount = remaining + captured + released طبق وضعیت. مجموع مصرف و hold از limit مجاز تجاوز نکند.

**فرض بار و اهداف**

- 40,000 authorization/s و 10,000 capture/reversal/s پیک. بار کارت‌های داغ skew دارد.
- p99 authorization داخلی زیر 100ms. Availability هدف 99.99%. هیچ reserve بیش از available مجاز صادر نشود.

**خارج از محدوده**

قواعد interchange، قرارداد شبکه کارت و clearing واقعی در این تمرین فرضی است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | hold amount = remaining + captured + released طبق وضعیت. مجموع مصرف و hold از limit مجاز تجاوز نکند. |
| Performance & Scale | 40,000 authorization/s و 10,000 capture/reversal/s پیک. بار کارت‌های داغ skew دارد. p99 authorization داخلی زیر 100ms. Availability هدف 99.99%. هیچ reserve بیش از available مجاز صادر نشود. |
| Operability & Recovery | اگر ledger hold موفق شود و پاسخ timeout گردد، operation unknown است. authorization تازه با شناسه قبلی query می‌شود و نتیجه قطعی بازگردانده می‌شود. |
| Security & Audit | tokenized card reference، TLS و کنترل نقش مالی، log بدون PAN/secret، replay protection. |
| Data integrity | authoritative spendable balance در Ledger تحت عملیات اتمیک. state local پس از قطعی outcome reconcile شود. partial capture مجموع از authorized amount بیشتر نشود. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| خواندن cache موجودی سپس ثبت debit | latency کم | race و overspend | بررسی شد |
| Debit کامل هنگام authorization | اثر مالی ساده | رفتار hold/capture و partial را نمی‌دهد | بررسی شد |
| Atomic ledger hold + durable local operation | حفظ available و reconciliation | هماهنگی نتیجه نامعلوم و expiry | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Atomic ledger hold + durable local operation**

- operation ID ثابت پیش از درخواست ledger ذخیره شود.
- ledger رزرو و available را اتمیک کنترل کند. capture/reverse به همان hold و remaining معتبر وابسته باشد.
- timeout unknown با query همان effect حل شود. expiry در ledger تحت انتقال معتبر release گردد.

**قرارداد اجرایی و مرز سازگاری**

available balance بر اساس ledger authoritative و همه Holdها محاسبه شود. شناسه auth/capture در دامنه شبکه و حساب با مبلغ و currency ثابت bind شود. capture دیررس بعد از expiry تنها از مسیر قرارداد شبکه و کنترل موجودی تازه ممکن است.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- کنترل spendable balance و idempotency مالی.

**هزینه و ریسک پذیرفته‌شده**

- خرابی ledger availability authorization را محدود می‌کند. policy late capture و network adjustment صریح لازم است.

**کنترل ریسک عملیاتی**

- authorization latency، available invariant، late capture، unknown ledger effects و expiry lag.
- اگر ledger hold موفق شود و پاسخ timeout گردد، operation unknown است. authorization تازه با شناسه قبلی query می‌شود و نتیجه قطعی بازگردانده می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| concurrent auth | available کمتر از صفر نشود. |
| partial capture duplicate | اثر مالی دوباره ایجاد نشود. |
| expiry vs capture | state one-winner و reconcile deterministic باشد. |
| captured amount جزئی و duplicate reversal هم‌زمان | فقط remaining مجاز آزاد شود، جمع capture از authorization تجاوز نکند و capture قطعی معکوس خودکار نشود. |
| بار authorization و capture رقابتی | در ۴۰ هزار authorization/s و ۱۰ هزار capture/reversal/s، p99 authorization داخلی کمتر از ۱۰۰ms و صفر reserve مازاد available باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

shadow authorization با حساب آزمایشی، golden ledger cases و failover drill، سپس درصد کم شبکه.

**معیار عبور rollout**

تست golden ledger شامل partial capture، expire و duplicate network message قبل از cohort واقعی با صفر مغایرت ledger انجام شود.

**Rollback / Recovery**

rollout مسیر authorization جدید pause، مسیر قبلی از state authoritative استفاده کند. holdهای ایجادشده و network پیام‌های دیررس reconcile شوند.

## 8. Review Trigger — شرایط بازنگری

اگر ledger عملیات reserve/capture اتمیک ندارد، قرارداد آن قبل از rollout اصلاح شود.

**مسئول بازنگری** — تیم Card Core و Ledger

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
