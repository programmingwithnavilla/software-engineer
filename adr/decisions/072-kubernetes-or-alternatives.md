<div dir="rtl">

# ADR-072 — Kubernetes vs Simpler Orchestration

**انتخاب Kubernetes**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تعداد سرویس‌ها، نسخه‌ها و replicaها رشد کرده و deploy، health، scaling و discovery دستی قابل اتکا نیست.

## 2. Decision Drivers — معیارهای تصمیم

تعداد workload، نیاز orchestration، مهارت SRE، state، security و هزینه control plane.

## 3. Decision — چرا این انتخاب؟

Kubernetes وقتی نیاز به مدیریت چند workload کانتینری، rollout، healing و scheduling استاندارد و تیم عملیاتی کافی وجود دارد ارزیابی شود. برای چند سرویس کوچک، managed containers یا VM ساده ممکن است مناسب‌تر باشند.

## 4. Consequences — مزایا و معایب

### مزایا

- مدیریت lifecycle و scaling declarative
- ecosystem workload و discovery

### معایب و هزینه‌ها

- پیچیدگی cluster، networking و عملیات امنیتی
- stateful data و dependency همچنان نیاز به HA و backup دارند

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Managed Container Platform | عملیات کمتر و deploy ساده | کنترل کمتر و وابستگی provider |
| VM + orchestrator سبک | ساده برای سرویس کم | مقیاس و rollout پیچیده‌تر با رشد |

## 6. Implementation — نحوه اجرا و کنترل ریسک

resource requests/limits، readiness/liveness، disruption budget، secrets و rollback version را تعریف کنید. state را با PV یا datastore مناسب و backup مستقل حفاظت کنید. [مستندات Kubernetes Workloads](https://kubernetes.io/docs/concepts/workloads/).

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| حذف Pod حین rollout و کاهش ظرفیت node | workload طبق readiness و بودجه اختلال بازیابی شود و داده durable حفظ گردد. latency و زمان rollback measured باشند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تیم هزینه cluster را توجیه نمی‌کند یا workload محدود است، managed platform سبک‌تر را با POC مقایسه کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 44 — Hermetic action execution with content-addressed result reuse](../../c4/examples/44-remote-build-execution/ADR.md)
- [C4 50 — Versioned control-plane snapshots with autonomous proxies](../../c4/examples/50-service-mesh-control-plane/ADR.md)
- [C4 76 — توقف خودکار هر موج بر اساس سلامت مدل و بازگشت محلی](../../c4/examples/76-device-ota/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[010 — Serverless / FaaS](010-serverless.md) · [061 — Load Balancing and Service Discovery](061-load-balancing.md) · [065 — High Availability and Fenced Failover](065-high-availability-failover.md) · [071 — Containers vs Virtual Machines](071-containers-vs-vms.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md) · [099 — Managed Service vs Self-Hosted](099-managed-vs-self-hosted.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
