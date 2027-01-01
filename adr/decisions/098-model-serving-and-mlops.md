<div dir="rtl">

# ADR-098 — ML Serving and MLOps

**انتخاب سرویس‌دهی مدل و MLOps**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

مدل‌های ML با نسخه و quality متفاوت منتشر می‌شوند و load ناگهانی یا cold start باعث افزایش latency و rollback دشوار است.

## 2. Decision Drivers — معیارهای تصمیم

model digest، freshness feature، CPU/GPU cost، quality gate و inference SLO.

## 3. Decision — چرا این انتخاب؟

Model Registry نسخه‌دار و pool serving با readiness/warm-up و rollout وزن‌دار انتخاب شود. model، schema و feature version در هر prediction قابل ردیابی باشند.

## 4. Consequences — مزایا و معایب

### مزایا

- ردیابی نسخه prediction و rollback مدل
- مقایسه کیفیت و کنترل ظرفیت GPU/CPU

### معایب و هزینه‌ها

- هزینه pool دو نسخه و فراداده پیش‌بینی
- data drift و policy پایش کیفیت نیاز به نمونه معتبر دارد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| مدل embedded در برنامه | استقرار ساده و هزینه کم در مدل کوچک | تغییر مدل وابسته به deploy کل برنامه |
| Batch inference | هزینه کارآمد برای پیش‌بینی غیرهم‌زمان | پاسخ realtime محدود |

## 6. Implementation — نحوه اجرا و کنترل ریسک

artifact immutable، validation schema، feature freshness، warm pool و gate quality/latency تعریف شوند. داده حساس prediction log نشود مگر قرارداد مجاز.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| مدل canary با digest ناسازگار یا افت latency منتشر شود | readiness یا quality gate flow را رد و وزن به pool سالم در بودجه rollback برگردد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

با رشد drift، هزینه GPU یا نیاز مدل‌های پرتعداد، batch/caching/serving topology را با benchmark بازنگری کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 33 — Two-stage retrieval and eligibility-aware ranking](../../c4/examples/33-personalized-recommendation-platform/ADR.md)
- [C4 56 — Reproducible training runs with independent evaluation gate](../../c4/examples/56-ml-training-evaluation/ADR.md)
- [C4 80 — اکثریت کور با کنترل نمونه‌ای و داوری مستقل](../../c4/examples/80-annotation-consensus/ADR.md)
- [System Design 48 — Immutable model artifacts and readiness-gated canaries](../../system-design/48-machine-learning-inference-platform-ADR.md)

## تصمیم‌های مرتبط

[055 — Batch vs Stream Processing](055-batch-vs-stream-processing.md) · [058 — OLTP vs OLAP / Data Warehouse](058-olap-warehouse.md) · [059 — Vector Search and Hybrid Retrieval](059-vector-search.md) · [070 — Observability, SLI/SLO and Tracing](070-observability-sli-slo-tracing.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md) · [094 — Python / FastAPI / Django](094-python-backend-data.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
