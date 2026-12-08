# LifeTrace (personal)
Local-only Android app: notifications, calls, SMS, app usage time, and app install/uninstall/update tracking,
with an encrypted backup mirrored into a folder you choose (survives uninstalling the app).

## Get the APK online (GitHub Actions)
1. Create a GitHub repo, upload all these files (keep `.github/workflows/build.yml` at that exact path).
2. Actions -> "Build APK" -> Run workflow (also runs on every push).
3. Open the finished run -> Artifacts -> `LifeTrace-debug-apk` -> unzip -> install `app-debug.apk`.
4. In the app Settings: enable Notification Access, Usage Access, Call log, SMS, then choose a backup folder.
