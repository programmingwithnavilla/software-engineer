<div dir="rtl">

# ADR-060 — Data Lake / Lakehouse

**انتخاب Data Lake، Lakehouse و جدول تراکنشی**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پلتفرم داده و تحلیل
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند تیم حجم بزرگ داده خام و ساخت‌یافته تولید می‌کنند و علاوه بر نگهداری ارزان به snapshot، schema evolution و query سازگار نیاز دارند.

## 2. Decision Drivers — معیارهای تصمیم

فرمت، concurrent writers، partition evolution، ثبت metadata، GC و cost.

## 3. Decision — چرا این انتخاب؟

Object Storage برای data lake همراه table format/transactional catalog وقتی snapshot و writer هم‌زمان لازم‌اند ارزیابی شود. pointer commit فقط پس از verify manifest و conflict check انجام شود.

## 4. Consequences — مزایا و معایب

### مزایا

- ذخیره جدا از compute و snapshot قابل بازتولید
- امکان تحلیل و replay بین ابزار سازگار

### معایب و هزینه‌ها

- پیچیدگی catalog و compaction/GC
- اختلاف سازگاری engineها و metadata management

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| فایل خام در Object Store | کم‌هزینه و ساده | commit چندفایل و خواندن snapshot در writer هم‌زمان مبهم |
| Warehouse متمرکز | query و عملیات یکپارچه | هزینه و lock-in متفاوت |

## 6. Implementation — نحوه اجرا و کنترل ریسک

نسخه schema، manifest، CAS commit، پنجره retention و pin خواننده تعریف شوند. GC فقط فایل بلااستفاده پس از grace حذف کند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو overwrite ناسازگار روی snapshot پایه و compaction هم‌زمان با reader | lost update رخ ندهد، snapshot pin خوانده شود و هیچ manifest dangling ایجاد نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تنها append batch ساده یا query محدود است، هزینه lakehouse را با storage و warehouse ساده مقایسه کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 47 — Versioned snapshot validation as publication gate](../../c4/examples/47-data-quality-gate/ADR.md)
- [C4 48 — Optimistic snapshot commit with immutable manifests](../../c4/examples/48-transactional-data-lake-catalog/ADR.md)
- [C4 71 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](../../c4/examples/71-distributed-sql/ADR.md)
- [C4 79 — پیمایش محدود روی نسخهٔ ثابت با مسیر شاهد و وضعیت پوشش](../../c4/examples/79-column-lineage/ADR.md)
- [System Design 20 — Event-time rollups with versioned late corrections](../../system-design/20-event-analytics-dashboard-ADR.md)
- [System Design 49 — Versioned metadata source and bounded lineage traversal](../../system-design/49-data-governance-and-lineage-ADR.md)

## تصمیم‌های مرتبط

[048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [055 — Batch vs Stream Processing](055-batch-vs-stream-processing.md) · [056 — Change Data Capture (CDC)](056-change-data-capture.md) · [057 — Object Storage vs Database BLOB](057-object-storage-vs-database-blob.md) · [058 — OLTP vs OLAP / Data Warehouse](058-olap-warehouse.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
