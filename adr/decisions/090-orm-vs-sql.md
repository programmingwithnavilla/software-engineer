<div dir="rtl">

# ADR-090 — ORM vs Explicit SQL / Repository

**انتخاب ORM، SQL و Repository Pattern**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

ORM کار CRUD را سریع می‌کند ولی query پیچیده، N+1، locking و latency مسیر مالی قابل مشاهده نیست.

## 2. Decision Drivers — معیارهای تصمیم

پیچیدگی query، correctness تراکنش، type mapping، portability و مهارت تیم.

## 3. Decision — چرا این انتخاب؟

ORM برای تغییرات aggregate و CRUD معمولی به شرط کنترل query و transaction مناسب است. SQL صریح یا query layer اختصاصی برای query داغ، locking و bulk عملیات که plan مهم است انتخاب شود.

## 4. Consequences — مزایا و معایب

### مزایا

- بهره‌وری و mapping استاندارد در ORM
- SQL صریح کنترل plan و رفتار DB را افزایش می‌دهد

### معایب و هزینه‌ها

- N+1 و پنهان شدن query/transaction در ORM
- SQL دستی و migration هزینه نگه‌داری دارند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| SQL خام همه‌جا | کنترل دقیق | کد boilerplate و mapping بیشتر |
| ORM پیش‌فرض همه‌جا | سرعت توسعه | خطر queryهای غیرقابل پیش‌بینی |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Repository/port را بر اساس operation دامنه و نه CRUD generic بی‌هدف تعریف کنید. تراکنش، parameterized query، batching و query metrics در تست واقعی DB سنجیده شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| خواندن فهرست ۱۰۰ سفارش و رزرو آخرین موجودی هم‌زمان | تعداد query کنترل‌شده، p95 و plan مطلوب و invariant stock/ledger در DB واقعی حفظ شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر query پیچیده در ORM از حد SLA عبور کند، SQL صریح یا read model را برای همان مسیر ارزیابی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 81 — Atomic Book Lending with a Relational Database](../../c4/examples/81-library/ADR.md)
- [C4 87 — Atomic Double-entry Ledger for Wallet Transfers](../../c4/examples/87-wallet/ADR.md)
- [C4 90 — Immutable Inputs and Versioned Reconciliation Runs](../../c4/examples/90-bank-reconciliation/ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)
- [System Design 11 — Transactional stock reservation and expiration](../../system-design/11-product-inventory-ADR.md)

## تصمیم‌های مرتبط

[005 — Clean / Hexagonal Architecture](005-clean-hexagonal-architecture.md) · [011 — PostgreSQL](011-postgresql.md) · [026 — Index Strategy](026-database-indexing.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [028 — Optimistic vs Pessimistic Locking](028-optimistic-vs-pessimistic-locking.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [091 — .NET / ASP.NET Core](091-dotnet-aspnet-core.md) · [092 — Java / Spring Boot](092-java-spring-boot.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
