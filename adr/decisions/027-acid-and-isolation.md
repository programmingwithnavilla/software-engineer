<div dir="rtl">

# ADR-027 — ACID and Transaction Isolation

**انتخاب سطح تراکنش و Isolation**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

دو درخواست هم‌زمان یک مانده یا موجودی مشترک را بررسی می‌کنند و احتمال oversell یا write skew وجود دارد.

## 2. Decision Drivers — معیارهای تصمیم

invariant، مرز تراکنش، contention، latency و failure recovery.

## 3. Decision — چرا این انتخاب؟

برای state حساس، تراکنش ACID در مرز واحد انتخاب و isolation، قفل یا atomic conditional update متناسب با anomaly موردنظر مشخص شود. سطح بالاتر isolation جانشین قید business و retry نیست.

### مثال تحلیلی

مثال: رزرو موجودی با `UPDATE stock SET available = available - :quantity WHERE sku = :sku AND available >= :quantity` انجام شود و رکورد رزرو در همان تراکنش ثبت شود. در صورت صفر ردیف تغییر یافته، ظرفیت کافی وجود ندارد یا شناسه نامعتبر است.

## 4. Consequences — مزایا و معایب

### مزایا

- ثبت اتمیک و durability طبق قرارداد
- حفظ invariant و بازیابی مشخص

### معایب و هزینه‌ها

- قفل، deadlock یا serialization failure
- تراکنش طولانی منابع DB را می‌گیرد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Eventual Consistency | دسترس‌پذیری و decoupling بیشتر | برای مانده یا رزرو نیازمند کنترل invariant جدا |
| Optimistic Concurrency با constraint | مقیاس مناسب رقابت کمتر | در contention بالا retry پرهزینه است |

## 6. Implementation — نحوه اجرا و کنترل ریسک

قید یکتایی و CHECKهای لازم را ثبت و transaction را کوتاه کنید. برای isolation قابل retry، کل transaction را با budget و شناسه منطقی اجرا کنید.

مثال Oracle و PostgreSQL برای بررسی تفاوت‌های اجرایی سطوح isolation باید با نسخه مورد استفاده ارزیابی شوند. [Oracle Concurrency](https://docs.oracle.com/en/database/oracle/oracle-database/21/cncpt/data-concurrency-and-consistency.html) و [PostgreSQL Isolation](https://www.postgresql.org/docs/current/transaction-iso.html).

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو انتقال هم‌زمان با آخرین موجودی و قطع پیش از commit | هیچ بدهکار ناشی از نصف تراکنش و هیچ نقض مانده مجاز رخ ندهد. abort/retry و p99 سنجیده شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر مرز invariant بین دیتابیس‌های مستقل شکسته می‌شود، طراحی ownership یا پروتکل سازگاری جدا لازم است.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 81 — Atomic Book Lending with a Relational Database](../../c4/examples/81-library/ADR.md)
- [C4 85 — Atomic Seat Hold State Machine](../../c4/examples/85-ticketing/ADR.md)
- [C4 87 — Atomic Double-entry Ledger for Wallet Transfers](../../c4/examples/87-wallet/ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)
- [System Design 40 — Authoritative card holds with conditional capture and release](../../system-design/40-card-authorization-and-holds-ADR.md)
- [C4 24 — Immutable tax rules and deterministic invoices](../../c4/examples/24-tax-invoicing-engine/ADR.md)
- [System Design 02 — Transactional bookmark change log and cursor sync](../../system-design/02-bookmark-service-ADR.md)
- [System Design 07 — Unique votes and idempotent count projection](../../system-design/07-poll-and-voting-ADR.md)
- [System Design 16 — Atomic night-by-night hotel booking](../../system-design/16-hotel-booking-ADR.md)
- [System Design 34 — Versioned fraud decisions with bounded synchronous checks](../../system-design/34-real-time-fraud-detection-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [022 — Shared Database / Shared Schema](022-shared-database.md) · [028 — Optimistic vs Pessimistic Locking](028-optimistic-vs-pessimistic-locking.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [030 — Saga: Orchestration vs Choreography](030-saga-orchestration-choreography.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
