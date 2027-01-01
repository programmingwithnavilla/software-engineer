<div dir="rtl">

# 75 — Live Conference SFU

**کنفرانس ویدیویی زنده با SFU** — Simulcast · Receiver budget

[فهرست تمرین‌ها](../../README.md) · [تصمیم معماری و مقایسهٔ گزینه‌ها](ADR.md)

## صورت مسئله

در جلسه‌ای ۵۰نفره یک نفر روی شبکهٔ ضعیف و دیگری با نمایشگر بزرگ حاضر است. چگونه بدون تبدیل مجدد ویدیو در سرور، کیفیت را برای هر گیرنده جداگانه تنظیم و صدای جلسه را حفظ می‌کنید؟

**مرز سامانه** — ضبط جلسه و ترکیب تصویر در سرور خارج از دامنه‌اند. فرستنده‌ها چند لایهٔ مستقل تصویر تولید می‌کنند.

### نیازمندی‌های عملکردی

- ورود و خروج با مجوز اتاق
- انتشار هم‌زمان چند کیفیت
- اولویت صدای فعال و تصویر سنجاق‌شده
- اتصال مجدد و بازیابی اشتراک‌ها

### ظرفیت و نیازمندی‌های غیرعملکردی

| معیار | فرض تمرین |
| --- | --- |
| برآورد ظرفیت | ۲۰۰ اتاق ۵۰نفره با متوسط خروجی ۲ Mbps به هر نفر، ۲۰ Gbps خروجی رسانه می‌خواهند. با ۳۰٪ حاشیه، بودجهٔ خروجی ۲۶ Gbps است. |
| هدف خدمت (SLO) | صدک ۹۵ تأخیر داخلی ارسال بسته زیر ۲۰ ms و صدک ۹۵ کاهش لایه پس از دریافت گزارش افت زیر ۵۰۰ ms در بار طراحی باشد. |
| شرط صحت | جمع نرخ هدف اشتراک‌های هر گیرنده از بودجهٔ مجاز او بیشتر نمی‌شود. پس از تأیید قطع عضویت یا انقضای اجاره، هیچ اشتراکی از نسل قبلی اتصال فعال نمی‌ماند. |

### خواستهٔ سؤال

مرز سامانه و اجزای قابل استقرار را رسم کنید. در سطح C3 وارد `Media Router` شوید و در C4 ساختار `Layer Allocator` را توضیح دهید. مشخص کنید کدام قید داده از خطا جلوگیری می‌کند و بازیابی را چطور می‌آزمایید.

## پاسخ معماری

**تصمیم پیشنهادی** — ارسال انتخابی لایه‌ها در SFU با بودجهٔ مستقل گیرنده

نرخ هدف با نرخ واقعی یک لحظه تفاوت دارد. صف محدود و زمان‌بندی ارسال، جهش فریم کلیدی را کنترل می‌کنند. جدا کردن کنترل اتاق از مسیر بسته، دسترسی به پایگاه داده را از حلقهٔ ارسال حذف می‌کند.

### C1 — System context

</div>

![C1   System context — Live Conference SFU](diagrams/01-context.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Participant | Person | Shares audio and video |
| Moderator | Person | Controls room access |
| Identity Provider | External system | Confirms participant identity |
| Live Conference SFU | Software system | Simulcast · Receiver budget |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Participant | Live Conference SFU | Joins and sends media |
| 2 | Moderator | Live Conference SFU | Manages membership |
| 3 | Live Conference SFU | Identity Provider | Validates identity |

### C2 — Containers

</div>

![C2   Containers — Live Conference SFU](diagrams/02-container.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری پیشنهادی | مسئولیت |
| --- | --- | --- |
| Conference Client | WebRTC | Captures and decodes tracks |
| Room Control | Go | Issues session generations |
| Media Router | Rust SFU | Forwards selected RTP layers |
| Session Catalog | PostgreSQL | Persists membership and epochs |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Participant | Conference Client | Media / browser |
| 2 | Moderator | Room Control | Moderate / HTTPS |
| 3 | Conference Client | Room Control | Join / WSS |
| 4 | Room Control | Identity Provider | Verify / HTTPS |
| 5 | Room Control | Session Catalog | Membership / SQL |
| 6 | Room Control | Media Router | Bind or revoke / gRPC |
| 7 | Conference Client | Media Router | Publish and feedback / SRTP+SRTCP |
| 8 | Media Router | Conference Client | Forward / SRTP |

#### مسیر اجرای درخواست

1. کنترل اتاق، عضویت را با مجوز کوتاه‌عمر به SFU می‌فرستد. ارسال هر بسته به اعتبار نشست و فهرست اشتراک فعال وابسته است.
2. بودجه را ۸۵٪ ظرفیت برآوردی بگیرید. ابتدا پهنای باند را به صدای فعال، سپس به تصویر سنجاق‌شده و در آخر به تصاویر بندانگشتی اختصاص دهید. اگر صدا هم جا نشد، تعداد جریان‌های صوتی را محدود و وضعیت کمبود را اعلام کنید.
3. با افت ظرفیت، لایهٔ پرهزینه را فوراً کنار بگذارید. برای ارتقا، سه ثانیه ظرفیت پایدار و فریم کلیدی لایهٔ جدید لازم است. صف ارسال محدود می‌ماند.

### C3 — Components

نمای داخلی `Media Router` در سطح C2.

</div>

![C3   Components — Live Conference SFU](diagrams/03-component.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | مسئولیت |
| --- | --- |
| Session Guard | Fences stale connections |
| Feedback Reader | Estimates receiver capacity |
| Layer Allocator | Reserves audio and ranks video |
| Packet Forwarder | Filters and paces packets |
| Track Directory | Indexes available layers |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Room Control | Session Guard | Session / gRPC |
| 2 | Conference Client | Feedback Reader | Feedback / SRTCP |
| 3 | Conference Client | Track Directory | Tracks / SRTP |
| 4 | Session Guard | Layer Allocator | Allowed tracks |
| 5 | Feedback Reader | Layer Allocator | Budget |
| 6 | Track Directory | Layer Allocator | Layer rates |
| 7 | Layer Allocator | Packet Forwarder | Forward plan |
| 8 | Session Guard | Packet Forwarder | Revoke |
| 9 | Packet Forwarder | Conference Client | Packets / SRTP |

#### نمونهٔ گام‌به‌گام

در ظرفیت ۲ Mbps بودجهٔ هدف ۱۷۰۰ kbps است. اگر با افت شبکه بودجه به ۸۵۰ برسد، روتر صدای ۸۰ و تصویر اصلی ۷۰۰ را حفظ می‌کند. ۷۰ باقیمانده برای لایهٔ بعدی ۲۰۰ کافی نیست. ارتقای سریع با اولین گزارش مثبت می‌تواند نوسان بسازد.

### C4 — Class model

مدل کلاس‌های `Layer Allocator` در سطح C3. عملیات مرکزی در `LayerAllocator` قرار دارد.

</div>

![C4   Class model — Live Conference SFU](diagrams/04-code-class.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| نوع | فیلدها یا امضای عملیات |
| --- | --- |
| `LayerAllocator` | `allocate(feedback, tracks) → ForwardPlan` |
| `Feedback` | `estimateKbps: Int`، `stableMs: Int` |
| `TrackSet` | `audioKbps: Int`، `pinned: UUID`، `layers: List` |
| `ForwardPlan` | `budget: Int`، `selected: List` |
| `Layer` | `track: UUID`، `rid: String`، `kbps: Int` |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| LayerAllocator | Feedback | uses |
| LayerAllocator | TrackSet | uses |
| LayerAllocator | ForwardPlan | returns |
| ForwardPlan | Layer | contains 0..* |

### ERD — Logical data model

کلیدهای اصلی، خارجی و یکتا به‌ترتیب با PK، FK و UQ مشخص شده‌اند.

</div>

![ERD   Logical data model — Live Conference SFU](diagrams/05-database-erd.png)

<div dir="rtl">

[منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| موجودیت | کلیدها و فیلدهای اصلی |
| --- | --- |
| `ROOM` | `PK room_id`، `policy` |
| `MEMBER` | `PK member_id`، `FK room_id`، `user_id`، `UQ room_id + user_id` |
| `SESSION` | `PK session_id`، `FK member_id`، `epoch`، `expires_at`، `UQ member_id + epoch` |
| `TRACK` | `PK track_id`، `FK session_id`، `kind`، `rids` |
| `SUBSCRIPTION` | `PK receiver_session + track_id`، `FK receiver_session`، `FK track_id`، `preference` |

| والد | وابسته | Cardinality |
| --- | --- | --- |
| ROOM | MEMBER | 1 : 0..* |
| MEMBER | SESSION | 1 : 0..* |
| SESSION | TRACK | 1 : 0..* |
| SESSION | SUBSCRIPTION | 1 : 0..* |
| TRACK | SUBSCRIPTION | 1 : 0..* |

#### قیود داده و مرز سازگاری

گیرنده و فرستنده باید عضو همان اتاق باشند. برای هر عضو فقط یک نسل فعال است. در پایگاه داده ترجیح کاربر ثبت می‌شود. نرخ لحظه‌ای، انتخاب لایه و شمارهٔ بسته در حافظهٔ SFU می‌مانند.

### قراردادهای API و یکپارچه‌سازی

- `POST /rooms/{id}/join → {session,epoch,router,expiresAt}`
- `Subscribe(session,epoch,track,priority) روی WSS → OK / STALE`
- `Revoke(member,epoch) → ACK پس از توقف ارسال`

### بازیابی، امنیت و پایش

| محور | پاسخ طراحی |
| --- | --- |
| خرابی و بازیابی | در خرابی SFU کلاینت با نسل جدید وصل می‌شود. روتر قبلی در قطع کنترل، حداکثر تا انقضای اجارهٔ پنج‌ثانیه‌ای می‌فرستد. فعال‌سازی نسل بعدی منتظر تأیید توقف یا انقضای قطعی قبلی است. |
| امنیت و حریم خصوصی | رسانه با SRTP تا روتر محافظت می‌شود. روتر در مرز اعتماد است. توکن ورود به اتاق و نسل اتصال محدود و ذخیرهٔ محتوای بسته غیرفعال است. |
| شاخص‌های پایش | تأخیر صف ارسال، قطع صدا، تعویض لایه در دقیقه و زمان انتظار فریم کلیدی را روی هر روتر بسنجید. |

### آزمون‌های پذیرش پیشنهادی

| آزمون | معیار پذیرش |
| --- | --- |
| ظرفیت ۱۰۰۰ و صدای ۸۰ و لایه‌های ۷۰۰ و ۲۰۰ kbps | بودجه ۸۵۰ است. صدا و تصویر ۷۰۰ انتخاب شوند و تصویر دوم کنار گذاشته شود. |
| رسیدن پیام اشتراک نسل ۴ پس از نسل ۵ | پاسخ STALE و صفر بسته برای نشست قدیمی ثبت شود. |
| افت پهنای باند نیمی از ۱۰ هزار گیرنده | صدک ۹۵ واکنش زیر ۵۰۰ ms و تأخیر داخلی زیر ۲۰ ms بماند. |

### سؤال دفاع معماری Technical Team Lead

**چرا برای همه یک کیفیت مشترک انتخاب نمی‌کنید؟**

انتخاب کیفیت بر مبنای ضعیف‌ترین گیرنده ظرفیت بقیه را هدر می‌دهد. چند لایه، هزینهٔ آپلود فرستنده را بالا می‌برد و در عوض کنترل جداگانهٔ گیرندگان را ممکن می‌کند.

### سند تصمیم معماری

[ADR-0001 — ارسال انتخابی لایه‌ها در SFU با بودجهٔ مستقل گیرنده](ADR.md)

[تمرین 74](../74-experiment-attribution/README.md) · [فهرست همه تمرین‌ها](../../README.md) · [تمرین 76](../76-device-ota/README.md)

</div>
