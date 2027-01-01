<div dir="rtl">

# ADR-086 — Service Ownership and Team Topology

**مالکیت سرویس و مرز تیم‌ها**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

هر تغییر ساده نیازمند هماهنگی چند تیم و incident فاقد مسئول مشخص است. ساختار تیم با مرز داده و انتشار هم‌راستا نیست.

## 2. Decision Drivers — معیارهای تصمیم

cognitive load، ownership، cadence انتشار، On-call و dependency.

## 3. Decision — چرا این انتخاب؟

برای هر قابلیت مشترک، owner مشخص و contract پایدار تعیین و تیم مالک مسئول چرخه توسعه، SLO و incident باشد. مرز سرویس‌ها مطابق دامنه و نیاز واقعی استقلال انتخاب شوند.

## 4. Consequences — مزایا و معایب

### مزایا

- کاهش زمان تحویل با تصمیم‌گیری مستقل
- مسئولیت روشن و incident response قابل پیگیری

### معایب و هزینه‌ها

- وابستگی تیم‌ها در cross-domain همچنان باقی است
- تکرار ابزار و بار on-call ممکن است افزایش یابد

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| تیم‌های لایه‌ای Frontend/Backend/DB | تخصص عمیق | تحویل هر قابلیت handoffهای زیاد دارد |
| تیم واحد محصول | هماهنگی ساده در اندازه کوچک | با رشد دامنه و cadence ممکن است گلوگاه ایجاد کند |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Service Catalog، ADR owner، SLO/runbook، قراردادها و escalation را ثبت کنید. تغییرات cross-team با versioned contracts و مسئول مشخص مدیریت شوند.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| درخواست تغییر یک قابلیت و incident وابستگی بین تیمی | owner و مسیر escalation مشخص باشد، هماهنگی انتشار غیرضروری کاهش و lead time سنجیده شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر اکثر changeها مشترک یا on-call غیرقابل پشتیبانی است، ownership یا مرز سرویس‌ها را دوباره تنظیم کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [C4 36 — Durable incident deduplication and escalation](../../c4/examples/36-incident-management-platform/ADR.md)
- [C4 20 — Saga-based Multi-warehouse Reservations](../../c4/examples/20-warehouse-reservation/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[002 — Modular Monolith](002-modular-monolith.md) · [003 — Microservices Architecture](003-microservices.md) · [004 — DDD and Bounded Context](004-domain-driven-design.md) · [021 — Database per Service](021-database-per-service.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
