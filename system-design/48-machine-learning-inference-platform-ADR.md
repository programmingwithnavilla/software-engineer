<div dir="rtl">

# ADR-0001 — Immutable model artifacts and readiness-gated canaries

**48 — Machine Learning Inference Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم ML Serving و Model Governance (نقش پیشنهادی)
- **Scope** — pool نسخه‌دار warm و وزن ترافیک کنترل‌شده
- **Related design** — [صورت مسئله و پاسخ معماری](48-machine-learning-inference-platform-README.md)

## 1. Context — زمینه و مسئله

چند تیم مدل‌های ML را برای پیش‌بینی به سرویس مشترک deploy می‌کنند. سیستم باید درخواست inference را به نسخه مناسب مدل برساند، توان پردازشی CPU/GPU را مدیریت کند و نسخه جدید را با rollout کنترل‌شده فعال کند.

**دامنهٔ تصمیم** — pool نسخه‌دار warm و وزن ترافیک کنترل‌شده

## 2. Decision Drivers — معیارهای تصمیم

- Availability هدف 99.95% endpoint.
- p95 inference داخلی مدل نمونه زیر 120ms در بار تعریف‌شده.
- نسخه و hash مدل هر پیش‌بینی قابل پیگیری و rollback سریع زیر 2 دقیقه.

**فرض ظرفیت**

- R = inference/query نسخه و گزارش؛ W = ثبت نسخه مدل، config یا تغییر rollout. نسبت میانگین Read:Write برابر `400:1` و در پیک `160:1` است.
- RPS میانگین: `8,000 Read + 20 Write`. RPS پیک: `32,000 Read + 200 Write = 32,200` عملیات در ثانیه.

در این تصمیم، صحت رفتار در آزمون «artifact hash اشتباه یا canary با latency بالا» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| جایگزینی مستقیم model روی همه workerها | استقرار ساده | خطای مدل کل ترافیک را درگیر می‌کند | بررسی و کنار گذاشته شد |
| load مدل در هر درخواست | توسعه آسان | cold start و مصرف GPU بالا | بررسی و کنار گذاشته شد |
| pool نسخه‌دار warm و وزن ترافیک کنترل‌شده | نسخه قابل پیگیری و rollback سریع | ظرفیت اضافه برای دو نسخه و metrics quality | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**pool نسخه‌دار warm و وزن ترافیک کنترل‌شده**

Gateway هویت و schema ورودی را کنترل و بر اساس نسخه rollout به pool مناسب مسیریابی می‌کند. Model Worker artifact immutable را بارگذاری و warm-up می‌کند. autoscaling بر اساس queue، latency و ظرفیت GPU/CPU انجام می‌شود. داده telemetry غیرهم‌زمان منتقل و مدل جدید بعد از readiness با وزن کنترل‌شده فعال می‌شود.

**قرارداد API و مدل داده**

- API نمونه: `POST /models/{name}:predict`، `POST /models/{name}/versions`، `PATCH /deployments/{id}/traffic`.
- داده‌ها: `ModelArtifact(name, version, checksum, object_key)`، `Deployment(model_id, version, state, traffic_weight)`، `PredictionEvent(request_id, model_version, latency, result_ref)`.

**شرط صحت و مرز پذیرش**

readiness رد یا وزن نسخه سالم در بودجه rollback بازگردد.

**قرارداد اجرایی و مرز سازگاری**

هر inference باید model digest، schema version و deployment generation ثبت‌شده داشته باشد. pool قبل از readiness و warm-up از ترافیک جدا است. routing نسخه جدید نباید در صورت افت ظرفیت، ترافیک را بدون سقف به نسخه دیگر منتقل کند.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — نسخه قابل پیگیری و rollback سریع.
- **هزینه و ریسک پذیرفته‌شده** — ظرفیت اضافه برای دو نسخه و metrics quality.

**کنترل‌های اجرایی در طراحی**

- خرابی و سازگاری: در خطای نسخه جدید، وزن canary صفر یا به نسخه سالم بازگشت می‌کند. اگر overload رخ دهد timeout و backpressure/ fallback تعریف‌شده فعال می‌شود؛ retry بی‌حد GPU را اشباع می‌کند.
- امنیت: تأیید hash artifact، sandbox اجرای مدل، مجوز استفاده و جلوگیری از ثبت payload حساس.
- پایش و اعتبارسنجی: p95/p99 per model، cold start، saturation GPU، error rate و drift؛ تست canary با داده نماینده و rollback.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| artifact hash اشتباه یا canary با latency بالا | readiness رد یا وزن نسخه سالم در بودجه rollback بازگردد |
| Crash پس از تغییر traffic weight قبل از ثبت deployment و stale worker دوباره ready شود | reconciler وزن واقعی را با desired generation تطبیق دهد و artifact ناسازگار به pool فعال وارد نشود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability هدف 99.95% endpoint. p95 inference داخلی مدل نمونه زیر 120ms در بار تعریف‌شده. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

مدل مرجع با validation schema و warm pool سایه اجرا شود. canary ترافیک پس از مقایسه p95 و metric کیفیت و تست rollback.

در هر مرحله معیارهای بخش ۲ و آزمون‌های بخش ۶ بررسی شوند. نقض شرط صحت به توقف گسترش منجر می‌شود.

**Rollback / Recovery**

وزن نسخه جدید را صفر کنید و نسخه قبلی warm را حفظ کنید.

## 8. Review Trigger — شرایط بازنگری

افت کیفیت مرجع، latency یا اشباع GPU. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](48-machine-learning-inference-platform-README.md)

</div>
