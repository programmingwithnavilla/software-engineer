<div dir="rtl">

# ADR-071 — Containers vs Virtual Machines

**Container یا VM**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

اپلیکیشن در محیط توسعه و staging رفتار متفاوت دارد و نصب dependency روی سرورها زمان‌بر است.

## 2. Decision Drivers — معیارهای تصمیم

سطح ایزولاسیون، portability، performance، state، عملیات میزبان و sandbox.

## 3. Decision — چرا این انتخاب؟

Container برای بسته‌بندی process با runtime/dependency ثابت و deploy سریع مناسب است. VM برای isolation سطح میزبان/OS یا workload خاص که kernel جدا می‌خواهد مناسب‌تر است. این دو می‌توانند هم‌زمان استفاده شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- Container image تکرارپذیر و سبک‌تر در سناریوی مناسب
- VM مرز سیستم‌عامل مستقل و انعطاف کنترل محیط

### معایب و هزینه‌ها

- Container isolation به kernel مشترک و configuration متکی است
- VM مصرف منابع و مدیریت OS بیشتری می‌طلبد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| اجرای native process | کمترین abstraction | drift dependency و deploy دستی |
| FaaS | مدیریت compute کمتر | محدودیت runtime و زمان اجرا |

## 6. Implementation — نحوه اجرا و کنترل ریسک

image digest ثابت، حد CPU/RAM، health، user غیرprivileged و storage durable خارج از container را تعریف کنید. VM image و patch cycle نیز نسخه‌دار باشند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| recreate container/node و اجرای image یکسان در دو محیط | برنامه بدون dependency دستی بالا بیاید، داده پایدار باقی بماند و فرق کارایی/ایزولاسیون با VM سنجیده شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر workload نیازمند kernel مستقل، driver خاص یا isolation بالاتر است، VM یا sandbox اختصاصی ارزیابی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 44 — Hermetic action execution with content-addressed result reuse](../../c4/examples/44-remote-build-execution/ADR.md)
- [C4 50 — Versioned control-plane snapshots with autonomous proxies](../../c4/examples/50-service-mesh-control-plane/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[010 — Serverless / FaaS](010-serverless.md) · [072 — Kubernetes vs Simpler Orchestration](072-kubernetes-or-alternatives.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md) · [099 — Managed Service vs Self-Hosted](099-managed-vs-self-hosted.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
