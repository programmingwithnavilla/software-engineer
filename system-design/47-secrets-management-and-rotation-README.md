<div dir="rtl">

# 47 Secrets Management and Rotation

[ADR-0001 — سند تصمیم معماری](47-secrets-management-and-rotation-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**مدیریت رازها و چرخش کلید سازمانی — تمرکز: امنیت، نسخه‌بندی و چرخه Rotation**

**صورت مسئله:** هزاران workload برای دسترسی به دیتابیس و سرویس بیرونی به credential نیاز دارند. سامانه مرکزی صدور، دریافت، لغو و چرخش credential را مدیریت می‌کند و هر workload فقط رازهای مجاز خودش را می‌بیند.

**Functional Requirements**

- ثبت مرجع راز، نسخه و سیاست دسترسی workload.
- صدور credential محدود و انقضادار یا خواندن نسخه مجاز.
- چرخش نسخه و rollback کنترل‌شده.
- ثبت audit دسترسی و لغو دسترسی در حادثه.

**Non-Functional Requirements / SLO**

- Availability هدف 99.99% مسیر دریافت راز.
- p95 دریافت راز مجاز زیر 50ms؛ rotation مستقل از مسیر read.
- عدم افشای متن راز در log یا audit؛ سیاست ابطال حداکثر 60 ثانیه برای عملیات تعریف‌شده.

**Traffic & Capacity — Read/Write Ratio**

- R = اخذ credential یا نسخه راز مجاز؛ W = ایجاد/چرخش/لغو سیاست و نسخه. نسبت میانگین Read:Write برابر `100:1` و در پیک `40:1` است.
- RPS میانگین: `10,000 Read + 100 Write`. RPS پیک: `40,000 Read + 1,000 Write = 41,000` عملیات در ثانیه.
- با فرض 10,100 رخداد یا رکورد پایدار در ثانیه و 300 B داده منطقی برای هر مورد، حجم روزانه `10,100 × 86,400 × 300 ≈ 261.792 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload غالب شبکه در پیک با فرض 800 B خروجی Read و 1,000 B ورودی Write، حدود `40,000 × 800 + 1,000 × 1,000 = 33 MB/s` است؛ overhead پروتکل و fan-out در آن لحاظ نشده‌اند.
- نگهداری: 90 روز audit آنلاین؛ ciphertext نسخه‌ها طبق rotation policy. ویژگی بار: هر read در audit ثبت فرض شده و حجم audit از تغییرات راز بیشتر است.

**API & Data Model**

- API نمونه: `GET /secrets/{ref} (workload identity)`، `POST /secrets/{ref}:rotate`، `POST /credentials/{id}:revoke`.
- داده‌ها: `SecretRef(id, tenant, policy_id)`، `SecretVersion(secret_id, version, ciphertext_ref, state)`، `AccessPolicy(subject, scope, version)`، `CredentialLease(id, subject, expires_at)`، `SecretAudit(subject, secret_ref, action, result)`.

**Proposed Architecture**

Workload Identity بدون کلید بلندمدت، درخواست را به Control/Data Plane معرفی می‌کند. ciphertext در مخزن رمزنگاری‌شده و کلیدهای اصلی در KMS/HSM نگهداری می‌شوند. Rotation Worker نسخه تازه ایجاد کرده، مصرف‌کنندگان را migrate می‌کند و نسخه قدیمی را پس از مشاهده موفقیت و grace period لغو می‌کند. Audit مرجع راز را ذخیره می‌کند، نه متن آن.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: اگر پلتفرم رازها قطع شود، credential فعال دارای TTL محدود طبق سیاست می‌تواند موقتاً قابل استفاده باشد؛ صدور/لغو حساس بدون وضعیت معتبر انجام نمی‌شود. rollback نسخه باید به سیاست امنیتی و آسیب‌دیدگی credential توجه کند.
- امنیت: mTLS/workload identity، least privilege، encryption envelope، جداسازی KMS و audit تغییرناپذیر.
- پایش و اعتبارسنجی: نرخ دسترسی ردشده، عمر credential، لغو ناموفق و پوشش rotation؛ آزمون workload غیرمجاز و رخداد افشای credential.

**Technical Team Lead Follow-up:** آیا cache کردن credential بدون زمان انقضا قابل دفاع است؟

پاسخ پیشنهادی: خیر. کش/lease باید انقضا، دامنه محدود و سیاست ابطال داشته باشد تا شکست Control Plane باعث credential دائم نشود.

[بازگشت به فهرست](README.md)

</div>
