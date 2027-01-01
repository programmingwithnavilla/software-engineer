<div dir="rtl">

# 49 Data Governance and Lineage

[ADR-0001 — سند تصمیم معماری](49-data-governance-and-lineage-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**پلتفرم حاکمیت داده و Lineage سازمانی — تمرکز: فراداده گرافی، نسخه و دسترسی**

**صورت مسئله:** یک سازمان هزاران جدول، pipeline و داشبورد دارد. سامانه حاکمیت داده باید منبع و مقصد هر داده، روابط lineage، مالک، طبقه‌بندی حساسیت و نسخه تغییرات را ثبت کند تا پیش از تغییر Schema تأثیر آن مشخص شود.

**Functional Requirements**

- دریافت فراداده از سیستم‌های متصل و pipelineها.
- ثبت مالک، طبقه‌بندی و روابط منبع به مقصد.
- جست‌وجوی dataset و تحلیل impact downstream/upstream.
- ثبت نسخه، تغییرات و کنترل مشاهده فراداده حساس.

**Non-Functional Requirements / SLO**

- Availability هدف 99.9% پورتال و ingestion.
- p95 جست‌وجوی معمول زیر 200ms؛ impact query با سقف عمق زیر 2s.
- Lineage نسخه‌دار و freshness معمول زیر 5 دقیقه.

**Traffic & Capacity — Read/Write Ratio**

- R = جست‌وجوی dataset و impact query؛ W = رویداد فراداده و تغییر lineage. نسبت میانگین Read:Write برابر `5:1` و در پیک `8:3` است.
- RPS میانگین: `1,500 Read + 300 Write`. RPS پیک: `8,000 Read + 3,000 Write = 11,000` عملیات در ثانیه.
- با فرض 300 رخداد یا رکورد پایدار در ثانیه و 1,800 B داده منطقی برای هر مورد، حجم روزانه `300 × 86,400 × 1,800 ≈ 46.656 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 3,000 B خروجی Read و 1,000 B ورودی Write، حدود `8,000 × 3,000 + 3,000 × 1,000 = 27 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 180 روز history آنلاین و آرشیو تغییرات. ویژگی بار: پیمایش گراف در روابط پراتصال و ورود batch بزرگ فراداده.

**API & Data Model**

- API نمونه: `POST /metadata/events`، `GET /datasets?query=...`، `GET /datasets/{id}/impact?maxDepth=...`.
- داده‌ها: `Dataset(id, tenant, owner, classification, version)`، `LineageEdge(source_id, target_id, transformation_id, version)`، `PipelineRun(id, version, occurred_at)`، `MetadataEvent(id, source, timestamp)`.

**Proposed Architecture**

Connectorها رویداد فراداده نسخه‌دار به ingestion می‌فرستند. Worker داده را نرمال و گراف lineage را upsert می‌کند؛ DB گراف یا adjacency index برای پیمایش و Search Index برای جست‌وجو انتخاب می‌شود. مخزن authoritative فراداده و ایندکس‌های مشتق با نسخه و replay هماهنگ می‌شوند. query با محدودیت عمق/تعداد node پاسخ می‌دهد.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: اگر Connector قطع شود، watermark آخرین دریافت نمایش داده می‌شود. رویداد دیررس نباید edge نسخه جدید را بازگرداند. ساخت مجدد index از داده authoritative ممکن است.
- امنیت: دسترسی tenant-aware، فیلتر طبقه‌بندی و عدم نمایش محتوای اصلی داده در metadata.
- پایش و اعتبارسنجی: freshness منابع، lag ingestion، تعداد edgeهای orphan، p95 impact query و completeness؛ آزمون چرخه گراف و تغییر Schema.

**Technical Team Lead Follow-up:** چرا نبود lineage به معنی نبود وابستگی نیست؟

پاسخ پیشنهادی: ممکن است Connector stale یا داده ناقص باشد. نتیجه impact باید freshness و coverage را نمایش دهد و در تصمیم حساس نیاز به بررسی تکمیلی دارد.

[بازگشت به فهرست](README.md)

</div>
