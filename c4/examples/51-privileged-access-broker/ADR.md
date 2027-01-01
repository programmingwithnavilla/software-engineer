<div dir="rtl">

# ADR-0001 — JIT privileged access through fenced session proxy

**سامانه** — 51 / Privileged Access Session Broker

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Security Operations و مالک محیط
- **Scope** — Session Proxy / Session Guard
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

مدیر عملیاتی باید به محیط حساس برای مدت محدود و پس از تأیید دسترسی داشته باشد. سامانه نشست مدیریتی را واسطه‌گری و فعالیت را ثبت کند.

**مسئله تصمیم**

session بدون approval معتبر یا پس از expiry/revoke اجازه فرمان تازه ندارد.

**فرض بار و اهداف**

- پیک 2,000 session start/min و 30,000 نشست هم‌زمان. با 20 KB/s میانگین ترافیک نشست، data plane حدود 600 MB/s.
- p95 start مجاز زیر 800ms در target سالم. p99 آغاز terminate زیر 3s. Availability کنترل دسترسی هدف 99.95%.

**خارج از محدوده**

مدیریت هویت اصلی کاربر و فرمان‌های واقعی سیستم مقصد خارج از broker است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | session بدون approval معتبر یا پس از expiry/revoke اجازه فرمان تازه ندارد. |
| Performance & Scale | پیک 2,000 session start/min و 30,000 نشست هم‌زمان. با 20 KB/s میانگین ترافیک نشست، data plane حدود 600 MB/s. p95 start مجاز زیر 800ms در target سالم. p99 آغاز terminate زیر 3s. Availability کنترل دسترسی هدف 99.95%. |
| Operability & Recovery | اگر state DB در مسیر فرمان حساس قابل دسترسی نباشد، proxy مطابق policy fail-closed می‌کند و جلسه را محدود یا terminate می‌نماید. |
| Security & Audit | MFA قبل از session، least privilege، allowlist target، encryption audit، mask secret و نقش بازبین مستقل. |
| Data integrity | approval و requester تفکیک شوند. epoch نشست پس از revoke صعودی. audit chunks sequence و checksum یکتا. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| دسترسی مستقیم با نقش بلندمدت | سادگی اتصال | exposure و audit پراکنده | بررسی شد |
| Token موقت و اتصال مستقیم | کاهش عمر دسترسی | قطع نشست و کنترل فعالیت محدود | بررسی شد |
| Proxy نشست با approval و epoch | اعمال revoke و ثبت شواهد | latency و ظرفیت proxy و availability | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Proxy نشست با approval و epoch**

- approval scope و expiry در DB ثبت و session epoch صادر شود.
- proxy پیش از شروع و فرمان حساس state معتبر را کنترل کند و revoke signal اتصال را ببندد.
- audit با حساسیت داده و state قابل اثبات بسته شود.

**قرارداد اجرایی و مرز سازگاری**

revocation نباید فقط یک notification در شبکه باشد. proxy برای عملیات حساس expiry کوتاه و مرجع معتبر authorization داشته باشد. اگر کانال revoke قطع شد، scope حساس پس از مهلت تعیین‌شده deny شود. فرمان درحال اجرا طبق قرارداد terminate و audit شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- کاهش دسترسی دائمی و پاسخ incident قابل ردیابی.

**هزینه و ریسک پذیرفته‌شده**

- proxy گلوگاه و نقطه downtime می‌شود. قطع کنترل‌پلین برای نشست‌های حساس نیازمند fail-closed است.

**کنترل ریسک عملیاتی**

- open privileged sessions، revoke lag، audit gap، target connection failure و unauthorized attempt.
- اگر state DB در مسیر فرمان حساس قابل دسترسی نباشد، proxy مطابق policy fail-closed می‌کند و جلسه را محدود یا terminate می‌نماید.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| revocation race | فرمان بعد از revoke قطعی پذیرفته نشود. |
| expired approval | session جدید ایجاد نشود. |
| load | 30k نشست، p99 آغاز terminate زیر 3s. |
| قطع کانال revoke و اجرای فرمان حساس پس از اتمام lease | proxy فرمان تازه نپذیرد و نشست منقضی قابل بازگشایی با token قبلی نباشد. |
| شروع و terminate نشست تحت بار data plane | در ۲ هزار start/min و ۳۰ هزار نشست فعال، p95 start مجاز در target سالم کمتر از ۸۰۰ms و p99 آغاز terminate کمتر از ۳s باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

اول محیط غیرتولید، shadow audit و break-glass کنترل‌شده، سپس JIT production با تمرین revoke.

**معیار عبور rollout**

در محیط غیرتولید دستورهای حساس و قطع channel را آزمایش کنید. صفر فرمان پذیرفته بعد از نقطه revocation معتبر شرط rollout است.

**Rollback / Recovery**

session policy قبلی با version جدید بازگردد و نشست‌های جدید متوقف شوند. revokeهای موجود از بین نمی‌روند. break-glass scoped و audit شده باشد.

## 8. Review Trigger — شرایط بازنگری

اگر target پروتکل proxy را پشتیبانی نمی‌کند، credential موقت و agent enforcement با audit جدا ارزیابی شود.

**مسئول بازنگری** — تیم Security Operations و مالک محیط

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
