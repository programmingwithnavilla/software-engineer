<div dir="rtl">

# ADR-003 — Microservices Architecture

**انتخاب معماری میکروسرویس**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند تیم مستقل روی دامنه‌های متفاوت کار می‌کنند و یک بخش پرترافیک یا خرابی آن انتشار و دسترس‌پذیری همه قابلیت‌ها را مختل می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

Bounded Context روشن، مالکیت تیمی داده، مقیاس مستقل، API پایدار، قابلیت عملیات توزیع‌شده و بودجه consistency.

## 3. Decision — چرا این انتخاب؟

زمانی که استقلال انتشار و مقیاس‌پذیری ارزش قابل اندازه‌گیری دارد، سرویس‌های مستقل هم‌راستا با Bounded Context و قابلیت کسب‌وکار، با مالکیت داده و تیم مشخص، انتخاب شوند. اندازه سرویس بر اساس مرز تغییر و consistency تعیین می‌شود. ارتباط میان سرویس‌ها با قرارداد نسخه‌دار و فرآیند بازیابی طراحی شود.

### مثال تحلیلی

مثال فرضی: checkout با ۳ فراخوانی متوالی پرداخت، موجودی و ارسال، به‌ترتیب ۸۰، ۶۰ و ۷۰ میلی‌ثانیه زمان می‌برد. مجموع بودجه مسیر نمونه ۲۱۰ ms است. اگر هدف کل ۲۵۰ ms باشد، فقط ۴۰ ms برای سایر مراحل می‌ماند. این جمع، p95 واقعی زنجیره را اثبات نمی‌کند و باید با trace بار واقعی سنجیده شود. اگر سه تیم به انتشار مستقل نیاز دارند و API سفارش فشار یکسانی به هر سرویس ندارد، این هزینه می‌تواند با مزیت استقلال مقایسه شود.

## 4. Consequences — مزایا و معایب

### مزایا

- مقیاس و انتشار مستقل
- محدودسازی خرابی در مرز سرویس و مالکیت روشن تیم
- آزادی انتخاب فناوری در صورت توجیه

### معایب و هزینه‌ها

- هزینه latency شبکه و partial failure
- تراکنش بین سرویس‌ها و debugging دشوارتر
- نیاز به CI/CD، tracing، on-call و قرارداد داده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Monolith | یک deployable و تراکنش محلی مناسب تیم کوچک | دامنه خرابی و انتشار مشترک |
| Modular Monolith | مرز دامنه و ACID محلی با هزینه کمتر | استقرار و مقیاس مشترک |
| Service-Oriented Architecture | یکپارچه‌سازی سرویس‌های سازمانی با قرارداد مشترک | ریسک وابستگی زیاد به middleware مرکزی |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ابتدا مرز domain و داده را تثبیت کنید. برای مثال، Order Service مالک سفارش، Payment Service مالک intent پرداخت و Inventory Service مالک موجودی است. تغییر داده فقط از قرارداد مالک عبور کند. Saga برای فرآیند چندمرحله‌ای و Outbox برای انتشار تغییر معتبر به کار رود. یک سرویس با وابستگی کم استخراج کنید و idempotency، Timeout، observability و rollout مستقل را قبل از افزایش تعداد سرویس‌ها بسازید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع سرویس موجودی هنگام ثبت سفارش و انتشار یک سرویس مستقل | سفارش نتیجه قابل پیگیری داشته باشد، اثر مالی تکرار نشود و deploy سرویس سالم به نسخه جدید بدون هماهنگی اجباری کل سیستم انجام شود. |
| تغییر schema یک سرویس و انتشار نسخه بدون تغییر دیگر سرویس‌ها | قراردادهای backward-compatible و تست integration برقرار بمانند. تعداد انتشارهای هماهنگ‌شده و زمان تحویل نسبت به baseline ثبت شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر اکثر تغییرات به انتشار هماهنگ چند سرویس نیاز دارند یا هزینه عملیاتی از ارزش استقلال بیشتر است، مرزها را بازطراحی یا ماژول‌ها را ادغام کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 20 — Saga-based Multi-warehouse Reservations](../../c4/examples/20-warehouse-reservation/ADR.md)
- [C4 13 — Idempotent Payment State and Unknown Reconciliation](../../c4/examples/13-payment-orchestration/ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)
- [System Design 44 — Reservation saga for multi-warehouse allocation](../../system-design/44-multi-warehouse-allocation-ADR.md)

## تصمیم‌های مرتبط

[001 — Monolith](001-monolith.md) · [002 — Modular Monolith](002-modular-monolith.md) · [004 — DDD and Bounded Context](004-domain-driven-design.md) · [021 — Database per Service](021-database-per-service.md) · [030 — Saga: Orchestration vs Choreography](030-saga-orchestration-choreography.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [086 — Service Ownership and Team Topology](086-team-ownership-service-boundaries.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
