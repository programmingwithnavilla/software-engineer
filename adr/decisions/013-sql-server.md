<div dir="rtl">

# ADR-013 — Microsoft SQL Server

**انتخاب SQL Server**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

محصول سازمانی .NET و BI موجود با پایگاه SQL رابطه‌ای و مهارت T-SQL نیاز به یکپارچگی و عملیات قابل پشتیبانی دارد.

## 2. Decision Drivers — معیارهای تصمیم

مهارت تیم، سازگاری ORM/T-SQL، قرارداد مجوز، latency و بازیابی.

## 3. Decision — چرا این انتخاب؟

وقتی یکپارچگی با سامانه‌های موجود و مهارت DBA Microsoft هزینه تغییر را کم می‌کند SQL Server را ارزیابی کنید. edition و HA را با SLO و قرارداد موجود انتخاب کنید.

## 4. Consequences — مزایا و معایب

### مزایا

- اکوسیستم ابزار و integration در محیط Microsoft
- تراکنش و SQL رابطه‌ای

### معایب و هزینه‌ها

- وابستگی به T-SQL و ویژگی‌های خاص
- هزینه و topology بهره‌برداری وابسته به انتخاب است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| PostgreSQL | SQL و گزینه‌های استقرار متنوع | تفاوت ابزار DBA و مهاجرت procedure |
| Oracle | مناسب سازگاری با سامانه Oracle موجود | هزینه و پیچیدگی جدا |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Isolation، connection pool، migration schema، backup/restore و query plan روی workload واقعی بررسی شوند. HA را از backup جدا بدانید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Query پرترافیک در زمان failover و restore آزمایشی | محدوده فقدان داده و latency در حد SLO مصوب باشد و قیدهای تجاری برقرار بمانند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر نیاز به ویژگی اختصاصی محدود و TCO بالاست، مهاجرت افزایشی به PostgreSQL با مقایسه رفتار تراکنشی را ارزیابی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 83 — Conditional Workflow with Idempotent Reimbursement](../../c4/examples/83-expense/ADR.md)
- [C4 90 — Immutable Inputs and Versioned Reconciliation Runs](../../c4/examples/90-bank-reconciliation/ADR.md)
- [System Design 04 — Ticket state machine with optimistic concurrency](../../system-design/04-help-desk-ticketing-ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [012 — Oracle Database](012-oracle-database.md) · [014 — MySQL / InnoDB](014-mysql.md) · [023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
