<div dir="rtl">

# 32 Payment Orchestration

[ADR-0001 — سند تصمیم معماری](32-payment-orchestration-ADR.md)

**سطح ۴ — حساس مالی و پردازش قابل اعتماد**

**هماهنگ‌سازی پرداخت چنددرگاهی — تمرکز: Idempotency و نتیجه نامشخص بیرونی**

**صورت مسئله:** پلتفرم با چند ارائه‌دهنده پرداخت همکاری می‌کند و درگاه مناسب را به‌صورت پویا انتخاب می‌کند. پاسخ timeout ممکن است به معنی شکست قطعی پرداخت نباشد و تلاش نادرست می‌تواند برداشت دوباره ایجاد کند.

**Functional Requirements**

- ایجاد Payment Intent با کلید یکتا.
- انتخاب درگاه بر اساس سلامت و سیاست مسیر.
- پذیرش callback معتبر، استعلام نتیجه نامشخص و مشاهده وضعیت.
- بازپرداخت کامل یا جزئی با ثبت تاریخچه اقدام‌ها.

**Non-Functional Requirements / SLO**

- Availability هدف 99.95% برای پذیرش درخواست.
- p95 پردازش داخلی کمتر از 100ms؛ زمان PSP جدا اندازه‌گیری شود.
- تغییر وضعیت قطعی فقط با شواهد معتبر و بدون ثبت دوباره برداشت.

**Traffic & Capacity — Read/Write Ratio**

- R = استعلام وضعیت و تاریخچه؛ W = ایجاد Intent، callback یا عملیات بازپرداخت. نسبت میانگین Read:Write برابر `3:1` و در پیک `3:1` است.
- RPS میانگین: `6,000 Read + 2,000 Write`. RPS پیک: `24,000 Read + 8,000 Write = 32,000` عملیات در ثانیه.
- با فرض 2,000 رخداد یا رکورد پایدار در ثانیه و 1,500 B داده منطقی برای هر مورد، حجم روزانه `2,000 × 86,400 × 1,500 ≈ 259.2 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 700 B خروجی Read و 500 B ورودی Write، حدود `24,000 × 700 + 8,000 × 500 = 20.8 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 90 روز آنلاین، سپس آرشیو حسابرسی طبق سیاست فرضی. ویژگی بار: هنگام قطعی یک PSP حجم callback و استعلام بازیابی افزایش پیدا می‌کند.

**API & Data Model**

- API نمونه: `POST /payment-intents (Idempotency-Key)`، `POST /providers/{provider}/callbacks`، `POST /payment-intents/{id}/refunds`.
- داده‌ها: `PaymentIntent(merchant_id, idempotency_key, status, amount)`، `PaymentAttempt(intent_id, provider, operation_id, provider_ref)`، `Refund(intent_id, operation_id, status, amount)`.

**Proposed Architecture**

Payment API چرخه CREATED→PENDING→SUCCEEDED/FAILED/UNKNOWN را در Distributed SQL یا DB رابطه‌ای شاردشده ثبت می‌کند. Routing Engine فقط قبل از شروع تلاش تصمیم مسیر می‌گیرد. Adapter هر PSP کلید پایدار operation_id را استفاده می‌کند و Recovery Worker وضعیت UNKNOWN را با API استعلام حل می‌کند. cache سلامت درگاه فقط راهنمای تخصیص درخواست جدید است.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: در timeout پس از ارسال، Intent نامشخص می‌ماند و روی PSP دیگر پرداخت تازه آغاز نمی‌شود. امضای callback کنترل و تغییر وضعیت با compare-and-set اعمال می‌شود. بازپرداخت هم کلید مستقل و کنترل مجموع مبلغ دارد.
- امنیت: secret و توکن PSP خارج از مخزن داده پرداخت نگهداری شوند؛ payload حساس در log عمومی ذخیره نشود.
- پایش و اعتبارسنجی: نرخ موفقیت هر PSP، timeout، عمر UNKNOWN، رخدادهای callback نامعتبر و اختلاف بازپرداخت؛ تست timeout پس از موفقیت بیرونی.

**Technical Team Lead Follow-up:** چه زمانی failover خودکار به PSP دیگر مجاز است؟

پاسخ پیشنهادی: برای Intentی که هنوز عملیات بیرونی را شروع نکرده یا شکست قطعی قابل اثبات دارد؛ نتیجه نامشخص ابتدا استعلام می‌شود.

[بازگشت به فهرست](README.md)

</div>
