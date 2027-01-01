<div dir="rtl">

# ADR-0001 — Tail sampling partitioned by trace identity

**سامانه** — 45 / Distributed Trace Collection

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Observability و مالک SDK
- **Scope** — Tail Sampling Worker / Tail Sampling Policy
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

صدها سرویس spanهای درخواست را ارسال می‌کنند. تیم عملیات باید traceهای چندسرویسی را با ترتیب علت و معلولی، جست‌وجو و sampling معنادار مشاهده کند.

**مسئله تصمیم**

یک span تکراری با trace_id/span_id نتیجه trace را چندبار محاسبه نکند. تشخیص sampling از نسخه policy همان trace استفاده کند.

**فرض بار و اهداف**

- 200,000 span/s در پیک با 600 B حدود 120 MB/s ingest خام. sampling 10% حجم بلندمدت span را تقریباً 12 MB/s می‌کند.
- Availability ingest هدف 99.95%. p95 ack زیر 100ms. p99 trace انتخاب‌شده حداکثر 30s پس از پنجره sampling قابل جست‌وجو.

**خارج از محدوده**

تحلیل متن log و alert remediation خارج از محدوده جمع‌آوری span است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | یک span تکراری با trace_id/span_id نتیجه trace را چندبار محاسبه نکند. تشخیص sampling از نسخه policy همان trace استفاده کند. |
| Performance & Scale | 200,000 span/s در پیک با 600 B حدود 120 MB/s ingest خام. sampling 10% حجم بلندمدت span را تقریباً 12 MB/s می‌کند. Availability ingest هدف 99.95%. p95 ack زیر 100ms. p99 trace انتخاب‌شده حداکثر 30s پس از پنجره sampling قابل جست‌وجو. |
| Operability & Recovery | اگر state node از بین برود، checkpoint و offset stream بازیابی می‌شود. decision ثابت trace dedup و sink دوباره قابل اجرا است. |
| Security & Audit | اجتناب از token و PII در attributes، tenant quota و ACL جست‌وجو و retention. |
| Data integrity | span_id در حوزه tenant و trace یکتا است. late span بعد از deadline با policy مکمل به trace قابل انتشار اضافه شود یا به عنوان دیررس شمارش شود. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Head sampling در SDK | هزینه ingest کم | همه traceهای خطا بعد از تصمیم اولیه قابل بازیابی نیستند | بررسی شد |
| نگهداری همه spanها بلندمدت | پوشش کامل | هزینه شبکه و storage و query بالا | بررسی شد |
| Tail sampling با state TTL و policy pin | اولویت traceهای مهم و کنترل هزینه storage | state حجیم، lateness و تصمیم ناقص | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Tail sampling با state TTL و policy pin**

- تمام spanهای معتبر بر trace_id به یک logical partition route شوند.
- Worker window و state محدود tenant نگه دارد و decision در policy version ثبت کند.
- مقدار عادی با stable hash انتخاب و trace خطا براساس rule نگهداری شود. late span semantics مشخص باشد.

**قرارداد اجرایی و مرز سازگاری**

برای traceهای عبوری از reassignment، تصمیم sampling و dedup باید از identity پایدار trace/span و policy version پیروی کند. late span بعد از بسته‌شدن پنجره طبق قرارداد ثبت یا حذف شود و تصمیم sampling قبلی بدون revision تغییر نکند.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- توان مشاهده traceهای خطا و کند همراه کنترل حجم archive.

**هزینه و ریسک پذیرفته‌شده**

- مصرف ingest پیش از sampling همچنان زیاد است. trace ناقص و حمله cardinality باید محدود شود.

**کنترل ریسک عملیاتی**

- ingest lag، incomplete trace rate، sampling decision rate، state size، rejected span و query p95.
- اگر state node از بین برود، checkpoint و offset stream بازیابی می‌شود. decision ثابت trace dedup و sink دوباره قابل اجرا است.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| late root span | trace بر اساس پنجره تعریف‌شده و policy version تصمیم بگیرد. |
| duplicate span | span تکراری cardinality و duration را تغییر ندهد. |
| load | 200k span/s با state budget و p95 ack ≤100ms. |
| تغییر policy در پنجره باز و جابه‌جایی partition trace | trace تا بسته‌شدن از policy pin شده استفاده کند، span تکراری اثر جدید ندهد و تصمیم واحد ثبت شود. |
| تازگی trace انتخاب‌شده در بار ingest | در ۲۰۰ هزار span/s، p95 ack کمتر از ۱۰۰ms و p99 فاصله بسته‌شدن پنجره تا queryable شدن trace انتخابی حداکثر ۳۰s باشد. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا head و tail هم‌زمان برای نمونه tenant، مقایسه پوشش خطا و هزینه، سپس انتقال با سقف state.

**معیار عبور rollout**

نگه‌داشت خطا، نرخ drop و حافظه tenant با نمونه shadow مقایسه و سقف state در بار هدف رعایت شود.

**Rollback / Recovery**

sampling policy قبلی با version جدید فعال شود. consumer shadow را متوقف کنید و state/offset traceهای پنجره باز را drain یا طبق policy archive کنید.

## 8. Review Trigger — شرایط بازنگری

اگر traceهای بسیار طولانی بودجه state را می‌شکنند، adaptive sampling یا window کلاس‌بندی‌شده طراحی شود.

**مسئول بازنگری** — تیم Observability و مالک SDK

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
