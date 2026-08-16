# API Server (apps/api)

> بک‌اند CargoIQ — Node.js + Express + TypeScript.

## مسئولیت‌ها
- سرو کردن `GET /health` برای health-check.
- سرو کردن روت‌های `apps/api/src/routes/shipments.ts` زیر `/api/shipments`.
- اجرا با `tsx watch` در dev (پورت پیش‌فرض `4000`، قابل override با `PORT`).

## وابستگی‌ها
- [[entities/shipment-recommend-endpoint]] — تنها روت فعلی، mount شده روی `/api/shipments`.
- Express 4.19، cors — بدون دیتابیس یا اتصال خارجی فعلاً.

## قراردادها / Edge cases
- CORS باز است (بدون محدودیت origin) — قبل از production باید محدود شود.
- بدون auth/middleware اعتبارسنجی فعلاً.

## منابع کد
- `apps/api/src/index.ts` — bootstrap سرور و mount روت‌ها
- `apps/api/package.json` — اسکریپت‌های dev/build/start
