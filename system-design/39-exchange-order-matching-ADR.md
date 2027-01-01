<div dir="rtl">

# ADR-0001 — Single-writer order book with deterministic replay

**39 — Exchange Order Matching**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Decision owner** — تیم مالک سرویس و Technical Team Lead (نقش پیشنهادی)
- **Scope** — sequencer هر ابزار و journal پایدار با snapshot
- **Related design** — [صورت مسئله و پاسخ معماری](39-exchange-order-matching-README.md)

## 1. Context — زمینه و مسئله

کاربران سفارش خرید و فروش روی ابزار معاملاتی ثبت یا لغو می‌کنند. سیستم باید دفتر سفارش را با اولویت قیمت و زمان مدیریت کرده، معاملات را به شکل قطعی ثبت و داده بازار را منتشر کند.

**دامنهٔ تصمیم** — sequencer هر ابزار و journal پایدار با snapshot

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.99% در ساعات کاری فرضی.
- p99 تصمیم موتور تطبیق زیر 2ms؛ مسیر API و persistence جدا سنجیده شود.
- ترتیب قطعی فرمان‌ها در هر نماد و عدم تولید معامله تکراری.

**فرض ظرفیت**

- R = خواندن دفتر سفارش/تاریخچه و وضعیت؛ W = فرمان ثبت/لغو سفارش. نسبت میانگین Read:Write برابر `3:1` و در پیک `5:2` است.
- RPS میانگین: `15,000 Read + 5,000 Write`. RPS پیک: `100,000 Read + 40,000 Write = 140,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «crash پس از journal قبل از ACK و رقابت failover» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| چند matcher با lock مشترک | موازی‌سازی | ترتیب price-time در crash/retry پیچیده می‌شود | بررسی و کنار گذاشته شد |
| engine حافظه بدون journal | latency پایین | سفارش ACK شده ممکن است گم شود | بررسی و کنار گذاشته شد |
| sequencer هر ابزار و journal پایدار با snapshot | ترتیب ثابت و replay | ظرفیت یک نماد داغ و هزینه دوام | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**sequencer هر ابزار و journal پایدار با snapshot**

Gateway فرمان معتبر را به sequencer اختصاصی هر ابزار ارسال می‌کند. Matching Engine تک‌نویس (single writer) برای همان partition فرمان‌ها را به ترتیب اعمال می‌کند و journal پایدار و snapshot امکان replay را فراهم می‌کند. View خواندن و داده بازار از eventها جدا تولید می‌شوند؛ ACK مطابق مرز دوام قرارداد صادر می‌شود.

**قرارداد API و مدل داده**

- API نمونه: `POST /orders (client_order_id)`، `DELETE /orders/{id}`، `GET /market/{instrument}/orderbook`.
- داده‌ها: `Order(id, instrument, side, price, remaining_qty, sequence)`، `ExecutionTrade(id, buy_order_id, sell_order_id, qty, price)`، `CommandLog(instrument, sequence, command, status)`، `OrderbookSnapshot(instrument, sequence, state_ref)`.

**شرط صحت و مرز پذیرش**

sequence و trade ID در replay یکسان و رهبر قبلی fenced باشد.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — ترتیب ثابت و replay.
- **هزینه و ریسک پذیرفته‌شده** — ظرفیت یک نماد داغ و هزینه دوام.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: Failover فقط پس از اثبات آخرین sequence و fencing رهبر قبلی انجام می‌شود. کلید مشتری و فرمان از اجرای مجدد جلوگیری می‌کنند. read model ممکن است با تأخیر کوتاه به‌روزرسانی شود.
- امنیت: کنترل هویت و مجوز سفارش، محدودیت نرخ و ثبت کامل audit فرمان‌ها.
- پایش و اعتبارسنجی: p99 موتور، gap sequence، lag بازار، زمان replay و عدم توازن معاملات؛ تست ترتیب قطعی و failover.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| crash پس از journal قبل از ACK و رقابت failover | sequence و trade ID در replay یکسان و رهبر قبلی fenced باشد |
| Recovery test | همان سناریو را با قطع فرآیند در مرز ثبت نتیجه و سپس بازیابی اجرا کنید. شرط صحت بخش ۴ باید پس از بازیابی نیز برقرار باشد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.99% در ساعات کاری فرضی. p99 تصمیم موتور تطبیق زیر 2ms؛ مسیر API و persistence جدا سنجیده شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا قرارداد داده و API سناریو را با پیاده‌سازی پیشنهادی تطبیق دهید و آزمون بازگشت را آماده کنید. آزمون crash پس از journal قبل از ACK و رقابت failover با دادهٔ آزمایشی و بدون اثر بیرونی واقعی اجرا شود. نتیجه با قید «sequence و trade ID در replay یکسان و رهبر قبلی fenced باشد» مقایسه شود.

ورود ترافیک واقعی با یک گروه محدود و پس از موفقیت آزمون «crash پس از journal قبل از ACK و رقابت failover» انجام شود. معیارهای بخش ۲ در هر مرحله سنجیده شوند و در صورت نقض شرط صحت، گسترش انتشار متوقف شود.

**Rollback / Recovery**

ورود ابزار را pause، آخرین sequence را تثبیت و نسخه سازگار engine را از journal بازیابی کنید.

## 8. Review Trigger — شرایط بازنگری

عبور hot instrument از ظرفیت تک‌نویس. در بازنگری، مالک تصمیم شاخص‌های بخش ۲ و نتایج جدید آزمون‌های بخش ۶ را بررسی کند.

[بازگشت به صورت مسئله و پاسخ](39-exchange-order-matching-README.md)

</div>
