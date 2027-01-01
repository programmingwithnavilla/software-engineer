<div dir="rtl">

# 48 Machine Learning Inference Platform

[ADR-0001 — سند تصمیم معماری](48-machine-learning-inference-platform-ADR.md)

**سطح ۵ — ارشد و معماری پلتفرم سازمانی**

**پلتفرم سرویس‌دهی مدل یادگیری ماشین — تمرکز: مدیریت نسخه، SLA و rollout مدل**

**صورت مسئله:** چند تیم مدل‌های ML را برای پیش‌بینی به سرویس مشترک deploy می‌کنند. سیستم باید درخواست inference را به نسخه مناسب مدل برساند، توان پردازشی CPU/GPU را مدیریت کند و نسخه جدید را با rollout کنترل‌شده فعال کند.

**Functional Requirements**

- ثبت Model Artifact نسخه‌دار و متادیتای ورودی/خروجی.
- ارائه inference هم‌زمان و پردازش دسته‌ای اختیاری.
- rollout canary و rollback نسخه با معیار فنی.
- ثبت کیفیت، latency، خطا و مصرف منابع.

**Non-Functional Requirements / SLO**

- Availability هدف 99.95% endpoint.
- p95 inference داخلی مدل نمونه زیر 120ms در بار تعریف‌شده.
- نسخه و hash مدل هر پیش‌بینی قابل پیگیری و rollback سریع زیر 2 دقیقه.

**Traffic & Capacity — Read/Write Ratio**

- R = inference/query نسخه و گزارش؛ W = ثبت نسخه مدل، config یا تغییر rollout. نسبت میانگین Read:Write برابر `400:1` و در پیک `160:1` است.
- RPS میانگین: `8,000 Read + 20 Write`. RPS پیک: `32,000 Read + 200 Write = 32,200` عملیات در ثانیه.
- با فرض 8,020 رخداد یا رکورد پایدار در ثانیه و 700 B داده منطقی برای هر مورد، حجم روزانه `8,020 × 86,400 × 700 ≈ 485.05 GB/day` است؛ پیش از ایندکس، تکثیر و فشرده‌سازی.
- payload پیک: `32,000 × 800 + 200 × 1,500 = 25.9 MB/s`؛ 800 B میانگین مجموع ورودی/خروجی یک inference نمونه فرض شده است. ترافیک Artifact و داده telemetry جداست.
- نگهداری: 14 روز metadata پیش‌بینی و 90 روز گزارش تجمیعی؛ Artifact مدل جدا. ویژگی بار: فرض شده تمام inferenceها metadata پایدار کوچک می‌سازند؛ payload محرمانه ذخیره کامل نمی‌شود.

**API & Data Model**

- API نمونه: `POST /models/{name}:predict`، `POST /models/{name}/versions`، `PATCH /deployments/{id}/traffic`.
- داده‌ها: `ModelArtifact(name, version, checksum, object_key)`، `Deployment(model_id, version, state, traffic_weight)`، `PredictionEvent(request_id, model_version, latency, result_ref)`.

**Proposed Architecture**

Gateway هویت و schema ورودی را کنترل و بر اساس نسخه rollout به pool مناسب مسیریابی می‌کند. Model Worker artifact immutable را بارگذاری و warm-up می‌کند. autoscaling بر اساس queue، latency و ظرفیت GPU/CPU انجام می‌شود. داده telemetry غیرهم‌زمان منتقل و مدل جدید بعد از readiness با وزن کنترل‌شده فعال می‌شود.

**Reliability / Security / Observability / Trade-off**

- خرابی و سازگاری: در خطای نسخه جدید، وزن canary صفر یا به نسخه سالم بازگشت می‌کند. اگر overload رخ دهد timeout و backpressure/ fallback تعریف‌شده فعال می‌شود؛ retry بی‌حد GPU را اشباع می‌کند.
- امنیت: تأیید hash artifact، sandbox اجرای مدل، مجوز استفاده و جلوگیری از ثبت payload حساس.
- پایش و اعتبارسنجی: p95/p99 per model، cold start، saturation GPU، error rate و drift؛ تست canary با داده نماینده و rollback.

**Technical Team Lead Follow-up:** چطور تفاوت خرابی سرویس با افت کیفیت مدل را تشخیص می‌دهی؟

پاسخ پیشنهادی: SLIهای عملیاتی (latency/error) و شاخص‌های مدل (کیفیت، drift و پوشش) جدا اندازه‌گیری می‌شوند؛ هر کدام معیار توقف rollout مخصوص دارد.

[بازگشت به فهرست](README.md)

</div>
