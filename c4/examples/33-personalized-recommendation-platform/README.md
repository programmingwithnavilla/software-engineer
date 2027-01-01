<div dir="rtl">

# 33 — Personalized Recommendation Platform

**پلتفرم پیشنهاد شخصی‌سازی‌شده** — Candidate retrieval، ranking و تازگی ویژگی‌ها

[ADR-0001 — سند تصمیم معماری](ADR.md)

## صورت مسئله

یک سرویس محتوا یا فروشگاه باید به کاربر فهرست شخصی‌سازی‌شده بدهد، تعاملات را دریافت، ویژگی‌ها را به‌روز و نسخه مدل را قابل مقایسه کند.

**نیازمندی‌های عملکردی**

- دریافت impression/click/conversion با شناسه رویداد و context.
- ساخت candidate از چند منبع، فیلتر eligibility و ranking برای کاربر.
- سرویس توصیه صفحه‌بندی‌شده با fallback برای کاربران جدید.
- انتشار مدل و feature schema نسخه‌دار و ثبت exposure برای تحلیل.

**اهداف و محدودیت‌های غیرعملکردی (فرض آزمون)**

- Availability توصیه 99.95%. p95 درخواست top-50 زیر 180ms.
- p99 به‌روزرسانی ویژگی تعاملی زیر 60s. مدل offline با زمان‌بندی مستقل.
- هر توصیه باید پس از فیلتر موجودی، محدودیت دسترسی و سیاست محتوا ارائه شود.
- بار پیک تمرینی 70,000 Read/s برای درخواست recommendation API و 40,000 Write/s برای رویداد تعامل/impression پذیرفته‌شده.

**مورد خواسته‌شده**

مدل Context و Container، نمودار Component برای `Recommendation API`، نمودار Class برای `Eligibility Filter`، ERD و دفاع از تصمیم‌های معماری.

## C1 — System Context

</div>

![C1 — Personalized Recommendation Platform](diagrams/01-context.png)

<div dir="rtl">


| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Product Application | External System | Requests ranked items |
| ML Operator | Person | Publishes model and observes experiments |
| Catalog and Eligibility | External System | Provides allowed-item state |
| Personalized Recommendation Platform | Software System | سامانه مورد طراحی |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Application | Personalized Recommendation Platform | Requests recommendations and records interactions |
| 2 | ML Operator | Personalized Recommendation Platform | Publishes model versions |
| 3 | Personalized Recommendation Platform | Catalog and Eligibility | Checks current item eligibility |

## C2 — Container

</div>

![C2 — Personalized Recommendation Platform](diagrams/02-container.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Recommendation API | Go Service | Serves ranked recommendations |
| Interaction Intake | Go Service | Accepts impression and click |
| Interaction Stream | Kafka | Durable interaction events |
| Feature Worker | Python Worker | Computes online features |
| Online Feature Store | Redis | Fresh versioned feature values |
| Candidate Index | Vector Index | Retrieves candidate items |
| Ranking Service | Python Inference | Scores ranked candidates |
| Model Registry | Object Storage | Immutable model artifacts |

**دلیل انتخاب معماری**

Interaction Intake رویداد را به stream می‌فرستد. Feature Processor وضعیت کاربران را به Online Feature Store و داده آموزش منتقل می‌کند. Recommendation API از Candidate Index و Popularity Store نمونه می‌گیرد، ranker را با feature نسخه درست اجرا و فیلتر eligibility نهایی را اعمال می‌کند. fallback بر آیتم محبوب مجاز است.

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Application | Recommendation API | Recommendations / HTTPS |
| 2 | Product Application | Interaction Intake | Interactions / HTTPS |
| 3 | Interaction Intake | Interaction Stream | Appends / Kafka |
| 4 | Interaction Stream | Feature Worker | Consumes / Kafka |
| 5 | Feature Worker | Online Feature Store | Updates features / RESP |
| 6 | Recommendation API | Candidate Index | Retrieves candidates / gRPC |
| 7 | Recommendation API | Online Feature Store | Reads features / RESP |
| 8 | Recommendation API | Ranking Service | Scores top candidates / gRPC |
| 9 | ML Operator | Model Registry | Publishes artifacts / HTTPS |
| 10 | Ranking Service | Model Registry | Loads pinned artifact / HTTPS |
| 11 | Recommendation API | Catalog and Eligibility | Checks eligibility / HTTPS |

## C3 — Component

Container انتخاب‌شده `Recommendation API`.

</div>

![C3 — Personalized Recommendation Platform](diagrams/03-component.png)

<div dir="rtl">


| عنصر | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Recommendation Handler | Go | Validates request context |
| Recommendation Service | Go | Runs retrieval and ranking |
| Candidate Retriever | Go | Fetches multiple candidate sources |
| Feature Loader | Go | Loads compatible features |
| Ranker Adapter | gRPC Client | Calls model service |
| Eligibility Filter | Go | Checks item visibility and limits |

| # | مبدأ | مقصد | ارتباط و پروتکل |
| --- | --- | --- | --- |
| 1 | Product Application | Recommendation Handler | HTTPS |
| 2 | Recommendation Handler | Recommendation Service | Requests top K |
| 3 | Recommendation Service | Candidate Retriever | Gets candidates |
| 4 | Candidate Retriever | Candidate Index | gRPC |
| 5 | Recommendation Service | Feature Loader | Loads inputs |
| 6 | Feature Loader | Online Feature Store | RESP |
| 7 | Recommendation Service | Ranker Adapter | Scores |
| 8 | Ranker Adapter | Ranking Service | gRPC |
| 9 | Recommendation Service | Eligibility Filter | Filters ranked list |
| 10 | Eligibility Filter | Catalog and Eligibility | HTTPS |

## C4 — Code (Class Diagram)

Component انتخاب‌شده `Eligibility Filter`. کلاس `EligibilityFilter` مسئول رفتار اصلی آن است.

</div>

![C4 — Personalized Recommendation Platform](diagrams/04-code-class.png)

<div dir="rtl">


| کلاس یا رابط | نوع | مسئولیت |
| --- | --- | --- |
| `EligibilityFilter` | class | Enforces eligibility on ranked list |
| `RankedItem` | class | Candidate score |
| `EligibilityPort` | interface | Current item policy |
| `RequestContext` | class | Request context |

## طراحی دیتابیس — ERD

</div>

![ERD — Personalized Recommendation Platform](diagrams/05-database-erd.png)

<div dir="rtl">


| جدول یا Entity منطقی | مسئولیت |
| --- | --- |
| `INTERACTION` | Durable events |
| `MODEL_VERSION` | Deployment version |
| `EXPOSURE` | Recommendation exposure |
| `EXPOSURE_ITEM` | Ranked exposure |
| `ONLINE_FEATURE` | Feature snapshot |

**قیدهای مهم داده**

event_id یکتا، مدل و feature schema باید سازگار باشند. EXPOSURE و اقلام واقعی served ثبت شوند و زمان ویژگی برای آموزش historical لحاظ شود.

**API پیشنهادی**

`GET /recommendations?surface=home&limit=50&cursor=...`، `POST /interactions:batch`، `POST /internal/models/{version}:activate`. پاسخ شامل request_id/model_version.

## پاسخ نیازمندی‌های غیرعملکردی

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر feature timestamp یا schema ناسازگار است، مدل fallback مشخص انتخاب شود. timeout هر منبع candidate محدود و نتیجه جزئی مجاز باشد. از آینده‌نگری در feature offline با point-in-time join جلوگیری شود. |
| Security / Privacy | شناسه شبه‌ناشناس در feature، دسترسی به تاریخچه تعامل محدود، رعایت visibility در فیلتر نهایی و حذف feature مطابق سیاست. |
| Observability / Testing | p95 ranking، feature freshness، eligible result count، CTR/conversion و معیار کیفیت/پوشش. تست cold start، مدل جدید و قطع feature store. |
| Scalability / Trade-off | ranking سنگین کیفیت احتمالی بیشتری دارد و latency/هزینه CPU/GPU را افزایش می‌دهد. candidate retrieval و محدود کردن تعداد ارزیابی از هزینه می‌کاهد. |

## سؤال تکمیلی Technical Team Lead

آیا می‌توان مدل جدید را فقط براساس CTR بالاتر به تولید برد؟

**پاسخ پیشنهادی**

CTR یکی از معیارهاست. کیفیت، conversion، latency، تنوع و guardrailهای سطح سرویس نیز در آزمایش کنترل‌شده مقایسه می‌شوند.

**برنامه اجرا و مسئولیت تیم‌ها**

تیم ML مالک model card و metric offline، تیم سرویس مالک latency budget و fallback. انتشار shadow سپس A/B محدود با guardrail.

[بازگشت به فهرست](../../README.md)

</div>
