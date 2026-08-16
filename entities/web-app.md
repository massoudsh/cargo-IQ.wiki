# Web App (apps/web)

> فرانت‌اند CargoIQ — React 18 + Vite + TypeScript.

## مسئولیت‌ها
- صفحه‌ی هدر با عنوان، تگ‌لاین و توضیح کوتاه محصول (`App.tsx`).
- فرم ثبت درخواست محموله (`components/ShipmentForm.tsx`): مبدأ، مقصد، نوع کالا، وزن/حجم (اختیاری)، اولویت (هزینه/زمان/متعادل).
- نمایش نتایج رتبه‌بندی‌شده (`components/ShipmentResults.tsx`): کارت هر گزینه با فورواردر، نوع حمل، هزینه، زمان تحویل و درصد ریسک تأخیر؛ گزینه‌ی `recommended` با بج «پیشنهاد برتر» مشخص می‌شود.
- فراخوانی `POST /api/shipments/recommend` از `App.tsx` با مدیریت state لودینگ/خطا.
- اجرا با `vite` در dev (پورت پیش‌فرض `5173`)، پروکسی `/api` → `http://localhost:4000` (`vite.config.ts`).

## وابستگی‌ها
- [[concepts/brand-positioning]] — متن تگ‌لاین/توضیح مستقیماً از برند بریف گرفته شده.
- [[entities/shipment-recommend-endpoint]] — فرم و نتایج مستقیماً به این endpoint وصل‌اند (نوع‌های `src/types.ts` با `apps/api/src/types.ts` هم‌ساختارند، فعلاً بدون پکیج مشترک).

## قراردادها / Edge cases
- بدون routing یا state management خارجی؛ state محلی در `App.tsx` (options/loading/error).
- خطای شبکه یا پاسخ non-OK → پیام خطای فارسی و پاک‌شدن نتایج قبلی.
- نتایج بر اساس `recommended` مرتب می‌شوند (گزینه‌ی پیشنهادی همیشه اول).

## منابع کد
- `apps/web/src/App.tsx` — کامپوننت اصلی و منطق فراخوانی API
- `apps/web/src/components/ShipmentForm.tsx` — فرم ورودی
- `apps/web/src/components/ShipmentResults.tsx` — نمایش نتایج
- `apps/web/src/types.ts` — تایپ‌های محلی (آینه‌ی تایپ‌های API)
- `apps/web/src/index.css` — استایل فرم و کارت‌های نتیجه
- `apps/web/package.json` — اسکریپت‌های dev/build/preview
