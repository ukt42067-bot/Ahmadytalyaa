# Ahmdytalya Android app

This Android WebView project packages the supplied `love-site.html` as an offline app. The launcher name is **Ahmdytalya**, and the launcher icon uses the supplied photo.

## Build the APK in GitHub Actions
1. Create a new GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Select **Build Ahmdytalya APK** and press **Run workflow** (or wait for the first push build).
4. Open the completed workflow run and download the **Ahmdytalya-APK** artifact.
5. Extract `app-debug.apk` from the downloaded ZIP and install it on the Android phone. If Android asks, allow installation from that source.

The build creates a debug APK for testing/personal installation. It is not a Play Store release-signed APK.
