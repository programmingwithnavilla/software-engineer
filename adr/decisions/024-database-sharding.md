<div dir="rtl">

# ADR-024 — Database Sharding

**شاردینگ دیتابیس**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

حجم داده و write از ظرفیت یک node مالک عبور کرده و افزایش منابع دیگر مقرون‌به‌صرفه نیست.

## 2. Decision Drivers — معیارهای تصمیم

توزیع کلید، query cross-shard، hot key، rebalance، تراکنش و عملیات DR.

## 3. Decision — چرا این انتخاب؟

داده را با shard key هم‌راستا با query و invariant تقسیم کنید. ownership و routing epoch باید تغییر shard را کنترل کنند و عملیات cross-shard قرارداد صریح داشته باشند.

### مثال تحلیلی

مثال فرضی: اگر benchmark ظرفیت یک shard را ۸۰۰۰ write/s نشان دهد و سقف بهره‌برداری ۷۰٪ باشد، ظرفیت طراحی هر shard حدود ۵۶۰۰ write/s است. برای ۳۰ هزار write/s حداقل ۶ shard برآورد می‌شود. skew کلید، replica و headroom خرابی جدا سنجیده شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- ظرفیت داده و write افقی
- محدودسازی خرابی به subset داده در مدل مناسب

### معایب و هزینه‌ها

- cross-shard join و تراکنش پیچیده
- rebalance، skew و backup چندشاردی پرهزینه

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Vertical Scaling | عملیات ساده و تراکنش محلی | سقف منابع یک node |
| Partitioning در همان DB | مدیریت retention و pruning آسان | ظرفیت write فیزیکی لزوماً افزایش نمی‌یابد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

توزیع key را از telemetry بسنجید، route map نسخه‌دار و migration snapshot+CDC+fencing تعریف کنید. داده hot key نیازمند راهبرد مجزا است.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| گم‌شدن پاسخ write حین انتقال مالک shard | فقط epoch معتبر commit کند، write پذیرفته‌شده در مقصد موجود و مقدار نهایی یکتا باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر بار یک کلید ذاتاً غیرقابل تقسیم است، مدل aggregate، quota یا workload همان key باید تغییر کند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)

## تصمیم‌های مرتبط

[023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [025 — Table Partitioning](025-table-partitioning.md) · [026 — Index Strategy](026-database-indexing.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
