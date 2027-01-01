<div dir="rtl">

# 76 — Device Firmware Rollout

**به‌روزرسانی مرحله‌ای نرم‌افزار دستگاه‌ها** — A/B slots · Health gates

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

در به‌روزرسانی یک میلیون نمایشگر فروشگاهی، بعضی مدل‌ها پس از راه‌اندازی مجدد آنلاین نمی‌شوند. چگونه جلوی گسترش خطا را می‌گیرید وقتی دستگاه خراب حتی قادر به ارسال گزارش نیست؟

**مرز سامانه** — دستگاه دارای دو جایگاه راه‌اندازی و امکان بازگشت محلی است. ساخت بسته و پیاده‌سازی راه‌انداز خارج از دامنه‌اند.

### نیازمندی‌های عملکردی

- انتخاب نسخه بر مبنای سخت‌افزار
- توزیع تدریجی با سقف هر موج
- پایش سلامت و دستگاه‌های بی‌خبر
- توقف توزیع و بازیابی محلی

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | بستهٔ ۸۰ MB برای یک میلیون نمایشگر معادل ۸۰ TB است. موج اول با سهم ۱٪، حدود ۸۰۰ GB انتقال دارد. در دو ساعت میانگین خروجی لازم نزدیک ۸۸۹ Mbps است. |
| هدف خدمت (SLO) | در ۲۰۰۰ درخواست بر ثانیه صدک ۹۹ دریافت دستور زیر ۳۰۰ ms و زمان قطع صدور مجوز تازه پس از توقف زیر ۳۰ ثانیه باشد. |
| شرط صحت | فقط بستهٔ سازگار و تأییدشده روی جایگاه غیرفعال نوشته می‌شود. موج بعد پیش از اتمام مهلت مشاهده و احراز سلامت هر مدل آغاز نمی‌شود. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Wave Controller` شوید و در C4 ساختار `Wave Gate` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — توقف خودکار هر موج بر اساس سلامت مدل و بازگشت محلی

سنجش در سطح مدل از پنهان شدن خرابی گروه کوچک در میانگین کل جلوگیری می‌کند. مهلت از آخرین مجوز محاسبه می‌شود تا آخرین دستگاه نیز زمان کافی برای راه‌اندازی و گزارش داشته باشد.

### C1 — System context

</div>

![C1   System context — Device Firmware Rollout](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Release Manager | Person | Approves device campaigns |
| Display Device | External system | Installs and reports firmware |
| Artifact Registry | External system | Hosts approved binaries |
| Device Firmware Rollout | Software system | A/B slots · Health gates |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Release Manager | Device Firmware Rollout | Starts or stops waves |
| 2 | Display Device | Device Firmware Rollout | Fetches updates and reports health |
| 3 | Device Firmware Rollout | Artifact Registry | Reads approved packages |

### C2 — Containers

</div>

![C2   Containers — Device Firmware Rollout](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Campaign Console | Web app | Captures rollout policy |
| Wave Controller | Go | Gates device installation |
| Package Edge | CDN | Caches approved images |
| Fleet Registry | PostgreSQL | Tracks cohorts and boot reports |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Release Manager | Campaign Console | Policy / HTTPS |
| 2 | Campaign Console | Wave Controller | Start or halt / HTTPS |
| 3 | Display Device | Wave Controller | Poll and report / HTTPS |
| 4 | Display Device | Package Edge | Download / HTTPS |
| 5 | Package Edge | Artifact Registry | Fetch binary / HTTPS |
| 6 | Wave Controller | Artifact Registry | Check manifest / HTTPS |
| 7 | Wave Controller | Fleet Registry | Store grants / SQL |

#### مسیر اجرای درخواست

1. پس از دانلود، دستگاه برای نصب یک مجوز ۶۰ثانیه‌ای می‌گیرد. راه‌انداز امضا، مدل، نسخهٔ مجاز و صحت بسته را پیش از تغییر جایگاه بررسی می‌کند.
2. موفقیت تنها پس از بالا آمدن و ۱۵ دقیقه سلامت ثبت می‌شود. در شکست راه‌اندازی، دستگاه بدون نیاز به شبکه به جایگاه سالم برمی‌گردد.
3. ۳۰ دقیقه پس از آخرین مجوز موج، برای هر مدل حداقل ۱۰۰ نمونه و نسبت مجموع شکست و بی‌خبری به مجوزها کمتر از ۱٪ لازم است. مدل کم‌نمونه در انتظار بررسی می‌ماند.

### C3 — Components

نمای داخلی `Wave Controller` در سطح C2.

</div>

![C3   Components — Device Firmware Rollout](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Campaign Handler | Pins image and target models |
| Device Endpoint | Checks current device identity |
| Health Reducer | Counts overdue boots by model |
| Wave Gate | Decides hold or advance |
| Grant Repository | Serializes grants and pauses |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Campaign Console | Campaign Handler | Policy / HTTPS |
| 2 | Campaign Handler | Artifact Registry | Manifest / HTTPS |
| 3 | Campaign Handler | Device Endpoint | Eligible models |
| 4 | Display Device | Device Endpoint | Status / HTTPS |
| 5 | Device Endpoint | Health Reducer | Boot result |
| 6 | Health Reducer | Wave Gate | Cohort counts |
| 7 | Campaign Handler | Wave Gate | Thresholds |
| 8 | Wave Gate | Grant Repository | Issue or hold |
| 9 | Device Endpoint | Grant Repository | Record report |
| 10 | Grant Repository | Fleet Registry | Commit / SQL |

#### نمونهٔ گام‌به‌گام

مدل A از ۹۹۰۰ مجوز هیچ شکستی ندارد. مدل B از ۱۰۰ مجوز دو بار بازگشت محلی داشته است. نرخ کل فقط ۰٫۰۲٪ است، اما نرخ ۲٪ مدل B مانع گسترش موج می‌شود.

### C4 — Class model

مدل کلاس‌های `Wave Gate` در سطح C3. عملیات مرکزی در `WaveGate` قرار دارد.

</div>

![C4   Class model — Device Firmware Rollout](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `WaveGate` | `assess(policy, health) → WaveDecision` |
| `WavePolicy` | `minSize: Int`، `deadline: Instant`، `maxBad: Decimal`، `now: Instant` |
| `Health` | `grants: Int`، `failed: Int`، `missing: Int`، `model: String` |
| `WaveDecision` | `advance: Bool`، `blocked: List` |
| `ModelBlock` | `model: String`، `badRatio: Decimal` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| WaveGate | WavePolicy | uses |
| WaveGate | Health | uses |
| WaveGate | WaveDecision | returns |
| WaveDecision | ModelBlock | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Device Firmware Rollout](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `DEVICE` | `PK device_id`، `model`، `current_version` |
| `CAMPAIGN` | `PK campaign_id`، `image_digest`، `target_models`، `state`، `threshold`، `min_size` |
| `WAVE` | `PK wave_id`، `FK campaign_id`، `cutoff`، `quota`، `state` |
| `INSTALL_GRANT` | `PK grant_id`، `FK wave_id`، `FK device_id`، `expires_at`، `UQ wave_id + device_id` |
| `BOOT_REPORT` | `PK grant_id + seq`، `FK grant_id`، `slot`، `version`، `result` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| CAMPAIGN | WAVE | 1 : 0..* |
| WAVE | INSTALL_GRANT | 1 : 0..* |
| DEVICE | INSTALL_GRANT | 1 : 0..* |
| INSTALL_GRANT | BOOT_REPORT | 1 : 0..* |

#### قیود داده و مرز سازگاری

صدور مجوز با بررسی وضعیت کمپین و ظرفیت باقی‌مانده در یک تراکنش است. هر مجوز یک نتیجهٔ نهایی دارد. گزارش تکراری شمار موفقیت را بالا نمی‌برد. در صورت بازگشت محلی، شکست بر موفقیت مقدم است.

### قراردادهای API و یکپارچه‌سازی

- `POST /campaigns {digest,models,waves} → 201`
- `GET /devices/{id}/update → 204 یا 200 با مجوز دارای انقضا`
- `PUT /grants/{id}/boots/{seq} {slot,version,result} → 200 یا 409`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | قطع برق هنگام نوشتن، جایگاه فعال را دست‌نخورده می‌گذارد. در قطع ارتباط با کنترل‌کننده مجوز جدیدی صادر نمی‌شود. توقف کمپین نصب در حال اجرا را لغو نمی‌کند. |
| امنیت و حریم خصوصی | فقط نقش انتشار مجاز به فعال‌سازی بستهٔ تأییدشده است. اعتبار دستگاه جداگانه بررسی می‌شود و بازگشت فقط به نسخهٔ سازگار و مجاز ممکن است. |
| شاخص‌های پایش | نسبت عدم گزارش، بازگشت محلی و خطای اعتبارسنجی را برای هر مدل و موج تفکیک کنید. درصد موفقیت را روی تمام مجوزها بسنجید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| ۹۹ پاسخ سالم و یک دستگاه بی‌خبر از ۱۰۰ مجوز | نرخ مشکل ۱٪ است و موج متوقف بماند. |
| قطع برق در نیمهٔ نصب | دستگاه از جایگاه سالم بالا بیاید و گزارش موفقیت کاذب ندهد. |
| توقف هنگام ۲۰۰۰ درخواست بر ثانیه | حداکثر تا ۳۰ ثانیه صدور مجوز تازه قطع شود و صدک ۹۹ پاسخ زیر ۳۰۰ ms باشد. |

### سؤال دفاع معماری Technical Team Lead

**اگر فقط گزارش‌های رسیده را بشماریم چه خطایی رخ می‌دهد؟**

دستگاه‌هایی که دیگر بالا نمی‌آیند از مخرج حذف می‌شوند. دفتر مجوزها جمعیت واقعی در معرض ریسک را مشخص می‌کند.

### سند تصمیم معماری

[ADR-0001 — توقف خودکار هر موج بر اساس سلامت مدل و بازگشت محلی](ADR.md)

[تمرین 75](../75-live-conferencing-sfu/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 77](../77-dependency-resolution/README.md)

</div>
