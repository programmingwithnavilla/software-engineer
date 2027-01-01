<div dir="rtl">

# ADR-0001 — Single sequencer per instrument with deterministic matching and durable journal

**سامانه** — 64 / Exchange Order Matching Engine

- **Status** — Proposed (پیشنهادی برای تمرین معماری)
- **Date** — 2026-12-30
- **Last reviewed** — 2027-01-01
- **Decision owner** — تیم Matching Core و Market Risk
- **Scope** — Instrument Matching Engine / Price Time Matcher
- **Related design** — [C4 Architecture و ERD](README.md)

## 1. Context — زمینه و مسئله

یک بازار فرضی باید سفارش limit و market را دریافت، به ترتیب معتبر تطبیق و trade event قابل حسابرسی بسازد. قیمت و حجم book باید deterministic باشد.

**مسئله تصمیم**

sequence هر instrument یکتا، volume معامله از remaining order تجاوز نکند و replay همان trade IDs را بسازد.

**فرض بار و اهداف**

- پیک 100,000 order/cancel/s در کل بازار، instrument داغ 20,000 command/s. trade fan-out مستقل.
- p99 matching روی shard سالم زیر 2ms به‌جز API/network. p99 ack durable زیر 15ms. RPO صفر برای command ack شده در failure model تمرینی.

**خارج از محدوده**

قیمت بازار، تطبیق خارج از instrument و post-trade settlement خارج از core matching است.

## 2. Decision Drivers — معیارهای تصمیم

| Driver | معیار پذیرش |
| --- | --- |
| Correctness & Consistency | sequence هر instrument یکتا، volume معامله از remaining order تجاوز نکند و replay همان trade IDs را بسازد. |
| Performance & Scale | پیک 100,000 order/cancel/s در کل بازار، instrument داغ 20,000 command/s. trade fan-out مستقل. p99 matching روی shard سالم زیر 2ms به‌جز API/network. p99 ack durable زیر 15ms. RPO صفر برای command ack شده در failure model تمرینی. |
| Operability & Recovery | Crash میان append و ack با query command_id و replay committed journal حل شود. اثر uncommitted منتشر نشود و engine fence تازه دریافت کند. |
| Security & Audit | authenticated trading session، pretrade limits، anti-replay، audit immutable و کنترل دسترسی feed. |
| Data integrity | قیمت بر tick و حجم بر lot یا integer. trade ID از instrument/sequence/match-index. log و state replay consistent. maker/taker FK جدا. |

## 3. Considered Options — گزینه‌های بررسی‌شده

| گزینه | مزایا | محدودیت و ریسک | نتیجه |
| --- | --- | --- | --- |
| Parallel update مشترک DB book | scale ظاهری بیشتر | ترتیب price-time و conflict دشوار | بررسی شد |
| In-memory matching بدون durable journal | latency بسیار کم | از دست رفتن command یا trade در crash | بررسی شد |
| Single writer per instrument + durable journal | ترتیب و replay قابل اثبات | instrument داغ محدود به ظرفیت engine | انتخاب پیشنهادی |

## 4. Decision — تصمیم پیشنهادی

**Single writer per instrument + durable journal**

- هر command در instrument shard sequence ثابت دریافت کند.
- matcher deterministic بر price/time و quantity عمل کند. اثر trade با ID پایدار در journal commit شود. state و feed تنها تا committed watermark قابل مشاهده باشند.
- ack پس از durability. snapshot فقط از committed watermark. recovery replay از snapshot و log.

**قرارداد اجرایی و مرز سازگاری**

ACK باید پس از commit پایدار command و اثرهای deterministic آن طبق failure model داده شود. market data publisher فقط watermark committed را منتشر کند و مصرف‌کننده feed gap را از sequence بازیابی کند. snapshot فرمت نسخه‌دار دارد.

## 5. Consequences — پیامدها و Trade-offs

**پیامد مثبت**

- حفظ اولویت زمانی و replay یکسان.

**هزینه و ریسک پذیرفته‌شده**

- single instrument bottleneck و failover نیازمند fencing. durability latency به مسیر اضافه می‌کند.

**کنترل ریسک عملیاتی**

- sequence gap، order-book invariant، journal commit latency، hot instrument throughput و market feed lag.
- Crash میان append و ack با query command_id و replay committed journal حل شود. اثر uncommitted منتشر نشود و engine fence تازه دریافت کند.

## 6. Confirmation — آزمون و معیار پذیرش

| آزمون | معیار پذیرش |
| --- | --- |
| same price orders | sequence کوچک‌تر اول match شود. |
| crash after commit | replay trade ID و remaining یکسان بسازد. |
| load | 20k command/s hot shard با p99 match≤2ms. |
| قطع leader پس از commit trade و پیش از انتشار feed همراه retry cancel | replay همان trade ID و sequence را تولید کند و cancel تکراری حجم معامله تازه ایجاد نکند. |
| ACK پایدار و matching shard داغ | در پیک بازار ۱۰۰ هزار command/s و instrument داغ ۲۰ هزار/s، p99 matching کمتر از ۲ms و p99 ack پایدار کمتر از ۱۵ms باشد؛ feed و API جدا سنجیده شوند. |

آزمون‌ها باید با بار و failure model تعریف‌شده انجام شوند. status تا تأیید نتایج Proposed باقی می‌ماند.

## 7. Rollout و Rollback — برنامه اجرا

**Rollout**

replay تاریخی و compare book، shadow engine، cutover instrument با sequence barrier و مراقبت از duplicate feed.

**معیار عبور rollout**

قبل از انتقال instrument بعد، shadow book و trade digest در مرز sequence با baseline برابر و p99 در hot shard برقرار باشد.

**Rollback / Recovery**

ورود command instrument با barrier pause، آخرین snapshot/log commit و sequence pin، rollback نسخه engine بعد از replay compatibility و سپس resume.

## 8. Review Trigger — شرایط بازنگری

اگر instrument ظرفیت single writer را می‌شکند، بهینه‌سازی state و batching قبل از تغییر semantics بررسی شود.

**مسئول بازنگری** — تیم Matching Core و Market Risk

[بازگشت به پاسخ C4](README.md) · [فهرست مجموعه](../../README.md)

</div>
