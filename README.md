# تطبيق ديني – مشروع Android APK

هذا مشروع Android Studio يحوّل نسخة HTML المرفقة إلى تطبيق Android باستخدام WebView.

## الملفات الأساسية
- `app/src/main/assets/index.html`: واجهة تطبيق ديني (V28).
- `app/src/main/java/com/deeni/app/MainActivity.kt`: تشغيل الواجهة داخل WebView.
- `app/build.gradle.kts` وملفات Gradle: إعداد بناء تطبيق Android.
- `.github/workflows/build-apk.yml`: بناء APK تلقائياً على GitHub Actions.

## إنشاء APK من GitHub
1. أنشئ مستودع GitHub جديداً.
2. ارفع **كل محتويات هذا المجلد** إلى جذر المستودع، وليس ملف ZIP نفسه.
3. افتح تبويب **Actions**.
4. شغّل workflow باسم **Build Deeni APK** (أو انتظر تشغيله بعد push).
5. بعد نجاح البناء، افتح نتيجة التشغيل وانزل إلى **Artifacts**.
6. نزّل `deeni-debug-apk` وستجد داخله `app-debug.apk`.

## فتح المشروع في Android Studio
افتح هذا المجلد كمشروع Android، ثم اختر Build > Build Bundle(s) / APK(s) > Build APK(s).

## ملاحظات
- هذا إعداد APK تجريبي (debug) للتثبيت والاختبار، وليس APK موقّعاً للنشر التجاري.
- بيانات التطبيق التي يخزنها HTML محلياً تبقى ضمن بيانات التطبيق على الجهاز، وقد تُحذف عند إزالة التطبيق أو مسح بياناته؛ احتفظ بنسخة احتياطية.
- لا توجد مفاتيح توقيع أو أسرار داخل المستودع.
