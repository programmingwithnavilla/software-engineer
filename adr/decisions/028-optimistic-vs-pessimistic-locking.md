<div dir="rtl">

# ADR-028 — Optimistic vs Pessimistic Locking

**کنترل هم‌زمانی Optimistic و Pessimistic**

- **نوع سند** — راهنمای تصمیم معماری برای سناریوی نمونه (Reference ADR)
- **وضعیت** — Proposed در سناریوی آموزشی
- **حوزه** — مالکیت داده، مقیاس و تراکنش
- **تاریخ تدوین** — 2027-01-01

[بازگشت به منوی تصمیم‌ها](../README.md)

## 1. Context — مشکل چه بوده است؟

چند کاربر هم‌زمان یک رکورد یا ظرفیت آخرین Slot را تغییر می‌دهند و last-write-wins پذیرفتنی نیست.

## 2. Decision Drivers — معیارهای تصمیم

نرخ conflict، مدت تراکنش، نیاز به read-modify-write و هزینه retry.

## 3. Decision — چرا این انتخاب؟

برای رقابت کم از revision/CAS و conflict response استفاده کنید. برای رزرو با رقابت بالا یا invariant چندرکوردی، قفل ردیف با ترتیب مشخص و تراکنش کوتاه را ارزیابی کنید.

## 4. Consequences — مزایا و معایب

### مزایا

- CAS از قفل انتظار طولانی می‌کاهد
- قفل تراکنشی کنترل وضعیت مشترک را ساده می‌کند

### معایب و هزینه‌ها

- CAS در hot key retry storm می‌سازد
- قفل طولانی، deadlock و blocking

## 5. Alternatives — گزینه‌های جایگزین

| گزینه | چرا ممکن است آن را انتخاب کنیم؟ | محدودیت یا Trade-off |
| --- | --- | --- |
| Serializable Transaction | حفظ ترتیب معادل serial با retry | abort و هزینه conflict در بار بالا |
| Single Writer per Key | ترتیب قطعی | ظرفیت هر کلید محدود |

## 6. Implementation — نحوه اجرا و کنترل ریسک

نسخه رکورد در API و where clause معتبر و در صورت قفل، ترتیب lock ثابت باشد. اثر خارجی داخل تراکنش قفل‌دار نگه‌داری نشود.

## 7. Confirmation — آزمون تصمیم و معیار پذیرش

| سناریوی آزمون | نتیجه مورد انتظار |
| --- | --- |
| ۱۰۰ درخواست رقابتی روی ظرفیت ۱ | فقط یک عملیات موفق و سایرین conflict/ظرفیت ناکافی بگیرند. wait time و retry count گزارش شوند. |

با بار و مدل خرابی مورد توافق پروژه، نتایج را قبل از پذیرش ADR مستند کنید. اعداد نمونه صرفاً برای تخمین و طراحی آزمون ارائه شده‌اند.

## 8. Review Trigger — چه زمانی انتخاب را بازنگری کنیم؟

نرخ conflict، deadlock یا wait خارج از SLO نشان می‌دهد مدل claim یا granularity قفل باید بازطراحی شود.

## نمونه‌های عملی مرتبط در پروژه

این تمرین‌ها برای مقایسه و تطبیق تصمیم با صورت مسئله مفیدند.

- [C4 12 — Transactional Ride Assignment with Geo Projection](../../c4/examples/12-ride-dispatch/ADR.md)
- [C4 25 — Versioned entitlements with transactional quotas](../../c4/examples/25-contract-entitlement-service/ADR.md)
- [C4 82 — Transactional Appointment Booking and Independent Notification](../../c4/examples/82-appointment/ADR.md)
- [C4 85 — Atomic Seat Hold State Machine](../../c4/examples/85-ticketing/ADR.md)
- [C4 58 — Searchable queue projection with atomic roster claim](../../c4/examples/58-multiplayer-matchmaking/ADR.md)
- [C4 61 — Deterministic rule pricing with transactional redemption hold](../../c4/examples/61-promotion-coupon-redemption/ADR.md)
- [C4 73 — ادغام در سطح فیلد با نسخهٔ مبنا و صف حل تعارض](../../c4/examples/73-offline-field-sync/ADR.md)
- [System Design 16 — Atomic night-by-night hotel booking](../../system-design/16-hotel-booking-ADR.md)
- [System Design 23 — CRDT operation log and snapshot recovery](../../system-design/23-collaborative-editor-ADR.md)

## تصمیم‌های مرتبط

[027 — ACID and Transaction Isolation](027-acid-and-isolation.md) · [029 — Idempotency Keys and Deduplication](029-idempotency.md) · [039 — Distributed Lock, Lease and Fencing](039-distributed-lock-and-fencing.md)

[بازگشت به منوی اصلی ADR](../README.md) · [فهرست سناریوهای C4](../../c4/README.md) · [فهرست System Design](../../system-design/README.md)

</div>
