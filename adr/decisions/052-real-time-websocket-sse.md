<div dir="rtl">

# ADR-052 — WebSocket vs SSE vs Polling

**ارتباط لحظه‌ای WebSocket و SSE**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کلاینت چت، داشبورد یا وضعیت سفارش به update کم‌تأخیر نیاز دارد و polling پرتکرار ظرفیت API را مصرف می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

دوسویه یا یک‌طرفه، تعداد connection، reconnect، ordering و auth.

## 3. Decision — چرا این انتخاب؟

WebSocket برای تعامل دوطرفه مداوم، SSE برای stream یک‌طرفه سرور به مرورگر، و polling برای update کم‌فراوان انتخاب شود. جریان باید cursor/sequence و reconnect معتبر داشته باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- تأخیر پایین و کاهش polling
- امکان push تغییرهای افزایشی

### معایب و هزینه‌ها

- هزینه نگهداری connection و fan-out
- reconnect، backpressure و auth expiry دشوار

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Polling با ETag | پیاده‌سازی و مقیاس stateless ساده | تأخیر و ترافیک در فرکانس بالا |
| Webhook برای server-to-server | ارسال push به endpoint | برای browser زنده مناسب مستقیم نیست |

## 6. Implementation — نحوه اجرا و کنترل ریسک

connection registry، heartbeat، quota، sequence و resume از تاریخچه پایدار را طراحی کنید. در revoke یا TTL session جریان متوقف شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| Gateway crash و reconnect هزاران client با gap sequence | افت ارتباط باعث گم شدن متن durable نشود، client از cursor آخر sync و duplicate حذف کند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر updateها کم و user session کوتاه‌اند، polling یا SSE ساده‌تر و اقتصادی‌تر می‌تواند باشد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 06 — Conversation Ordering with Durable Sequence](../../c4/examples/06-chat/ADR.md)
- [C4 07 — CRDT-based Collaborative Editing](../../c4/examples/07-collaboration/ADR.md)
- [C4 59 — Durable incremental answers and atomic submission freeze](../../c4/examples/59-online-examination-grading/ADR.md)
- [C4 75 — ارسال انتخابی لایه‌ها در SFU با بودجهٔ مستقل گیرنده](../../c4/examples/75-live-conferencing-sfu/ADR.md)
- [System Design 22 — Per-conversation durable sequencing](../../system-design/22-real-time-messaging-ADR.md)

## تصمیم‌های مرتبط

[041 — REST / HTTP APIs](041-rest-api.md) · [048 — Synchronous vs Asynchronous Communication](048-sync-vs-async-communication.md) · [051 — Webhooks and Callback Delivery](051-webhooks.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
