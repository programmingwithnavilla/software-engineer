<div dir="rtl">

# ADR-0001 — Immutable IDs with transactional compatibility gate

**سامانه** — 42 / Schema Registry and Compatibility

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Data Platform و مالک قرارداد دامنه
- **Scope** — Registry API / Compatibility Engine
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

تیم‌های مستقل رویدادهای دارای schema تولید می‌کنند. تغییر schema باید با قرارداد مصرف‌کنندگان موجود سازگار باشد و schema هر پیام با شناسه immutable قابل بازیابی باشد.

**مسئله تصمیم**

Schema ID هرگز به محتوای دیگری تخصیص نیابد. compatibility policy منتشرشده روی همه نسخه‌های لازم اجرا شود.

**فرض بار و اهداف**

- 80,000 resolve/s و 40 ثبت schema/s در پیک. SDK cache hit هدف 99% برای IDهای تکراری.
- Availability resolve هدف 99.99%. p99 resolve cache گرم زیر 15ms. p95 validation schema زیر 500ms برای schema تا 100 KB.

**خارج از محدوده**

Serialization کتابخانه هر زبان و اصلاح schemaهای breaking در برنامه مصرف‌کننده خارج از محدوده است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | Schema ID هرگز به محتوای دیگری تخصیص نیابد. compatibility policy منتشرشده روی همه نسخه‌های لازم اجرا شود. |
| Performance & Scale | 80,000 resolve/s و 40 ثبت schema/s در پیک. SDK cache hit هدف 99% برای IDهای تکراری. Availability resolve هدف 99.99%. p99 resolve cache گرم زیر 15ms. p95 validation schema زیر 500ms برای schema تا 100 KB. |
| Operability & Recovery | اگر Registry هنگام decode قطع باشد، SDK ID شناخته‌شده را از cache immutable می‌خواند. ID ناشناخته به retry/DLQ می‌رود و حدس schema مجاز نیست. |
| Security & Audit | مالکیت subject، approval policy تغییر ناسازگار، محدودیت recursion و اندازه schema، audit ثبت. |
| Data integrity | همه writer/readerهای مشمول policy با تاریخچه بررسی شوند. درج version جدید و خواندن policy تحت قفل/CAS subject انجام شود. ID فقط به fingerprint ثابت اشاره دارد. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Schema embed در هر پیام | مصرف مستقل از registry | payload حجیم و کنترل تکامل پراکنده | بررسی شد |
| Registry با latest schema | integration ساده | پیام قدیمی روی schema جدید ممکن است decode نشود | بررسی شد |
| ID immutable و compatibility gate per subject | decode قابل بازتولید و governance | هزینه مدیریت version، dependency و history | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**ID immutable و compatibility gate per subject**

- canonical fingerprint یکتا و ID ثابت صادر شود. payload شامل schema_id باشد.
- ثبت version با lock subject و بررسی mode و history کامل در یک مرز سازگاری انجام شود.
- SDK schema ID ثابت را cache کند. نبود ID معتبر خطای decode است و به DLQ قابل پیگیری برود.

**قرارداد اجرایی و مرز سازگاری**

شناسه schema و محتوای canonical آن باید در scope منطقی Registry یکتا و تغییرناپذیر باشند. compatibility mode نسخه‌دار است و ثبت schema باید با policy revision همان subject commit شود. حذف subject نباید resolve تاریخچه را از بین ببرد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- استقلال deploy سازگار producer و consumer و replay پیام تاریخی.

**هزینه و ریسک پذیرفته‌شده**

- validation history بزرگ و reference graph هزینه دارد. نسخه incompatible نیازمند قرارداد مهاجرت جداگانه است.

**کنترل ریسک عملیاتی**

- validation latency، خطای compatibility، cache hit، dependency cycle و orphan reference.
- اگر Registry هنگام decode قطع باشد، SDK ID شناخته‌شده را از cache immutable می‌خواند. ID ناشناخته به retry/DLQ می‌رود و حدس schema مجاز نیست.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| historical replay | رویداد نسخه 1 با ID ثابت پس از نسخه 12 decode شود. |
| concurrent register | دو تغییر ناسازگار تحت یک policy هم‌زمان پذیرفته نشوند. |
| load | 80k resolve/s و p99 ≤15ms با cache گرم. |
| تغییر compatibility mode هم‌زمان با register | register تنها با revision معتبر جاری commit شود یا conflict بگیرد. ID صادرشده قدیمی قابل decode باقی بماند. |
| بار resolve و ثبت schema هم‌زمان | ۸۰ هزار resolve/s و ۴۰ register/s با cache گرم، p99 resolve کمتر از ۱۵ms و p95 validation برای schema تا ۱۰۰ KB کمتر از ۵۰۰ms باشد؛ hit rate IDهای تکراری ثبت شود. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

فعال‌سازی ابتدا در CI به صورت report-only، سپس enforce روی subjectهای جدید و انتقال تدریجی قدیمی.

**معیار عبور rollout**

فعال‌سازی enforce برای subject بعدی منوط به موفقیت historical replay و صفر ثبت ناسازگار در نمونه‌های مرجع باشد.

**Rollback / Recovery**

Policy قبلی با revision جدید فعال شود. schema ID صادرشده حذف یا تغییر محتوا نکند. producer release را به contract compatible پیشین بازگردانید.

## 8. Review Trigger — شرایط بازنگری

اگر تغییر breaking ضروری است subject جدید و برنامه dual-read/write و retirement طراحی شود.

**مسئول بازنگری** — تیم Data Platform و مالک قرارداد دامنه

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
