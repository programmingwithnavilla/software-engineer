<div dir="rtl">

# ۱۰ تمرین طراحی معماری نرم‌افزار با C4

در این مجموعه، ده سؤال امتحانی در سه درجهٔ سختی داریم. هر سؤال شامل صورت مسئله، نیازمندی‌ها، پاسخ پیشنهادی، نمودارهای تصویری C1 تا C4، طراحی دیتابیس (ERD) و راهکار نیازمندی‌های غیرعملکردی است.

## فهرست تمرین‌ها

| شماره | صورت مسئله | درجه سختی | Container در C3 | Component در C4 | ADR |
| ---: | --- | --- | --- | --- | --- |
| 1 | [سامانه امانت کتابخانه](./01-library/README.md) | مقدماتی | `Library API` | `Loan Policy` | [ADR](./01-library/ADR.md) |
| 2 | [سامانه نوبت‌دهی درمانگاه](./02-appointment/README.md) | مقدماتی | `Appointment API` | `Availability Policy` | [ADR](./02-appointment/ADR.md) |
| 3 | [سامانه درخواست و تأیید هزینه سازمانی](./03-expense/README.md) | مقدماتی | `Expense API` | `Approval Policy` | [ADR](./03-expense/ADR.md) |
| 4 | [سامانه ثبت سفارش فروشگاه آنلاین](./04-ecommerce/README.md) | متوسط | `Order API` | `Inventory Service` | [ADR](./04-ecommerce/ADR.md) |
| 5 | [سامانه رزرو صندلی و فروش بلیت](./05-ticketing/README.md) | متوسط | `Reservation API` | `Seat Hold Policy` | [ADR](./05-ticketing/ADR.md) |
| 6 | [سامانه پردازش و تبدیل فایل](./06-file-processing/README.md) | متوسط | `Conversion Worker` | `File Converter` | [ADR](./06-file-processing/ADR.md) |
| 7 | [سامانه کیف پول و انتقال وجه](./07-wallet/README.md) | متوسط | `Wallet API` | `Transfer Service` | [ADR](./07-wallet/ADR.md) |
| 8 | [سامانه ارسال اعلان چندکاناله](./08-notification/README.md) | پیشرفته | `Delivery Worker` | `Retry & Rate Policy` | [ADR](./08-notification/ADR.md) |
| 9 | [سامانه رهگیری لحظه‌ای ناوگان](./09-fleet/README.md) | پیشرفته | `Location Processor` | `Geofence Evaluator` | [ADR](./09-fleet/ADR.md) |
| 10 | [سامانه تطبیق تراکنش‌های بانکی](./10-bank-reconciliation/README.md) | پیشرفته | `Reconciliation Worker` | `Match Engine` | [ADR](./10-bank-reconciliation/ADR.md) |

## تمرین‌های پیشرفته Technical Team Lead

- [تمرین‌های ۱ تا ۲۰](./c4-team-lead-20/README.md) — ۱۰۰ نمودار معماری و داده و ۲۰ ADR مستقل.
- [تمرین‌های ۲۱ تا ۴۰](./c4-team-lead-21-40/README.md) — ۲۰ سناریوی جدید و ۱۰۰ نمودار C1 تا C4 و ERD و ۲۰ ADR مستقل.
- [تمرین‌های ۴۱ تا ۷۰](./c4-team-lead-41-70/README.md) — ۳۰ سناریو، ۱۵۰ نمودار و ۳۰ ADR مستقل با منابع قابل ویرایش.
- [تمرین‌های ۷۱ تا ۸۰](./c4-team-lead-71-80/README.md) — ۱۰ سناریو، ۵۰ نمودار قابل ویرایش و ۱۰ ADR مستقل.

## روش استفاده

ابتدا صورت مسئله و نیازمندی‌ها را بخوان و خودت نمودارهای چهار سطح را رسم کن؛ سپس ERD، پاسخ نمونه و دلیل انتخاب اجزا را بررسی کن. شماره‌های روی ارتباط‌ها در تصاویر به جدول یا راهنمای ارتباط‌ها اشاره دارند. جهت پیکان نشان می‌دهد کدام عنصر با عنصر دیگر تعامل دارد؛ برای مثال، پیکان Worker به Kafka با برچسب Consume یعنی Worker از صف پیام مصرف می‌کند.

نمونه‌های قبلی:

- [سیستم مدیریت لاگ](./c4-logging/README.md) · [ADR](./c4-logging/ADR.md)
- [سامانه تشخیص تقلب بانکی](./c4-fraud-detection/README.md) · [ADR](./c4-fraud-detection/ADR.md)

[مرجع رسمی C4](https://c4model.com/diagrams)

</div>
