# POST /api/shipments/recommend

> تنها endpoint فعلی موتور تصمیم — نمونه‌ی خروجی، هنوز به مدل واقعی وصل نیست.

## مسئولیت‌ها
- ورودی: `ShipmentRequest` (مبدأ، مقصد، نوع کالا، وزن/حجم اختیاری، اولویت `cost|time|balanced`).
- خروجی: `{ request, options: ShipmentOption[] }` — گزینه‌های حمل رتبه‌بندی‌شده.
- `ShipmentOption`: فورواردر، `mode` (`sea|air|land`)، هزینه‌ی تخمینی (USD)، روز تحویل تخمینی،
  `delayRiskScore` (۰ تا ۱)، `recommended`.

## وابستگی‌ها
- [[concepts/decision-engine]] — منطق واقعی که باید جایگزین mock فعلی شود.
- [[entities/api-server]] — mount شده روی `/api/shipments`.

## قراردادها / Edge cases
- **فعلاً mock است**: همیشه دو گزینه‌ی ثابت (یک دریایی ارزان/کندتر، یک هوایی گران/سریع‌تر)
  برمی‌گرداند، صرف‌نظر از ورودی. `TODO` در کد صراحتاً همین را می‌گوید.
- بدون validation روی بدنه‌ی درخواست فعلاً.

## منابع کد
- `apps/api/src/routes/shipments.ts:14` — handler
- `apps/api/src/types.ts` — تایپ‌های `ShipmentRequest` / `ShipmentOption`
