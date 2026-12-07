# CircuitCAD Android build

This repository contains the Android packaging workflow for the upstream
[designElectronics](https://github.com/rORrEtboLt/designElectronics) application.

## Build an APK

1. Open the **Actions** tab.
2. Select **Build designElectronics Android APK**.
3. Choose **Run workflow** on branch `feature/designelectronics-android`.
4. After a successful run, download **CircuitCAD-debug-apk** from the run's Artifacts section.

The workflow fetches the upstream C++ source plus SDL3 and SDL3_ttf, prepares SDL's Android
Gradle project, and builds a debug APK for **arm64-v8a**.
The configured minimum Android version is **Android 8.0 (API 26)**.

The APK is a debug build for testing/sideloading, not a Play Store release. The upstream
source is fetched at build time and is not copied into this repository.

## Build details

- Java 17
- Android SDK platform 35
- Android NDK 28.2.13676358
- SDL3 branch `release-3.4.x`
- SDL_ttf branch `release-3.2.x`
