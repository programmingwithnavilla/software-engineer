<div dir="rtl">

# ADR-085 — Testing Strategy and Contract Tests

**انتخاب Unit، Integration، Contract و E2E Test**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تست‌های E2E طولانی و flaky شده‌اند و خطاهای concurrency یا contract در production دیده می‌شوند.

## 2. Decision Drivers — معیارهای تصمیم

ریسک business، هزینه اجرای تست، coverage مرز I/O، conformance قرارداد و زمان feedback.

## 3. Decision — چرا این انتخاب؟

قواعد دامنه با Unit/Property tests، رفتار DB و broker با Integration tests و سازگاری API با Contract tests بررسی شوند. E2E محدود برای journey حیاتی و fault injection برای failure model اضافه شود.

## 4. Consequences — مزایا و معایب

### مزایا

- بازخورد سریع و جلوگیری از regression در لایه درست
- پوشش قراردادهای concurrency و ارتباط واقعی

### معایب و هزینه‌ها

- نیاز به محیط داده معتبر و نگه‌داری test fixtures
- mock بیش‌ازحد یا E2E فراوان می‌تواند اعتماد کاذب/slow feedback ایجاد کند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| فقط Unit Test | سریع و ارزان | مرزهای DB/network واقعی پوشش نمی‌گیرند |
| فقط E2E | پوشش جریان کامل | کند، flaky و تشخیص علت دشوار |

## 6. Implementation — نحوه اجرا و کنترل ریسک

کلیت invariant و قرارداد را به تست مشخص نگاشت کنید. dependency test واقعی را برای عملیات حساس به isolation/ordering و CI gate فراهم کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| دو برداشت هم‌زمان، تغییر API ناسازگار و crash پس از commit | Unit/Integration/Contract test مناسب قبل از deploy خطا را آشکار و نتیجه replay/rollback طبق معیار قابل تکرار باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تست‌های سریع نمی‌توانند failure مهم را کشف کنند، لایه مناسب را تقویت کنید و موارد flaky را مستقل تعیین تکلیف کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 20 — Saga-based Multi-warehouse Reservations](../../c4/examples/20-warehouse-reservation/ADR.md)
- [C4 64 — Single sequencer per instrument with deterministic matching and durable journal](../../c4/examples/64-exchange-order-matching/ADR.md)
- [C4 71 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](../../c4/examples/71-distributed-sql/ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)
- [C4 24 — Immutable tax rules and deterministic invoices](../../c4/examples/24-tax-invoicing-engine/ADR.md)

## تصمیم‌های مرتبط

[005 — Clean / Hexagonal Architecture](005-clean-hexagonal-architecture.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [053 — Schema Registry and Compatibility](053-schema-registry.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [076 — Expand-Contract Database Migration](076-database-schema-migration.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
