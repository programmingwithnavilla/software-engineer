<div dir="rtl">

# ADR-100 — Build vs Buy and Technology Selection

**انتخاب ساخت داخلی یا خرید راهکار**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مهندسی نرم‌افزار و انتخاب فناوری
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

یک قابلیت عمومی مانند هویت، workflow یا payment integration نیاز فوری دارد اما تیم زمان محدود و الزامات خاص دارد.

## 2. Decision Drivers — معیارهای تصمیم

تناسب قابلیت، تمایز کسب‌وکار، TCO، build/maintenance، vendor lock-in، کیفیت و data ownership.

## 3. Decision — چرا این انتخاب؟

برای قابلیت commodity ابتدا راهکار موجود/managed را با نیاز واقعی و خروجی PoC ارزیابی کنید. ساخت داخلی زمانی توجیه دارد که نیاز متمایز، کنترل، هزینه یا محدودیت integration ارزش آن را اثبات کند.

### مثال تحلیلی

مثال فرضی: برای یک سیستم Workflow، امتیاز Build و Buy بر معیارهای تناسب دامنه، خروج داده، latency، پشتیبانی و TCO سه‌ساله تعیین شود. نیاز حیاتی که برآورده نشده یک gate رد است حتی اگر جمع امتیاز بالا باشد.

## 4. Consequences — مزایا و معایب

### مزایا

- خرید می‌تواند time-to-market را کاهش دهد
- ساخت داخلی کنترل رفتار و سفارشی‌سازی را افزایش می‌دهد

### معایب و هزینه‌ها

- خرید هزینه قرارداد، محدودیت vendor و خروج
- ساخت هزینه مالکیت، امنیت، عملیات و توسعه بلندمدت

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Open-source + Customize | دسترسی به کد و انعطاف بیشتر | نگهداری fork و patch ریسک دارد |
| Hybrid / Adapter | استفاده از core آماده با منطق اختصاصی روی مرز | هزینه هماهنگی قرارداد و دو مالکیت |

## 6. Implementation — نحوه اجرا و کنترل ریسک

معیارها را وزن‌دار کنید، PoC با سناریوی واقعی و failure test اجرا نمایید. هزینه ۳ سال، مهاجرت خروج، قابلیت export و مسئول on-call را اندازه بگیرید.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| شکست قابلیت اصلی، خروجی داده و تغییر vendor/نسخه در PoC | راهکار با حداقل نیاز، معیارهای correctness/SLO و exit plan اثبات‌شده و هزینه کل ثبت‌شده انتخاب شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

با تغییر حجم، الزامات یا هزینه مجوز/عملیات، ارزیابی وزن‌دار را دوباره اجرا کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 15 — Durable Loan Workflow with Versioned Decisions](../../c4/examples/15-loan-origination/ADR.md)
- [C4 29 — Content-addressed artifacts with guarded garbage collection](../../c4/examples/29-software-artifact-registry/ADR.md)
- [C4 52 — Repository-backed descriptors with derived catalog index](../../c4/examples/52-internal-service-catalog/ADR.md)
- [C4 53 — Digest-bound offline assessment with fresh admission checks](../../c4/examples/53-supply-chain-attestation/ADR.md)
- [C4 92 — Synchronous Fraud Decisions with Versioned Rules and Outbox](../../c4/examples/92-bank-fraud-detection/ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)

## تصمیم‌های مرتبط

[003 — Microservices Architecture](003-microservices.md) · [012 — Oracle Database](012-oracle-database.md) · [046 — Apache Kafka / Partitioned Log](046-kafka.md) · [073 — CI/CD Pipeline and Artifact Promotion](073-ci-cd-pipeline.md) · [078 — Supply Chain Security and Dependency Management](078-software-supply-chain.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md) · [086 — Service Ownership and Team Topology](086-team-ownership-service-boundaries.md) · [099 — Managed Service vs Self-Hosted](099-managed-vs-self-hosted.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
