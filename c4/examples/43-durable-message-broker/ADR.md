<div dir="rtl">

# ADR-0001 — Partitioned append-only log with quorum commits

**سامانه** — 43 / Durable Message Broker

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Messaging Platform و SRE
- **Scope** — Partition Broker / Commit Watermark
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

سرویس‌های داخلی رویداد را به broker می‌فرستند و consumer group مستقل آن را پردازش می‌کند. broker باید partition order، دوام acknowledgement، retention و بازیابی leader را فراهم کند.

**مسئله تصمیم**

ترتیب در یک partition حفظ شود. leader stale اجازه ack جدید یا commit offset نامعتبر ندارد.

**فرض بار و اهداف**

- 300,000 رکورد/s پیک با 800 B payload حدود 240 MB/s ورودی. replication سه‌نسخه‌ای حدود 720 MB/s نوشتن منطقی داخلی پیش از سربار.
- Availability produce در quorum هدف 99.95%. p99 ack زیر 30ms در منطقه. هیچ پیام ack شده طبق failure model یک replica از بین نرود.

**خارج از محدوده**

پردازش دقیق منطق کسب‌وکار و اثر جانبی consumer در broker انجام نمی‌شود.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | ترتیب در یک partition حفظ شود. leader stale اجازه ack جدید یا commit offset نامعتبر ندارد. |
| Performance & Scale | 300,000 رکورد/s پیک با 800 B payload حدود 240 MB/s ورودی. replication سه‌نسخه‌ای حدود 720 MB/s نوشتن منطقی داخلی پیش از سربار. Availability produce در quorum هدف 99.95%. p99 ack زیر 30ms در منطقه. هیچ پیام ack شده طبق failure model یک replica از بین نرود. |
| Operability & Recovery | پس از crash leader، controller quorum epoch تازه صادر می‌کند. follower دارای committed log leader می‌شود و client با metadata جدید retry می‌کند. |
| Security & Audit | TLS و ACL topic/group، limit payload/produce و جلوگیری از unauthorized fetch. |
| Data integrity | ERD مدل منطقی append-only است. offset صعودی per partition. high watermark با quorum و epoch معتبر تعیین می‌شود. گروه مصرف‌کننده فقط generation جاری را commit کند. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| یک صف رابطه‌ای با قفل رکورد | سادگی و تراکنش SQL | مقیاس throughput و replay محدود | بررسی شد |
| Single leader بدون quorum ack | latency پایین‌تر | از دست رفتن پیام ack‌شده در crash leader | بررسی شد |
| Partition log با replication و committed watermark | ترتیب محلی، replay و دوام | مدیریت replica، rebalancing و فضای ذخیره | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Partition log با replication و committed watermark**

- کلید پیام به partition پایدار hash شود. producer باید sequence و epoch را ثابت نگه دارد.
- ack پس از commit مطابق quorum و failure domain باشد. fetch فقط تا committed watermark انجام شود.
- retention طبق سیاست topic و ظرفیت disk. offset گروه مستقل از حذف log کنترل گردد.

**قرارداد اجرایی و مرز سازگاری**

ACK producer باید به replication commit وابسته باشد. پس از تغییر leader، producer epoch و sequence ثبت‌شده را بازیابی کنید. duplicate sequence با payload متفاوت نشانه conflict است و offset قبلی نباید به درخواست متعارض نسبت داده شود.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- پردازش موازی و replay با ترتیب partition و مرز ack مشخص.

**هزینه و ریسک پذیرفته‌شده**

- hot partition و تغییر leader latency را بالا می‌برند. exactly-once اثر بیرونی به قرارداد sink وابسته است.

**کنترل ریسک عملیاتی**

- replication lag، ISR/quorum size، disk saturation، leader changes، consumer lag و ack latency.
- پس از crash leader، controller quorum epoch تازه صادر می‌کند. follower دارای committed log leader می‌شود و client با metadata جدید retry می‌کند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| leader crash | پس از ack و از دست دادن یک replica، پیام از quorum بازیابی شود. |
| minority partition | leader stale ack جدید ندهد. |
| throughput | 300k/s بدون رشد نامحدود lag و p99 ≤30ms. |
| ACK گم‌شده پس از commit و retry همان sequence روی leader تازه | همان offset بازگردد؛ پیام committed دوباره append نشود و leader قدیمی اجازه ACK تازه نداشته باشد. |
| دوام و بار produce در quorum سالم | در پیک ۳۰۰ هزار رکورد/s، p99 ack کمتر از ۳۰ms و صفر فقدان پیام تأییدشده در خرابی تک replica؛ availability طبق پنجره و مدل خرابی مصوب سنجیده شود. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

ابتدا سه replica برای topic آزمایشی، تست failover و repair، سپس migration producer/consumer با shadow compare offsets.

**معیار عبور rollout**

در topic آزمایشی failover leader، repair و lag مصرف‌کننده را تحت بار بخش ۲ ثبت و فقط پس از بازیابی تمام ACKهای معتبر عبور کنید.

**Rollback / Recovery**

استفاده از replica سالم با epoch بعدی و stop producer در migration barrier. log commit و offset معتبر حفظ و نرم‌افزار leader تحت rolling rollback بازگردد.

## 8. Review Trigger — شرایط بازنگری

اگر ترتیب global لازم است یک partition یا sequencer خاص و محدودیت ظرفیت آن را جداگانه بررسی کنید.

**مسئول بازنگری** — تیم Messaging Platform و SRE

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
