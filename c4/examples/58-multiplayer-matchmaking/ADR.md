<div dir="rtl">

# ADR-0001 — Searchable queue projection with atomic roster claim

**سامانه** — 58 / Multiplayer Game Matchmaking

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Game Backend و Match Quality
- **Scope** — Match Worker / Match Eligibility Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

بازیکنان یا partyها برای بازی آنلاین درخواست match بر اساس مهارت، منطقه و mode می‌دهند. سیستم باید گروه‌های معتبر تشکیل دهد و session server تخصیص دهد.

**مسئله تصمیم**

هر ticket فعال حداکثر در یک match قطعی باشد. party نباید نصف شود مگر policy صریح اجازه دهد.

**فرض بار و اهداف**

- 300,000 ticket فعال، پیک 15,000 enqueue/cancel/s و 3,000 match proposal/s.
- p95 enqueue زیر 100ms. match wait هدف p95 <30s برای modeهای پرجمعیت و کیفیت skill/region طبق policy.

**خارج از محدوده**

گیم‌پلی و synchronization دنیای بازی پس از تخصیص server خارج از matchmaker است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | هر ticket فعال حداکثر در یک match قطعی باشد. party نباید نصف شود مگر policy صریح اجازه دهد. |
| Performance & Scale | 300,000 ticket فعال، پیک 15,000 enqueue/cancel/s و 3,000 match proposal/s. p95 enqueue زیر 100ms. match wait هدف p95 <30s برای modeهای پرجمعیت و کیفیت skill/region طبق policy. |
| Operability & Recovery | اگر server allocation timeout شود، match در pending می‌ماند و operation ID استعلام می‌شود. بعد از رد قطعی یا expiry، ticketها طبق policy requeue می‌شوند. |
| Security & Audit | player identity و party proof، rate limit enqueue/cancel و محافظت از skill/rank خصوصی. |
| Data integrity | unique match membership فعال برای ticket. claim همه اعضا تحت تراکنش و version. stale index فقط candidate است. requeue بعد از timeout policy. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| یک global FIFO | سادگی و fairness ورود | کیفیت skill/region ضعیف و scale محدود | بررسی شد |
| Match مستقیم از Redis index بدون claim | latency کم | ticket ممکن است دو match بگیرد | بررسی شد |
| Partitioned candidate index + atomic DB claim | جست‌وجوی سریع و consistency | projection lag و conflict retry | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Partitioned candidate index + atomic DB claim**

- queue بر mode و region hash و skill range index شود.
- window skill با wait تحت policy افزایش یابد. party به‌عنوان واحد candidate.
- DB همه ticketها را در ترتیب ثابت claim کند. allocation و acceptance با attempt id و expiry کنترل شود.

**قرارداد اجرایی و مرز سازگاری**

DB مرجع claim همه ticketها و party membership است. generation تلاش تخصیص سرور/قبول نشست باید به match و roster ثابت متصل باشد. timeout allocator قبل از تخصیص دیگر باید استعلام شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- موازنه کیفیت، انتظار و جلوگیری از duplicate match.

**هزینه و ریسک پذیرفته‌شده**

- mode کم‌جمعیت wait بیشتری دارد و partition مرزی نیازمند scan چند ناحیه است.

**کنترل ریسک عملیاتی**

- queue wait by mode، match quality، claim conflict، allocation timeout و abandoned match.
- اگر server allocation timeout شود، match در pending می‌ماند و operation ID استعلام می‌شود. بعد از رد قطعی یا expiry، ticketها طبق policy requeue می‌شوند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| cancel vs claim | فقط یک نتیجه transition پذیرفته شود. |
| party atomicity | همه اعضای party در roster معتبر باقی بمانند. |
| peak | 15k enqueue/s و wait p95 در mode پرجمعیت <30s. |
| Allocator A موفق باشد اما پاسخ گم شود و retry B درخواست دهد | فقط همان تخصیص با attempt ID معتبر ادامه یابد یا A قطعی آزاد شود. برای یک roster دو session confirmed ایجاد نشود. |
| Enqueue/cancel با proposal فعال | در ۱۵ هزار enqueue/cancel/s و ۳ هزار proposal/s، p95 enqueue کمتر از ۱۰۰ms و p95 انتظار mode پرجمعیت کمتر از ۳۰s همراه قید کیفیت باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

shadow proposal روی queue محدود، مقایسه کیفیت و wait، سپس enable بر modeهای آزمایشی.

**معیار عبور rollout**

shadow proposal و تخصیص آزمایشی با party و cancel race، کیفیت skill و wait را قبل از انتقال mode بعدی بسنجید.

**Rollback / Recovery**

policy skill/region قبلی با version تازه، match جدید pause. matchهای confirmed حفظ و ticket pending drain/requeue شوند.

## 8. Review Trigger — شرایط بازنگری

اگر mode sparsity بالا است cross-region یا skill relaxation با معیار latency و fairness بازنگری شود.

**مسئول بازنگری** — تیم Game Backend و Match Quality

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
