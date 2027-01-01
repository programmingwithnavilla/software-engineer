<div dir="rtl">

# ADR-0001 — Quorum leases and resource-side fencing

**31 — Distributed Lock and Lease Coordination**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Coordination و مالکان منابع (نقش پیشنهادی)
- **Scope** — `Consensus Node` / `Lease Transition Policy`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

Workerهای چند میزبان برای منابع مشترک به lease کوتاه‌مدت، تمدید و آزادسازی نیاز دارند. worker قدیمی پس از وقفه یا قطع شبکه نباید بتواند روی منبع حفاظت‌شده بنویسد.

**مسئله تصمیم** — consensus shard و token افزایشی کنترل‌شده در مقصد

## 2. Decision Drivers — معیارهای تصمیم

- Availability write هدف 99.95% در حضور quorum. p95 acquire زیر 50ms در یک منطقه بدون contention.
- هیچ دو acquire موفق با lease فعال هم‌پوشان برای یک کلید صادر نشود. downstream token قدیمی را رد کند.
- RTO تغییر leader هدف 10s در خرابی تک replica.
- بار پیک تمرینی 6,000 Read/s برای استعلام وضعیت (linearizable) و 30,000 Write/s برای acquire/renew/release پذیرفته‌شده در log.

در این تصمیم، صحت رفتار در آزمون «مالک A مکث کند، B lease بگیرد و token جدید را در منبع نصب کند، سپس A دوباره بنویسد» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| SET NX با TTL تنها | تأخیر پایین | مالک قبلی پس از مکث ممکن است بنویسد | بررسی و کنار گذاشته شد |
| قفل محلی پروسه | ساده | میان replicaها هماهنگی ایجاد نمی‌کند | بررسی و کنار گذاشته شد |
| consensus shard و token افزایشی کنترل‌شده در مقصد | مرز linearizable برای مالکیت و جلوگیری از نویسنده قدیمی | کاهش availability در فقدان quorum و تغییر مقصدها | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**consensus shard و token افزایشی کنترل‌شده در مقصد**

API کلید را به consensus shard ثابت route می‌کند. Leader هر تغییر را از طریق quorum commit می‌کند. انتقال نسل و token durable است. کاربر lease را دوره‌ای renew می‌کند. منبع مقصد در تراکنش خود fencing token را کنترل می‌کند. مالک تازه پیش از عملیات محافظت‌شده باید token خود را در منبع ثبت کند. برای منع هر نوشتن پس از انقضای lease حتی پیش از نصب token جدید، مقصد باید اعتبار lease را نیز با سازوکار سازگار و قابل اتکا بررسی کند. برای کلید واحد، ترتیب توسط یک shard authoritative تعیین می‌شود.

**قیدهای داده و قرارداد یکپارچه‌سازی**

ERD مدل منطقی state machine است، نه الزام SQL. token برای یک key پس از انقضا بازنشانی نمی‌شود. RESOURCE_FENCE در سامانه مقصد مستقل و به‌صورت اتمیک با اثر نهایی کنترل می‌شود.

`POST /locks/{key}:acquire` با request_id، `POST /locks/{key}:renew`، `POST /locks/{key}:release`، `GET /locks/{key}`. conflict برای دارنده دیگر.

**شرط صحت و مرز پذیرش**

مقصد درخواست token قدیمی را رد کند.

**قرارداد اجرایی و مرز سازگاری**

مرجع زمان expiry و انتقال term در consensus باید در مدل خرابی تعریف شود. اگر clock drift از فرض مجاز فراتر رفت، اعطای مالکیت جدید تا احراز شرایط safe متوقف شود. در واگذاری مالکیت، token بالاتر باید در مقصد اتمیک نصب شود؛ عملیات مالک قدیمی پس از نصب رد می‌شوند. کنترل اعتبار زمانی lease در صورت نیاز به منع نوشتن قبل از نصب token تازه نیز لازم است.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — مرز linearizable برای مالکیت و جلوگیری از نویسنده قدیمی.
- **هزینه و ریسک پذیرفته‌شده** — کاهش availability در فقدان quorum و تغییر مقصدها.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | در minority partition عملیات write جدید fail شود. بعد از leader election، lease expiration با semantics زمان تعریف‌شده و حفظ safety ادامه یابد. pause طولانی worker توسط downstream fencing مهار شود. |
| Security / Privacy | احراز هویت service، namespace isolation و محدودیت TTL/key. token برای کنترل ترتیب است و باید همراه با مجوز منبع اعتبارسنجی شود. |
| Observability / Testing | quorum health، leader election، renew latency، contention و stale token rejects. تست pause worker، partition شبکه و clock skew. |
| Scalability / Trade-off | واگذاری فوری در partition باعث ضعیف شدن تضمین اختصاصی قفل می‌شود. در این طراحی availability write تابع quorum است و تنها برای عملیات واقعاً نیازمند lock استفاده می‌شود. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| مالک A مکث کند، B lease بگیرد و token بالاتر را در منبع ثبت کند، سپس A دوباره بنویسد | مقصد درخواست token قدیمی را رد کند |
| Leader commit انجام دهد و قبل از پاسخ بمیرد، سپس retry acquire با همان operation ID برسد | فقط نتیجه همان acquire یا وضعیت قطعی آن برگردد. token تازه برای retry عملیات قبلی بدون ثبت نتیجه ایجاد نشود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability write هدف 99.95% در حضور quorum. p95 acquire زیر 50ms در یک منطقه بدون contention. هیچ دو acquire موفق با lease فعال هم‌پوشان برای یک کلید صادر نشود. downstream token قدیمی را رد کند. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

سرویس lock با SDK استاندارد و مثال fencing به تیم‌ها عرضه شود. ابتدا تست fault injection و سپس workloadهای غیرحساس.

نمونه مقصدی با RESOURCE_FENCE و fault injection روی minority، pause و clock skew انتخاب کنید. هیچ workload حساس پیش از تأیید rejection token قدیمی وارد rollout نشود.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

اعطای lease تازه را متوقف، منتظر انقضا یا revoke قطعی بمانید و epoch را حفظ کنید.

## 8. Review Trigger — شرایط بازنگری

رشد تأخیر quorum یا مقصد فاقد fencing. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
