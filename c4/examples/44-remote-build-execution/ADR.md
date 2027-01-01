<div dir="rtl">

# ADR-0001 — Hermetic action execution with content-addressed result reuse

**سامانه** — 44 / Remote Build Execution

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Developer Productivity و Security
- **Scope** — Build Worker / Output Verifier
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

صدها تیم برای CI نیاز دارند actionهای build قابل تکرار را روی workerهای remote اجرا کنند و از cache نتیجه استفاده کنند. سامانه باید input digest و ابزار نسخه‌دار را pin کند.

**مسئله تصمیم**

cache hit فقط برای input/toolchain digest و policy سازگار معتبر است. worker stale نمی‌تواند نتیجه موفق ثبت کند.

**فرض بار و اهداف**

- روزانه 2M action، پیک 10,000 lookup/s و 600 اجرای جدید/s. اگر میانگین اجرا 20s باشد، در پیک steady به تقریب 12,000 slot فعال نیاز است.
- Availability lookup هدف 99.95%. p95 cache lookup زیر 80ms. p95 شروع action در صف کم‌بار زیر 5s.

**خارج از محدوده**

سازگاری خروجی با compiler غیردترمینیستیک و release artifact نهایی خارج از قرارداد cache عمومی است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | cache hit فقط برای input/toolchain digest و policy سازگار معتبر است. worker stale نمی‌تواند نتیجه موفق ثبت کند. |
| Performance & Scale | روزانه 2M action، پیک 10,000 lookup/s و 600 اجرای جدید/s. اگر میانگین اجرا 20s باشد، در پیک steady به تقریب 12,000 slot فعال نیاز است. Availability lookup هدف 99.95%. p95 cache lookup زیر 80ms. p95 شروع action در صف کم‌بار زیر 5s. |
| Operability & Recovery | Worker قطع می‌شود. Scheduler پس از lease timeout attempt تازه می‌دهد. خروجی attempt قدیمی با fencing رد و blob orphan بعد از grace پاک می‌شود. |
| Security & Audit | sandbox network deny-by-default مگر dependency مجاز، secret عدم اشتراک با cache، ACL project و provenance. |
| Data integrity | Action digest شامل command، input root، toolchain، env declared و platform است. cache publish فقط پس از verify و fencing execution معتبر. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Runner محلی هر CI | ساده و debug آسان | تکرار کار و محیط متفاوت | بررسی شد |
| Cache بر نام branch و target | hit بالا در ظاهر | ریسک خروجی نامعتبر با تغییر dependency | بررسی شد |
| Remote sandbox با immutable action digest | تکرارپذیری و reuse ایمن | هزینه CAS، scheduling و isolation | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Remote sandbox با immutable action digest**

- فقط ورودی‌های اعلام‌شده و toolchain pinned وارد digest شوند.
- Worker نتیجه را به CAS می‌فرستد و lease epoch را هنگام commit کنترل می‌کند.
- نتیجه non-cacheable و کار حاوی secret با scope جدا اجرا می‌شود.

**قرارداد اجرایی و مرز سازگاری**

کلید action باید محیط مؤثر، پلتفرم، toolchain و digest ورودی‌ها را پوشش دهد. digest نتیجه پیش از cache publish با CAS verify شود. artifact حاوی secret یا tenant محدود باید از shared cache scope جدا بماند.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- افزایش reuse بدون نسبت‌دادن خروجی به action متفاوت و ظرفیت مشترک.

**هزینه و ریسک پذیرفته‌شده**

- Cold cache و upload ورودی بزرگ هزینه شبکه دارد. sandbox escape و عدم hermetic بودن نیازمند تست‌اند.

**کنترل ریسک عملیاتی**

- cache hit cost، queue age، slot utilization، digest mismatch، non-hermetic rate و stale lease.
- Worker قطع می‌شود. Scheduler پس از lease timeout attempt تازه می‌دهد. خروجی attempt قدیمی با fencing رد و blob orphan بعد از grace پاک می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| digest change | تغییر compiler یا input باعث miss شود. |
| stale worker | نتیجه attempt پس از واگذاری lease cache نشود. |
| load | 600 action/s در workload تعریف‌شده بدون queue runaway. |
| دو worker یک action را با خروجی digest متفاوت گزارش کنند | نتیجه خارج از policy deterministic یا attempt معتبر وارد shared cache نشود. اختلاف با شواهد هر attempt قابل بررسی باشد. |
| پیک lookup و اجرای action با slot کافی | در ۱۰ هزار lookup/s و ۶۰۰ action/s، p95 lookup کمتر از ۸۰ms و p95 شروع در صف کم‌بار کمتر از ۵s باشد. اشباع slot و queue lag جدا ثبت شوند. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا buildهای deterministic با cache read-only، مقایسه خروجی محلی و remote، سپس publish cache و افزایش slot.

**معیار عبور rollout**

پیش از write cache، digest خروجی buildهای نمونه با runner مبنا برابر و sandbox isolation تأیید شود.

**Rollback / Recovery**

remote execution canary متوقف شود و CI به runner قبلی برگردد. cache suspect فقط با digest invalidate و مجدداً verify شود.

## 8. Review Trigger — شرایط بازنگری

اگر build به ورودی بیرونی کنترل‌نشده وابسته است action non-cacheable یا dependency به digest pin شود.

**مسئول بازنگری** — تیم Developer Productivity و Security

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
