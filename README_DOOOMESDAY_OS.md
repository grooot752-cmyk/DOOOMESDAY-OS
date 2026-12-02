# DOOOMESDAY OS v0.4.0 — Android launcher

Target device: Vivo Y91i / Vivo 1820, Android 8.1 (API 27).

This is a home-screen launcher app, not a replacement Android operating system or custom ROM. It has no Dynamic Island, no custom Notification Centre, and no custom Control Centre.

## Included features

- Installed-app home screen with real app icons and launch actions
- App drawer with app search (swipe up)
- Apple-inspired glass-style dock and widgets
- Clock and battery display
- Animated wallpaper presets
- Long-press app icons to enter layout-edit mode and hide apps
- Horizontal home-screen pages
- Android 8.1-compatible minimum SDK (API 24; target device API 27)

## System panels

DOOOMESDAY OS does not implement, intercept, or replace notification or quick-settings panels. Vivo/Android's own system notification shade and quick settings remain the system-provided experience. The launcher does not request Notification Access.

## Build the installable APK with GitHub Actions

1. Create a GitHub repository.
2. Upload the **contents** of this folder (`build.gradle`, `settings.gradle`, `gradle.properties`, `app/`, and `.github/`) to the repository root.
3. Open the repository's **Actions** tab and enable GitHub Actions if prompted.
4. Run **Build DOOOMESDAY OS APK**.
5. When the workflow succeeds, download the artifact named `DOOOMESDAY-OS-v0.4.0-debug-apk`.
6. Extract the artifact and install the APK on the Vivo Y91i. Allow installation from the browser/file manager if Android asks.
7. Press Home and select **DOOOMESDAY OS** as the default launcher.

The workflow produces a debug APK. The current environment does not contain the Android Gradle build toolchain, so the APK has not been compiled or device-tested here. If installing over an older build signed with a different key, uninstall the older build first.
