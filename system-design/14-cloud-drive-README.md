<div dir="rtl">

# 14 Cloud Drive

[ADR-0001 — سند تصمیم معماری](14-cloud-drive-ADR.md)

**سطح ۲ — متوسط و سرویس‌های سازمانی**

**سامانه فضای ذخیره ابری و همگام‌سازی فایل**

کاربران بتوانند فایل شخصی بارگذاری، پوشه‌بندی، نسخه‌بندی و از چند دستگاه فایل‌هایشان را دانلود کنند. اشتراک فایل باید محدود و قابل لغو باشد و بارگذاری ناقص بعد از قطعی اینترنت ادامه پیدا کند.

**Functional Requirements**

- بارگذاری multipart و بازیابی فایل یا نسخه قدیمی.
- فهرست پوشه‌ها، جابه‌جایی، تغییر نام و حذف نرم.
- همگام‌سازی تغییرات با cursor و تشخیص تعارض نسخه.
- ایجاد دسترسی محدود و قابل لغو برای کاربر یا لینک اشتراک.

**Non-Functional Requirements / SLO**

- 99.95٪ دسترس‌پذیری عملیات metadata و p95 آن زیر 200ms؛ سرعت انتقال فایل با throughput سنجیده شود.
- نسخه تأییدشده نباید به علت آپلود ناقص تغییر کند. داده metadata و blob نهایی با ثبت manifest معتبر به هم مرتبط شوند.

**Traffic & Capacity — Read/Write Ratio**

- Read برابر آغاز دانلود و Write برابر تکمیل یک نسخه بارگذاری است. نسبت میانگین 10:1، معادل 500 دانلود و 50 نسخه در ثانیه؛ اوج 2,000 و 200. مرور پوشه‌ها جدا اندازه‌گیری می‌شود.
- متوسط نسخه 2MB: `50 × 86,400 × 2,000,000 = 8.64 TB/day` داده فایل. metadata متوسط 400B، برابر 1.728 GB/day است. با 90 روز نگه‌داری حدود 777.6 TB حجم منطقی blob، قبل از replication و dedup ایجاد می‌شود.
- پهنای باند data plane در اوج با فایل متوسط 2MB، دانلود `2,000 × 2 MB = 4,000 MB/s` و بارگذاری `200 × 2 MB = 400 MB/s` است. جداگانه، با یک پاسخ دریافت مجوز و یک درخواست تکمیل نسخه 1KB در هر عملیات، سهم همین APIها در control plane حدود 2 و 0.2 MB/s است؛ فراخوانی‌های multipart و فهرست فایل جدا محاسبه می‌شوند.

**API & Data Model**

- `POST /uploads`، `POST /uploads/{id}/complete`، `GET /files/{id}/download` (پس از بررسی مجوز).
- `File(id, owner_id, parent_id, current_version)`، `FileVersion(id, file_id, checksum, object_key, size)` و `ShareGrant(file_id, subject_id, expires_at)`.

**Proposed Architecture**

- سرویس metadata در SQL مالکیت و ساختار پوشه را ثبت می‌کند. کلاینت با URL امضاشده محدود مستقیماً فایل را به Object Storage ارسال می‌کند.
- پس از بررسی اندازه و checksum، نسخه فایل اتمیک ثبت می‌شود. رویداد تغییر برای sync کلاینت‌ها منتشر می‌شود. فایل immutable در CDN خصوصی با URL کوتاه‌عمر قابل دریافت است.

**Reliability / Security / Observability / Trade-off**

- upload ناقص با lifecycle پاک‌سازی می‌شود. commit نسخه با expected_version و تعارض پاسخ کنترل می‌شود. رمزنگاری، محدودیت سهمیه و بررسی revocation برای URL لازم است.
- نرخ upload شکست‌خورده، orphan blob، هزینه egress و زمان بازیابی را می‌سنجیم.

**Technical Team Lead Follow-up:** آیا dedup جهانی انتخاب مناسبی است؟ ابتدا dedup در مرز tenant را ارزیابی می‌کنیم؛ صرفه اقتصادی، پیچیدگی reference count و خطر افشای وجود فایل میان کاربران باید سنجیده شوند.

[بازگشت به فهرست](README.md)

</div>
