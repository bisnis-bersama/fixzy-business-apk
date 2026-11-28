# FIXZY BUSINESS APK builder

This Android project wraps the FIXZY BUSINESS Vercel website in a full-screen Android WebView.

- App label: FIXZY BUSINESS
- Package: `com.fixzy.business`
- Start URL: `https://fixzi-global.vercel.app/`
- Launcher artwork: supplied FIXZY logo

## Build APK automatically with GitHub Actions

1. Upload the contents of this project to a GitHub repository (root level, including `.github`).
2. Open the repository's **Actions** tab and enable Actions if asked.
3. The workflow **Build FIXZY Android APK** runs on push to `main` (or can be run manually).
4. Open the completed workflow run, then download the artifact named `FIXZY-BUSINESS-debug-apk`.
5. Extract the artifact on Android and install `app-debug.apk`. Android may ask permission to install unknown apps.

This workflow creates a **debug APK** for direct testing/installing. It is not a Play Store release or a production-signed APK. Keep the GitHub repository private if you do not want the source project public.
