# Z-Flip — مشروع تحويل أي دومين على Render إلى zaidapp.ai.studio

هذا المجلد جاهز للرفع مباشرة على **GitHub** وربطه بـ **Render Static Site** بحيث يتم تحويل أي زائر أو دومين مربوط بالخدمة تلقائياً إلى:
`https://zaidapp.ai.studio`

## محتويات المجلد
- `render.yaml`: ملف إعدادات Render Blueprint (يتضمن أمر البناء ومسار النشر وقاعدة التحويل `301 Redirect`).
- `package.json`: يحتوي على سكربت `build` لتجهيز مجلد `dist`.
- `public/index.html`: صفحة تحويل فوري (JavaScript + Meta Refresh) تحافظ على المسار (`path`) والـ query string.
- `public/404.html`: صفحة احتياطية لتحويل أي مسار غير موجود تلقائياً.

## أوامر وإعدادات البناء في Render (Static Site)
عند إنشاء **New → Static Site** في لوحة تحكم Render، استخدم الإعدادات التالية:

- **Build Command:** `npm run build` (أو `mkdir -p dist && cp -r public/* dist/`)
- **Publish Directory:** `dist`

## تفعيل التحويل من لوحة تحكم Render (اختياري لكنه موصى به لـ 301 فوري)
ملف `render.yaml` يتضمن قاعدة التحويل تلقائياً عند النشر عبر Blueprint. إذا أنشأت الموقع يدوياً من لوحة التحكم، أضف القاعدة من **Redirects/Rewrites**:
- **Source:** `/*`
- **Destination:** `https://zaidapp.ai.studio/*`
- **Action:** `Redirect`

> **ملاحظة مهمة حول Render:** على Render، إذا وُجد ملف `index.html` على المسار `/`, سيقوم Render بعرضه أولاً (وهو بدوره يحوّل الزائر فوراً عبر المتصفح)، بينما أي مسار آخر مثل `/anything` سيتحوّل عبر قاعدة `301 Redirect` مباشرة من السيرفر. إذا أردت تحويل `301` من السيرفر حتى للصفحة الرئيسية `/` بدون تحميل HTML، اجعل أمر البناء `mkdir -p dist` فقط (مجلد `dist` فارغ) مع إبقاء قاعدة `Redirect` من `/*` إلى `https://zaidapp.ai.studio/*`.

## ربط الدومينات
من إعدادات الخدمة في Render اذهب إلى **Settings → Custom Domains** وأضف أي دومين تريد تحويله، وسيتم توجيه جميع زواره تلقائياً إلى `https://zaidapp.ai.studio`.
