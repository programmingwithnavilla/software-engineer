<div dir="rtl">

# ADR-0001 — Versioned adjudication workflow with explicit review and payout gate

**سامانه** — 63 / Insurance Claim Adjudication

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Claims Domain و Finance Payments
- **Scope** — Adjudication Worker / Coverage Decision Engine
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

در سناریوی فرضی بیمه، مشتری خسارت ثبت می‌کند. سیستم وضعیت پوشش، مدارک و قواعد را بررسی و پرونده مبهم را به کارشناس ارجاع می‌دهد. پرداخت نیازمند تصمیم تأییدشده است.

**مسئله تصمیم**

پرداخت بدون تصمیم approved و amount/version معتبر ایجاد نشود. دلیل تصمیم به evidence و policy version وابسته است.

**فرض بار و اهداف**

- 100,000 claim/day، پیک 1,500 claim update/s و 4,000 status query/s.
- p95 پذیرش claim زیر 350ms. p95 شروع بررسی خودکار زیر 30s. زمان review انسانی جدا سنجیده شود.

**خارج از محدوده**

تصمیم‌های حقوقی و ضوابط واقعی بیمه در این تمرین با policy فرضی ارائه شده‌اند.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | پرداخت بدون تصمیم approved و amount/version معتبر ایجاد نشود. دلیل تصمیم به evidence و policy version وابسته است. |
| Performance & Scale | 100,000 claim/day، پیک 1,500 claim update/s و 4,000 status query/s. p95 پذیرش claim زیر 350ms. p95 شروع بررسی خودکار زیر 30s. زمان review انسانی جدا سنجیده شود. |
| Operability & Recovery | اگر payout provider timeout کند، پرونده approved باقی می‌ماند اما payout unknown ثبت می‌شود و همان operation استعلام می‌گردد. |
| Security & Audit | مدارک حساس رمزنگاری و حداقل access، تأیید نقش مستقل، audit تصمیم و پرداخت. |
| Data integrity | مبلغ واحد خرد و currency. unique payout operation per approved decision/leg. evidence و coverage version immutable. review با CAS claim. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Rule engine stateless بر policy امروز | ساده | نتیجه تاریخی نادرست و evidence نامشخص | بررسی شد |
| تمام بررسی دستی | انعطاف بالا | queue و throughput محدود | بررسی شد |
| Workflow versioned خودکار + human review | دلیل و state قابل بازیابی | هماهنگی rule و ظرفیت بررسی | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Workflow versioned خودکار + human review**

- coverage snapshot براساس تاریخ رخداد و version ثبت شود.
- نتیجه deny/approve/review با دلیل و evidence digest ذخیره شود. موارد نامطمئن به کارشناس برود.
- payout فقط از تصمیم معتبر با operation ID صادر و نتیجه نامعلوم استعلام شود.

**قرارداد اجرایی و مرز سازگاری**

approval به evidence revision و coverage snapshot متصل بماند. اگر مدرک تازه قبل از payout تأیید قبلی را بی‌اعتبار کند، اثر جدید فقط با approval نسخه تازه ثبت شود. پرداخت صادرشده با revision جدید خودکار تکرار نمی‌شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- تصمیم و پرداخت قابل ردیابی و audit.

**هزینه و ریسک پذیرفته‌شده**

- قواعد کسب‌وکار و مدارک متفاوت، خطای policy را ممکن می‌کنند. ظرفیت انسانی باید مدل شود.

**کنترل ریسک عملیاتی**

- oldest case، review queue، missing evidence، payout unknown و policy mismatch.
- اگر payout provider timeout کند، پرونده approved باقی می‌ماند اما payout unknown ثبت می‌شود و همان operation استعلام می‌گردد.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| policy historical | claim با تاریخ قبل از تغییر rate به نسخه درست متصل شود. |
| double approve | payout duplicate ایجاد نشود. |
| provider timeout | state unknown بدون اعلام کاذب موفقیت باقی بماند. |
| مدرک تازه در فاصله approval تا dispatch payout وارد شود | اگر طبق policy تأیید قبلی منقضی شد، payout جدید آغاز نشود و پرونده به review برگردد. اثر ارسال‌شده UNKNOWN جدا تطبیق یابد. |
| پذیرش claim و شروع ارزیابی | در پیک ۱۵۰۰ update/s و ۴۰۰۰ status query/s، p95 پذیرش claim کمتر از ۳۵۰ms و شروع بررسی خودکار کمتر از ۳۰s باشد؛ زمان review انسانی جدا. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا shadow تصمیم در کنار فرآیند انسانی، validation با نمونه پرونده، سپس automated low-complexity cohort.

**معیار عبور rollout**

قواعد coverage و approval را با داده مصنوعی، مدارک ناقص و تغییر مبلغ مقایسه کنید. گسترش خودکار تنها با تأیید کنترل payout.

**Rollback / Recovery**

automatic adjudication را به human-review mode برگردانید. تصمیم‌های صادره نسخه قبلی audit و پرداخت‌های ثبت‌شده reconcile شوند.

## 8. Review Trigger — شرایط بازنگری

اگر policy داده تاریخی ناقص دارد، پرونده به review ارجاع و قرارداد منبع اصلاح شود.

**مسئول بازنگری** — تیم Claims Domain و Finance Payments

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
