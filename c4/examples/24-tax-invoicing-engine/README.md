<div dir="rtl">

# 24 — Tax and Invoice Calculation Engine

**موتور محاسبه مالیات و صدور فاکتور** — قانون نسخه‌دار، rounding و بازتولید تاریخی

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

یک پلتفرم فروش با حوزه‌های مالیاتی متفاوت باید مبلغ فاکتور را طبق قواعد فرضی معتبر در زمان تراکنش محاسبه و فاکتور صادرشده را برای حسابرسی قابل بازتولید کند.

**نیازمندی‌های عملکردی**

- مدیریت قوانین نرخ با حوزه، نوع کالا، بازه مؤثر و تأیید انتشار.
- محاسبه Quote شامل تخفیف، مالیات، گرد کردن و اقلام فاکتور.
- صدور فاکتور نهایی با snapshot قواعد و مبلغ‌ها و منع تغییر مستقیم آن.
- صدور Credit Note با ارجاع به فاکتور قبلی و گزارش جمع مالیات.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability محاسبه 99.99%. p95 محاسبه تا 100 قلم زیر 120ms.
- p95 صدور فاکتور زیر 300ms، در شرایط بار فرضی.
- مجموع اقلام، مالیات و گرد کردن با total فاکتور برابر باشد. نتیجه تاریخی deterministic.
- بار پیک تمرینی 24,000 Read/s برای محاسبه بدون اثر پایدار و مشاهده فاکتور و 3,000 Write/s برای صدور فاکتور یا Credit Note.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Tax Calculator`، نمودار Class برای `Rounding Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Tax and Invoice Calculation Engine](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Checkout System | External System | Requests tax and invoices |
| Finance Admin | Person | Publishes tax rules |
| Accounting System | External System | Receives posted invoices |
| Tax and Invoice Calculation Engine | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Checkout System | Tax and Invoice Calculation Engine | Calculates tax and issues invoice |
| 2 | Finance Admin | Tax and Invoice Calculation Engine | Manages versioned rules |
| 3 | Tax and Invoice Calculation Engine | Accounting System | Exports issued documents |

## C2 — Container

</div>

![C2 — Tax and Invoice Calculation Engine](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Invoice API | Spring Boot | Calculates and issues invoices |
| Rule Publisher | Spring Boot | Approves and activates rules |
| Tax Calculator | Java Service | Deterministic line calculation |
| Invoice DB | PostgreSQL | Invoices and policy versions |
| Document Worker | Java Worker | Builds PDF and exports |
| Invoice Store | Object Storage | Immutable issued documents |

**دلیل انتخاب معماری**

Rule Publisher نسخه تأییدشده را در Rule DB و snapshot منتشر می‌کند. Calculator با effective_at و نسخه rule محاسبه deterministic انجام می‌دهد. Invoice Service snapshot اقلام و نسخه قانون را به‌صورت اتمیک ثبت می‌کند. Document Worker از داده صادرشده PDF می‌سازد. partition بر tenant و دوره صدور.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Checkout System | Invoice API | Calculate and issue / HTTPS |
| 2 | Finance Admin | Rule Publisher | Approves rule / HTTPS |
| 3 | Rule Publisher | Invoice DB | Writes versions / SQL |
| 4 | Invoice API | Tax Calculator | Amounts / gRPC |
| 5 | Tax Calculator | Invoice DB | Reads effective policy / SQL |
| 6 | Invoice API | Invoice DB | Commits invoice + lines / SQL |
| 7 | Document Worker | Invoice DB | Claims issued invoices / SQL |
| 8 | Document Worker | Invoice Store | Stores PDF / HTTPS |
| 9 | Document Worker | Accounting System | Exports invoice / HTTPS |

## C3 — Component

Container انتخاب‌شده `Tax Calculator`.

</div>

![C3 — Tax and Invoice Calculation Engine](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Calculation Handler | Java | Validates input |
| Calculation Service | Java | Coordinates line totals |
| Rule Selector | Java | Resolves effective rule |
| Rounding Policy | Java | Allocates rounding deterministically |
| Rule Repository | Java / JDBC | Loads immutable rule version |
| Line Tax Engine | Java | Computes per-line taxes |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Invoice API | Calculation Handler | gRPC |
| 2 | Calculation Handler | Calculation Service | Calculates |
| 3 | Calculation Service | Rule Selector | Selects rule |
| 4 | Rule Selector | Rule Repository | Loads version |
| 5 | Rule Repository | Invoice DB | SQL |
| 6 | Calculation Service | Line Tax Engine | Computes each line |
| 7 | Calculation Service | Rounding Policy | Allocates residual |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Rounding Policy`. کلاس `RoundingPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Tax and Invoice Calculation Engine](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `RoundingPolicy` | class | Allocates smallest units |
| `TaxLine` | class | Unrounded tax |
| `Currency` | class | Currency precision |
| `RoundedInvoice` | class | Balanced invoice result |

## طراحی دیتابیس — ERD

</div>

![ERD — Tax and Invoice Calculation Engine](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `TAX_RULE` | Versioned rule |
| `INVOICE` | Issued invoice |
| `INVOICE_LINE` | Immutable line |
| `CREDIT_NOTE` | Correction |

**قیدهای مهم داده**

شماره فاکتور در حوزه tenant یکتا و بازه قواعد به‌صورت معتبر تعریف می‌شود. جمع مالیات و اقلام با total ثبت‌شده برابر است. اصلاح با Credit Note و ارجاع به اصل صورت می‌گیرد.

**API پیشنهادی**

`POST /tax:calculate`، `POST /invoices (Idempotency-Key)`، `GET /invoices/{id}`، `POST /invoices/{id}/credit-notes`. نتیجه محاسبه شامل `rule_version` و اجزای مبلغ.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | نسخه cache باید معتبر و محدوده زمانی روشن داشته باشد. با نبود قانون معتبر صدور متوقف شود و خطای قابل اقدام برگردد. retry صدور با hash درخواست، همان شماره و مبلغ را برگرداند. |
| Security / Privacy | تفکیک نویسنده و تأییدکننده rule. audit انتشار و scope tenant. اسناد صادره فقط از مسیر مجاز قابل دریافت باشند. |
| Observability / Testing | اختلاف total و line، cache rule age، نرخ صدور ناموفق و نسخه نامعتبر. تست مرز تاریخی، ارز با precision متفاوت، تخفیف و round-off. |
| Scalability / Trade-off | پیش‌محاسبه snapshot قواعد latency را کم می‌کند. انعطاف تفسیر قواعد در runtime بدون versioning نتیجه تاریخی را مبهم می‌کند. |

## سؤال تکمیلی Technical Team Lead

اگر نرخ مالیات یک ماه بعد به صورت اصلاحی تغییر کند چه کنیم؟

**پاسخ پیشنهادی**

فاکتور قبلی در نسخه اصلی حفظ می‌شود. اصلاح از طریق سند اصلاحی با ارجاع و قواعد معتبر همان اصلاح صورت می‌گیرد. تاریخچه قابل بازتولید می‌ماند.

**برنامه اجرا و مسئولیت تیم‌ها**

Golden dataset با تیم مالی برای قواعد و rounding ساخته شود. rollout نسخه جدید با اجرای موازی محاسبه و بررسی اختلاف انجام شود.

[بازگشت به فهرست](../../README.md)

</div>
