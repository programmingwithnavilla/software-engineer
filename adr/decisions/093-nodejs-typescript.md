<div dir="rtl">

# ADR-093 — Node.js / TypeScript

**انتخاب Node.js و TypeScript**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

سرویس BFF، Webhook یا I/O gateway باید اتصال و fan-out زیاد با تیم JavaScript/TypeScript مدیریت کند.

## 2. Decision Drivers — معیارهای تصمیم

I/O-bound بودن، latency event loop، نوع‌بندی، ecosystem، memory و CPU نیازمند.

## 3. Decision — چرا این انتخاب؟

Node.js با TypeScript برای workload عمدتاً I/O و کلاینت‌های JS/TS مرتبط مناسب است. کار CPU-bound باید در Worker/Process جدا یا سرویس محاسباتی تخصصی ارزیابی شود.

## 4. Consequences — مزایا و معایب

### مزایا

- اشتراک دانش و tooling با frontend
- مدل asynchronous برای I/O پرتعداد

### معایب و هزینه‌ها

- CPU-blocking در event loop tail latency را بالا می‌برد
- runtime type checking باید در مرز ورودی انجام شود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| .NET یا Java | runtime چندمدلی و SDKهای typed بالغ | تفاوت فرهنگ تیم و ابزار |
| Go | concurrency کاربردی و binary ساده | اکوسیستم و dev skills متفاوت |

## 6. Implementation — نحوه اجرا و کنترل ریسک

validation runtime ورودی، promise timeout/cancellation، event loop lag و isolation کار CPU-heavy را طراحی کنید. dependency lockfile و test contract لازم است.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| حلقه محاسباتی پرهزینه در کنار اتصال‌های زنده | event loop lag و p99 اتصال در بودجه باقی بماند یا کار CPU به Worker جدا منتقل شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر بار غالب CPU-bound یا نیاز latency ثابت‌تر است، worker pool یا runtime تخصصی را با benchmark مقایسه کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 05 — Durable Webhook Delivery and Endpoint Isolation](../../c4/examples/05-webhook-delivery/ADR.md)
- [C4 06 — Conversation Ordering with Durable Sequence](../../c4/examples/06-chat/ADR.md)
- [C4 75 — ارسال انتخابی لایه‌ها در SFU با بودجهٔ مستقل گیرنده](../../c4/examples/75-live-conferencing-sfu/ADR.md)
- [System Design 22 — Per-conversation durable sequencing](../../system-design/22-real-time-messaging-ADR.md)
- [System Design 27 — Persistent webhook deliveries and bounded retries](../../system-design/27-webhook-delivery-ADR.md)

## تصمیم‌های مرتبط

[041 — REST / HTTP APIs](041-rest-api.md) · [045 — Backend for Frontend (BFF)](045-backend-for-frontend.md) · [052 — WebSocket vs SSE vs Polling](052-real-time-websocket-sse.md) · [062 — Timeout, Retry and Deadline Budget](062-timeouts-retries-deadlines.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [091 — .NET / ASP.NET Core](091-dotnet-aspnet-core.md) · [095 — Go / Golang Services](095-go-services.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
