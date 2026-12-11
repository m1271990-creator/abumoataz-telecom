# تحويل ملف Abumoataz_Light_v106_ready.html إلى APK

## الخطوة 1: تجهيز ملف الويب
انسخ ملف `Abumoataz_Light_v106_ready.html` إلى داخل مجلد `www` وأعد تسميته إلى `index.html` (ليحل محل النسخة المبدئية).

## الخطوة 2: بناء APK عبر GitHub Actions (بدون تثبيت Android Studio على جهازك)
1. أنشئ مستودعاً (Repository) على GitHub وارفع محتويات مجلد `abumoataz_apk_project` (مع وضع `index.html` الفعلي داخل `www`).
2. اذهب إلى تبويب **Actions** في المستودع وشغّل Workflow باسم **Build Android APK**.
3. بعد انتهاء البناء، نزّل ملف `app-debug.apk` من قسم **Artifacts** وثبّته مباشرة على جهاز الأندرويد.

## الخطوة 3: البناء محلياً عبر Capacitor CLI (عند توفر Node.js و JDK و Android SDK)
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
يخرج ملف الـ APK في المسار:
`android/app/build/outputs/apk/debug/app-debug.apk`
