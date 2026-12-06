Red Box Run: Border Crossing — Android APK (Full Vertical Portrait Edition)
===========================================================================

HOW TO BUILD Red_Box_Run.apk ON GITHUB
--------------------------------------
1. Unzip `Red_Box_Run_Android_GitHub.zip`.
2. In your GitHub repo, upload your 3 music tracks (`Red_Vs_Blue.ogg`,
   `Defense_Remix.ogg`, `Let_It_Go_Remix.ogg` — `.mp3` also works) and `icon.png`,
   and replace:
     - `index.html`
     - `package.json`
     - `capacitor.config.json`
     - `README.txt`
     - `.github/workflows/main.yml`
3. Open the **Actions** tab -> "Build Red Box Run Android APK".
4. Wait ~2 minutes for the green checkmark, then download the
   `Red_Box_Run_Android_APK` artifact containing `app-debug.apk`.
5. Tap `app-debug.apk` on your Android phone to install!

VERTICAL TOUCHSCREEN CONTROLS
-----------------------------
- Planning / Redraw Pause:
    * Touch & Drag from Blue (bottom) : Start drawing your route up to the green FINISH gate (top)
    * Lift & Grab Glowing Tip         : Pause drawing anytime and continue without deleting your path
    * Tap [Eraser] + Drag             : Erase smoothly back from the end of your path as far as you want
    * 2-Finger Drag / Right-Drag      : Quick-erase from the end without toggling Eraser mode
    * Tap [Clear]                     : Reset your entire path
- While Blue Is Traveling (RUNNING):
    * 1-Finger Tap (or Red Sauce btn)   : Freeze all blocks & falling bricks for 1.0s
    * 2-Finger Tap (or Green Sauce btn) : Pause map so you can redraw from Blue's spot
- Top Bar & Bottom Dock:
    * START / RESUME / NEXT button    : Launch run, resume from Green Sauce, or advance level
    * Audio/Settings button           : Adjust Music/SFX volume, switch tracks, or tweak Sandbox speeds
    * Levels / Modes buttons          : Jump to any level (1-20) or switch game modes
