<div dir="rtl">

# ADR-040 — CAP, Consistency Models and Quorum

**Consistency، CAP و Quorum**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — کش، Cluster و هماهنگی توزیع‌شده
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

در partition شبکه، پاسخ سریع در هر منطقه می‌تواند با حفظ حالت یکتا و سازگاری قوی رقابت کند.

## 2. Decision Drivers — معیارهای تصمیم

invariant، مدل partition، linearizability/read-your-writes، availability و مدل دوام.

## 3. Decision — چرا این انتخاب؟

برای عملیات با invariant سخت، consistency قوی در مرز داده و عدم پذیرش write فاقد quorum/مالکیت معتبر انتخاب شود. نمای مشتق stale-tolerant می‌تواند eventual باشد. CAP درباره رفتار سیستم هنگام partition است.

## 4. Consequences — مزایا و معایب

### مزایا

- صحت state حساس و رفتار شکست مشخص
- انتخاب مستقل consistency برای هر use case

### معایب و هزینه‌ها

- قربانی شدن بخشی از availability یا latency در قطع ارتباط
- eventual view نیازمند UI و reconciliation است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Eventual Consistency کامل | دسترس‌پذیری محلی بیشتر | احتمال تعارض و خطای invariant |
| Single Region Authoritative | مرز سازگاری ساده‌تر | وابستگی به latency و خرابی منطقه |

## 6. Implementation — نحوه اجرا و کنترل ریسک

تفاوت consistency، durability و isolation را مستند کنید. R/W quorum فقط در مدل الگوریتم مشخص معتبر است و وجود تقاطع به‌تنهایی همه رفتارها را تضمین نمی‌کند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| partition بین دو region بعد از ACK نوشتن و تلاش write هم‌زمان | حالت conflicting قطعی ایجاد نشود و مسیر stale مجاز با freshness contract پاسخ دهد. RPO/RTO طبق مدل سنجیده شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر نیاز هم‌زمان availability کامل و invariant سخت در partition اعلام می‌شود، مرز invariant و قرارداد شکست باید صریح بازتعریف شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 31 — Quorum leases and resource-side fencing](../../c4/examples/31-distributed-lock-coordination/ADR.md)
- [C4 43 — Partitioned append-only log with quorum commits](../../c4/examples/43-durable-message-broker/ADR.md)
- [C4 54 — Online snapshot and CDC migration with fenced cutover](../../c4/examples/54-tenant-residency-migration/ADR.md)
- [System Design 41 — Regional reads with fenced write ownership](../../system-design/41-multi-region-commerce-ADR.md)
- [System Design 23 — CRDT operation log and snapshot recovery](../../system-design/23-collaborative-editor-ADR.md)

## تصمیم‌های مرتبط

[023 — Replication and Read Replicas](023-database-replication-read-replicas.md) · [024 — Database Sharding](024-database-sharding.md) · [027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [039 — Distributed Lock, Lease and Fencing](039-distributed-lock-and-fencing.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [066 — Multi-Region Active-Passive vs Active-Active](066-multi-region-architecture.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
