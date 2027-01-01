<div dir="rtl">

# 08 — Video Streaming Platform

**پلتفرم پردازش و پخش ویدئو** — پردازش غیرهم‌زمان و تحویل محتوا

## صورت مسئله

کاربران ویدئو را بارگذاری می‌کنند. سامانه باید فایل‌های بزرگ را اعتبارسنجی، به کیفیت‌های مختلف تبدیل و برای پخش تطبیقی منتشر کند. بینندگان ویدئو را از طریق CDN دریافت می‌کنند و تولیدکننده وضعیت پردازش را می‌بیند.

### نیازمندی‌های عملکردی

- بارگذاری چندبخشی و ثبت Asset
- Transcoding چند کیفیت و ایجاد manifest
- انتشار ویدئوی آماده و مدیریت وضعیت پردازش
- پخش با URL محدودشده و گزارش خطا

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۱۰٬۰۰۰ بارگذاری در روز و ۱۰۰٬۰۰۰ بیننده هم‌زمان
- شکست تبدیل یک کیفیت با Retry بازیابی شود و ویدئو ناقص منتشر نشود

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Transcode Worker`، Class Diagram برای `Transcode Engine`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Video Streaming Platform](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Video Creator | Person | بارگذاری ویدئو |
| Viewer | Person | تماشای ویدئو |
| Video Streaming Platform | Software System | پلتفرم پردازش و پخش ویدئو |
| CDN | External System | تحویل محتوا |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Video Creator | Video Streaming Platform | Uploads and tracks videos |
| 2 | Viewer | Video Streaming Platform | Streams published video |
| 3 | Video Streaming Platform | CDN | Publishes video content |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Video Streaming Platform](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Video Web App | React SPA | رابط بارگذاری و پخش |
| Media API | Spring Boot | مدیریت Asset |
| Media Database | PostgreSQL | ذخیره وضعیت |
| Transcode Queue | Kafka Topics | صف تبدیل |
| Transcode Worker | Media Worker | تبدیل ویدئو |
| Media Object Store | S3-compatible | مخزن فایل |

**دلیل انتخاب معماری:** فایل اصلی در Object Store ذخیره می‌شود. Media API کارهای تبدیل را به صف می‌فرستد و Workerها کیفیت‌های مستقل تولید می‌کنند. نتیجه فقط پس از تکمیل کیفیت‌های لازم و ثبت manifest منتشر می‌شود؛ CDN فایل‌های immutable را کش می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Video Creator | Video Web App | Browser |
| 2 | Viewer | Video Web App | Browser |
| 3 | Video Web App | Media API | Asset operations / HTTPS |
| 4 | Media API | Media Database | SQL |
| 5 | Media API | Media Object Store | Upload / signed HTTPS |
| 6 | Media API | Transcode Queue | Enqueues durable jobs / Kafka |
| 7 | Transcode Worker | Transcode Queue | Consumes |
| 8 | Transcode Worker | Media Object Store | Read / write objects |
| 9 | Transcode Worker | Media Database | Updates renditions |
| 10 | Video Web App | CDN | Streams HLS / HTTPS |
| 11 | CDN | Media Object Store | Fetches origin / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Transcode Worker`.

</div>

![C3 — Video Streaming Platform](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Transcode Consumer | Kafka Client | مصرف کار |
| Transcode Coordinator | Java | هماهنگی تبدیل |
| Transcode Engine | FFmpeg Adapter | تولید کیفیت |
| Rendition Repository | Java | ثبت خروجی |
| Media Storage Adapter | S3 SDK | دسترسی فایل |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Transcode Consumer | Transcode Queue | Consumes |
| 2 | Transcode Consumer | Transcode Coordinator | Executes job |
| 3 | Transcode Coordinator | Transcode Engine | Encodes rendition |
| 4 | Transcode Coordinator | Rendition Repository | Records status |
| 5 | Transcode Coordinator | Media Storage Adapter | Reads source and writes output |
| 6 | Rendition Repository | Media Database | SQL |
| 7 | Media Storage Adapter | Media Object Store | HTTPS |

### جریان اصلی پردازش

1. Media API پس از ثبت Asset و بارگذاری فایل در Object Store، کارهای تبدیل پایدار را ایجاد می‌کند.
2. Transcode Worker کیفیت‌های تعریف‌شده را مستقل از هم تولید می‌کند و خروجی هر rendition را با شناسه پایدار ثبت می‌کند.
3. پس از تکمیل تمام کیفیت‌های الزامی، Manifest نسخه‌دار تولید و به‌صورت اتمیک فعال می‌شود.
4. بیننده از CDN فایل‌های immutable را دریافت می‌کند؛ خرابی کیفیت باعث Retry همان Job می‌شود، نه نمایش نسخه ناقص.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Transcode Engine`.

</div>

![C4 — Video Streaming Platform](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `TranscodeEngine` | class | اجرای تبدیل کیفیت |
| `EncoderAdapter` | interface | قرارداد مبدل |
| `RenditionJob` | class | کار تبدیل |
| `TranscodeResult` | class | خروجی و شواهد |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Video Streaming Platform](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `MEDIA_ASSET` | فایل منبع |
| `RENDITION` | کیفیت تبدیل |
| `TRANSCODE_JOB` | کار تبدیل |
| `MANIFEST_VERSION` | نسخه پخش |

**قیدهای مهم داده:** جفت asset_id و profile در RENDITION یکتا است. نسخه manifest تنها پس از ثبت موفق خروجی‌های الزامی فعال می‌شود. Jobهای معلق به‌صورت پایدار ثبت می‌شوند؛ انتشار Kafka با Outbox یا بازیابی Job ثبت‌شده انجام می‌شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | Worker بر اساس backlog و ظرفیت GPU/CPU |
| Reliability | Job پایدار و Retry مستقل هر rendition |
| Performance | CDN، پخش HLS و فایل‌های chunk شده |
| Security | signed URLs و کنترل مالکیت Asset |
| Consistency | انتشار اتمیک نسخه manifest پس از آماده‌شدن خروجی‌ها |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** تبدیل کیفیت 1080p شکست می‌خورد ولی 720p آماده است.
- **تصمیم معماری و trade-off:** نسخه manifest فقط طبق سیاست کیفیت الزامی منتشر می‌شود؛ Retry مستقل کیفیت و عدم افشای نسخه ناقص ضروری است.
- **اعتبارسنجی پیش از بهره‌برداری:** تست قطع Worker، بارگذاری چندبخشی و تغییر manifest هم‌زمان با پخش.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Asynchronous Transcoding with Atomic Manifest Publication](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
