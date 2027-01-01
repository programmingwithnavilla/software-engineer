<div dir="rtl">

# ADR-0001 — Orchestrated itinerary rebooking with durable seat holds

**سامانه** — 68 / Airline Disruption Rebooking

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Travel Operations و Inventory Integration
- **Scope** — Rebooking Worker / Alternative Planner
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

در لغو یا تأخیر پرواز، هزاران مسافر باید گزینه جایگزین سازگار با itinerary داشته باشند. سیستم باید صندلی موقت و تغییر قطعی itinerary را بدون ناهماهنگی کنترل کند.

**مسئله تصمیم**

یک booking حداکثر یک itinerary فعال تأییدشده. hold جایگزین قبل از release مسیر قبلی تا حد policy معتبر باشد.

**فرض بار و اهداف**

- پیک disruption 50,000 booking/min و 5,000 alternative search/s. inventory API محدودیت جدا دارد.
- p95 جست‌وجوی گزینه زیر 1s در ظرفیت پذیرش. p99 شروع پردازش booking زیر 2min پس از event پذیرفته. هیچ itinerary ناپایدار به عنوان confirmed نشان داده نشود.

**خارج از محدوده**

مسیر‌یابی پرواز واقعی، ایمنی عملیاتی و تعیین سیاست حقوق مسافر خارج از rebooking service است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | یک booking حداکثر یک itinerary فعال تأییدشده. hold جایگزین قبل از release مسیر قبلی تا حد policy معتبر باشد. |
| Performance & Scale | پیک disruption 50,000 booking/min و 5,000 alternative search/s. inventory API محدودیت جدا دارد. p95 جست‌وجوی گزینه زیر 1s در ظرفیت پذیرش. p99 شروع پردازش booking زیر 2min پس از event پذیرفته. هیچ itinerary ناپایدار به عنوان confirmed نشان داده نشود. |
| Operability & Recovery | شکست leg دوم باعث release hold موفق اول یا reconcile unknown می‌شود. active itinerary تا تعیین تکلیف قطعی تغییر نمی‌کند. |
| Security & Audit | passenger ownership، محدودیت تماس و notification، audit تغییر booking و scope دسترسی اپراتور. |
| Data integrity | unique فعال rebook saga per booking/version. inventory hold operation ID. active itinerary pointer فقط پس از تأیید legs. وضعیت unknown مسیر جدا. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| ویرایش booking قبل از reserve | پیاده‌سازی کوتاه | مسافر ممکن است مسیر معتبر از دست بدهد | بررسی شد |
| 2PC با همه flight inventory | اتمیک در صورت قرارداد مشترک | availability و وابستگی چند سیستم | بررسی شد |
| Saga و hold محلی با active pointer | جبران و recovery روشن | حالت‌های گذرا و expiry leg | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Saga و hold محلی با active pointer**

- option index فقط candidate و score policy version باشد.
- همه legهای جایگزین با hold idempotent رزرو شوند. نتیجه unknown query شود.
- پس از confirmed legs، active itinerary CAS و release مسیر قبلی بر policy. شکست جزئی جبران و review شود.

**قرارداد اجرایی و مرز سازگاری**

Hold هر leg به expiry مستقل و itinerary attempt متصل باشد. CAS active itinerary باید تأیید معتبر تمام legها را در همان generation اثبات کند. release مسیر قدیم فقط با وضعیت confirmed جدید و policy حفظ تعهد انجام شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- جلوگیری از itinerary کاذب و استقلال inventory.

**هزینه و ریسک پذیرفته‌شده**

- در disruption عمومی صف و inventory saturation بالا می‌روند. hold expiry میان چند leg حساس است.

**کنترل ریسک عملیاتی**

- bookings pending، hold conflict، alternative coverage، unknown inventory و failed rebooking.
- شکست leg دوم باعث release hold موفق اول یا reconcile unknown می‌شود. active itinerary تا تعیین تکلیف قطعی تغییر نمی‌کند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| second leg fails | اولین hold release شود و مسیر قبلی طبق policy حفظ گردد. |
| concurrent choices | فقط یک itinerary active commit شود. |
| regional storm | 50k booking/min با age budget و rate limit. |
| A confirm شود و B پس از timeout نتیجه قطعی ناموفق دهد | مسیر قبلی تا سیاست مجاز حفظ و A با compensation مجاز یا review تعیین تکلیف شود. itinerary نیمه‌تأیید active نشود. |
| Storm همراه محدودیت inventory | در ۵۰ هزار booking/min و ۵ هزار alternative search/s در ظرفیت پذیرش، p95 جست‌وجو کمتر از ۱s و p99 شروع rebooking کمتر از ۲ دقیقه؛ itinerary ناپایدار confirmed نشود. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تمرین disruption مصنوعی، canary مسیر ساده تک-leg، سپس مسیر چند-leg و ابزار manual recovery.

**معیار عبور rollout**

قبل از چند-leg، سنجش disruption مصنوعی، receipt تمام legها و expiry race؛ صفر itinerary ناقص active شرط rollout.

**Rollback / Recovery**

auto-rebook cohort متوقف، sagaهای فعال drain یا compensate شوند. itinerary confirmed تازه فقط با عملیات تغییر مجاز جدید اصلاح شود.

## 8. Review Trigger — شرایط بازنگری

اگر inventory hold/query/release مطمئن نیست، rebooking خودکار برای مسیر مربوط محدود شود.

**مسئول بازنگری** — تیم Travel Operations و Inventory Integration

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
