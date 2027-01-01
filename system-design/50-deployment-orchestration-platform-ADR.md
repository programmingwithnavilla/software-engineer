<div dir="rtl">

# ADR-0001 — Durable deployment workflow and fenced progressive rollout

**50 — Deployment Orchestration Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Release Engineering و SRE (نقش پیشنهادی)
- **Scope** — workflow مرحله‌ای پایدار با fencing محیط و artifact digest و SLO gate
- **Related design** — [صورت مسئله و پاسخ معماری](50-deployment-orchestration-platform-README.md)

## 1. Context — زمینه و مسئله

چند تیم محصول نسخه‌های Artifact خود را منتشر می‌کنند. سامانه CI/CD باید rollout را طبق محیط و سیاست سازمان، canary یا blue/green، تأیید دستی و rollback مدیریت کند. وضعیت استقرار و شواهد هر Release باید قابل ردیابی باشد.

**دامنهٔ تصمیم** — workflow مرحله‌ای پایدار با fencing محیط و artifact digest و SLO gate

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.9% Control Plane.
- p95 دریافت وضعیت استقرار زیر 300ms؛ استقرار واقعی بر اساس سرویس و مرحله اندازه‌گیری می‌شود.
- عدم اجرای هم‌زمان rollout ناسازگار روی یک محیط و بازیابی workflow پس از crash.

**فرض ظرفیت**

- R = استعلام pipeline/status/metrics؛ W = ایجاد release، ثبت مرحله و نتیجه اجرا. نسبت میانگین Read:Write برابر `25:2` و در پیک `8:1` است.
- RPS میانگین: `1,000 Read + 80 Write`. RPS پیک: `8,000 Read + 1,000 Write = 9,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «crash پس از تغییر وزن و قبل از ثبت مرحله و release هم‌زمان» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| script دستی برای هر release | انعطاف | crash و اجراهای هم‌زمان وضعیت را مبهم می‌کنند | بررسی و کنار گذاشته شد |
| deploy سراسری بدون gate | سریع | خرابی تمام محیط را درگیر می‌کند | بررسی و کنار گذاشته شد |
| workflow مرحله‌ای پایدار با fencing محیط و artifact digest و SLO gate | rollout قابل توقف و audit | نیاز به سازگاری نسخه و هزینه ظرفیت canary | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**workflow مرحله‌ای پایدار با fencing محیط و artifact digest و SLO gate**

Control Plane درخواست را در DB ثبت می‌کند و Workflow Worker مراحل را به‌صورت پایدار claim می‌کند. محیط هر سرویس با lease/fencing قفل می‌شود. Deployment Adapter وضعیت cluster/target را با state مورد انتظار تطبیق می‌دهد. rollout canary از معیار SLO و gate عبور کرده، سپس وزن ترافیک افزایش می‌یابد. Artifact بر اساس digest ثابت deploy می‌شود.

**قرارداد API و مدل داده**

- API نمونه: `POST /deployments`، `POST /deployments/{id}/approvals`، `GET /deployments/{id}/status`.
- داده‌ها: `Artifact(id, digest, version, provenance)`، `Deployment(id, service_id, environment, state, artifact_id)`، `DeploymentStep(deployment_id, sequence, status, attempt)`، `Approval(deployment_id, actor_id, decision)`، `EnvironmentLock(service_id, environment, fencing_token)`.

**شرط صحت و مرز پذیرش**

reconcile وضعیت cluster از اثر مضاعف جلوگیری کند و تنها مالک معتبر بنویسد.

**قرارداد اجرایی و مرز سازگاری**

هر step deploy باید artifact digest، target، desired state و fencing generation را pin کند. اثرهای بیرونی پس از crash با read-back قرارداد cluster reconcile شوند. rollback ترافیک به نسخه قبلی بدون صحت سازگاری DB مجاز نیست.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — rollout قابل توقف و audit.
- **هزینه و ریسک پذیرفته‌شده** — نیاز به سازگاری نسخه و هزینه ظرفیت canary.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: در crash پس از دستور deploy، Worker وضعیت واقعی مقصد را بررسی و ادامه یا reconcile می‌کند، نه اینکه فرمان مخرب را کورکورانه تکرار کند. rollback باید سازگاری migration دیتابیس و نسخه قبلی را در نظر بگیرد.
- امنیت: مجوز استقرار محیط، تأیید مستقل برای محیط حساس، secrets کوتاه‌عمر، امضا/اعتبار artifact و audit.
- پایش و اعتبارسنجی: lead time، change failure rate، زمان بازیابی، deploymentهای متوقف و SLO canary؛ تست قطع Control Plane و rollback با migration.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| crash پس از تغییر وزن و قبل از ثبت مرحله و release هم‌زمان | reconcile وضعیت cluster از اثر مضاعف جلوگیری کند و تنها مالک معتبر بنویسد |
| پس از expand schema و تغییر وزن ترافیک، controller بمیرد و rollback قدیمی درخواست شود | تنها epoch جاری اجازه تغییر دهد. rollback نسخه برنامه سازگار اجرا یا در صورت migration غیرقابل برگشت، برنامه جبرانی لازم شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.9% Control Plane. p95 دریافت وضعیت استقرار زیر 300ms؛ استقرار واقعی بر اساس سرویس و مرحله اندازه‌گیری می‌شود. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

در محیط آزمایشی migration expand-contract و canary را با crash در هر gate اجرا کنید. سپس یک سرویس کم‌ریسک بعد از SLO gate و تأیید سازگاری منتقل شود.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

وزن ترافیک را با مالک fenced به Artifact سالم برگردانید. برای migration ناسازگار از طرح جبرانی استفاده کنید.

## 8. Review Trigger — شرایط بازنگری

گیت‌های خطای مکرر یا rollback ناموفق. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](50-deployment-orchestration-platform-README.md)

</div>
