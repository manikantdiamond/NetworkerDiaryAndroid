NETWORKER DIARY ANDROID WEBVIEW APP

Yeh Android Studio project hai. App https://networkerdiary.com ko WebView mein kholta hai.

APK banane ka aasan tareeka (PC + internet):
1. Android Studio install karein.
2. Is ZIP ko extract karein.
3. Android Studio mein extracted NetworkerDiaryAndroid folder open karein.
4. Gradle sync complete hone dein.
5. Build > Build Bundle(s) / APK(s) > Build APK(s) par click karein.
6. APK yahan milega: app/build/outputs/apk/debug/app-debug.apk

GitHub Actions se build:
1. Is project ko GitHub par repository mein upload karein.
2. Actions tab kholein.
3. "Build Networker Diary APK" workflow run karein.
4. Successful run ke Artifacts section se NetworkerDiary-debug-apk download karein.

Notes:
- Yeh initial WebView version hai; website ka internet connection zaroori hai.
- External links ko app ke andar navigate nahi karaya jata.
- Yeh debug APK hai, Play Store release ke liye alag signed release build banana hoga.
- Website par login, registration, forms, payment ya file-upload flows ko device par test karna zaroori hai.
