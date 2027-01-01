<div dir="rtl">

# ADR-012 — Oracle Database

**انتخاب Oracle Database**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سازمان بانکداری یا ERP از Oracle، رویه‌های PL/SQL، DBA و قراردادهای جاری بهره می‌برد و تراکنش حساس و دسترس‌پذیری نیاز دارد.

## 2. Decision Drivers — معیارهای تصمیم

سازگاری برنامه موجود، مهارت عملیات، قیود تراکنشی، HA/DR و TCO واقعی مطابق قرارداد.

## 3. Decision — چرا این انتخاب؟

Oracle Database برای workload رابطه‌ای سازمانی با وابستگی‌های Oracle و تیم متخصص قابل دفاع است. مزایای RAC یا Data Guard فقط با topology، نسخه و مجوز تأییدشده در مدل خرابی مناسب لحاظ شوند.

### مثال تحلیلی

مثال فرضی: در یک سامانه موجود با ۴۰۰ رویه PL/SQL، ۲۰ رویه نماینده شامل قفل، زمان‌بندی و گزارش را برای PoC مهاجرت انتخاب کنید. درصد ناسازگاری، زمان بازنویسی و زمان restore را اندازه بگیرید. قابلیت Oracle در سامانه موجود ارزش دارد، اما مهاجرت به PostgreSQL باید با شواهد هزینه و ریسک بررسی شود.

## 4. Consequences — مزایا و معایب

### مزایا

- قابلیت تراکنش و read consistency
- حفظ سرمایه‌گذاری موجود در PL/SQL و اکوسیستم سازمان

### معایب و هزینه‌ها

- هزینه و محدودیت‌های وابسته به edition/قرارداد
- قفل وابستگی به قابلیت‌های خاص و مهاجرت دشوار

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| PostgreSQL | تراکنش و انعطاف در معماری بازتر | ترجمه PL/SQL، isolation و ابزار HA نیازمند آزمون |
| SQL Server | یکپارچگی مناسب در محیط مبتنی بر Microsoft | مهاجرت schema، procedure و عملیات متفاوت |

## 6. Implementation — نحوه اجرا و کنترل ریسک

فهرست وابستگی به procedure، sequence، نوع داده و Oracle-specific SQL را تهیه کنید. RAC دسترسی چند instance به database مشترک را فراهم می‌کند. Data Guard و مدل standby برای سناریوهای DR جداگانه ارزیابی شوند. ظرفیت، replication mode و رفتار failover هر topology با توجه به RPO/RTO تعیین شوند؛ هزینه کل و حقوق استفاده با مالک قرارداد بررسی گردد.

طبق مستندات [Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/21/cncpt/data-concurrency-and-consistency.html) مدل read consistency Oracle را ارزیابی کنید. برای معماری چند instance، [Oracle RAC](https://docs.oracle.com/en/database/oracle/oracle-database/26/racad/introduction-to-oracle-rac.html) مرجع فنی است. قابلیت و حق استفاده مطابق نسخه، edition و قرارداد سازمان بررسی شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| اجرای بار OLTP و تمرین failover/restore روی topology پیشنهادی | تراز مالی و latency/p99 و RPO/RTO قابل اثبات باشند و هزینه بر اساس سناریوی واقعی برآورد شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر وابستگی اختصاصی کم یا هزینه عملیاتی نامتناسب است، PoC مهاجرت با golden data و مقایسه PostgreSQL/SQL Server انجام دهید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 90 — Immutable Inputs and Versioned Reconciliation Runs](../../c4/examples/90-bank-reconciliation/ADR.md)
- [C4 87 — Atomic Double-entry Ledger for Wallet Transfers](../../c4/examples/87-wallet/ADR.md)
- [C4 14 — Immutable Settlement Batches and Idempotent Payouts](../../c4/examples/14-settlement-payout/ADR.md)
- [System Design 35 — Immutable settlement input and unique payout batches](../../system-design/35-merchant-settlement-ADR.md)
- [System Design 36 — Immutable reconciliation runs with explicit ambiguity](../../system-design/36-bank-reconciliation-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [013 — Microsoft SQL Server](013-sql-server.md) · [023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
