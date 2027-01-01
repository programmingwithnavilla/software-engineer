<div dir="rtl">

# ADR-096 — Rust for Performance-Critical Systems

**انتخاب Rust برای مسیر حساس به کارایی**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

موتور تطبیق، پردازش پروتکل یا hot path بسیار حساس به latency و رفتار حافظه است و crash یا خطای memory اهمیت زیادی دارد.

## 2. Decision Drivers — معیارهای تصمیم

p99 سخت، امنیت حافظه، CPU overhead، مهارت تیم، زمان توسعه و کتابخانه‌های موردنیاز.

## 3. Decision — چرا این انتخاب؟

Rust برای بخش عملکردی حساس و نیازمند کنترل حافظه ارزیابی شود. ابتداً پروفایل واقعی hot path نشان دهد هزینه runtime/منطق مشکل دارد و boundary زبان به‌صورت محدود طراحی شود.

## 4. Consequences — مزایا و معایب

### مزایا

- ownership/borrowing بسیاری از خطاهای حافظه را در compile کنترل می‌کند
- امکان کنترل allocation و datapath کم‌سربار

### معایب و هزینه‌ها

- شیب یادگیری و زمان توسعه بالاتر در تیم کم‌تجربه
- unsafe code/FFI و رفتار concurrency همچنان نیاز به بررسی دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Go | توسعه سرویس شبکه‌ای سریع و GC مدیریت‌شده | tail latency/حافظه باید benchmark شود |
| Java/.NET بهینه‌شده | کتابخانه و مهارت enterprise | GC و JIT باید تحت workload واقعی سنجیده شوند |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ابتدا benchmark مرجع، پروفایل allocation و نمونه hot path مستقل بسازید. deterministic tests، fuzzing protocol و boundary FFI را اجرا کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Replay فرمان‌های پرترافیک و payload نامعتبر با بار hot partition | p99 هدف، state deterministic و عدم crash ناشی از ورودی نامعتبر ثبت شود. هزینه مهندسی با baseline مقایسه گردد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر latency stack موجود هدف را محقق می‌کند، هزینه تغییر زبان توجیه ندارد. بهینه‌سازی بخش محدود را بررسی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 64 — Single sequencer per instrument with deterministic matching and durable journal](../../c4/examples/64-exchange-order-matching/ADR.md)
- [C4 71 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](../../c4/examples/71-distributed-sql/ADR.md)
- [C4 75 — ارسال انتخابی لایه‌ها در SFU با بودجهٔ مستقل گیرنده](../../c4/examples/75-live-conferencing-sfu/ADR.md)

## تصمیم‌های مرتبط

[027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md) · [064 — Bulkhead, Backpressure and Bounded Queues](064-bulkhead-and-backpressure.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [092 — Java / Spring Boot](092-java-spring-boot.md) · [095 — Go / Golang Services](095-go-services.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
