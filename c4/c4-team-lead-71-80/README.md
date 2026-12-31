<div dir="rtl">

# ۱۰ تمرین پیشرفتهٔ طراحی معماری C4 و ADR (۷۱ تا ۸۰)

برای تمرین مصاحبهٔ Senior و Technical Team Lead، ابتدا صورت مسئله را بخوانید و شرط صحت را روی یک مثال نقض بیازمایید. سپس مسیر درخواست در نمودارها و دلیل انتخاب معماری در ADR را با پاسخ خود مقایسه کنید.

[تمرین‌های ۱ تا ۲۰](../c4-team-lead-20/README.md) · [تمرین‌های ۲۱ تا ۴۰](../c4-team-lead-21-40/README.md) · [تمرین‌های ۴۱ تا ۷۰](../c4-team-lead-41-70/README.md) · [فهرست C4](../README.md)

## فهرست تمرین‌ها

| شماره | سؤال و پاسخ C4 | موضوع فنی | سند تصمیم معماری (ADR) |
| --- | --- | --- | --- |
| 71 | [موتور اجرای توزیع‌شدهٔ SQL](71-distributed-sql/README.md) | Stage retry · Shuffle commit | [ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](71-distributed-sql/ADR.md) |
| 72 | [انتشار یکپارچهٔ کاشی‌های نقشه](72-map-tile-releases/README.md) | Immutable tiles · Atomic cutover | [فهرست تغییرناپذیر کاشی‌ها با اشاره‌گر فعال نسخه‌دار](72-map-tile-releases/ADR.md) |
| 73 | [همگام‌سازی آفلاین گزارش‌های میدانی](73-offline-field-sync/README.md) | Causal edits · Tombstones | [ادغام در سطح فیلد با نسخهٔ مبنا و صف حل تعارض](73-offline-field-sync/ADR.md) |
| 74 | [انتساب نتایج آزمایش‌های A/B](74-experiment-attribution/README.md) | Exposure deduplication · Late events | [بازمحاسبهٔ سهم کاربر و انتشار گزارش نسخه‌دار](74-experiment-attribution/ADR.md) |
| 75 | [کنفرانس ویدیویی زنده با SFU](75-live-conferencing-sfu/README.md) | Simulcast · Receiver budget | [ارسال انتخابی لایه‌ها در SFU با بودجهٔ مستقل گیرنده](75-live-conferencing-sfu/ADR.md) |
| 76 | [به‌روزرسانی مرحله‌ای نرم‌افزار دستگاه‌ها](76-device-ota/README.md) | A/B slots · Health gates | [توقف خودکار هر موج بر اساس سلامت مدل و بازگشت محلی](76-device-ota/ADR.md) |
| 77 | [حل وابستگی بسته‌های نرم‌افزاری](77-dependency-resolution/README.md) | Constraint solving · Lockfile | [جست‌وجوی قطعی با انتشار قید، عقب‌گرد و ورودی ثابت](77-dependency-resolution/ADR.md) |
| 78 | [محاسبهٔ سقف روزانهٔ کرایهٔ حمل‌ونقل](78-transit-fare-capping/README.md) | Late taps · Daily cap | [بازمحاسبهٔ روز مسافر و ثبت اختلاف نسخه‌ها](78-transit-fare-capping/ADR.md) |
| 79 | [ردیابی تبار ستون‌ها و تحلیل اثر تغییر](79-column-lineage/README.md) | Versioned graph · Cycle detection | [پیمایش محدود روی نسخهٔ ثابت با مسیر شاهد و وضعیت پوشش](79-column-lineage/ADR.md) |
| 80 | [برچسب‌گذاری چندداوری و کنترل کیفیت داده](80-annotation-consensus/README.md) | Blind review · Consensus · Adjudication | [اکثریت کور با کنترل نمونه‌ای و داوری مستقل](80-annotation-consensus/ADR.md) |

## راهنمای مطالعهٔ نمودارها

- **C1** مرز سامانه و تعامل آن با کاربران و سامانه‌های بیرونی را نشان می‌دهد.
- **C2** برنامه‌ها و مخازن داده را نمایش می‌دهد. کادر سبز در C3 باز می‌شود.
- **C3** اجزای داخلی یک Container را نشان می‌دهد. کادر سبز موضوع مدل کلاس‌های C4 است.
- **C4** ورودی، عملیات و خروجی تصمیم اصلی را در سطح کد نشان می‌دهد.
- **ERD** روابط مدل منطقی، کلیدها و تعداد مجاز رکوردهای وابسته را مشخص می‌کند.

هر پوشه شامل پاسخ، ADR مستقل و پنج تصویر PNG به همراه فایل‌های DOT قابل ویرایش با Graphviz است. شمارهٔ پیکان‌ها در سه سطح اول با ردیف‌های جدول ارتباط‌ها تطبیق دارد. مرز خط‌چین در C2 و C3 محدودهٔ مورد بررسی را جدا می‌کند.

اعداد ظرفیت، سیاست‌های دامنه و SLOها فرض تمرین‌اند. وضعیت ADRها تا اجرای آزمون‌های پذیرش پیشنهادی باقی می‌ماند.

</div>
