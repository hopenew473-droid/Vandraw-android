# VanDraw Android

هذا مشروع Android Studio يغلّف تطبيق VanDraw الأصلي داخل WebView مع عنوان محلي آمن
(`https://appassets.androidplatform.net`) حتى تعمل واجهة الكاميرا وفق متطلبات WebView.

## بناء ملف APK
1. فك ضغط الملف وافتح مجلد `VanDrawAndroid` في Android Studio.
2. انتظر مزامنة Gradle وتنزيل المكتبات.
3. من القائمة اختر **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. بعد نجاح البناء اختر **locate** للوصول إلى ملف APK، ثم انقله إلى هاتف Android وثبّته.
5. عند أول تشغيل وافق على إذن الكاميرا.

## ملاحظات
- يتطلب اتصال إنترنت أول مرة لمزامنة Gradle وتنزيل Android SDK/المكتبات.
- يلزم Android Studio حديث وJDK 17.
- هذا مشروع المصدر وليس ملف APK مُجمّعًا.
- اختبار الكاميرا والفلاش يعتمد على إصدار Android وWebView والجهاز.

## بناء APK تلقائيًا عبر GitHub
1. ارفع كل محتويات هذا المجلد (ومنها المجلد المخفي `.github`) إلى مستودع جديد على GitHub.
2. افتح تبويب **Actions** ثم **Build APK** ثم **Run workflow** (أو ينبني تلقائيًا عند الرفع).
3. بعد اكتمال البناء (علامة خضراء) افتح التشغيل ونزّل **VanDraw-APK** من قسم Artifacts، ثم فك الضغط وثبّت `app-debug.apk`.
