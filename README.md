# TMRF Official — Android WebView app

A minimal Android application wrapper for the official TMRF website:
https://tmrf.lovable.app/

## Included
- App name: TMRF Official
- Package ID: `pk.tmrf.official`
- Website runs inside the app
- Back navigation
- External links (WhatsApp, social networks, email/telephone links) open through Android
- Loading indicator and offline/error retry screen
- Android 6.0+ support (minSdk 23)

## Build an APK

### Android Studio
1. Open this folder in Android Studio.
2. Allow Gradle sync and install Android SDK 35 if prompted.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

### Build through GitHub Actions (no local Android SDK needed)
1. Create a GitHub repository and upload the contents of this folder.
2. Push the files to the `main` branch.
3. Open the repository's **Actions** tab and select **Build TMRF Android APK**.
4. After the workflow finishes, open its run and download the artifact named `TMRF-Official-debug-APK`.

## Notes
- This project is a WebView app: the website content remains hosted at Lovable and requires an internet connection.
- The debug APK is for testing and direct installation. A Play Store release should use a separately generated, securely stored signing key and a release build.
- Review the website's privacy policy and data handling before public distribution.
