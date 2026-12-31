<div dir="rtl">

# ۳۰ تمرین پیشرفته طراحی معماری C4 و ADR (۴۱ تا ۷۰)

این مجموعه ادامه تمرین‌های Technical Team Lead است و برای سطح Senior/Lead طراحی شده است. هر سناریو یک سؤال کامل، پاسخ C1 تا C4، ERD، قرارداد API، اهداف عملکردی و ظرفیت، سناریوی خرابی و ADR مستقل دارد. فناوری‌ها، اعداد SLO و سیاست‌های دامنه فرض تمرین هستند.

[تمرین‌های ۱ تا ۲۰](../c4-team-lead-20/README.md) · [تمرین‌های ۲۱ تا ۴۰](../c4-team-lead-21-40/README.md) · [تمرین‌های ۷۱ تا ۸۰](../c4-team-lead-71-80/README.md) · [فهرست اصلی C4](../README.md)

## Contents

| شماره | سؤال و پاسخ C4 | محور تصمیم معماری | ADR مستقل |
| --- | --- | --- | --- |
| 41 | [پلتفرم کش توزیع‌شده سازمانی](41-distributed-cache/README.md) | Cache invalidation, hot key, shard ownership | [ADR](41-distributed-cache/ADR.md) |
| 42 | [سامانه ثبت Schema و سازگاری رویداد](42-schema-registry/README.md) | Schema evolution, compatibility, governance | [ADR](42-schema-registry/ADR.md) |
| 43 | [سامانه پیام‌رسان زیرساختی پایدار](43-durable-message-broker/README.md) | Partition log, replication, offset | [ADR](43-durable-message-broker/ADR.md) |
| 44 | [پلتفرم اجرای Build توزیع‌شده](44-remote-build-execution/README.md) | Hermetic build, content-addressed cache, sandbox | [ADR](44-remote-build-execution/ADR.md) |
| 45 | [پلتفرم رهگیری توزیع‌شده Trace](45-distributed-tracing/README.md) | Trace ID, tail sampling, out-of-order spans | [ADR](45-distributed-tracing/ADR.md) |
| 46 | [پلتفرم ذخیره و پرس‌وجوی Metric چندمستاجری](46-timeseries-metrics/README.md) | Cardinality, TSDB, downsampling | [ADR](46-timeseries-metrics/ADR.md) |
| 47 | [پلتفرم کنترل کیفیت داده](47-data-quality-gate/README.md) | Data contracts, quarantine, quality gates | [ADR](47-data-quality-gate/ADR.md) |
| 48 | [کاتالوگ جدول تراکنشی در Data Lake](48-transactional-data-lake-catalog/README.md) | Snapshot isolation, optimistic commit, orphan GC | [ADR](48-transactional-data-lake-catalog/ADR.md) |
| 49 | [پلتفرم صدور اعتبارنامه موقت](49-dynamic-secret-leasing/README.md) | Lease, revocation, secret zero | [ADR](49-dynamic-secret-leasing/ADR.md) |
| 50 | [کنترل‌پلین Service Mesh](50-service-mesh-control-plane/README.md) | xDS snapshots, traffic policies, independent data plane | [ADR](50-service-mesh-control-plane/ADR.md) |
| 51 | [درگاه دسترسی ممتاز و نشست مدیریتی](51-privileged-access-broker/README.md) | JIT access, session fencing, audit | [ADR](51-privileged-access-broker/ADR.md) |
| 52 | [کاتالوگ سرویس و پورتال توسعه‌دهنده](52-internal-service-catalog/README.md) | Ownership graph, discovery, lifecycle | [ADR](52-internal-service-catalog/ADR.md) |
| 53 | [سامانه اعتبارسنجی زنجیره تأمین نرم‌افزار](53-supply-chain-attestation/README.md) | SBOM, provenance, admission gate | [ADR](53-supply-chain-attestation/ADR.md) |
| 54 | [مهاجرت داده Tenant میان مناطق](54-tenant-residency-migration/README.md) | Backfill, change catch-up, cutover fencing | [ADR](54-tenant-residency-migration/ADR.md) |
| 55 | [پلتفرم توزیع و ابطال کش CDN](55-cdn-cache-invalidation/README.md) | Edge delivery, purge propagation, origin protection | [ADR](55-cdn-cache-invalidation/ADR.md) |
| 56 | [پلتفرم آموزش و ارزیابی مدل ML](56-ml-training-evaluation/README.md) | Reproducibility, evaluation gates, GPU scheduling | [ADR](56-ml-training-evaluation/ADR.md) |
| 57 | [حراج لحظه‌ای تبلیغات دیجیتال](57-programmatic-ad-auction/README.md) | Deadline bidding, budget authorization, attribution | [ADR](57-programmatic-ad-auction/ADR.md) |
| 58 | [سامانه همتاسازی بازیکنان چندنفره](58-multiplayer-matchmaking/README.md) | Fairness, queue partition, atomic match claims | [ADR](58-multiplayer-matchmaking/ADR.md) |
| 59 | [پلتفرم آزمون آنلاین و تصحیح](59-online-examination-grading/README.md) | Autosave, deadline, deterministic grading | [ADR](59-online-examination-grading/ADR.md) |
| 60 | [سامانه مجوز مصرف محتوای دیجیتال](60-digital-content-licensing/README.md) | Rights windows, regional entitlement, revocation | [ADR](60-digital-content-licensing/ADR.md) |
| 61 | [موتور تخفیف و مصرف کوپن](61-promotion-coupon-redemption/README.md) | Rule composition, redemption caps, deterministic pricing | [ADR](61-promotion-coupon-redemption/ADR.md) |
| 62 | [سامانه صورتحساب اشتراک و محاسبه تناسبی](62-subscription-billing-proration/README.md) | Billing periods, plan change, immutable charge | [ADR](62-subscription-billing-proration/ADR.md) |
| 63 | [سامانه رسیدگی و ارزیابی خسارت بیمه](63-insurance-claim-adjudication/README.md) | Policy version, evidence, staged decision | [ADR](63-insurance-claim-adjudication/ADR.md) |
| 64 | [موتور تطبیق سفارش بازار](64-exchange-order-matching/README.md) | Price-time priority, single sequencer, deterministic replay | [ADR](64-exchange-order-matching/ADR.md) |
| 65 | [سامانه مجوز کارت و رزرو مبلغ](65-card-authorization-holds/README.md) | Available balance, partial capture, expiry | [ADR](65-card-authorization-holds/ADR.md) |
| 66 | [سامانه وصول دوره‌ای برداشت مستقیم](66-recurring-direct-debit/README.md) | Mandate version, scheduled collection, unknown result | [ADR](66-recurring-direct-debit/ADR.md) |
| 67 | [سامانه تحویل نتیجه آزمایشگاه](67-clinical-lab-result-delivery/README.md) | Result version, clinician release, correction tracking | [ADR](67-clinical-lab-result-delivery/ADR.md) |
| 68 | [سامانه بازآرایی سفر پس از اختلال پرواز](68-airline-irregular-operations/README.md) | Mass disruption, itinerary consistency, seat reservation saga | [ADR](68-airline-irregular-operations/ADR.md) |
| 69 | [سامانه مرجوعی و لجستیک معکوس](69-reverse-logistics-returns/README.md) | Return lifecycle, inspection, refund and restock | [ADR](69-reverse-logistics-returns/ADR.md) |
| 70 | [سامانه مدیریت نشست شارژ خودروی برقی](70-ev-charging-orchestration/README.md) | Connector ownership, offline meter, charge settlement | [ADR](70-ev-charging-orchestration/ADR.md) |

## ساختار پاسخ هر تمرین

- C1 — System Context، مرز سامانه و Actorهای بیرونی.
- C2 — Container، برنامه‌ها و مخازن، فناوری نمونه و رابطه‌های شماره‌دار.
- C3 — Component، جزئیات Container سبزرنگ سطح قبل.
- C4 — UML Class، کلاس‌ها، رابط‌ها و قرارداد Component سبزرنگ C3.
- ERD — مدل منطقی داده با کلید PK/FK/UQ و Cardinality.
- ADR — مسئله تصمیم، معیارهای مقایسه، سه گزینه، تصمیم پیشنهادی، پیامدها، تست پذیرش، rollout، rollback و شرایط بازنگری.

تصاویر PNG برای نمایش مستندات و فایل‌های DOT متناظر برای ویرایش و بازتولید با Graphviz در پوشه هر تمرین قرار دارند. مسیرها و فناوری‌ها نمونه طراحی هستند و تصمیم نهایی به نتایج benchmark، قراردادهای سازمان و مدل خرابی بستگی دارد.

</div>
