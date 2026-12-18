# Portfolio introduction — draft

## Short description

**Tour Booking API** is a sample Node.js REST API for browsing tour packages, checking upcoming departures and seat availability, and creating or cancelling bookings. It demonstrates request validation, booking capacity rules, consistent JSON responses, and a Docker health check.

## Technical details

- Node.js 20+ with the built-in `node:http` module
- No runtime dependencies
- In-memory sample data for tours, departures, and bookings
- Endpoints for tour search, departure lookup by date, booking creation and lookup, cancellation, and health status
- Automated tests using Node.js `node:test`

## فارسی

**Tour Booking API** یک نمونهٔ API با Node.js برای مشاهدهٔ تورها، بررسی تاریخ حرکت و ظرفیت باقی‌مانده، و ثبت یا لغو رزرو است. این پروژه اعتبارسنجی درخواست‌ها، محدودیت ظرفیت، پاسخ‌های JSON و بررسی سلامت در Docker را نمایش می‌دهد.

## Project status

This is a portfolio sample with fictional data. It has not been deployed to production, does not connect to a production database or payment service, and does not represent live tour availability. Its in-memory bookings are cleared when the server restarts.
