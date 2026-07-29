## Context

DailyArena is an Expo SDK 57 app (React Native 0.86, React 19.2) on the managed workflow — no native `android/` directory is committed; `/android` is gitignored. The host (Ubuntu 26.04) had no JDK, no Android SDK, and no `ANDROID_HOME`, so `npx expo run:android` failed at SDK path resolution. The Expo docs (https://docs.expo.dev/versions/v57.0.0/) pin `compileSdkVersion`/`targetSdkVersion` to 36 (Android 16 "Baklava") and recommend OpenJDK 17. This design establishes a reproducible local Android build/run path that coexists with the existing Expo Go and EAS cloud options.

## Goals / Non-Goals

**Goals:**
- Enable `npx expo run:android` to produce a debug APK, install it on a local emulator, and start the Metro dev server.
- Pin the JDK and Android SDK component set to versions known-compatible with Expo SDK 57 / RN 0.86.
- Keep the repo clean: native `android/` stays gitignored (regenerated via prebuild), so no build artifacts are committed.
- Make the environment setup scriptable and auditable from the shell (env vars in `~/.bashrc`, verifiable via read-only checks).

**Non-Goals:**
- iOS local builds (require macOS/Xcode — out of scope on Linux).
- CI/CD (no `.github/` exists; not addressed here).
- Release/store builds and signing (EAS Build / `eas submit` remain the production path).
- Committing the native `android/` folder or maintaining a bare-workflow fork.
- Cross-platform env setup scripts (Linux/Ubuntu only here; macOS/Windows paths differ).

## Decisions

### Decision 1: JDK 17 (OpenJDK) via system package manager
- **Choice**: `openjdk-17-jdk` from apt, `JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64`.
- **Rationale**: Expo v57 setup docs recommend OpenJDK 17. The apt package on Ubuntu 26.04 ships 17.0.19, which satisfies Gradle 9.x and RN 0.86. `javac` is required (not just `java`) for the Gradle Java compile.
- **Alternatives**: Azul Zulu 17 (used in the macOS docs) — same JVM semantically; apt OpenJDK avoids an extra third-party repo on Linux. OpenJDK 21 (newer LTS) — works with recent Gradle but is not the documented default and adds an untested variable.

### Decision 2: Android Studio (snap) as the SDK delivery vehicle
- **Choice**: `sudo snap install android-studio --classic`; SDK installed to the default `~/Android/Sdk` via the Setup Wizard + SDK Manager GUI.
- **Rationale**: GUI handles license acceptance, component selection (Platform 36, Build-Tools, Emulator, Platform-Tools, Command-line Tools), and AVD creation in one flow — matching the Expo docs. Snap gives auto-updates.
- **Alternatives**: Headless `cmdline-tools` only — smaller and scriptable, but license acceptance and emulator system-image download are more error-prone by hand, and the Expo Linux docs don't cover this path. Downloading the `.tar.gz` from developer.android.com — equivalent end state, more manual steps; snap is lower friction.

### Decision 3: SDK component set = Platform 36 + Build-Tools 36.x + tools
- **Choice**: `platforms;android-36`, `build-tools;36.0.0`, `platform-tools`, `emulator`, `cmdline-tools;latest`.
- **Rationale**: Expo SDK 57 requires `compileSdkVersion` 36 / `targetSdkVersion` 36. Installing exactly the matching set keeps the SDK footprint minimal and avoids version drift.
- **Alternatives**: "Latest everything" — risks pulling an SDK Platform newer than 36, which Gradle would then need to re-target.

### Decision 4: Prebuild workflow (regenerable, gitignored `android/`)
- **Choice**: `npx expo prebuild --platform android --clean` generates `android/`; never commit it.
- **Rationale**: Keeps DailyArena in the managed workflow — `app.json` remains the single source of truth for native config. `--clean` makes regeneration deterministic. Because `/android` is already in `.gitignore`, no native sources leak.
- **Alternatives**: Permanent bare workflow (commit `android/`) — rejected; it would duplicate native config that `app.json` + plugins already drive and increase maintenance.

### Decision 5: Emulator AVD baseline = Pixel-class + Android 16 (API 36)
- **Choice**: AVD `Pixel_8` (or any Pixel-class device) with the `android-36` system image (Google APIs x86_64).
- **Rationale**: Pixel devices are the Expo docs' recommended test target; API 36 matches the compile target. x86_64 image is fastest under KVM on Linux.
- **Dependencies**: Hardware-assisted virtualization (KVM) for acceptable emulator speed; without KVM, fall back to software rendering or an ARM64 image.

### Decision 6: Environment contract in `~/.bashrc`
- **Choice**: Export `JAVA_HOME`, `ANDROID_HOME`, `ANDROID_SDK_ROOT`, and append `emulator`/`platform-tools`/`cmdline-tools/latest/bin` to `PATH`.
- **Rationale**: React Native CLI resolves the SDK via `ANDROID_HOME` and the default `~/Android/Sdk` fallback; setting the var explicitly removes ambiguity for non-default SDK locations. `ANDROID_SDK_ROOT` is kept for older tooling that still reads it.
- **Alternatives**: `direnv` per-project `.envrc` — would scope to the repo but can't install a system JDK, and contributors without `direnv` would still need shell exports.

## Risks / Trade-offs

- **[Risk] Snap `--classic` confinement grants full FS access** → Mitigation: `android-studio` is published by Snapcrafters from the upstream tarball; classic confinement is required for the SDK to write to `~/Android/Sdk` and the emulator to access KVM. Accept the trade-off; no narrower confinement works for the SDK.
- **[Risk] First build downloads ~500 MB of Gradle/AGP/Kotlin/RN deps** → Mitigation: one-time cost; subsequent builds use the Gradle cache. Document expected ~7-minute first build so contributors aren't surprised.
- **[Risk] React Native DevTools standalone window fails on Linux (SUID sandbox)** → Mitigation: non-fatal — app, Metro, hot reload, and logcat all work without it. Document the one-time `chown root` + `chmod 4755` fix for the chrome-sandbox binary; do not block on it.
- **[Risk] KVM unavailable degrades emulator to unusable speed** → Mitigation: document `kvm-ok` check; without KVM, prefer an ARM64 system image or a physical device over USB.
- **[Risk] Expo SDK upgrade (e.g., to SDK 58) shifts `compileSdkVersion`** → Mitigation: the spec pins "Platform 36" to the current SDK 57 contract; an SDK bump MUST re-pin the platform/build-tools versions. Note this in tasks.
- **[Trade-off] `expo run:android` ejects the runtime into prebuild mode** (the `android/` folder is generated) — this is reversible (`rm -rf android`) and does not affect Expo Go / EAS usage, but it means two mental models coexist. Accepted; the managed-workflow source of truth (`app.json`) is preserved.