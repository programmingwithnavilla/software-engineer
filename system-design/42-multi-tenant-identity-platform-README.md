<div dir="rtl">

# 42 Multi Tenant Identity Platform

[ADR-0001 — سند تصمیم معماری](42-multi-tenant-identity-platform-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**پلتفرم هویت و مجوز چندمستاجری — تمرکز: جداسازی Tenant، ابطال و ارزیابی مجوز**

**صورت مسئله:** چند محصول SaaS از سرویس مشترک Identity و Authorization استفاده می‌کنند. مدیر هر سازمان فقط کاربران و نقش‌های همان سازمان را اداره می‌کند و محصولات در هر درخواست باید تصمیم مجوز بگیرند.

**Functional Requirements**

- Federated sign-in و نگاشت کاربر به Tenant.
- مدیریت عضویت، RBAC/ABAC و مجوز منابع.
- تصمیم Allow/Deny براساس هویت معتبر و نسخه سیاست.
- ابطال دسترسی و audit تغییرات.

**Non-Functional Requirements / SLO**

- Availability هدف 99.99% تصمیم مجوز.
- p95 بررسی دسترسی زیر 30ms در مسیر سالم.
- اثر ابطال حساس فوری براساس نسخه authoritative؛ عملیات عمومی bounded staleness حداکثر 5 ثانیه.

**Traffic & Capacity — Read/Write Ratio**

- R = تصمیم مجوز و خواندن سیاست؛ W = تغییر عضویت/نقش/مجوز. نسبت میانگین Read:Write برابر `100:1` و در پیک `50:1` است.
- RPS میانگین: `20,000 Read + 200 Write`. RPS پیک: `100,000 Read + 2,000 Write = 102,000` عملیات در ثانیه.
- با فرض 200 رخداد یا رکورد پایدار در ثانیه و 1,600 B داده منطقی برای هر مورد، حجم روزانه `200 × 86,400 × 1,600 ≈ 27.648 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 250 B خروجی Read و 800 B ورودی Write، حدود `100,000 × 250 + 2,000 × 800 = 26.6 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 90 روز تغییرات آنلاین؛ audit مستقل بلندمدت. ویژگی بار: اکثریت ترافیک خواندن سریع و یک Tenant بزرگ با cache داغ.

**API & Data Model**

- API نمونه: `POST /authorization:check`، `POST /tenants/{id}/members`، `PATCH /tenants/{id}/roles/{roleId}`.
- داده‌ها: `Tenant(id, status)`، `Membership(tenant_id, user_id, status)`، `Role(tenant_id, role_id, version)`، `Permission(role_id, resource, action)`، `PolicyAudit(tenant_id, actor, version)`.

**Proposed Architecture**

API مدیریت در دیتابیس رابطه‌ای tenant_id را در همه قیود وارد می‌کند. سرویس تصمیم snapshot سیاست immutable را با کلید tenant/version کش می‌کند. هویت و tenant معتبر از توکن/زمینه احراز هویت می‌آید، نه پارامتر دلخواه کاربر. برای عملیات حساس نسخه جاری کنترل می‌شود و در صورت نبود سیاست معتبر Deny پیش‌فرض است.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: در Redis outage درخواست حساس از منبع authoritative یا Deny قابل تعریف استفاده می‌کند. ابطال مجوز با رویداد invalidation و بررسی نسخه در مسیر حساس اجرا می‌شود؛ TTL تنها تضمین ابطال فوری نیست.
- امنیت: جداسازی Tenant، least privilege، audit نقش و جلوگیری از privilege escalation.
- پایش و اعتبارسنجی: latency تصمیم، cache hit، نرخ Deny، زمان اثر revoke، تست cross-tenant و mutation policy.

**Technical Team Lead Follow-up:** چطور جلوی استفاده Tenant A از role متعلق به Tenant B را می‌گیری؟

پاسخ پیشنهادی: قید tenant_id در مدل/کوئری، محدودیت انتساب نقش در تراکنش و کنترل آن در تصمیم مجوز؛ cache key هم tenant-aware است.

[بازگشت به فهرست](README.md)

</div>
