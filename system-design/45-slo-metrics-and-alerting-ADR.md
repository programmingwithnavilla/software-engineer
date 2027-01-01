<div dir="rtl">

# ADR-0001 — Cardinality-bounded TSDB and burn-rate alerts

**45 — SLO Metrics and Alerting**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Observability و SLO Evaluation (نقش پیشنهادی)
- **Scope** — TSDB شاردشده، rollup و fingerprint alert با ارزیابی پنجره
- **Related design** — [صورت مسئله و پاسخ معماری](45-slo-metrics-and-alerting-README.md)

## 1. Context — زمینه و مسئله

سازمان هزاران سرویس دارد و می‌خواهد Metricها، SLI و SLO را مدیریت کند. سامانه باید خطا و تغییر تأخیر را سریع تشخیص دهد، هشدارهای تکراری را گروه‌بندی و داشبوردهای عملیات ارائه کند.

**دامنهٔ تصمیم** — TSDB شاردشده، rollup و fingerprint alert با ارزیابی پنجره

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.95% ingestion و query.
- p95 query یک‌ساعته متداول زیر 500ms؛ هشدار بحرانی زیر 60 ثانیه.
- محدودیت cardinality و عدم شمارش تکراری نقاط.

**فرض ظرفیت**

- R = query داشبورد/ارزیابی پنجره؛ W = نمونه Metric پذیرفته‌شده. نسبت میانگین Read:Write برابر `3:500` و در پیک `3:500` است.
- RPS میانگین: `3,000 Read + 500,000 Write`. RPS پیک: `12,000 Read + 2,000,000 Write = 2,012,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «label پرتنوع و تکرار نمونه در بار پیک» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| SQL عمومی برای همه نمونه‌ها | ابزار آشنا | حجم write و اسکن طولانی زیاد | بررسی و کنار گذاشته شد |
| پردازش هر نقطه به‌صورت alert مستقل | آشکارسازی فوری | طوفان و هزینه بالای هشدار | بررسی و کنار گذاشته شد |
| TSDB شاردشده، rollup و fingerprint alert با ارزیابی پنجره | کنترل ظرفیت و هشدار قابل عمل | هزینه cardinality و خطای rollup | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**TSDB شاردشده، rollup و fingerprint alert با ارزیابی پنجره**

Ingestion API نمونه‌های batch را اعتبارسنجی و در مخزن سری‌زمانی شاردشده ثبت می‌کند؛ labelهای کنترل‌نشده محدود می‌شوند. Query API برای بازه بزرگ از roll-up استفاده می‌کند. Evaluation Worker پنجره‌های SLO را به‌صورت مستقل محاسبه و Alert Router هشدارهای هم‌اثر را با fingerprint تجمیع می‌کند.

**قرارداد API و مدل داده**

- API نمونه: `POST /metrics:remote-write (batch)`، `GET /query-range?metric=...`، `POST /slo-definitions`.
- داده‌ها: `Series(series_id, tenant, metric, labels_hash)`، `Sample(series_id, timestamp, value)`، `SLODefinition(service, window, target, version)`، `AlertState(rule_id, fingerprint, status)`.

**شرط صحت و مرز پذیرش**

سهمیه اعمال، نمونه دوباره شمرده نشود و هشدار مطابق پنجره باشد.

**قرارداد اجرایی و مرز سازگاری**

هویت series باید canonical label set و tenant را پوشش دهد. rollup نرخ و histogram باید بر sum/count یا ساختار قابل ادغام تکیه کند. AlertState با fingerprint و rule version یکتا باشد و سکوت مجاز زمان‌دار ثبت شود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — کنترل ظرفیت و هشدار قابل عمل.
- **هزینه و ریسک پذیرفته‌شده** — هزینه cardinality و خطای rollup.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: در spike، backpressure و رد عادلانه tenant پرترافیک بهتر از مصرف بی‌حد RAM است. gap نمونه باید به‌عنوان unknown دیده شود نه صفر یا سلامت. ارسال هشدار روی وضعیت پایدار و شناسه تکراری‌ناپذیر انجام می‌گیرد.
- امنیت: احراز هویت منبع Metric و tenant isolation؛ labels از اطلاعات حساس آزاد باشند.
- پایش و اعتبارسنجی: پایش خود پلتفرم: ingestion lag، sample drop، cardinality، query latency و delivery delay؛ آزمون قطع shard و burst نرخ.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| label پرتنوع و تکرار نمونه در بار پیک | سهمیه اعمال، نمونه دوباره شمرده نشود و هشدار مطابق پنجره باشد |
| دو rollup از پارتیشن با شمار نمونه متفاوت و retry alert evaluator | میانگین وزنی و burn rate با raw مرجع برابر باشد و یک alert منطقی برای همان پنجره تولید شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.95% ingestion و query. p95 query یک‌ساعته متداول زیر 500ms؛ هشدار بحرانی زیر 60 ثانیه. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

قواعد SLO report-only روی سرویس آزمایشی با label burst، sample duplicate و query بلندمدت اجرا شوند. هشدار واقعی پس از برابری metrics.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

نسخه rule قبلی را فعال و داده خام لازم را برای محاسبه مجدد حفظ کنید.

## 8. Review Trigger — شرایط بازنگری

رشد active series یا تأخیر alert. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](45-slo-metrics-and-alerting-README.md)

</div>
