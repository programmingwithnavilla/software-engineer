<div dir="rtl">

# ADR-008 — Event Sourcing

**ثبت رویداد به‌عنوان منبع اصلی وضعیت**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سیستم نیاز به بازسازی دقیق روند تغییر و state تاریخی دارد و ذخیره فقط آخرین وضعیت برای audit کافی نیست.

## 2. Decision Drivers — معیارهای تصمیم

قابلیت replay، ordering per aggregate، هزینه snapshot و تکامل schema.

## 3. Decision — چرا این انتخاب؟

رویدادهای تغییر state را به‌صورت append-only و با expected version ذخیره کنید. مدل خواندن و snapshot مشتق از همان log باشند.

### مثال تحلیلی

مثال: در موتور سفارش بازار، Command شماره ۱۲۳ و tradeهای حاصل ثبت می‌شوند. اگر process قبل از ACK بمیرد، replay باید trade ID و remaining quantity یکسان بسازد. تنها تا committed watermark نتیجه قابل انتشار است.

## 4. Consequences — مزایا و معایب

### مزایا

- بازسازی state و audit قابل پیگیری
- تولید projection تازه از تاریخچه

### معایب و هزینه‌ها

- تکامل event و replay پیچیده
- حجم log و حذف داده حساس نیازمند طراحی جدی

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| CRUD با Audit Log | ساده و مناسب اکثر CRUDها | ممکن است تاریخچه برای بازسازی کامل state کافی نباشد |
| Transaction Log + CDC | استخراج تغییرات ذخیره‌سازی | معنای business event همیشه واضح نیست |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Append اتمیک بر aggregate version، event schema و snapshot checkpoint را تعریف کنید. replay باید اثر خارجی را بازتولید ناخواسته نکند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| بازسازی aggregate از log و snapshot و replay دوباره | state و digest نهایی برابر باشد و عملیات بیرونی دوم ایجاد نشود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر replay ارزش واقعی ندارد یا مقررات retention با log دائمی ناسازگار است، CRUD با audit کنترل‌شده ارزیابی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 64 — Single sequencer per instrument with deterministic matching and durable journal](../../c4/examples/64-exchange-order-matching/ADR.md)
- [C4 11 — Revisioned Event-time Meter Billing](../../c4/examples/11-smart-meter/ADR.md)
- [System Design 31 — Atomic double-entry ledger with account locking](../../system-design/31-digital-wallet-ledger-ADR.md)
- [System Design 39 — Single-writer order book with deterministic replay](../../system-design/39-exchange-order-matching-ADR.md)

## تصمیم‌های مرتبط

[006 — Event-Driven Architecture](006-event-driven-architecture.md) · [007 — CQRS](007-cqrs.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
