<div dir="rtl">

# ADR-0001 — Durable collection intents gated by current mandate generation

**سامانه** — 66 / Recurring Direct Debit Collection

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Payments و Mandate Domain
- **Scope** — Collection Worker / Mandate Guard
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

سازمان از مشتری مجوز برداشت دوره‌ای دریافت می‌کند و بر اساس برنامه سررسید، مبلغ مشخص را از شبکه مالی وصول می‌کند. لغو مجوز و پاسخ غیرقطعی باید درست مدیریت شوند.

**مسئله تصمیم**

intent پس از revoke قطعی mandate برای برداشت تازه ارسال نشود. اثر مالی هر سررسید حداکثر یک‌بار.

**فرض بار و اهداف**

- 3M mandate فعال و 1M collection/day، پیک 5,000 intent/s در batch سررسید.
- p95 ثبت mandate زیر 300ms. p99 ارسال intent آماده زیر 10min. نتیجه شبکه برحسب provider جداگانه.

**خارج از محدوده**

شرایط حقوقی برداشت مستقیم و قرارداد شبکه در تمرین به عنوان policy فرضی لحاظ شده است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | intent پس از revoke قطعی mandate برای برداشت تازه ارسال نشود. اثر مالی هر سررسید حداکثر یک‌بار. |
| Performance & Scale | 3M mandate فعال و 1M collection/day، پیک 5,000 intent/s در batch سررسید. p95 ثبت mandate زیر 300ms. p99 ارسال intent آماده زیر 10min. نتیجه شبکه برحسب provider جداگانه. |
| Operability & Recovery | اگر ارسال collection قبل از revoke claim شده باشد، نتیجه شبکه با operation ID پیگیری می‌شود. عملیات جدید بعد از revoke claim نمی‌شود. |
| Security & Audit | اثبات consent، tokenization حساب، TLS، scope merchant و audit تغییر mandate. |
| Data integrity | business key per mandate/period/charge مرجع. revoke و claim به صورت serialized. ارسال که قبل از revoke claim شده ممکن است برگشت شبکه جدا لازم داشته باشد. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| cron مستقیم بدون durable intent | سادگی | duplicate و timeout مبهم | بررسی شد |
| Snapshot mandate هنگام scheduling | کارایی dispatch | revoke پس از scheduling ممکن است نادیده بماند | بررسی شد |
| Durable intent + current mandate gate | scope معتبر و reconciliation | حالت‌های گذرا و هر تلاش نیازمند کنترل | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Durable intent + current mandate gate**

- due scheduler intent یکتا و outbox در تراکنش ثبت کند.
- dispatch claim با mandate active و version معتبر انجام شود. revoke مرز claim بعدی را ببندد.
- unknown provider با همان reference استعلام شود. retry بعد از نتیجه قطعی طبق policy.

**قرارداد اجرایی و مرز سازگاری**

revocation mandate در مرز claim نسل attempt را محدود می‌کند. درخواستی که قبلاً به provider ارسال شده ممکن است هنوز اثر داشته باشد. استعلام/لغو قانونی provider طبق قرارداد این سناریو، حق ایجاد برداشت تازه نمی‌دهد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- دوباره‌کاری مالی محدود و پردازش سررسید قابل رهگیری.

**هزینه و ریسک پذیرفته‌شده**

- پس از dispatch، revoke قادر به بازگرداندن پیام بیرونی نیست و نیاز به قرارداد reversal دارد.

**کنترل ریسک عملیاتی**

- due backlog، revoked dispatch rejects، unknown provider، duplicate effect و collection success.
- اگر ارسال collection قبل از revoke claim شده باشد، نتیجه شبکه با operation ID پیگیری می‌شود. عملیات جدید بعد از revoke claim نمی‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| duplicate schedule | یک intent برای business key ایجاد شود. |
| revoke before dispatch | attempt تازه claim نشود. |
| network timeout | ارسال جدید با reference تازه انجام نشود. |
| mandate پس از claim و پیش از receipt provider لغو شود | attempt فعلی در وضعیت نامعلوم ثبت و استعلام شود. attempt تازه پس از revoke قطعی claim نشود. |
| موج intent و ثبت mandate | در پیک ۵ هزار intent/s، p95 ثبت mandate کمتر از ۳۰۰ms و p99 ارسال intent آماده کمتر از ۱۰ دقیقه؛ زمان پاسخ شبکه جدا سنجیده شود. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا provider sandbox و mandateهای کم‌مبلغ فرضی، test cycle/reconcile، سپس افزایش batch.

**معیار عبور rollout**

cycle sandbox با mandate revocation، عدم کفایت مانده فرضی و callback دیررس را انجام و reconcile را قبل از گسترش batch بسنجید.

**Rollback / Recovery**

due dispatch جدید pause و intentهای موجود دسته‌بندی شوند. mandateهای revoked به active برنگردند. retry در مسیر نسخه سالم همان شناسه استفاده کند.

## 8. Review Trigger — شرایط بازنگری

اگر شبکه از correlation یا status query پشتیبانی نمی‌کند، قرارداد یا عملیات review/manual reconciliation لازم است.

**مسئول بازنگری** — تیم Payments و Mandate Domain

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
