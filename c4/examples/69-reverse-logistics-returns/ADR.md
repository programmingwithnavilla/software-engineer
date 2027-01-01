<div dir="rtl">

# ADR-0001 — Per-item durable returns workflow with inspection-controlled effects

**سامانه** — 69 / Reverse Logistics and Return Management

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Returns Domain، Finance و Inventory
- **Scope** — Return Workflow / Disposition Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

فروشگاه باید مرجوعی کالا را از درخواست مشتری تا دریافت انبار، بررسی وضعیت، refund و بازگرداندن موجودی هماهنگ کند.

**مسئله تصمیم**

refunded quantity از مقدار خرید مجاز بیشتر نشود. restock فقط پس از inspection تأییدشده و stock update unique.

**فرض بار و اهداف**

- 200,000 return requests/day، پیک 4,000 وضعیت رویداد/s و 10,000 query/s.
- p95 ایجاد RMA زیر 300ms. p99 sync رویداد carrier زیر 60s. عملیات مالی و موجودی هر item یکتا.

**خارج از محدوده**

تفویض سیاست کیفیت کالا و شرایط واقعی refund به مالک Commerce domain واگذار شده است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | refunded quantity از مقدار خرید مجاز بیشتر نشود. restock فقط پس از inspection تأییدشده و stock update unique. |
| Performance & Scale | 200,000 return requests/day، پیک 4,000 وضعیت رویداد/s و 10,000 query/s. p95 ایجاد RMA زیر 300ms. p99 sync رویداد carrier زیر 60s. عملیات مالی و موجودی هر item یکتا. |
| Operability & Recovery | اگر carrier یک parcel را دو بار گزارش کند، event ID تکراری رد می‌شود. inspection و اثرهای مالی per item با operation ثابت reconcile می‌شوند. |
| Security & Audit | ownership سفارش، نقش inspector، کنترل tamper و audit disposition، tokenized payment ref. |
| Data integrity | سقف return/refund در سطح order line authoritative. operation ID per item/action/revision. refund و restock مستقل و قابل reconcile. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| refund هنگام درخواست | UX سریع | ریسک عدم دریافت یا condition نامعتبر | بررسی شد |
| یک workflow کل سفارش | مدل ساده | partial returns و وضعیت itemهای مختلف دشوار | بررسی شد |
| Item state machine با effect مستقل | انعطاف و audit | هماهنگی refund/restock و recovery | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Item state machine با effect مستقل**

- eligibility و مقدار return در order line reserve شود. return item state مستقل باشد.
- پس از receipt و inspection نسخه‌دار، disposition policy محاسبه شود.
- refund/restock با operation ID و نتیجه قطعی ثبت شوند. unknown query و reconciliation.

**قرارداد اجرایی و مرز سازگاری**

Refund و restock دو اثر مستقل‌اند و مقدار هرکدام بر receipt و inspection revision معتبر محدود می‌شود. موفقیت یکی دلیل اعلام موفقیت دیگری نیست. تغییر inspection بعد از refund به adjustment مجاز نیاز دارد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- کنترل جزئیات مرجوعی و جلوگیری duplicate اثر مالی/موجودی.

**هزینه و ریسک پذیرفته‌شده**

- partial receipt و اختلاف condition نیازمند اپراتور است. backlog refund و inventory مستقل پایش شود.

**کنترل ریسک عملیاتی**

- RMA age، received not inspected، refund unknown، restock mismatch و return cap conflict.
- اگر carrier یک parcel را دو بار گزارش کند، event ID تکراری رد می‌شود. inspection و اثرهای مالی per item با operation ثابت reconcile می‌شوند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| partial received | فقط تعداد تأییدشده refund/restock شود. |
| refund timeout | همان operation بازیابی شود. |
| repeat inspection | revision قدیمی effect جدید تولید نکند. |
| Refund موفق و restock timeout شود سپس inspection جدید ثبت شود | شناسه refund قبلی اثر مجدد نسازد. restock UNKNOWN استعلام و تغییر revision با مسیر اصلاح مستقل بررسی شود. |
| RMA و Sync رویداد carrier | در ۴ هزار event/s و ۱۰ هزار query/s، p95 ایجاد RMA کمتر از ۳۰۰ms و p99 sync carrier کمتر از ۶۰s باشد و اثر مالی و موجودی یکتا بماند. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

pilot برای انبار و carrier محدود، compare finance و inventory reconciliation، سپس چند کانال.

**معیار عبور rollout**

pilot انبار با برگشت جزئی، کالا آسیب‌دیده و خطای مالی؛ reconcile refund و stock movement قبل از گروه بعد.

**Rollback / Recovery**

auto refund/restock cohort متوقف و itemهای open به review منتقل شوند. اثر مالی ثبت شده با adjustment مجاز اصلاح شود.

## 8. Review Trigger — شرایط بازنگری

اگر order system محدودیت quantity return را اتمیک نمی‌کند، API رزرو مقدار اصلاح شود.

**مسئول بازنگری** — تیم Returns Domain، Finance و Inventory

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
