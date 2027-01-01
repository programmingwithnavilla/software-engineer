<div dir="rtl">

# ADR-073 — CI/CD Pipeline and Artifact Promotion

**CI/CD و ارتقای Artifact**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — زیرساخت، استقرار و CI/CD
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

Build دستی و deploy وابسته به فرد باعث تفاوت محیط‌ها، خطای release و عدم قابلیت بازگشت شده است.

## 2. Decision Drivers — معیارهای تصمیم

تکرارپذیری، lead time، evidence تست، security و rollback.

## 3. Decision — چرا این انتخاب؟

CI/CD با build یکسان و artifact immutable بر digest انتخاب شود. همان artifact پس از آزمون و gate مجاز میان محیط‌ها ارتقا یابد. Build متفاوت در production ممنوع باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- release قابل تکرار و audit
- کاهش کار دستی و زمان تحویل

### معایب و هزینه‌ها

- هزینه نگه‌داری pipeline و زیرساخت تست
- pipeline compromise می‌تواند اثر گسترده داشته باشد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Deploy دستی با checklist | ساده برای تغییر کم | خطای انسانی و trace ضعیف |
| Continuous Delivery با approval | کنترل تدریجی برای سرویس حساس | زمان بیشتر تا انتشار |

## 6. Implementation — نحوه اجرا و کنترل ریسک

تست خودکار، اسکن dependency، digest، approval مبتنی بر خطر، policy secrets و rollback artifact قبلی در pipeline تعریف شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| ارتقای artifact از staging به prod و شکست gate یا test | digest یکسان، publication هنگام failure متوقف و نسخه قبلی سالم قابل فعال‌سازی باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر pipeline طولانی یا flaky شود، تقسیم مراحل و تست‌های پرهزینه یا بهینه‌سازی cache build بررسی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 44 — Hermetic action execution with content-addressed result reuse](../../c4/examples/44-remote-build-execution/ADR.md)
- [C4 53 — Digest-bound offline assessment with fresh admission checks](../../c4/examples/53-supply-chain-attestation/ADR.md)
- [C4 56 — Reproducible training runs with independent evaluation gate](../../c4/examples/56-ml-training-evaluation/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[071 — Containers vs Virtual Machines](071-containers-vs-vms.md) · [072 — Kubernetes vs Simpler Orchestration](072-kubernetes-or-alternatives.md) · [074 — Rolling, Blue-Green and Canary Deployment](074-deployment-strategies.md) · [075 — Feature Flags and Progressive Delivery](075-feature-flags.md) · [076 — Expand-Contract Database Migration](076-database-schema-migration.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
