# 🎮 Bounce Tales - Extreme Platformer

HTML-based Android game with 5 hardcore levels, built with WebView.

---

## 📁 Project Structure

```
BounceTales/
├── www/
│   └── index.html              ← গেমের মূল ফাইল
├── android/
│   ├── app/
│   │   ├── build.gradle
│   │   ├── proguard-rules.pro
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       ├── assets/         ← (auto-copied from www/)
│   │       ├── java/com/bouncer/bouncetales/
│   │       │   └── MainActivity.java
│   │       └── res/
│   │           ├── mipmap-*/   ← আইকন ফাইলস
│   │           └── values/
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradlew
│   └── gradle/wrapper/
│       └── gradle-wrapper.properties
├── .github/workflows/
│   └── build-apk.yml           ← GitHub Actions
├── capacitor.config.json
├── package.json
└── .gitignore
```

---

## 🚀 APK বানানোর ধাপ

### ধাপ ১ - GitHub এ Repository বানাও
1. [github.com](https://github.com) → **New repository**
2. নাম: `BounceTales`
3. **Public** রাখো
4. **Create repository** চাপো

### ধাপ ২ - ফাইল Upload করো
GitHub এ গিয়ে **"uploading an existing file"** click করো।  
নিচের সব ফাইল/ফোল্ডার আপলোড করো (structure ঠিক রেখে):

```
✅ www/index.html
✅ android/app/build.gradle
✅ android/app/proguard-rules.pro
✅ android/app/src/main/AndroidManifest.xml
✅ android/app/src/main/java/com/bouncer/bouncetales/MainActivity.java
✅ android/app/src/main/res/values/strings.xml
✅ android/app/src/main/res/values/styles.xml
✅ android/app/src/main/res/mipmap-mdpi/ic_launcher.png
✅ android/app/src/main/res/mipmap-mdpi/ic_launcher_round.png
✅ android/app/src/main/res/mipmap-mdpi/ic_launcher_foreground.png
✅ android/app/src/main/res/mipmap-hdpi/ic_launcher.png
✅ android/app/src/main/res/mipmap-hdpi/ic_launcher_round.png
✅ android/app/src/main/res/mipmap-hdpi/ic_launcher_foreground.png
✅ android/app/src/main/res/mipmap-xhdpi/ic_launcher.png
✅ android/app/src/main/res/mipmap-xhdpi/ic_launcher_round.png
✅ android/app/src/main/res/mipmap-xhdpi/ic_launcher_foreground.png
✅ android/app/src/main/res/mipmap-xxhdpi/ic_launcher.png
✅ android/app/src/main/res/mipmap-xxhdpi/ic_launcher_round.png
✅ android/app/src/main/res/mipmap-xxhdpi/ic_launcher_foreground.png
✅ android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png
✅ android/app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.png
✅ android/app/src/main/res/mipmap-xxxhdpi/ic_launcher_foreground.png
✅ android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml
✅ android/app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml
✅ android/build.gradle
✅ android/settings.gradle
✅ android/gradlew
✅ android/gradle/wrapper/gradle-wrapper.properties
✅ .github/workflows/build-apk.yml
✅ .gitignore
✅ capacitor.config.json
✅ package.json
```

### ধাপ ৩ - Actions Enable করো
1. Repository → **Settings** → **Actions** → **General**
2. "Allow all actions" select করো → **Save**

### ধাপ ৪ - APK Download করো
1. Repository → **Actions** tab
2. Latest workflow run এ click করো
3. Build complete হলে → **Artifacts** section
4. **bounce-tales-apk** download করো
5. ZIP খুলো → `bounce-tales-v1.0.0.apk` পাবে

### ধাপ ৫ - Phone এ Install
1. Android Settings → Security → **Unknown Sources** চালু করো
2. APK file install করো
3. গেম খেলো! 🎮

---

## ⚙️ Build Time
প্রথমবার: ~8-12 মিনিট  
পরের বার (cache): ~3-5 মিনিট
