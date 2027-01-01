<div dir="rtl">

# ADR-0001 — Optimistic snapshot commit with immutable manifests

**سامانه** — 48 / Transactional Data Lake Table Catalog

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Lakehouse Platform
- **Scope** — Catalog API / Snapshot Commit Service
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

چند engine تحلیلی هم‌زمان روی جدول داده در object storage می‌نویسند. کاتالوگ باید commit metadata، snapshot history و انتخاب نسخه خواندن را به صورت سازگار کنترل کند.

**مسئله تصمیم**

یک pointer جدول فقط به manifest کامل و immutable اشاره کند. commit هم‌زمان lost update ایجاد نکند.

**فرض بار و اهداف**

- 20,000 lookup/s و 500 commit/s پیک. 100 TB/day data file توسط engineها منتقل می‌شود و metadata traffic مستقل است.
- p99 snapshot lookup زیر 50ms. p95 commit metadata زیر 250ms در نبود conflict. Availability read catalog هدف 99.99%.

**خارج از محدوده**

اجرای SQL تحلیلی و موتور storage فیزیکی جزء قرارداد کاتالوگ نیست.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | یک pointer جدول فقط به manifest کامل و immutable اشاره کند. commit هم‌زمان lost update ایجاد نکند. |
| Performance & Scale | 20,000 lookup/s و 500 commit/s پیک. 100 TB/day data file توسط engineها منتقل می‌شود و metadata traffic مستقل است. p99 snapshot lookup زیر 50ms. p95 commit metadata زیر 250ms در نبود conflict. Availability read catalog هدف 99.99%. |
| Operability & Recovery | اگر commit response گم شود، operation_id نتیجه snapshot commit شده را بازیابی می‌کند. candidate uncommitted بعد از grace قابل GC است. |
| Security & Audit | ACL table و signed access محدود، عدم امکان cross-tenant object reference، audit commit/delete. |
| Data integrity | CAS pointer با base snapshot و commit operation. parent snapshot در همان table. GC پس از grace و بررسی دوباره همه snapshot و pin انجام شود. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| قفل سراسری جدول برای کل write | مدل ساده | job طولانی همه writerها را متوقف می‌کند | بررسی شد |
| آخرین writer برنده | throughput ظاهری بالا | lost update و تاریخچه نادرست | بررسی شد |
| Optimistic CAS pointer و conflict detection | موازی‌سازی write و snapshot isolation | retry/rebase و مدیریت orphan | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Optimistic CAS pointer و conflict detection**

- engine فایل candidate را ابتدا durable و immutable می‌نویسد.
- catalog manifest و write-set را بررسی و pointer را با CAS در یک تراکنش commit می‌کند.
- در conflict فقط commit compatible rebase شود. عملیات تکراری همان snapshot را برگرداند.

**قرارداد اجرایی و مرز سازگاری**

CAS pointer به‌تنهایی جایگزین بررسی تداخل دامنه write نیست. برای overwrite یا rewrite، manifest read/write set و پایه snapshot باید بررسی شوند. GC آبجکت staging نیز به pin فعال، مهلت خواندن و وضعیت commit وابسته است.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- خواندن نسخه ثابت و commit اتمیک بدون قفل طولانی مدت.

**هزینه و ریسک پذیرفته‌شده**

- writerهای داغ conflict زیاد ایجاد می‌کنند و orphan file هزینه دارد.

**کنترل ریسک عملیاتی**

- commit conflict، orphan object age، manifest mismatch، compaction lag و pin expiration.
- اگر commit response گم شود، operation_id نتیجه snapshot commit شده را بازیابی می‌کند. candidate uncommitted بعد از grace قابل GC است.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| parallel append | دو append سازگار بعد از rebase هر دو دیده شوند. |
| conflicting overwrite | lost update رخ ندهد. |
| GC race | snapshot pinned در زمان compaction قابل خواندن بماند. |
| Commit manifest انجام شود ولی writer پاسخ دریافت نکند و همان commit را تکرار کند | همان snapshot ID بازگردد، pointer به snapshot اضافی نپرد و فایل‌های خواننده pinned حذف نشوند. |
| Lookup و commit metadata مستقل از انتقال فایل | در ۲۰ هزار lookup/s و ۵۰۰ commit/s، p99 lookup کمتر از ۵۰ms و p95 commit بدون conflict کمتر از ۲۵۰ms باشد؛ conflict rate جدا ثبت شود. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا read-only catalog و writer آزمایشی، سپس commit policy برای جدول کم‌حجم. امکان pin نسخه قبلی برای خواننده حفظ شود.

**معیار عبور rollout**

خواندن snapshot قدیمی، replay append هم‌زمان و overwrite conflict قبل از فعال‌سازی writer جدید در جدول pilot آزموده شوند.

**Rollback / Recovery**

خواننده به snapshot قبلی pin شود. restore table pointer با commit جدید و validation conflict انجام شود تا تاریخچه و writerهای جدید محفوظ بمانند.

## 8. Review Trigger — شرایط بازنگری

اگر table hot بیش از conflict budget است، partition write ownership یا coordinator اختصاصی بررسی شود.

**مسئول بازنگری** — تیم Lakehouse Platform

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
