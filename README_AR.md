# MAJED ADSL CONTROL — Flutter / Dart

تطبيق أندرويد بواجهة عربية وإنجليزية لإدارة الوصول إلى لوحة تحكم مودم ADSL.

## ما الذي يتضمنه المشروع؟
- مصدر Flutter/Dart.
- واجهة RTL عربية وواجهة إنجليزية.
- صفحة رئيسية وبطاقات لإعدادات Wi-Fi وDSL والأجهزة والأمان والشبكة.
- إدخال عنوان IP للمودم وفتح لوحة الإدارة الرسمية في المتصفح.
- اختيار شركات متعددة: TP-Link وZTE وHuawei وD-Link وTenda وNetgear وASUS وMikroTik.
- صفحات الدعم ومعلومات المطور.
- GitHub Actions لبناء APK تلقائياً باستخدام Flutter SDK وAndroid SDK على خادم GitHub.

## بناء APK تلقائياً عبر GitHub (لا تحتاج رفع SDK)
1. أنشئ مستودعاً جديداً على GitHub.
2. ارفع محتويات هذا المشروع إلى المستودع، مع مجلد `.github/workflows`.
3. افتح تبويب **Actions** في المستودع.
4. اختر **Build Android APK** ثم **Run workflow**.
5. انتظر انتهاء البناء بنجاح.
6. افتح نتيجة التشغيل (workflow run)، ثم نزّل الملف من قسم **Artifacts** باسم `MAJED-ADSL-CONTROL-APK`.
7. فك ضغط ملف Artifact لتحصل على `app-release.apk`، ثم انقله إلى هاتف Android وثبّته.

عند كل Push إلى `main` أو `master` سيعمل البناء تلقائياً أيضاً.

## البناء محلياً
المتطلبات: Flutter stable، Android Studio، Android SDK، Java 17.

```bash
flutter doctor
flutter create --platforms=android --org com.majedsoft --project-name majed_adsl_control .
flutter pub get
dart analyze
flutter build apk --release
```

مسار APK:
`build/app/outputs/flutter-apk/app-release.apk`

## مهم بخصوص SDK
لا ترفع Android SDK أو Flutter SDK داخل مستودع GitHub؛ حجمهما كبير ويُثبّتان على بيئة البناء. ملف GitHub Actions أعلاه يجهز Java وFlutter ويستخدم Android SDK الموجود على runner ثم يبني APK.

## حدود وظائف التحكم
هذا الإصدار يفتح لوحة الإدارة الرسمية للمودم. لا يمكن ضمان التحكم المباشر بجميع إعدادات جميع الشركات من تطبيق واحد؛ واجهات الإدارة وواجهات API تختلف باختلاف الشركة والموديل وإصدار Firmware. يجب بناء واختبار تكامل خاص بكل موديل قبل تنفيذ تغييرات مباشرة. لا يتجاوز التطبيق كلمة مرور المدير ولا يخترق الشبكات.

## بيانات المطور والدعم
- Developer: Majed Barhout
- WhatsApp: https://wa.me/967783857897

إخفاء رقم المتصل يعتمد على شركة الاتصالات وإعدادات الهاتف، ولا يستطيع التطبيق ضمانه.
