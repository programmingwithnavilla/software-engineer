<div dir="rtl">

# ADR-010 — Serverless / FaaS

**معماری Serverless و توابع مبتنی بر رخداد**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — سبک‌ها و مرزهای معماری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

پردازش فایل یا webhook بار نامنظم دارد و مدیریت سرور دائم برای تقاضای متناوب هزینه‌بر است.

## 2. Decision Drivers — معیارهای تصمیم

الگوی بار، مدت اجرا، cold start، محدودیت حافظه، concurrency و هزینه.

## 3. Decision — چرا این انتخاب؟

برای کارهای کوتاه یا رویدادمحور با محدودیت اجرایی مشخص، FaaS یا سرویس مدیریت‌شده انتخاب شود. state پایدار بیرون تابع و handler قابل retry باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- مقیاس‌پذیری خودکار در الگوی مناسب
- کاهش عملیات مدیریت ظرفیت ثابت

### معایب و هزینه‌ها

- cold start و سقف execution/runtime
- هزینه در بار مداوم و وابستگی provider

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Container worker | کنترل concurrency و زمان اجرا | نیاز به ظرفیت و عملیات دائمی |
| VM یا سرویس همواره روشن | محیط پایدار و کنترل زیاد | هزینه idle و مدیریت میزبان |

## 6. Implementation — نحوه اجرا و کنترل ریسک

کنترل retry و idempotency، محدودیت concurrency و بودجه timeout را قبل از اتصال trigger به مقصد تعیین کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| موج رخداد و timeout پس از اثر خارجی | اثر تکراری ایجاد نشود و p95 و هزینه هر عملیات نسبت به worker ثابت مقایسه شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

بار پایدار، کار طولانی یا نیاز به latency بسیار ثابت می‌تواند container/VM را اقتصادی‌تر کند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [C4 44 — Hermetic action execution with content-addressed result reuse](../../c4/examples/44-remote-build-execution/ADR.md)
- [System Design 18 — Durable multi-channel dispatch with current preferences](../../system-design/18-notification-delivery-ADR.md)

## تصمیم‌های مرتبط

[048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md) · [071 — Containers vs Virtual Machines](071-containers-vs-vms.md) · [072 — Kubernetes vs Simpler Orchestration](072-kubernetes-or-alternatives.md) · [088 — Job Scheduler and Background Workers](088-job-scheduler.md) · [099 — Managed Service vs Self-Hosted](099-managed-vs-self-hosted.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
