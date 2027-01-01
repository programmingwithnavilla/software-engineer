<div dir="rtl">

# ADR-0001 — Content-addressed artifacts with guarded garbage collection

**29 — Software Artifact Registry**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Artifact Registry و Storage (نقش پیشنهادی)
- **Scope** — `Registry API` / `Reference Guard`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

تیم‌ها image، package و artifact نسخه‌دار منتشر می‌کنند. سیستم باید upload/download حجیم، tag، metadata، provenance و سیاست نگهداری را پشتیبانی کند.

**مسئله تصمیم** — blob immutable بر digest و manifest تراکنشی با GC دو مرحله‌ای

## 2. Decision Drivers — معیارهای تصمیم

- Availability pull metadata هدف 99.99%. p95 زیر 150ms.
- Availability شروع push 99.9%. throughput انتقال blob جداگانه پایش شود.
- Artifact تأییدشده از digest و size مورد انتظار انحراف نداشته باشد.
- بار پیک تمرینی 21,000 Read/s برای manifest/tag lookup و مجوز download و 1,500 Write/s برای ثبت رخداد متادیتای upload/tag/scan.

در این تصمیم، صحت رفتار در آزمون «رقابت ثبت manifest با GC روی blob مشترک» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| نام فایل به‌عنوان شناسه | خواندن ساده | بازنویسی محتوا با همان نام integrity را می‌شکند | بررسی و کنار گذاشته شد |
| حذف blob به محض حذف یک tag | فضای کم | manifest دیگر ممکن است به همان blob متکی باشد | بررسی و کنار گذاشته شد |
| blob immutable بر digest و manifest تراکنشی با GC دو مرحله‌ای | dedup و pull قابل بازرسی | نیاز به کنترل reference و grace period | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**blob immutable بر digest و manifest تراکنشی با GC دو مرحله‌ای**

Registry API metadata را در DB ثبت می‌کند. client از signed URL در blob store با multipart upload استفاده می‌کند. Verify Worker digest و size را تصدیق می‌کند. manifest در تراکنش بعد از آماده بودن blobها ثبت می‌شود. Pull Cache براساس digest محتوا را cache می‌کند. Mark-and-Sweep تنها پس از grace period و بررسی دوباره reference حذف می‌کند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

manifest فقط به blob READY اشاره می‌کند. tag با CAS و digest ثابت منتشر می‌شود. GC هنگام حذف فیزیکی reference و pin را مجدداً بررسی می‌کند.

`POST /uploads`، `POST /uploads/{id}:complete`، `GET /repositories/{repo}/manifests/{ref}`، `PUT /repositories/{repo}/tags/{tag}` با `If-Match`.

**شرط صحت و مرز پذیرش**

manifest dangling ایجاد نشود و pull digest را تأیید کند.

**قرارداد اجرایی و مرز سازگاری**

بررسی reference قبل از delete فیزیکی باید در metadata با علامت DELETING و جلوگیری از ثبت ارجاع تازه هماهنگ شود. pinهای pull باید تا پایان مهلت دسترسی معتبر بمانند و blob پس از tombstone GC دوباره publish شود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — dedup و pull قابل بازرسی.
- **هزینه و ریسک پذیرفته‌شده** — نیاز به کنترل reference و grace period.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | upload ناقص state موقت دارد و expiration می‌خورد. tag mutable با CAS عوض می‌شود. deployment بر digest pin شود. GC با lock/version و دوباره‌خوانی reference جلوی حذف blob در حال publish را بگیرد. |
| Security / Privacy | namespace ACL، توکن کوتاه‌عمر، اعتبارسنجی provenance و scope دانلود. dedup بین tenantها نباید امکان probe وجود blob خصوصی را فراهم کند. |
| Observability / Testing | pull latency، origin egress، digest mismatch، orphan age و scan lag. تست upload ناقص، هم‌زمانی publish و GC، restore متادیتا. |
| Scalability / Trade-off | dedup بر digest هزینه ذخیره را کاهش می‌دهد. shared storage نیازمند کنترل مالکیت reference و سیاست tenant isolation است. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| رقابت ثبت manifest با GC روی blob مشترک | manifest dangling ایجاد نشود و pull digest را تأیید کند |
| Crash پس از علامت DELETING و قبل از حذف فیزیکی هم‌زمان با publish manifest | ثبت manifest جدید به blob در حال حذف رد یا پس از بازیابی و verify دوباره مجاز شود. هیچ ارجاع dangling ثبت نشود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability pull metadata هدف 99.99%. p95 زیر 150ms. Availability شروع push 99.9%. throughput انتقال blob جداگانه پایش شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

قرارداد artifact با CI و تیم امنیت را تعریف کنید. ابتدا registry با read-through cache، سپس GC در حالت dry-run و بعد حذف کنترل‌شده.

ابتدا GC را report-only اجرا و فهرست حذف کاندید را با manifest/tag/pin تطبیق دهید. حذف فیزیکی را پس از grace و تست race روی namespace آزمایشی فعال کنید.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

GC را متوقف، خواندن manifestهای معتبر را ادامه و نسخه قبلی API را با schema سازگار deploy کنید.

## 8. Review Trigger — شرایط بازنگری

تعداد orphanها و زمان GC نسبت به budget ذخیره. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
