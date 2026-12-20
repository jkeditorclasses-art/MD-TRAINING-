MD TRAINING Android project (source) – package: com.mdtraining

This is an Android Studio project wrapper around the current MD TRAINING web prototype.
It is source code, not a compiled APK.

Build APK:
1. Open this folder in Android Studio.
2. Allow Gradle sync and install Android SDK Platform 35 if requested.
3. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK will be in app/build/outputs/apk/debug/app-debug.apk.

Current scope:
- Wraps the V3 fitness academy prototype in an Android WebView.
- Uses applicationId/namespace com.mdtraining.
- Does not yet include live AdMob, AI camera pose detection, or production signing.
- The browser prototype's current demo/skip workflow is included.
