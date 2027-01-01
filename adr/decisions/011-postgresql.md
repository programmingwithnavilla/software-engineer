<div dir="rtl">

# ADR-011 — PostgreSQL

**انتخاب PostgreSQL برای OLTP**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سامانه سفارش یا کیف پول به تراکنش، قیود رابطه‌ای، query ترکیبی و تکامل schema نیاز دارد.

## 2. Decision Drivers — معیارهای تصمیم

درستی ACID، SQL، مهارت تیم، RPO/RTO، هزینه مجوز و عملیاتی.

## 3. Decision — چرا این انتخاب؟

PostgreSQL برای پروژه جدید رابطه‌ای که وابستگی اختصاصی به Oracle یا SQL Server ندارد و به تراکنش، constraint و query غنی نیاز دارد، انتخاب قابل دفاعی است. امکان استفاده از MVCC و کنترل صریح قفل و isolation باید بر حسب invariant آزمایش شود. مرز consistency در یک تراکنش و primary معتبر حفظ و replica فقط طبق قرارداد تازگی خوانده شود.

### مثال تحلیلی

مثال فرضی: کیف پول ۱۰۰ واحد دارد و دو درخواست هم‌زمان هرکدام ۸۰ واحد برداشت می‌خواهند. با تراکنش/قفل مناسب یا تغییر شرطی معتبر و ثبت دو قلم دفتر کل، حداکثر یک برداشت موفق می‌شود. عملکرد و availability این مسیر نیازمند benchmark و failover drill جدا هستند.

## 4. Consequences — مزایا و معایب

### مزایا

- ACID، قیدهای SQL و ابزار query غنی
- اکوسیستم و امکان مدیریت‌شده بدون وابستگی به قابلیت اختصاصی یک فروشنده

### معایب و هزینه‌ها

- قفل رکورد داغ و هزینه index/VACUUM
- مقیاس write چندشاردی و failover نیازمند طراحی است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Oracle Database | مناسب سامانه موجود با PL/SQL و عملیات استاندارد Oracle | هزینه مهاجرت/مجوز و پیچیدگی وابسته به قرارداد |
| MySQL/InnoDB | پایگاه رابطه‌ای شناخته‌شده و کاربردی برای OLTP | تفاوت SQL، نوع isolation و الگوی عملیات باید آزموده شود |

## 6. Implementation — نحوه اجرا و کنترل ریسک

مدل FK/UQ، نوع numeric دقیق و isolation پیش‌فرض را مستند کنید. query plan، pool، backup و replication با RPO/RTO آزمایش شوند.

برای بررسی رفتار Isolation و Replication، [Transaction Isolation در PostgreSQL](https://www.postgresql.org/docs/current/transaction-iso.html) و [Standby Servers](https://www.postgresql.org/docs/current/warm-standby.html) را در نسخه انتخاب‌شده مطالعه کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو برداشت رقابتی و failover پس از commit تحت بار | invariant دفتر کل حفظ شود و فقدان احتمالی داده طبق مدل دوام و RPO اندازه‌گیری شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر query حجیم تحلیلی یا write scale فراتر از یک مالک است، ابتدا index/partition/replica و سپس storage مناسب workload بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 81 — Atomic Book Lending with a Relational Database](../../c4/examples/81-library/ADR.md)
- [C4 87 — Atomic Double-entry Ledger for Wallet Transfers](../../c4/examples/87-wallet/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)

## تصمیم‌های مرتبط

[012 — Oracle Database](012-oracle-database.md) · [013 — Microsoft SQL Server](013-sql-server.md) · [014 — MySQL / InnoDB](014-mysql.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [026 — Index Strategy](026-database-indexing.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
