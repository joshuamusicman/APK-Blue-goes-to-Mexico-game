Red Box Run: Border Crossing — Mobile (iPhone Home Screen PWA + Android APK)
=============================================================================

HOW TO GO LIVE FOR IPHONE USERS (ADD TO HOME SCREEN)
----------------------------------------------------
1. Upload all files from this ZIP to the root of your GitHub repository
   (index.html, manifest.json, sw.js, icon.png, icon-192.png,
   apple-touch-icon.png, package.json, capacitor.config.json,
   .github/workflows/main.yml, and your .mp3/.ogg music files).
2. In GitHub, open your repo -> Settings -> Pages.
3. Under "Build and deployment", set:
   - Source: Deploy from a branch
   - Branch: main  |  Folder: / (root)  -> Click Save.
4. Wait ~1 minute for your live link:
   https://<your-username>.github.io/<your-repo-name>/
5. On an iPhone, open that link in Safari -> tap the Share button
   (square with up arrow) -> tap "Add to Home Screen" -> tap Add!
   It installs with the custom app icon and runs full-screen offline.

HOW TO BUILD THE ANDROID APK (GITHUB ACTIONS)
---------------------------------------------
1. Open the Actions tab in your GitHub repo -> "Build Red Box Run Android APK".
2. Wait ~2 minutes for the green checkmark, then download the
   `Red_Box_Run_Android_APK` artifact containing `app-debug.apk`.
3. Tap `app-debug.apk` on your Android phone to install!
