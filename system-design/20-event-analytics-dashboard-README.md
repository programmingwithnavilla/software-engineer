<div dir="rtl">

# 20 Event Analytics Dashboard

[ADR-0001 — سند تصمیم معماری](20-event-analytics-dashboard-ADR.md)

**سطح ۲ — متوسط و سرویس‌های سازمانی**

**سامانه جمع‌آوری رویداد و داشبورد تحلیلی محصول**

محصولات دیجیتال رویداد بازدید، کلیک و خرید را ارسال می‌کنند. تیم محصول باید شاخص‌های کاربرد، قیف تبدیل و گزارش نزدیک به زمان واقعی را براساس بازه زمانی و دسته دستگاه ببیند.

**Functional Requirements**

- دریافت bulk event با شناسه یکتا و زمان رخداد و اعتبارسنجی schema.
- محاسبه شاخص‌های پنجره زمانی و فیلترهای تحلیلی.
- مدیریت رویداد دیررس، تکراری و تغییر نسخه schema.
- نمایش داشبورد و امکان گزارش یا backfill بازه تاریخی.

**Non-Functional Requirements / SLO**

- 99.95٪ دسترس‌پذیری ingestion؛ تأخیر p95 داشبورد زیر 1s و تازگی آمار معمولی زیر 60 ثانیه.
- ACK فقط پس از ثبت پایدار پیام صادر شود. aggregate می‌تواند eventual باشد و اصلاح تأخیر با نسخه پنجره منتشر شود.

**Traffic & Capacity — Read/Write Ratio**

- Read برابر query داشبورد و Write برابر رویداد پذیرفته‌شده است. نسبت میانگین 1:100، معادل 200 query و 20,000 event در ثانیه؛ اوج 800 و 80,000.
- متوسط رویداد 350B: `20,000 × 86,400 × 350 = 604.8 GB/day` منطقی خام؛ هفت روز 4.2336 TB، پیش از فشرده‌سازی و replication. رول‌آپ‌ها و آرشیو جدا محاسبه می‌شوند.
- پهنای باند payload در اوج با پاسخ query متوسط 30KB برابر `800 × 30,000 = 24 MB/s` خروجی و با رویداد 350B برابر `80,000 × 350 = 28 MB/s` ورودی است؛ این برآورد قبل از فشرده‌سازی و overhead دسته‌بندی و انتقال است.

**API & Data Model**

- `POST /events/batch`، `GET /metrics?from=...&to=...`، `POST /backfill-jobs`.
- `Event(event_id, tenant_id, name, event_time, schema_version, properties)`، `MetricBucket(tenant_id, window, dimensions, metric_version, value)` و `BackfillJob`.

**Proposed Architecture**

- Ingestion API قالب و سهمیه tenant را کنترل و پیام را وارد Kafka می‌کند. Stream Processor با event-time، watermark و dedup پنجره را محاسبه می‌نماید.
- رویداد خام در Object Storage و aggregate در ClickHouse ذخیره می‌شود. Query API برای بازه کوتاه از رول‌آپ و کش با کلید tenant و dimension استفاده می‌کند. داده دیررس به پنجره نسخه‌دار اصلاح می‌شود.

**Reliability / Security / Observability / Trade-off**

- checkpoint و replay قابل ردیابی و upsert با کلید ثابت پنجره لازم است. Schema ناسازگار قرنطینه شده و هر tenant سهمیه مستقل دارد.
- اطلاعات شخصی غیرضروری حذف یا pseudonymize می‌شوند. lag ورودی، تأخیر پردازش، اختلاف نمونه آمار و هزینه query پایش می‌شوند.

**Technical Team Lead Follow-up:** آیا همه queryها باید روی داده خام اجرا شوند؟ با pre-aggregation هزینه و زمان پاسخ کاهش می‌یابد، اما انتخاب dimension و نسخه metric محدودیت ایجاد می‌کند؛ query خام برای بررسی ویژه و backfill باقی می‌ماند.

[بازگشت به فهرست](README.md)

</div>
