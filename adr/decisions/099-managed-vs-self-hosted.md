<div dir="rtl">

# ADR-099 — Managed Service vs Self-Hosted

**سرویس مدیریت‌شده یا Self-hosted**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تیم باید بین بهره‌برداری DB، broker یا cluster خودش و خرید سرویس مدیریت‌شده انتخاب کند. هزینه واقعی پشتیبانی و incident نامعلوم است.

## 2. Decision Drivers — معیارهای تصمیم

TCO، SLA قراردادی، residency، قابلیت پشتیبانی، performance، exit strategy و مهارت تیم.

## 3. Decision — چرا این انتخاب؟

Managed service وقتی کاهش عملیات و SLA قراردادی با نیاز latency و کنترل داده سازگار است، انتخاب اولیه قابل ارزیابی است. Self-hosted وقتی کنترل ویژه لازم یا workload و تیم بالغ هزینه را توجیه می‌کند مناسب است.

## 4. Consequences — مزایا و معایب

### مزایا

- عملیات patch/backup در سرویس مدیریت‌شده کمتر می‌شود
- Self-hosted کنترل config و چرخه release را افزایش می‌دهد

### معایب و هزینه‌ها

- Managed provider lock-in، محدودیت config و هزینه مصرف
- Self-hosted نیاز به on-call، patch، HA و ظرفیت داخلی دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Hybrid-managed control/data plane | تفکیک عملیات و کنترل بخشی از داده | پیچیدگی قرارداد و ارتباط دو محیط |
| خرید SaaS end-to-end | تحویل سریع قابلیت آماده | سفارشی‌سازی و مالکیت داده محدودتر |

## 6. Implementation — نحوه اجرا و کنترل ریسک

TCO = زیرساخت + زمان نفر-ساعت + پشتیبانی + ترافیک خروجی + ریسک توقف + مهاجرت خروج. مدل استفاده، backup/restore و export داده را PoC کنید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| قطع provider یا node خودمیزبان و بازیابی export در محل جایگزین | RPO/RTO و هزینه سالانه بر اساس بار، تیم و قرارداد واقعی قابل مقایسه و داده قابل بازیابی باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر رشد حجم، تغییر قرارداد یا محدودیت residency هزینه کل یا ریسک را عوض کند، گزینه و exit plan به‌روز شوند.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 19 — Verified Immutable Multi-region Backups](../../c4/examples/19-backup-recovery/ADR.md)
- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 46 — Time partitioned TSDB with tenant cardinality admission](../../c4/examples/46-timeseries-metrics/ADR.md)
- [System Design 46 — Immutable remote backups and verified restoration](../../system-design/46-backup-and-disaster-recovery-ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[010 — Serverless / FaaS](010-serverless.md) · [011 — PostgreSQL](011-postgresql.md) · [016 — Cassandra / Wide-Column Store](016-cassandra.md) · [017 — Managed Key-Value / DynamoDB](017-dynamodb-key-value.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [067 — Backup, PITR and Restore Verification](067-backup-and-point-in-time-recovery.md) · [072 — Kubernetes vs Simpler Orchestration](072-kubernetes-or-alternatives.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
