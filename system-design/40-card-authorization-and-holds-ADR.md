<div dir="rtl">

# ADR-0001 — Authoritative card holds with conditional capture and release

**40 — Card Authorization and Holds**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Card Authorization و Ledger (نقش پیشنهادی)
- **Scope** — رزرو تراکنشی و transition شرطی capture/reversal/expiry
- **Related design** — [صورت مسئله و پاسخ معماری](40-card-authorization-and-holds-README.md)

## 1. Context — زمینه و مسئله

پرداخت کارت ابتدا مجوز رزرو مبلغ دریافت می‌کند، سپس پذیرنده مبلغ نهایی را Capture یا درخواست Reversal می‌دهد. مجوز ممکن است منقضی یا نتیجه شبکه نامشخص شود. سیستم باید موجودی قابل استفاده را درست نگه دارد.

**دامنهٔ تصمیم** — رزرو تراکنشی و transition شرطی capture/reversal/expiry

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.99%.
- p95 پاسخ داخلی Authorization زیر 120ms.
- جلوگیری از مصرف دوباره Hold و مانده نامجاز؛ نتیجه قابل حسابرسی.

**فرض ظرفیت**

- R = استعلام مانده قابل استفاده و مجوز؛ W = Authorization/Capture/Reversal. نسبت میانگین Read:Write برابر `2:1` و در پیک `2:1` است.
- RPS میانگین: `6,000 Read + 3,000 Write`. RPS پیک: `18,000 Read + 9,000 Write = 27,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «رقابت capture جزئی و expiry و پیام تکراری» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| کسر مبلغ تنها هنگام capture | ساده | چند authorization می‌توانند مانده را بیش‌رزرو کنند | بررسی و کنار گذاشته شد |
| انقضای hold فقط در cache | سریع | مانده و capture با cache واگرا می‌شوند | بررسی و کنار گذاشته شد |
| رزرو تراکنشی و transition شرطی capture/reversal/expiry | مانده قابل مصرف معتبر و آزادسازی امن | هم‌زمانی حساب داغ و تطبیق پیام شبکه | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**رزرو تراکنشی و transition شرطی capture/reversal/expiry**

API در یک تراکنش authoritative مانده را کنترل و Hold ایجاد می‌کند. Capture فقط از باقی‌مانده مجوز رزروشده برداشت می‌کند و Reversal/Expiry با تغییر شرطی وضعیت مانده را آزاد می‌کند. Worker انقضا قواعد زمانی را اعمال و Inbox پیام‌های شبکه را بر اساس مرجع یکتا حذف تکراری می‌کند.

**قرارداد API و مدل داده**

- API نمونه: `POST /card-authorizations`، `POST /authorizations/{id}/captures`، `POST /authorizations/{id}/reversals`.
- داده‌ها: `CardAccount(id, available_balance, version)`، `Authorization(id, network_ref, approved_amount, expires_at, state)`، `Capture(authorization_id, capture_ref, amount)`، `Reversal(authorization_id, reversal_ref, amount)`.

**شرط صحت و مرز پذیرش**

جمع capture از hold بیشتر نشود و آزادسازی یکبار انجام شود.

**قرارداد اجرایی و مرز سازگاری**

authorization و capture به hold_id، currency و مبلغ اولیه bind شوند. آزادسازی فقط remaining معتبر در state غیرنهایی را کم می‌کند. پیام دیررس capture بعد از expire باید مسیر مجاز شبکه جدا داشته باشد.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — مانده قابل مصرف معتبر و آزادسازی امن.
- **هزینه و ریسک پذیرفته‌شده** — هم‌زمانی حساب داغ و تطبیق پیام شبکه.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: رقابت Capture و Expiry باید به یک برنده در تراکنش منجر شود. پیام دیررس طبق قرارداد شبکه بررسی می‌شود و وضعیت نامعلوم نیازمند استعلام یا عملیات اصلاحی حسابرسی‌شده است.
- امنیت: عدم نگهداری اطلاعات حساس کارت غیرضروری؛ توکن‌سازی شناسه، TLS و جداسازی دسترسی.
- پایش و اعتبارسنجی: تعداد Hold منقضی، Capture بیش از مبلغ مجاز، p95 و contention حساب؛ تست race انقضا و تأیید.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| رقابت capture جزئی و expiry و پیام تکراری | جمع capture از hold بیشتر نشود و آزادسازی یکبار انجام شود |
| دو capture جزئی هم‌زمان و reversal دوباره از شبکه برسند | مجموع capture و release از hold تجاوز نکند. receiptهای duplicate همان نتیجه را برگردانند و مبلغ آزادشده دوباره مصرف نشود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.99%. p95 پاسخ داخلی Authorization زیر 120ms. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

حساب‌های آزمایشی با partial capture، expiry و network duplicate را با ledger مرجع تطبیق دهید. پس از صفر اختلاف، cohort محدود.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

authorization جدید حساب متأثر را pause و ledger/hold را reconcile کنید.

## 8. Review Trigger — شرایط بازنگری

مانده منفی یا افزایش holdهای منقضی معلق. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](40-card-authorization-and-holds-README.md)

</div>
