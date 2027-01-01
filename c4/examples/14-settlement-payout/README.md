<div dir="rtl">

# 14 — Merchant Settlement and Payout

**سامانه تسویه و واریز پذیرندگان** — پردازش دسته‌ای مالی و حسابرسی

## صورت مسئله

یک شبکه پرداخت باید پرداخت‌های نهایی را بر اساس پذیرنده، کارمزد و دوره زمانی تجمیع کند و مبلغ خالص قابل واریز را برای بانک تسویه ارسال کند. مغایرت یا شکست دسته واریز باید قابل بررسی و اجرای مجدد باشد.

### نیازمندی‌های عملکردی

- دریافت پرداخت‌های نهایی و محاسبه مطالبات پذیرنده
- اعمال کارمزد و تعدیلات نسخه‌دار
- ساخت Settlement Batch و دستورهای واریز
- ثبت نتیجه بانک و پیگیری موارد نامشخص

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۲۰ میلیون رکورد پرداخت روزانه و مهلت ساخت Batch برابر ۲ ساعت
- هر پرداخت نهایی فقط یک بار در یک دوره منطقی تسویه لحاظ شود

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Settlement Worker`، Class Diagram برای `Net Amount Calculator`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Merchant Settlement and Payout](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Payment Processing System | External System | ارسال پرداخت نهایی |
| Settlement Operator | Person | بررسی دوره تسویه |
| Merchant Settlement and Payout | Software System | سامانه تسویه و واریز پذیرندگان |
| Settlement Bank | External System | انجام واریز |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Payment Processing System | Merchant Settlement and Payout | Supplies finalized transactions |
| 2 | Settlement Operator | Merchant Settlement and Payout | Reviews settlement batches |
| 3 | Merchant Settlement and Payout | Settlement Bank | Submits and queries payouts |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Merchant Settlement and Payout](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Settlement Import API | Spring Boot | دریافت داده |
| Settlement Database | PostgreSQL | ذخیره تسویه |
| Settlement Worker | Java Batch | محاسبه تسویه |
| Settlement Console | React SPA | رابط بررسی |
| Settlement Management API | Spring Boot | مدیریت Batch |
| Payout Worker | Java Worker | ارسال واریز |

**دلیل انتخاب معماری:** داده پرداخت نهایی وارد مخزن تسویه می‌شود. Settlement Worker بر اساس دوره و پذیرنده مجموع را محاسبه می‌کند و Batch و اقلام آن را به‌صورت اتمیک نهایی می‌کند. Payout Worker فقط دستورهای ثبت‌شده را با کلید یکتا ارسال می‌کند و نتیجه نامشخص استعلام می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Payment Processing System | Settlement Import API | Payments / HTTPS |
| 2 | Settlement Import API | Settlement Database | Imports / SQL |
| 3 | Settlement Worker | Settlement Database | Reads payments and persists batch |
| 4 | Settlement Operator | Settlement Console | Browser |
| 5 | Settlement Console | Settlement Management API | Approves / HTTPS |
| 6 | Settlement Management API | Settlement Database | Changes batch state / SQL |
| 7 | Payout Worker | Settlement Database | Claims approved payouts |
| 8 | Payout Worker | Settlement Bank | Submit/query / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Settlement Worker`.

</div>

![C3 — Merchant Settlement and Payout](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Period Poller | Java | برداشت دوره |
| Settlement Coordinator | Java | هماهنگی تسویه |
| Fee Calculator | Java | محاسبه کارمزد |
| Net Amount Calculator | Java | محاسبه خالص واریز |
| Settlement Repository | Java | ثبت اقلام |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Period Poller | Settlement Coordinator | Starts due period |
| 2 | Settlement Coordinator | Settlement Repository | Loads eligible payments |
| 3 | Settlement Coordinator | Fee Calculator | Calculates fees |
| 4 | Settlement Coordinator | Net Amount Calculator | Totals net amount |
| 5 | Settlement Coordinator | Settlement Repository | Commits batch and items |
| 6 | Settlement Repository | Settlement Database | SQL |

### جریان اصلی پردازش

1. پرداخت‌های نهایی از منبع معتبر در مخزن تسویه ثبت می‌شوند.
2. Settlement Worker پرداخت‌های دوره و پذیرنده را انتخاب کرده و Net Amount Calculator مبلغ خالص را با کارمزد و تعدیلات نسخه‌دار محاسبه می‌کند.
3. Batch و اقلام آن با قید یکتا و کنترل تراز، نهایی و دستور واریز پایدار ایجاد می‌شوند.
4. Payout Worker دستور را با payout_id ثابت به بانک می‌فرستد؛ پاسخ نامشخص با همان مرجع استعلام می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Net Amount Calculator`.

</div>

![C4 — Merchant Settlement and Payout](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `NetAmountCalculator` | class | تجمیع مبالغ |
| `SettlementItem` | class | قلم محاسبه |
| `RoundingPolicy` | interface | سیاست گرد کردن |
| `NetAmount` | class | نتیجه تسویه |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Merchant Settlement and Payout](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `FINAL_PAYMENT` | ورودی نهایی |
| `FEE_VERSION` | نسخه کارمزد |
| `SETTLEMENT_BATCH` | دسته تسویه |
| `SETTLEMENT_ITEM` | ردیف تسویه |
| `PAYOUT_ORDER` | دستور واریز |

**قیدهای مهم داده:** payment_id در SETTLEMENT_ITEM یکتا و ترکیب merchant، period و ارز در Batch بر اساس فرض مسئله یکتا است. payout_id در ارسال و استعلام پایدار می‌ماند.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | قید یکتای تخصیص پرداخت و تراز مبلغ خالص |
| Idempotency | شناسه Batch و دستور واریز در تمام تلاش‌ها ثابت |
| Auditability | ثبت نسخه کارمزد، اقلام و نتیجه هر واریز |
| Scalability | تقسیم دوره بر اساس پذیرنده و پردازش دسته‌ای |
| Reliability | استعلام وضعیت و عدم تکرار کورکورانه دستور مالی |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** بانک دستور واریز را پذیرفته ولی پاسخ شبکه گم شده است.
- **تصمیم معماری و trade-off:** دستور مالی با مرجع ثابت استعلام می‌شود؛ ارسال تازه بدون روشن شدن وضعیت مجاز نیست.
- **اعتبارسنجی پیش از بهره‌برداری:** تست batch تکراری، اختلاف مجموع کارمزد و وضعیت نامشخص بانک.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Immutable Settlement Batches and Idempotent Payouts](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
