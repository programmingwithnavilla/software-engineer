<div dir="rtl">

# ADR-0001 — Versioned subscription timeline with immutable period invoices

**سامانه** — 62 / Subscription Billing and Proration

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Billing و Finance
- **Scope** — Billing Worker / Proration Calculator
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

سرویس SaaS با طرح ماهانه/سالانه باید ارتقا، تنزل، لغو، تمدید و مصرف را محاسبه کند. مبلغ تغییر میان‌دوره باید بر زمان و نسخه قیمت قابل بازتولید باشد.

**مسئله تصمیم**

هر subscription/period/charge-kind یک اثر مالی قطعی داشته باشد. invoice صادره immutable و rounding deterministic است.

**فرض بار و اهداف**

- 5M subscription فعال، پیک 1,000 plan-change/s و 10,000 billing item/s در موج پایان ماه.
- p95 تغییر plan زیر 250ms. batch ماهانه برای 5M اشتراک زیر 4h در ظرفیت تمرینی. duplicate invoice صفر.

**خارج از محدوده**

نرخ‌گذاری تجاری plan و امضای قرارداد مالی خارج از engine billing است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | هر subscription/period/charge-kind یک اثر مالی قطعی داشته باشد. invoice صادره immutable و rounding deterministic است. |
| Performance & Scale | 5M subscription فعال، پیک 1,000 plan-change/s و 10,000 billing item/s در موج پایان ماه. p95 تغییر plan زیر 250ms. batch ماهانه برای 5M اشتراک زیر 4h در ظرفیت تمرینی. duplicate invoice صفر. |
| Operability & Recovery | اگر payment پس از dispatch timeout کند، invoice در pending collection است و worker همان reference را استعلام می‌کند. retry تازه اثر تازه نیست. |
| Security & Audit | کنترل مالکیت subscription، تفکیک تغییر قیمت و تأیید، secret پرداخت محدود و audit. |
| Data integrity | unique subscription_id/period/kind طبق semantics. interval UTC یا billing timezone قرارداد و سیاست rounding مشخص. تغییر مالی با adjustment line. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| محاسبه از plan فعلی هنگام هر bill | ساده | نرخ تاریخی و تغییر میان‌دوره گم می‌شود | بررسی شد |
| Update مستقیم invoice قبلی | اصلاح سریع | audit و reproducibility خراب می‌شود | بررسی شد |
| Timeline قیمت و adjustment immutable | محاسبه تاریخی و سند اصلاحی | پیچیدگی interval و rounding | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Timeline قیمت و adjustment immutable**

- هر plan change effective time و old/new price id داشته باشد.
- proration بر interval باقی‌مانده و policy rounding محاسبه و lineهای credit/debit ذخیره شوند.
- Invoice unique operation و charge idempotent. payment unknown با استعلام حل شود.

**قرارداد اجرایی و مرز سازگاری**

Timeline باید ترتیب چند plan change با effective_at مساوی را تعیین کند و از overlap بازه‌های مؤثر جلوگیری کند. rounding و currency minor units در invoice pin شود. اختلاف جمع بر اساس policy rounding به line مشخص تخصیص یابد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- تاریخچه مالی و قابلیت اجرای مجدد batch.

**هزینه و ریسک پذیرفته‌شده**

- تغییر timezone و مرز billing period پیچیدگی دارند. عقب‌گرد تغییر قیمت نیازمند adjustment است.

**کنترل ریسک عملیاتی**

- invoice duplicate invariant، billing lag، proration mismatch، unknown payment، retry queue.
- اگر payment پس از dispatch timeout کند، invoice در pending collection است و worker همان reference را استعلام می‌کند. retry تازه اثر تازه نیست.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| mid-period upgrade | credit و debit با expected golden data برابر باشند. |
| retry billing | invoice/charge جدید ساخته نشود. |
| capacity | 5M subscriptions در 4h پردازش شود. |
| دو plan change هم‌زمان در وسط دوره با ترتیب دریافت متفاوت | حالت نهایی و جمع credit/debit طبق ترتیب ثابت منبع یکسان باشد. invoice تکراری اثر مالی اضافه نسازد. |
| تغییر plan در موج billing | در هزار plan-change/s و ۱۰ هزار billing item/s، p95 plan change کمتر از ۲۵۰ms و batch پنج میلیون اشتراک زیر ۴ ساعت با duplicate invoice صفر باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

shadow billing روی نمونه دوره‌های قبلی، مقایسه مالی و approval. rollout cohort کوچک و reconcile روزانه.

**معیار عبور rollout**

پیش از cohort بعدی، برابری lineها و جمع cents در batch سایه و reconcile receiptهای charge در نسل فعلی اثبات شود.

**Rollback / Recovery**

batch تولید invoice تازه pause و price policy قبلی از effective date مناسب فعال شود. invoice صادره با credit/adjustment اصلاح شود.

## 8. Review Trigger — شرایط بازنگری

اگر قرارداد proration متفاوت است policy per plan نسخه‌دار و caseهای مرزی مالی تأیید شود.

**مسئول بازنگری** — تیم Billing و Finance

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
