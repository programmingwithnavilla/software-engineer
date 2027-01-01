<div dir="rtl">

# ADR-057 — Object Storage vs Database BLOB

**انتخاب Object Storage برای فایل**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پلتفرم داده و تحلیل
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کاربران فایل چندمگابایتی یا ویدیو بارگذاری می‌کنند و نگهداری binary در SQL backup و throughput API را سنگین می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

اندازه/تعداد object، دسترسی immutable، durability، cost، metadata consistency و authorization.

## 3. Decision — چرا این انتخاب؟

Object Storage برای blobهای بزرگ و immutable، همراه metadata تراکنشی در DB و direct signed upload/download انتخاب شود. انتشار نسخه فقط پس از verify object.

## 4. Consequences — مزایا و معایب

### مزایا

- جدا شدن data plane فایل از API و DB
- مدیریت ظرفیت و فایل بزرگ قابل مقیاس

### معایب و هزینه‌ها

- دو مرز ذخیره و احتمال orphan
- URL مجوزدار، versioning و GC پیچیده

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| BLOB در DB رابطه‌ای | تراکنش metadata/blob یکجا | backup و replication حجیم |
| Filesystem مشترک | فراخوانی ساده فایل | مدیریت ظرفیت، HA و access multi-node |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Upload ID، checksum، size، object version و commit pointer تعریف شود. فایل ناقص quarantine و orphan بعد از grace و recheck پاک شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع upload قبل از commit و تلاش دوباره complete | نسخه کامل قبلی سالم بماند و pointer فقط به object تأییدشده اشاره کند. orphan پس از مهلت پاک شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر فایل‌ها کوچک و تراکنش اتمیک metadata/blob حیاتی است، BLOB ساده‌تر را با TCO واقعی بسنجید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 08 — Asynchronous Transcoding with Atomic Manifest Publication](../../c4/examples/08-video-streaming/ADR.md)
- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [C4 34 — Durable multipart completion with immutable manifests](../../c4/examples/34-object-storage-platform/ADR.md)
- [System Design 14 — Immutable file versions with multipart commit](../../system-design/14-cloud-drive-ADR.md)
- [System Design 24 — Immutable video renditions and manifest publication](../../system-design/24-video-streaming-ADR.md)
- [System Design 03 — Object-backed expiring paste with authorized metadata](../../system-design/03-paste-service-ADR.md)
- [System Design 08 — Quarantined uploads and short-lived authorized download](../../system-design/08-document-sharing-ADR.md)

## تصمیم‌های مرتبط

[011 — PostgreSQL](011-postgresql.md) · [018 — OpenSearch / Elasticsearch](018-search-engine.md) · [031 — Cache-Aside and Caching](031-cache-aside.md) · [037 — CDN and Edge Caching](037-cdn-edge-caching.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
