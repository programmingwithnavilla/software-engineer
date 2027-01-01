<div dir="rtl">

# 68 — Airline Disruption Rebooking

**سامانه بازآرایی سفر پس از اختلال پرواز** — Mass disruption, itinerary consistency, seat reservation saga

[فهرست همه تمرین‌ها](../../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

در لغو یا تأخیر پرواز، هزاران مسافر باید گزینه جایگزین سازگار با itinerary داشته باشند. سیستم باید صندلی موقت و تغییر قطعی itinerary را بدون ناهماهنگی کنترل کند.

### مرز سامانه

مسیر‌یابی پرواز واقعی، ایمنی عملیاتی و تعیین سیاست حقوق مسافر خارج از rebooking service است.

### نیازمندی‌های عملکردی

- دریافت disruption نسخه‌دار و یافتن bookingهای آسیب‌دیده
- ساخت گزینه itinerary با constraints و availability تقریبی
- hold صندلی جدید و دریافت انتخاب مسافر یا policy مجاز
- تأیید مسیر تازه، آزادسازی مسیر قبلی و اطلاع‌رسانی

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | پیک disruption 50,000 booking/min و 5,000 alternative search/s. inventory API محدودیت جدا دارد. |
| SLO | p95 جست‌وجوی گزینه زیر 1s در ظرفیت پذیرش. p99 شروع پردازش booking زیر 2min پس از event پذیرفته. هیچ itinerary ناپایدار به عنوان confirmed نشان داده نشود. |
| Core Invariant | یک booking حداکثر یک itinerary فعال تأییدشده. hold جایگزین قبل از release مسیر قبلی تا حد policy معتبر باشد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Rebooking Worker`، C4 برای `Alternative Planner`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Airline Disruption Rebooking](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Passenger | Person | Selects alternate itinerary |
| Flight Operations | External System | Reports disruption |
| Inventory Reservation System | External System | Owns flight seat availability |
| Notification Platform | External System | Delivers changes |
| Airline Disruption Rebooking | Software System | Mass disruption, itinerary consistency, seat reservation saga |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Passenger | Airline Disruption Rebooking | Selects and tracks alternative |
| 2 | Flight Operations | Airline Disruption Rebooking | Publishes disruption |
| 3 | Airline Disruption Rebooking | Inventory Reservation System | Holds confirms and releases seats |
| 4 | Airline Disruption Rebooking | Notification Platform | Sends booking change notices |

### C2 — Container Diagram

</div>

![C2 — Airline Disruption Rebooking](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Rebooking API | Spring Boot | Passenger options and confirmation |
| Rebooking DB | PostgreSQL | Booking versions and saga actions |
| Disruption Stream | Kafka | Durable disruption work |
| Rebooking Worker | Java Worker | Plans and executes itinerary saga |
| Flight Option Index | Search Index | Approximate alternative availability |

#### تصمیم و مسیر طراحی

- option index فقط candidate و score policy version باشد.
- همه legهای جایگزین با hold idempotent رزرو شوند. نتیجه unknown query شود.
- پس از confirmed legs، active itinerary CAS و release مسیر قبلی بر policy. شکست جزئی جبران و review شود.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Flight Operations | Disruption Stream | Disruption event / Kafka |
| 2 | Passenger | Rebooking API | Alternative and select / HTTPS |
| 3 | Rebooking API | Rebooking DB | Commits selection / SQL |
| 4 | Rebooking API | Flight Option Index | Searches candidates / HTTPS |
| 5 | Disruption Stream | Rebooking Worker | Consumes work / Kafka |
| 6 | Rebooking Worker | Flight Option Index | Finds alternatives / HTTPS |
| 7 | Rebooking Worker | Rebooking DB | Commits saga state / SQL |
| 8 | Rebooking Worker | Inventory Reservation System | Hold confirm release / HTTPS |
| 9 | Rebooking Worker | Notification Platform | Notifies outcome / HTTPS |
| 10 | Rebooking DB | Disruption Stream | Selection work outbox / CDC |

### C3 — Component Diagram

Container انتخاب‌شده `Rebooking Worker`.

</div>

![C3 — Airline Disruption Rebooking](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Disruption Handler | Java | Handles booking work |
| Rebooking Coordinator | Java | Runs itinerary saga |
| Alternative Planner | Java | Ranks viable itinerary options |
| Inventory Adapter | HTTP Client | Reserves and queries seat legs |
| Rebooking Repository | Java / JDBC | Commits booking version and operations |
| Notice Adapter | HTTP Client | Notifies final outcome |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Disruption Stream | Disruption Handler | Kafka |
| 2 | Disruption Handler | Rebooking Coordinator | Runs impacted booking |
| 3 | Rebooking Coordinator | Alternative Planner | Builds alternative |
| 4 | Alternative Planner | Flight Option Index | Search / HTTPS |
| 5 | Rebooking Coordinator | Inventory Adapter | Holds and confirms legs |
| 6 | Inventory Adapter | Inventory Reservation System | HTTPS |
| 7 | Rebooking Coordinator | Rebooking Repository | Commits saga status |
| 8 | Rebooking Repository | Rebooking DB | SQL |
| 9 | Rebooking Coordinator | Notice Adapter | Sends outcome |
| 10 | Notice Adapter | Notification Platform | HTTPS |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Alternative Planner`. نوع `AlternativePlanner` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Airline Disruption Rebooking](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `AlternativePlanner` | class | Ranks feasible routes |
| `BookingSnapshot` | class | Current booking |
| `FlightOption` | class | Candidate leg |
| `RebookPolicy` | class | Business constraints |
| `ItineraryPlan` | class | Candidate plan |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `AlternativePlanner` | `BookingSnapshot` | checks |
| `AlternativePlanner` | `FlightOption` | composes |
| `AlternativePlanner` | `RebookPolicy` | applies |
| `AlternativePlanner` | `ItineraryPlan` | returns |

### ERD — Logical Data Model

</div>

![ERD — Airline Disruption Rebooking](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `DISRUPTION` | `PK id`, `flight_id`, `source_version`, `kind` | Flight change |
| `BOOKING` | `PK id`, `passenger_ref`, `active_itinerary_id`, `version`, `state` | Booking pointer |
| `ITINERARY` | `PK id`, `FK booking_id`, `version`, `state` | Route revision |
| `ITINERARY_LEG` | `PK itinerary_id + leg_no`, `FK itinerary_id`, `flight_id`, `hold_ref` | Flight leg |
| `REBOOK_SAGA` | `PK id`, `FK booking_id`, `FK disruption_id`, `target_itinerary_id`, `state`, `version` | Rebooking workflow |
| `SAGA_ACTION` | `PK operation_id`, `FK saga_id`, `leg_no`, `kind`, `state` | External effect |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `BOOKING` | `ITINERARY` | 1 : 0..* |
| `ITINERARY` | `ITINERARY_LEG` | 1 : 1..* |
| `BOOKING` | `REBOOK_SAGA` | 1 : 0..* |
| `DISRUPTION` | `REBOOK_SAGA` | 1 : 0..* |
| `REBOOK_SAGA` | `SAGA_ACTION` | 1 : 0..* |

#### قیود داده و مرز سازگاری

unique فعال rebook saga per booking/version. inventory hold operation ID. active itinerary pointer فقط پس از تأیید legs. وضعیت unknown مسیر جدا.

### قراردادهای API و Integration

`POST /disruptions/events`، `GET /bookings/{id}/alternatives`، `POST /bookings/{id}:rebook`، `GET /rebookings/{id}`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | شکست leg دوم باعث release hold موفق اول یا reconcile unknown می‌شود. active itinerary تا تعیین تکلیف قطعی تغییر نمی‌کند. |
| Security / Privacy | passenger ownership، محدودیت تماس و notification، audit تغییر booking و scope دسترسی اپراتور. |
| SLIs & Monitoring | bookings pending، hold conflict، alternative coverage، unknown inventory و failed rebooking. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| second leg fails | اولین hold release شود و مسیر قبلی طبق policy حفظ گردد. |
| concurrent choices | فقط یک itinerary active commit شود. |
| regional storm | 50k booking/min با age budget و rate limit. |

### سؤال دفاع معماری Technical Team Lead

اگر صندلی در لیست گزینه آزاد ولی هنگام انتخاب فروخته شده باشد؟

**پاسخ پیشنهادی**

فهرست تقریبی است. hold authoritative ممکن است رد شود، گزینه جایگزین بازسازی می‌شود و booking قبلی تا انتقال قطعی مدیریت می‌شود.

### Architecture Decision Record

**تصمیم محوری** — Orchestrated itinerary rebooking with durable seat holds

جلوگیری از itinerary کاذب و استقلال inventory.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../../README.md)

</div>
