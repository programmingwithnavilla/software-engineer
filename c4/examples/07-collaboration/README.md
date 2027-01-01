<div dir="rtl">

# 07 — Collaborative Document Editing

**سامانه ویرایش هم‌زمان سند** — هم‌زمانی و سازگاری نهایی

## صورت مسئله

کاربران باید یک سند مشترک را هم‌زمان ویرایش کنند و تغییرات دیگران را در همان لحظه ببینند. کلاینت‌های موقتاً آفلاین بعد از اتصال باید عملیات ثبت‌شده خود را همگام کنند. نسخه‌های قبلی سند نیز قابل بازیابی باشند.

### نیازمندی‌های عملکردی

- ویرایش متن و همگام‌سازی عملیات
- کنترل دسترسی نویسنده و مشاهده‌کننده
- ذخیره عملیات یکتا و snapshot دوره‌ای
- اتصال مجدد و بازیابی نسخه

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: حداکثر ۱۰۰ ویرایشگر هم‌زمان در هر سند و p95 انتشار تغییر زیر ۱۵۰ میلی‌ثانیه در یک منطقه
- همگرایی سند پس از دریافت همه عملیات، حتی با تحویل تکراری یا خارج ترتیب

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Collaboration Gateway`، Class Diagram برای `CRDT Merge Engine`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Collaborative Document Editing](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Document Collaborator | Person | ویرایش و مشاهده |
| Collaborative Document Editing | Software System | سامانه ویرایش هم‌زمان سند |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Collaborator | Collaborative Document Editing | Edits syncs and restores documents |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Collaborative Document Editing](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Document Editor | Web SPA | رابط ویرایش |
| Document API | Spring Boot | مدیریت سند و ACL |
| Collaboration Gateway | WebSocket Server | همگام‌سازی لحظه‌ای |
| Document Store | Distributed SQL | مخزن عملیات و snapshot |
| Snapshot Worker | Java Worker | تولید snapshot |

**دلیل انتخاب معماری:** در این طرح از CRDT برای متن استفاده می‌شود. کلاینت‌ها عملیات با شناسه یکتا تولید می‌کنند. سرویس همکاری عملیات را معتبرسازی، ذخیره و منتشر می‌کند. Snapshot Worker وضعیت تجمیعی را در کنار log عملیات ثبت می‌کند و اتصال مجدد از snapshot و عملیات بعدی استفاده می‌کند.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Collaborator | Document Editor | Uses editor |
| 2 | Document Editor | Document API | Document / HTTPS |
| 3 | Document Editor | Collaboration Gateway | Sync / WSS |
| 4 | Document API | Document Store | Metadata and ACL / SQL |
| 5 | Collaboration Gateway | Document Store | Stores operations / SQL |
| 6 | Snapshot Worker | Document Store | Reads ops and writes snapshot / SQL |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Collaboration Gateway`.

</div>

![C3 — Collaborative Document Editing](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Session Handler | WebSocket | دریافت تغییر |
| Sync Coordinator | Java | هماهنگی همگام‌سازی |
| Access Policy | Java | کنترل دسترسی |
| CRDT Merge Engine | Java | ادغام عملیات |
| Operation Repository | Java | ثبت عملیات یکتا |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Document Editor | Session Handler | WSS |
| 2 | Session Handler | Sync Coordinator | Receives edit |
| 3 | Sync Coordinator | Access Policy | Validates document access |
| 4 | Sync Coordinator | CRDT Merge Engine | Merges operations |
| 5 | Sync Coordinator | Operation Repository | Persists op before broadcast |
| 6 | Operation Repository | Document Store | SQL |

### جریان اصلی پردازش

1. کلاینت ویرایش مجاز را به عملیات با op_id یکتا تبدیل می‌کند و از طریق WebSocket می‌فرستد.
2. Collaboration Gateway دسترسی سند و عملیات را بررسی کرده و تغییرات را در log پایدار ثبت و منتشر می‌کند.
3. CRDT Merge Engine عملیات معتبر را ادغام می‌کند؛ تحویل تکراری با op_id حذف می‌شود و نتیجه به ترتیب رسیدن وابسته نیست.
4. Snapshot Worker وضعیت را در checkpoint ثبت می‌کند؛ کلاینت آفلاین با Snapshot مناسب و عملیات پس از آن همگام می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `CRDT Merge Engine`.

</div>

![C4 — Collaborative Document Editing](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `MergeEngine` | class | اعمال عملیات CRDT |
| `Operation` | interface | قرارداد عملیات |
| `InsertOperation` | class | درج متن |
| `DeleteOperation` | class | حذف منطقی |
| `DocumentState` | class | وضعیت سند |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Collaborative Document Editing](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `DOCUMENT` | سند |
| `DOCUMENT_ACCESS` | دسترسی سند |
| `DOCUMENT_OPERATION` | عملیات یکتا |
| `DOCUMENT_SNAPSHOT` | تصویر وضعیت |

**قیدهای مهم داده:** op_id یکتا است؛ snapshot دارای checkpoint معتبر است و حذف عملیات قدیمی پس از تضمین قابلیت همگام‌سازی کلاینت‌ها انجام می‌شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | CRDT و حذف عملیات تکراری بر اساس op_id |
| Latency | WebSocket و انتشار عملیات کوچک به همکاران |
| Reliability | log پایدار عملیات و snapshot دوره‌ای |
| Security | کنترل ACL سند و ابطال دسترسی جلسه |
| Scalability | توزیع جلسات بر اساس سند و محدودیت ویرایشگر |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** دو کاربر آفلاین هم‌زمان یک بخش سند را تغییر می‌دهند.
- **تصمیم معماری و trade-off:** با CRDT تصمیم نهایی به ترتیب دریافت وابسته نیست. شناسه‌ها و سیاست tombstone در ادغام و snapshot باید حفظ شوند.
- **اعتبارسنجی پیش از بهره‌برداری:** اجرای همه جایگشت‌های عملیات و بررسی همگرایی و بازاتصال.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — CRDT-based Collaborative Editing](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
