<div dir="rtl">

# ADR-0001 — Durable incremental answers and atomic submission freeze

**سامانه** — 59 / Online Examination and Grading

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Assessment Platform و مسئول آزمون
- **Scope** — Exam API / Deadline Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

هزاران شرکت‌کننده هم‌زمان آزمون می‌دهند. پاسخ‌ها باید ذخیره و در مهلت مشخص submit شوند. نمره از نسخه سؤال و rubric قابل بازتولید باشد.

**مسئله تصمیم**

نمره فقط از پاسخ‌های commit‌شده تا deadline و نسخه rubric همان attempt محاسبه شود. submit تکراری نتیجه واحد.

**فرض بار و اهداف**

- 100,000 داوطلب هم‌زمان. autosave هر 10s حدود 10,000 write/s، پیک submit 20,000/s نزدیک پایان.
- p95 autosave durable زیر 200ms. Availability ثبت پاسخ هدف 99.99%. p95 submit ack زیر 500ms در ظرفیت پیک.

**خارج از محدوده**

طراحی محتوای سؤال و صحت علمی rubric بر عهده مسئول آزمون است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | نمره فقط از پاسخ‌های commit‌شده تا deadline و نسخه rubric همان attempt محاسبه شود. submit تکراری نتیجه واحد. |
| Performance & Scale | 100,000 داوطلب هم‌زمان. autosave هر 10s حدود 10,000 write/s، پیک submit 20,000/s نزدیک پایان. p95 autosave durable زیر 200ms. Availability ثبت پاسخ هدف 99.99%. p95 submit ack زیر 500ms در ظرفیت پیک. |
| Operability & Recovery | اگر autosave response گم شود، client همان answer revision را retry می‌کند. submission freeze فقط از آخرین commit استفاده و receipt بازیابی می‌شود. |
| Security & Audit | candidate ACL، سؤال تا زمان مجاز، encryption پاسخ، audit grading و کنترل نقش انتشار نمره. |
| Data integrity | DB time cutoff authoritative. unique attempt submit. پاسخ با revision قدیمی overwrite نشود. grading از answer digest ثابت انجام شود. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| ارسال پاسخ‌ها تنها در پایان | ذخیره کمتر | ریسک از دست رفتن پاسخ در قطعی | بررسی شد |
| Client clock و submit بدون server snapshot | UX سریع | clock skew و دستکاری cutoff | بررسی شد |
| Autosave versioned + authoritative freeze | دوام و reproducibility | write traffic و هماهنگی deadline | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Autosave versioned + authoritative freeze**

- هر جواب با attempt/version durable ذخیره شود.
- زمان DB و state در تراکنش cutoff را enforce کند. auto-submit نیز همان transition را اجرا کند.
- grading job فقط از submission frozen با rubric digest استفاده و نتیجه را نسخه‌دار ثبت کند.

**قرارداد اجرایی و مرز سازگاری**

idempotency autosave باید attempt، سوال و revision ورودی را bind کند. deadline از زمان معتبر DB در نقطه commit تعریف شود. submission frozen شامل digest پاسخ‌ها و cutoff است و هر اصلاح نمره revision مستقل دارد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- بازیابی پس از قطع و نمره قابل دفاع.

**هزینه و ریسک پذیرفته‌شده**

- پیک نزدیک deadline نیازمند admission و ظرفیت write کافی است. reconnect UX باید واضح باشد.

**کنترل ریسک عملیاتی**

- autosave error، submit queue backlog، late answer reject، grade mismatch و duplicate submission.
- اگر autosave response گم شود، client همان answer revision را retry می‌کند. submission freeze فقط از آخرین commit استفاده و receipt بازیابی می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| connection loss | آخرین revision تأییدشده بازیابی شود. |
| submit race | فقط یک submission و grade request ایجاد شود. |
| load | 20k submit/s با p95 ≤500ms. |
| ACK آخرین autosave گم شود و بعد از freeze همان درخواست retry شود | receipt قبلی در صورت commit معتبر برگردد. اگر عملیات قبل از freeze ثبت نشده بود، submission تغییر نکند. |
| Autosave هم‌زمان با موج submit | در ۱۰۰ هزار داوطلب، ۱۰ هزار autosave/s و پیک ۲۰ هزار submit/s، p95 ثبت پایدار پاسخ کمتر از ۲۰۰ms و p95 receipt submit کمتر از ۵۰۰ms باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

آزمون کوچک با fault injection و rehearsal روز آزمون، سپس افزایش cohort. در incident state و receipt را reconcile کنید.

**معیار عبور rollout**

تمرین offline/reconnect و بار هم‌زمان deadline را با rubric و زمان معتبر آزمایشی انجام دهید. zero overwrite پس از freeze شرط ورود آزمون واقعی.

**Rollback / Recovery**

تغییر rubric بعد از آزمون با grade revision و audit. در incident ثبت پاسخ، cohort جدید pause و attemptهای موجود با state durable ادامه یا policy extension مجاز بگیرند.

## 8. Review Trigger — شرایط بازنگری

اگر سیاست زمان ارفاقی نیاز است، extension صریح قبل از freeze و با audit ثبت شود.

**مسئول بازنگری** — تیم Assessment Platform و مسئول آزمون

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
