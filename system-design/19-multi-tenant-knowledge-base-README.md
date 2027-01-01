<div dir="rtl">

# 19 Multi Tenant Knowledge Base

[ADR-0001 — سند تصمیم معماری](19-multi-tenant-knowledge-base-ADR.md)

**سطح ۲ — متوسط و سرویس‌های سازمانی**

**سامانه پایگاه دانش چندمستاجری سازمانی**

چند شرکت در یک پلتفرم مشترک مقاله، راهنما و اسناد داخلی ایجاد می‌کنند. کارکنان تنها باید محتوای مجاز سازمان یا گروه خود را جست‌وجو کنند و نسخه‌های قبلی مقاله قابل بررسی باشد.

**Functional Requirements**

- ایجاد workspace، مقاله و نسخه ویرایش‌شده با چرخه draft/publish.
- جست‌وجوی تمام‌متن، برچسب‌ها و دسته‌بندی مقاله.
- تعریف نقش خواننده، نویسنده و مدیر، همراه محدودیت group-level.
- تاریخچه نسخه و برگشت به محتوای قبلی بدون حذف شواهد.

**Non-Functional Requirements / SLO**

- 99.9٪ دسترس‌پذیری؛ p95 جست‌وجو زیر 200ms و ثبت نسخه زیر 300ms.
- ایندکس محتوا حداکثر 10 ثانیه عقب باشد؛ لغو دسترسی حتی با ایندکس یا کش قدیمی باید در مسیر خواندن اعمال شود.

**Traffic & Capacity — Read/Write Ratio**

- Read برابر جست‌وجو یا خواندن مقاله و Write برابر نسخه محتوا یا تغییر مجوز است. میانگین R:W برابر 20:1، معادل 1,000 و 50 RPS؛ اوج 5,000 و 250.
- متوسط رکورد پایدار 5KB: `50 × 86,400 × 5,000 = 21.6 GB/day`؛ 90 روز حدود 1.944 TB منطقی است. پیوست‌ها، index متن و replica جدا هستند.
- پهنای باند payload در اوج با متوسط پاسخ مقاله و جست‌وجو 10KB برابر `5,000 × 10,000 = 50 MB/s` خروجی و با درخواست نسخه/تغییر 5KB برابر `250 × 5,000 = 1.25 MB/s` ورودی است؛ ترافیک پیوست‌ها در data plane جدا محاسبه می‌شود.

**API & Data Model**

- `POST /articles/{id}/versions`، `POST /articles/{id}/publish`، `GET /search?q=...`.
- `Workspace(tenant_id)`، `Article(tenant_id, id, visibility)`، `ArticleVersion(article_id, version, body)` و `AccessGrant(tenant_id, group_id, article_id, permission)`.

**Proposed Architecture**

- SQL با tenant_id اجباری در کلید و query، مرجع مقاله و مجوز است. ثبت نسخه و Outbox اتمیک انجام و Index Worker سند را در Search Index به‌روز می‌کند.
- Query Service فیلتر tenant و مجوز را اعمال کرده و نتایج حساس را با منبع معتبر دوباره کنترل می‌کند. کش با tenant، گروه و نسخه ACL کلیدگذاری می‌شود.

**Reliability / Security / Observability / Trade-off**

- خطای inter-tenant حتی یک نتیجه پذیرفته نیست. تست جداسازی داده، RLS یا کنترل سرویس و least privilege ضروری‌اند.
- رویدادهای قدیمی با content version رد می‌شوند؛ lag ایندکس، نرخ رد مجوز و زمان بازسازی مانیتور می‌شود.

**Technical Team Lead Follow-up:** shared database یا dedicated database؟ هزینه مدیریت و تراکم tenantهای عادی انتخاب shared را توجیه می‌کند؛ برای tenant حساس یا بسیار بزرگ مسیر dedicated با احراز نیاز و مهاجرت کنترل‌شده در نظر می‌گیریم.

[بازگشت به فهرست](README.md)

</div>
