<div dir="rtl">

# ADR-0001 — Reproducible training runs with independent evaluation gate

**سامانه** — 56 / ML Training and Evaluation Platform

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم ML Platform و Model Owner
- **Scope** — Evaluation Worker / Release Gate
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

تیم‌های ML باید داده آموزشی نسخه‌دار، اجرای GPU و نتایج ارزیابی را مدیریت کنند و تنها مدل تأییدشده را برای deployment معرفی کنند.

**مسئله تصمیم**

model candidate به run، dataset snapshot، code digest و evaluation report ثابت ارجاع دهد.

**فرض بار و اهداف**

- 1,000 training runs/day و 4,000 GPU slot هم‌زمان. checkpoint متوسط 5 GB هر 10min برای 1,000 run هم‌زمان حدود 8.33 GB/s.
- p95 پذیرش job زیر 400ms. p95 شروع job با quota و resource آزاد زیر 60s. مدل بدون evaluation pass منتشر نشود.

**خارج از محدوده**

طراحی الگوریتم یادگیری و تصمیم انتخاب کسب‌وکار model owner خارج از orchestration است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | model candidate به run، dataset snapshot، code digest و evaluation report ثابت ارجاع دهد. |
| Performance & Scale | 1,000 training runs/day و 4,000 GPU slot هم‌زمان. checkpoint متوسط 5 GB هر 10min برای 1,000 run هم‌زمان حدود 8.33 GB/s. p95 پذیرش job زیر 400ms. p95 شروع job با quota و resource آزاد زیر 60s. مدل بدون evaluation pass منتشر نشود. |
| Operability & Recovery | Worker GPU crash می‌کند. run checkpoint معتبر قبلی و config digest را resume می‌کند، attempt epoch افزایشی و artifact ناقص quarantine می‌شود. |
| Security & Audit | sandbox training، ACL dataset، credential موقت GPU job، عدم export raw sensitive training data. |
| Data integrity | checkpoint به attempt epoch مرتبط است. run immutable params و candidate digest. evaluation split از train جدا و pinned باشد. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Notebook adhoc و manual deploy | آزمایش سریع | lineage و تکرارپذیری ضعیف | بررسی شد |
| Auto deploy بعد از training success | چرخه کوتاه | کیفیت و regression تضمین نشده | بررسی شد |
| Pinned run + independent evaluation gate | بازتولید و approval قابل دفاع | هزینه GPU و validation | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Pinned run + independent evaluation gate**

- داده، کد و config قبل از اجرا با digest ثابت شوند.
- checkpoint دوره‌ای و fenced attempt از overwrite جلوگیری کند.
- evaluation مستقل با split ثابت و معیارهای baseline ثبت شود. فقط gate مصوب candidate را publish کند.

**قرارداد اجرایی و مرز سازگاری**

Probe کیفیت باید نسخه dataset، split، تعریف metric و baseline را pin کند. برای ارزیابی stochastic tolerance و seed تعریف شود. metric good روی dataset تغییر کرده قابل مقایسه مستقیم با baseline قبلی نیست.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- قابلیت بازتولید مدل و کاهش انتشار regression.

**هزینه و ریسک پذیرفته‌شده**

- evaluation نمای همه شرایط واقعی نیست. هزینه checkpoint و test run بالا است.

**کنترل ریسک عملیاتی**

- GPU utilization، queue starvation، checkpoint throughput، reproducibility mismatch و gate failure mix.
- Worker GPU crash می‌کند. run checkpoint معتبر قبلی و config digest را resume می‌کند، attempt epoch افزایشی و artifact ناقص quarantine می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| run replay | lineage و config یکسان قابل بازیابی باشد. |
| worker kill | restart از checkpoint معتبر و attempt تازه باشد. |
| quality regression | مدل دارای افت بیش از threshold به registry approved منتقل نشود. |
| تغییر dataset ارزیابی در میانه retry gate | candidate فقط با همان digest dataset و معیار ثبت‌شده ارزیابی شود یا run جدید نیاز داشته باشد. verdict با ورودی مخلوط صادر نشود. |
| پذیرش job و در دسترس بودن GPU | در بار ۱۰۰۰ run/day و ۴ هزار GPU slot هم‌زمان، p95 پذیرش کمتر از ۴۰۰ms و p95 شروع با سهمیه و منبع آزاد کمتر از ۶۰s باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا ثبت lineage و report-only gate، سپس enforce در مدل کم‌ریسک و shadow evaluation قبل از deployment.

**معیار عبور rollout**

gate ابتدا report-only روی مدل مرجع اجرا شود. عدم نشت train/test و قابلیت بازسازی metric قبل از اجازه publish بررسی گردد.

**Rollback / Recovery**

انتشار candidate جدید pause و مدل approved قبلی در registry فعال بماند. training run و evidence برای investigation حفظ شود.

## 8. Review Trigger — شرایط بازنگری

اگر workload nondeterministic است، معیار آماری reproducibility با tolerance نسخه‌دار تعریف شود.

**مسئول بازنگری** — تیم ML Platform و Model Owner

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
