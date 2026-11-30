# ملاحظات التحقق — المرحلة الأولى

تم في بيئة الفحص:

- فحص صياغة ملفات TypeScript/TSX الـ19 عبر TypeScript `transpileModule`: لا توجد أخطاء صياغة.
- اختبار 3 حالات لحاسبة الزكاة: دون النصاب، بلوغ النصاب دون تأكيد الحول، واكتمال الحول مع حساب 2.5%: نجحت الحالات الثلاث.
- البحث في ملفات المشروع عن مراجع Bolt وSupabase التشغيلية: لم تظهر مراجع.

لم يتم في هذه البيئة:

- إكمال `npm ci`؛ انتهت محاولة تنزيل الحزم بمهلة اتصال.
- تشغيل `npm run typecheck` أو `npm run lint` أو `npm run build` بنجاح؛ هذه الأوامر ما زالت مطلوبة بعد تثبيت الحزم على جهازك.
- اختبار الواجهة عملياً على متصفحات وأحجام شاشات متعددة.

لذلك هذه النسخة محدثة ومفحوصة من ناحية الصياغة وبعض منطق الحساب، لكنها ليست شهادة نجاح نهائي للبناء أو النشر.


## المرحلة الثانية — محول العملات

- فصل لقطة السوق الموازية عن تسعيرة بنك الجزائر، مع مصدر وتاريخ مستقل لكل منهما.
- تضمين أسعار شراء وبيع لعشر عملات أجنبية: EUR وUSD وGBP وCAD وCHF وAED وSAR وTND وMAD وCNY.
- التحويل من عملة أجنبية إلى DZD يستخدم سعر شراء الجهة للعملة؛ ومن DZD إلى العملة يستخدم سعر بيعها؛ والتحويل بين عملتين أجنبيتين يستخدم شراء الأولى وبيع الثانية.
- لا يوجد تحديث تلقائي أو API في هذه النسخة؛ القيم لقطة مؤرخة ويجب تحديثها مع المصدر والتاريخ معاً.
- حاسبة استيراد السيارات لا تزال منفصلة عن هذا المحول وتحتاج مراجعة جمركية مستقلة.
- فحص الصياغة: تم فحص ملفات TS/TSX الـ19 عبر TypeScript `transpileModule` ولم تظهر أخطاء صياغة.
- فحص ملف البيانات `src/lib/data.ts` باستخدام `tsc` بنجاح، والتحقق من وجود أسعار شراء/بيع موجبة لكل العملات العشر في السوقين.
- اختبارات حسابية يدوية لليورو إلى الدينار، والدينار إلى اليورو، واليورو إلى الدولار، والسعر الرسمي: نجحت.
- لم ينجح `npm run build` أو فحص TypeScript الكامل للمشروع لأن تبعيات وأدوات البناء غير مكتملة في بيئة الفحص؛ يلزم تشغيل `npm install` محلياً ثم أوامر الفحص قبل النشر.


## UX revision checks — 30 November 2026

- 21 TypeScript/TSX source files parsed with TypeScript transpile diagnostics: no syntax errors.
- Focused TypeScript checks passed for Budget and PercentCalculator using temporary type declarations for React and Lucide.
- Whole-source TypeScript check with lightweight external-library stubs passed. This helps detect unresolved project symbols, but does not replace type-checking against the installed real dependency packages.
- `src/index.css` parsed with PostCSS successfully.
- `public/sw.js` passed `node --check`.
- Full `npm run build` is still unverified: npm installation timed out in this environment, leaving Vite unavailable. Run `npm install`, `npm run typecheck`, and `npm run build` on the target computer before deployment.
