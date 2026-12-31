<div dir="rtl">

# 43 — Durable Message Broker

**سامانه پیام‌رسان زیرساختی پایدار** — Partition log, replication, offset

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

سرویس‌های داخلی رویداد را به broker می‌فرستند و consumer group مستقل آن را پردازش می‌کند. broker باید partition order، دوام acknowledgement، retention و بازیابی leader را فراهم کند.

### مرز سامانه

پردازش دقیق منطق کسب‌وکار و اثر جانبی consumer در broker انجام نمی‌شود.

### نیازمندی‌های عملکردی

- ساخت topic و partition با policy retention
- Produce با key و producer sequence و ack سطح durability
- Fetch و commit گروه مصرف‌کننده با generation
- تشخیص lag، reassignment و failover replica

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 300,000 رکورد/s پیک با 800 B payload حدود 240 MB/s ورودی. replication سه‌نسخه‌ای حدود 720 MB/s نوشتن منطقی داخلی پیش از سربار. |
| SLO | Availability produce در quorum هدف 99.95%. p99 ack زیر 30ms در منطقه. هیچ پیام ack شده طبق failure model یک replica از بین نرود. |
| Core Invariant | ترتیب در یک partition حفظ شود. leader stale اجازه ack جدید یا commit offset نامعتبر ندارد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Partition Broker`، C4 برای `Commit Watermark`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Durable Message Broker](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Producer Services | External System | Publish partitioned records |
| Consumer Services | External System | Read and commit offsets |
| Broker Operator | Person | Manages topics and retention |
| Durable Message Broker | Software System | Partition log, replication, offset |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Producer Services | Durable Message Broker | Produces records |
| 2 | Consumer Services | Durable Message Broker | Fetches and commits offsets |
| 3 | Broker Operator | Durable Message Broker | Configures topics |

### C2 — Container Diagram

</div>

![C2 — Durable Message Broker](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Broker Gateway | Go Service | Routes producer and fetch requests |
| Partition Broker | Rust Service | Owns replicated log leader |
| Follower Brokers | Rust Services | Replicate partition log |
| Segment Store | Local NVMe | Append-only log segments |
| Cluster Controller | Go Service | Manages partition epochs |
| Metadata Store | Consensus KV | Topic and group state |

#### تصمیم و مسیر طراحی

- کلید پیام به partition پایدار hash شود. producer باید sequence و epoch را ثابت نگه دارد.
- ack پس از commit مطابق quorum و failure domain باشد. fetch فقط تا committed watermark انجام شود.
- retention طبق سیاست topic و ظرفیت disk. offset گروه مستقل از حذف log کنترل گردد.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Producer Services | Broker Gateway | Produce / TCP |
| 2 | Consumer Services | Broker Gateway | Fetch and commit / TCP |
| 3 | Broker Gateway | Partition Broker | Routes partition / RPC |
| 4 | Partition Broker | Segment Store | Appends segment / disk |
| 5 | Partition Broker | Follower Brokers | Replicates batches / TCP |
| 6 | Partition Broker | Metadata Store | Checks epoch and offsets / RPC |
| 7 | Broker Operator | Cluster Controller | Manages topic / HTTPS |
| 8 | Cluster Controller | Metadata Store | Commits metadata / RPC |
| 9 | Broker Gateway | Cluster Controller | Reads routing / RPC |

### C3 — Component Diagram

Container انتخاب‌شده `Partition Broker`.

</div>

![C3 — Durable Message Broker](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Partition Request Handler | Rust | Validates producer epoch |
| Log Appender | Rust | Appends records in order |
| Commit Watermark | Rust | Computes quorum-safe visible offset |
| Replica Coordinator | Rust | Tracks follower acknowledgement |
| Fetch Reader | Rust | Serves committed range |
| Segment Repository | Rust | Reads and writes durable segments |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Broker Gateway | Partition Request Handler | RPC |
| 2 | Partition Request Handler | Log Appender | Appends batch |
| 3 | Log Appender | Segment Repository | Writes sequential log |
| 4 | Log Appender | Replica Coordinator | Replicates batch |
| 5 | Replica Coordinator | Follower Brokers | TCP |
| 6 | Replica Coordinator | Commit Watermark | Reports replicated offsets |
| 7 | Commit Watermark | Partition Request Handler | Returns committed offset |
| 8 | Partition Request Handler | Fetch Reader | Fetches visible range |
| 9 | Fetch Reader | Segment Repository | Reads up to watermark |
| 10 | Segment Repository | Segment Store | Disk |
| 11 | Partition Request Handler | Metadata Store | Checks metadata epoch / RPC |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Commit Watermark`. نوع `CommitWatermark` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Durable Message Broker](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `CommitWatermark` | class | Advances committed watermark |
| `QuorumPolicy` | interface | Durability policy |
| `ReplicaProgress` | class | Replica durable position |
| `CommitResult` | class | Safe visible bound |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `CommitWatermark` | `QuorumPolicy` | evaluates |
| `CommitWatermark` | `ReplicaProgress` | aggregates |
| `CommitWatermark` | `CommitResult` | publishes |

### ERD — Logical Data Model

</div>

![ERD — Durable Message Broker](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `TOPIC` | `PK id`, `name`, `retention`, `replication_factor` | Topic policy |
| `PARTITION` | `PK topic_id + partition_id`, `FK topic_id`, `leader_epoch`, `high_watermark` | Partition state |
| `SEGMENT` | `PK topic_id + partition_id + base_offset`, `FK topic_id + partition_id`, `end_offset`, `file_ref`, `crc` | Durable segment |
| `GROUP_OFFSET` | `PK group_id + topic_id + partition_id`, `FK topic_id + partition_id`, `generation`, `offset` | Consumer progress |
| `PRODUCER_STATE` | `PK producer_id + topic_id + partition_id`, `last_sequence`, `epoch` | Producer dedup |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `TOPIC` | `PARTITION` | 1 : 1..* |
| `PARTITION` | `SEGMENT` | 1 : 0..* |
| `PARTITION` | `GROUP_OFFSET` | 1 : 0..* |

#### قیود داده و مرز سازگاری

ERD مدل منطقی append-only است. offset صعودی per partition. high watermark با quorum و epoch معتبر تعیین می‌شود. گروه مصرف‌کننده فقط generation جاری را commit کند.

### قراردادهای API و Integration

پروتکل `Produce(topic, partition, sequence, payload)`، `Fetch(offset,max_bytes)`، `JoinGroup` و `CommitOffsets(generation,offset)`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | پس از crash leader، controller quorum epoch تازه صادر می‌کند. follower دارای committed log leader می‌شود و client با metadata جدید retry می‌کند. |
| Security / Privacy | TLS و ACL topic/group، limit payload/produce و جلوگیری از unauthorized fetch. |
| SLIs & Monitoring | replication lag، ISR/quorum size، disk saturation، leader changes، consumer lag و ack latency. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| leader crash | پس از ack و از دست دادن یک replica، پیام از quorum بازیابی شود. |
| minority partition | leader stale ack جدید ندهد. |
| throughput | 300k/s بدون رشد نامحدود lag و p99 ≤30ms. |

### سؤال دفاع معماری Technical Team Lead

آیا offset commit معادل پردازش exactly-once در مقصد است؟

**پاسخ پیشنهادی**

offset پیشرفت مصرف است. اثر مالی یا نوشتن خارجی با شناسه idempotent یا تراکنش مشترک checkpoint/sink تضمین می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Partitioned append-only log with quorum commits

پردازش موازی و replay با ترتیب partition و مرز ack مشخص.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
