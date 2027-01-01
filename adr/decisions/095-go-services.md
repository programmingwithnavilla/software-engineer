<div dir="rtl">

# ADR-095 — Go / Golang Services

**انتخاب Go برای سرویس و زیرساخت**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سرویس زیرساختی پرترافیک مانند proxy یا scheduler به concurrency، deploy ساده و کنترل saturation نیاز دارد.

## 2. Decision Drivers — معیارهای تصمیم

مهارت تیم، latency، concurrency، حجم باینری، memory، کتابخانه domain و هزینه تیم.

## 3. Decision — چرا این انتخاب؟

Go برای سرویس کوچک و شبکه‌ای با concurrency زیاد و نیاز کد ساده و deploy باینری مناسب ارزیابی شود. انتخاب باید با workload واقعی و نیاز framework سنگین مقایسه گردد.

## 4. Consequences — مزایا و معایب

### مزایا

- concurrency primitives و tooling ساخت/توزیع کاربردی
- کد و عملیات ساده برای سرویس‌های زیرساختی مناسب

### معایب و هزینه‌ها

- مدیریت خطا و cancellation صریح نیاز به discipline دارد
- انتقال منطق enterprise یا کتابخانه‌های خاص ممکن است زمان‌بر باشد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Java/.NET | اکوسیستم enterprise و الگوهای بالغ | نیاز runtime و تنظیم متفاوت |
| Rust | کنترل حافظه بیشتر و نبود GC در مدل معمول | شیب یادگیری و هزینه توسعه متفاوت |

## 6. Implementation — نحوه اجرا و کنترل ریسک

context deadline، goroutine lifecycle، bounded concurrency، HTTP transport و metrics GC/heap را مشخص کنید. data race detector و load test روی مرز واقعی اجرا شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع downstream در هزاران goroutine و cancel request | goroutine leak و صف بدون سقف رخ ندهد، p99 و heap نسبت به baseline قابل قبول باشند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر پیچیدگی domain یا کتابخانه اختصاصی هزینه تیم را بالا می‌برد، stack سازمانی متناسب را ارزیابی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 30 — Atomic configuration generations with watch recovery](../../c4/examples/30-distributed-config-service/ADR.md)
- [C4 31 — Quorum leases and resource-side fencing](../../c4/examples/31-distributed-lock-coordination/ADR.md)
- [C4 41 — Versioned cache-aside with tombstones](../../c4/examples/41-distributed-cache/ADR.md)
- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 50 — Versioned control-plane snapshots with autonomous proxies](../../c4/examples/50-service-mesh-control-plane/ADR.md)
- [System Design 26 — Atomic shared token bucket with bounded regional budgets](../../system-design/26-distributed-rate-limiter-ADR.md)

## تصمیم‌های مرتبط

[042 — gRPC / Protocol Buffers](042-grpc.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [091 — .NET / ASP.NET Core](091-dotnet-aspnet-core.md) · [092 — Java / Spring Boot](092-java-spring-boot.md) · [093 — Node.js / TypeScript](093-nodejs-typescript.md) · [096 — Rust for Performance-Critical Systems](096-rust-performance-critical.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
