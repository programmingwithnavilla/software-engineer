<div dir="rtl">

# 04 — Distributed Job Scheduler

**زمان‌بند توزیع‌شده و اجرای قابل اعتماد Job** — هم‌زمانی و قابلیت بازیابی

## صورت مسئله

چندین تیم سازمانی کارهای دوره‌ای و یک‌باره تعریف می‌کنند. سامانه باید Jobها را در زمان مشخص اجرا کند، شکست‌ها را با سیاست Retry مدیریت کند، اجرای هم‌زمان بیش از حد را محدود کند و نتیجه هر اجرا را برای تیم قابل مشاهده سازد.

### نیازمندی‌های عملکردی

- تعریف schedule، payload و سیاست اجرای موازی
- ایجاد Run یکتا برای هر زمان برنامه‌ریزی‌شده
- تخصیص کار به Worker و heartbeat
- تلاش مجدد، لغو و تاریخچه اجرا

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: یک میلیون schedule فعال و پیک ۲۰٬۰۰۰ Run در دقیقه
- خرابی یک Scheduler نباید Run برنامه‌ریزی‌شده را گم یا به‌طور نامحدود تکرار کند

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Execution Worker`، Class Diagram برای `Lease Manager`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Distributed Job Scheduler](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Service Team | Person | تعریف و پیگیری کار |
| Distributed Job Scheduler | Software System | زمان‌بند توزیع‌شده و اجرای قابل اعتماد Job |
| Target Services | External System | اجرای عملیات مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Service Team | Distributed Job Scheduler | Defines and tracks jobs |
| 2 | Distributed Job Scheduler | Target Services | Invokes scheduled work |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Distributed Job Scheduler](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Scheduler Console | React SPA | داشبورد کارها |
| Scheduler API | Spring Boot | مدیریت برنامه و اجرا |
| Scheduler Database | PostgreSQL | ذخیره اجرای پایدار |
| Schedule Engine | Java Worker | ایجاد اجرای سررسید |
| Run Queue | Kafka Topics | صف اجرا |
| Execution Worker | Java Worker | اجرای کار |

**دلیل انتخاب معماری:** Schedulerها با claim اتمیک زمان‌های due کار می‌کنند. کلید یکتای job_id و scheduled_at مالکیت Run را تثبیت می‌کند؛ ایجاد Run و Outbox با هم ثبت می‌شوند. Worker با lease و fencing token کار را انجام می‌دهد؛ عملیات مقصد باید کلید idempotency Run را بپذیرد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Service Team | Scheduler Console | Browser |
| 2 | Scheduler Console | Scheduler API | Defines / HTTPS |
| 3 | Scheduler API | Scheduler Database | SQL |
| 4 | Schedule Engine | Scheduler Database | Claims due schedule / SQL |
| 5 | Schedule Engine | Run Queue | Publishes committed runs / Kafka |
| 6 | Execution Worker | Run Queue | Consumes / Kafka |
| 7 | Execution Worker | Scheduler Database | Claims lease / records state |
| 8 | Execution Worker | Target Services | Invoke / HTTPS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Execution Worker`.

</div>

![C3 — Distributed Job Scheduler](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Run Consumer | Kafka Client | مصرف کار |
| Execution Coordinator | Java | مدیریت اجرا |
| Lease Manager | Java | مالکیت موقت |
| Retry Policy | Java | سیاست تلاش مجدد |
| Target Adapter | HTTP Client | فراخوانی مقصد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Run Consumer | Run Queue | Consumes / Kafka |
| 2 | Run Consumer | Execution Coordinator | Starts run |
| 3 | Execution Coordinator | Lease Manager | Claims ownership |
| 4 | Lease Manager | Scheduler Database | SQL / fencing |
| 5 | Execution Coordinator | Retry Policy | Evaluates failure |
| 6 | Execution Coordinator | Target Adapter | Executes task |
| 7 | Target Adapter | Target Services | HTTPS / run key |

### جریان اصلی پردازش

1. Scheduler زمان‌های due را به‌صورت اتمیک claim کرده و Run و Outbox را در یک تراکنش ثبت می‌کند.
2. Execution Worker پیام Run را دریافت و از Lease Manager مالکیت موقت و fencing token جدید می‌گیرد.
3. Worker اجرا را با Run ID پایدار به مقصد می‌فرستد، heartbeat می‌زند و نتیجه را فقط با token معتبر ذخیره می‌کند.
4. در خرابی Worker، Lease منقضی و Run بازیابی می‌شود؛ Retry با همان هویت منطقی و شماره تلاش تازه انجام می‌گیرد.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Lease Manager`.

</div>

![C4 — Distributed Job Scheduler](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `LeaseManager` | class | مدیریت مالکیت |
| `LeaseStore` | interface | قرارداد ثبت شرطی |
| `LeaseToken` | class | توکن fencing |
| `LeasePolicy` | class | زمان اعتبار lease |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Distributed Job Scheduler](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `JOB` | تعریف زمان‌بندی |
| `JOB_RUN` | اجرای منطقی |
| `RUN_ATTEMPT` | تلاش اجرا |
| `OUTBOX_EVENT` | رویداد پایدار |

**قیدهای مهم داده:** جفت job_id و scheduled_at یکتا است. attempt_no در هر Run یکتا است. Fencing version با هر claim افزایش می‌یابد.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Consistency | قید یکتای Run و تراکنش ایجاد Run و Outbox |
| Reliability | lease، heartbeat، بازیابی کار منقضی و Retry |
| Scalability | پارتیشن‌بندی schedule و افزایش Worker مستقل |
| Safety | fencing token و idempotency مقصد برای اجرای تکراری |
| Observability | ثبت وضعیت، مدت اجرا، تأخیر صف و خطا |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** Worker پس از اجرای مقصد و قبل از ثبت موفقیت crash می‌کند.
- **تصمیم معماری و trade-off:** سیستم نمی‌تواند اجرای بیرونی دقیقاً یک‌بار را تضمین کند؛ Run ID پایدار، fencing و idempotency مقصد برای تکرار لازم‌اند.
- **اعتبارسنجی پیش از بهره‌برداری:** قتل Worker در مرز ACK و lease، آزمون schedule تکراری و بازیابی.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Durable Job Execution with Leases and Fencing](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
