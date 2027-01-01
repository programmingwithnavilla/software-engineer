<div dir="rtl">

# ADR-0001 — Versioned metadata source and bounded lineage traversal

**49 — Data Governance and Lineage**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Data Governance و Metadata (نقش پیشنهادی)
- **Scope** — مخزن authoritative و projection نسخه‌دار گراف/جست‌وجو با سقف traversal
- **Related design** — [صورت مسئله و پاسخ معماری](49-data-governance-and-lineage-README.md)

## 1. Context — زمینه و مسئله

یک سازمان هزاران جدول، pipeline و داشبورد دارد. سامانه حاکمیت داده باید منبع و مقصد هر داده، روابط lineage، مالک، طبقه‌بندی حساسیت و نسخه تغییرات را ثبت کند تا پیش از تغییر Schema تأثیر آن مشخص شود.

**دامنهٔ تصمیم** — مخزن authoritative و projection نسخه‌دار گراف/جست‌وجو با سقف traversal

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.9% پورتال و ingestion.
- p95 جست‌وجوی معمول زیر 200ms؛ impact query با سقف عمق زیر 2s.
- Lineage نسخه‌دار و freshness معمول زیر 5 دقیقه.

**فرض ظرفیت**

- R = جست‌وجوی dataset و impact query؛ W = رویداد فراداده و تغییر lineage. نسبت میانگین Read:Write برابر `5:1` و در پیک `8:3` است.
- RPS میانگین: `1,500 Read + 300 Write`. RPS پیک: `8,000 Read + 3,000 Write = 11,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «گراف چرخه‌دار و تغییر ACL یا نسخه در query» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| ایندکس search به‌عنوان تنها منبع | عملیات کمتر | تغییر و replay گراف قابل اثبات نیست | بررسی و کنار گذاشته شد |
| تمام مسیرها از پیش محاسبه شوند | query سریع | هزینه ترکیبی و چرخه رشد می‌کند | بررسی و کنار گذاشته شد |
| مخزن authoritative و projection نسخه‌دار گراف/جست‌وجو با سقف traversal | بازیابی و query کنترل‌شده | freshness و نیاز به نسخه هماهنگ | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**مخزن authoritative و projection نسخه‌دار گراف/جست‌وجو با سقف traversal**

Connectorها رویداد فراداده نسخه‌دار به ingestion می‌فرستند. Worker داده را نرمال و گراف lineage را upsert می‌کند؛ DB گراف یا adjacency index برای پیمایش و Search Index برای جست‌وجو انتخاب می‌شود. مخزن authoritative فراداده و ایندکس‌های مشتق با نسخه و replay هماهنگ می‌شوند. query با محدودیت عمق/تعداد node پاسخ می‌دهد.

**قرارداد API و مدل داده**

- API نمونه: `POST /metadata/events`، `GET /datasets?query=...`، `GET /datasets/{id}/impact?maxDepth=...`.
- داده‌ها: `Dataset(id, tenant, owner, classification, version)`، `LineageEdge(source_id, target_id, transformation_id, version)`، `PipelineRun(id, version, occurred_at)`، `MetadataEvent(id, source, timestamp)`.

**شرط صحت و مرز پذیرش**

پیمایش bounded باشد و نتیجه ناقص یا ممنوع آشکار شود.

**قرارداد اجرایی و مرز سازگاری**

graph snapshot و search projection باید از version مرجع مشخص ساخته شوند. query در عمق و تعداد edge محدود و در صورت پوشش ناقص با complete=false باشد. cursor به tenant و scope و graph revision متصل شود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — بازیابی و query کنترل‌شده.
- **هزینه و ریسک پذیرفته‌شده** — freshness و نیاز به نسخه هماهنگ.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: اگر Connector قطع شود، watermark آخرین دریافت نمایش داده می‌شود. رویداد دیررس نباید edge نسخه جدید را بازگرداند. ساخت مجدد index از داده authoritative ممکن است.
- امنیت: دسترسی tenant-aware، فیلتر طبقه‌بندی و عدم نمایش محتوای اصلی داده در metadata.
- پایش و اعتبارسنجی: freshness منابع، lag ingestion، تعداد edgeهای orphan، p95 impact query و completeness؛ آزمون چرخه گراف و تغییر Schema.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| گراف چرخه‌دار و تغییر ACL یا نسخه در query | پیمایش bounded باشد و نتیجه ناقص یا ممنوع آشکار شود |
| schema یا ACL پس از صفحه اول impact query عوض شود | صفحه بعد روی revision ثابت فقط در محدوده مجاز فعلی ادامه یابد یا cursor رد شود. مسیر ناقص قطعی اعلام نگردد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.9% پورتال و ingestion. p95 جست‌وجوی معمول زیر 200ms؛ impact query با سقف عمق زیر 2s. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

نمونه lineage با چرخه و پوشش ناقص را با مالکان dataset تطبیق دهید. ابتدا حالت مشورتی و پس از freshness/ACL gate، نمای پیش‌فرض.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

نمای graph/search را به نسخه سازگار سالم برگردانید و replay را ادامه دهید.

## 8. Review Trigger — شرایط بازنگری

رشد query ناقص به علت بودجه یا lag. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](49-data-governance-and-lineage-README.md)

</div>
