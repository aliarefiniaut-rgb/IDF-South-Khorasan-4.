# IDF South Khorasan — Android APK

This repository wraps the standalone offline IDF HTML application in a Capacitor Android app.

## Build an APK on GitHub

1. Create a new **public or private** GitHub repository.
2. Upload the contents of this folder to the repository root:
   - `www/index.html`
   - `package.json`
   - `capacitor.config.ts`
   - `.github/workflows/build-android.yml`
3. Make sure the default branch is named `main`.
4. Open the repository's **Actions** tab.
5. Select **Build Android APK**.
6. Click **Run workflow** (or wait for the automatic run after pushing to `main`).
7. Open the completed workflow run.
8. Under **Artifacts**, download `IDF-South-Khorasan-debug-APK`.
9. Extract the downloaded ZIP. The APK file is `app-debug.apk`.

## Notes

- The HTML app is stored at `www/index.html` and is bundled into the APK, so its main interface works offline.
- This workflow creates a **debug APK** for testing and direct installation. It is not a signed release APK for Google Play.
- The first build may take several minutes.
- If you later change the HTML, replace `www/index.html` in GitHub and run the workflow again.
- The Android application ID is `com.arefinia.idf`.
