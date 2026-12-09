# AI PDF News Cutter (Android source project)

## Included workflow
- Import a PDF using Android's document picker.
- Manual crop: open a page, drag a rectangle around a news item, tap Crop, repeat across pages, then DONE.
- AI Automatic: on-device ML Kit OCR finds text regions and suggests crop candidates.
- Gallery: preview, save individual PNG files, share, delete, and export all crops as a ZIP.

## Build APK
1. Install Android Studio (latest stable) and Android SDK Platform 35.
2. Open this folder (`AIPDFNewsCutter`) in Android Studio.
3. Allow Gradle sync and install the Android SDK components if prompted.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press Run, or choose Build > Build APK(s).
6. APK output is normally `app/build/outputs/apk/debug/app-debug.apk`.

## Important limitations
- The AI mode is an OCR-based automatic region detector, not a cloud generative AI model. Magazine layouts vary, so it can produce partial/combined regions; inspect results and use Manual Crop to correct them.
- Manual crop currently uses a drag rectangle on the fitted page image. This starter version does not yet include pinch zoom/pan or adjustable corner handles after drawing.
- Images are rendered from the PDF at 2x page scale and exported as PNG. Very large pages may require more device memory.
- Exports are stored in the app's private external Documents/Pictures folders. Use Android's share sheet to send files elsewhere.
- This is a source project; it is not a prebuilt APK. Build it in Android Studio to generate the APK.
