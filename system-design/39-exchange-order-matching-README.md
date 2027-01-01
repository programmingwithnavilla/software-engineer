<div dir="rtl">

# 39 Exchange Order Matching

[ADR-0001 — سند تصمیم معماری](39-exchange-order-matching-ADR.md)

**سطح ۴ — حساس مالی و پردازش قابل اعتماد**

**موتور تطبیق سفارش بازار معاملات — تمرکز: Ordering قطعی و تأخیر بسیار پایین**

**صورت مسئله:** کاربران سفارش خرید و فروش روی ابزار معاملاتی ثبت یا لغو می‌کنند. سیستم باید دفتر سفارش را با اولویت قیمت و زمان مدیریت کرده، معاملات را به شکل قطعی ثبت و داده بازار را منتشر کند.

**Functional Requirements**

- ثبت، اصلاح و لغو سفارش با شناسه یکتا.
- تطبیق سفارش‌ها با اولویت قیمت/زمان در هر ابزار.
- ثبت معاملات و وضعیت باقیمانده سفارش.
- انتشار داده بازار و تاریخچه سفارش/معامله.

**Non-Functional Requirements / SLO**

- Availability هدف 99.99% در ساعات کاری فرضی.
- p99 تصمیم موتور تطبیق زیر 2ms؛ مسیر API و persistence جدا سنجیده شود.
- ترتیب قطعی فرمان‌ها در هر نماد و عدم تولید معامله تکراری.

**Traffic & Capacity — Read/Write Ratio**

- R = خواندن دفتر سفارش/تاریخچه و وضعیت؛ W = فرمان ثبت/لغو سفارش. نسبت میانگین Read:Write برابر `3:1` و در پیک `5:2` است.
- RPS میانگین: `15,000 Read + 5,000 Write`. RPS پیک: `100,000 Read + 40,000 Write = 140,000` عملیات در ثانیه.
- با فرض 5,000 رخداد یا رکورد پایدار در ثانیه و 800 B داده منطقی برای هر مورد، حجم روزانه `5,000 × 86,400 × 800 ≈ 345.6 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 1,000 B خروجی Read و 200 B ورودی Write، حدود `100,000 × 1,000 + 40,000 × 200 = 108 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 30 روز رویداد داغ و آرشیو بلندمدت مطابق فرض. ویژگی بار: نماد بسیار پرتراکنش باعث hot partition می‌شود و fan-out بازار بالا است.

**API & Data Model**

- API نمونه: `POST /orders (client_order_id)`، `DELETE /orders/{id}`، `GET /market/{instrument}/orderbook`.
- داده‌ها: `Order(id, instrument, side, price, remaining_qty, sequence)`، `ExecutionTrade(id, buy_order_id, sell_order_id, qty, price)`، `CommandLog(instrument, sequence, command, status)`، `OrderbookSnapshot(instrument, sequence, state_ref)`.

**Proposed Architecture**

Gateway فرمان معتبر را به sequencer اختصاصی هر ابزار ارسال می‌کند. Matching Engine تک‌نویس (single writer) برای همان partition فرمان‌ها را به ترتیب اعمال می‌کند و journal پایدار و snapshot امکان replay را فراهم می‌کند. View خواندن و داده بازار از eventها جدا تولید می‌شوند؛ ACK مطابق مرز دوام قرارداد صادر می‌شود.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: Failover فقط پس از اثبات آخرین sequence و fencing رهبر قبلی انجام می‌شود. کلید مشتری و فرمان از اجرای مجدد جلوگیری می‌کنند. read model ممکن است با تأخیر کوتاه به‌روزرسانی شود.
- امنیت: کنترل هویت و مجوز سفارش، محدودیت نرخ و ثبت کامل audit فرمان‌ها.
- پایش و اعتبارسنجی: p99 موتور، gap sequence، lag بازار، زمان replay و عدم توازن معاملات؛ تست ترتیب قطعی و failover.

**Technical Team Lead Follow-up:** چرا چند Worker مستقل روی یک دفتر سفارش با lockهای معمولی راهکار ساده‌ای نیست؟

پاسخ پیشنهادی: ترتیب deterministic قیمت/زمان و جلوگیری از اجرای دوباره مهم است. یک single writer برای هر ابزار این مرز را روشن می‌کند؛ مقیاس بر اساس ابزار افزایش می‌یابد.

[بازگشت به فهرست](README.md)

</div>
