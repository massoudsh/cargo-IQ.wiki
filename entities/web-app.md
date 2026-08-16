# Web App (apps/web)

> فرانت‌اند CargoIQ — React 18 + Vite + TypeScript.

## مسئولیت‌ها
- فعلاً یک صفحه‌ی ورودی ساده با عنوان، تگ‌لاین و توضیح کوتاه محصول (`App.tsx`).
- اجرا با `vite` در dev (پورت پیش‌فرض `5173`).

## وابستگی‌ها
- [[concepts/brand-positioning]] — متن تگ‌لاین/توضیح مستقیماً از برند بریف گرفته شده.
- هنوز به [[entities/shipment-recommend-endpoint]] وصل نیست (بدون فراخوانی API).

## قراردادها / Edge cases
- بدون routing، state management یا فراخوانی API فعلاً — صرفاً landing استاتیک.

## منابع کد
- `apps/web/src/App.tsx` — کامپوننت اصلی
- `apps/web/package.json` — اسکریپت‌های dev/build/preview
