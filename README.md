# GradeLab
Native Android offline photo color grader. Minimum Android 8.0.

## Build APK without Android Studio
1. Create a new repository on GitHub.
2. Upload all files in this folder, including `.github/workflows/build.yml`. Do not upload the enclosing folder itself.
3. Open Actions, select Build Android APK, and run it (or push a commit).
4. Download the GradeLab-APK artifact from the completed run. Extract the ZIP and install app-debug.apk on Android.

The debug APK is for personal testing, not Play Store publishing.

## Features and limitations
- Android document picker, offline keyword-based prompt grading, six presets, eight sliders, tap-to-compare and JPEG export.
- No cloud AI, semantic skin masking, EXIF preservation, undo history or automatic EXIF orientation correction.
- Preview uses a downsampled bitmap. Export attempts full resolution up to a sampling threshold and may fail on very large photos due to memory limits.
- Keyword rules are deterministic and not equivalent to a generative AI editor.
