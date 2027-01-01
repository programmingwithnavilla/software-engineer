<div dir="rtl">

# فهرست ۵۰ نمونه سؤال System Design برای Technical Team Lead

این پوشه مجموعه‌ای از ۵۰ فایل Markdown مستقل برای تمرین امتحان، مصاحبه و دفاع از تصمیم‌های معماری در سطح Technical Team Lead است. تمام ۵۰ سناریو دارای ADR مستقل، صورت مسئله، Functional Requirements، Non-Functional Requirements، Read/Write Ratio، تخمین ظرفیت، API، مدل داده، معماری پیشنهادی، مدیریت خرابی و سؤال تکمیلی هستند.

تمام اعداد، بار ورودی، SLO و دوره نگهداری در این فایل **فرض تمرینی** هستند. ظرفیت واقعی به نتایج benchmark، الگوی دسترسی، معماری، تنظیمات و زیرساخت بستگی دارد. برای مثال‌های مالی، طرح‌ها سناریوی معماری فرضی‌اند و الزامات عملیاتی باید با سیاست‌های سازمان و قراردادها تطبیق داده شوند.

[بانک ۱۰۰ تصمیم معماری (ADR)](../adr/README.md) · [فهرست ۹۲ تمرین C4](../c4/README.md)

## Contents

**فهرست ۵۰ تمرین**

| شماره | صورت مسئله | سطح | ADR |
| ---: | --- | --- | --- |
| 01 | [کوتاه‌کننده لینک](./01-url-shortener-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](01-url-shortener-ADR.md) |
| 02 | [مدیریت نشانک‌ها](./02-bookmark-service-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](02-bookmark-service-ADR.md) |
| 03 | [اشتراک متن و قطعه کد](./03-paste-service-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](03-paste-service-ADR.md) |
| 04 | [پشتیبانی و تیکت](./04-help-desk-ticketing-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](04-help-desk-ticketing-ADR.md) |
| 05 | [کاتالوگ محصول](./05-product-catalog-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](05-product-catalog-ADR.md) |
| 06 | [رزرو نوبت](./06-appointment-booking-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](06-appointment-booking-ADR.md) |
| 07 | [نظرسنجی و رأی‌گیری](./07-poll-and-voting-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](07-poll-and-voting-ADR.md) |
| 08 | [اشتراک اسناد](./08-document-sharing-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](08-document-sharing-ADR.md) |
| 09 | [سبد خرید](./09-shopping-cart-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](09-shopping-cart-ADR.md) |
| 10 | [تقویم شخصی](./10-personal-calendar-README.md) | 1 — پایه و معماری قابل توسعه | [ADR](10-personal-calendar-ADR.md) |
| 11 | [موجودی چندفروشگاهی](./11-product-inventory-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](11-product-inventory-ADR.md) |
| 12 | [فید خبری](./12-news-feed-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](12-news-feed-ADR.md) |
| 13 | [نظرات و امتیازدهی](./13-reviews-and-ratings-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](13-reviews-and-ratings-ADR.md) |
| 14 | [ذخیره‌سازی ابری فایل](./14-cloud-drive-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](14-cloud-drive-ADR.md) |
| 15 | [سفارش رستوران](./15-restaurant-ordering-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](15-restaurant-ordering-ADR.md) |
| 16 | [رزرو هتل](./16-hotel-booking-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](16-hotel-booking-ADR.md) |
| 17 | [صورتحساب اشتراک](./17-subscription-billing-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](17-subscription-billing-ADR.md) |
| 18 | [ارسال اعلان](./18-notification-delivery-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](18-notification-delivery-ADR.md) |
| 19 | [پایگاه دانش چندمستاجری](./19-multi-tenant-knowledge-base-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](19-multi-tenant-knowledge-base-ADR.md) |
| 20 | [داشبورد تحلیل رویداد](./20-event-analytics-dashboard-README.md) | 2 — متوسط و سرویس‌های سازمانی | [ADR](20-event-analytics-dashboard-ADR.md) |
| 21 | [زمان‌بند توزیع‌شده](./21-distributed-job-scheduler-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](21-distributed-job-scheduler-ADR.md) |
| 22 | [پیام‌رسان لحظه‌ای](./22-real-time-messaging-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](22-real-time-messaging-ADR.md) |
| 23 | [ویرایشگر مشارکتی](./23-collaborative-editor-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](23-collaborative-editor-ADR.md) |
| 24 | [پخش ویدئو](./24-video-streaming-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](24-video-streaming-ADR.md) |
| 25 | [جست‌وجوی سازمانی](./25-enterprise-search-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](25-enterprise-search-ADR.md) |
| 26 | [محدودکننده نرخ توزیع‌شده](./26-distributed-rate-limiter-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](26-distributed-rate-limiter-ADR.md) |
| 27 | [تحویل مطمئن Webhook](./27-webhook-delivery-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](27-webhook-delivery-ADR.md) |
| 28 | [تابلوی رتبه‌بندی لحظه‌ای](./28-real-time-leaderboard-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](28-real-time-leaderboard-ADR.md) |
| 29 | [تله‌متری اینترنت اشیا](./29-iot-telemetry-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](29-iot-telemetry-ADR.md) |
| 30 | [خط لوله انتقال تغییرات داده](./30-cdc-data-pipeline-README.md) | 3 — پیشرفته و سیستم توزیع‌شده | [ADR](30-cdc-data-pipeline-ADR.md) |
| 31 | [دفتر کل کیف پول دیجیتال](./31-digital-wallet-ledger-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](31-digital-wallet-ledger-ADR.md) |
| 32 | [هماهنگ‌سازی پرداخت چنددرگاهی](./32-payment-orchestration-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](32-payment-orchestration-ADR.md) |
| 33 | [انتقال وجه بین‌بانکی](./33-interbank-transfer-network-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](33-interbank-transfer-network-ADR.md) |
| 34 | [تشخیص تقلب لحظه‌ای](./34-real-time-fraud-detection-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](34-real-time-fraud-detection-ADR.md) |
| 35 | [تسویه پذیرندگان](./35-merchant-settlement-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](35-merchant-settlement-ADR.md) |
| 36 | [مغایرت‌گیری بانکی](./36-bank-reconciliation-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](36-bank-reconciliation-ADR.md) |
| 37 | [گردش کار ارزیابی وام](./37-loan-origination-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](37-loan-origination-ADR.md) |
| 38 | [رضایت Open Banking](./38-open-banking-consent-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](38-open-banking-consent-ADR.md) |
| 39 | [موتور تطبیق سفارش معاملات](./39-exchange-order-matching-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](39-exchange-order-matching-ADR.md) |
| 40 | [مجوز کارت و رزرو مبلغ](./40-card-authorization-and-holds-README.md) | 4 — حساس مالی و پردازش قابل اعتماد | [ADR](40-card-authorization-and-holds-ADR.md) |
| 41 | [تجارت الکترونیک چندمنطقه‌ای](./41-multi-region-commerce-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](41-multi-region-commerce-ADR.md) |
| 42 | [هویت و مجوز چندمستاجری](./42-multi-tenant-identity-platform-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](42-multi-tenant-identity-platform-ADR.md) |
| 43 | [انتشار تدریجی قابلیت و آزمایش](./43-feature-flags-and-experimentation-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](43-feature-flags-and-experimentation-ADR.md) |
| 44 | [رزرو و تخصیص چندانباره](./44-multi-warehouse-allocation-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](44-multi-warehouse-allocation-ADR.md) |
| 45 | [پایش Metric و هشدار SLO](./45-slo-metrics-and-alerting-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](45-slo-metrics-and-alerting-ADR.md) |
| 46 | [پشتیبان‌گیری و بازیابی بحران](./46-backup-and-disaster-recovery-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](46-backup-and-disaster-recovery-ADR.md) |
| 47 | [مدیریت راز و چرخش کلید](./47-secrets-management-and-rotation-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](47-secrets-management-and-rotation-ADR.md) |
| 48 | [سرویس‌دهی مدل ML](./48-machine-learning-inference-platform-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](48-machine-learning-inference-platform-ADR.md) |
| 49 | [حاکمیت داده و Lineage](./49-data-governance-and-lineage-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](49-data-governance-and-lineage-ADR.md) |
| 50 | [هماهنگ‌سازی استقرار نرم‌افزار](./50-deployment-orchestration-platform-README.md) | 5 — ارشد و معماری پلتفرم سازمانی | [ADR](50-deployment-orchestration-platform-ADR.md) |

## چارچوب پاسخ‌گویی به سؤال System Design

| مرحله | مواردی که باید در پاسخ به آن‌ها توجه کنید |
| --- | --- |
| ۱. Clarify Scope | افراد، جریان‌های اصلی، مرز سیستم، فرض‌ها، موارد خارج از محدوده و اولویت کسب‌وکار |
| ۲. Functional Requirements | عملیات اصلی، انتقال وضعیت‌ها، رفتار تکرار، خطا و شرایط مرزی |
| ۳. Non-Functional Requirements | SLO دسترس‌پذیری، p95/p99 latency، throughput، دوام، Consistency، امنیت و مقیاس‌پذیری |
| ۴. Capacity Estimation | DAU/MAU، Read/Write Ratio، average/peak RPS، اندازه رکورد و payload، retention، fan-out و هزینه زیرساخت |
| ۵. API Design | پروتکل، درخواست و پاسخ، pagination، idempotency key، خطا، اعتبارسنجی و احراز هویت |
| ۶. Data Model | entity، PK/FK/unique، ایندکس، قیود تجاری، مرز تراکنش و نگهداری داده |
| ۷. Architecture | مسیر خواندن و نوشتن، انتخاب DB، cache، queue، worker، object storage و تقسیم بار |
| ۸. Scalability | horizontal scale، partition/shard key، hot key، read replica، cache invalidation و backpressure |
| ۹. Consistency & Reliability | ACID، strong/eventual consistency، idempotency، outbox/inbox، retry، timeout، circuit breaker، failover و RPO/RTO |
| ۱۰. Security & Privacy | authentication، authorization، tenant isolation، TLS، encryption، secrets و audit |
| ۱۱. Observability & Testing | latency، error rate، saturation، queue lag، invariant، load test، fault injection و recovery drill |
| ۱۲. Team Lead Decision | trade-off، هزینه و پیچیدگی، ADR، اولویت‌بندی، rollout/rollback، برنامه تحویل و مسئولیت تیم‌ها |

## فرمول‌های مهم تخمین ظرفیت

> برای اعداد ظرفیت، در این جزوه KB، MB، GB و TB به روش ده‌دهی محاسبه شده‌اند: هر KB برابر 1,000 B و هر GB برابر 1,000,000,000 B است.

| شاخص | فرمول پایه |
| --- | --- |
| Average RPS | تعداد عملیات روزانه تقسیم بر 86,400 |
| Peak RPS | Average RPS ضربدر ضریب اوج فرض‌شده |
| Read/Write Ratio | تعداد عملیات خواندن به تعداد عملیات نوشتن، با تعریف دقیق هر عملیات |
| Daily logical storage | تعداد رکوردهای پایدار در ثانیه × 86,400 × حجم متوسط رکورد |
| Retention storage | حجم منطقی روزانه × تعداد روزهای نگهداری، برای داده افزایشی |
| Payload bandwidth | Read RPS × حجم متوسط پاسخ + Write RPS × حجم متوسط درخواست |
| Replicated storage | حجم منطقی × تعداد نسخه‌ها؛ هزینه ایندکس، WAL و سربار جداست |
| ظرفیت هر partition | بار پیک تقسیم بر ظرفیت پایدار اندازه‌گیری‌شده هر واحد، با در نظر گرفتن skew و headroom |
| Error budget | (1 − SLO Availability) × طول دوره اندازه‌گیری |

**مثال عددی:** اگر میانگین ۸۰۰ خواندن و ۲۰۰ نوشتن در ثانیه باشد، نسبت Read:Write برابر 4:1 است. با ضریب پیک ۵، بار به ۴۰۰۰ خواندن و ۱۰۰۰ نوشتن در ثانیه می‌رسد. اگر هر نوشتن یک رکورد پایدار ۱ KB ایجاد کند، حجم منطقی روزانه `200 × 86,400 × 1,000 = 17.28 GB` و برای ۳۰ روز حدود 518.4 GB خواهد بود.

برای برآورد پهنای باند، اگر پاسخ Read به‌طور متوسط ۲ KB و payload Write برابر ۱ KB باشد، در پیک حدود `4,000 × 2,000 + 1,000 × 1,000 = 9 MB/s` payload غالب شبکه داریم. سربار TLS/HTTP، انتقال داخلی، replication و fan-out باید جدا محاسبه شوند.

**Availability:** هدف 99.9٪ در یک ماه ۳۰ روزه حدود 43.2 دقیقه و 99.99٪ حدود 4.32 دقیقه error budget ایجاد می‌کند. p95 یعنی ۹۵٪ درخواست‌های اندازه‌گیری‌شده به زمان هدف یا کمتر رسیده‌اند؛ p95 اجزا را نمی‌توان به‌طور دقیق با هم جمع کرد. SLO هدف قابل اندازه‌گیری است و SLA تعهد قراردادی جداگانه است.

**نکته:** تعداد Writeها همیشه برابر تعداد رکوردهای جدید نیست. Update ممکن است رشد خالص داده ایجاد نکند؛ audit log، outbox، replica، ایندکس و پیوست‌ها نیز می‌توانند write amplification یا رشد مستقل داشته باشند. در سیستم رسانه‌ای، باید ترافیک کنترل و انتقال فایل را جدا حساب کرد.

## معیار نمره‌دهی پیشنهادی تمرین ۲۰ نمره‌ای

| بخش | نمره |
| --- | ---: |
| تحلیل نیازمندی‌ها و فرض‌های بار | ۳ |
| محاسبات Read/Write، ظرفیت، پیک و پهنای باند | ۴ |
| API، مدل داده و معماری | ۶ |
| سازگاری، مقیاس‌پذیری، امنیت و خرابی | ۴ |
| دفاع از trade-off، تست و برنامه اجرای Team Lead | ۳ |
| **کل** | **۲۰** |

[بازگشت به فهرست همه سؤال‌ها](#contents)

</div>
