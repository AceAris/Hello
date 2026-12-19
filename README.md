# Loopwall

Android app that turns a video, GIF or PNG into a live wallpaper.

- Import a video, GIF, PNG, JPG or WebP
- Crop by dragging and pinching (the frame has your screen's shape)
- Loop, sound, speed and trim for video
- Saved library (stored on the phone)
- "Set as wallpaper" opens Android's live wallpaper preview

Android 9 (API 28) and up. iOS does not let apps set video wallpapers, so there is no iOS version.

## Build the APK on GitHub

1. Create a new GitHub repo and push this folder to the `main` branch.
2. Open the repo's **Actions** tab, then the **Build APK** run.
3. When it is green, download **Loopwall-debug-apk** from the run's Artifacts.
4. Unzip, copy `app-debug.apk` to your phone and install it (allow "install unknown apps" if asked).

## Where things live

| File | Job |
| --- | --- |
| `Store.kt` | Saved wallpapers (JSON in SharedPreferences, files in app storage) |
| `Importer.kt` | Copies the picked file in, measures it, makes the thumbnail |
| `CropView.kt` | Drag and pinch crop view, plus the crop maths shared with the wallpaper |
| `EditActivity.kt` | Editor: crop, loop, sound, speed, trim, Save, Set as wallpaper |
| `LoopWallService.kt` | The live wallpaper (ExoPlayer with a Crop effect for video, canvas for PNG/GIF) |
