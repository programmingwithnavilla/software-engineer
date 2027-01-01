<div dir="rtl">

# ADR-0001 — Stable local feature evaluation and versioned releases

**43 — Feature Flags and Experimentation**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Feature Flags و Experiment Analytics (نقش پیشنهادی)
- **Scope** — snapshot immutable در SDK و stable hash با rollback نسخه‌دار
- **Related design** — [صورت مسئله و پاسخ معماری](43-feature-flags-and-experimentation-README.md)

## 1. Context — زمینه و مسئله

سرویس‌های متعدد باید قابلیت‌ها را با rollout درصدی و گروه‌بندی کاربران فعال کنند. انتشار تدریجی باید بدون استقرار محصولات انجام شود، rollback سریع داشته باشد و نتیجه آزمایش قابل اندازه‌گیری باشد.

**دامنهٔ تصمیم** — snapshot immutable در SDK و stable hash با rollback نسخه‌دار

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.99% توزیع snapshot.
- ارزیابی محلی SDK در p95 کمتر از 1ms؛ انتشار تغییر در p95 زیر 3 ثانیه.
- قطعی Control Plane نباید محصول را از کار بیندازد.

**فرض ظرفیت**

- R = دریافت snapshot یا ارزیابی Flag (شمارش ارزیابی SDK)؛ W = ثبت exposure/metric یا تغییر Flag. نسبت میانگین Read:Write برابر `20:1` و در پیک `15:1` است.
- RPS میانگین: `80,000 Read + 4,000 Write`. RPS پیک: `300,000 Read + 20,000 Write = 320,000` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «SDK آفلاین و دریافت delta با revision گمشده» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| تصمیم flag از سرویس مرکزی در هر request | تازگی | latency و availability وابسته به شبکه | بررسی و کنار گذاشته شد |
| تصادفی‌سازی در هر request | ساده | کاربر میان cohortها جابه‌جا می‌شود | بررسی و کنار گذاشته شد |
| snapshot immutable در SDK و stable hash با rollback نسخه‌دار | تأخیر کم و تخصیص پایدار | stale policy و telemetry با تأخیر | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**snapshot immutable در SDK و stable hash با rollback نسخه‌دار**

Control Plane سیاست‌ها را نسخه‌دار در DB ثبت می‌کند. Distribution API snapshot کامل/افزایشی را به SDK تحویل می‌دهد؛ ارزیابی محلی با stable hash از کلید آزمایش و subject انجام می‌شود. exposure با تعداد محدود یا batch در مسیر Kafka/analytics می‌رود. rollback سیاست قبلی را به‌عنوان نسخه انتشار جدید فعال می‌کند.

**قرارداد API و مدل داده**

- API نمونه: `POST /flags/{key}/versions`، `GET /sdk/snapshots?environment=...`، `POST /experiments/events:batch`.
- داده‌ها: `FeatureFlag(environment, key, default)`، `PolicyVersion(flag_id, version, snapshot_hash)`، `ExperimentAssignment(experiment_id, subject_hash, variant)`، `ExposureEvent(event_id, experiment_id, variant, timestamp)`.

**شرط صحت و مرز پذیرش**

cohort در نسخه ثابت پایدار و config ناقص فعال نشود.

**قرارداد اجرایی و مرز سازگاری**

تخصیص cohort باید از الگوریتم hash ثابت، salt/experiment ID و version قواعد استفاده کند. exposure فقط هنگام ارزیابی/نمایش معتبر و با identity قابل dedup ثبت شود. rollback snapshot با generation جدید است.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — تأخیر کم و تخصیص پایدار.
- **هزینه و ریسک پذیرفته‌شده** — stale policy و telemetry با تأخیر.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: اگر SDK شبکه ندارد، snapshot معتبر اخیر یا default تعریف‌شده استفاده می‌شود. شکاف نسخه با full refresh رفع می‌شود؛ تغییر تقسیم درصدی یک آزمایش باید اثر بر assignment و تحلیل را مشخص کند.
- امنیت: کلید SDK محدود به محیط، مجوز انتشار مدیر و عدم قراردادن داده حساس در قواعد عمومی.
- پایش و اعتبارسنجی: زمان انتشار نسخه، SDK stale، mismatch assignment و drop exposure؛ تست rollback، قطع شبکه و توزیع درصدی.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| SDK آفلاین و دریافت delta با revision گمشده | cohort در نسخه ثابت پایدار و config ناقص فعال نشود |
| SDK delta نسل نادرست دریافت کند و exposureهای آزمایش نسخه قبلی replay شوند | snapshot ناقص فعال نشود و exposure قبلی در cohort نسخه تازه حساب نشود. bucketing ثابت برای همان policy باقی بماند. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.99% توزیع snapshot. ارزیابی محلی SDK در p95 کمتر از 1ms؛ انتشار تغییر در p95 زیر 3 ثانیه. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

golden vectors SDKهای مختلف و تکرار exposure را در report-only مقایسه کنید. cohort ابتدا روی Flag کم‌خطر با پشتیبانی rollback.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

نسخه سالم را به‌عنوان generation جدید انتشار دهید و وزن rollout را پایین بیاورید.

## 8. Review Trigger — شرایط بازنگری

افزایش age policy یا sample-ratio mismatch. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](43-feature-flags-and-experimentation-README.md)

</div>
