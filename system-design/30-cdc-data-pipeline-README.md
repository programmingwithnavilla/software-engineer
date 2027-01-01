<div dir="rtl">

# 30 CDC Data Pipeline

[ADR-0001 — سند تصمیم معماری](30-cdc-data-pipeline-ADR.md)

**سطح ۳ — پیشرفته و سیستم توزیع‌شده**

**خط لوله تغییرات داده:** سازمان داده‌های چند دیتابیس عملیاتی را به مخزن تحلیلی منتقل می‌کند. تغییر، حذف و درج باید با حفظ ترتیب موردنیاز، قابلیت بازپخش و پشتیبانی از تغییر Schema به مقصد برسند.

**Functional Requirements**

- دریافت snapshot اولیه و ادامه تغییرات از offset پایدار منبع.
- پردازش درج، تغییر و حذف با Schema نسخه‌دار و نرمال‌سازی.
- نوشتن قابل تکرار در مقصد و نگهداری Checkpoint هر پارتیشن.
- مدیریت replay، داده ناسازگار و مشاهده وضعیت Pipeline.

**Non-Functional Requirements / SLO**

 p95 تأخیر انتقال کمتر از 30 ثانیه در حالت عادی. سرویس مدیریت با دسترس‌پذیری 99.95٪. پس از بازیابی مقصد، رویداد پذیرفته‌شده قابل بازپخش باشد. ترتیب بر اساس کلید یا پارتیشن حفظ می‌شود.

**Traffic & Capacity — Read/Write Ratio**

 میانگین 10,000 خواندن تحلیلی در ثانیه از مقصد و 5,000 رویداد CDC در ثانیه از منبع، نسبت Read:Write در workload تجاری برابر 2:1 است. فرض پیک 30,000 Read/s و 15,000 Write/s است. با پاسخ متوسط تحلیل 20KB و هر رویداد 1.2KB، پهنای باند منطقی پیک پاسخ مقصد 600MB/s و دریافت CDC حدود 18MB/s می‌شود؛ انتقال داخلی داده تبدیل‌شده بسته به Schema و فشرده‌سازی متفاوت است. حجم روزانه `5000 × 86400 × 1.2KB = 518.4GB` است. retention سه‌روزه Stream حدود 1.5552TB منطقی قبل از فشرده‌سازی و Replica دارد؛ رشد نهایی جدول تحلیلی به حذف‌ها و upsert وابسته است.

**API & Data Model**

 `POST /pipelines`، `GET /pipelines/{id}/lag` و `POST /pipelines/{id}/replay`. Pipeline، SchemaVersion، PartitionCheckpoint، QuarantinedEvent و TargetRecord. Checkpoint بر اساس pipeline و partition یکتا است و TargetRecord نسخه یا offset آخر را نگه می‌دارد.

**Proposed Architecture**

 CDC Connector snapshot و لاگ تغییرات را با offset منبع می‌خواند و در Kafka با کلید رکورد منتشر می‌کند. پردازشگر سازگاری Schema را بررسی و تبدیل می‌کند. تغییر در مقصد با upsert/delete و کنترل نسخه اعمال می‌شود. Checkpoint پس از تأیید موفق مقصد جلو می‌رود. رویداد ناسازگار طبق سیاست، متوقف یا قرنطینه می‌شود.

**Reliability / Security / Observability / Trade-off**

 ثبت Checkpoint پس از مقصد ممکن است هنگام crash باعث تحویل تکراری شود؛ نویسنده مقصد باید idempotent باشد. برای تراکنش چندرکوردی، اگر اتمیک بودن مقصد الزام باشد به envelope تراکنش و commit مقصد نیاز است. دسترسی Connector فقط به منابع ضروری محدود می‌شود. lag هر پارتیشن، schema errors و quarantine size اندازه‌گیری می‌شوند.

**Technical Team Lead Follow-up:** در تغییر Schema ناسازگار چه می‌کنید؟ Schema Registry، قرارداد سازگاری، هشدار مالک داده و تصمیم آگاهانه درباره توقف یا قرنطینه نیاز است؛ داده ناقص نباید بدون علامت به گزارش حساس برسد.

[بازگشت به فهرست](README.md)

</div>
