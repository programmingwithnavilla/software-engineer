<div dir="rtl">

# ADR-0001 — Workload identity and staged secret rotation

**47 — Secrets Management and Rotation**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Secrets Platform و Security (نقش پیشنهادی)
- **Scope** — رمزگذاری KMS، هویت workload و rotation مرحله‌ای
- **Related design** — [صورت مسئله و پاسخ معماری](47-secrets-management-and-rotation-README.md)

## 1. Context — زمینه و مسئله

هزاران workload برای دسترسی به دیتابیس و سرویس بیرونی به credential نیاز دارند. سامانه مرکزی صدور، دریافت، لغو و چرخش credential را مدیریت می‌کند و هر workload فقط رازهای مجاز خودش را می‌بیند.

**دامنهٔ تصمیم** — رمزگذاری KMS، هویت workload و rotation مرحله‌ای

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.99% مسیر دریافت راز.
- p95 دریافت راز مجاز زیر 50ms؛ rotation مستقل از مسیر read.
- عدم افشای متن راز در log یا audit؛ سیاست ابطال حداکثر 60 ثانیه برای عملیات تعریف‌شده.

**فرض ظرفیت**

- R = اخذ credential یا نسخه راز مجاز؛ W = ایجاد/چرخش/لغو سیاست و نسخه. نسبت میانگین Read:Write برابر `100:1` و در پیک `40:1` است.
- RPS میانگین: `10,000 Read + 100 Write`. RPS پیک: `40,000 Read + 1,000 Write = 41,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «مصرف‌کننده قدیمی در میانه rotation و قطع KMS» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| کلید ثابت در config برنامه | راه‌اندازی ساده | نشت و چرخش انبوه دشوار | بررسی و کنار گذاشته شد |
| revoke فوری نسخه قدیمی پیش از مهاجرت | پنجره خطر کمتر | وابستگی‌های آماده‌نشده قطع می‌شوند | بررسی و کنار گذاشته شد |
| رمزگذاری KMS، هویت workload و rotation مرحله‌ای | ردیابی و دسترسی محدود | مدیریت overlap و ابطال بیرونی | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**رمزگذاری KMS، هویت workload و rotation مرحله‌ای**

Workload Identity بدون کلید بلندمدت، درخواست را به Control/Data Plane معرفی می‌کند. ciphertext در مخزن رمزنگاری‌شده و کلیدهای اصلی در KMS/HSM نگهداری می‌شوند. Rotation Worker نسخه تازه ایجاد کرده، مصرف‌کنندگان را migrate می‌کند و نسخه قدیمی را پس از مشاهده موفقیت و grace period لغو می‌کند. Audit مرجع راز را ذخیره می‌کند، نه متن آن.

**قرارداد API و مدل داده**

- API نمونه: `GET /secrets/{ref} (workload identity)`، `POST /secrets/{ref}:rotate`، `POST /credentials/{id}:revoke`.
- داده‌ها: `SecretRef(id, tenant, policy_id)`، `SecretVersion(secret_id, version, ciphertext_ref, state)`، `AccessPolicy(subject, scope, version)`، `CredentialLease(id, subject, expires_at)`، `SecretAudit(subject, secret_ref, action, result)`.

**شرط صحت و مرز پذیرش**

راز در log ظاهر نشود، نسخه مجاز تا grace کار کند و پس از revoke طبق قرارداد رد شود.

**قرارداد اجرایی و مرز سازگاری**

credential version به workload و policy revision bind شود. revoke نسخه قدیمی فقط بعد از پایان grace یا فعال‌شدن نسخه جدید طبق سیاست ممکن است. نسخه compromise شده حتی در rollback دوباره مجاز نمی‌شود.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — ردیابی و دسترسی محدود.
- **هزینه و ریسک پذیرفته‌شده** — مدیریت overlap و ابطال بیرونی.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: اگر پلتفرم رازها قطع شود، credential فعال دارای TTL محدود طبق سیاست می‌تواند موقتاً قابل استفاده باشد؛ صدور/لغو حساس بدون وضعیت معتبر انجام نمی‌شود. rollback نسخه باید به سیاست امنیتی و آسیب‌دیدگی credential توجه کند.
- امنیت: mTLS/workload identity، least privilege، encryption envelope، جداسازی KMS و audit تغییرناپذیر.
- پایش و اعتبارسنجی: نرخ دسترسی ردشده، عمر credential، لغو ناموفق و پوشش rotation؛ آزمون workload غیرمجاز و رخداد افشای credential.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| مصرف‌کننده قدیمی در میانه rotation و قطع KMS | راز در log ظاهر نشود، نسخه مجاز تا grace کار کند و پس از revoke طبق قرارداد رد شود |
| Worker چرخش بعد از صدور credential جدید و پیش از ثبت metadata crash کند | همان target credential شناسایی و تعیین تکلیف شود. credential یتیم بی‌محدودیت باقی نماند و plaintext در audit دیده نشود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.99% مسیر دریافت راز. p95 دریافت راز مجاز زیر 50ms؛ rotation مستقل از مسیر read. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا role محدود و workload آزمایشی با rotation دو نسخه و قطع KMS اجرا کنید. expiry/revoke drill و بازیابی رمزگشایی شرط گسترش.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

اگر نسخه قبلی هنوز مجاز و سالم است مصرف‌کننده را به آن منتقل کنید. نسخه compromise شده مجدداً فعال نشود.

## 8. Review Trigger — شرایط بازنگری

افزایش خطای credential یا تأخیر revoke. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](47-secrets-management-and-rotation-README.md)

</div>
