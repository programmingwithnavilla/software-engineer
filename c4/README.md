<div dir="rtl">

# مجموعه کامل ۹۲ تمرین طراحی معماری نرم‌افزار با C4

این مجموعه شامل ۸۰ تمرین پیشرفتهٔ Senior و Technical Team Lead، ۱۰ تمرین پایه تا پیشرفته و ۲ نمونهٔ تکمیلی است. هر سناریو در پوشهٔ مستقل خود دارای پاسخ معماری، نمودارهای C1 تا C4 و ERD و سند تصمیم معماری (ADR) است. فایل‌های PNG و منابع DOT موجود در کنار همان سناریو قرار دارند.

[تمرین‌های پیشرفته (۰۱–۸۰)](#advanced-examples) · [تمرین‌های پایه تا پیشرفته (۸۱–۹۰)](#foundational-examples) · [نمونه‌های تکمیلی (۹۱–۹۲)](#additional-examples) · [روش مطالعه و نمره‌بندی](#study-guide) · [فهرست System Design (۵۰ تمرین)](../system-design/README.md) · [بانک ۱۰۰ تصمیم معماری](../adr/README.md)

## Advanced Examples

| شماره | سناریو | محور طراحی | سطح | ADR |
| ---: | --- | --- | --- | --- |
| 01 | [درگاه متمرکز API و محدودسازی نرخ](examples/01-api-gateway/README.md) | معماری توزیع‌شده | Senior / Team Lead | [ADR](examples/01-api-gateway/ADR.md) |
| 02 | [هویت و مجوز چندمستاجری سازمانی](examples/02-tenant-identity/README.md) | امنیت و جداسازی داده | Senior / Team Lead | [ADR](examples/02-tenant-identity/ADR.md) |
| 03 | [سامانه Feature Flag و انتشار تدریجی قابلیت](examples/03-feature-flags/README.md) | معماری قابلیت و انتشار | Senior / Team Lead | [ADR](examples/03-feature-flags/ADR.md) |
| 04 | [زمان‌بند توزیع‌شده و اجرای قابل اعتماد Job](examples/04-job-scheduler/README.md) | هم‌زمانی و قابلیت بازیابی | Senior / Team Lead | [ADR](examples/04-job-scheduler/ADR.md) |
| 05 | [پلتفرم انتشار Webhook قابل اعتماد](examples/05-webhook-delivery/README.md) | یکپارچه‌سازی غیرهم‌زمان | Senior / Team Lead | [ADR](examples/05-webhook-delivery/ADR.md) |
| 06 | [سامانه پیام‌رسان لحظه‌ای سازمانی](examples/06-chat/README.md) | ارتباط لحظه‌ای و ترتیب رویداد | Senior / Team Lead | [ADR](examples/06-chat/ADR.md) |
| 07 | [سامانه ویرایش هم‌زمان سند](examples/07-collaboration/README.md) | هم‌زمانی و سازگاری نهایی | Senior / Team Lead | [ADR](examples/07-collaboration/ADR.md) |
| 08 | [پلتفرم پردازش و پخش ویدئو](examples/08-video-streaming/README.md) | پردازش غیرهم‌زمان و تحویل محتوا | Senior / Team Lead | [ADR](examples/08-video-streaming/ADR.md) |
| 09 | [سامانه جست‌وجو و نمایه‌سازی سازمانی](examples/09-search-index/README.md) | مدل خواندن و سازگاری نهایی | Senior / Team Lead | [ADR](examples/09-search-index/ADR.md) |
| 10 | [خط لوله تغییرات داده و CDC سازمانی](examples/10-cdc-pipeline/README.md) | پردازش جریان و تکامل Schema | Senior / Team Lead | [ADR](examples/10-cdc-pipeline/ADR.md) |
| 11 | [سامانه اندازه‌گیری هوشمند مصرف و صورتحساب](examples/11-smart-meter/README.md) | IoT و پردازش داده حجیم | Senior / Team Lead | [ADR](examples/11-smart-meter/ADR.md) |
| 12 | [سامانه تخصیص لحظه‌ای سفر و راننده](examples/12-ride-dispatch/README.md) | پردازش مکانی و هم‌زمانی | Senior / Team Lead | [ADR](examples/12-ride-dispatch/ADR.md) |
| 13 | [سامانه هماهنگ‌سازی پرداخت چنددرگاهی](examples/13-payment-orchestration/README.md) | طراحی تراکنش بین سیستم‌ها | Senior / Team Lead | [ADR](examples/13-payment-orchestration/ADR.md) |
| 14 | [سامانه تسویه و واریز پذیرندگان](examples/14-settlement-payout/README.md) | پردازش دسته‌ای مالی و حسابرسی | Senior / Team Lead | [ADR](examples/14-settlement-payout/ADR.md) |
| 15 | [سامانه تشکیل پرونده و ارزیابی وام بانکی](examples/15-loan-origination/README.md) | گردش کار و تصمیم‌گیری نسخه‌دار | Senior / Team Lead | [ADR](examples/15-loan-origination/ADR.md) |
| 16 | [سامانه پایش تراکنش و کشف الگوهای پول‌شویی](examples/16-aml-monitoring/README.md) | پردازش جریان و بررسی پرونده | Senior / Team Lead | [ADR](examples/16-aml-monitoring/ADR.md) |
| 17 | [سامانه مدیریت رضایت و دسترسی Open Banking](examples/17-open-banking/README.md) | امنیت، رضایت و کنترل دسترسی | Senior / Team Lead | [ADR](examples/17-open-banking/ADR.md) |
| 18 | [سامانه گردش کار امضای دیجیتال اسناد](examples/18-digital-signature/README.md) | امنیت، شواهد و نسخه‌پذیری | Senior / Team Lead | [ADR](examples/18-digital-signature/ADR.md) |
| 19 | [سامانه هماهنگ‌سازی پشتیبان‌گیری و بازیابی چندمنطقه‌ای](examples/19-backup-recovery/README.md) | قابلیت بازیابی و مدیریت بحران | Senior / Team Lead | [ADR](examples/19-backup-recovery/ADR.md) |
| 20 | [سامانه رزرو موجودی چندانباره و تخصیص کالا](examples/20-warehouse-reservation/README.md) | تراکنش توزیع‌شده و جبران خطا | Senior / Team Lead | [ADR](examples/20-warehouse-reservation/ADR.md) |
| 21 | [مدیریت اعتراض و بازگشت اجباری وجه](examples/21-chargeback-dispute-management/README.md) | چرخه پرونده، مهلت پاسخ و ثبت مالی | Senior / Team Lead | [ADR](examples/21-chargeback-dispute-management/ADR.md) |
| 22 | [گردش کار احراز هویت مشتری](examples/22-kyc-case-management/README.md) | ارکستراسیون بررسی هویت، تصمیم نسخه‌دار و داده حساس | Senior / Team Lead | [ADR](examples/22-kyc-case-management/ADR.md) |
| 23 | [حواله بین‌المللی و تبدیل ارز](examples/23-cross-border-remittance/README.md) | Quote زمان‌دار، FX، مسیر تسویه و نتیجه نامعلوم | Senior / Team Lead | [ADR](examples/23-cross-border-remittance/ADR.md) |
| 24 | [موتور محاسبه مالیات و صدور فاکتور](examples/24-tax-invoicing-engine/README.md) | قانون نسخه‌دار، rounding و بازتولید تاریخی | Senior / Team Lead | [ADR](examples/24-tax-invoicing-engine/ADR.md) |
| 25 | [سامانه حق دسترسی مبتنی بر قرارداد](examples/25-contract-entitlement-service/README.md) | مجوز مبتنی بر محصول، مصرف سهمیه و تغییر قرارداد | Senior / Team Lead | [ADR](examples/25-contract-entitlement-service/ADR.md) |
| 26 | [سامانه رخداد حسابرسی چندمستاجری](examples/26-multi-tenant-audit-log/README.md) | تمامیت رخداد، جست‌وجو و retention | Senior / Team Lead | [ADR](examples/26-multi-tenant-audit-log/ADR.md) |
| 27 | [هماهنگ‌سازی حذف داده شخصی](examples/27-privacy-erasure-orchestration/README.md) | Data inventory، حذف توزیع‌شده و اثبات تکمیل | Senior / Team Lead | [ADR](examples/27-privacy-erasure-orchestration/ADR.md) |
| 28 | [پردازش سند و استخراج متن](examples/28-document-ingestion-and-ocr/README.md) | پردازش فایل سنگین، صف چندمرحله‌ای و کیفیت | Senior / Team Lead | [ADR](examples/28-document-ingestion-and-ocr/ADR.md) |
| 29 | [مخزن Artifact نرم‌افزاری](examples/29-software-artifact-registry/README.md) | Content addressability، تغییرناپذیری و زنجیره تأمین | Senior / Team Lead | [ADR](examples/29-software-artifact-registry/ADR.md) |
| 30 | [سامانه مدیریت تنظیمات توزیع‌شده](examples/30-distributed-config-service/README.md) | نسخه تنظیمات، پخش سریع و سازگاری rollout | Senior / Team Lead | [ADR](examples/30-distributed-config-service/ADR.md) |
| 31 | [سرویس هماهنگی قفل و Lease توزیع‌شده](examples/31-distributed-lock-coordination/README.md) | Linearizability، fencing و تحمل partition | Senior / Team Lead | [ADR](examples/31-distributed-lock-coordination/ADR.md) |
| 32 | [پلتفرم بررسی و تعدیل محتوا](examples/32-content-moderation-platform/README.md) | پردازش ناهم‌زمان، تصمیم نسخه‌دار و صف انسانی | Senior / Team Lead | [ADR](examples/32-content-moderation-platform/ADR.md) |
| 33 | [پلتفرم پیشنهاد شخصی‌سازی‌شده](examples/33-personalized-recommendation-platform/README.md) | Candidate retrieval، ranking و تازگی ویژگی‌ها | Senior / Team Lead | [ADR](examples/33-personalized-recommendation-platform/ADR.md) |
| 34 | [پلتفرم ذخیره‌سازی اشیای توزیع‌شده](examples/34-object-storage-platform/README.md) | Multipart upload، durability و metadata consistency | Senior / Team Lead | [ADR](examples/34-object-storage-platform/ADR.md) |
| 35 | [پلتفرم مهاجرت Schema دیتابیس](examples/35-database-schema-migration-platform/README.md) | Online migration، Backfill و سازگاری چندنسخه‌ای | Senior / Team Lead | [ADR](examples/35-database-schema-migration-platform/ADR.md) |
| 36 | [پلتفرم مدیریت Incident و On-call](examples/36-incident-management-platform/README.md) | Deduplication هشدار، هماهنگی پاسخ و timeline | Senior / Team Lead | [ADR](examples/36-incident-management-platform/ADR.md) |
| 37 | [پلتفرم پردازش جریان رویداد](examples/37-stream-processing-platform/README.md) | Event time، checkpoint، replay و اثر نهایی یکتا | Senior / Team Lead | [ADR](examples/37-stream-processing-platform/ADR.md) |
| 38 | [مدیریت چرخه گواهی و mTLS](examples/38-certificate-lifecycle-platform/README.md) | صدور و چرخش امن گواهی، ابطال و continuity | Senior / Team Lead | [ADR](examples/38-certificate-lifecycle-platform/ADR.md) |
| 39 | [پلتفرم DNS مدیریت‌شده](examples/39-managed-dns-platform/README.md) | کنترل تغییر Zone، توزیع authoritative و TTL | Senior / Team Lead | [ADR](examples/39-managed-dns-platform/ADR.md) |
| 40 | [پلتفرم خرید سازمانی و تأمین‌کننده](examples/40-supplier-procurement-platform/README.md) | استعلام قیمت، مناقصه نسخه‌دار و تصمیم چندمرحله‌ای | Senior / Team Lead | [ADR](examples/40-supplier-procurement-platform/ADR.md) |
| 41 | [پلتفرم کش توزیع‌شده سازمانی](examples/41-distributed-cache/README.md) | Cache invalidation, hot key, shard ownership | Senior / Team Lead | [ADR](examples/41-distributed-cache/ADR.md) |
| 42 | [سامانه ثبت Schema و سازگاری رویداد](examples/42-schema-registry/README.md) | Schema evolution, compatibility, governance | Senior / Team Lead | [ADR](examples/42-schema-registry/ADR.md) |
| 43 | [سامانه پیام‌رسان زیرساختی پایدار](examples/43-durable-message-broker/README.md) | Partition log, replication, offset | Senior / Team Lead | [ADR](examples/43-durable-message-broker/ADR.md) |
| 44 | [پلتفرم اجرای Build توزیع‌شده](examples/44-remote-build-execution/README.md) | Hermetic build, content-addressed cache, sandbox | Senior / Team Lead | [ADR](examples/44-remote-build-execution/ADR.md) |
| 45 | [پلتفرم رهگیری توزیع‌شده Trace](examples/45-distributed-tracing/README.md) | Trace ID, tail sampling, out-of-order spans | Senior / Team Lead | [ADR](examples/45-distributed-tracing/ADR.md) |
| 46 | [پلتفرم ذخیره و پرس‌وجوی Metric چندمستاجری](examples/46-timeseries-metrics/README.md) | Cardinality, TSDB, downsampling | Senior / Team Lead | [ADR](examples/46-timeseries-metrics/ADR.md) |
| 47 | [پلتفرم کنترل کیفیت داده](examples/47-data-quality-gate/README.md) | Data contracts, quarantine, quality gates | Senior / Team Lead | [ADR](examples/47-data-quality-gate/ADR.md) |
| 48 | [کاتالوگ جدول تراکنشی در Data Lake](examples/48-transactional-data-lake-catalog/README.md) | Snapshot isolation, optimistic commit, orphan GC | Senior / Team Lead | [ADR](examples/48-transactional-data-lake-catalog/ADR.md) |
| 49 | [پلتفرم صدور اعتبارنامه موقت](examples/49-dynamic-secret-leasing/README.md) | Lease, revocation, secret zero | Senior / Team Lead | [ADR](examples/49-dynamic-secret-leasing/ADR.md) |
| 50 | [کنترل‌پلین Service Mesh](examples/50-service-mesh-control-plane/README.md) | xDS snapshots, traffic policies, independent data plane | Senior / Team Lead | [ADR](examples/50-service-mesh-control-plane/ADR.md) |
| 51 | [درگاه دسترسی ممتاز و نشست مدیریتی](examples/51-privileged-access-broker/README.md) | JIT access, session fencing, audit | Senior / Team Lead | [ADR](examples/51-privileged-access-broker/ADR.md) |
| 52 | [کاتالوگ سرویس و پورتال توسعه‌دهنده](examples/52-internal-service-catalog/README.md) | Ownership graph, discovery, lifecycle | Senior / Team Lead | [ADR](examples/52-internal-service-catalog/ADR.md) |
| 53 | [سامانه اعتبارسنجی زنجیره تأمین نرم‌افزار](examples/53-supply-chain-attestation/README.md) | SBOM, provenance, admission gate | Senior / Team Lead | [ADR](examples/53-supply-chain-attestation/ADR.md) |
| 54 | [مهاجرت داده Tenant میان مناطق](examples/54-tenant-residency-migration/README.md) | Backfill, change catch-up, cutover fencing | Senior / Team Lead | [ADR](examples/54-tenant-residency-migration/ADR.md) |
| 55 | [پلتفرم توزیع و ابطال کش CDN](examples/55-cdn-cache-invalidation/README.md) | Edge delivery, purge propagation, origin protection | Senior / Team Lead | [ADR](examples/55-cdn-cache-invalidation/ADR.md) |
| 56 | [پلتفرم آموزش و ارزیابی مدل ML](examples/56-ml-training-evaluation/README.md) | Reproducibility, evaluation gates, GPU scheduling | Senior / Team Lead | [ADR](examples/56-ml-training-evaluation/ADR.md) |
| 57 | [حراج لحظه‌ای تبلیغات دیجیتال](examples/57-programmatic-ad-auction/README.md) | Deadline bidding, budget authorization, attribution | Senior / Team Lead | [ADR](examples/57-programmatic-ad-auction/ADR.md) |
| 58 | [سامانه همتاسازی بازیکنان چندنفره](examples/58-multiplayer-matchmaking/README.md) | Fairness, queue partition, atomic match claims | Senior / Team Lead | [ADR](examples/58-multiplayer-matchmaking/ADR.md) |
| 59 | [پلتفرم آزمون آنلاین و تصحیح](examples/59-online-examination-grading/README.md) | Autosave, deadline, deterministic grading | Senior / Team Lead | [ADR](examples/59-online-examination-grading/ADR.md) |
| 60 | [سامانه مجوز مصرف محتوای دیجیتال](examples/60-digital-content-licensing/README.md) | Rights windows, regional entitlement, revocation | Senior / Team Lead | [ADR](examples/60-digital-content-licensing/ADR.md) |
| 61 | [موتور تخفیف و مصرف کوپن](examples/61-promotion-coupon-redemption/README.md) | Rule composition, redemption caps, deterministic pricing | Senior / Team Lead | [ADR](examples/61-promotion-coupon-redemption/ADR.md) |
| 62 | [سامانه صورتحساب اشتراک و محاسبه تناسبی](examples/62-subscription-billing-proration/README.md) | Billing periods, plan change, immutable charge | Senior / Team Lead | [ADR](examples/62-subscription-billing-proration/ADR.md) |
| 63 | [سامانه رسیدگی و ارزیابی خسارت بیمه](examples/63-insurance-claim-adjudication/README.md) | Policy version, evidence, staged decision | Senior / Team Lead | [ADR](examples/63-insurance-claim-adjudication/ADR.md) |
| 64 | [موتور تطبیق سفارش بازار](examples/64-exchange-order-matching/README.md) | Price-time priority, single sequencer, deterministic replay | Senior / Team Lead | [ADR](examples/64-exchange-order-matching/ADR.md) |
| 65 | [سامانه مجوز کارت و رزرو مبلغ](examples/65-card-authorization-holds/README.md) | Available balance, partial capture, expiry | Senior / Team Lead | [ADR](examples/65-card-authorization-holds/ADR.md) |
| 66 | [سامانه وصول دوره‌ای برداشت مستقیم](examples/66-recurring-direct-debit/README.md) | Mandate version, scheduled collection, unknown result | Senior / Team Lead | [ADR](examples/66-recurring-direct-debit/ADR.md) |
| 67 | [سامانه تحویل نتیجه آزمایشگاه](examples/67-clinical-lab-result-delivery/README.md) | Result version, clinician release, correction tracking | Senior / Team Lead | [ADR](examples/67-clinical-lab-result-delivery/ADR.md) |
| 68 | [سامانه بازآرایی سفر پس از اختلال پرواز](examples/68-airline-irregular-operations/README.md) | Mass disruption, itinerary consistency, seat reservation saga | Senior / Team Lead | [ADR](examples/68-airline-irregular-operations/ADR.md) |
| 69 | [سامانه مرجوعی و لجستیک معکوس](examples/69-reverse-logistics-returns/README.md) | Return lifecycle, inspection, refund and restock | Senior / Team Lead | [ADR](examples/69-reverse-logistics-returns/ADR.md) |
| 70 | [سامانه مدیریت نشست شارژ خودروی برقی](examples/70-ev-charging-orchestration/README.md) | Connector ownership, offline meter, charge settlement | Senior / Team Lead | [ADR](examples/70-ev-charging-orchestration/ADR.md) |
| 71 | [موتور اجرای توزیع‌شدهٔ SQL](examples/71-distributed-sql/README.md) | Stage retry · Shuffle commit | Senior / Team Lead | [ADR](examples/71-distributed-sql/ADR.md) |
| 72 | [انتشار یکپارچهٔ کاشی‌های نقشه](examples/72-map-tile-releases/README.md) | Immutable tiles · Atomic cutover | Senior / Team Lead | [ADR](examples/72-map-tile-releases/ADR.md) |
| 73 | [همگام‌سازی آفلاین گزارش‌های میدانی](examples/73-offline-field-sync/README.md) | Causal edits · Tombstones | Senior / Team Lead | [ADR](examples/73-offline-field-sync/ADR.md) |
| 74 | [انتساب نتایج آزمایش‌های A/B](examples/74-experiment-attribution/README.md) | Exposure deduplication · Late events | Senior / Team Lead | [ADR](examples/74-experiment-attribution/ADR.md) |
| 75 | [کنفرانس ویدیویی زنده با SFU](examples/75-live-conferencing-sfu/README.md) | Simulcast · Receiver budget | Senior / Team Lead | [ADR](examples/75-live-conferencing-sfu/ADR.md) |
| 76 | [به‌روزرسانی مرحله‌ای نرم‌افزار دستگاه‌ها](examples/76-device-ota/README.md) | A/B slots · Health gates | Senior / Team Lead | [ADR](examples/76-device-ota/ADR.md) |
| 77 | [حل وابستگی بسته‌های نرم‌افزاری](examples/77-dependency-resolution/README.md) | Constraint solving · Lockfile | Senior / Team Lead | [ADR](examples/77-dependency-resolution/ADR.md) |
| 78 | [محاسبهٔ سقف روزانهٔ کرایهٔ حمل‌ونقل](examples/78-transit-fare-capping/README.md) | Late taps · Daily cap | Senior / Team Lead | [ADR](examples/78-transit-fare-capping/ADR.md) |
| 79 | [ردیابی تبار ستون‌ها و تحلیل اثر تغییر](examples/79-column-lineage/README.md) | Versioned graph · Cycle detection | Senior / Team Lead | [ADR](examples/79-column-lineage/ADR.md) |
| 80 | [برچسب‌گذاری چندداوری و کنترل کیفیت داده](examples/80-annotation-consensus/README.md) | Blind review · Consensus · Adjudication | Senior / Team Lead | [ADR](examples/80-annotation-consensus/ADR.md) |

## Foundational Examples

| شماره | سناریو | محور طراحی | سطح | ADR |
| ---: | --- | --- | --- | --- |
| 81 | [سامانه امانت کتابخانه](examples/81-library/README.md) | Library API / Loan Policy | مقدماتی | [ADR](examples/81-library/ADR.md) |
| 82 | [سامانه نوبت‌دهی درمانگاه](examples/82-appointment/README.md) | Appointment API / Availability Policy | مقدماتی | [ADR](examples/82-appointment/ADR.md) |
| 83 | [سامانه درخواست و تأیید هزینه سازمانی](examples/83-expense/README.md) | Expense API / Approval Policy | مقدماتی | [ADR](examples/83-expense/ADR.md) |
| 84 | [سامانه ثبت سفارش فروشگاه آنلاین](examples/84-ecommerce/README.md) | Order API / Inventory Service | متوسط | [ADR](examples/84-ecommerce/ADR.md) |
| 85 | [سامانه رزرو صندلی و فروش بلیت](examples/85-ticketing/README.md) | Reservation API / Seat Hold Policy | متوسط | [ADR](examples/85-ticketing/ADR.md) |
| 86 | [سامانه پردازش و تبدیل فایل](examples/86-file-processing/README.md) | Conversion Worker / File Converter | متوسط | [ADR](examples/86-file-processing/ADR.md) |
| 87 | [سامانه کیف پول و انتقال وجه](examples/87-wallet/README.md) | Wallet API / Transfer Service | متوسط | [ADR](examples/87-wallet/ADR.md) |
| 88 | [سامانه ارسال اعلان چندکاناله](examples/88-notification/README.md) | Delivery Worker / Retry & Rate Policy | پیشرفته | [ADR](examples/88-notification/ADR.md) |
| 89 | [سامانه رهگیری لحظه‌ای ناوگان](examples/89-fleet/README.md) | Location Processor / Geofence Evaluator | پیشرفته | [ADR](examples/89-fleet/ADR.md) |
| 90 | [سامانه تطبیق تراکنش‌های بانکی](examples/90-bank-reconciliation/README.md) | Reconciliation Worker / Match Engine | پیشرفته | [ADR](examples/90-bank-reconciliation/ADR.md) |

## Additional Examples

| شماره | سناریو | محور طراحی | سطح | ADR |
| ---: | --- | --- | --- | --- |
| 91 | [سامانه مدیریت متمرکز لاگ](examples/91-centralized-logging/README.md) | Log API, OpenSearch, Log Validator | آموزشی | [ADR](examples/91-centralized-logging/ADR.md) |
| 92 | [سامانه تشخیص تقلب بانکی](examples/92-bank-fraud-detection/README.md) | Fraud Decision API, Risk Engine | پیشرفته | [ADR](examples/92-bank-fraud-detection/ADR.md) |

## Study Guide

- ابتدا صورت مسئله، مرز سامانه و نیازمندی‌ها را مشخص کنید.
- C1 را از افراد و سامانه‌های بیرونی آغاز کنید، C2 را در سطح Container، C3 را در سطح Component و C4 را در سطح کلاس و رابط طراحی کنید.
- ERD، کلیدها، قیود، رابطه‌ها و مرز سازگاری را توضیح دهید.
- در ADR، گزینه‌ها، تصمیم، پیامدها، آزمون پذیرش و راهبرد بازیابی را بررسی کنید.
- اعداد ظرفیت و SLO فرض‌های آموزشی‌اند. تحقق آن‌ها باید در محیط آزمون سنجیده شود.

**نمره‌بندی پیشنهادی از ۲۰ نمره** — C1 دو نمره، C2 چهار نمره، C3 چهار نمره، C4 سه نمره، ERD سه نمره و دفاع از نیازمندی‌های غیرعملکردی چهار نمره.

**ساختار هر تمرین**

```text
examples/NN-scenario/
  README.md
  ADR.md
  diagrams/
    01-context.png
    02-container.png
    03-component.png
    04-code-class.png
    05-database-erd.png
```

[مرجع رسمی مدل C4](https://c4model.com/diagrams)

</div>
