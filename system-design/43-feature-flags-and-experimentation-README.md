<div dir="rtl">

# 43 Feature Flags and Experimentation

[ADR-0001 — سند تصمیم معماری](43-feature-flags-and-experimentation-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**سامانه Feature Flag و آزمایش A/B — تمرکز: Control Plane در برابر Data Plane**

**صورت مسئله:** سرویس‌های متعدد باید قابلیت‌ها را با rollout درصدی و گروه‌بندی کاربران فعال کنند. انتشار تدریجی باید بدون استقرار محصولات انجام شود، rollback سریع داشته باشد و نتیجه آزمایش قابل اندازه‌گیری باشد.

**Functional Requirements**

- تعریف Flag، محیط، شرط هدف‌گیری و default.
- انتشار snapshot نسخه‌دار و rollback.
- ارزیابی پایدار بر اساس شناسه کاربر و نسخه Flag.
- ثبت exposure/metric برای آزمایش و مشاهده گزارش.

**Non-Functional Requirements / SLO**

- Availability هدف 99.99% توزیع snapshot.
- ارزیابی محلی SDK در p95 کمتر از 1ms؛ انتشار تغییر در p95 زیر 3 ثانیه.
- قطعی Control Plane نباید محصول را از کار بیندازد.

**Traffic & Capacity — Read/Write Ratio**

- R = دریافت snapshot یا ارزیابی Flag (شمارش ارزیابی SDK)؛ W = ثبت exposure/metric یا تغییر Flag. نسبت میانگین Read:Write برابر `20:1` و در پیک `15:1` است.
- RPS میانگین: `80,000 Read + 4,000 Write`. RPS پیک: `300,000 Read + 20,000 Write = 320,000` عملیات در ثانیه.
- با فرض 4,000 رخداد یا رکورد پایدار در ثانیه و 350 B داده منطقی برای هر مورد، حجم روزانه `4,000 × 86,400 × 350 ≈ 120.96 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- ارزیابی محلی SDK ترافیک شبکه نیست. با فرض 2,000 دریافت snapshot/s در اوج و 10 KB در هر پاسخ، دریافت نسخه‌ها حدود 20 MB/s است. 20,000 رویداد/s × 250 B حدود 5 MB/s ورودی دارد؛ مجموع payload تقریباً 25 MB/s است.
- نگهداری: 30 روز exposure آنلاین؛ نسخه سیاست و گزارش تجمیعی طولانی‌تر. ویژگی بار: ارزیابی‌ها عمدتاً محلی‌اند؛ شبکه فقط برای snapshot و داده آزمایش مصرف می‌شود.

**API & Data Model**

- API نمونه: `POST /flags/{key}/versions`، `GET /sdk/snapshots?environment=...`، `POST /experiments/events:batch`.
- داده‌ها: `FeatureFlag(environment, key, default)`، `PolicyVersion(flag_id, version, snapshot_hash)`، `ExperimentAssignment(experiment_id, subject_hash, variant)`، `ExposureEvent(event_id, experiment_id, variant, timestamp)`.

**Proposed Architecture**

Control Plane سیاست‌ها را نسخه‌دار در DB ثبت می‌کند. Distribution API snapshot کامل/افزایشی را به SDK تحویل می‌دهد؛ ارزیابی محلی با stable hash از کلید آزمایش و subject انجام می‌شود. exposure با تعداد محدود یا batch در مسیر Kafka/analytics می‌رود. rollback سیاست قبلی را به‌عنوان نسخه انتشار جدید فعال می‌کند.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: اگر SDK شبکه ندارد، snapshot معتبر اخیر یا default تعریف‌شده استفاده می‌شود. شکاف نسخه با full refresh رفع می‌شود؛ تغییر تقسیم درصدی یک آزمایش باید اثر بر assignment و تحلیل را مشخص کند.
- امنیت: کلید SDK محدود به محیط، مجوز انتشار مدیر و عدم قراردادن داده حساس در قواعد عمومی.
- پایش و اعتبارسنجی: زمان انتشار نسخه، SDK stale، mismatch assignment و drop exposure؛ تست rollback، قطع شبکه و توزیع درصدی.

**Technical Team Lead Follow-up:** چرا هر ارزیابیFlag نباید RPC به Control Plane باشد؟

پاسخ پیشنهادی: باعث وابستگی مسیر محصول به latency و availability سرویس مرکزی می‌شود. ارزیابی SDK روی snapshot محلی، کنترل مرکزی و اجرای مستقل را ترکیب می‌کند.

[بازگشت به فهرست](README.md)

</div>
