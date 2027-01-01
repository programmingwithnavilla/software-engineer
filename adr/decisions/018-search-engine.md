<div dir="rtl">

# ADR-018 — OpenSearch / Elasticsearch

**انتخاب موتور جست‌وجوی متنی**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — انتخاب دیتابیس و مدل ذخیره‌سازی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

کاربر جست‌وجو روی متن، فیلتر، facet و رتبه‌بندی دارد که query روی DB اصلی را سنگین می‌کند.

## 2. Decision Drivers — معیارهای تصمیم

کیفیت relevance، latency، freshness، ACL و هزینه index.

## 3. Decision — چرا این انتخاب؟

Search Engine برای index مشتق و queryهای متنی مناسب است. پایگاه اصلی یا log معتبر را مرجع مالکیت و مجوز نگه دارید تا index بازسازی‌پذیر باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- جست‌وجوی متنی و aggregation تخصصی
- تفکیک بار جست‌وجو از OLTP

### معایب و هزینه‌ها

- eventual consistency و index lag
- هزینه شارد، mapping و rebuild

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| SQL full-text | سادگی و تراکنش نزدیک به داده | انعطاف relevance و scale ممکن است محدود باشد |
| Vector Search | بازخوانی معنایی | نیاز به embedding، کنترل کیفیت و فیلترهای دقیق |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Schema mapping، version guard، index alias و فیلتر tenant/ACL اجباری طراحی شوند. tombstone و رویدادها تا بازه replay نگه داشته شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| حذف سند و revoke در زمان عقب‌ماندگی index | نتیجه غیرمجاز نمایش داده نشود و rebuild/alias با نسخه مرجع همگرا شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر workload جست‌وجو کوچک است، DB relation full-text ساده‌تر است. رشد index lag یا هزینه، نیاز به بازنگری projection دارد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 09 — Versioned Search Projection and Blue-Green Reindexing](../../c4/examples/09-search-index/ADR.md)
- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [C4 91 — OpenSearch-backed Centralized Log Management](../../c4/examples/91-centralized-logging/ADR.md)
- [System Design 25 — Version-guarded indexing and controlled alias swaps](../../system-design/25-enterprise-search-ADR.md)

## تصمیم‌های مرتبط

[007 — CQRS](007-cqrs.md) · [011 — PostgreSQL](011-postgresql.md) · [026 — Index Strategy](026-database-indexing.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
