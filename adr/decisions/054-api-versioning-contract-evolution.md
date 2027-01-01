<div dir="rtl">

# ADR-054 — API Versioning and Contract Evolution

**نسخه‌بندی API و سازگاری قرارداد**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

تغییر response یا مسیر API در حالی که کلاینت قدیمی هنوز فعال است باعث خرابی production می‌شود.

## 2. Decision Drivers — معیارهای تصمیم

سازگاری backward/forward، consumer rollout، telemetry usage و deprecation.

## 3. Decision — چرا این انتخاب؟

تغییر افزایشی سازگار در نسخه فعلی اعمال شود. تغییر breaking با vNext و دوره همزیستی/مهاجرت consumer انتخاب شود. versioning تنها تغییر syntax نیست و معنای فیلد نیز contract است.

## 4. Consequences — مزایا و معایب

### مزایا

- انتشار مستقل و کاهش شکست کلاینت
- امکان rollback نسخه‌ای

### معایب و هزینه‌ها

- هزینه نگه‌داری چند نسخه و mapping
- deprecation و سنجش usage نیازمند مالک است

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Big Bang API Change | پیاده‌سازی ساده با حذف مسیر قبلی | توقف client قدیمی و ریسک cutover |
| Adapter/Facade compatibility | پنهان‌سازی تغییر داخلی | هزینه نگه‌داری translation و constraints |

## 6. Implementation — نحوه اجرا و کنترل ریسک

Contract tests برای clientهای موجود و telemetry نسخه API بسازید. حذف field یا تغییر semantics پس از مهاجرت و policy deprecation انجام شود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| client قدیمی و جدید بعد از تغییر field و rollback هم‌زمان فراخوانی کنند | هر دو طبق contract معتبر پاسخ گیرند و breaking change ناخواسته در CI یا gate رد شود. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر تعداد نسخه‌ها رشد می‌کند، سیاست lifetimes و هزینه مالکیت APIها را بازنگری کنید.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 30 — Atomic configuration generations with watch recovery](../../c4/examples/30-distributed-config-service/ADR.md)
- [C4 42 — Immutable IDs with transactional compatibility gate](../../c4/examples/42-schema-registry/ADR.md)
- [C4 35 — Fenced expand-contract schema migration](../../c4/examples/35-database-schema-migration-platform/ADR.md)
- [System Design 25 — Version-guarded indexing and controlled alias swaps](../../system-design/25-enterprise-search-ADR.md)
- [System Design 50 — Durable deployment workflow and fenced progressive rollout](../../system-design/50-deployment-orchestration-platform-ADR.md)
- [C4 73 — ادغام در سطح فیلد با نسخهٔ مبنا و صف حل تعارض](../../c4/examples/73-offline-field-sync/ADR.md)

## تصمیم‌های مرتبط

[041 — REST / HTTP APIs](041-rest-api.md) · [042 — gRPC / Protocol Buffers](042-grpc.md) · [043 — GraphQL](043-graphql.md) · [053 — Schema Registry and Compatibility](053-schema-registry.md) · [076 — Expand-Contract Database Migration](076-database-schema-migration.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
