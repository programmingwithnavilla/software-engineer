<div dir="rtl">

# ADR-0001 — Immutable result revisions with authorized release and correction events

**سامانه** — 67 / Clinical Laboratory Result Delivery

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Lab Integration و Clinical Data Owners
- **Scope** — Result Release API / Release Eligibility Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

آزمایشگاه نتیجه را از دستگاه/سامانه منبع دریافت می‌کند و بعد از بررسی مسئول مجاز، نتیجه نسخه‌دار را به پزشک یا بیمار مجاز منتشر می‌کند. اصلاح نتیجه باید قابل پیگیری باشد.

**مسئله تصمیم**

نتیجه اولیه/اصلاحی فقط پس از مجوز release با version معتبر نمایش داده شود. نتیجه تاریخی overwrite نشود.

**فرض بار و اهداف**

- 500,000 observations/day، پیک 3,000 ingest/s و 8,000 result view/s.
- p95 ingest durable زیر 250ms. p99 انتشار نتیجه release شده زیر 30s. Availability مشاهده هدف 99.95%.

**خارج از محدوده**

تفسیر بالینی نتیجه و تصمیم درمانی خارج از سامانه انتقال نتیجه است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | نتیجه اولیه/اصلاحی فقط پس از مجوز release با version معتبر نمایش داده شود. نتیجه تاریخی overwrite نشود. |
| Performance & Scale | 500,000 observations/day، پیک 3,000 ingest/s و 8,000 result view/s. p95 ingest durable زیر 250ms. p99 انتشار نتیجه release شده زیر 30s. Availability مشاهده هدف 99.95%. |
| Operability & Recovery | اگر portal پس از دریافت release پاسخ ندهد، delivery receipt unknown و همان version retry می‌شود. receiver نسخه قدیمی را کنار می‌گذارد. |
| Security & Audit | حداقل دسترسی پرونده، کنترل هویت گیرنده، encryption، audit read و عدم PII در log. |
| Data integrity | unique accession/revision. release و outbox اتمیک با expected version. اصلاحیه revision جدید و previous_revision_id. receiver از version قدیمی عبور نکند. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| نمایش مستقیم هر observation منبع | سرعت | داده اولیه و بدون بررسی منتشر می‌شود | بررسی شد |
| ویرایش نتیجه منتشرشده در محل | اصلاح سریع | history و receipt قبلی مبهم | بررسی شد |
| Versioned result و explicit release | ردیابی اصلاحیه و کنترل انتشار | زمان review و state management | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Versioned result و explicit release**

- observationهای منبع با event ID dedup و revision جدا ثبت شوند.
- reviewer مجاز نسخه مشخص را release و outbox را commit کند.
- اصلاحیه revision تازه با linkage و delivery event جدید منتشر شود. portal version guard داشته باشد.

**قرارداد اجرایی و مرز سازگاری**

مشاهده نتیجه باید revision منتشرشده و status correction را نشان دهد. گیرنده و reviewer بر اساس policy جاری مجوز دارند. تحویل قدیمی پس از اصلاحیه نباید نسخه نمایش را برگرداند، ولی شواهد رسید قبلی حفظ می‌شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- رعایت مرز release و audit نتیجه، بدون حذف تاریخچه.

**هزینه و ریسک پذیرفته‌شده**

- review backlog و تأخیر delivery باید پایش شوند. سیاست نمایش نتیجه اصلاح‌شده لازم است.

**کنترل ریسک عملیاتی**

- unreleased age، delivery lag، correction acknowledgement، rejected scope و duplicate observations.
- اگر portal پس از دریافت release پاسخ ندهد، delivery receipt unknown و همان version retry می‌شود. receiver نسخه قدیمی را کنار می‌گذارد.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| duplicate source observation | رکورد تکراری ایجاد نشود. |
| release vs correction | هر release به نسخه مورد تأیید اشاره کند. |
| late delivery | نسخه قدیمی روی نسخه جدید overwrite نشود. |
| نسخه ۲ منتشر شود و delivery receipt نسخه ۱ بعداً برسد | portal نسخه ۲ را حفظ کند؛ receipt به نسخه ۱ نسبت داده شود و correction جدید یا اعلان تکراری ایجاد نشود. |
| Ingest و تحویل نتیجه منتشرشده | در پیک ۳ هزار ingest/s و ۸ هزار view/s، p95 ثبت پایدار کمتر از ۲۵۰ms و p99 انتشار revision منتشرشده کمتر از ۳۰s باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا integration test با داده مصنوعی، review shadow و rollout برای یک واحد آزمایشگاه با audit.

**معیار عبور rollout**

از نتایج آزمایشی با correction و گیرنده نامعتبر استفاده کنید. rollout تنها پس از برابری revision منتشرشده و تاریخچه تحویل برای همه نمونه‌ها.

**Rollback / Recovery**

انتشار خودکار cohort جدید pause و مسیر release مجاز قبلی حفظ شود. اصلاح نتیجه با revision جدید و تأیید reviewer انجام شود.

## 8. Review Trigger — شرایط بازنگری

اگر source شناسه پایدار observation ندارد، قرارداد integration و reconciliation قبل از انتشار اصلاح شود.

**مسئول بازنگری** — تیم Lab Integration و Clinical Data Owners

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
