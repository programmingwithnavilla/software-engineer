<div dir="rtl">

# ADR-0001 — Versioned control-plane snapshots with autonomous proxies

**سامانه** — 50 / Service Mesh Control Plane

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Networking Platform و Security
- **Scope** — Policy Compiler / Policy Validator
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

سرویس‌های زیاد به policy مسیریابی، timeout، circuit breaking و identity سرویس نیاز دارند. کنترل‌پلین باید snapshot سازگار منتشر کند و data plane در قطعی کنترل‌پلین سالم بماند.

**مسئله تصمیم**

proxy فقط snapshot کامل و سازگار را atomically activate کند. سیاست دسترسی tenant cross-boundary غیرمجاز منتشر نشود.

**فرض بار و اهداف**

- 150,000 اتصال watch proxy و 2,000 تغییر endpoint/s. هر update متوسط 1 KB برای 10,000 subscriber حدود 10 MB fan-out.
- Availability control snapshot هدف 99.95%. p99 انتشار تغییر سالم زیر 5s. قطع Control Plane درخواست proxyهای دارای snapshot معتبر را متوقف نکند.

**خارج از محدوده**

تولید قابلیت application و autoscaling compute در scope service mesh نیست.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | proxy فقط snapshot کامل و سازگار را atomically activate کند. سیاست دسترسی tenant cross-boundary غیرمجاز منتشر نشود. |
| Performance & Scale | 150,000 اتصال watch proxy و 2,000 تغییر endpoint/s. هر update متوسط 1 KB برای 10,000 subscriber حدود 10 MB fan-out. Availability control snapshot هدف 99.95%. p99 انتشار تغییر سالم زیر 5s. قطع Control Plane درخواست proxyهای دارای snapshot معتبر را متوقف نکند. |
| Operability & Recovery | اگر proxy snapshot تازه را NACK کند، آخرین snapshot سالم را نگه می‌دارد. controller خطا را ثبت و rollout cohort را pause می‌کند. |
| Security & Audit | mTLS control channel، ACL service identity، عدم قراردادن credential بلندمدت در snapshot و audit انتشار. |
| Data integrity | endpoint/policy graph از revision مشخص، generation افزایشی. NACK snapshot قدیمی را فعال نگه دارد. nonce به version/policy scope مرتبط است. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Proxy query per request | policy کاملاً تازه | وابستگی latency/availability هر درخواست به کنترل‌پلین | بررسی شد |
| Push جزءبه‌جزء بدون ورژن مشترک | حجم کم تغییر | ناسازگاری route و cluster در وسط تغییر | بررسی شد |
| Snapshot versioned و atomic apply | data plane مستقل و rollback قابل کنترل | هزینه watch state و fan-out | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Snapshot versioned و atomic apply**

- desired state نسخه‌دار را از registry و policy compile کنید.
- snapshot تنها پس از validation reference و authorization فعال شود.
- proxy ACK/NACK داشته باشد و آخرین snapshot مجاز را نگه دارد. rollback generation جدید منتشر کند.

**قرارداد اجرایی و مرز سازگاری**

ACK باید به proxy identity، generation و digest snapshot وابسته باشد. snapshot ناقص یا NACK به اجرای نسخه قبلی منجر شود و rollout برای cohortهای فاقد ACK معتبر متوقف بماند. سیاست revoked را نباید به صرف rollback محتوایی دوباره فعال کرد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- استقلال مسیر سرویس از Control Plane و rollout قابل مشاهده.

**هزینه و ریسک پذیرفته‌شده**

- snapshot stale در قطعی و توزیع گسترده باید با freshness budget مدیریت شوند.

**کنترل ریسک عملیاتی**

- ACK lag، NACK reason، stale proxy count، compile latency و rollout error rate.
- اگر proxy snapshot تازه را NACK کند، آخرین snapshot سالم را نگه می‌دارد. controller خطا را ثبت و rollout cohort را pause می‌کند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| invalid cluster | proxy NACK بدهد و snapshot جاری باقی بماند. |
| control outage | request path سالم با snapshot معتبر ادامه یابد. |
| fan-out | 150k watch با p99 update ≤5s. |
| ACK دیرهنگام نسل ۱۰ بعد از NACK نسل ۱۱ | کنترل‌پلین وضعیت proxy را به‌اشتباه روی ۱۱ موفق نبیند و rollback snapshot معتبر با generation تازه انجام شود. |
| Fan-out هنگام نوسان endpoint | ۱۵۰ هزار اتصال watch و ۲ هزار تغییر endpoint/s با p99 انتشار سالم کمتر از ۵s؛ قطع control plane نباید درخواست proxy دارای snapshot معتبر را متوقف کند. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تست shadow compile، canary روی namespace کوچک، بررسی error و latency و افزایش cohort.

**معیار عبور rollout**

پیش از گسترش namespace، درصد ACK معتبر، NACKهای علت‌دار و نرخ خطای data plane در cohort canary با baseline مقایسه شود.

**Rollback / Recovery**

محتوای snapshot سالم قبلی با generation جدید منتشر شود. ACK coverage و error rate قبل از ادامه کنترل شوند.

## 8. Review Trigger — شرایط بازنگری

اگر policy حساس باید revoke آنی شود، مسیر validation authoritative جدا برای آن کلاس تعریف شود.

**مسئول بازنگری** — تیم Networking Platform و Security

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
