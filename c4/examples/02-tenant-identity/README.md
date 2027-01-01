<div dir="rtl">

# 02 — Multi Tenant Identity and Authorization

**هویت و مجوز چندمستاجری سازمانی** — امنیت و جداسازی داده

## صورت مسئله

یک پلتفرم SaaS برای چند سازمان باید ورود کاربران، عضویت در سازمان‌ها، نقش‌ها و مجوز دسترسی به منابع را مدیریت کند. سامانه‌های محصول برای تصمیم مجوز به سرویس مرکزی مراجعه می‌کنند و مدیر هر سازمان فقط سیاست‌های همان سازمان را اداره می‌کند.

### نیازمندی‌های عملکردی

- ورود با Identity Provider بیرونی و تطبیق کاربر
- مدیریت Tenant، عضویت، نقش و مجوز
- تصمیم Allow/Deny برای عملیات روی منبع
- ثبت تاریخچه تغییر نقش و ابطال دسترسی

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: ۱۵٬۰۰۰ بررسی مجوز در ثانیه و p95 کمتر از ۳۰ میلی‌ثانیه
- تغییرات حساس مجوز باید طبق قرارداد حداکثر در ۵ ثانیه اعمال شوند

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Authorization API`، Class Diagram برای `Policy Evaluator`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Multi Tenant Identity and Authorization](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Organization User | Person | ورود به محصولات |
| Tenant Admin | Person | مدیریت نقش |
| Product Services | External System | درخواست مجوز |
| Multi Tenant Identity and Authorization | Software System | هویت و مجوز چندمستاجری سازمانی |
| Identity Provider | External System | احراز هویت |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Multi Tenant Identity and Authorization | Signs in |
| 2 | Tenant Admin | Multi Tenant Identity and Authorization | Manages roles |
| 3 | Product Services | Multi Tenant Identity and Authorization | Checks permission |
| 4 | Multi Tenant Identity and Authorization | Identity Provider | Federated authentication |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Multi Tenant Identity and Authorization](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Admin Portal | React SPA | رابط مدیر |
| Identity Gateway | Spring Boot | ورود و نگاشت هویت |
| Authorization API | Spring Boot | تصمیم مجوز |
| Identity Management API | Spring Boot | مدیریت اعضا و نقش |
| Policy Cache | Redis | کش سیاست |
| Identity Database | PostgreSQL | ذخیره هویت و مجوز |

**دلیل انتخاب معماری:** سرویس تصمیم مجوز از API مدیریت جداست و سیاست‌های نسخه‌دار هر Tenant را می‌خواند. توکن یا شناسه Tenant از زمینه معتبر درخواست استخراج می‌شود. کش با نسخه مجوز و TTL محدود ساخته می‌شود؛ برای عملیات حساس نسخه جاری کنترل می‌شود و نبود سیاست به Deny منجر می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Identity Gateway | Signs in / HTTPS |
| 2 | Identity Gateway | Identity Provider | OIDC / HTTPS |
| 3 | Identity Gateway | Identity Database | Maps identity / SQL |
| 4 | Product Services | Authorization API | Authorization / HTTPS |
| 5 | Tenant Admin | Admin Portal | Browser |
| 6 | Admin Portal | Identity Management API | Manages / HTTPS |
| 7 | Identity Management API | Identity Database | Writes policies / SQL |
| 8 | Authorization API | Policy Cache | Reads version / RESP |
| 9 | Authorization API | Identity Database | Loads authoritative policy / SQL |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Authorization API`.

</div>

![C3 — Multi Tenant Identity and Authorization](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Authorization Controller | Spring MVC | دریافت درخواست |
| Authorization Service | Java | هماهنگی تصمیم |
| Tenant Context Resolver | Java | اعتبارسنجی Tenant |
| Policy Evaluator | Java | ارزیابی سیاست |
| Policy Repository | Java | دسترسی به سیاست |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Product Services | Authorization Controller | HTTPS |
| 2 | Authorization Controller | Authorization Service | Checks access |
| 3 | Authorization Service | Tenant Context Resolver | Resolves trusted tenant |
| 4 | Authorization Service | Policy Repository | Loads snapshot |
| 5 | Authorization Service | Policy Evaluator | Evaluates access |
| 6 | Policy Repository | Policy Cache | Reads cache |
| 7 | Policy Repository | Identity Database | SQL |

### جریان اصلی پردازش

1. کاربر از طریق Identity Gateway و Identity Provider وارد می‌شود و هویت معتبر دریافت می‌کند.
2. سرویس محصول درخواست تصمیم مجوز را به Authorization API می‌فرستد؛ Tenant از زمینه معتبر و عضویت استخراج می‌شود.
3. Authorization Service سیاست همان Tenant را از Policy Repository بارگذاری می‌کند و برای عملیات حساس نسخه جاری را کنترل می‌کند.
4. Policy Evaluator نتیجه Allow یا Deny و نسخه سیاست را بازمی‌گرداند؛ سرویس محصول مسئول اجرای تصمیم است.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Policy Evaluator`.

</div>

![C4 — Multi Tenant Identity and Authorization](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `PolicyEvaluator` | class | ارزیابی مجوز |
| `AccessRule` | interface | قرارداد قانون |
| `AccessContext` | class | زمینه معتبر درخواست |
| `AccessDecision` | class | نتیجه و نسخه |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Multi Tenant Identity and Authorization](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `TENANT` | سازمان |
| `MEMBERSHIP` | عضویت در سازمان |
| `TENANT_ROLE` | نقش سازمان |
| `MEMBER_ROLE` | انتساب نقش |
| `ROLE_PERMISSION` | مجوز نقش |

**قیدهای مهم داده:** عضویت و نقش مرتبط باید tenant_id یکسان داشته باشند. جفت member_id و role_id یکتا است. تغییر سیاست همراه رویداد حسابرسی نسخه‌دار ثبت می‌شود.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Security | جداسازی Tenant در همه کلیدها و کوئری‌ها، کمترین دسترسی و واگذاری مجاز |
| Consistency | نسخه‌بندی سیاست و ابطال کش با کنترل نسخه |
| Latency | کش immutable policy و تصمیم‌گیری محلی روی snapshot |
| Auditability | ثبت تغییر نقش، عامل تغییر و tenant_id |
| Availability | Deny پیش‌فرض در نبود داده معتبر و تکثیر API تصمیم |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** مجوز یک کاربر ابطال شده ولی یک نمونه سرویس snapshot قبلی دارد.
- **تصمیم معماری و trade-off:** برای عملیات حساس، نسخه جاری کنترل می‌شود؛ برای عملیات عمومی bounded staleness قابل‌قبول است. سقف stale باید قرارداد شود.
- **اعتبارسنجی پیش از بهره‌برداری:** آزمون جداسازی Tenant، ابطال هم‌زمان نقش و کش قدیمی.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Versioned Tenant Authorization](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
