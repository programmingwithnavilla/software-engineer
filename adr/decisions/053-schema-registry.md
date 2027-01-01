<div dir="rtl">

# ADR-053 — Schema Registry and Compatibility

**Schema Registry و تکامل قرارداد رویداد**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — API، Integration و پیام‌رسانی
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند تولیدکننده و مصرف‌کننده event schema را مستقل تغییر می‌دهند و deploy جدید موجب شکست decode می‌شود.

## 2. Decision Drivers — معیارهای تصمیم

compatibility mode، history replay، contract ownership و rollout مستقل.

## 3. Decision — چرا این انتخاب؟

Schema Registry برای schema immutable و versioned ID با gate سازگاری انتخاب شود. subject، compatibility mode و semantics نسخه در CI/ثبت schema کنترل گردد.

## 4. Consequences — مزایا و معایب

### مزایا

- جلوگیری از تغییر ناسازگار پیش از انتشار
- decode رخداد قدیمی و audit قرارداد

### معایب و هزینه‌ها

- وابستگی به registry و cache schema
- تغییر معنای field صرفاً با schema validation کشف نمی‌شود

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Schema فایل در Git | سادگی و version control | توزیع و enforce runtime قرارداد به عهده تیم‌ها |
| قرارداد JSON انعطاف‌پذیر | پیاده‌سازی اولیه سریع | breaking semantic و validation دیرهنگام |

## 6. Implementation — نحوه اجرا و کنترل ریسک

ID ثابت schema، compatibility در برابر history موردنیاز، consumer-first migration و cache ID طراحی شوند. schema id قدیمی overwrite نشود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| تغییر نوع field و replay event نسخه اول بعد از انتشار نسخه جدید | تغییر ناسازگار طبق policy رد و schema قدیمی برای decode در retention موردنیاز در دسترس باشد. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

اگر compatibility syntactic برقرار ولی معنی event عوض شده، version جدید business contract و هماهنگی producer/consumer لازم است.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 10 — Replayable CDC with Versioned Schema](../../c4/examples/10-cdc-pipeline/ADR.md)
- [C4 42 — Immutable IDs with transactional compatibility gate](../../c4/examples/42-schema-registry/ADR.md)
- [C4 37 — Checkpointed stream state and idempotent sink](../../c4/examples/37-stream-processing-platform/ADR.md)
- [System Design 30 — Source-offset CDC with versioned sink writes](../../system-design/30-cdc-data-pipeline-ADR.md)

## تصمیم‌های مرتبط

[046 — Apache Kafka / Partitioned Log](046-kafka.md) · [049 — Transactional Outbox / Inbox](049-transactional-outbox-inbox.md) · [054 — API Versioning and Contract Evolution](054-api-versioning-contract-evolution.md) · [056 — Change Data Capture (CDC)](056-change-data-capture.md) · [085 — Testing Strategy and Contract Tests](085-testing-strategy.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
