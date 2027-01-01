<div dir="rtl">

# 73 — Offline Field Survey Sync

**همگام‌سازی آفلاین گزارش‌های میدانی** — Causal edits · Tombstones

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

دو بازرس یک دارایی را در حالت قطع شبکه بررسی می‌کنند. یکی وضعیت را تغییر می‌دهد و دیگری همان فیلد را با مقدار متفاوت ثبت می‌کند. تلفن دوم سه روز عقب است. چطور داده را بدون حذف خاموش تغییرات همگام می‌کنید؟

**مرز سامانه** — ویرایش فیلدهای فرم ساخت‌یافته است. ادغام متن آزاد و انتقال عکس خارج از محدوده است.

### نیازمندی‌های عملکردی

- صف محلی پایدار برای تغییرها
- ادغام تغییرهای مستقل و ثبت اختلاف
- همگام‌سازی افزایشی با امکان ادامه
- حل تعارض توسط سرپرست با حفظ سابقه

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | ۱۲ هزار دستگاه با ۱۵۰ ویرایش روزانه، ۱٫۸ میلیون تغییر در روز تولید می‌کنند. اگر ۲۰٪ در ۵ دقیقه بازگردند، بار ورودی ۱۲۰۰ تغییر بر ثانیه است. |
| هدف خدمت (SLO) | در بار بازگشت، صدک ۹۵ تأیید دستهٔ ۵۰تایی کمتر از ۸۰۰ ms و صدک ۹۹ تأخیر دسترسی به تغییر ثبت‌شده در feed کمتر از ۳ ثانیه باشد. |
| شرط صحت | هر عملیات دستگاه حداکثر یک اثر دارد. دو مقدار ناسازگار روی یک فیلد تا حل صریح تعارض حفظ می‌شوند و ویرایش دیررس رکورد حذف‌شده را زنده نمی‌کند. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Sync Service` شوید و در C4 ساختار `Field Merger` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — ادغام در سطح فیلد با نسخهٔ مبنا و صف حل تعارض

تعارض در دادهٔ ساخت‌یافته غالباً محلی است. هزینهٔ نگهداری نسخهٔ فیلد از ارجاع کل فرم به انسان کمتر می‌شود، به شرط آنکه فیلدها مستقل باشند. فیلدهای وابسته مانند مقدار و واحد باید یک گروه اتمی باشند.

### C1 — System context

</div>

![C1   System context — Offline Field Survey Sync](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Inspector | Person | Collects field readings |
| Supervisor | Person | Resolves conflicting values |
| Asset Directory | External system | Owns field assignments |
| Offline Field Survey Sync | Software system | Causal edits · Tombstones |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Inspector | Offline Field Survey Sync | Records offline edits |
| 2 | Supervisor | Offline Field Survey Sync | Reviews conflicts |
| 3 | Offline Field Survey Sync | Asset Directory | Checks current assignment |

### C2 — Containers

</div>

![C2   Containers — Offline Field Survey Sync](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Field App | Mobile + SQLite | Stores edits and sync cursor |
| Sync Service | Go | Merges changes and serves deltas |
| Review Portal | Web app | Displays conflicting values |
| Survey Journal | PostgreSQL | Holds records and change feed |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Inspector | Field App | Edit / device UI |
| 2 | Field App | Sync Service | Push and pull / HTTPS |
| 3 | Supervisor | Review Portal | Inspect / HTTPS |
| 4 | Review Portal | Sync Service | Resolve / HTTPS |
| 5 | Sync Service | Asset Directory | Check scope / RPC |
| 6 | Sync Service | Survey Journal | Commit changes / SQL |

#### مسیر اجرای درخواست

1. دستگاه ویرایش و شمارهٔ ترتیبی را در یک تراکنش محلی ذخیره می‌کند. سرور مجوز فعلی را می‌سنجد و برای ارسال تکراری با همان محتوا پاسخ ذخیره‌شده را برمی‌گرداند. تغییر محتوا با همان کلید خطای 409 است.
2. زیر قفل، اگر last_rev فیلد حداکثر برابر baseRev باشد مقدار اعمال می‌شود. مقدار مساوی بی‌اثر است. در اختلاف، هر دو مقدار ذخیره و فقط فیلدهای مستقل اعمال می‌شوند.
3. سرپرست اختلاف را روی revision فعلی حل می‌کند. دستگاه تغییرات و cursor را اتمی ثبت می‌کند و پس از دریافت نتیجه، مورد متناظر را از صف محلی خارج می‌کند.

### C3 — Components

نمای داخلی `Sync Service` در سطح C2.

</div>

![C3   Components — Offline Field Survey Sync](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Batch Handler | Validates device sequence |
| Scope Checker | Checks current permissions |
| Field Merger | Compares base and current fields |
| Change Repository | Locks records and appends deltas |
| Review Handler | Validates resolution revision |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Field App | Batch Handler | Delta / HTTPS |
| 2 | Review Portal | Review Handler | Decision / HTTPS |
| 3 | Batch Handler | Scope Checker | Check device |
| 4 | Review Handler | Scope Checker | Check reviewer |
| 5 | Scope Checker | Asset Directory | Assignment / RPC |
| 6 | Scope Checker | Field Merger | Authorized edit |
| 7 | Field Merger | Change Repository | Read and append |
| 8 | Change Repository | Survey Journal | Transaction / SQL |

#### نمونهٔ گام‌به‌گام

در نسخهٔ ۸، وضعیت «سالم» است. دستگاه اول در نسخهٔ ۹ آن را «خراب» می‌کند. دستگاه دوم با مبنای ۸ وضعیت «نیازمند سرویس» و نام تازه‌ای می‌فرستد. با فرض تغییر نکردن نام از نسخهٔ ۸، نام ثبت می‌شود، وضعیت جاری حفظ می‌شود و هر دو پیشنهاد وضعیت برای سرپرست قابل مشاهده‌اند.

### C4 — Class model

مدل کلاس‌های `Field Merger` در سطح C3. عملیات مرکزی در `FieldMerger` قرار دارد.

</div>

![C4   Class model — Offline Field Survey Sync](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `FieldMerger` | `merge(edit, record) → MergeResult` |
| `FieldEdit` | `opId: UUID`، `base: Long`، `patch: Map` |
| `SurveyRecord` | `rev: Long`، `fieldRevs: Map`، `deleted: Bool`، `values: Map` |
| `MergeResult` | `applied: Map`، `conflicts: List` |
| `Conflict` | `field: String`، `current: Value`، `incoming: Value` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| FieldMerger | FieldEdit | uses |
| FieldMerger | SurveyRecord | uses |
| FieldMerger | MergeResult | returns |
| MergeResult | Conflict | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Offline Field Survey Sync](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `SURVEY` | `PK survey_id`، `project_id`، `revision`، `deleted_at` |
| `FIELD_VALUE` | `PK survey_id + field`، `FK survey_id`، `value`، `last_rev` |
| `DEVICE_OP` | `PK device_id + seq`، `FK survey_id`، `base_rev`، `payload_hash`، `outcome` |
| `CONFLICT` | `PK conflict_id`، `FK survey_id`، `FK device_id + seq`، `field`، `values`، `state`، `resolution` |
| `DELTA` | `PK project_id + offset`، `FK survey_id`، `revision`، `patch` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| SURVEY | FIELD_VALUE | 1 : 0..* |
| SURVEY | DEVICE_OP | 1 : 0..* |
| SURVEY | CONFLICT | 1 : 0..* |
| DEVICE_OP | CONFLICT | 1 : 0..* |
| SURVEY | DELTA | 1 : 0..* |

#### قیود داده و مرز سازگاری

هر عملیات با قفل رکورد، ثبت نتیجه و الحاق delta در همان تراکنش پایان می‌گیرد. offset با قفل شمارندهٔ پروژه تا commit تخصیص می‌یابد تا ترتیب مشاهده با ترتیب ثبت سازگار بماند. حذف منطقی و feed برای ۳۰ روز نگهداری می‌شوند.

### قراردادهای API و یکپارچه‌سازی

- `POST /sync/push [{device,seq,baseRev,patch}] → 200 با نتیجهٔ جداگانه برای هر عملیات`
- `GET /sync/pull?cursor=… → {changes,next} یا 410 برای نشانگر منقضی`
- `PUT /conflicts/{id} {value} + If-Match → 200 یا 412`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | بعد از ۳۰ روز قطع ارتباط، صف ارسال را جدا نگه دارید و یک snapshot تازه بگیرید. عملیات قدیمی را برای بازبینی برگردانید. شناسهٔ مفقود هرگز از مسیر ویرایش دوباره ایجاد نمی‌شود. |
| امنیت و حریم خصوصی | مجوز فعلی بر دسترسی محلی قدیمی مقدم است. ذخیرهٔ دستگاه رمزگذاری شود و مقادیر فرم در لاگ خطا وارد نشوند. |
| شاخص‌های پایش | سن قدیمی‌ترین تغییر تأییدنشده، نسبت تعارض بر حسب نوع فیلد و نرخ 410 را بسنجید. افزایش ناگهانی تعارض پس از تغییر فرم را جدا بررسی کنید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| ویرایش نام و وضعیت از نسخهٔ ۸ | هر دو فیلد حفظ شوند و اختلافی ساخته نشود. |
| دو وضعیت متفاوت و تکرار ارسال دوم | یک اختلاف با دو مقدار و همان شناسهٔ پاسخ ثبت شود. |
| بازگشت دستگاه‌ها با ۱۲۰۰ تغییر در ثانیه | صدک ۹۵ پاسخ دسته زیر ۸۰۰ ms و شمار احیای رکورد حذف‌شده صفر باشد. |

### سؤال دفاع معماری Technical Team Lead

**چرا از ساعت دستگاه برای انتخاب آخرین مقدار استفاده نمی‌کنید؟**

ساعت عقب یا جلو رابطهٔ علّی را نشان نمی‌دهد. نسخهٔ مبنای مشاهده‌شده و آخرین تغییر هر فیلد مشخص می‌کنند بازرس کدام مقدار را هنگام ویرایش دیده است.

### سند تصمیم معماری

[ADR-0001 — ادغام در سطح فیلد با نسخهٔ مبنا و صف حل تعارض](ADR.md)

[تمرین 72](../72-map-tile-releases/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 74](../74-experiment-attribution/README.md)

</div>
