Red Box Run: Border Crossing — Android APK Builder (Capacitor + GitHub Actions)
=================================================================================

HOW TO BUILD Red_Box_Run.apk ON YOUR PHONE
------------------------------------------
1. Unzip this archive and upload all files (package.json, capacitor.config.json,
   icon.png, www/, and .github/workflows/build-apk.yml) to a GitHub repo.
2. Open the Actions tab -> "Build Red Box Run Android APK".
3. Wait ~2 minutes for the green checkmark, then download the
   `Red_Box_Run_Android_APK` artifact containing `app-debug.apk`.
4. Tap `app-debug.apk` on your Android phone to install!

TOUCHSCREEN CONTROLS
--------------------
- Planning / Redraw Pause:
    * Touch & Drag from Blue toward the green FINISH line to draw your route
    * Tap Clear [C] to reset your path
- While Blue Is Traveling (RUNNING):
    * 1-Finger Tap (or Red Sauce button)  : Freeze all blocks & bricks for 1.0s
    * 2-Finger Tap (or Green Sauce button): Pause map & redraw your path
