<div dir="rtl">

# ADR-0001 — Sealed append-only audit with derived search

**26 — Multi-tenant Audit Log**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Audit Platform و Security (نقش پیشنهادی)
- **Scope** — `Archive Writer` / `Integrity Sealer`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

چند سرویس سازمانی باید اقدامات حساس کاربران و مدیران را در audit trail ثبت کنند و امکان جست‌وجو برحسب tenant، actor و بازه زمان داشته باشند.

**مسئله تصمیم** — stream پایدار، آرشیو append-only و manifest مهرشده

## 2. Decision Drivers — معیارهای تصمیم

- Availability دریافت durable رخداد 99.99%. p95 ack زیر 100ms.
- p99 فاصله ingest تا قابل جست‌وجو شدن کمتر از 30s. p95 جست‌وجوی محدود یک روزه زیر 500ms.
- رخداد پذیرفته‌شده در اثر قطعی index از بین نرود.
- بار پیک تمرینی 2,000 Read/s برای کوئری و صفحه export متادیتا و 100,000 Write/s برای رخداد audit پذیرفته‌شده.

در این تصمیم، صحت رفتار در آزمون «دستکاری یک رخداد آرشیوی و خرابی ایندکس» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| نوشتن مستقیم در Search Index | جست‌وجوی سریع | بازنویسی و حذف، شواهد اصلی را آسیب‌پذیر می‌کند | بررسی و کنار گذاشته شد |
| یک جدول مرکزی SQL | تراکنش ساده | رشد تاریخچه و tenant داغ ظرفیت خواندن را محدود می‌کنند | بررسی و کنار گذاشته شد |
| stream پایدار، آرشیو append-only و manifest مهرشده | بازسازی ایندکس و بررسی تمامیت | هزینه نگهداری آرشیو و مدیریت کلید امضا | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**stream پایدار، آرشیو append-only و manifest مهرشده**

سرویس تولیدکننده رخداد را با outbox ثبت می‌کند. Intake احراز هویت tenant و schema را بررسی و در durable stream می‌نویسد. Archive Writer ساختار append-only و manifest مهرشده دارد. Indexer نمای جست‌وجو را می‌سازد. partition بر hash tenant به همراه sub-shard برای مشتری بزرگ. Query Service همه shardهای مجاز را محدود به بازه زمانی می‌خواند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

ERD نمای منطقی stream و archive است. dedup در مرز منطقی بر کلید تولیدکننده. manifest ثابت و offset range قابل راستی‌آزمایی. نمای index مرجع نهایی نیست.

`POST /audit/events:batch` با شناسه هر رخداد، `GET /audit/events?from=...&to=...&cursor=...`، `POST /audit/exports`، `GET /audit/exports/{id}`.

**شرط صحت و مرز پذیرش**

verify خطا دهد و ایندکس از نسخه معتبر بازسازی شود.

**قرارداد اجرایی و مرز سازگاری**

شناسه تولیدکننده و event_id را در مرز tenant bind کنید. مهر manifest باید checksum، offset range و شناسه کلید امضا را نمایان کند. حذف مطابق retention یا استثنای مجاز باید به رویداد حسابرسی قابل بررسی تبدیل شود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — بازسازی ایندکس و بررسی تمامیت.
- **هزینه و ریسک پذیرفته‌شده** — هزینه نگهداری آرشیو و مدیریت کلید امضا.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | index از روی offset قابل replay است. تکرار event با شناسه یکتا بی‌اثر شود. اگر آرشیو عقب افتاد، stream retention و backpressure متناسب با lag فعال شوند. |
| Security / Privacy | tenant از هویت service تعیین شود، دسترسی به audit مستقل از نقش عادی محصول، محدودسازی داده حساس، کنترل امضای manifest و ثبت دسترسی export. |
| Observability / Testing | ingestion lag، index freshness، gap در archive، digest mismatch و query saturation. تست حذف index و rebuild، cross-tenant و قطعی یک shard. |
| Scalability / Trade-off | ذخیره append-only ارزان برای تاریخچه و index قابل بازسازی برای خواندن، هزینه دو representation را در برابر پاسخ سریع می‌پذیرد. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| دستکاری یک رخداد آرشیوی و خرابی ایندکس | verify خطا دهد و ایندکس از نسخه معتبر بازسازی شود |
| Crash بعد از مهر manifest و قبل از پیشروی offset آرشیو | replay همان range را دوباره مهر منطقی نکند و index از نسخه معتبر بازیابی شود. هر شکاف offset گزارش شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability دریافت durable رخداد 99.99%. p95 ack زیر 100ms. p99 فاصله ingest تا قابل جست‌وجو شدن کمتر از 30s. p95 جست‌وجوی محدود یک روزه زیر 500ms. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

schema رخداد و redaction با تیم امنیت تعیین شود. onboarding سرویس‌ها با SDK/outbox و آزمون بردارهای سوءاستفاده.

یک tenant آزمایشی با رویداد تکراری، gap، تغییر کلید verify و خرابی ایندکس را بازپخش کنید. فعال‌سازی فقط پس از تأیید manifest و دسترسی درست.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

پذیرش پایدار را ادامه و alias را به ایندکس سالم برگردانید. آرشیو را نگه دارید.

## 8. Review Trigger — شرایط بازنگری

lag نمای جست‌وجو و شکست verify manifest. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
