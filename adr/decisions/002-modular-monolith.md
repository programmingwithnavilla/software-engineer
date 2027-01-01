<div dir="rtl">

# ADR-002 — Modular Monolith

**مونولیت ماژولار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

برنامه واحد رشد کرده و تغییر سفارش یا موجودی، کد بخش‌های دیگر را ناخواسته می‌شکند.

## 2. Decision Drivers — معیارهای تصمیم

مرز دامنه، مالکیت داخلی، تراکنش محلی، هزینه مهاجرت.

## 3. Decision — چرا این انتخاب؟

ماژول‌های مستقل منطقی در یک deployable با interface عمومی تعریف کنید تا coupling کد کاهش یابد و عملیات هنوز قابلیت تراکنش محلی داشته باشد.

### مثال تحلیلی

مثال: ماژول سفارش و موجودی در یک برنامه deploy می‌شوند. موجودی تنها از طریق Inventory Module تغییر کند و سفارش برای ثبت یک خرید از قرارداد آن استفاده کند. در آینده می‌توان همان مرز را با outbox و saga به یک سرویس مستقل تبدیل کرد.

## 4. Consequences — مزایا و معایب

### مزایا

- تست و مسئولیت ماژول واضح
- آمادگی برای استخراج تدریجی سرویس

### معایب و هزینه‌ها

- مقیاس و انتشار فیزیکی هنوز مشترک است
- مرز داخلی بدون کنترل dependency به‌تدریج می‌شکند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Monolith آزاد | راه‌اندازی سریع | coupling با رشد پروژه |
| Microservices | مالکیت فیزیکی مستقل | تراکنش توزیع‌شده و عملیات بیشتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

هر ماژول فقط از API داخلی دیگر ماژول‌ها استفاده کند و مالک schema خود باشد. تست وابستگی و قواعد معماری در CI نگه‌داری شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| تغییر جدول موجودی و بررسی مسیر سفارش | ماژول دیگر بدون قرارداد مالک مستقیم داده نباشد و تراکنش مرتبط حفظ شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر ترافیک یک ماژول یا cadence انتشار تیم‌ها محدودیت ایجاد کرد، مرز آماده را با Strangler استخراج کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 84 — Atomic Stock Reservation and Transactional Outbox](../../c4/examples/84-ecommerce/ADR.md)
- [C4 81 — Atomic Book Lending with a Relational Database](../../c4/examples/81-library/ADR.md)
- [System Design 15 — Order snapshots and durable kitchen handoff](../../system-design/15-restaurant-ordering-ADR.md)

## تصمیم‌های مرتبط

[001 — Monolith](001-monolith.md) · [003 — Microservices Architecture](003-microservices.md) · [004 — DDD and Bounded Context](004-domain-driven-design.md) · [005 — Clean / Hexagonal Architecture](005-clean-hexagonal-architecture.md) · [009 — Strangler Fig Modernization](009-strangler-fig.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
