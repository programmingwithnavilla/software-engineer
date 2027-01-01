<div dir="rtl">

# ADR-0001 — Durable charging session with fenced connector and versioned metering

**سامانه** — 70 / EV Charging Session Orchestration

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Charging Operations و Billing
- **Scope** — Session Worker / Session Transition Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

اپراتور ایستگاه شارژ باید connector قابل استفاده را به کاربر تخصیص دهد، آغاز/پایان شارژ را از دستگاه پیگیری و بر اساس داده کنتور و تعرفه نسخه‌دار محاسبه کند.

**مسئله تصمیم**

یک connector حداکثر یک session active دارد. مبلغ بر reading معتبر و tariff version همان نشست محاسبه شود.

**فرض بار و اهداف**

- 100,000 connector فعال با reading هر 15s تقریباً 6,667 sample/s متوسط. reconnect پیک 40,000 reading/s.
- p95 پذیرش start زیر 250ms. p95 وضعیت device متصل زیر 5s. زمان پاسخ دستگاه و تکمیل پرداخت جدا اندازه‌گیری شود.

**خارج از محدوده**

کنترل سخت‌افزار شارژ، ایمنی برق و تعرفه واقعی ارائه‌دهنده خارج از کنترل نرم‌افزار نشست است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | یک connector حداکثر یک session active دارد. مبلغ بر reading معتبر و tariff version همان نشست محاسبه شود. |
| Performance & Scale | 100,000 connector فعال با reading هر 15s تقریباً 6,667 sample/s متوسط. reconnect پیک 40,000 reading/s. p95 پذیرش start زیر 250ms. p95 وضعیت device متصل زیر 5s. زمان پاسخ دستگاه و تکمیل پرداخت جدا اندازه‌گیری شود. |
| Operability & Recovery | قطع شبکه ایستگاه در شارژ، session active/unknown می‌ماند. بعد از reconnect، event generation و reading gap بررسی و settlement فقط با evidence معتبر نهایی می‌شود. |
| Security & Audit | device identity و TLS، scoped driver session، audit فرمان، عدم ذخیره اطلاعات پرداخت کامل. |
| Data integrity | unique active session per connector. meter sequence per session/device generation. charge فقط پس از stop و reading معتبر. reset یا missing meter به exception. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| اعتماد به status لحظه‌ای دستگاه | latency کم | race شروع هم‌زمان و offline ambiguity | بررسی شد |
| Billing صرفاً از مدت زمان | محاسبه ساده | در tariff مبتنی بر انرژی دقیق نیست | بررسی شد |
| Fenced session + durable meter evidence | کنترل ownership و محاسبه قابل audit | eventهای دیررس و reconciliation | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Fenced session + durable meter evidence**

- connector تحت CAS lease/epoch و session_id reserve شود.
- دستگاه command id ثابت دریافت کند. نتیجه timeout در UNKNOWN و استعلام device باشد.
- meter sequence و final reading بررسی شود. billing با tariff pinned و operation id واحد اثر بگذارد.

**قرارداد اجرایی و مرز سازگاری**

connector epoch فقط با کنترل دستگاه یا استعلام وضعیت authoritative اثر دارد. session takeover بعد از lease expiry بدون اثبات توقف session قبلی مجاز نیست. نمونه meter بر epoch، sequence و session bind شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- جلوگیری از overlap و صورتحساب قابل بازتولید.

**هزینه و ریسک پذیرفته‌شده**

- offline دستگاه و gap اندازه‌گیری ممکن است settlement را به تأخیر اندازد. policy اصلاح دستی با audit لازم است.

**کنترل ریسک عملیاتی**

- offline station، start unknown، meter gap، running session age، billing discrepancy و connector overlap.
- قطع شبکه ایستگاه در شارژ، session active/unknown می‌ماند. بعد از reconnect، event generation و reading gap بررسی و settlement فقط با evidence معتبر نهایی می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| double start | فقط یک session connector فعال شود. |
| reconnect duplicate | sample تکراری انرژی را دو برابر نکند. |
| missing final reading | charge بدون valid proof نهایی نشود. |
| دستگاه آفلاین شود و session دیگری بعد از expiry درخواست Start بدهد | تا اثبات idle یا توقف session قبلی، Start تازه رد یا pending بماند. هیچ دو session فعال یا charge با meter نسل دیگر ثبت نشود. |
| موج reconnect و پردازش reading | در پیک ۴۰ هزار reading/s، p95 پذیرش start کمتر از ۲۵۰ms و p95 نمایش وضعیت دستگاه متصل کمتر از ۵s؛ پاسخ دستگاه و تکمیل پرداخت جدا اندازه‌گیری شوند. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا چند ایستگاه آزمایشی با network failure drill، compare meter و bill، سپس rollout منطقه‌ای.

**معیار عبور rollout**

ایستگاه آزمایشی با قطع برق، reconnect و meter reset را پیش از rollout منطقه‌ای بررسی کنید. evidence نهایی و قبض نمونه‌ها تطبیق داده شود.

**Rollback / Recovery**

شروع session جدید در cohort pause، نشست‌های فعلی تا stop یا عملیات مجاز تکمیل شوند. tariff نسخه قبلی با effective time جدید فعال و chargeها reconcile شوند.

## 8. Review Trigger — شرایط بازنگری

اگر دستگاه sequence/session reference ندارد، پروتکل adapter و الگوریتم reconciliation قبل از billing خودکار اصلاح شود.

**مسئول بازنگری** — تیم Charging Operations و Billing

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
