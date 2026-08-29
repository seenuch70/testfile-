# 📱 Android APK Generation & Export Guide

This project is fully configured as a Mobile-Ready Progressive Web App (PWA) and Capacitor Android Application!

## 🚀 Option 1: Direct 1-Click Install on Android Device (No APK needed!)
1. Open this website URL on Chrome or Edge on any Android Phone or Tablet.
2. Tap the **"Export APK & Mobile App"** button in the header OR tap Chrome's menu (`⋮`) and select **"Add to Home screen"** / **"Install App"**.
3. The application will immediately install as a native Android App icon on your home screen with full screen layout and offline capabilities.

---

## ⚡ Option 2: Convert to Native APK file in 1-Click (Online)
1. Go to [PWABuilder.com](https://www.pwabuilder.com/) or [Appilix.com](https://appilix.com/).
2. Enter your live app URL (e.g. `https://ais-dev-ibbeqrttpjouydvhiesvzx-655978870545.asia-east1.run.app`).
3. Click **"Generate APK"**. Download the signed `.apk` file directly onto your Android device!

---

## 🛠️ Option 3: Compile `.apk` using Capacitor & Android Studio
To compile an `.apk` file locally on your computer:

```bash
# 1. Build the web dist assets
npm run build

# 2. Add Android platform (Capacitor)
npx cap add android

# 3. Sync project assets to Android folder
npx cap sync android

# 4. Open in Android Studio to build APK
npx cap open android
```
Inside Android Studio, click **Build > Build Bundle(s) / APK(s) > Build APK(s)** to generate your `app-debug.apk` file!
