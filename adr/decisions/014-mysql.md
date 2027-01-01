<div dir="rtl">

# ADR-014 — MySQL / InnoDB

**انتخاب MySQL و InnoDB**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

یک محصول وب عمدتاً CRUD، query ساده و تیم باتجربه MySQL دارد و به تراکنش‌های رابطه‌ای نیاز دارد.

## 2. Decision Drivers — معیارهای تصمیم

الگوی query، index، isolation، ابزار عملیاتی و سازگاری اکوسیستم.

## 3. Decision — چرا این انتخاب؟

MySQL با engine تراکنشی InnoDB برای OLTP مناسب است وقتی queryها و قواعد با قابلیت‌های آن سازگارند. تصمیم با مقایسه query plan و رفتار lock گرفته شود.

## 4. Consequences — مزایا و معایب

### مزایا

- ابزار گسترده و مهارت رایج
- ACID و مدل رابطه‌ای

### معایب و هزینه‌ها

- تفاوت رفتار SQL و locking با سایر DBها
- write bottleneck و replication lag نیاز به کنترل

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| PostgreSQL | SQL غنی و extensibility | مهاجرت query و operational tooling |
| MongoDB | مدل document انعطاف‌پذیر | پیچیدگی رابطه و قیود چندسندی |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Engine و isolation را صریح کنید. برای hot rows، index و قفل تراکنش‌ها را آزمایش و recovery را از نسخه Backup معتبر انجام دهید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| رزرو هم‌زمان آخرین کالا و query خواندنی سنگین | موجودی منفی نشود و p95/p99 در بار پیک در محدوده هدف بماند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر queryهای تحلیلی، extension خاص یا قیود پیچیده غالب شدند، PoC PostgreSQL و read model مستقل انجام شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 84 — Atomic Stock Reservation and Transactional Outbox](../../c4/examples/84-ecommerce/ADR.md)
- [C4 82 — Transactional Appointment Booking and Independent Notification](../../c4/examples/82-appointment/ADR.md)
- [System Design 05 — Authoritative catalog with versioned search projection](../../system-design/05-product-catalog-ADR.md)
- [System Design 06 — Conditional slot reservation in one transaction](../../system-design/06-appointment-booking-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [012 — Oracle Database](012-oracle-database.md) · [013 — Microsoft SQL Server](013-sql-server.md) · [023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [026 — Index Strategy](026-database-indexing.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
