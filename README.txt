Red Box Run: Border Crossing — Android APK Builder (Capacitor + GitHub Actions)
================================================================================

HOW TO BUILD Red_Box_Run.apk ON GITHUB
--------------------------------------
1. Unzip `Red_Box_Run_Android_GitHub.zip`.
2. In your GitHub repo (keep your existing `Red_Vs_Blue.mp3`, `Defense_Remix.mp3`,
   `Let_It_Go_Remix.mp3`, and `icon.png` in the repo root), upload and replace:
     - `index.html`
     - `package.json`
     - `capacitor.config.json`
     - `README.txt`
     - `.github/workflows/main.yml`
3. Open the **Actions** tab -> "Build Red Box Run Android APK".
4. Wait ~2 minutes for the green checkmark, then download the
   `Red_Box_Run_Android_APK` artifact containing `app-debug.apk`.
5. Tap `app-debug.apk` on your Android phone to install!

TOUCHSCREEN CONTROLS
--------------------
- Planning / Redraw Pause:
    * Touch & Drag from Blue   : Start drawing your route toward the green FINISH line
    * Lift & Grab Glowing Tip  : Pause drawing anytime and continue without losing your path
    * Tap [Eraser] + Drag      : Erase smoothly back from the end of your path as far as you want
    * 2-Finger Drag / R-Drag   : Quick-erase from the end without toggling Eraser mode
    * Tap [Clear]              : Reset your entire path
- While Blue Is Traveling (RUNNING):
    * 1-Finger Tap (or Red Sauce button)   : Freeze all blocks & falling bricks for 1.0s
    * 2-Finger Tap (or Green Sauce button) : Pause map so you can redraw from Blue's spot
- General:
    * START / RESUME / NEXT button         : Start run, resume from Green Sauce, or advance level
    * Song button                          : Switch music between Random, Red Vs Blue, Defense, and Let It Go
    * Levels (1-20) / Game Modes buttons   : Switch levels or modes (Campaign, Speedrun, Lives, Free)
