# MAGATHIPAN Android app project

- App name: MAGATHIPAN
- Start page: https://magathipan.in.net/recharge2/app-login.php
- Orientation: Portrait only
- Display: Immersive full-screen WebView
- Branding: supplied MAGATHIPAN logo included as app icon and drawable
- Includes JavaScript/DOM storage, cookies, file upload chooser, download manager, same-domain navigation, external link handoff, and Android back navigation.

## Build APK
1. Open this folder in Android Studio (latest stable, with Android SDK Platform 35 installed).
2. Allow Gradle sync to finish.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Debug APK output: `app/build/outputs/apk/debug/app-debug.apk`.

For a release APK, create a signing key in Android Studio via **Build > Generate Signed Bundle / APK** and keep the keystore private.

## Important
This is a WebView wrapper. The website remains hosted on your server, so server-side login, OTP, APIs, and portal features continue to be controlled by the website. Test login, payment, file uploads, and PDF downloads on real Android devices before public distribution. The app has not been compiled or device-tested in this environment because Android SDK/Gradle build tools are not installed here.
