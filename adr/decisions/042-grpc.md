<div dir="rtl">

# ADR-042 — gRPC / Protocol Buffers

**انتخاب gRPC در ارتباط سرویس‌ها**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سرویس‌های داخلی با پیام typed و call پرتعداد نیاز به قرارداد دقیق و ارتباط کم‌سربار دارند.

## 2. Decision Drivers — معیارهای تصمیم

interoperability، streaming، debugging، latency، timeout و evolution schema.

## 3. Decision — چرا این انتخاب؟

gRPC با Protobuf برای ارتباط داخلی با clientهای کنترل‌شده و قرارداد typed انتخاب شود. برای API عمومی HTTP/JSON یا translation gateway ممکن است مناسب‌تر باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- schema تولیدشده و contract type-safe
- streaming و serialization کارآمد در workload مناسب

### معایب و هزینه‌ها

- debug دستی و routing در زیرساخت HTTP پیچیده‌تر
- نیاز به deadline و مدیریت تغییر field شماره‌دار

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| REST/JSON | ساده و tooling عمومی | payload و قرارداد type معمولاً پرهزینه‌تر |
| Messaging Async | decoupling زمانی | نتیجه فوری در call موجود نیست |

## 6. Implementation — نحوه اجرا و کنترل ریسک

deadline را از call اصلی propagate کنید، field numbers حذف‌شده را reuse نکنید و retries تنها برای عملیات امن. Bench serialization و end-to-end اجرا شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| سرویس upstream timeout شود و client قدیمی response فیلد تازه دریافت کند | deadline رعایت، retry unsafe انجام نشود، decoding سازگار و p99 اندازه‌گیری شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

در ارائه API به مصرف‌کننده عمومی یا TTL cache HTTP، هزینه gateway و REST جایگزین بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 44 — Hermetic action execution with content-addressed result reuse](../../c4/examples/44-remote-build-execution/ADR.md)
- [C4 64 — Single sequencer per instrument with deterministic matching and durable journal](../../c4/examples/64-exchange-order-matching/ADR.md)
- [C4 71 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](../../c4/examples/71-distributed-sql/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[041 — REST / HTTP APIs](041-rest-api.md) · [043 — GraphQL](043-graphql.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [053 — Schema Registry and Compatibility](053-schema-registry.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
