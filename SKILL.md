---
name: build-apk
description: Use when building, scaffolding, signing, or installing lightweight pure-Java Android APKs without Android Studio or Gradle, or when setting up USB, Wi-Fi, or Termux loopback ADB connections for APK deployment.
---

# Standalone `build-apk`

Self-contained Bash builder ([scripts/build-apk](scripts/build-apk)) that compiles, dexes, aligns, signs, verifies, and installs pure-Java Android APKs with **zero Gradle, zero Android Studio, and zero required companion apps**.

## Quick Start

```bash
# 1. Check detected toolchain, keystore, and ADB devices
bash scripts/build-apk --check   # or: build-apk --check

# 2. Scaffold a minimal runnable app
build-apk --init ./my-app com.example.myapp MyApp

# 3. Build only
build-apk ./my-app

# 4. Build and install over ADB
build-apk ./my-app --adb
```

## How It Works

`build-apk` runs a 5-stage pipeline using whichever backend it detects:

1. **Resources & Manifest** — `aapt2 compile` (if `res/` is non-empty) + `aapt2 link` → `base.apk` + `R.java`.
2. **Collect Sources** — all `src/**/*.java`, generated `R.java`, and optional `libs/*.jar`.
3. **Compile** — `javac -source 8 -target 8` (`sdk`) or `ecj -7` on ART `dalvikvm` (`termux`).
4. **Dex** — `d8 --min-api <minSdk>` (`sdk`) or `dx` on ART `dalvikvm` (`termux`) → `classes.dex`.
5. **Package, Align, Sign, Verify** — adds `classes.dex`, runs `zipalign -f 4`, signs with `apksigner` (v2+v3), and verifies the output APK.

| Backend | Auto-detected when | Tools used | Java target |
|---------|--------------------|------------|-------------|
| `sdk` | JDK + Android SDK `build-tools` + `platforms/android-*` found (`ANDROID_HOME`, `ANDROID_SDK_ROOT`, `~/linux-apps/android-sdk`, `~/Android/Sdk`, `/opt/android-sdk`) | `aapt2`, `javac`, `d8`, `jar`/`zip`, `zipalign`, `apksigner` | Java 8 |
| `termux` | Android ART `/apex/com.android.art/bin/dalvikvm` + Termux `aapt2`, `aapt`, `zipalign`, `ecj.jar`, `dx.jar` + `$SDK/apksigner-dex.jar` | On-phone ART, no OpenJDK needed | Java 7 (no lambdas/method refs) |

- In `sdk` mode, `build-tools/35.0.0` is preferred over `34.0.0` (`34.0.0/d8` crashes with NPE on some proto jars).
- If the debug keystore (`$APK_KEYSTORE` or `~/.android/debug.keystore`) does not exist in `sdk` mode, `keytool` creates it automatically.
- `minSdk` is read from `AndroidManifest.xml` (`android:minSdkVersion`), defaulting to `26`. Override with `--min-sdk <N>`.

## Project Layout

```text
my-app/
├── AndroidManifest.xml       # required
├── src/com/example/myapp/
│   └── MainActivity.java     # required (.java files)
├── res/                      # optional
├── assets/                   # optional
└── libs/*.jar                # optional (compiled & dexed)
```

Keep source **pure Java** (no Kotlin, no Gradle, no AndroidX). If the project must build in `termux` mode, avoid Java 8 syntax (lambdas, method references, `default` interface methods).

## CLI Options & Environment Variables

| Option / Env | Purpose |
|--------------|---------|
| `--out <file.apk>` | Output APK path (default: `<project-dir>/<dir-name>.apk`) |
| `--adb` | Install via ADB only |
| `--install` | Install via ADB; falls back to optional HTTP helper only if a token exists |
| `--helper` | Force optional HTTP `POST /install` (requires `AGY_HELPER_TOKEN` or `$SDK/agy.token`) |
| `--serial <id>` / `ADB_SERIAL` | Target a specific ADB device (e.g. `192.168.1.160:5555` or USB serial) |
| `--min-sdk <N>` | Override `--min-api` passed to `d8` |
| `--mode sdk\|termux` | Force backend instead of auto-detecting |
| `--check` | Print detected backend, tool paths, keystore, and `adb devices -l` |
| `--init <dir> [pkg] [name]` | Generate minimal `AndroidManifest.xml` + `MainActivity.java` |
| `ANDROID_HOME` / `ANDROID_SDK_ROOT` | Override Android SDK root (`sdk` mode) |
| `ANDROID_PLATFORM` | Override `android.jar` path |
| `JAVA_HOME` | Override JDK root (`sdk` mode) |
| `APK_KEYSTORE` | Override debug keystore path (`sdk` mode) |
| `AGY_HELPER_TOKEN` / `AGY_HELPER_URL` | Optional companion HTTP installer (default URL `http://127.0.0.1:8765/install`) |

## Setting Up ADB Connections

### 1. USB Debugging (first-time prerequisite)
On the phone:
1. Open **Settings → About phone** and tap **Build number** 7 times to enable **Developer options**.
2. Open **Settings → Developer options** and enable **USB debugging**.
3. Plug the phone into the host via USB, run `adb devices -l`, and tap **Allow** on the phone prompt ("Always allow from this computer").

### 2. Wireless ADB over Wi-Fi (`tcpip 5555` — works on Android 8–15)
With USB connected once:
```bash
adb tcpip 5555
# Unplug USB, get phone IP from Settings → Wi-Fi (or: adb shell ip route)
adb connect <phone-ip>:5555
adb devices -l   # should show "<phone-ip>:5555   device"
```
Deploy with:
```bash
build-apk ./my-app --adb --serial <phone-ip>:5555
```
*Note:* `adb tcpip 5555` resets when the phone reboots. Re-run step 2 over USB once after a reboot.

### 3. Wireless Debugging (Android 11+, no USB needed)
On the phone:
1. **Settings → Developer options → Wireless debugging** → turn ON.
2. Tap **Pair device with pairing code** to get `<ip>:<pair-port>` and 6-digit code.
3. On the host:
   ```bash
   adb pair <ip>:<pair-port> <6-digit-code>
   adb connect <ip>:<connect-port>   # shown on the main Wireless debugging screen
   ```

### 4. On-Phone Loopback ADB (from Termux)
1. Enable `adb tcpip 5555` from a PC once (or use Android 11+ Wireless debugging to pair with `127.0.0.1`).
2. `build-apk ./my-app --adb` automatically falls back to `adb connect 127.0.0.1:5555` when no other single device is attached.

### 5. Serial Resolution Order
When `--adb` or `--install` runs:
1. `--serial <id>` or `$ADB_SERIAL` (auto-runs `adb connect` if value contains `:`).
2. The single device in `adb devices` with state `device`.
3. Loopback `127.0.0.1:5555`.

If multiple devices are connected and no `--serial` is set, `build-apk` exits with the list of serials instead of guessing.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `unauthorized` in `adb devices` | Unlock phone and accept the RSA debugging prompt; if none appears, toggle USB debugging off/on or revoke authorizations and reconnect. |
| `offline` or `connection refused` on `:5555` | Phone rebooted or IP changed. Reconnect USB → `adb tcpip 5555` → `adb connect <new-ip>:5555` (or re-toggle Wireless debugging). |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Existing app was signed with a different key. Uninstall first: `adb -s <serial> uninstall <pkg>`. |
| `ecj` syntax error in `termux` mode | Remove Java 8 lambdas, method references, or `var`; `termux` mode compiles with `-7`. |
| `No APK toolchain found` | Run `build-apk --check`; export `ANDROID_HOME` and `JAVA_HOME` (or install Termux `aapt2`, `aapt`, `ecj`, `dx`). |
| `d8` NPE in `sdk` mode | Switch from `build-tools/34.0.0` to `35.0.0+`. |
