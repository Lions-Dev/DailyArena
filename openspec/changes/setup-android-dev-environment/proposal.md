## Why

The project had no way to build or run on Android locally. Attempting `npx expo run:android` failed with "Failed to resolve the Android SDK path" because the host had no JDK, no Android SDK, and no `ANDROID_HOME` set. Only the Expo Go / EAS cloud path was usable. We need a reproducible local Android build + emulator workflow so contributors can iterate without cloud builds and so the React Native native layer can be debugged on-device.

## What Changes

- Establish JDK 17 (`openjdk-17-jdk`) as the required Java toolchain for Gradle/React Native 0.86 builds, exported as `JAVA_HOME`.
- Establish Android SDK Platform 36 (Android 16 "Baklava") + Build-Tools 36.x + Platform-Tools + Emulator + Command-line Tools as the required SDK set, matching Expo SDK 57's `compileSdkVersion`/`targetSdkVersion` of 36.
- Define the `ANDROID_HOME` / `ANDROID_SDK_ROOT` environment contract (default `~/Android/Sdk`) plus PATH entries for `emulator`, `platform-tools`, and `cmdline-tools/latest/bin`.
- Introduce the local prebuild workflow: `npx expo prebuild --platform android --clean` generates the gitignored `android/` directory from `app.json`; `npx expo run:android` then builds the debug APK, installs it on a running emulator, and starts the Metro dev server.
- Define an Android Virtual Device (AVD) baseline (Pixel-class device + Android 16 / API 36 system image) for local iteration.
- Document the known non-fatal React Native DevTools SUID sandbox issue and its remediation on Linux.

## Capabilities

### New Capabilities
- `android-local-build`: Local Android development environment and build/run workflow — JDK, Android SDK, env vars, prebuild, emulator AVD, and the `expo run:android` loop.

### Modified Capabilities
<!-- None. openspec/specs/ is empty; no existing capability requirements change. -->

## Impact

- **Environment (host, not repo)**: requires JDK 17, Android Studio + SDK components, and shell exports in `~/.bashrc`. Platform-specific to Linux (Ubuntu); macOS/Windows paths differ.
- **Repo**: `npx expo prebuild` writes an `android/` directory that is gitignored (`/android` is in `.gitignore`), so no native sources are committed. `package.json` may receive prebuild-related entries (e.g., `expo-dev-client` when added later).
- **Tooling**: Gradle 9.3.1 is fetched on first build (~500 MB of deps). Build takes several minutes on first run; subsequent builds are incremental.
- **No breaking changes**: Expo Go and EAS cloud builds continue to work unchanged. This change is purely additive — it enables a local path that didn't exist before.