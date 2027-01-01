<div dir="rtl">

# ADR-0001 — Digest-bound offline assessment with fresh admission checks

**سامانه** — 53 / Software Supply Chain Attestation

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Supply Chain Security و Release Engineering
- **Scope** — Assessment Worker / Admission Policy Engine
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

سازمان قبل از deploy artifact باید provenance امضاشده، dependency و نتیجه بررسی policy را بر digest ثابت ارزیابی کند.

**مسئله تصمیم**

decision فقط برای digest، policy version و evidence hash همان artifact معتبر است.

**فرض بار و اهداف**

- 100,000 artifact/day و پیک 5,000 admission check/s. به‌روزرسانی vulnerability feed موجب موج ارزیابی مجدد.
- p95 check cache گرم زیر 100ms. p99 assessment جدید زیر 2min برای SBOM تا 10k dependency. Availability admission هدف 99.95%.

**خارج از محدوده**

اصلاح vulnerability dependency و build artifact بر عهده تیم تولیدکننده است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | decision فقط برای digest، policy version و evidence hash همان artifact معتبر است. |
| Performance & Scale | 100,000 artifact/day و پیک 5,000 admission check/s. به‌روزرسانی vulnerability feed موجب موج ارزیابی مجدد. p95 check cache گرم زیر 100ms. p99 assessment جدید زیر 2min برای SBOM تا 10k dependency. Availability admission هدف 99.95%. |
| Operability & Recovery | اگر risk feed عقب افتاده باشد، admission طبق freshness policy تصمیم را pending یا deny می‌کند. re-assessment برای digest صف می‌شود. |
| Security & Audit | trust root و signing identity کنترل‌شده، waiver دو نقش، SBOM ACL و artifact digest از admission caller معتبر. |
| Data integrity | unique بر artifact digest و policy/evidence/risk version برای assessment. اعتبار decision با تغییر policy یا expiry بررسی شود. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| اعتماد به tag یا نام image | سریع و ساده | tag mutable و evidence غیرمرتبط | بررسی شد |
| Full SBOM scan در هر deploy | داده کاملاً تازه | latency بالا و وابستگی به feed | بررسی شد |
| Assessment نسخه‌دار و check سبک بر digest | latency قابل کنترل و audit | freshness و invalidation decision | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Assessment نسخه‌دار و check سبک بر digest**

- verify امضا و digest قبل از assessment. policy و risk feed نسخه‌دار pin شوند.
- decision immutable بر digest و evidence ذخیره شود.
- Admission API freshness و policy active را authoritative بررسی کند و decision نامعتبر را pending/reject سازد.

**قرارداد اجرایی و مرز سازگاری**

assessment باید digest artifact، نسخه policy، هویت signer و snapshot شواهد امنیتی را bind کند. از tag mutable برای admission استفاده نشود. stale risk feed تنها با waiver مصوب، محدود و قابل بررسی قابل پذیرش است.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- gate سریع با شواهد بازتولیدپذیر.

**هزینه و ریسک پذیرفته‌شده**

- تغییر feed ممکن است موج re-evaluation بسازد. waiver expiry باید در check لحاظ شود.

**کنترل ریسک عملیاتی**

- unverified provenance، stale decision، waiver expiry، feed lag و gate denial reasons.
- اگر risk feed عقب افتاده باشد، admission طبق freshness policy تصمیم را pending یا deny می‌کند. re-assessment برای digest صف می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| artifact mismatch | evidence digest دیگر رد شود. |
| policy change | decision قدیمی برای policy تازه استفاده نشود. |
| peak | 5k check/s p95 ≤100ms با cache معتبر. |
| tag بعد از ساخت attestation به digest دیگری اشاره کند | admission برای digest جدید assessment معتبر مستقل بخواهد و از نتیجه قبلی استفاده نکند. |
| موج تغییر vulnerability feed | در پیک ۵ هزار admission check/s، p95 check با cache گرم کمتر از ۱۰۰ms و p99 assessment برای SBOM تا ۱۰ هزار dependency کمتر از ۲ دقیقه باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا گزارش shadow کنار deploy، review false denial، سپس enforce روی namespace کم‌ریسک و افزایش policy coverage.

**معیار عبور rollout**

نتایج shadow بر digestهای سالم/ناسازگار و signer نامعتبر با تیم امنیت تطبیق و موارد false denial علت‌دار پیش از enforcement بررسی شوند.

**Rollback / Recovery**

enforcement cohort را به policy نسخه قبلی مورد تأیید برگردانید. waiver جدید scoped و time-bound باشد و audit قبلی محفوظ.

## 8. Review Trigger — شرایط بازنگری

اگر feed freshness یا امضا قابل اعتماد نیست، policy حساس fail-closed و مسیر remediation تعریف شود.

**مسئول بازنگری** — تیم Supply Chain Security و Release Engineering

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
