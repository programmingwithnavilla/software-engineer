<div dir="rtl">

# 06 — Real Time Enterprise Messaging

**سامانه پیام‌رسان لحظه‌ای سازمانی** — ارتباط لحظه‌ای و ترتیب رویداد

## صورت مسئله

یک سازمان پیام‌رسان چندسکویی با گفتگوهای گروهی، تاریخچه، پیام آفلاین و وضعیت خواندن می‌خواهد. کاربران ممکن است روی چند دستگاه متصل باشند و شبکه هنگام ارسال پیام قطع شود.

### نیازمندی‌های عملکردی

- ایجاد گفتگو و مدیریت اعضا
- ارسال پیام با شناسه مشتری، مشاهده تاریخچه و دریافت لحظه‌ای
- ثبت رسید دریافت و خواندن برای هر عضو
- همگام‌سازی پیام پس از اتصال مجدد

### نیازمندی‌های غیرعملکردی (NFR) — فرض آزمون

- فرض آزمون: یک میلیون اتصال WebSocket و ۲۰٬۰۰۰ پیام در ثانیه
- ترتیب پیام در هر گفتگو حفظ شود؛ تکرار درخواست پیام جدید ایجاد نکند

اهداف عددی این بخش فرض‌های آزمون هستند و باید با آزمون و اندازه‌گیری اعتبارسنجی شوند.

**مورد خواسته‌شده:** C1، C2، C3 برای `Message API`، Class Diagram برای `Sequence Allocator`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context Diagram

**هدف:** شناخت کاربران و سیستم‌های بیرونی و تعیین مرز سامانه.

</div>

![C1 — Real Time Enterprise Messaging](diagrams/01-context.png)

<div dir="rtl">

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Organization User | Person | ارسال و دریافت پیام |
| Real Time Enterprise Messaging | Software System | سامانه پیام‌رسان لحظه‌ای سازمانی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Real Time Enterprise Messaging | Sends reads and syncs messages |

## C2 — Container Diagram

**هدف:** نمایش برنامه‌ها، مخزن‌های داده، فناوری و ارتباط‌های بین آن‌ها.

</div>

![C2 — Real Time Enterprise Messaging](diagrams/02-container.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Chat Application | Web / Mobile | رابط پیام‌رسان |
| Message API | Spring Boot | ثبت پیام و تاریخچه |
| Message Store | Distributed SQL | مخزن گفتگو و پیام |
| Fan-out Worker | Java Worker | پردازش تحویل |
| Realtime Gateway | WebSocket Server | مدیریت اتصال لحظه‌ای |

**دلیل انتخاب معماری:** Message API پیام و sequence گفتگو را در تراکنش تخصیص می‌دهد و قبل از ACK آن را ثبت می‌کند. Gateway اتصال‌های WebSocket را نگه می‌دارد. رویداد پیام از Outbox به fan-out Worker می‌رسد و برای کاربران آفلاین، خواندن تاریخچه بر اساس sequence انجام می‌شود.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Organization User | Chat Application | Uses application |
| 2 | Chat Application | Message API | Sends / syncs / HTTPS |
| 3 | Message API | Message Store | Stores messages / SQL |
| 4 | Fan-out Worker | Message Store | Reads outbox / SQL |
| 5 | Fan-out Worker | Realtime Gateway | Dispatches event / HTTPS |
| 6 | Chat Application | Realtime Gateway | Connects / WSS |

## C3 — Component Diagram

**هدف:** نمایش مسئولیت و وابستگی اجزای داخلی Container انتخاب‌شده.

Container انتخاب‌شده: `Message API`.

</div>

![C3 — Real Time Enterprise Messaging](diagrams/03-component.png)

<div dir="rtl">

| عنصر | فناوری | مسئولیت |
| --- | --- | --- |
| Message Controller | Spring MVC | دریافت درخواست |
| Messaging Service | Java | هماهنگی ارسال |
| Membership Policy | Java | کنترل عضویت |
| Sequence Allocator | Java | تخصیص ترتیب |
| Message Repository | Java | ثبت پیام و رویداد |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| ---: | --- | --- | --- |
| 1 | Chat Application | Message Controller | HTTPS |
| 2 | Message Controller | Messaging Service | Send / history |
| 3 | Messaging Service | Membership Policy | Checks membership |
| 4 | Messaging Service | Sequence Allocator | Allocates sequence |
| 5 | Messaging Service | Message Repository | Stores durable message |
| 6 | Sequence Allocator | Message Repository | Uses atomic sequence |
| 7 | Message Repository | Message Store | SQL |

### جریان اصلی پردازش

1. کلاینت با client_msg_id پایدار پیام را به Message API می‌فرستد.
2. پس از کنترل عضویت، Sequence Allocator شماره ترتیبی اتمیک همان گفتگو را تخصیص می‌دهد و پیام و Outbox ثبت می‌شوند.
3. ACK فقط پس از Commit به فرستنده برمی‌گردد؛ Fan-out پیام را به Gateway اتصال‌های WebSocket می‌رساند.
4. در بازاتصال، کلاینت پیام‌های بعد از sequence همگام‌شده را از تاریخچه می‌خواند و تکرارها را حذف می‌کند.

## C4 — Code Diagram (UML Class Diagram)

**هدف:** نمایش کلاس‌ها و قراردادهای داخلی Component انتخاب‌شده.

Component انتخاب‌شده: `Sequence Allocator`.

</div>

![C4 — Real Time Enterprise Messaging](diagrams/04-code-class.png)

<div dir="rtl">

| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `SequenceAllocator` | class | تخصیص شماره گفتگو |
| `SequenceStore` | interface | قرارداد افزایش اتمیک |
| `ConversationHead` | class | وضعیت آخرین شماره |
| `SequenceResult` | class | شماره تخصیص‌یافته |

## ERD — Entity Relationship Diagram

**هدف:** نمایش داده‌های پایدار و روابط آن‌ها؛ ERD مکمل مدل C4 است و یکی از چهار سطح آن نیست.

</div>

![ERD — Real Time Enterprise Messaging](diagrams/05-database-erd.png)

<div dir="rtl">

| جدول | مسئولیت |
| --- | --- |
| `CONVERSATION` | گفتگو |
| `CONVERSATION_MEMBER` | عضویت و رسید خواندن |
| `MESSAGE` | پیام |
| `OUTBOX_EVENT` | رویداد تحویل |

**قیدهای مهم داده:** جفت conversation_id و sequence و ترکیب conversation_id، sender_id و client_msg_id یکتا است. last_read_sequence فقط به جلو حرکت می‌کند.

## نیازمندی‌های غیرعملکردی و راهکارها

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Scalability | تقسیم اتصال‌ها و پارتیشن گفتگوها |
| Ordering | شماره ترتیبی اتمیک برای هر گفتگو |
| Reliability | ACK بعد از commit، Outbox و بازیابی تاریخچه |
| Idempotency | شناسه پیام سمت مشتری همراه گفتگو و فرستنده |
| Security | کنترل عضویت و دسترسی گفتگو در ارسال و خواندن |

## سناریوی خرابی و آمادگی برای آزمون Technical Team Lead

- **سناریوی خرابی یا چالش:** کاربر پیام را ارسال کرده اما ACK دریافت نکرده است.
- **تصمیم معماری و trade-off:** ACK فقط پس از ثبت پایدار صادر می‌شود؛ با client_msg_id ثابت، پیام مجدداً ساخته نمی‌شود. Fan-out می‌تواند تکرار شود.
- **اعتبارسنجی پیش از بهره‌برداری:** قطع ارتباط پس از commit، ارسال دوباره، ترتیب گفتگو و sync آفلاین.

## تصمیم معماری (ADR)

جزئیات انتخاب معماری، گزینه‌های جایگزین، Trade-offها و شرایط تأیید تصمیم در [ADR-0001 — Conversation Ordering with Durable Sequence](ADR.md) آمده است.

[بازگشت به فهرست تمرین‌ها](../../README.md)

</div>
