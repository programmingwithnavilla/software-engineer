<div dir="rtl">

# 19 — Multi Region Backup and Recovery

**سامانه هماهنگ‌سازی پشتیبان‌گیری و بازیابی چندمنطقه‌ای** — قابلیت بازیابی و مدیریت بحران

## صورت مسئله

شرکت ده‌ها سرویس حیاتی و مخزن داده در چند منطقه دارد. سامانه مرکزی باید سیاست پشتیبان‌گیری را اجرا، نسخه رمزنگاری‌شده را در منطقه دیگر نگه‌داری و امکان آزمایش بازیابی و گزارش RPO/RTO را فراهم کند.

### نیازمندی‌های عملکردی

- ثبت منابع و سیاست backup شامل زمان‌بندی و retention
- اجرای Job پشتیبان‌گیری و انتقال نسخه دوردست
- اعتبارسنجی checksum و آزمایش restore
- مدیریت بازیابی مجاز و گزارش وضعیت

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: RPO حداکثر ۱۵ دقیقه و RTO حداکثر ۶۰ دقیقه برای منابع اولویت بالا
- آزمون بازیابی خودکار و عدم حذف نسخه معتبر قبل از تایید نسخه جایگزین الزامی است

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Restore Worker`، Class Diagram برای `Backup Integrity Verifier`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Multi Region Backup and Recovery](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Platform Operator | Person | مدیریت پشتیبان |
| Multi Region Backup and Recovery | Software System | سامانه هماهنگ‌سازی پشتیبان‌گیری و بازیابی چندمنطقه‌ای |
| Production Data Resources | External System | منبع داده |
| Restore Target Environment | External System | محیط بازیابی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Platform Operator | Multi Region Backup and Recovery | Manages backup and recovery |
| 2 | Multi Region Backup and Recovery | Production Data Resources | Reads snapshots |
| 3 | Multi Region Backup and Recovery | Restore Target Environment | Restores approved version |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Multi Region Backup and Recovery](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Recovery Console | React SPA | رابط مدیریت |
| Backup Control API | Spring Boot | مدیریت سیاست |
| Backup Metadata DB | PostgreSQL | متادیتا |
| Backup Worker | Java Worker | تهیه نسخه پشتیبان |
| Backup Vault | Immutable Object Store | مخزن پشتیبان |
| Restore Worker | Java Worker | بازیابی نسخه |

**دلیل انتخاب معماری:** Backup Control API سیاست‌ها را ثبت می‌کند و Scheduler اجرای due را آغاز می‌کند. Backup Worker snapshot منبع را از طریق adapter می‌گیرد و به Vault چندمنطقه‌ای انتقال می‌دهد. Restore Worker بازیابی را در مقصد آزمایشی یا تأییدشده انجام می‌دهد؛ رسیدن به RPO/RTO با drill اندازه‌گیری می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Platform Operator | Recovery Console | Browser |
| 2 | Recovery Console | Backup Control API | Config / restore / HTTPS |
| 3 | Backup Control API | Backup Metadata DB | Policies and jobs / SQL |
| 4 | Backup Worker | Backup Metadata DB | Claims scheduled jobs |
| 5 | Backup Worker | Production Data Resources | Reads snapshots / provider API |
| 6 | Backup Worker | Backup Vault | Uploads encrypted backup / HTTPS |
| 7 | Restore Worker | Backup Metadata DB | Claims authorized restore |
| 8 | Restore Worker | Backup Vault | Reads backup / HTTPS |
| 9 | Restore Worker | Restore Target Environment | Restores / provider API |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Restore Worker`.

</div>

![C3 — Multi Region Backup and Recovery](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Restore Job Poller | Java | برداشت کار بازیابی |
| Restore Coordinator | Java | هماهنگی بازیابی |
| Backup Integrity Verifier | Java | اعتبارسنجی نسخه |
| Restore Repository | Java | ثبت وضعیت |
| Vault Adapter | Object SDK | خواندن نسخه |
| Restore Target Adapter | Provider SDK | بازیابی در مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Restore Job Poller | Restore Coordinator | Starts authorized restore |
| 2 | Restore Coordinator | Vault Adapter | Reads backup |
| 3 | Vault Adapter | Backup Vault | HTTPS |
| 4 | Restore Coordinator | Backup Integrity Verifier | Checks integrity |
| 5 | Restore Coordinator | Restore Repository | Records progress and outcome |
| 6 | Restore Repository | Backup Metadata DB | SQL |
| 7 | Restore Coordinator | Restore Target Adapter | Restores version |
| 8 | Restore Target Adapter | Restore Target Environment | Provider API |

### جریان اصلی پردازش

1. Backup Control API سیاست، RPO/RTO هدف و زمان‌بندی را ثبت می‌کند و Job پشتیبان یکتا ایجاد می‌شود.
2. Backup Worker Snapshot منبع را از طریق adapter می‌گیرد و نسخه رمزنگاری‌شده را در Backup Vault چندمنطقه‌ای ثبت می‌کند.
3. Restore Worker کار تأیید یا بازیابی مجاز را claim می‌کند و Backup Integrity Verifier داده نسخه منتخب را بررسی می‌کند.
4. در صورت اعتبار و مجوز، نسخه در مقصد آزمایشی یا تأییدشده بازیابی و زمان، نتیجه و شواهد اندازه‌گیری ثبت می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Backup Integrity Verifier`.

</div>

![C4 — Multi Region Backup and Recovery](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `BackupIntegrityVerifier` | class | اعتبارسنجی نسخه |
| `ChecksumCalculator` | interface | محاسبه checksum |
| `BackupCopy` | class | فراداده نسخه |
| `VerifyResult` | class | نتیجه اعتبارسنجی |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Multi Region Backup and Recovery](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `DATA_RESOURCE` | منبع داده |
| `BACKUP_POLICY` | سیاست پشتیبان |
| `BACKUP_JOB` | اجرای پشتیبان |
| `BACKUP_COPY` | نسخه پشتیبان |
| `RESTORE_JOB` | اجرای بازیابی |

**قیدهای مهم داده:** جفت policy_id و scheduled_at یکتا است. نسخه backup پس از تایید checksum معتبر می‌شود. RPO و RTO هدف هستند و با آزمون بازیابی سنجیده می‌شوند.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | تکثیر بین منطقه‌ای، checksum و آزمون بازیابی واقعی |
| Security | رمزنگاری، کلید جداگانه، least privilege و تایید restore |
| Availability | Control Plane مستقل از منطقه منبع و صف اجرا پایدار |
| Recoverability | اندازه‌گیری RPO/RTO بر اساس snapshot و drill |
| Integrity | نسخه immutable و retention با کنترل مجاز |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** منطقه تولید کاملاً از دسترس خارج شده و آخرین نسخه backup خراب است.
- **تصمیم معماری و trade-off:** نسخه‌های تاییدشده چندمنطقه‌ای نگهداری می‌شوند؛ انتخاب نسخه معتبر قبلی و بازیابی با مجوز انسانی/سیاست تعریف‌شده انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** drill خرابی منطقه، restore از نسخه دوردست و اندازه‌گیری RPO/RTO.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Verified Immutable Multi-region Backups](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
