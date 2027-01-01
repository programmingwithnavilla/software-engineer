<div dir="rtl">

# 27 Webhook Delivery

[ADR-0001 — سند تصمیم معماری](27-webhook-delivery-ADR.md)

**سطح ۳ — پیشرفته و سیستم توزیع‌شده**

**تحویل مطمئن Webhook:** محصولات سازمان رویدادهای کسب‌وکار را برای ارسال به شرکای بیرونی ثبت می‌کنند. خرابی endpoint یک شریک ممکن است ساعت‌ها ادامه داشته باشد و نباید ارسال به دیگر شرکا را متوقف کند.

**Functional Requirements**

- ثبت endpoint، اشتراک انواع رویداد و مرجع کلید امضا.
- پذیرش رویداد و ایجاد تحویل مستقل برای هر مقصد مشترک.
- ارسال HTTP امضاشده همراه شناسه Delivery و زمان.
- Retry، توقف پس از سقف تلاش، Dead Letter و ارسال مجدد مجاز.

**Non-Functional Requirements / SLO**

 API پذیرش با دسترس‌پذیری 99.95٪ و p95 زیر 100ms. در endpoint سالم، شروع 95٪ ارسال‌ها کمتر از پنج ثانیه باشد. رویداد ثبت‌شده نباید گم شود و تحویل ممکن است تکرار شود.

**Traffic & Capacity — Read/Write Ratio**

 میانگین 1,000 خواندن وضعیت و 500 پذیرش رویداد در ثانیه، Read:Write برابر 2:1 است. فرض پیک 3,000 Read/s و 1,500 Write/s است. با پاسخ وضعیت 2KB و ورودی رویداد 2KB، پهنای باند پیک خواندن 6MB/s و نوشتن 3MB/s خواهد بود. با میانگین دو مقصد، هزار Delivery/s در حالت عادی ایجاد می‌شود و ترافیک تحویل اولیه در پیک جداگانه `1500 × 2 × 2KB = 6MB/s` است؛ Retry و هدرها اضافه‌اند. اگر هر رویداد 2KB و دو رکورد تحویل هرکدام 500B باشند، حجم روزانه اولیه `500 × 86400 × 3KB = 129.6GB` و نگهداری هفت‌روزه 907.2GB خواهد شد. تلاش‌های مجدد و لاگ جداگانه بودجه‌بندی می‌شوند.

**API & Data Model**

 `POST /events`، `POST /subscriptions`، `GET /deliveries/{id}` و درخواست replay. Event، Subscription، Delivery، DeliveryAttempt و Outbox. جفت event_id و endpoint_id یکتا است و attempt_no در هر Delivery شماره مستقل دارد.

**Proposed Architecture**

 API ابتدا ویژ‌گی‌های رویداد و مقصد را اعتبارسنجی می‌کند. رکورد Event، Delivery و Outbox اتمیک ثبت می‌شوند. Relay کارها را به صف انتقال می‌دهد. Worker بر اساس مقصد و سهمیه، درخواست را با HMAC و delivery_id ثابت می‌فرستد و پاسخ را دسته‌بندی می‌کند. Retry با Backoff و Jitter برنامه‌ریزی می‌شود.

**Reliability / Security / Observability / Trade-off**

 HTTP timeout نتیجه تحویل را مبهم می‌گذارد؛ مقصد باید شناسه Delivery و محدودیت بازپخش امضا را بررسی کند. ظرفیت هر شریک و circuit breaker مستقل است. URL باید در برابر SSRF، redirect ناامن و DNS تغییرپذیر بررسی شود؛ secret در مخزن امن نگهداری می‌شود. delivery age، خطاهای هر endpoint و dead letters پایش می‌شوند.

**Technical Team Lead Follow-up:** برای شریک خراب چه هدف تضمینی دارید؟ پذیرش پایدار و تلاش مجدد محدود را تضمین می‌کنیم؛ موفقیت قطعی دریافت در مقصد تنها با قرارداد idempotency و تأیید معتبر قابل اثبات است.

[بازگشت به فهرست](README.md)

</div>
