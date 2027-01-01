<div dir="rtl">

# ADR-0001 — Event-time rollups with versioned late corrections

**20 — Event Analytics Dashboard**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Event Analytics و Data Platform (نقش پیشنهادی)
- **Scope** — Kafka، پنجره event-time و aggregate نسخه‌دار با raw archive
- **Related design** — [صورت مسئله و پاسخ معماری](20-event-analytics-dashboard-README.md)

## 1. Context — زمینه و مسئله

محصولات دیجیتال رویداد بازدید، کلیک و خرید را ارسال می‌کنند. تیم محصول باید شاخص‌های کاربرد، قیف تبدیل و گزارش نزدیک به زمان واقعی را براساس بازه زمانی و دسته دستگاه ببیند.

**دامنهٔ تصمیم** — Kafka، پنجره event-time و aggregate نسخه‌دار با raw archive

## 2. Decision Drivers — معیارهای تصمیم

- 99.95٪ دسترس‌پذیری ingestion؛ تأخیر p95 داشبورد زیر 1s و تازگی آمار معمولی زیر 60 ثانیه.
- ACK فقط پس از ثبت پایدار پیام صادر شود. aggregate می‌تواند eventual باشد و اصلاح تأخیر با نسخه پنجره منتشر شود.

**فرض ظرفیت**

- Read برابر query داشبورد و Write برابر رویداد پذیرفته‌شده است. نسبت میانگین 1:100، معادل 200 query و 20,000 event در ثانیه؛ اوج 800 و 80,000.
- متوسط رویداد 350B: `20,000 × 86,400 × 350 = 604.8 GB/day` منطقی خام؛ هفت روز 4.2336 TB، پیش از فشرده‌سازی و replication. رول‌آپ‌ها و آرشیو جدا محاسبه می‌شوند.

در این تصمیم، صحت رفتار در آزمون «ورود دیرهنگام و تکراری بعد از watermark» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| جمع در زمان دریافت | ساده | داده دیررس در پنجره اشتباه می‌افتد | بررسی و کنار گذاشته شد |
| پرس‌وجوی raw در هر داشبورد | انعطاف | هزینه و تأخیر بالا | بررسی و کنار گذاشته شد |
| Kafka، پنجره event-time و aggregate نسخه‌دار با raw archive | پاسخ سریع و replay | state پنجره و هزینه اصلاح | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Kafka، پنجره event-time و aggregate نسخه‌دار با raw archive**

- Ingestion API قالب و سهمیه tenant را کنترل و پیام را وارد Kafka می‌کند. Stream Processor با event-time، watermark و dedup پنجره را محاسبه می‌نماید.
- رویداد خام در Object Storage و aggregate در ClickHouse ذخیره می‌شود. Query API برای بازه کوتاه از رول‌آپ و کش با کلید tenant و dimension استفاده می‌کند. داده دیررس به پنجره نسخه‌دار اصلاح می‌شود.

**قرارداد API و مدل داده**

- `POST /events/batch`، `GET /metrics?from=...&to=...`، `POST /backfill-jobs`.
- `Event(event_id, tenant_id, name, event_time, schema_version, properties)`، `MetricBucket(tenant_id, window, dimensions, metric_version, value)` و `BackfillJob`.

**شرط صحت و مرز پذیرش**

پنجره طبق policy اصلاح شود و اثر تکراری نداشته باشد.

**قرارداد اجرایی و مرز سازگاری**

هویت event، tenant و schema version ثابت باشد. seed snapshot raw و checkpoint باید همخوان باشند. اصلاح پنجره دیررس rollup revision تازه بسازد و export تاریخی version را ثبت کند.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — پاسخ سریع و replay.
- **هزینه و ریسک پذیرفته‌شده** — state پنجره و هزینه اصلاح.

**کنترل‌های اجرایی در طراحی**

- checkpoint و replay قابل ردیابی و upsert با کلید ثابت پنجره لازم است. Schema ناسازگار قرنطینه شده و هر tenant سهمیه مستقل دارد.
- اطلاعات شخصی غیرضروری حذف یا pseudonymize می‌شوند. lag ورودی، تأخیر پردازش، اختلاف نمونه آمار و هزینه query پایش می‌شوند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| ورود دیرهنگام و تکراری بعد از watermark | پنجره طبق policy اصلاح شود و اثر تکراری نداشته باشد |
| Consumer پس از commit aggregate و قبل offset crash شود | replay سهم event را تکرار نکند. window revision در نتیجه query و raw evidence با مرجع مستقل برابر باشد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — 99.95٪ دسترس‌پذیری ingestion؛ تأخیر p95 داشبورد زیر 1s و تازگی آمار معمولی زیر 60 ثانیه. ACK فقط پس از ثبت پایدار پیام صادر شود. aggregate می‌تواند eventual باشد و اصلاح تأخیر با نسخه پنجره منتشر شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

چند پنجره بسته با event order تصادفی و اصلاح late را با محاسبه batch مقایسه کنید. سپس داشبورد pilot را فعال کنید.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

نمای گزارش را به نسخه سالم برگردانید و raw را replay کنید.

## 8. Review Trigger — شرایط بازنگری

رشد late rate یا lag گزارش. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](20-event-analytics-dashboard-README.md)

</div>
