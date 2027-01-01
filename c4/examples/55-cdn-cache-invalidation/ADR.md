<div dir="rtl">

# ADR-0001 — Versioned purge with edge-local guard and origin coalescing

**سامانه** — 55 / CDN Cache Invalidation Platform

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Edge Platform و مالک origin
- **Scope** — Edge Cache Node / Cache Generation Guard
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

سایت‌ها محتوای cacheable را در Edge چند منطقه منتشر می‌کنند. تغییر محتوا باید ابطال محدود به path/key/tag داشته باشد و origin از cache miss storm محافظت شود.

**مسئله تصمیم**

edge پس از پردازش purge generation نباید نسخه invalidate‌شده را دوباره serve کند.

**فرض بار و اهداف**

- 2M GET/s جهانی، 1,000 purge/s پیک. hit ratio هدف 98%، در حالت steady حدود 40k origin GET/s.
- p95 edge hit زیر 25ms نزدیک کاربر. p99 purge در edge متصل زیر 10s. Availability edge هدف 99.99%.

**خارج از محدوده**

طراحی origin application و cacheability محتوای حساس بر عهده مالک origin است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | edge پس از پردازش purge generation نباید نسخه invalidate‌شده را دوباره serve کند. |
| Performance & Scale | 2M GET/s جهانی، 1,000 purge/s پیک. hit ratio هدف 98%، در حالت steady حدود 40k origin GET/s. p95 edge hit زیر 25ms نزدیک کاربر. p99 purge در edge متصل زیر 10s. Availability edge هدف 99.99%. |
| Operability & Recovery | اگر regional edge قطع باشد، purge ack pending می‌ماند. هنگام reconnect نسل missing را با snapshot sync می‌گیرد و cache stale طبق policy bypass می‌شود. |
| Security & Audit | origin access scoped، purge ACL zone، جلوگیری cache poisoning و key confusion، TLS. |
| Data integrity | purge generation per zone صعودی و selector scope معتبر. fill با fetching epoch قدیمی پس از purge رد شود. cache key شامل vary مجاز. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| TTL تنها | ساده و کم‌هزینه | تغییر فوری تا TTL اعمال نمی‌شود | بررسی شد |
| Global flush همه zoneها | ابطال سریع عمومی | miss storm و اثر زیاد روی origin | بررسی شد |
| Scoped generation purge + coalescing | کنترل blast radius و race fix | state generation و ack tracking | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Scoped generation purge + coalescing**

- purge request selector و generation در control commit شود.
- edge tombstone را قبل از ack اعمال کند. fetch شروع‌شده قبل از generation حق ذخیره مقدار قدیمی ندارد.
- miss هم‌زمان یک key coalesce و origin rate-limit شود. unconnected edge طبق staleness policy رفتار کند.

**قرارداد اجرایی و مرز سازگاری**

ACK purge هر edge تنها پس از ثبت generation یا tombstone محلی معتبر است. coverage به edgeهای متصل و policy edge جداشده تفکیک شود. در purge محتوای حساس، سقف TTL و bypass سیاست امنیتی باید مانع سرو محتوای نامجاز شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- ابطال دقیق با کاهش origin overload.

**هزینه و ریسک پذیرفته‌شده**

- tag index و tombstone حافظه می‌گیرند. latency جهانی و edge disconnected محدودیت دارد.

**کنترل ریسک عملیاتی**

- purge lag و uncovered edge، origin burst، hit ratio، stale fill reject و error per region.
- اگر regional edge قطع باشد، purge ack pending می‌ماند. هنگام reconnect نسل missing را با snapshot sync می‌گیرد و cache stale طبق policy bypass می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| fill vs purge | fill قدیمی پس از purge ذخیره نشود. |
| regional disconnect | edge به صورت policy stale یا bypass محدود رفتار کند. |
| origin burst | purge محبوب باعث عبور rate budget نشود. |
| edge بعد از قطع شبکه با fill قدیمی reconnect شود | purge generation جدید قبل از اجازه سرو cache اعمال شود؛ selector حساس از مسیر مجاز origin خوانده شود یا رد گردد. |
| Purge پرترافیک هم‌زمان با بازخوانی origin | در ۲ میلیون GET/s و ۱۰۰۰ purge/s، p95 edge hit کمتر از ۲۵ms و p99 purge edge متصل کمتر از ۱۰s باشد. hit ratio و origin budget ثبت شوند. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

canary zone و edge، سنجش coverage و origin load، سپس rollout regional. purge اشتباه با fetch تازه و policy نسخه جدید اصلاح شود.

**معیار عبور rollout**

پیش از rollout region بعدی، coverage purge و سقف فشار origin در آزمون hot-key و edge disconnected رعایت شود.

**Rollback / Recovery**

policy قبلی با generation جدید فعال شود. محتوای درست دوباره از origin fetch شود. purge انجام‌شده به‌صورت خودکار احیا نمی‌شود.

## 8. Review Trigger — شرایط بازنگری

اگر purge فوری معنای قراردادی دارد، edge stale خارج از مسیر شود و availability trade-off ثبت گردد.

**مسئول بازنگری** — تیم Edge Platform و مالک origin

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
