## 1. Java toolchain

- [x] 1.1 Install OpenJDK 17 via `sudo apt install -y openjdk-17-jdk` (resolves to `/usr/lib/jvm/java-17-openjdk-amd64`)
- [x] 1.2 Verify `java -version` and `javac -version` both report 17.x (Gradle requires `javac`)

## 2. Android SDK

- [x] 2.1 Install Android Studio via `sudo snap install android-studio --classic`
- [x] 2.2 Run the Setup Wizard (Standard) to bootstrap the SDK at `~/Android/Sdk` and accept licenses
- [x] 2.3 In SDK Manager → SDK Platforms, install **Android SDK Platform 36** and **Sources for Android 36** (Android 16 / Baklava, matching Expo SDK 57's `compileSdkVersion`/`targetSdkVersion` 36)
- [x] 2.4 In SDK Manager → SDK Tools, install **Android SDK Build-Tools** (latest, 36.x), **Android Emulator**, **Android SDK Platform-Tools**, and **Android SDK Command-line Tools (latest)**
- [x] 2.5 Verify `$ANDROID_HOME/platforms` contains `android-36*`, `$ANDROID_HOME/build-tools` contains `36.x`, and `cmdline-tools/latest/bin/{sdkmanager,avdmanager}` exist

## 3. Environment variables

- [x] 3.1 Append to `~/.bashrc`: `JAVA_HOME`, `ANDROID_HOME=$HOME/Android/Sdk`, `ANDROID_SDK_ROOT=$ANDROID_HOME`, and PATH entries for `emulator`, `platform-tools`, `cmdline-tools/latest/bin`
- [x] 3.2 Verify in a fresh interactive shell that `adb`, `emulator`, and `sdkmanager` resolve on `PATH` and `ANDROID_HOME`/`JAVA_HOME` are set

## 4. Emulator AVD

- [x] 4.1 Create a Pixel-class AVD (named `Pixel_8`) using the `android-36` system image (Google APIs x86_64)
- [x] 4.2 Boot the AVD and verify `adb shell getprop sys.boot_completed` returns `1`
- [ ] 4.3 (Optional) Confirm host KVM acceleration is active (`kvm-ok`) for acceptable emulator speed; document fallback (ARM64 image or physical device) if KVM is unavailable

## 5. Prebuild and local build/run

- [x] 5.1 Run `npx expo prebuild --platform android --clean` to generate the gitignored `android/` directory from `app.json`
- [x] 5.2 Confirm `git status` does not surface `android/` (covered by `/android` in `.gitignore`)
- [x] 5.3 Boot the emulator (`$ANDROID_HOME/emulator/emulator -avd Pixel_8`), waiting for `sys.boot_completed=1`
- [x] 5.4 Run `npx expo run:android`; confirm `BUILD SUCCESSFUL`, `adb shell pm list packages` lists `com.anonymous.DailyArena`, and `curl http://localhost:8081/status` returns `HTTP 200`

## 6. Documentation

- [ ] 6.1 Document the Android local-build workflow in the repo — JDK/SDK versions, `~/.bashrc` exports, prebuild command, emulator boot, `run:android`, and JS-only iteration via `npm start`
- [ ] 6.2 Document the non-fatal React Native DevTools SUID sandbox remediation on Linux (`sudo chown root` + `sudo chmod 4755` on the `chrome-sandbox` binary under `~/.cache/dotslash/...`)
- [ ] 6.3 Note in the docs that an Expo SDK bump (e.g., to SDK 58) MUST re-pin the Platform/Build-Tools versions to the new `compileSdkVersion`

## 7. Future (out of this change's scope, tracked for awareness)

- [ ] 7.1 Cross-platform env setup scripts (macOS/Windows PATHs differ) — not blocked, deferred
- [ ] 7.2 Add a CI workflow for Android builds if/when `.github/` is introduced — deferred (no CI exists today)