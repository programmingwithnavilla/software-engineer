<div dir="rtl">

# ADR-094 — Python / FastAPI / Django

**انتخاب Python برای Backend و Data**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تیم داده و ML در Python ابزار آماده دارد و می‌خواهد API، پردازش batch یا inference را در stack مشترک بسازد.

## 2. Decision Drivers — معیارهای تصمیم

ecosystem داده، سرعت توسعه، concurrency، CPU/GPU و هزینه اجرا.

## 3. Decision — چرا این انتخاب؟

Python برای data/ML، automation و APIهای مناسب وقتی تیم متخصص است ارزیابی شود. برای API I/O مسیر async یا workerهای چندپردازشی طبق مدل برنامه و برای محاسبه سنگین کتابخانه native یا job جدا به کار رود.

## 4. Consequences — مزایا و معایب

### مزایا

- اکوسیستم علمی و ML قوی
- زمان توسعه کم برای ابزار و workflow داده

### معایب و هزینه‌ها

- کار CPU-bound پایتون خالص ممکن است ظرفیت محدود داشته باشد
- مدیریت worker، typing و dependency environment ضروری

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Java/.NET | type system و runtime سازمانی | تبدیل ecosystem مدل و ابزار داده هزینه دارد |
| Go/Rust برای data plane | کنترل بیشتر مشخصات اجرا | هزینه توسعه و integration کتابخانه ML |

## 6. Implementation — نحوه اجرا و کنترل ریسک

نسخه Python و package lock، schema validation، concurrency worker و queue برای مدل سنگین تعریف شوند. پروفایل واقعی CPU، حافظه و end-to-end latency اجرا شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| API inference با مدل cold و چند request هم‌زمان | warm-up و queue limits کنترل شود، p95 و cost/prediction در نمونه بار هدف اندازه‌گیری گردد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر latency/throughput در مدل داده یا API هدف محقق نشود، separation کنترل و data plane یا native optimization بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 28 — Page-scoped OCR with verified aggregation](../../c4/examples/28-document-ingestion-and-ocr/ADR.md)
- [C4 56 — Reproducible training runs with independent evaluation gate](../../c4/examples/56-ml-training-evaluation/ADR.md)
- [C4 71 — ذخیرهٔ خروجی میانی و انتخاب یک برنده برای هر پارتیشن](../../c4/examples/71-distributed-sql/ADR.md)
- [C4 74 — بازمحاسبهٔ سهم کاربر و انتشار گزارش نسخه‌دار](../../c4/examples/74-experiment-attribution/ADR.md)
- [System Design 48 — Immutable model artifacts and readiness-gated canaries](../../system-design/48-machine-learning-inference-platform-ADR.md)

## تصمیم‌های مرتبط

[010 — Serverless / FaaS](010-serverless.md) · [047 — RabbitMQ / Work Queue](047-rabbitmq.md) · [055 — Batch vs Stream Processing](055-batch-vs-stream-processing.md) · [058 — OLTP vs OLAP / Data Warehouse](058-olap-warehouse.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [093 — Node.js / TypeScript](093-nodejs-typescript.md) · [095 — Go / Golang Services](095-go-services.md) · [098 — ML Serving and MLOps](098-model-serving-and-mlops.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
