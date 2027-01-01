<div dir="rtl">

# 83 — سامانه درخواست و تأیید هزینه سازمانی

[ADR-0001 — سند تصمیم معماری](ADR.md)

**سطح سختی:** مقدماتی · **تمرین معماری:** C4 / C1–C4

## صورت مسئله

کارکنان سازمان درخواست بازپرداخت هزینه ثبت می‌کنند و مدیر مربوطه درخواست را تأیید یا رد می‌کند. در صورت تأیید، درخواست پرداخت برای سامانه مالی سازمان ارسال می‌شود. کارمند باید بتواند وضعیت را مشاهده کند.

### نیازمندی‌های عملکردی

- ثبت درخواست هزینه، مبلغ، دسته و توضیحات
- تأیید یا رد توسط مدیر مجاز
- ارسال درخواست تأییدشده به سامانه مالی
- نمایش تاریخچه تصمیم‌ها و وضعیت پرداخت

### نیازمندی‌های غیرعملکردی

- کنترل دسترسی مبتنی بر نقش
- جلوگیری از تأیید و ارسال دوباره درخواست

### خواسته‌های سؤال

1. **C1 — System Context:** کاربران و سیستم‌های بیرونی و مرز سامانه را مشخص کنید.
2. **C2 — Container:** برنامه‌ها و مخزن‌های داده، فناوری و ارتباط‌ها را طراحی کنید.
3. **C3 — Component:** اجزای داخلی `Expense API` و ارتباطشان را نمایش دهید.

4. **C4 — Code:** نمودار کلاس Component مربوط به Approval Policy را طراحی کنید.
5. **ERD:** ساختار دیتابیس و قیدهای موردنیاز را طراحی کنید.
6. راهکار نیازمندی‌های غیرعملکردی را توضیح دهید.

## پاسخ نمونه

### سطح ۱: C1 — System Context

**به چه سؤالی پاسخ می‌دهد؟** چه افراد و سیستم‌هایی با سامانه در ارتباط هستند؟

</div>

![C1 — System Context Diagram](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Employee | Person | ثبت ادعاهای هزینه |
| Approver | Person | تأیید یا رد |
| Employee Expense System | Software System | اجرای نیازمندی‌های سامانه مورد طراحی |
| Finance System | External System | انجام بازپرداخت |

### سطح ۲: C2 — Container

**به چه سؤالی پاسخ می‌دهد؟** سامانه از چه برنامه‌ها و مخزن‌های داده‌ای ساخته شده است و چگونه با هم ارتباط دارند؟

</div>

![C2 — Container Diagram](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Expense Portal | React SPA | رابط ثبت و تأیید |
| Expense API | Spring Boot | مدیریت گردش کار |
| Expense Database | PostgreSQL | ذخیره درخواست و تاریخچه |

#### تصمیم طراحی

درخواست چرخه وضعیت SUBMITTED، APPROVED یا REJECTED و سپس PAID دارد. سامانه مالی برای یک شناسه درخواست ثابت باید ارسال تکراری را تشخیص دهد. تصمیم تأیید در دیتابیس ثبت می‌شود.

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Employee | Expense Portal | Uses / browser |
| 2 | Approver | Expense Portal | Uses / browser |
| 3 | Expense Portal | Expense API | Submits / reviews / HTTPS |
| 4 | Expense API | Expense Database | Reads / writes / SQL |
| 5 | Expense API | Finance System | Requests payment / HTTPS |

### سطح ۳: C3 — Component

**به چه سؤالی پاسخ می‌دهد؟** داخل یکی از Containerها چه اجزایی وجود دارد؟ در این تمرین `Expense API` را انتخاب کرده‌ایم.

</div>

![C3 — Component Diagram](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Expense Controller | Spring MVC | دریافت درخواست |
| Expense Workflow | Java | گردش کار درخواست |
| Approval Policy | Java | بررسی مجوز تأیید |
| Expense Repository | Java | ثبت تغییر وضعیت |
| Finance Adapter | Java HTTP Client | ارسال پرداخت تأییدشده |

#### ارتباط‌ها

| # | مبدأ | مقصد | ارتباط / پروتکل |
| ---: | --- | --- | --- |
| 1 | Expense Portal | Expense Controller | HTTPS / JSON |
| 2 | Expense Controller | Expense Workflow | Submit / approve / reject |
| 3 | Expense Workflow | Approval Policy | Checks approval authority |
| 4 | Expense Workflow | Expense Repository | Stores state and history |
| 5 | Expense Workflow | Finance Adapter | Requests approved payment |
| 6 | Expense Repository | Expense Database | SQL |
| 7 | Finance Adapter | Finance System | Payment request / HTTPS |

### سطح ۴: C4 — Code

**به چه سؤالی پاسخ می‌دهد؟** یکی از Componentها چگونه با کلاس‌ها، رابط‌ها، توابع و ساختارهای داده پیاده‌سازی شده است؟

#### الف) طراحی کد (Class Diagram)

در این سطح Component مربوط به `Approval Policy` از نمودار C3 را انتخاب می‌کنیم.

</div>

![C4 — Class Diagram of Approval Policy](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `ApprovalPolicy` | class | اجرای قوانین مجاز بودن تأیید |
| `ApprovalRule` | interface | قرارداد قوانین تأیید |
| `ApproverRoleRule` | class | بررسی نقش تأییدکننده |
| `AssignedManagerRule` | class | بررسی مدیر مرتبط با کارمند |
| `PendingClaimRule` | class | بررسی وضعیت در انتظار تأیید |
| `ApprovalContext` | class | زمینه تصمیم‌گیری برای مجوز |
| `Decision` | class | نتیجه مجاز بودن اقدام |

#### ب) طراحی ساختار دیتابیس (ERD)

در این نمودار ساختار داده مرتبط با `Expense Repository` و داده‌های موردنیاز فرایندهای سیستم را نمایش می‌دهیم. سایر فیلدهای عملیاتی موردنیاز را می‌توان در طراحی نهایی اضافه کرد.

</div>

![Database Design — Entity Relationship Diagram](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `EMPLOYEE` | کارمند و مدیر سازمانی |
| `EXPENSE_CLAIM` | درخواست هزینه |
| `APPROVAL` | تاریخچه تأیید یا رد |
| `REIMBURSEMENT` | پیگیری بازپرداخت |

#### قیدهای مهم دیتابیس

- manager_id به کارمند دیگری اشاره می‌کند و برای مدیر سطح بالا می‌تواند تهی باشد.
- تغییر وضعیت درخواست فقط در گذارهای مجاز است. برای یک درخواست، یک بازپرداخت منطقی با کلید یکتا ایجاد می‌شود.
- ارسال مجدد پرداخت با شناسه همان درخواست مالی انجام می‌شود.

## پاسخ به نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Security | کنترل نقش و ارتباط مدیر با کارمند در Approval Policy |
| Consistency | گذار وضعیت شرطی از SUBMITTED به APPROVED یا REJECTED |
| Idempotency | شناسه یکتای درخواست پرداخت و پیگیری پاسخ سامانه مالی |
| Auditability | ثبت تاریخچه APPROVAL همراه شناسه مدیر، زمان و دلیل |
| Reliability | رصد درخواست‌های مالی ناموفق و امکان تلاش مجدد |

## نکته امتحانی

مدیر به‌عنوان Person و سامانه مالی External System معرفی می‌شود. وضعیت‌های درخواست به منطق Component گردش کار مربوط‌اند.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
