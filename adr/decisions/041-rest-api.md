<div dir="rtl">

# ADR-041 — REST / HTTP APIs

**طراحی REST API**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کلاینت وب، موبایل و شرکای بیرونی نیاز به قرارداد خوانا و interoperable روی HTTP دارند.

## 2. Decision Drivers — معیارهای تصمیم

سازگاری clients، semantics HTTP، caching، pagination و نسخه API.

## 3. Decision — چرا این انتخاب؟

برای منابع و عملیات عمومی REST/HTTP با JSON و قرارداد OpenAPI انتخاب شود. روش HTTP و status code مطابق رفتار واقعی عملیات باشند و commandهای غیرresource با قرارداد روشن پذیرفته شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- تعامل گسترده و tooling استاندارد
- cache و مشاهده‌پذیری مفید برای queryهای مناسب

### معایب و هزینه‌ها

- over-fetching یا round-trip زیاد در بعضی UIها
- قرارداد ضعیف باعث breaking change پنهان می‌شود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| gRPC | schema قوی و RPC باینری در سرویس‌های داخلی | سازگاری مرورگر/کلاینت نیاز به طراحی |
| GraphQL | انتخاب فیلد دلخواه کلاینت | پیچیدگی query cost و cache |

## 6. Implementation — نحوه اجرا و کنترل ریسک

resource ID، pagination cursor پایدار، error schema، timeout و idempotency commandها را مستند و contract tests ایجاد کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Retry POST create با پاسخ گمشده و تغییر فیلد اختیاری API | منبع منطقی تکراری ایجاد نشود، client قدیمی پاسخ سازگار بگیرد و error code قابل اقدام باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر latency یا fan-out client مشکل اصلی است، BFF، gRPC یا GraphQL را برای مسیر مشخص ارزیابی کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 01 — Distributed Rate Limiting with Redis](../../c4/examples/01-api-gateway/ADR.md)
- [C4 81 — Atomic Book Lending with a Relational Database](../../c4/examples/81-library/ADR.md)
- [System Design 06 — Conditional slot reservation in one transaction](../../system-design/06-appointment-booking-ADR.md)

## تصمیم‌های مرتبط

[042 — gRPC / Protocol Buffers](042-grpc.md) · [043 — GraphQL](043-graphql.md) · [044 — API Gateway](044-api-gateway.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
