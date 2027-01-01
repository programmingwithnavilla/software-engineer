<div dir="rtl">

# ADR-074 — Rolling, Blue-Green and Canary Deployment

**انتخاب Rolling، Blue-Green یا Canary**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

نسخه جدید ممکن است latency و خطای کاربران را افزایش دهد و rollback باید سریع و قابل کنترل باشد.

## 2. Decision Drivers — معیارهای تصمیم

بودجه اختلال، ظرفیت موازی، rollout blast radius، migration compatibility و traffic telemetry.

## 3. Decision — چرا این انتخاب؟

Rolling برای تغییرات سازگار و ظرفیت کافی، Blue-Green برای switch سریع بین محیط‌ها، Canary برای ارزیابی نسخه با سهم محدود ترافیک انتخاب شود. داده و schema مشترک باید سازگار بمانند.

### مثال تحلیلی

مثال فرضی: ابتدا ۱٪ ترافیک به canary هدایت شود. افزایش سهم بعدی به کافی‌بودن تعداد نمونه، زمان مشاهده و برابری SLI latency/error وابسته باشد. وزن یک برنامه تغییر یافته جایگزین approval تغییر destructive DB نمی‌شود.

## 4. Consequences — مزایا و معایب

### مزایا

- Canary ریسک را محدود می‌کند
- Blue-Green rollback ترافیک سریع و محیط مستقل دارد

### معایب و هزینه‌ها

- ظرفیت اضافی و route complexity
- بازگشت برنامه در صورت تغییر داده ناسازگار به‌تنهایی کافی نیست

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Recreate Deployment | عملیات ساده و هزینه موازی کمتر | downtime و دامنه خرابی بالا |
| Rolling Update ساده | افزایش تدریجی replica | همزیستی نسخه‌ها و rollback بر اساس state لازم |

## 6. Implementation — نحوه اجرا و کنترل ریسک

SLO gate، sample کافی، max surge/unavailable، readiness و route revision تعریف شوند. اثر DB destructive باید پیش از rollback برنامه بررسی شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| ۵٪ canary با نرخ خطای بالا همراه درخواست‌های نسخه قدیم | گسترش متوقف و وزن به نسخه سالم برگردد. داده committed حفظ و metric recovery ثبت شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تفاوت نسخه DB مانع rollback است، ابتدا expand-contract یا plan جبرانی را پیاده کنید. [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/).

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 03 — Local Flag Evaluation with Versioned Snapshots](../../c4/examples/03-feature-flags/ADR.md)
- [C4 50 — Versioned control-plane snapshots with autonomous proxies](../../c4/examples/50-service-mesh-control-plane/ADR.md)
- [C4 53 — Digest-bound offline assessment with fresh admission checks](../../c4/examples/53-supply-chain-attestation/ADR.md)
- [C4 56 — Reproducible training runs with independent evaluation gate](../../c4/examples/56-ml-training-evaluation/ADR.md)
- [C4 76 — توقف خودکار هر موج بر اساس سلامت مدل و بازگشت محلی](../../c4/examples/76-device-ota/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [070 — Observability, SLI/SLO and Tracing](070-observability-sli-slo-tracing.md) · [072 — Kubernetes vs Simpler Orchestration](072-kubernetes-or-alternatives.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [075 — Feature Flags and Progressive Delivery](075-feature-flags.md) · [076 — Expand-Contract Database Migration](076-database-schema-migration.md) · [098 — ML Serving and MLOps](098-model-serving-and-mlops.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
