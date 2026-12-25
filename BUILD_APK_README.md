# Building Your Android APK for Selah

This kit wraps your live hosted Selah web app (https://ais-dev-ssm4xniz3cfzrr7gyyus3d-769576462462.europe-west2.run.app) into a real installable Android `.apk` using Capacitor.

## Option 1: Build Automatically in the Cloud (No Android Studio needed)
1. Unzip this folder and push it to a new GitHub repository.
2. Open the **Actions** tab in GitHub and run **Build Android APK**.
3. When it finishes (~3 minutes), download **Selah-debug-apk** and install `app-debug.apk` on your Android phone!

## Option 2: Build Locally with Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Then click **Build > Build Bundle(s) / APK(s) > Build APK(s)** inside Android Studio.

## Option 3: Instant Zero-Build Android Install (Recommended Today)
Open **https://ais-dev-ssm4xniz3cfzrr7gyyus3d-769576462462.europe-west2.run.app** in Chrome on Android, tap the **Install App** button inside Selah (or Chrome menu -> **Install app / Add to Home screen**). It installs as a standalone full-screen Android app with offline support right away.

## Signing for Google Play Store
In Android Studio, use **Build > Generate Signed Bundle / APK** to create a signed release `.aab` or `.apk`.
