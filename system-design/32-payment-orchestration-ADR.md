<div dir="rtl">

# ADR-0001 — Persistent payment attempts with UNKNOWN reconciliation

**32 — Payment Orchestration**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Payment Routing و PSP Integration (نقش پیشنهادی)
- **Scope** — state machine و operation ID ثابت در هر تلاش، routing قبل از شروع
- **Related design** — [صورت مسئله و پاسخ معماری](32-payment-orchestration-README.md)

## 1. Context — زمینه و مسئله

پلتفرم با چند ارائه‌دهنده پرداخت همکاری می‌کند و درگاه مناسب را به‌صورت پویا انتخاب می‌کند. پاسخ timeout ممکن است به معنی شکست قطعی پرداخت نباشد و تلاش نادرست می‌تواند برداشت دوباره ایجاد کند.

**دامنهٔ تصمیم** — state machine و operation ID ثابت در هر تلاش، routing قبل از شروع

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.95% برای پذیرش درخواست.
- p95 پردازش داخلی کمتر از 100ms؛ زمان PSP جدا اندازه‌گیری شود.
- تغییر وضعیت قطعی فقط با شواهد معتبر و بدون ثبت دوباره برداشت.

**فرض ظرفیت**

- R = استعلام وضعیت و تاریخچه؛ W = ایجاد Intent، callback یا عملیات بازپرداخت. نسبت میانگین Read:Write برابر `3:1` و در پیک `3:1` است.
- RPS میانگین: `6,000 Read + 2,000 Write`. RPS پیک: `24,000 Read + 8,000 Write = 32,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «PSP پرداخت کند اما پاسخ نرسد» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| failover فوری PSP پس از timeout | سرعت | دو برداشت بیرونی ممکن است | بررسی و کنار گذاشته شد |
| پرداخت بدون state پایدار | ساده | crash مانع تعیین نتیجه می‌شود | بررسی و کنار گذاشته شد |
| state machine و operation ID ثابت در هر تلاش، routing قبل از شروع | جلوگیری از تکرار ناخواسته و audit | نیاز به استعلام و handling UNKNOWN | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**state machine و operation ID ثابت در هر تلاش، routing قبل از شروع**

Payment API چرخه CREATED→PENDING→SUCCEEDED/FAILED/UNKNOWN را در Distributed SQL یا DB رابطه‌ای شاردشده ثبت می‌کند. Routing Engine فقط قبل از شروع تلاش تصمیم مسیر می‌گیرد. Adapter هر PSP کلید پایدار operation_id را استفاده می‌کند و Recovery Worker وضعیت UNKNOWN را با API استعلام حل می‌کند. cache سلامت درگاه فقط راهنمای تخصیص درخواست جدید است.

**قرارداد API و مدل داده**

- API نمونه: `POST /payment-intents (Idempotency-Key)`، `POST /providers/{provider}/callbacks`، `POST /payment-intents/{id}/refunds`.
- داده‌ها: `PaymentIntent(merchant_id, idempotency_key, status, amount)`، `PaymentAttempt(intent_id, provider, operation_id, provider_ref)`، `Refund(intent_id, operation_id, status, amount)`.

**شرط صحت و مرز پذیرش**

تلاش PSP دیگر تا تعیین نتیجه قطعی آغاز نشود.

**قرارداد اجرایی و مرز سازگاری**

Operation ID تلاش به PSP، مبلغ، ارز و payee ثابت bind شود. نقطه تصمیم routing فقط قبل از ارسال قطعی است. در timeout از query یا duplicate-safe retry استفاده شود. PSP فاقد قرارداد تعیین نتیجه نیازمند review است.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — جلوگیری از تکرار ناخواسته و audit.
- **هزینه و ریسک پذیرفته‌شده** — نیاز به استعلام و handling UNKNOWN.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: در timeout پس از ارسال، Intent نامشخص می‌ماند و روی PSP دیگر پرداخت تازه آغاز نمی‌شود. امضای callback کنترل و تغییر وضعیت با compare-and-set اعمال می‌شود. بازپرداخت هم کلید مستقل و کنترل مجموع مبلغ دارد.
- امنیت: secret و توکن PSP خارج از مخزن داده پرداخت نگهداری شوند؛ payload حساس در log عمومی ذخیره نشود.
- پایش و اعتبارسنجی: نرخ موفقیت هر PSP، timeout، عمر UNKNOWN، رخدادهای callback نامعتبر و اختلاف بازپرداخت؛ تست timeout پس از موفقیت بیرونی.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| PSP پرداخت کند اما پاسخ نرسد | تلاش PSP دیگر تا تعیین نتیجه قطعی آغاز نشود |
| callback موفق با مبلغ متفاوت و استعلام بعدی منطبق با Intent | callback ناسازگار رد و receipt معتبر تأیید شود. هیچ PSP تازه تا تعیین نتیجه قطعی تلاش قبلی انتخاب نشود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.95% برای پذیرش درخواست. p95 پردازش داخلی کمتر از 100ms؛ زمان PSP جدا اندازه‌گیری شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

PSP sandbox با callback duplicate، timeout بعد از effect و refund آزموده شود. سپس ترافیک کم merchant دارای reconciliation کنترل‌شده.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

routing تازه را به نسخه پایدار برگردانید و تلاش‌های جاری را reconcile کنید.

## 8. Review Trigger — شرایط بازنگری

سن UNKNOWN و نرخ موفقیت PSP. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](32-payment-orchestration-README.md)

</div>
