<div dir="rtl">

# ADR-0001 — Short-lived scoped licenses from versioned rights policy

**سامانه** — 60 / Digital Content Licensing Platform

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Media Rights و Security
- **Scope** — License API / Rights Decision Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

یک پلتفرم رسانه باید تعیین کند هر کاربر در منطقه، بازه زمانی و دستگاه مشخص حق دسترسی به محتوای دارای قرارداد را دارد و license کوتاه‌عمر ارائه دهد.

**مسئله تصمیم**

license فقط در محدوده window، territory و entitlement معتبر صادر شود و expiry از پایان حقوق عبور نکند.

**فرض بار و اهداف**

- 120,000 check/s و 8,000 license issue/s پیک. snapshot policy برای catalog بزرگ در چند region.
- p95 license decision زیر 60ms. Availability هدف 99.99%. تغییر حساس policy در مسیر authoritative معتبر باشد.

**خارج از محدوده**

تحویل فایل رسانه و رمزنگاری player خارج از سرویس تصمیم license است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | license فقط در محدوده window، territory و entitlement معتبر صادر شود و expiry از پایان حقوق عبور نکند. |
| Performance & Scale | 120,000 check/s و 8,000 license issue/s پیک. snapshot policy برای catalog بزرگ در چند region. p95 license decision زیر 60ms. Availability هدف 99.99%. تغییر حساس policy در مسیر authoritative معتبر باشد. |
| Operability & Recovery | اگر entitlement provider timeout بدهد، license جدید برای حق حساس صادر نمی‌شود. session قبلی طبق مدت محدود token و policy معتبر رفتار می‌کند. |
| Security & Audit | signed token با audience، user/session binding، TLS، حفظ privacy region و license key protection. |
| Data integrity | expiry حداکثر min(session TTL, rights ends_at). rights version در license ثبت شود. revocation نیازمند قرارداد زمان اعتبار/بررسی player است. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| توکن بلندمدت برای همه محتوا | latency کم | تغییر قرارداد و device scope اعمال نمی‌شود | بررسی شد |
| RPC per media segment | کنترل بسیار تازه | latency و وابستگی برای پخش | بررسی شد |
| License کوتاه‌عمر bound به rights | موازنه latency و policy validity | renewal load و پنجره revoke محدود | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**License کوتاه‌عمر bound به rights**

- rights و entitlement روی region/window و scope اجتناب از stale حساس بررسی شود.
- token با content/session و expiry محدود امضا شود. issuance metadata audit شود.
- پخش‌کننده renewal در پایان TTL انجام دهد. revocation فوری در صورت نیاز با introspection محدود و policy روشن.

**قرارداد اجرایی و مرز سازگاری**

expiry license به حداقل session TTL و انتهای rights window محدود شود. revoke فوری tokenی که offline verify می‌شود تضمین‌پذیر نیست. برای محتوای حساس introspection و policy قطع ارتباط لازم است.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- کنترل قرارداد و مسیر پخش مستقل در بازه کوتاه.

**هزینه و ریسک پذیرفته‌شده**

- قطعی License API نزدیک renewal ممکن است پخش را متوقف کند. revoke آنی با token offline ممکن نیست.

**کنترل ریسک عملیاتی**

- license denial reason، rights freshness، token expiry mismatch، entitlement latency و revoke lag.
- اگر entitlement provider timeout بدهد، license جدید برای حق حساس صادر نمی‌شود. session قبلی طبق مدت محدود token و policy معتبر رفتار می‌کند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| window close | license جدید یا expiry بعد از پایان rights صادر نشود. |
| region mismatch | access رد شود. |
| load | 8k issue/s با p95 ≤60ms. |
| حقوق محتوا در زمان license معتبر ابطال شود و player آفلاین باشد | رفتار مطابق حداکثر TTL یا قرارداد online check باشد؛ renewal پس از revoke رد شود و هیچ license جدید بعد از window صادر نشود. |
| Check و صدور هم‌زمان license | در ۱۲۰ هزار check/s و ۸ هزار issue/s، p95 تصمیم license کمتر از ۶۰ms باشد؛ نتیجه حساس فقط با policy معتبر صادر شود. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

shadow policy، مقایسه region/window و canary content محدود. تغییر policy با version افزایشی منتشر شود.

**معیار عبور rollout**

shadow policy روی region/window و expiry margin انجام و license renewal پس از revoke را پیش از rollout contentهای حساس آزمون کنید.

**Rollback / Recovery**

حقوق قبلی تنها در صورت اعتبار قرارداد با version تازه منتشر شود. tokenهای قدیمی تا expiry یا revocation آنلاین تعیین‌شده مدیریت شوند.

## 8. Review Trigger — شرایط بازنگری

اگر قرارداد revoke آنی می‌خواهد، online revocation check و SLO آن به مسیر پخش اضافه شود.

**مسئول بازنگری** — تیم Media Rights و Security

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
