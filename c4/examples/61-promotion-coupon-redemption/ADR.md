<div dir="rtl">

# ADR-0001 — Deterministic rule pricing with transactional redemption hold

**سامانه** — 61 / Promotion and Coupon Redemption

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Commerce Pricing و Marketing
- **Scope** — Pricing API / Discount Composition Engine
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

فروشگاه چند کانال باید تخفیف‌های مشروط، کوپن یک‌بارمصرف و سقف مصرف کمپین را در checkout ارزیابی کند و مبلغ نهایی را روی نسخه قواعد ثابت ثبت کند.

**مسئله تصمیم**

تعداد redeem قطعی و hold معتبر از cap عبور نکند. تخفیف و rounding با rule version ثابت باشد.

**فرض بار و اهداف**

- 50,000 pricing check/s و 8,000 redemption reserve/s در پیک فروش.
- p95 pricing زیر 50ms برای سبد تا 100 قلم. p95 reserve زیر 120ms. Availability check هدف 99.99%.

**خارج از محدوده**

نهایی‌سازی سفارش و عملیات پرداخت در سرویس checkout باقی می‌ماند.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | تعداد redeem قطعی و hold معتبر از cap عبور نکند. تخفیف و rounding با rule version ثابت باشد. |
| Performance & Scale | 50,000 pricing check/s و 8,000 redemption reserve/s در پیک فروش. p95 pricing زیر 50ms برای سبد تا 100 قلم. p95 reserve زیر 120ms. Availability check هدف 99.99%. |
| Operability & Recovery | اگر checkout بعد از reserve قطع شود، hold به expiry می‌رسد یا نتیجه سفارش استعلام می‌شود. release و commit رقابتی با state CAS حل می‌شوند. |
| Security & Audit | code hash و rate limit probe، کنترل نقش publish، ACL tenant و audit manual override. |
| Data integrity | شرط used+reserved ≤ cap در یک تراکنش. coupon single-use قید unique active/customer مناسب. quote hash و نسخه قواعد در سفارش pin. Quote به صورت token امضاشده بدون write هر بار صادر و snapshot هنگام reserve پذیرفته‌شده ذخیره می‌شود. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| محاسبه و شمارش در cache | latency کم | race سقف و عدم دوام | بررسی شد |
| ثبت مصرف فقط بعد از payment | ساده | دو checkout ممکن است cap را مصرف کنند | بررسی شد |
| Quote versioned + atomic reservation | سقف و مبلغ قابل دفاع | hold و release جبرانی | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Quote versioned + atomic reservation**

- قواعد eligible با order و stacking ثابت روی basket محاسبه شود.
- Quote امضاشده روی basket hash، rule version و expiry صادر و هنگام reserve پذیرفته‌شده ذخیره شود.
- Redemption reserve شرط cap و idempotency را اتمیک بررسی کند. commit قطعی یا release انجام شود.

**قرارداد اجرایی و مرز سازگاری**

Quote باید basket hash، ارزیابی currency و rule version داشته باشد. reserve و commit به quote پذیرفته‌شده و کلید operation bind شود. cancel/expiry فقط reservation فعال همان generation را آزاد کند.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- قیمت منطقی و جلوگیری از مصرف بیش از سقف.

**هزینه و ریسک پذیرفته‌شده**

- کمپین پرتقاضا hot bucket می‌سازد. شارد escrow فقط با حفظ cap بررسی شود.

**کنترل ریسک عملیاتی**

- quote mismatch، reserve conflict، cap overshoot invariant، expiry lag و p95 pricing.
- اگر checkout بعد از reserve قطع شود، hold به expiry می‌رسد یا نتیجه سفارش استعلام می‌شود. release و commit رقابتی با state CAS حل می‌شوند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| concurrent last coupon | حداکثر یک reserve موفق. |
| rule change | quote پذیرفته قبل از expiry طبق policy نسخه قبلی محاسبه شود. |
| peak | 50k quotes/s p95≤50ms. |
| رقابت commit کوپن و release منقضی و Retry checkout قدیمی | فقط یک transition نهایی معتبر ثبت شود. ظرفیت کمپین از دست نرود و redemption جدید با replay quote مصرف نشود. |
| Reserve کمپین داغ در کنار pricing | در ۵۰ هزار pricing/s برای سبد تا ۱۰۰ قلم و ۸ هزار reserve/s، p95 قیمت کمتر از ۵۰ms و p95 رزرو کمتر از ۱۲۰ms بدون نقض cap باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

shadow quote مقایسه با checkout قدیمی، rollout کمپین محدود و سپس cap enforcement.

**معیار عبور rollout**

قیمت‌گذاری golden basket و کمپین cap محدود را روی داده مصنوعی بررسی کنید. launch فقط پس از صفر over-redemption و برابری مبلغ quote.

**Rollback / Recovery**

نسخه rule سالم قبلی فعال شود. quoteهای پذیرفته طبق expiry و policy قبلی معتبر بمانند. holdهای موجود reconcile شوند.

## 8. Review Trigger — شرایط بازنگری

اگر contention cap از SLO فراتر رفت، escrow budget per channel با reconciliation بررسی شود.

**مسئول بازنگری** — تیم Commerce Pricing و Marketing

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
