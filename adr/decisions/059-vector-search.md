<div dir="rtl">

# ADR-059 — Vector Search and Hybrid Retrieval

**جست‌وجوی برداری و Hybrid Retrieval**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — پلتفرم داده و تحلیل
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

جست‌وجوی متن exact match برای پرسش معنایی یا پیشنهاد مشابه کافی نیست و retrieval باید کیفیت قابل اندازه‌گیری داشته باشد.

## 2. Decision Drivers — معیارهای تصمیم

recall، precision، latency، embedding version، tenant ACL و هزینه index.

## 3. Decision — چرا این انتخاب؟

Vector Search را برای similarity معنایی با embedding نسخه‌دار ارزیابی کنید. Hybrid با lexical search و فیلترهای سخت برای کنترل relevance و eligibility مناسب است. vector index مدل مشتق است.

## 4. Consequences — مزایا و معایب

### مزایا

- بازیابی موارد معنایی مشابه
- ترکیب با lexical برای queryهای exact و semantic

### معایب و هزینه‌ها

- هزینه embedding و reindex مدل
- تقریبی بودن ANN و خطر stale ACL/فیلتر

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Full-text lexical | قابل توضیح و مناسب عبارت دقیق | ممکن است synonym معنایی را نگیرد |
| Exact brute-force similarity | recall مرجع و کنترل کیفیت | هزینه محاسبه برای مجموعه بزرگ |

## 6. Implementation — نحوه اجرا و کنترل ریسک

dataset ارزیابی و recall@K، p95 و cost مشخص شوند. نسخه embedding و canonical text pin، tenant filter و eligibility در final gate بررسی شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| تغییر نسخه embedding و revoke سند در index stale | query با فضای برداری همان version و فیلتر مجاز اجرا شود. سند غیرمجاز بازگردانده نشود و recall با baseline مقایسه شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر queryها شناسه/کلیدواژه دقیق هستند یا quality gain کم است، lexical کافی است. تغییر مدل نیازمند reindex نسخه‌دار دارد.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 09 — Versioned Search Projection and Blue-Green Reindexing](../../c4/examples/09-search-index/ADR.md)
- [C4 33 — Two-stage retrieval and eligibility-aware ranking](../../c4/examples/33-personalized-recommendation-platform/ADR.md)
- [C4 56 — Reproducible training runs with independent evaluation gate](../../c4/examples/56-ml-training-evaluation/ADR.md)
- [System Design 25 — Version-guarded indexing and controlled alias swaps](../../system-design/25-enterprise-search-ADR.md)
- [System Design 48 — Immutable model artifacts and readiness-gated canaries](../../system-design/48-machine-learning-inference-platform-ADR.md)

## تصمیم‌های مرتبط

[018 — OpenSearch / Elasticsearch](018-search-engine.md) · [020 — Graph Database](020-graph-database.md) · [058 — OLTP vs OLAP / Data Warehouse](058-olap-warehouse.md) · [084 — Encryption, Sensitive Data and Audit](084-data-encryption-and-privacy.md) · [098 — ML Serving and MLOps](098-model-serving-and-mlops.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
