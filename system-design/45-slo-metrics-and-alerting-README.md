<div dir="rtl">

# 45 SLO Metrics and Alerting

[ADR-0001 — سند تصمیم معماری](45-slo-metrics-and-alerting-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**پلتفرم پایش Metric و هشدار SLO — تمرکز: گردآوری سری‌زمانی و کاهش cardinality**

**صورت مسئله:** سازمان هزاران سرویس دارد و می‌خواهد Metricها، SLI و SLO را مدیریت کند. سامانه باید خطا و تغییر تأخیر را سریع تشخیص دهد، هشدارهای تکراری را گروه‌بندی و داشبوردهای عملیات ارائه کند.

**Functional Requirements**

- دریافت نمونه‌های سری‌زمانی با timestamp و labels.
- تعریف SLI/SLO و محاسبه burn rate خطا.
- جست‌وجو، dashboard و retention چندلایه.
- ارسال هشدار گروه‌بندی‌شده و مدیریت silence.

**Non-Functional Requirements / SLO**

- Availability هدف 99.95% ingestion و query.
- p95 query یک‌ساعته متداول زیر 500ms؛ هشدار بحرانی زیر 60 ثانیه.
- محدودیت cardinality و عدم شمارش تکراری نقاط.

**Traffic & Capacity — Read/Write Ratio**

- R = query داشبورد/ارزیابی پنجره؛ W = نمونه Metric پذیرفته‌شده. نسبت میانگین Read:Write برابر `3:500` و در پیک `3:500` است.
- RPS میانگین: `3,000 Read + 500,000 Write`. RPS پیک: `12,000 Read + 2,000,000 Write = 2,012,000` عملیات در ثانیه.
- با فرض 500,000 رخداد یا رکورد پایدار در ثانیه و 80 B داده منطقی برای هر مورد، حجم روزانه `500,000 × 86,400 × 80 ≈ 3.456 TB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 4,000 B خروجی Read و 80 B ورودی Write، حدود `12,000 × 4,000 + 2,000,000 × 80 = 208 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 7 روز داده خام، 90 روز downsample؛ فشرده‌سازی واقعی بعد از benchmark. ویژگی بار: ترافیک write-heavy، label cardinality بالا و queries بزرگ.

**API & Data Model**

- API نمونه: `POST /metrics:remote-write (batch)`، `GET /query-range?metric=...`، `POST /slo-definitions`.
- داده‌ها: `Series(series_id, tenant, metric, labels_hash)`، `Sample(series_id, timestamp, value)`، `SLODefinition(service, window, target, version)`، `AlertState(rule_id, fingerprint, status)`.

**Proposed Architecture**

Ingestion API نمونه‌های batch را اعتبارسنجی و در مخزن سری‌زمانی شاردشده ثبت می‌کند؛ labelهای کنترل‌نشده محدود می‌شوند. Query API برای بازه بزرگ از roll-up استفاده می‌کند. Evaluation Worker پنجره‌های SLO را به‌صورت مستقل محاسبه و Alert Router هشدارهای هم‌اثر را با fingerprint تجمیع می‌کند.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: در spike، backpressure و رد عادلانه tenant پرترافیک بهتر از مصرف بی‌حد RAM است. gap نمونه باید به‌عنوان unknown دیده شود نه صفر یا سلامت. ارسال هشدار روی وضعیت پایدار و شناسه تکراری‌ناپذیر انجام می‌گیرد.
- امنیت: احراز هویت منبع Metric و tenant isolation؛ labels از اطلاعات حساس آزاد باشند.
- پایش و اعتبارسنجی: پایش خود پلتفرم: ingestion lag، sample drop، cardinality، query latency و delivery delay؛ آزمون قطع shard و burst نرخ.

**Technical Team Lead Follow-up:** چرا یک label شامل request_id برای هر Metric خطرناک است؟

پاسخ پیشنهادی: تعداد سری‌ها را به‌شدت افزایش می‌دهد و حافظه، index و query را تحت فشار می‌گذارد؛ request_id برای trace/log مناسب‌تر است.

[بازگشت به فهرست](README.md)

</div>
