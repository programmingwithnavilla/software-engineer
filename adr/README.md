<div dir="rtl">

# بانک ۱۰۰ تصمیم معماری نرم‌افزار (Architecture Decision Records)

این پوشه مرجع موضوعی تصمیم‌های رایج در System Design، معماری سازمانی و مصاحبه Technical Team Lead است. هر فایل یک سناریوی نمونه تصمیم‌گیری از مسئله، دلیل انتخاب، مزایا، معایب، alternatives، قرارداد اجرایی، آزمون پذیرش و شرایط بازنگری را پوشش می‌دهد.

برای انتخاب معماری یک پروژه واقعی، معیارها را با نیازمندی‌ها و SLO آن پروژه تطبیق دهید. تصمیم‌های آماده این مجموعه الگوهای مشروط هستند و وضعیت پذیرفته‌شده در یک سیستم تولیدی را ادعا نمی‌کنند.

[قالب ثبت ADR جدید](ADR-TEMPLATE.md) · [فهرست ۱۴۲ ADR سناریویی](SCENARIO-INDEX.md) · [۹۲ سناریوی C4](../c4/README.md) · [۵۰ تمرین System Design](../system-design/README.md)

## دسترسی سریع

برای پیدا کردن یک فناوری، نام فارسی یا انگلیسی آن را در این صفحه جست‌وجو کنید.

| نیاز یا موضوع | تصمیم‌های مرتبط |
| --- | --- |
| انتخاب سبک معماری | [Monolith](decisions/001-monolith.md) · [Modular Monolith](decisions/002-modular-monolith.md) · [Microservices Architecture](decisions/003-microservices.md) · [DDD and Bounded Context](decisions/004-domain-driven-design.md) · [Event-Driven Architecture](decisions/006-event-driven-architecture.md) · [Strangler Fig Modernization](decisions/009-strangler-fig.md) |
| انتخاب دیتابیس رابطه‌ای | [PostgreSQL](decisions/011-postgresql.md) · [Oracle Database](decisions/012-oracle-database.md) · [Microsoft SQL Server](decisions/013-sql-server.md) · [MySQL / InnoDB](decisions/014-mysql.md) · [ACID and Transaction Isolation](decisions/027-acid-and-isolation.md) |
| انتخاب دیتابیس غیررابطه‌ای و تحلیلی | [MongoDB / Document Database](decisions/015-mongodb.md) · [Cassandra / Wide-Column Store](decisions/016-cassandra.md) · [Managed Key-Value / DynamoDB](decisions/017-dynamodb-key-value.md) · [OpenSearch / Elasticsearch](decisions/018-search-engine.md) · [TSDB / Time-Series Database](decisions/019-time-series-database.md) · [Graph Database](decisions/020-graph-database.md) · [OLTP vs OLAP / Data Warehouse](decisions/058-olap-warehouse.md) |
| استقلال داده سرویس‌ها و تراکنش | [Database per Service](decisions/021-database-per-service.md) · [Shared Database / Shared Schema](decisions/022-shared-database.md) · [ACID and Transaction Isolation](decisions/027-acid-and-isolation.md) · [Optimistic vs Pessimistic Locking](decisions/028-optimistic-vs-pessimistic-locking.md) · [Idempotency Keys and Deduplication](decisions/029-idempotency.md) · [Saga: Orchestration vs Choreography](decisions/030-saga-orchestration-choreography.md) · [Transactional Outbox / Inbox](decisions/049-transactional-outbox-inbox.md) |
| کش، Redis و Cache Cluster | [Cache-Aside and Caching](decisions/031-cache-aside.md) · [Redis as Shared Cache](decisions/032-redis.md) · [Redis Cluster vs Sentinel](decisions/033-redis-cluster-vs-sentinel.md) · [Local vs Distributed Cache](decisions/034-local-vs-distributed-cache.md) · [Cache-Aside vs Write-Through vs Write-Behind](decisions/035-cache-write-policies.md) · [Cache Invalidation and Stampede Protection](decisions/036-cache-invalidation-and-stampede.md) · [CDN and Edge Caching](decisions/037-cdn-edge-caching.md) · [Distributed Rate Limiting](decisions/038-rate-limiting.md) |
| API، صف و Message Broker | [REST / HTTP APIs](decisions/041-rest-api.md) · [gRPC / Protocol Buffers](decisions/042-grpc.md) · [GraphQL](decisions/043-graphql.md) · [API Gateway](decisions/044-api-gateway.md) · [Apache Kafka / Partitioned Log](decisions/046-kafka.md) · [RabbitMQ / Work Queue](decisions/047-rabbitmq.md) · [Synchronous vs Asynchronous Communication](decisions/048-sync-vs-async-communication.md) · [Delivery Semantics and DLQ](decisions/050-delivery-semantics-dlq.md) |
| خرابی، HA و بازیابی | [Timeout, Retry and Deadline Budget](decisions/062-timeouts-retries-deadlines.md) · [Circuit Breaker](decisions/063-circuit-breaker.md) · [Bulkhead, Backpressure and Bounded Queues](decisions/064-bulkhead-and-backpressure.md) · [High Availability and Fenced Failover](decisions/065-high-availability-failover.md) · [Multi-Region Active-Passive vs Active-Active](decisions/066-multi-region-architecture.md) · [Backup, PITR and Restore Verification](decisions/067-backup-and-point-in-time-recovery.md) · [Disaster Recovery and RPO/RTO](decisions/068-disaster-recovery.md) · [Observability, SLI/SLO and Tracing](decisions/070-observability-sli-slo-tracing.md) |
| استقرار و انتشار تدریجی | [Containers vs Virtual Machines](decisions/071-containers-vs-vms.md) · [Kubernetes vs Simpler Orchestration](decisions/072-kubernetes-or-alternatives.md) · [CI/CD Pipeline and Artifact Promotion](decisions/073-ci-cd-pipeline.md) · [Rolling, Blue-Green and Canary Deployment](decisions/074-deployment-strategies.md) · [Feature Flags and Progressive Delivery](decisions/075-feature-flags.md) · [Expand-Contract Database Migration](decisions/076-database-schema-migration.md) |
| هویت و امنیت | [Secrets Management, KMS and Rotation](decisions/079-secrets-management-and-kms.md) · [OAuth 2.0, OpenID Connect and Session](decisions/080-oauth-oidc-session.md) · [RBAC vs ABAC / Authorization Policies](decisions/081-rbac-vs-abac.md) · [mTLS and Service Mesh](decisions/082-mtls-and-service-mesh.md) · [Multi-Tenant Data Isolation](decisions/083-multi-tenant-isolation.md) · [Encryption, Sensitive Data and Audit](decisions/084-data-encryption-and-privacy.md) |
| انتخاب زبان و پلتفرم | [.NET / ASP.NET Core](decisions/091-dotnet-aspnet-core.md) · [Java / Spring Boot](decisions/092-java-spring-boot.md) · [Node.js / TypeScript](decisions/093-nodejs-typescript.md) · [Python / FastAPI / Django](decisions/094-python-backend-data.md) · [Go / Golang Services](decisions/095-go-services.md) · [Rust for Performance-Critical Systems](decisions/096-rust-performance-critical.md) · [SPA vs SSR vs SSG](decisions/097-frontend-spa-ssr-ssg.md) · [Managed Service vs Self-Hosted](decisions/099-managed-vs-self-hosted.md) · [Build vs Buy and Technology Selection](decisions/100-build-vs-buy.md) |

## دسته‌بندی

- [سبک‌ها و مرزهای معماری (001–010)](#architecture)
- [انتخاب دیتابیس و مدل ذخیره‌سازی (011–020)](#databases)
- [مالکیت داده، مقیاس و تراکنش (021–030)](#data-consistency)
- [کش، Cluster و هماهنگی توزیع‌شده (031–040)](#cache-and-coordination)
- [API، Integration و پیام‌رسانی (041–054)](#api-and-messaging)
- [پلتفرم داده و تحلیل (055–060)](#data-platform)
- [پایداری، مقیاس و Observability (061–070)](#reliability)
- [زیرساخت، استقرار و CI/CD (071–078)](#deployment)
- [امنیت، هویت و جداسازی (079–084)](#security)
- [مهندسی نرم‌افزار و انتخاب فناوری (085–100)](#engineering)

## Architecture

**سبک‌ها و مرزهای معماری** — تصمیم‌های 001 تا 010

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 001 | [معماری Monolith / Monolith](decisions/001-monolith.md) | پروژه‌ای با یک تیم و فرآیندهای نزدیک به هم نیاز به انتشار واحد و تراکنش ساده دارد. |
| 002 | [مونولیت ماژولار / Modular Monolith](decisions/002-modular-monolith.md) | برنامه واحد رشد کرده و تغییر سفارش یا موجودی، کد بخش‌های دیگر را ناخواسته می‌شکند. |
| 003 | [انتخاب معماری میکروسرویس / Microservices Architecture](decisions/003-microservices.md) | چند تیم مستقل روی دامنه‌های متفاوت کار می‌کنند و یک بخش پرترافیک یا خرابی آن انتشار و دسترس‌پذیری همه قابلیت‌ها را مختل می‌کند. |
| 004 | [DDD و تعیین مرز دامنه / DDD and Bounded Context](decisions/004-domain-driven-design.md) | تیم‌های وام، پرداخت و حسابداری معنای متفاوتی از Customer و Status دارند و یک مدل مشترک همه را درگیر می‌کند. |
| 005 | [معماری Clean، Hexagonal و Ports & Adapters / Clean / Hexagonal Architecture](decisions/005-clean-hexagonal-architecture.md) | منطق رزرو یا محاسبه هزینه مستقیم به ORM، HTTP و سرویس بیرونی وابسته است و تست واحد به محیط واقعی نیاز دارد. |
| 006 | [معماری رویدادمحور / Event-Driven Architecture](decisions/006-event-driven-architecture.md) | ثبت سفارش باید گزارش، اعلان و تحلیل را فعال کند اما وابستگی هم‌زمان به همه مصرف‌کننده‌ها پاسخ را کند می‌کند. |
| 007 | [تفکیک مدل خواندن و نوشتن (CQRS) / CQRS](decisions/007-cqrs.md) | مدل تراکنشی برای گزارش و فیلتر پیچیده بار زیادی تحمل می‌کند و latency نوشتن را مختل می‌سازد. |
| 008 | [ثبت رویداد به‌عنوان منبع اصلی وضعیت / Event Sourcing](decisions/008-event-sourcing.md) | سیستم نیاز به بازسازی دقیق روند تغییر و state تاریخی دارد و ذخیره فقط آخرین وضعیت برای audit کافی نیست. |
| 009 | [مهاجرت تدریجی از Legacy / Strangler Fig Modernization](decisions/009-strangler-fig.md) | بازنویسی یک سامانه قدیمی بزرگ ریسک توقف و شکست گسترده دارد و چند قابلیت روزانه تغییر می‌کنند. |
| 010 | [معماری Serverless و توابع مبتنی بر رخداد / Serverless / FaaS](decisions/010-serverless.md) | پردازش فایل یا webhook بار نامنظم دارد و مدیریت سرور دائم برای تقاضای متناوب هزینه‌بر است. |

## Databases

**انتخاب دیتابیس و مدل ذخیره‌سازی** — تصمیم‌های 011 تا 020

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 011 | [انتخاب PostgreSQL برای OLTP / PostgreSQL](decisions/011-postgresql.md) | سامانه سفارش یا کیف پول به تراکنش، قیود رابطه‌ای، query ترکیبی و تکامل schema نیاز دارد. |
| 012 | [انتخاب Oracle Database / Oracle Database](decisions/012-oracle-database.md) | سازمان بانکداری یا ERP از Oracle، رویه‌های PL/SQL، DBA و قراردادهای جاری بهره می‌برد و تراکنش حساس و دسترس‌پذیری نیاز دارد. |
| 013 | [انتخاب SQL Server / Microsoft SQL Server](decisions/013-sql-server.md) | محصول سازمانی .NET و BI موجود با پایگاه SQL رابطه‌ای و مهارت T-SQL نیاز به یکپارچگی و عملیات قابل پشتیبانی دارد. |
| 014 | [انتخاب MySQL و InnoDB / MySQL / InnoDB](decisions/014-mysql.md) | یک محصول وب عمدتاً CRUD، query ساده و تیم باتجربه MySQL دارد و به تراکنش‌های رابطه‌ای نیاز دارد. |
| 015 | [انتخاب MongoDB و دیتابیس سندی / MongoDB / Document Database](decisions/015-mongodb.md) | محتوای محصول یا metadata شکل متغیر دارد و معمولاً به‌صورت یک سند کامل خوانده می‌شود. |
| 016 | [انتخاب Cassandra و Wide-column DB / Cassandra / Wide-Column Store](decisions/016-cassandra.md) | میلیون‌ها رخداد زمان‌محور در چند node باید با write بالا و خواندن بر کلید مشخص ذخیره شوند. |
| 017 | [انتخاب DynamoDB و Key-Value مدیریت‌شده / Managed Key-Value / DynamoDB](decisions/017-dynamodb-key-value.md) | سرویس سبد خرید یا session به دسترسی سریع بر کلید و مقیاس خودکار همراه با عملیات کم نیاز دارد. |
| 018 | [انتخاب موتور جست‌وجوی متنی / OpenSearch / Elasticsearch](decisions/018-search-engine.md) | کاربر جست‌وجو روی متن، فیلتر، facet و رتبه‌بندی دارد که query روی DB اصلی را سنگین می‌کند. |
| 019 | [انتخاب پایگاه سری‌زمانی / TSDB / Time-Series Database](decisions/019-time-series-database.md) | نمونه‌های Metric و تله‌متری با timestamp زیاد وارد می‌شوند و query اغلب پنجره زمانی و rollup است. |
| 020 | [انتخاب Graph Database برای روابط / Graph Database](decisions/020-graph-database.md) | تحلیل وابستگی سرویس‌ها و lineage نیازمند پیمایش چندمرحله‌ای مسیرهاست و joinهای مکرر SQL پرهزینه‌اند. |

## Data Consistency

**مالکیت داده، مقیاس و تراکنش** — تصمیم‌های 021 تا 030

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 021 | [مالکیت دیتابیس مستقل برای هر سرویس / Database per Service](decisions/021-database-per-service.md) | تیم سفارش و پرداخت باید schema و انتشار مستقل داشته باشند ولی query مستقیم روی جداول یکدیگر coupling ایجاد کرده است. |
| 022 | [انتخاب دیتابیس مشترک / Shared Database / Shared Schema](decisions/022-shared-database.md) | چند ماژول یا سرویس Legacy روی داده مرتبط عملیات اتمیک دارند و مهاجرت فوری به مالکیت فیزیکی جدا هزینه زیادی ایجاد می‌کند. |
| 023 | [Replication و Read Replica / Replication and Read Replicas](decisions/023-database-replication-read-replicas.md) | خواندن پرترافیک primary را اشباع کرده یا خرابی یک node دسترس‌پذیری DB را کاهش می‌دهد. |
| 024 | [شاردینگ دیتابیس / Database Sharding](decisions/024-database-sharding.md) | حجم داده و write از ظرفیت یک node مالک عبور کرده و افزایش منابع دیگر مقرون‌به‌صرفه نیست. |
| 025 | [پارتیشن‌بندی جدول / Table Partitioning](decisions/025-table-partitioning.md) | جدول رخداد حجیم روزانه رشد می‌کند و پاک‌سازی تاریخچه و query بازه زمانی روی کل جدول هزینه زیادی دارد. |
| 026 | [انتخاب Index و بهینه‌سازی Query / Index Strategy](decisions/026-database-indexing.md) | query با فیلتر و مرتب‌سازی روی جدول رشد یافته scan کامل انجام می‌دهد و latency p95 افزایش یافته است. |
| 027 | [انتخاب سطح تراکنش و Isolation / ACID and Transaction Isolation](decisions/027-acid-and-isolation.md) | دو درخواست هم‌زمان یک مانده یا موجودی مشترک را بررسی می‌کنند و احتمال oversell یا write skew وجود دارد. |
| 028 | [کنترل هم‌زمانی Optimistic و Pessimistic / Optimistic vs Pessimistic Locking](decisions/028-optimistic-vs-pessimistic-locking.md) | چند کاربر هم‌زمان یک رکورد یا ظرفیت آخرین Slot را تغییر می‌دهند و last-write-wins پذیرفتنی نیست. |
| 029 | [Idempotency و جلوگیری از اثر تکراری / Idempotency Keys and Deduplication](decisions/029-idempotency.md) | پاسخ ایجاد سفارش یا پرداخت در شبکه گم می‌شود و کلاینت یا Worker Retry انجام می‌دهد. |
| 030 | [Saga و جبران تراکنش توزیع‌شده / Saga: Orchestration vs Choreography](decisions/030-saga-orchestration-choreography.md) | ثبت سفارش نیازمند reserve موجودی و پرداخت در مخازن مستقل است و commit محلی ممکن است قبل از شکست سرویس بعدی انجام شود. |

## Cache and Coordination

**کش، Cluster و هماهنگی توزیع‌شده** — تصمیم‌های 031 تا 040

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 031 | [استفاده از Cache و الگوی Cache-Aside / Cache-Aside and Caching](decisions/031-cache-aside.md) | خواندن مکرر داده نسبتاً ثابت، فشار DB و latency را افزایش داده است و نتیجه ممکن است چند ثانیه stale قابل قبول باشد. |
| 032 | [انتخاب Redis به‌عنوان کش مشترک / Redis as Shared Cache](decisions/032-redis.md) | چند نمونه سرویس به وضعیت مشتق مشترک، شمارنده یا lookup سریع نیاز دارند و حافظه محلی هر نمونه ممکن است متفاوت باشد. |
| 033 | [انتخاب Cache Cluster، Redis Cluster یا Sentinel / Redis Cluster vs Sentinel](decisions/033-redis-cluster-vs-sentinel.md) | working set یا throughput از ظرفیت Primary Redis عبور می‌کند یا تیم به failover خودکار نیاز دارد. نیاز HA و نیاز شاردینگ یکسان نیستند. |
| 034 | [کش محلی، توزیع‌شده و Hybrid / Local vs Distributed Cache](decisions/034-local-vs-distributed-cache.md) | سرویس پرترافیک برای config و داده مرجع lookup زیاد دارد و Redis hop یا ناسازگاری cache محلی مشکل‌ساز است. |
| 035 | [سیاست نوشتن کش / Cache-Aside vs Write-Through vs Write-Behind](decisions/035-cache-write-policies.md) | نوشتن مکرر به داده کش‌شده ممکن است read-after-write را خراب کند یا فشار زیادی روی DB ایجاد کند. |
| 036 | [ابطال کش، TTL، Hot Key و Stampede / Cache Invalidation and Stampede Protection](decisions/036-cache-invalidation-and-stampede.md) | پس از تغییر داده، fill قدیمی کش را احیا می‌کند و انقضای هم‌زمان هزاران key موجب فشار origin می‌شود. |
| 037 | [استفاده از CDN و کش لبه / CDN and Edge Caching](decisions/037-cdn-edge-caching.md) | کاربران چند منطقه فایل و محتوای پرتکرار را از origin دوردست می‌گیرند و latency و bandwidth بالا است. |
| 038 | [محدودسازی نرخ و سهمیه / Distributed Rate Limiting](decisions/038-rate-limiting.md) | کاربر یا tenant پرترافیک می‌تواند ظرفیت API، provider یا بودجه منابع مشترک را از بین ببرد. |
| 039 | [قفل توزیع‌شده، Lease و Fencing Token / Distributed Lock, Lease and Fencing](decisions/039-distributed-lock-and-fencing.md) | چند Worker باید مالک یک resource شوند و Worker قدیمی پس از pause/expiry ممکن است دوباره بنویسد. |
| 040 | [Consistency، CAP و Quorum / CAP, Consistency Models and Quorum](decisions/040-consistency-and-cap.md) | در partition شبکه، پاسخ سریع در هر منطقه می‌تواند با حفظ حالت یکتا و سازگاری قوی رقابت کند. |

## API and Messaging

**API، Integration و پیام‌رسانی** — تصمیم‌های 041 تا 054

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 041 | [طراحی REST API / REST / HTTP APIs](decisions/041-rest-api.md) | کلاینت وب، موبایل و شرکای بیرونی نیاز به قرارداد خوانا و interoperable روی HTTP دارند. |
| 042 | [انتخاب gRPC در ارتباط سرویس‌ها / gRPC / Protocol Buffers](decisions/042-grpc.md) | سرویس‌های داخلی با پیام typed و call پرتعداد نیاز به قرارداد دقیق و ارتباط کم‌سربار دارند. |
| 043 | [انتخاب GraphQL / GraphQL](decisions/043-graphql.md) | رابط‌های مختلف به ترکیب فیلدهای متفاوت نیاز دارند و چند REST call باعث over/under-fetching شده است. |
| 044 | [درگاه API و Gateway Pattern / API Gateway](decisions/044-api-gateway.md) | چند API عمومی نیاز به احراز هویت، مسیریابی، rate limit و مشاهده‌پذیری مشترک دارند. |
| 045 | [انتخاب BFF برای وب و موبایل / Backend for Frontend (BFF)](decisions/045-backend-for-frontend.md) | موبایل و وب برای یک صفحه نیازهای متفاوت و چند فراخوانی backend دارند. توسعه UI به تغییر همه APIهای دامنه وابسته شده است. |
| 046 | [انتخاب Kafka برای رویداد و Stream / Apache Kafka / Partitioned Log](decisions/046-kafka.md) | رویداد حجم بالا باید برای چند مصرف‌کننده مستقل با ترتیب per-key، retention و replay قابل استفاده باشد. |
| 047 | [انتخاب RabbitMQ و صف کار / RabbitMQ / Work Queue](decisions/047-rabbitmq.md) | کارهایی مانند ارسال اعلان و پردازش فایل نیاز به routing، ack و retry دارند و مصرف‌کننده باید پس از تکمیل کار پیام را تعیین تکلیف کند. |
| 048 | [ارتباط هم‌زمان یا غیرهم‌زمان / Synchronous vs Asynchronous Communication](decisions/048-sync-vs-async-communication.md) | درخواست API برای نتیجه چند وابستگی کند منتظر است و شکست یکی کل پاسخ را مختل می‌کند. برخی عملیات در لحظه نیاز به تصمیم دارند. |
| 049 | [Outbox و Inbox تراکنشی / Transactional Outbox / Inbox](decisions/049-transactional-outbox-inbox.md) | نوشتن DB موفق و publish پیام ناموفق می‌شود یا consumer پیام تکراری دریافت می‌کند. |
| 050 | [At-least-once، Retry و Dead Letter Queue / Delivery Semantics and DLQ](decisions/050-delivery-semantics-dlq.md) | پیام ناسازگار یا provider خراب باعث Retry نامحدود و عقب‌ماندگی کل صف شده است. |
| 051 | [انتخاب Webhook و Callback / Webhooks and Callback Delivery](decisions/051-webhooks.md) | شریک بیرونی نیاز دارد از تغییر وضعیت پرداخت یا سفارش مطلع شود و polling زیاد منابع را مصرف می‌کند. |
| 052 | [ارتباط لحظه‌ای WebSocket و SSE / WebSocket vs SSE vs Polling](decisions/052-real-time-websocket-sse.md) | کلاینت چت، داشبورد یا وضعیت سفارش به update کم‌تأخیر نیاز دارد و polling پرتکرار ظرفیت API را مصرف می‌کند. |
| 053 | [Schema Registry و تکامل قرارداد رویداد / Schema Registry and Compatibility](decisions/053-schema-registry.md) | چند تولیدکننده و مصرف‌کننده event schema را مستقل تغییر می‌دهند و deploy جدید موجب شکست decode می‌شود. |
| 054 | [نسخه‌بندی API و سازگاری قرارداد / API Versioning and Contract Evolution](decisions/054-api-versioning-contract-evolution.md) | تغییر response یا مسیر API در حالی که کلاینت قدیمی هنوز فعال است باعث خرابی production می‌شود. |

## Data Platform

**پلتفرم داده و تحلیل** — تصمیم‌های 055 تا 060

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 055 | [پردازش Batch یا Stream / Batch vs Stream Processing](decisions/055-batch-vs-stream-processing.md) | داشبورد یا صورتحساب حجیم نیاز به تحلیل دارد اما سرعت به‌روزرسانی، هزینه محاسبه و رویداد دیررس متفاوت‌اند. |
| 056 | [CDC و انتقال تغییرات دیتابیس / Change Data Capture (CDC)](decisions/056-change-data-capture.md) | داده DB اصلی باید به جست‌وجو، انبار داده یا مقصد مهاجرت منتقل شود و polling updated_at حذف‌ها و وضعیت هم‌زمان را دقیق پوشش نمی‌دهد. |
| 057 | [انتخاب Object Storage برای فایل / Object Storage vs Database BLOB](decisions/057-object-storage-vs-database-blob.md) | کاربران فایل چندمگابایتی یا ویدیو بارگذاری می‌کنند و نگهداری binary در SQL backup و throughput API را سنگین می‌کند. |
| 058 | [انتخاب دیتابیس تحلیلی و OLAP / OLTP vs OLAP / Data Warehouse](decisions/058-olap-warehouse.md) | گزارش روی میلیاردها ردیف باعث scan سنگین و contention در DB عملیاتی شده است. |
| 059 | [جست‌وجوی برداری و Hybrid Retrieval / Vector Search and Hybrid Retrieval](decisions/059-vector-search.md) | جست‌وجوی متن exact match برای پرسش معنایی یا پیشنهاد مشابه کافی نیست و retrieval باید کیفیت قابل اندازه‌گیری داشته باشد. |
| 060 | [انتخاب Data Lake، Lakehouse و جدول تراکنشی / Data Lake / Lakehouse](decisions/060-data-lake-and-lakehouse.md) | چند تیم حجم بزرگ داده خام و ساخت‌یافته تولید می‌کنند و علاوه بر نگهداری ارزان به snapshot، schema evolution و query سازگار نیاز دارند. |

## Reliability

**پایداری، مقیاس و Observability** — تصمیم‌های 061 تا 070

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 061 | [Load Balancer و توزیع بار / Load Balancing and Service Discovery](decisions/061-load-balancing.md) | چند instance خدمت‌رسان هستند و توزیع نامتوازن یا ارسال درخواست به node خراب latency و خطا را افزایش می‌دهد. |
| 062 | [Timeout، Retry، Backoff و Jitter / Timeout, Retry and Deadline Budget](decisions/062-timeouts-retries-deadlines.md) | عدم پاسخ سرویس بیرونی requestها را معلق کرده و Retry هم‌زمان از چند لایه فشار مضاعف می‌سازد. |
| 063 | [انتخاب Circuit Breaker و Health Gate / Circuit Breaker](decisions/063-circuit-breaker.md) | وابستگی دچار خطا یا کندی شده و هر تلاش جدید منابع worker و صف را اشغال می‌کند. |
| 064 | [جداسازی منابع و Backpressure / Bulkhead, Backpressure and Bounded Queues](decisions/064-bulkhead-and-backpressure.md) | tenant یا provider کند تمام thread pool، memory یا صف را اشغال و سایر workloadها را مختل می‌کند. |
| 065 | [HA و Failover بدون Split-Brain / High Availability and Fenced Failover](decisions/065-high-availability-failover.md) | از دسترس خارج شدن node نباید عملیات پذیرفته‌شده را به وضعیت دو مالک یا از دست رفتن غیرمجاز داده تبدیل کند. |
| 066 | [معماری چندمنطقه‌ای و مالکیت نوشتن / Multi-Region Active-Passive vs Active-Active](decisions/066-multi-region-architecture.md) | کاربران جهانی به latency محلی و سازمان به تاب‌آوری خرابی منطقه‌ای یا الزام جابه‌جایی داده نیاز دارند. |
| 067 | [Backup و Point-in-Time Recovery / Backup, PITR and Restore Verification](decisions/067-backup-and-point-in-time-recovery.md) | replica خطای حذف داده یا corruption منطقی را هم بازتولید می‌کند و بازیابی نیاز به نسخه تاریخی قابل اعتماد دارد. |
| 068 | [برنامه Disaster Recovery / Disaster Recovery and RPO/RTO](decisions/068-disaster-recovery.md) | خرابی ناحیه، از دست رفتن کنترل‌پلین یا کلیدهای داده نیاز به بازیابی کل سرویس و وابستگی‌های آن دارد. |
| 069 | [لاگ متمرکز و Structured Logging / Centralized Structured Logging](decisions/069-centralized-logging.md) | در incident یافتن خطا میان nodeها و ارتباط چند request دشوار است و لاگ محلی با restart ممکن است از دسترس خارج شود. |
| 070 | [Observability، Tracing و SLI/SLO / Observability, SLI/SLO and Tracing](decisions/070-observability-sli-slo-tracing.md) | میانگین latency سالم به نظر می‌رسد ولی کاربران tail latency و failure زنجیره سرویس را تجربه می‌کنند. |

## Deployment

**زیرساخت، استقرار و CI/CD** — تصمیم‌های 071 تا 078

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 071 | [Container یا VM / Containers vs Virtual Machines](decisions/071-containers-vs-vms.md) | اپلیکیشن در محیط توسعه و staging رفتار متفاوت دارد و نصب dependency روی سرورها زمان‌بر است. |
| 072 | [انتخاب Kubernetes / Kubernetes vs Simpler Orchestration](decisions/072-kubernetes-or-alternatives.md) | تعداد سرویس‌ها، نسخه‌ها و replicaها رشد کرده و deploy، health، scaling و discovery دستی قابل اتکا نیست. |
| 073 | [CI/CD و ارتقای Artifact / CI/CD Pipeline and Artifact Promotion](decisions/073-ci-cd-pipeline.md) | Build دستی و deploy وابسته به فرد باعث تفاوت محیط‌ها، خطای release و عدم قابلیت بازگشت شده است. |
| 074 | [انتخاب Rolling، Blue-Green یا Canary / Rolling, Blue-Green and Canary Deployment](decisions/074-deployment-strategies.md) | نسخه جدید ممکن است latency و خطای کاربران را افزایش دهد و rollback باید سریع و قابل کنترل باشد. |
| 075 | [Feature Flag و انتشار تدریجی قابلیت / Feature Flags and Progressive Delivery](decisions/075-feature-flags.md) | قابلیت تازه می‌خواهد مستقل از deploy کد برای گروهی از کاربران فعال و در صورت خطا سریع متوقف شود. |
| 076 | [مهاجرت Schema بدون توقف و Expand-Contract / Expand-Contract Database Migration](decisions/076-database-schema-migration.md) | تغییر نام یا حذف ستون/جدول می‌تواند نسخه قدیم برنامه را هنگام rolling deploy بشکند و rollback را ناممکن کند. |
| 077 | [مدیریت Configuration نسخه‌دار / Distributed Configuration Management](decisions/077-distributed-configuration.md) | چند نمونه برنامه تنظیمات متفاوت دارند و تغییر دستی config موجب drift و مشکل rollback می‌شود. |
| 078 | [مدیریت وابستگی و زنجیره تأمین نرم‌افزار / Supply Chain Security and Dependency Management](decisions/078-software-supply-chain.md) | نسخه کتابخانه یا image mutable و provenance نامعتبر می‌تواند build و deployment را غیرقابل بازتولید یا ناامن کند. |

## Security

**امنیت، هویت و جداسازی** — تصمیم‌های 079 تا 084

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 079 | [مدیریت Secret، KMS و چرخش کلید / Secrets Management, KMS and Rotation](decisions/079-secrets-management-and-kms.md) | کلیدها و رمز DB در config یا کد ثابت پخش شده‌اند و revoke یا rotation دشوار است. |
| 080 | [انتخاب OAuth، OIDC و مدیریت Session / OAuth 2.0, OpenID Connect and Session](decisions/080-oauth-oidc-session.md) | چند محصول به ورود مشترک و دسترسی محدود API نیاز دارند و هر برنامه نمی‌تواند چرخه کامل رمز و identity خود را اداره کند. |
| 081 | [انتخاب RBAC، ABAC و سیاست مجوز / RBAC vs ABAC / Authorization Policies](decisions/081-rbac-vs-abac.md) | نقش‌ها، tenant و محدودیت‌های مالکیت منابع زیاد شده‌اند و بررسی پراکنده در controller باعث نشت دسترسی می‌شود. |
| 082 | [mTLS و Service Mesh / mTLS and Service Mesh](decisions/082-mtls-and-service-mesh.md) | ده‌ها سرویس داخلی به identity سرویس، رمزنگاری در مسیر و policy ترافیک مشترک نیاز دارند ولی تنظیم دستی پراکنده است. |
| 083 | [جداسازی داده در سامانه چندمستاجری / Multi-Tenant Data Isolation](decisions/083-multi-tenant-isolation.md) | SaaS برای چند سازمان مشترک اجرا می‌شود و query، cache و backup ممکن است داده یک Tenant را به دیگری نشان دهد. |
| 084 | [رمزنگاری، داده حساس و Audit / Encryption, Sensitive Data and Audit](decisions/084-data-encryption-and-privacy.md) | مدارک، شناسه‌ها یا credentialها در دیتابیس، backup، log و جریان شبکه منتشر می‌شوند و سطح دسترسی بیش از نیاز خطر افشا ایجاد می‌کند. |

## Engineering

**مهندسی نرم‌افزار و انتخاب فناوری** — تصمیم‌های 085 تا 100

| ADR | تصمیم معماری (فارسی / English) | مسئله کلیدی |
| --- | --- | --- |
| 085 | [انتخاب Unit، Integration، Contract و E2E Test / Testing Strategy and Contract Tests](decisions/085-testing-strategy.md) | تست‌های E2E طولانی و flaky شده‌اند و خطاهای concurrency یا contract در production دیده می‌شوند. |
| 086 | [مالکیت سرویس و مرز تیم‌ها / Service Ownership and Team Topology](decisions/086-team-ownership-service-boundaries.md) | هر تغییر ساده نیازمند هماهنگی چند تیم و incident فاقد مسئول مشخص است. ساختار تیم با مرز داده و انتشار هم‌راستا نیست. |
| 087 | [انتخاب Micro-frontend یا Frontend ماژولار / Micro-frontend vs Modular Frontend](decisions/087-micro-frontends.md) | چند تیم مستقل UI بخش‌های بزرگ محصول را توسعه می‌دهند و deploy مشترک frontend باعث انتظار و coupling شده است. |
| 088 | [زمان‌بند، Background Job و اجرای پایدار / Job Scheduler and Background Workers](decisions/088-job-scheduler.md) | کار دوره‌ای، پردازش فایل یا اعلان باید با crash Worker بازیابی شود و cron تکراری روی replicaها اجرای مضاعف می‌سازد. |
| 089 | [انتخاب Workflow Engine یا State Machine / Workflow Engine vs Custom State Machine](decisions/089-workflow-engine.md) | فرایند چندمرحله‌ای مانند وام، حذف داده یا تسویه ممکن است چند روز طول بکشد و استعلام، Retry و تایید انسانی داشته باشد. |
| 090 | [انتخاب ORM، SQL و Repository Pattern / ORM vs Explicit SQL / Repository](decisions/090-orm-vs-sql.md) | ORM کار CRUD را سریع می‌کند ولی query پیچیده، N+1، locking و latency مسیر مالی قابل مشاهده نیست. |
| 091 | [انتخاب .NET و ASP.NET Core / .NET / ASP.NET Core](decisions/091-dotnet-aspnet-core.md) | تیم backend سازمانی به سرویس typed، API، async I/O، integration دیتابیس و ابزار پشتیبانی نیاز دارد. |
| 092 | [انتخاب Java و Spring Boot / Java / Spring Boot](decisions/092-java-spring-boot.md) | سامانه enterprise با منطق دامنه پیچیده، integration پیام‌رسان و transaction framework آشنا نیاز به نگه‌داری بلندمدت دارد. |
| 093 | [انتخاب Node.js و TypeScript / Node.js / TypeScript](decisions/093-nodejs-typescript.md) | سرویس BFF، Webhook یا I/O gateway باید اتصال و fan-out زیاد با تیم JavaScript/TypeScript مدیریت کند. |
| 094 | [انتخاب Python برای Backend و Data / Python / FastAPI / Django](decisions/094-python-backend-data.md) | تیم داده و ML در Python ابزار آماده دارد و می‌خواهد API، پردازش batch یا inference را در stack مشترک بسازد. |
| 095 | [انتخاب Go برای سرویس و زیرساخت / Go / Golang Services](decisions/095-go-services.md) | سرویس زیرساختی پرترافیک مانند proxy یا scheduler به concurrency، deploy ساده و کنترل saturation نیاز دارد. |
| 096 | [انتخاب Rust برای مسیر حساس به کارایی / Rust for Performance-Critical Systems](decisions/096-rust-performance-critical.md) | موتور تطبیق، پردازش پروتکل یا hot path بسیار حساس به latency و رفتار حافظه است و crash یا خطای memory اهمیت زیادی دارد. |
| 097 | [انتخاب SPA، Server-Side Rendering و SSG / SPA vs SSR vs SSG](decisions/097-frontend-spa-ssr-ssg.md) | وب عمومی نیاز به SEO و بارگذاری اولیه سریع دارد، اما پنل داخلی تعامل پیچیده و state کلاینت می‌خواهد. |
| 098 | [انتخاب سرویس‌دهی مدل و MLOps / ML Serving and MLOps](decisions/098-model-serving-and-mlops.md) | مدل‌های ML با نسخه و quality متفاوت منتشر می‌شوند و load ناگهانی یا cold start باعث افزایش latency و rollback دشوار است. |
| 099 | [سرویس مدیریت‌شده یا Self-hosted / Managed Service vs Self-Hosted](decisions/099-managed-vs-self-hosted.md) | تیم باید بین بهره‌برداری DB، broker یا cluster خودش و خرید سرویس مدیریت‌شده انتخاب کند. هزینه واقعی پشتیبانی و incident نامعلوم است. |
| 100 | [انتخاب ساخت داخلی یا خرید راهکار / Build vs Buy and Technology Selection](decisions/100-build-vs-buy.md) | یک قابلیت عمومی مانند هویت، workflow یا payment integration نیاز فوری دارد اما تیم زمان محدود و الزامات خاص دارد. |

## روش استفاده در مصاحبه و پروژه

- مشکل و invariant اصلی را با مثال مشخص تعریف کنید.
- معیارهای تصمیم را با SLO، ظرفیت، هزینه و مدل خرابی اولویت‌بندی کنید.
- حداقل گزینه‌های قابل پیاده‌سازی را با معیارهای یکسان مقایسه کنید.
- انتخاب و شرایطی را که تحت آن معتبر است ثبت کنید.
- برای هر مزیت و ریسک، آزمون عملی یا شاخص پایش تعریف کنید.
- بعد از نتیجه PoC، rollout و rollback را در ADR پروژه مستند کنید.

[قالب ADR قابل تکمیل](ADR-TEMPLATE.md) · [بازگشت به فهرست پروژه](../README.md)

</div>
