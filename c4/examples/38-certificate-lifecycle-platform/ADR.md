<div dir="rtl">

# ADR-0001 — Workload-bound issuance and overlapping trust rotation

**38 — Certificate Lifecycle Platform**

- **Status** — Proposed، پیشنهادی برای تمرین
- **Date** — 2027-01-01
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Workload Identity و PKI (نقش پیشنهادی)
- **Scope** — `Issuance Service` / `Issuance Policy`
- **Related design** — [صورت مسئله و پاسخ معماری](README.md)

## 1. Context — زمینه و مسئله

در یک سازمان، صدها هزار workload برای ارتباط mTLS به گواهی کوتاه‌عمر نیاز دارند. صدور باید پس از اثبات هویت workload، renewal قبل از انقضا، انتشار trust bundle و ابطال کنترل‌شده انجام شود.

**مسئله تصمیم** — صدور کوتاه‌عمر با هویت workload و trust bundle نسخه‌دار

## 2. Decision Drivers — معیارهای تصمیم

- Availability صدور 99.95% و p95 زیر 300ms بدون زمان retry CA.
- p99 انتشار trust bundle جدید زیر 30s برای agentهای متصل.
- کلید خصوصی از agent خارج نشود و صدور با policy نسخه‌دار قابل ردیابی باشد.
- بار پیک تمرینی 2,000 درخواست صدور/تمدید در ثانیه و 10,000 دریافت وضعیت یا trust bundle در ثانیه.

در این تصمیم، صحت رفتار در آزمون «node قدیمی در فاصله انتشار bundle و issuance نسخه جدید» پیش‌شرط پذیرش است. هزینهٔ پیاده‌سازی و بهره‌برداری نیز باید همراه با SLOهای تمرینی ارزیابی شود.

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزیت | محدودیت یا ریسک | نتیجه |
| --- | --- | --- | --- |
| گواهی بلندعمر و توزیع دستی | عملیات کم | ریسک افشا و ابطال طولانی | بررسی و کنار گذاشته شد |
| تعویض فوری همه CAها | دوره انتقال کوتاه | قطع ارتباط nodeهای قدیمی | بررسی و کنار گذاشته شد |
| صدور کوتاه‌عمر با هویت workload و trust bundle نسخه‌دار | rotation تدریجی و ثبت serial | بار صدور، زمان‌بندی renewal و مدیریت overlap | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**صدور کوتاه‌عمر با هویت workload و trust bundle نسخه‌دار**

Registration API درخواست CSR را با هویت workload تطبیق می‌دهد. Issuance Service درخواست مجاز را به CA Adapter ارسال و نتیجه را با serial ثبت می‌کند. Trust Publisher bundle نسخه‌دار را منتشر می‌کند. Agent پیش از انقضا گواهی تازه دریافت می‌کند و دو زنجیره معتبر در زمان rotation انتقالی پذیرفته می‌شوند.

**قیدهای داده و قرارداد یکپارچه‌سازی**

serial در حوزه issuer یکتا است. private key در مدل و سرویس وجود ندارد. صدور و تمدید با request_id و policy version قابل ردیابی است.

`POST /certificate-requests (Idempotency-Key)`، `POST /certificates/{serial}:revoke`، `GET /certificate-requests/{id}`، `GET /trust-bundles/current`.

**شرط صحت و مرز پذیرش**

زنجیره معتبر در دوره overlap کار کند و CSR نامعتبر رد شود.

**قرارداد اجرایی و مرز سازگاری**

پیش از امضای CSR، SAN مورد درخواست را با identity و policy جاری تطبیق دهید. nonce یا request_id باید به hash CSR bind شود. چرخش trust bundle و صدور از CA تازه دو مرحله مستقل با ACK مناسب هستند.

## 5. Consequences — پیامدها و کنترل ریسک

- **مزیت** — rotation تدریجی و ثبت serial.
- **هزینه و ریسک پذیرفته‌شده** — بار صدور، زمان‌بندی renewal و مدیریت overlap.

**کنترل‌های اجرایی در طراحی**

| نیازمندی | راهکار پیشنهادی |
| --- | --- |
| Reliability / Consistency | اگر CA بعد از صدور timeout داد، issuance_id با وضعیت CA reconcile شود. renewal با jitter از موج درخواست جلوگیری کند. قطعی CA باید قبل از نزدیک شدن به expiry alert شود. |
| Security / Privacy | اثبات مالکیت CSR و workload identity، کنترل SAN و TTL بر اساس policy، حفاظت کلید CA و audit صدور و ابطال. |
| Observability / Testing | cert expiry horizon، renewal failure، serial duplicate و trust generation skew. تست قطع CA و rotation root با client قدیمی. |
| Scalability / Trade-off | گواهی کوتاه‌عمر پنجره استفاده از گواهی لو رفته را محدود می‌کند، اما ظرفیت renewal و وابستگی به CA افزایش می‌یابد. |

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| node قدیمی در فاصله انتشار bundle و issuance نسخه جدید | زنجیره معتبر در دوره overlap کار کند و CSR نامعتبر رد شود |
| Agent bundle قدیمی داشته باشد و CA جدید قبل از انتشار کامل گواهی صادر کند | قطع ناخواسته ارتباط رخ ندهد؛ صدور برای cohort بدون bundle جدید متوقف یا زنجیره قبلی معتبر استفاده شود. |
| بار و سطح خدمت | بار پیک و الگوی دسترسی سناریو را اعمال و latency، availability و backlog مرتبط را ثبت کنید. معیارهای اصلی — Availability صدور 99.95% و p95 زیر 300ms بدون زمان retry CA. p99 انتشار trust bundle جدید زیر 30s برای agentهای متصل. |
| Rollback drill | برنامهٔ بازگشت بخش ۷ در محیط آزمایشی اجرا شود. داده و اثرهای پذیرفته‌شده با وضعیت مرجع تطبیق داده شوند. |

اعداد بالا هدف طراحی هستند. پیش از تغییر وضعیت ADR به Accepted، نتایج benchmark، آزمون صحت و بازیابی و نسخهٔ سیستم ثبت شوند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

تیم امنیت مالک policy و PKI، تیم platform مالک agent و renewal است. ابتدا یک محیط آزمایشی و سپس rollout نسخه trust با telemetry.

یک trust domain آزمایشی با client قدیمی، زمان انقضا و دو CA را تست کنید. صدور زنجیره جدید فقط بعد از پوشش پذیرش bundle.

پس از تأیید معیارهای بخش ۲ و ۶، دامنه اجرا افزایش یابد.

**Rollback / Recovery**

صدور از CA جدید را متوقف و trust نسخه سالم را تا پایان اعتبار مجاز نگه دارید.

## 8. Review Trigger — شرایط بازنگری

نرخ renewal خطادار یا تأخیر trust distribution. عبور از SLO مسئله یا نقض شرط صحت بخش ۴، بازبینی تصمیم را الزامی می‌کند. مالک تصمیم شواهد آزمون بخش ۶ را برای رفع علت ثبت کند.

[بازگشت به صورت مسئله و پاسخ](README.md)


[فهرست همه تمرین‌ها](../../README.md)

</div>
