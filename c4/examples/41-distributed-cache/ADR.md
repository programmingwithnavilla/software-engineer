<div dir="rtl">

# ADR-0001 — Versioned cache-aside with tombstones

**سامانه** — 41 / Distributed Cache Platform

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Platform Cache و مالک داده هر سرویس
- **Scope** — Cache Router / Version Guard
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

چند سرویس سازمانی داده‌های پرتکرار را از cache مشترک می‌خوانند. سامانه باید انقضا، invalidation نسخه‌دار، جابه‌جایی shard و فشار کلیدهای داغ را مدیریت کند.

**مسئله تصمیم**

نسخه قدیمی نمی‌تواند مقدار جدیدتر یا tombstone فعال را overwrite کند. cache مرجع قطعی داده کسب‌وکار نیست.

**فرض بار و اهداف**

- 250,000 GET/s و 35,000 SET/Invalidate/s در پیک. با payload میانگین 2 KB، ترافیک Read حدود 500 MB/s است.
- p99 GET hit زیر 4ms در منطقه. Availability مسیر cache هدف 99.99%. p99 انتشار invalidation زیر 2s.

**خارج از محدوده**

منطق ذخیره authoritative و consistency دیتابیس کسب‌وکار خارج از محدوده cache است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | نسخه قدیمی نمی‌تواند مقدار جدیدتر یا tombstone فعال را overwrite کند. cache مرجع قطعی داده کسب‌وکار نیست. |
| Performance & Scale | 250,000 GET/s و 35,000 SET/Invalidate/s در پیک. با payload میانگین 2 KB، ترافیک Read حدود 500 MB/s است. p99 GET hit زیر 4ms در منطقه. Availability مسیر cache هدف 99.99%. p99 انتشار invalidation زیر 2s. |
| Operability & Recovery | هنگام سقوط shard، Router epoch را refresh می‌کند. در miss از منبع طبق budget خوانده می‌شود و fill قدیمی با tombstone/version رد می‌شود. |
| Security & Audit | ACL namespace و سقف payload، حذف داده شخصی از key و log، secret اختصاصی اتصال. |
| Data integrity | CAS نسخه منبع، tombstone با TTL متناسب با حداکثر lateness، key prefix tenant و fencing ownership. CACHE_ENTRY مدل منطقی حافظه است. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Write-through synchronous | read-after-write ساده‌تر | وابسته شدن write کسب‌وکار به cache و خرابی آن | بررسی شد |
| Cache-aside با حذف ساده | پیاده‌سازی آسان و latency کم | race میان read و delete می‌تواند مقدار کهنه را بازگرداند | بررسی شد |
| Cache-aside نسخه‌دار با tombstone | مقایسه نسخه و replay قابل کنترل | حافظه metadata و وابستگی به version معتبر | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Cache-aside نسخه‌دار با tombstone**

- پذیرش GET مستقل از منبع و fill با sourceVersion در اسکریپت اتمیک. رویداد commit از CDC به tombstone نسخه‌دار تبدیل شود.
- در migration epoch جدید تنها پس از آماده‌بودن destination فعال شود. write با epoch نامعتبر retry شود.
- hot-key با request coalescing و budget tenant مدیریت شود.

**قرارداد اجرایی و مرز سازگاری**

Tombstone باید دست‌کم تا پایان بازه رویدادهای احتمالی دیررس و fillهای در حال اجرا باقی بماند. اگر version guard حذف شده باشد، fill باید نسخه معتبر source را مجدداً اثبات کند. Cache miss ناشی از migration مجوز bypass سهمیه tenant نیست.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- کاهش فشار منبع و حذف race stale-fill در محدوده version.

**هزینه و ریسک پذیرفته‌شده**

- دوره tombstone، CDC lag و انتقال shard هزینه حافظه و پیچیدگی دارند.

**کنترل ریسک عملیاتی**

- p99 hit/miss، eviction rate، hot key saturation، invalidation lag و stale-fill reject.
- هنگام سقوط shard، Router epoch را refresh می‌کند. در miss از منبع طبق budget خوانده می‌شود و fill قدیمی با tombstone/version رد می‌شود.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| race fill/invalidate | نسخه 12 پس از tombstone 13 رد شود. |
| shard migration | قطع owner قدیمی باعث پذیرش write با epoch قدیمی نشود. |
| peak load | 250k hit/s با p99 ≤ 4ms و بدون عبور budget tenant. |
| GC tombstone در زمان replay قدیمی | نسخه قدیمی پس از GC نیز فعال نشود؛ fill بدون اثبات نسخه معتبر متوقف یا دوباره خوانده شود. |
| بار ترکیبی hit و invalidation | در ۲۵۰ هزار GET و ۳۵ هزار SET/Invalidate در ثانیه، p99 نشر invalidation در منطقه کمتر از ۲s و p99 hit کمتر از ۴ms باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا namespace غیرحساس، shadow invalidation و مقایسه version. migration با canary shard و بازگشت epoch از طریق نسخه جدید.

**معیار عبور rollout**

قبل از انتقال shard بعد، stale fill و stale epoch در shadow صفر و p99 hit در بار هدف بخش ۲ برقرار باشد.

**Rollback / Recovery**

برای rollback route mapping نسخه جدید به shard سالم منتشر شود. cache نامعتبر invalidation و rebuild شود. write authoritative منبع مستقل است.

## 8. Review Trigger — شرایط بازنگری

اگر منبع نسخه monotonic یا CDC قابل اعتماد ندارد، قرارداد منبع اصلاح یا TTL محدود با stale-budget پذیرفته شود.

**مسئول بازنگری** — تیم Platform Cache و مالک داده هر سرویس

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
