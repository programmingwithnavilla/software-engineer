<div dir="rtl">

# 59 — Online Examination and Grading

**پلتفرم آزمون آنلاین و تصحیح** — Autosave, deadline, deterministic grading

[فهرست تمرین‌های ۴۱ تا ۷۰](../README.md) · [ADR تصمیم معماری](ADR.md)

## صورت مسئله

هزاران شرکت‌کننده هم‌زمان آزمون می‌دهند. پاسخ‌ها باید ذخیره و در مهلت مشخص submit شوند. نمره از نسخه سؤال و rubric قابل بازتولید باشد.

### مرز سامانه

طراحی محتوای سؤال و صحت علمی rubric بر عهده مسئول آزمون است.

### نیازمندی‌های عملکردی

- ثبت آزمون نسخه‌دار و تخصیص attempt با زمان پایان
- autosave پاسخ نسخه‌دار و بازیابی بعد از reconnect
- submit نهایی idempotent یا auto-submit در deadline
- grading خودکار و بررسی انسانی، انتشار grade با audit

### نیازمندی‌های غیرعملکردی و تخمین ظرفیت (فرض آزمون)

| معیار | هدف تمرینی |
| --- | --- |
| Traffic & Capacity | 100,000 داوطلب هم‌زمان. autosave هر 10s حدود 10,000 write/s، پیک submit 20,000/s نزدیک پایان. |
| SLO | p95 autosave durable زیر 200ms. Availability ثبت پاسخ هدف 99.99%. p95 submit ack زیر 500ms در ظرفیت پیک. |
| Core Invariant | نمره فقط از پاسخ‌های commit‌شده تا deadline و نسخه rubric همان attempt محاسبه شود. submit تکراری نتیجه واحد. |

اهداف عددی فرض طراحی هستند و در benchmark و آزمایش خطا باید سنجیده شوند. ظرفیت payload، replication، ایندکس و ترافیک داخلی متناسب با مدل داده جدا ارزیابی می‌شود.

**خواسته‌های سؤال**

طراحی C1، C2، C3 برای `Exam API`، C4 برای `Deadline Policy`، ERD، قرارداد API، سناریوی خرابی و ADR تصمیم محوری.

## پاسخ معماری

### C1 — System Context Diagram

</div>

![C1 — Online Examination and Grading](diagrams/01-context.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/01-context.dot)

| عنصر | نوع | مسئولیت |
| --- | --- | --- |
| Candidate | Person | Answers and submits exam |
| Exam Author | Person | Publishes rubric and reviews grade |
| Online Examination and Grading | Software System | Autosave, deadline, deterministic grading |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Candidate | Online Examination and Grading | Takes exam and submits answers |
| 2 | Exam Author | Online Examination and Grading | Publishes exam and reviews grade |

### C2 — Container Diagram

</div>

![C2 — Online Examination and Grading](diagrams/02-container.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/02-container.dot)

| Container | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Exam API | Spring Boot | Attempt and answer operations |
| Authoring API | Spring Boot | Versioned exam and rubric |
| Exam DB | PostgreSQL | Attempt state and answers |
| Grading Queue | Kafka | Durable submitted attempts |
| Grading Worker | Java Worker | Calculates versioned grades |
| Review Console | React SPA | Exam and manual grading view |
| Submission Deadline Worker | Java Worker | Finalizes expired attempts |

#### تصمیم و مسیر طراحی

- هر جواب با attempt/version durable ذخیره شود.
- زمان DB و state در تراکنش cutoff را enforce کند. auto-submit نیز همان transition را اجرا کند.
- grading job فقط از submission frozen با rubric digest استفاده و نتیجه را نسخه‌دار ثبت کند.

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Candidate | Exam API | Autosave and submit / HTTPS |
| 2 | Exam Author | Review Console | Browser / HTTPS |
| 3 | Review Console | Authoring API | Exam publishing / HTTPS |
| 4 | Authoring API | Exam DB | Commits exam version / SQL |
| 5 | Exam API | Exam DB | Stores answers and submit / SQL |
| 6 | Exam DB | Grading Queue | Submit outbox / CDC |
| 7 | Grading Queue | Grading Worker | Consumes / Kafka |
| 8 | Grading Worker | Exam DB | Commits grade / SQL |
| 9 | Review Console | Exam API | Manual review / HTTPS |
| 10 | Submission Deadline Worker | Exam DB | Claims due attempts / SQL |
| 11 | Submission Deadline Worker | Exam API | Requests idempotent finalize / gRPC |

### C3 — Component Diagram

Container انتخاب‌شده `Exam API`.

</div>

![C3 — Online Examination and Grading](diagrams/03-component.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/03-component.dot)

| Component | فناوری نمونه | مسئولیت |
| --- | --- | --- |
| Attempt Controller | Java | Authenticates candidate and revision |
| Answer Service | Java | Saves and submits answers |
| Deadline Policy | Java | Checks authoritative cutoff |
| Submission Finalizer | Java | Freezes answer revision |
| Attempt Repository | Java / JDBC | Commits answer and outbox |

| # | مبدأ | مقصد | تعامل / پروتکل |
| --- | --- | --- | --- |
| 1 | Candidate | Attempt Controller | HTTPS |
| 2 | Review Console | Attempt Controller | Manual review / HTTPS |
| 3 | Attempt Controller | Answer Service | Saves or submits |
| 4 | Answer Service | Deadline Policy | Validates time and state |
| 5 | Answer Service | Submission Finalizer | Freezes submission |
| 6 | Answer Service | Attempt Repository | Commits answer version |
| 7 | Submission Finalizer | Attempt Repository | Commits submitted state |
| 8 | Attempt Repository | Exam DB | SQL |
| 9 | Submission Deadline Worker | Attempt Controller | gRPC |

### C4 — Code / Class Diagram

Component انتخاب‌شده `Deadline Policy`. نوع `DeadlinePolicy` رفتار محوری را پیاده می‌کند. برای Go، Rust و زبان‌های دیگر، کلاس‌ها نمایش مفهومی UML از type، trait/interface و عملیات متناظر هستند.

</div>

![C4 — Online Examination and Grading](diagrams/04-code-class.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/04-code-class.dot)

| کلاس / رابط | نوع | مسئولیت |
| --- | --- | --- |
| `DeadlinePolicy` | class | Enforces cutoff |
| `AttemptState` | class | Attempt state |
| `AnswerRevision` | class | Proposed response |
| `Decision` | class | Save or reject |

| مبدأ | مقصد | رابطه UML |
| --- | --- | --- |
| `DeadlinePolicy` | `AttemptState` | checks |
| `DeadlinePolicy` | `AnswerRevision` | validates |
| `DeadlinePolicy` | `Decision` | returns |

### ERD — Logical Data Model

</div>

![ERD — Online Examination and Grading](diagrams/05-database-erd.png)

<div dir="rtl">

[فایل منبع قابل ویرایش Graphviz](diagrams/05-database-erd.dot)

| Entity | کلیدها و فیلدهای اصلی | مسئولیت |
| --- | --- | --- |
| `EXAM_VERSION` | `PK id`, `exam_id`, `rubric_digest`, `duration_sec` | Pinned exam |
| `ATTEMPT` | `PK id`, `FK exam_version_id`, `candidate_id`, `ends_at`, `state`, `version` | Attempt |
| `ANSWER` | `PK attempt_id + question_id`, `FK attempt_id`, `revision`, `payload_ref`, `saved_at` | Latest committed answer |
| `SUBMISSION` | `PK id`, `FK UQ attempt_id`, `answer_digest`, `submitted_at` | Frozen answers |
| `GRADE` | `PK id`, `FK submission_id`, `rubric_digest`, `score`, `revision` | Grade history |

| Entity والد | Entity وابسته | Cardinality |
| --- | --- | --- |
| `EXAM_VERSION` | `ATTEMPT` | 1 : 0..* |
| `ATTEMPT` | `ANSWER` | 1 : 0..* |
| `ATTEMPT` | `SUBMISSION` | 1 : 0..1 |
| `SUBMISSION` | `GRADE` | 1 : 0..* |

#### قیود داده و مرز سازگاری

DB time cutoff authoritative. unique attempt submit. پاسخ با revision قدیمی overwrite نشود. grading از answer digest ثابت انجام شود.

### قراردادهای API و Integration

`POST /exam-attempts`، `PUT /attempts/{id}/answers/{question}` با revision، `POST /attempts/{id}:submit`، `GET /attempts/{id}/grade`.

در عملیات تغییردهنده دارای retry، شناسه عملیات یا revision در مرز authoritative بررسی شود. ورودی، مالکیت و transition نامعتبر طبق قرارداد پروتکل رد شوند.

### Reliability، Security و Observability

| محور | پاسخ معماری |
| --- | --- |
| Failure & Recovery | اگر autosave response گم شود، client همان answer revision را retry می‌کند. submission freeze فقط از آخرین commit استفاده و receipt بازیابی می‌شود. |
| Security / Privacy | candidate ACL، سؤال تا زمان مجاز، encryption پاسخ، audit grading و کنترل نقش انتشار نمره. |
| SLIs & Monitoring | autosave error، submit queue backlog، late answer reject، grade mismatch و duplicate submission. |

### سناریوهای اعتبارسنجی

| تست | معیار پذیرش |
| --- | --- |
| connection loss | آخرین revision تأییدشده بازیابی شود. |
| submit race | فقط یک submission و grade request ایجاد شود. |
| load | 20k submit/s با p95 ≤500ms. |

### سؤال دفاع معماری Technical Team Lead

اگر کاربر قبل از deadline پاسخ را ارسال کند ولی در سرور بعد از deadline برسد؟

**پاسخ پیشنهادی**

ملاک باید سیاست اعلام‌شده باشد. در این طراحی زمان commit معتبر سرور کنترل می‌شود و client آخرین receipt موفق را می‌بیند.

### Architecture Decision Record

**تصمیم محوری** — Durable incremental answers and atomic submission freeze

بازیابی پس از قطع و نمره قابل دفاع.

[مطالعه ADR کامل شامل گزینه‌ها، پیامدها، rollout، rollback و شرایط بازنگری](ADR.md)

[بازگشت به فهرست](../README.md)

</div>
