<div dir="rtl">

# 32 — Content Moderation Platform

**پلتفرم بررسی و تعدیل محتوا** — پردازش ناهم‌زمان، تصمیم نسخه‌دار و صف انسانی

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

یک سرویس محتوای تولیدشده کاربران باید متن، تصویر و ویدئو را طبق سیاست فرضی بررسی، تصمیم publish/restrict/review بگیرد و امکان اعتراض داشته باشد.

**نیازمندی‌های عملکردی**

- دریافت رخداد محتوای نسخه‌دار و اجرای بررسی‌های خودکار.
- تصمیم طبق نوع محتوا، نسخه policy، confidence و خطر.
- صف بررسی انسانی با اولویت و SLA متفاوت، ثبت دلیل و شواهد.
- اعتراض و بازبینی مستقل و به‌روزکردن visibility از طریق command.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability ingest هدف 99.99%. p95 ثبت زیر 150ms.
- p95 بررسی متن زیر 2s و تصویر زیر 10s، ویدئو برحسب مدت جدا اندازه‌گیری شود.
- هیچ تصمیمی برای نسخه قبلی محتوا visibility نسخه جدید را تغییر ندهد.
- بار پیک تمرینی 6,000 Read/s برای وضعیت محتوا و صف بررسی و 20,000 Write/s برای رخداد ingest/decision/review ثبت‌شده.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Policy Worker`، نمودار Class برای `Decision Policy`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Content Moderation Platform](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Content Service | External System | Publishes versioned user content |
| Moderator | Person | Reviews and adjudicates appeals |
| Inference Provider | External System | Returns classification signals |
| Content Moderation Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Content Service | Content Moderation Platform | Submits new content revision |
| 2 | Content Moderation Platform | Content Service | Applies versioned visibility action |
| 3 | Moderator | Content Moderation Platform | Reviews cases and appeals |
| 4 | Content Moderation Platform | Inference Provider | Requests classification |

## C2 — Container

</div>

![C2 — Content Moderation Platform](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Moderation API | Spring Boot | Ingest and human review |
| Moderation Stream | Kafka | Durable content events |
| Classifier Worker | Python Worker | Extracts risk signals |
| Policy Worker | Java Worker | Applies policy and routes review |
| Moderation DB | PostgreSQL | Assessment, decision and review |
| Visibility Adapter | Java Worker | Applies versioned action |

**دلیل انتخاب معماری**

Intake stream را با partition محتوا تغذیه می‌کند. Classifierهای متن و تصویر نتایج را ثبت می‌کنند. Policy Engine با نسخه همان محتوا تصمیم می‌سازد. موارد ابهام به priority queue می‌روند. Action Adapter فرمان visibility را با expected content version به سرویس محتوا می‌فرستد.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Content Service | Moderation API | Content revision / HTTPS |
| 2 | Moderator | Moderation API | Review or appeal / HTTPS |
| 3 | Moderation API | Moderation DB | Commits case and outbox / SQL |
| 4 | Moderation DB | Moderation Stream | Publishes revision / CDC |
| 5 | Moderation Stream | Classifier Worker | Consumes / Kafka |
| 6 | Classifier Worker | Inference Provider | Inference / HTTPS |
| 7 | Classifier Worker | Moderation DB | Records assessment / SQL |
| 8 | Policy Worker | Moderation DB | Reads assessment and writes decision / SQL |
| 9 | Visibility Adapter | Moderation DB | Claims decision / SQL |
| 10 | Visibility Adapter | Content Service | Conditional visibility update / HTTPS |

## C3 — Component

Container انتخاب‌شده `Policy Worker`.

</div>

![C3 — Content Moderation Platform](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Assessment Poller | Java | Claims ready assessment |
| Moderation Service | Java | Coordinates decision |
| Decision Policy | Java | Maps signals to versioned verdict |
| Review Router | Java | Creates priority review task |
| Decision Repository | Java / JDBC | Commits decision and outbox |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Assessment Poller | Decision Repository | Claims assessment |
| 2 | Assessment Poller | Moderation Service | Processes |
| 3 | Moderation Service | Decision Policy | Evaluates policy |
| 4 | Moderation Service | Review Router | Routes uncertain result |
| 5 | Moderation Service | Decision Repository | Commits verdict |
| 6 | Review Router | Decision Repository | Writes task |
| 7 | Decision Repository | Moderation DB | SQL |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Decision Policy`. کلاس `DecisionPolicy` مسئول رفتار اصلی آن است.

</div>

![C4 — Content Moderation Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DecisionPolicy` | class | Evaluates uncertainty by class |
| `Assessment` | class | Versioned evidence |
| `PolicyVersion` | class | Approved risk rules |
| `Verdict` | class | Action decision |

## طراحی دیتابیس — ERD

</div>

![ERD — Content Moderation Platform](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `CONTENT_REVISION` | Versioned content |
| `ASSESSMENT` | Classifier evidence |
| `DECISION` | Versioned decision |
| `REVIEW_TASK` | Human review |
| `APPEAL` | Appeal |

**قیدهای مهم داده**

فرمان visibility با content_id و expected version ارسال می‌شود. decision و review دارای revision مستقل هستند. تصمیم نسخه قدیمی حق تغییر نسخه تازه را ندارد.

**API پیشنهادی**

`POST /moderation/events:batch`، `GET /moderation/items/{id}?version=...`، `POST /reviews/{id}/decision (If-Match)`، `POST /appeals`.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | تاخیر یا شکست مدل برای دسته‌های ریسک بالا طبق سیاست به pending/review منجر شود. command دیررس با expected version رد و moderation نسخه جدید آغاز شود. |
| Security / Privacy | مدرک فقط برای بازبین مجاز و مدت محدود. redaction داده هویتی و audit تصمیم مدیر. دسترسی cross-tenant مسدود شود. |
| Observability / Testing | نرخ false positive/negative روی sample برچسب‌خورده، oldest review به تفکیک اولویت، stale command و drift مدل. تست اعتراض و تغییر محتوا. |
| Scalability / Trade-off | بررسی قبل از انتشار برای دسته پرخطر اثر انتشار نامطلوب را کاهش می‌دهد و latency کاربر را افزایش می‌دهد. بررسی بعد از انتشار فقط برای سطح ریسک پذیرفته‌شده. |

## سؤال تکمیلی Technical Team Lead

وقتی classifier مطمئن نیست، آیا امتیاز 50% را همیشه به reject تبدیل کنیم؟

**پاسخ پیشنهادی**

آستانه برای هر کلاس و هزینه خطا تعریف می‌شود. ناحیه عدم قطعیت می‌تواند به review برود و تصمیم نهایی با policy و نسخه مدل ثبت شود.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم policy و مدل معیار دسته‌های حساس را تعیین کنند. ابتدا shadow mode و نمونه‌گیری مستقل برای اندازه‌گیری کیفیت، سپس rollout مرحله‌ای.

[بازگشت به فهرست](../../README.md)

</div>
