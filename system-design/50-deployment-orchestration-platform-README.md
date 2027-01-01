<div dir="rtl">

# 50 Deployment Orchestration Platform

[ADR-0001 — سند تصمیم معماری](50-deployment-orchestration-platform-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**پلتفرم هماهنگ‌سازی استقرار نرم‌افزار — تمرکز: Release Safety، progressive delivery و عملیات تیمی**

**صورت مسئله:** چند تیم محصول نسخه‌های Artifact خود را منتشر می‌کنند. سامانه CI/CD باید rollout را طبق محیط و سیاست سازمان، canary یا blue/green، تأیید دستی و rollback مدیریت کند. وضعیت استقرار و شواهد هر Release باید قابل ردیابی باشد.

**Functional Requirements**

- ثبت Artifact immutable، pipeline و محیط مقصد.
- اجرای مراحل build/test/deploy و تأیید موردنیاز.
- کارکرد canary با بررسی SLO و توقف یا rollback.
- ثبت رخدادها، گزارش deployment و دسترسی مبتنی بر نقش.

**Non-Functional Requirements / SLO**

- Availability هدف 99.9% Control Plane.
- p95 دریافت وضعیت استقرار زیر 300ms؛ استقرار واقعی بر اساس سرویس و مرحله اندازه‌گیری می‌شود.
- عدم اجرای هم‌زمان rollout ناسازگار روی یک محیط و بازیابی workflow پس از crash.

**Traffic & Capacity — Read/Write Ratio**

- R = استعلام pipeline/status/metrics؛ W = ایجاد release، ثبت مرحله و نتیجه اجرا. نسبت میانگین Read:Write برابر `25:2` و در پیک `8:1` است.
- RPS میانگین: `1,000 Read + 80 Write`. RPS پیک: `8,000 Read + 1,000 Write = 9,000` عملیات در ثانیه.
- با فرض 80 رخداد یا رکورد پایدار در ثانیه و 1,600 B داده منطقی برای هر مورد، حجم روزانه `80 × 86,400 × 1,600 ≈ 11.059 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 2,000 B خروجی Read و 900 B ورودی Write، حدود `8,000 × 2,000 + 1,000 × 900 = 16.9 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 180 روز متادیتای استقرار؛ logهای ساخت و Artifact در مخزن جدا. ویژگی بار: چند Release هم‌زمان برای یک محیط و موج استقرار پس از commitهای متعدد.

**API & Data Model**

- API نمونه: `POST /deployments`، `POST /deployments/{id}/approvals`، `GET /deployments/{id}/status`.
- داده‌ها: `Artifact(id, digest, version, provenance)`، `Deployment(id, service_id, environment, state, artifact_id)`، `DeploymentStep(deployment_id, sequence, status, attempt)`، `Approval(deployment_id, actor_id, decision)`، `EnvironmentLock(service_id, environment, fencing_token)`.

**Proposed Architecture**

Control Plane درخواست را در DB ثبت می‌کند و Workflow Worker مراحل را به‌صورت پایدار claim می‌کند. محیط هر سرویس با lease/fencing قفل می‌شود. Deployment Adapter وضعیت cluster/target را با state مورد انتظار تطبیق می‌دهد. rollout canary از معیار SLO و gate عبور کرده، سپس وزن ترافیک افزایش می‌یابد. Artifact بر اساس digest ثابت deploy می‌شود.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: در crash پس از دستور deploy، Worker وضعیت واقعی مقصد را بررسی و ادامه یا reconcile می‌کند، نه اینکه فرمان مخرب را کورکورانه تکرار کند. rollback باید سازگاری migration دیتابیس و نسخه قبلی را در نظر بگیرد.
- امنیت: مجوز استقرار محیط، تأیید مستقل برای محیط حساس، secrets کوتاه‌عمر، امضا/اعتبار artifact و audit.
- پایش و اعتبارسنجی: lead time، change failure rate، زمان بازیابی، deploymentهای متوقف و SLO canary؛ تست قطع Control Plane و rollback با migration.

**Technical Team Lead Follow-up:** اگر migration دیتابیس schema را تغییر دهد، آیا rollback نسخه برنامه کافی است؟

پاسخ پیشنهادی: خیر؛ از migration سازگار با نسخه‌های قبل و بعد، expand/contract و برنامه rollback/forward fix استفاده می‌شود. تصمیم بر اساس وضعیت داده و SLO گرفته می‌شود.

[بازگشت به فهرست](README.md)

</div>
