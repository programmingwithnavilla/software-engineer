<div dir="rtl">

# 15 — Bank Loan Origination Workflow

**سامانه تشکیل پرونده و ارزیابی وام بانکی** — گردش کار و تصمیم‌گیری نسخه‌دار

## صورت مسئله

بانک قصد دارد درخواست تسهیلات را دریافت، مدارک را بررسی، استعلام اعتباری را از سامانه بیرونی دریافت و بر اساس سیاست‌های نسخه‌دار تصمیم اولیه را تعیین کند. پرونده‌های خاص توسط کارشناس بررسی می‌شوند و نتیجه تأییدشده برای سامانه تسهیلات بانک ارسال می‌شود.

### نیازمندی‌های عملکردی

- ثبت درخواست و بارگذاری مدارک
- استعلام اعتباری و ارزیابی سیاست
- مدیریت پرونده، بررسی انسانی و دلایل تصمیم
- ارسال درخواست تأیید نهایی به سامانه تسهیلات

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۱۰۰٬۰۰۰ درخواست در روز و تحمل قطعی سرویس استعلام
- تصمیم هر پرونده باید با نسخه سیاست و داده استعلام قابل توضیح باشد

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Assessment Worker`، Class Diagram برای `Credit Policy Engine`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Bank Loan Origination Workflow](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Loan Applicant | Person | درخواست تسهیلات |
| Credit Analyst | Person | بررسی پرونده |
| Bank Loan Origination Workflow | Software System | سامانه تشکیل پرونده و ارزیابی وام بانکی |
| Credit Bureau | External System | استعلام اعتباری |
| Loan Core System | External System | ثبت وام تأییدشده |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Loan Applicant | Bank Loan Origination Workflow | Submits loan request |
| 2 | Credit Analyst | Bank Loan Origination Workflow | Reviews applications |
| 3 | Bank Loan Origination Workflow | Credit Bureau | Requests credit assessment |
| 4 | Bank Loan Origination Workflow | Loan Core System | Registers approved loan |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Bank Loan Origination Workflow](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Loan Portal | React SPA | رابط درخواست |
| Loan Workflow API | Spring Boot | مدیریت پرونده |
| Loan Case Database | PostgreSQL | مخزن پرونده |
| Document Store | S3-compatible | مخزن مدارک |
| Assessment Worker | Java Worker | ارزیابی و استعلام |

**دلیل انتخاب معماری:** API پرونده مدارک و وضعیت را ثبت می‌کند. Workflow Worker فعالیت استعلام و ارزیابی را به‌صورت قابل بازیابی پیش می‌برد. نتیجه بیرونی snapshot و شناسه مرجع دارد. تصمیم اولیه نسخه‌دار ثبت می‌شود و پرونده نیازمند بررسی با قاعده گردش کار به کارشناس ارجاع می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Loan Applicant | Loan Portal | Browser |
| 2 | Credit Analyst | Loan Portal | Browser |
| 3 | Loan Portal | Loan Workflow API | Apply / review / HTTPS |
| 4 | Loan Workflow API | Loan Case Database | Case and task / SQL |
| 5 | Loan Workflow API | Document Store | Upload document / HTTPS |
| 6 | Assessment Worker | Loan Case Database | Claims tasks and writes assessment |
| 7 | Assessment Worker | Credit Bureau | Credit check / HTTPS |
| 8 | Assessment Worker | Loan Core System | Approved loan registration / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Assessment Worker`.

</div>

![C3 — Bank Loan Origination Workflow](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Workflow Poller | Java | برداشت فعالیت |
| Assessment Coordinator | Java | هماهنگی ارزیابی |
| Credit Bureau Adapter | HTTP Client | استعلام اعتبار |
| Credit Policy Engine | Java | ارزیابی سیاست |
| Assessment Repository | Java | ثبت شواهد |
| Loan Core Adapter | HTTP Client | ثبت پرونده تأییدشده |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Workflow Poller | Assessment Coordinator | Starts task |
| 2 | Assessment Coordinator | Credit Bureau Adapter | Queries credit |
| 3 | Credit Bureau Adapter | Credit Bureau | HTTPS |
| 4 | Assessment Coordinator | Credit Policy Engine | Evaluates policy |
| 5 | Assessment Coordinator | Assessment Repository | Persists evidence |
| 6 | Assessment Repository | Loan Case Database | SQL |
| 7 | Assessment Coordinator | Loan Core Adapter | Registers after approval |
| 8 | Loan Core Adapter | Loan Core System | HTTPS |

### جریان اصلی پردازش

1. Application API پرونده و مراجع امن مدارک را ثبت می‌کند و مرحله بعدی Workflow را ایجاد می‌کند.
2. Assessment Worker استعلام اعتباری را با شناسه پایدار انجام می‌دهد و پاسخ معتبر همراه مرجع و زمان ثبت می‌شود.
3. Credit Policy Engine ارزیابی را با نسخه مشخص سیاست اجرا می‌کند و نتیجه و دلایل تصمیم ثبت می‌شوند.
4. پرونده نیازمند بررسی به کارشناس ارجاع می‌شود و فقط پس از تأیید نهایی، درخواست با application_id پایدار به سامانه تسهیلات ارسال می‌شود.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Credit Policy Engine`.

</div>

![C4 — Bank Loan Origination Workflow](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CreditPolicyEngine` | class | ارزیابی سیاست |
| `CreditRule` | interface | قرارداد قانون |
| `CreditProfile` | class | داده مورد استفاده |
| `Assessment` | class | نتیجه قابل توضیح |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Bank Loan Origination Workflow](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `LOAN_APPLICATION` | درخواست تسهیلات |
| `APPLICATION_DOCUMENT` | مدارک |
| `CREDIT_POLICY_VERSION` | نسخه معیار تصمیم |
| `ASSESSMENT` | ارزیابی ثبت‌شده |
| `CASE_REVIEW` | بررسی انسانی |

**قیدهای مهم داده:** مدارک با کلید امن در مخزن فایل ذخیره می‌شوند. ارزیابی نسخه سیاست و مرجع استعلام را ثبت می‌کند. ثبت وام تأییدشده با application_id پایدار است.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability | کارهای workflow پایدار، Retry با timeout و ثبت خطای استعلام |
| Security | مالکیت مدارک، دسترسی کارشناس و رمزنگاری داده حساس |
| Auditability | نسخه سیاست، داده ارزیابی و تاریخچه تصمیم |
| Consistency | گذار شرطی پرونده و ارسال تنها پس از تأیید نهایی |
| Scalability | Worker قابل افزایش و جداسازی بارگذاری فایل |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** سرویس استعلام اعتباری چند ساعت دردسترس نیست.
- **تصمیم معماری و trade-off:** پرونده در وضعیت انتظار استعلام پایدار می‌ماند؛ تصمیم نهایی بر اساس داده نامعتبر گرفته نمی‌شود. Retry یا بررسی انسانی طبق سیاست انجام می‌شود.
- **اعتبارسنجی پیش از بهره‌برداری:** تست قطع سرویس استعلام، تغییر سیاست وسط پرونده و ارسال تکراری ثبت وام.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Durable Loan Workflow with Versioned Decisions](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
