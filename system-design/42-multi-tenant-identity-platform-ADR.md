<div dir="rtl">

# ADR-0001 — Tenant-scoped authorization with immutable policy snapshots

**42 — Multi Tenant Identity Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Tenant IAM و Access Policy (نقش پیشنهادی)
- **Scope** — snapshot بر tenant/version و کنترل authoritative عملیات حساس
- **Related design** — [صورت مسئله و پاسخ معماری](42-multi-tenant-identity-platform-README.md)

## 1. Context — زمینه و مسئله

چند محصول SaaS از سرویس مشترک Identity و Authorization استفاده می‌کنند. مدیر هر سازمان فقط کاربران و نقش‌های همان سازمان را اداره می‌کند و محصولات در هر درخواست باید تصمیم مجوز بگیرند.

**دامنهٔ تصمیم** — snapshot بر tenant/version و کنترل authoritative عملیات حساس

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.99% تصمیم مجوز.
- p95 بررسی دسترسی زیر 30ms در مسیر سالم.
- اثر ابطال حساس فوری براساس نسخه authoritative؛ عملیات عمومی bounded staleness حداکثر 5 ثانیه.

**فرض ظرفیت**

- R = تصمیم مجوز و خواندن سیاست؛ W = تغییر عضویت/نقش/مجوز. نسبت میانگین Read:Write برابر `100:1` و در پیک `50:1` است.
- RPS میانگین: `20,000 Read + 200 Write`. RPS پیک: `100,000 Read + 2,000 Write = 102,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «توکن tenant A با شناسه tenant B و revoke در lag» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| ACL از پارامتر tenant کاربر | API ساده | عبور مرز tenant | بررسی و کنار گذاشته شد |
| خواندن DB برای هر تصمیم | تازگی | وابستگی مسیر پرترافیک به SQL | بررسی و کنار گذاشته شد |
| snapshot بر tenant/version و کنترل authoritative عملیات حساس | جداسازی و تصمیم سریع | freshness کش و نیاز به deny در قطع منبع | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**snapshot بر tenant/version و کنترل authoritative عملیات حساس**

API مدیریت در دیتابیس رابطه‌ای tenant_id را در همه قیود وارد می‌کند. سرویس تصمیم snapshot سیاست immutable را با کلید tenant/version کش می‌کند. هویت و tenant معتبر از توکن/زمینه احراز هویت می‌آید، نه پارامتر دلخواه کاربر. برای عملیات حساس نسخه جاری کنترل می‌شود و در صورت نبود سیاست معتبر Deny پیش‌فرض است.

**قرارداد API و مدل داده**

- API نمونه: `POST /authorization:check`، `POST /tenants/{id}/members`، `PATCH /tenants/{id}/roles/{roleId}`.
- داده‌ها: `Tenant(id, status)`، `Membership(tenant_id, user_id, status)`، `Role(tenant_id, role_id, version)`، `Permission(role_id, resource, action)`، `PolicyAudit(tenant_id, actor, version)`.

**شرط صحت و مرز پذیرش**

درخواست cross-tenant و دسترسی حساس لغوشده رد شود.

**قرارداد اجرایی و مرز سازگاری**

policy snapshot با tenant، version، identity و resource scope bind شود. در عملیات حساس، proof نسخه جاری در مرز اثر لازم است. rollback نباید نقش ابطال‌شده را بدون approval تازه بازگرداند.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — جداسازی و تصمیم سریع.
- **هزینه و ریسک پذیرفته‌شده** — freshness کش و نیاز به deny در قطع منبع.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: در Redis outage درخواست حساس از منبع authoritative یا Deny قابل تعریف استفاده می‌کند. ابطال مجوز با رویداد invalidation و بررسی نسخه در مسیر حساس اجرا می‌شود؛ TTL تنها تضمین ابطال فوری نیست.
- امنیت: جداسازی Tenant، least privilege، audit نقش و جلوگیری از privilege escalation.
- پایش و اعتبارسنجی: latency تصمیم، cache hit، نرخ Deny، زمان اثر revoke، تست cross-tenant و mutation policy.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| توکن tenant A با شناسه tenant B و revoke در lag | درخواست cross-tenant و دسترسی حساس لغوشده رد شود |
| Cache tenant A ورودی resource tenant B را دریافت و registry سیاست قطع شود | deny قطعی برای cross-tenant و نتیجه حساس بدون provenance داده شود. cache با نسخه قبلی امکان bypass ندهد. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.99% تصمیم مجوز. p95 بررسی دسترسی زیر 30ms در مسیر سالم. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

دو tenant مصنوعی و مجموعه تصمیم Allow/Deny را در سایه مقایسه کنید. rollout نقش حساس پس از تست revoke lag و zero leak.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

کش را invalidate و نسخه policy سالم را با generation تازه منتشر کنید.

## 8. Review Trigger — شرایط بازنگری

هر نقص isolation یا افزایش lag policy. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](42-multi-tenant-identity-platform-README.md)

</div>
