# Desktop Files

The file manager of the Desktop Launcher, as its own project (package `com.android.desktopfiles`, minSdk 24).

* Build: GitHub Actions (`.github/workflows/build-apk.yml`) builds `:filemanager:assembleDebug` on every push; the APK is in the
  workflow's artifact `DesktopFiles`. Locally: `gradle :filemanager:assembleDebug`.
* `debug.keystore` is the same fixed key the launcher uses, so both apps are signed alike and update in place. Keep it in the repo root.
* Sources: `filemanager/src/main/java/com/android/desktopfiles`.
