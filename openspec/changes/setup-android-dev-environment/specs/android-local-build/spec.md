## ADDED Requirements

### Requirement: Java toolchain for Android builds
The environment SHALL provide OpenJDK 17 (or a compatible JDK 17 distribution) with both `java` and `javac` on `PATH`, and `JAVA_HOME` exported to the JDK home directory, so that Gradle and React Native 0.86 can compile and package the Android app.

#### Scenario: Fresh shell has Java available
- **WHEN** a new interactive bash shell is opened on the host
- **THEN** `java -version` reports version 17.x and `javac -version` reports 17.x, and `echo $JAVA_HOME` is non-empty and points at the JDK home

#### Scenario: JAVA_HOME absent causes build failure
- **WHEN** `JAVA_HOME` is unset and `npx expo run:android` is invoked
- **THEN** the Gradle build fails with a JDK-not-found error rather than silently proceeding

### Requirement: Android SDK components matching Expo SDK 57
The environment SHALL install the Android SDK components required to compile an Expo SDK 57 app: SDK Platform 36 (Android 16 "Baklava"), Build-Tools 36.x, Platform-Tools, the Android Emulator, and Android Command-line Tools (latest). The SDK location SHALL be discoverable via the `ANDROID_HOME` environment variable.

#### Scenario: Required SDK components present
- **WHEN** the SDK is installed
- **THEN** `$ANDROID_HOME/platforms` contains an `android-36*` entry, `$ANDROID_HOME/build-tools` contains a `36.x` entry, `$ANDROID_HOME/platform-tools/adb` exists, `$ANDROID_HOME/emulator/emulator` exists, and `$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager` exists

#### Scenario: SDK path resolution uses ANDROID_HOME
- **WHEN** `ANDROID_HOME` is set to the SDK directory and `npx expo run:android` resolves the SDK
- **THEN** resolution succeeds without falling back to the default `~/Android/Sdk` lookup or emitting "Failed to resolve the Android SDK path"

### Requirement: Android environment variables exported in shell config
The shell configuration (`~/.bashrc` for bash) SHALL export `JAVA_HOME`, `ANDROID_HOME`, `ANDROID_SDK_ROOT` (aliased to `ANDROID_HOME`), and SHALL append the `emulator`, `platform-tools`, and `cmdline-tools/latest/bin` directories to `PATH`.

#### Scenario: Environment loads in interactive shell
- **WHEN** an interactive bash shell sources `~/.bashrc`
- **THEN** `ANDROID_HOME` equals `$HOME/Android/Sdk` (or the configured SDK path), `ANDROID_SDK_ROOT` equals `ANDROID_HOME`, and `adb`, `emulator`, and `sdkmanager` are invocable by bare name on `PATH`

### Requirement: Regenerable prebuild native directory
Running `npx expo prebuild --platform android --clean` SHALL generate the native `android/` directory from `app.json` and installed Expo config plugins. The `android/` directory SHALL remain gitignored and SHALL NOT be committed to the repository; `app.json` remains the single source of truth for native configuration.

#### Scenario: Prebuild generates gitignored android directory
- **WHEN** `npx expo prebuild --platform android --clean` is run from the project root
- **THEN** an `android/` directory is created, and `git status` does not show `android/` as a tracked or untracked-to-be-added path (it is covered by the `/android` entry in `.gitignore`)

#### Scenario: Clean regeneration is idempotent
- **WHEN** prebuild is run with `--clean` after the `android/` directory already exists
- **THEN** the directory is regenerated deterministically without leaving stale files, and the build still succeeds

### Requirement: Android Virtual Device for local iteration
The environment SHALL provide at least one Android Virtual Device (AVD) based on a Pixel-class device profile and the Android 16 (API 36) system image, so the emulator can boot and receive app installs.

#### Scenario: AVD is registered and bootable
- **WHEN** `$ANDROID_HOME/emulator/emulator -list-avds` is run
- **THEN** at least one AVD is listed, and booting it reaches `sys.boot_completed=1` (verifiable via `adb shell getprop sys.boot_completed`)

### Requirement: Local build and run on emulator
`npx expo run:android` SHALL build the debug APK from the prebuilt `android/` directory, install it on a running emulator, launch the app, and start the Metro dev server. The installed package name SHALL be derived from the Expo prebuild default (`com.anonymous.DailyArena` unless overridden in `app.json`).

#### Scenario: Successful build, install, and launch
- **WHEN** the emulator is booted (`sys.boot_completed=1`) and `npx expo run:android` is run from the project root
- **THEN** the Gradle build reports `BUILD SUCCESSFUL`, the package `com.anonymous.DailyArena` is listed by `adb shell pm list packages`, the app process is running on the emulator, and the Metro dev server responds `HTTP 200` on `http://localhost:8081/status`

#### Scenario: Subsequent JS-only iteration does not rebuild
- **WHEN** only JavaScript/TypeScript source changes after a successful `run:android`
- **THEN** running `npx expo start --android` (or `npm start`) re-launches the dev server and reconnects to the installed app without invoking the Gradle build

### Requirement: Documented Android development workflow
The project SHALL document the Android local-build workflow, including: the JDK/SDK component versions, the `~/.bashrc` env-var exports, the prebuild command, the emulator boot command, the `run:android` command, the JS-only iteration command, and the known non-fatal React Native DevTools SUID sandbox remediation on Linux.

#### Scenario: Contributor can reproduce the environment
- **WHEN** a new contributor follows the documented workflow on a fresh Ubuntu host
- **THEN** they reach a state where `npx expo run:android` succeeds, without encountering undocumented prerequisites