<div dir="rtl">

# 46 Backup and Disaster Recovery

[ADR-0001 — سند تصمیم معماری](46-backup-and-disaster-recovery-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**هماهنگ‌سازی پشتیبان‌گیری و بازیابی بحران — تمرکز: RPO، RTO و بازیابی قابل اثبات**

**صورت مسئله:** سازمان تعداد زیادی دیتابیس و مخزن فایل در چند منطقه دارد. سامانه باید سیاست backup، نسخه دوردست، checksum و آزمون restore را مدیریت کند و بازیابی مجاز را پیگیری کند.

**Functional Requirements**

- ثبت منبع، اولویت، schedule و retention.
- اجرای backup و ثبت نسخه رمزنگاری‌شده دوردست.
- اعتبارسنجی checksum و اجرای restore drill.
- گزارش RPO/RTO و مدیریت بازیابی تأییدشده.

**Non-Functional Requirements / SLO**

- Availability هدف 99.9% Control Plane.
- RPO هدف 15 دقیقه و RTO هدف 60 دقیقه برای منابع اولویت بالا.
- نسخه معتبر قبلی تا تأیید نسخه جایگزین حذف نشود؛ drill دوره‌ای.

**Traffic & Capacity — Read/Write Ratio**

- R = مشاهده سیاست، وضعیت نسخه و گزارش؛ W = metadata عملیات backup/restore. نسبت میانگین Read:Write برابر `5:1` و در پیک `4:1` است.
- RPS میانگین: `100 Read + 20 Write`. RPS پیک: `600 Read + 150 Write = 750` عملیات در ثانیه.
- با فرض 20 رخداد یا رکورد پایدار در ثانیه و 1,200 B داده منطقی برای هر مورد، حجم روزانه `20 × 86,400 × 1,200 ≈ 2.074 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload متادیتا در پیک: `600 × 1,800 + 150 × 600 = 1.17 MB/s`. میانگین انتقال خام 10 TB/day تقریباً 115.74 MB/s است و پیک انتقال، کپی دوردست و compression جدا محاسبه می‌شوند.
- نگهداری: 365 روز متادیتا؛ فرض کنید 10 TB داده تغییرکرده روزانه در data plane و 30 روز retention افزایشی. ویژگی بار: بار اصلی انتقال snapshotهاست و از RPS متادیتا جدا محاسبه می‌شود.

**API & Data Model**

- API نمونه: `POST /backup-policies`، `GET /backup-copies?resourceId=...`، `POST /restore-jobs`.
- داده‌ها: `DataResource(id, region, priority)`، `BackupPolicy(resource_id, schedule, retention)`، `BackupJob(policy_id, scheduled_at, state)`، `BackupCopy(job_id, object_key, checksum, region)`، `RestoreJob(copy_id, target_ref, state)`.

**Proposed Architecture**

Control Plane زمان‌بندی را در DB پایدار ثبت می‌کند. Workerها snapshot افزایشی/کامل منابع را به Vault دوردست immutable منتقل و checksum را بررسی می‌کنند. Restore Worker با مجوز مشخص نسخه معتبر را به محیط آزمایشی یا مقصد مجاز بازمی‌گرداند. متادیتای سامانه و کلیدهای رمزنگاری در ناحیه مستقل قابل بازیابی نگهداری می‌شوند.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: اگر جدیدترین نسخه خراب است، نسخه تاییدشده قبلی انتخاب می‌شود. بحران منطقه باید تمرین شود و مسئول تایید بازیابی، وابستگی‌ها و ترتیب restore از قبل مشخص باشند.
- امنیت: کلید جدا از Vault، least privilege، مجوز restore، محافظت از حذف backup و audit.
- پایش و اعتبارسنجی: آمار backup ناموفق، سن آخرین نسخه معتبر، نتیجه drill و RTO واقعی؛ تست بازیابی کامل به جای صرف بررسی سبز بودن Job.

**Technical Team Lead Follow-up:** کدام‌یک کافی است: وجود فایل backup یا موفقیت restore؟

پاسخ پیشنهادی: وجود فایل تنها نشان می‌دهد داده‌ای ذخیره شده است. checksum، بازیابی آزمایشی و اندازه‌گیری RPO/RTO قابلیت بازیابی را ثابت می‌کنند.

[بازگشت به فهرست](README.md)

</div>
