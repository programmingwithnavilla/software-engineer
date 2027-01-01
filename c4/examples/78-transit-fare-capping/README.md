<div dir="rtl">

# 78 — Transit Fare Capping

**محاسبهٔ سقف روزانهٔ کرایهٔ حمل‌ونقل** — Late taps · Daily cap

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

دستگاه‌های اتوبوس گاهی آفلاین‌اند. یک سفر صبح بعد از سفر عصر وارد مرکز می‌شود و تخفیف تعویض خط را تغییر می‌دهد. چطور مبلغ روزانه را مستقل از ترتیب دریافت محاسبه و اصلاح می‌کنید؟

**مرز سامانه** — کرایه‌ها واحد فرضی‌اند. هر لمس یک سوارشدن است. پرداخت واقعی و صدور کارت خارج از سامانه است.

### نیازمندی‌های عملکردی

- حذف ارسال تکراری دستگاه
- محاسبهٔ روز خدمت و تخفیف تعویض
- اعمال سقف روزانه
- ارسال فقط اختلاف مبلغ نسخهٔ اصلاحی

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | دو میلیون مسافر با میانگین ۴ لمس روزانه، ۸ میلیون رخداد می‌سازند. با ۱۵۰ بایت برای هر رخداد، ۱٫۲ GB دادهٔ خام در روز وارد می‌شود. |
| هدف خدمت (SLO) | در پیک ۸۰۰۰ لمس بر ثانیه، صدک ۹۹ تأیید دریافت پایدار زیر ۲۵۰ ms و صدک ۹۵ محاسبهٔ مجدد زیر ۶۰ ثانیه باشد. |
| شرط صحت | مجموع اثرهای ثبت‌شده برای مسافر و روز خدمت برابر آخرین مبلغ محاسبه‌شده و بین صفر و سقف تعرفه است. یک لمس فقط یک بار اثر دارد. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Fare Processor` شوید و در C4 ساختار `Cap Calculator` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — بازمحاسبهٔ روز مسافر و ثبت اختلاف نسخه‌ها

تخفیف، تابع همسایه‌های زمانی سفر است. نگه داشتن صرف یک جمع برای توضیح یا اصلاح دیررس کافی نیست. چون میانگین روز تنها چهار لمس است، محاسبه از ابتدا با ذخیرهٔ کامل ورودی‌ها انتخاب قابل دفاعی است.

### C1 — System context

</div>

![C1   System context — Transit Fare Capping](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Fare Validator | External system | Buffers boarding events |
| Rider | Person | Checks fare breakdown |
| Account Ledger | External system | Accepts unique adjustments |
| Transit Fare Capping | Software system | Late taps · Daily cap |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Fare Validator | Transit Fare Capping | Uploads taps |
| 2 | Rider | Transit Fare Capping | Reads daily totals |
| 3 | Transit Fare Capping | Account Ledger | Posts fare differences |

### C2 — Containers

</div>

![C2   Containers — Transit Fare Capping](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Tap Gateway | Go | Validates device batches |
| Journey Store | Partitioned SQL | Keeps taps and fare revisions |
| Fare Processor | JVM | Reprices affected days |
| Adjustment Sender | Go | Delivers pending differences |
| Rider API | Go | Explains charges |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Fare Validator | Tap Gateway | Batch / HTTPS |
| 2 | Tap Gateway | Journey Store | Insert taps / SQL |
| 3 | Fare Processor | Journey Store | Reprice day / SQL |
| 4 | Adjustment Sender | Journey Store | Claim delta / SQL |
| 5 | Adjustment Sender | Account Ledger | Post adjustment / HTTPS |
| 6 | Rider | Rider API | Statement / HTTPS |
| 7 | Rider API | Journey Store | Read breakdown / SQL |

#### مسیر اجرای درخواست

1. با ورود لمس یکتا، شمارهٔ ورودی روز افزایش می‌یابد. رویداد بیش از ۷۲ ساعت دیرکرد برای بررسی جداگانه نگهداری می‌شود.
2. از ابتدای روز با تعرفهٔ همان روز محاسبه کنید. سفر عادی ۳۰ واحد است. اولین تغییر خط در فاصلهٔ کمتر از ۳۰ دقیقه از آخرین سفر پولی رایگان است. سقف ۸۰ واحد، آخرین کرایه را در صورت نیاز کاهش می‌دهد.
3. اختلاف کل تازه با کل نسخهٔ قبلی را ثبت کنید. فرستنده برای هر روز به ترتیب نسخه و با کلید ثابت ارسال می‌کند. نمایشگر مبلغ محاسبه‌شده و وضعیت ثبت بیرونی را جدا نشان می‌دهد.

### C3 — Components

نمای داخلی `Fare Processor` در سطح C2.

</div>

![C3   Components — Transit Fare Capping](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Dirty Day Reader | Claims changed rider days |
| Journey Sorter | Orders boardings by event time |
| Cap Calculator | Applies transfer and ceiling |
| Revision Writer | Stores total and difference |
| Tariff Reader | Pins service day rules |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Dirty Day Reader | Journey Store | Claim taps / SQL |
| 2 | Dirty Day Reader | Journey Sorter | Taps |
| 3 | Journey Sorter | Cap Calculator | Ordered rides |
| 4 | Tariff Reader | Journey Store | Get rules / SQL |
| 5 | Tariff Reader | Cap Calculator | Tariff |
| 6 | Cap Calculator | Revision Writer | New total |
| 7 | Revision Writer | Journey Store | Commit delta / SQL |

#### نمونهٔ گام‌به‌گام

کرایهٔ ثبت‌شدهٔ دو سفر در ۸:۰۰ و ۹:۰۰ برابر ۶۰ است. سفر تازه در ۱۰:۰۰ با نرخ پایهٔ ۳۰ به سقف ۸۰ می‌رسد. نسخهٔ بعدی فقط اختلاف ۲۰ را می‌فرستد. تکرار درخواست پس از قطع شبکه همچنان به همان ثبت ۲۰ واحدی اشاره دارد.

### C4 — Class model

مدل کلاس‌های `Cap Calculator` در سطح C3. عملیات مرکزی در `CapCalculator` قرار دارد.

</div>

![C4   Class model — Transit Fare Capping](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `CapCalculator` | `price(rides, tariff) → DayFare` |
| `RideList` | `rider: Token`، `events: List` |
| `Tariff` | `single: Int`، `cap: Int`، `windowMin: Int` |
| `DayFare` | `total: Int`، `lines: List` |
| `FareLine` | `tapKey: String`، `amount: Int`، `reason: String` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| CapCalculator | RideList | uses |
| CapCalculator | Tariff | uses |
| CapCalculator | DayFare | returns |
| DayFare | FareLine | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Transit Fare Capping](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `TARIFF` | `PK tariff_id`، `cap`، `single`، `zone`، `window_min`، `day_start` |
| `RIDER_DAY` | `PK day_id`، `FK tariff_id`، `token`، `service_date`، `input_rev`، `UQ token + service_date` |
| `TAP` | `PK device_id + boot_id + seq`، `FK day_id`، `event_at`، `line` |
| `FARE_REV` | `PK day_id + rev`، `FK day_id`، `total`، `breakdown` |
| `ADJUSTMENT` | `PK FK day_id + rev`، `delta`، `state`، `ledger_ref` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| TARIFF | RIDER_DAY | 1 : 0..* |
| RIDER_DAY | TAP | 1 : 0..* |
| RIDER_DAY | FARE_REV | 1 : 0..* |
| FARE_REV | ADJUSTMENT | 1 : 0..1 |

#### قیود داده و مرز سازگاری

روز خدمت با ساعت محلی ۰۴ آغاز می‌شود. ترتیب مساوی با کلید کامل لمس شکسته می‌شود. نوشتن نسخه و اختلاف در یک تراکنش مشروط به ثابت ماندن input_rev است. اختلاف صفر نیازی به ارسال ندارد.

### قراردادهای API و یکپارچه‌سازی

- `POST /taps/batches → 202 با شناسهٔ لمس‌های ثبت‌شده`
- `GET /riders/me/days/{date} → {revision,total,lines,postingState}`
- `PUT /adjustments/{dayId}/{rev} {delta} → 200 با مرجع پایدار`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | اگر پاسخ دفتر حساب نرسید، همان کلید را دوباره بفرستید. تا تعیین تکلیف نسخهٔ قبلی، اختلاف بعدی آن روز ارسال نشود. این قرارداد نیازمند پذیرش تکرار امن در مقصد است. |
| امنیت و حریم خصوصی | شناسهٔ کارت با توکن جایگزین شود. مسافر فقط روزهای خودش را می‌بیند و دادهٔ مسیر وارد لاگ عمومی نمی‌شود. |
| شاخص‌های پایش | سن روزهای محاسبه‌نشده، اختلاف جمع نسخه‌ها با دفتر مقصد و فراوانی لمس دیررس هر دستگاه را کنترل کنید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| چهار سفر با فاصلهٔ یک ساعت | ردیف‌ها ۳۰، ۳۰، ۲۰ و صفر و جمع ۸۰ باشند. |
| دو سفر ساعت ۸ و ۸:۴۰ در خط A، سپس ورود دیرهنگام ۸:۲۰ در خط B | سفر میانی رایگان و مبلغ ۶۰ ثابت بماند. ارسال دوبارهٔ لمس تغییری ندهد. |
| بار ۸۰۰۰ لمس بر ثانیه و قطع پاسخ دفتر | صدک ۹۹ دریافت زیر ۲۵۰ ms بماند و پس از بازیابی هر اختلاف یک اثر داشته باشد. |

### سؤال دفاع معماری Technical Team Lead

**چرا با رسیدن لمس دیرهنگام فقط همان لمس را قیمت‌گذاری نمی‌کنید؟**

فرض کنید فقط سفر خط A در ۸:۲۰ ثبت شده است. با رسیدن سفر خط B در ۸:۰۰، سفر اول زمانی ۳۰ واحد و سفر ۸:۲۰ رایگان می‌شود. افزودن سادهٔ ۳۰ واحد، کل را به خطا ۶۰ می‌کند. بازسازی روز هم مبلغ و هم دلیل هر ردیف را اصلاح می‌کند.

### سند تصمیم معماری

[ADR-0001 — بازمحاسبهٔ روز مسافر و ثبت اختلاف نسخه‌ها](ADR.md)

[تمرین 77](../77-dependency-resolution/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 79](../79-column-lineage/README.md)

</div>
