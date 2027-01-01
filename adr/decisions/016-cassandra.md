<div dir="rtl">

# ADR-016 — Cassandra / Wide-Column Store

**انتخاب Cassandra و Wide-column DB**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

میلیون‌ها رخداد زمان‌محور در چند node باید با write بالا و خواندن بر کلید مشخص ذخیره شوند.

## 2. Decision Drivers — معیارهای تصمیم

write throughput، access pattern ثابت، partition key، retention و consistency.

## 3. Decision — چرا این انتخاب؟

برای داده حجیم با queryهای از پیش معلوم و partition key متوازن، wide-column مانند Cassandra را ارزیابی کنید. consistency level و replication بر اساس failure model تعیین شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- مقیاس افقی write و توزیع داده
- خواندن کارآمد queryهای مطابق کلید پارتیشن

### معایب و هزینه‌ها

- denormalization و محدودیت query دلخواه
- hot partition، repair و tombstone نیازمند کنترل

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| PostgreSQL partitioned | SQL کامل و قیدهای رابطه‌ای | ظرفیت write یک مالک محدود |
| DynamoDB یا KV مدیریت‌شده | کاهش عملیات میزبان | قیمت و مدل سرویس وابسته به provider |

## 6. Implementation — نحوه اجرا و کنترل ریسک

query-first schema، حد اندازه partition، TTL و repair strategy را طراحی کنید. داده حساس با نیاز تراکنش چندرکوردی جدا ارزیابی شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع node و بار شدید یک کلید device | رفتار read/write مطابق consistency contract، p99 و فضای tombstone سنجیده شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر access pattern ناشناخته یا تراکنش رابطه‌ای غالب است، ذخیره رابطه‌ای یا analytics مستقل گزینه مناسب‌تر می‌شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [System Design 22 — Per-conversation durable sequencing](../../system-design/22-real-time-messaging-ADR.md)
- [System Design 29 — Device-keyed telemetry and event-time state](../../system-design/29-iot-telemetry-ADR.md)

## تصمیم‌های مرتبط

[015 — MongoDB / Document Database](015-mongodb.md) · [017 — Managed Key-Value / DynamoDB](017-dynamodb-key-value.md) · [023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [024 — Database Sharding](024-database-sharding.md) · [040 — CAP, Consistency Models and Quorum](040-consistency-and-cap.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
