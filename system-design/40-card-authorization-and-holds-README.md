<div dir="rtl">

# 40 Card Authorization and Holds

[ADR-0001 — سند تصمیم معماری](40-card-authorization-and-holds-ADR.md)

**سطح ۴ — حساس مالی و پردازش قابل اعتماد**

**سامانه مجوز کارت و رزرو مبلغ — تمرکز: Authorization، Capture و Reversal**

**صورت مسئله:** پرداخت کارت ابتدا مجوز رزرو مبلغ دریافت می‌کند، سپس پذیرنده مبلغ نهایی را Capture یا درخواست Reversal می‌دهد. مجوز ممکن است منقضی یا نتیجه شبکه نامشخص شود. سیستم باید موجودی قابل استفاده را درست نگه دارد.

**Functional Requirements**

- Authorization مبلغ با کنترل محدودیت و موجودی.
- ثبت Hold و تاریخ انقضا، Capture کامل/جزئی و Reversal.
- مدیریت پیام‌های تکراری یا خارج از ترتیب شبکه.
- مشاهده مانده قابل استفاده و تاریخچه مجوز.

**Non-Functional Requirements / SLO**

- Availability هدف 99.99%.
- p95 پاسخ داخلی Authorization زیر 120ms.
- جلوگیری از مصرف دوباره Hold و مانده نامجاز؛ نتیجه قابل حسابرسی.

**Traffic & Capacity — Read/Write Ratio**

- R = استعلام مانده قابل استفاده و مجوز؛ W = Authorization/Capture/Reversal. نسبت میانگین Read:Write برابر `2:1` و در پیک `2:1` است.
- RPS میانگین: `6,000 Read + 3,000 Write`. RPS پیک: `18,000 Read + 9,000 Write = 27,000` عملیات در ثانیه.
- با فرض 3,000 رخداد یا رکورد پایدار در ثانیه و 1,000 B داده منطقی برای هر مورد، حجم روزانه `3,000 × 86,400 × 1,000 ≈ 259.2 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 500 B خروجی Read و 400 B ورودی Write، حدود `18,000 × 500 + 9,000 × 400 = 12.6 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 90 روز فعال و آرشیو تاریخچه عملیات. ویژگی بار: تراکنش‌های هم‌زمان یک کارت و رقابت Capture با انقضا.

**API & Data Model**

- API نمونه: `POST /card-authorizations`، `POST /authorizations/{id}/captures`، `POST /authorizations/{id}/reversals`.
- داده‌ها: `CardAccount(id, available_balance, version)`، `Authorization(id, network_ref, approved_amount, expires_at, state)`، `Capture(authorization_id, capture_ref, amount)`، `Reversal(authorization_id, reversal_ref, amount)`.

**Proposed Architecture**

API در یک تراکنش authoritative مانده را کنترل و Hold ایجاد می‌کند. Capture فقط از باقی‌مانده مجوز رزروشده برداشت می‌کند و Reversal/Expiry با تغییر شرطی وضعیت مانده را آزاد می‌کند. Worker انقضا قواعد زمانی را اعمال و Inbox پیام‌های شبکه را بر اساس مرجع یکتا حذف تکراری می‌کند.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: رقابت Capture و Expiry باید به یک برنده در تراکنش منجر شود. پیام دیررس طبق قرارداد شبکه بررسی می‌شود و وضعیت نامعلوم نیازمند استعلام یا عملیات اصلاحی حسابرسی‌شده است.
- امنیت: عدم نگهداری اطلاعات حساس کارت غیرضروری؛ توکن‌سازی شناسه، TLS و جداسازی دسترسی.
- پایش و اعتبارسنجی: تعداد Hold منقضی، Capture بیش از مبلغ مجاز، p95 و contention حساب؛ تست race انقضا و تأیید.

**Technical Team Lead Follow-up:** اگر پیام Capture تکراری برسد، چگونه جلوی برداشت دوباره را می‌گیری؟

پاسخ پیشنهادی: capture_ref یکتا، تغییر شرطی مقدار باقی‌مانده Hold و ثبت اتمیک نتیجه؛ درخواست تکراری نتیجه موجود را بازمی‌گرداند.

[بازگشت به فهرست](README.md)

</div>
